# macOS Storage Reclaim — Field Notes From a Full Disk

Status: **Knowledge / requirements** (findings verified against the code; fixes not implemented)
Source: a manual cleanup of the maintainer's MacBook on 2026-09-23, done by hand with the same
questions Xclense is meant to answer.

The Mac had **2.0 GB free of 228 GB (99% used)**. After the cleanup it had **48 GB free (76%)**,
with nothing the user wanted kept deleted. The cleanup showed five bugs in the current scanner and
several large locations it never looks at.

---

## 1. What was reclaimed

| Item | Freed | Method |
| --- | --- | --- |
| Rust/Tauri build output of one project (`src-tauri/target`) | 13.7 GB | `cargo clean` |
| iOS simulator runtime + simulator dyld cache | 11.6 GB | bundled `simctl runtime delete` + admin `rm` |
| Chrome `code_sign_clone` copies (6 × 1.4 GB) | 8.4 GB | `rm` of stale clones, rest after quitting Chrome |
| uv cache (unused entries only) | 4.4 GB | `uv cache prune --force` |
| Android SDK | 7.0 GB | `rm` (user request) |
| Orphaned Adobe support files (apps already uninstalled) | 6.2 GB | admin `rm` |
| An unused local-AI project folder of model weights | 4.6 GB | `rm` (user request) |
| Yarn 4 cache, Yarn 1 cache, npm cache, pip cache | 4+ GB | tool commands + `rm` of the Yarn 1 cache |

**Deliberately kept at the user's request:** Docker's disk image (their only backup copy), every
`node_modules` and `.next`, and Adobe Acrobat together with the Creative Cloud services it depends on.

---

## 2. Bugs in the current scanner

### 2.1 Disk usage is read from the wrong volume

`scan_storage()` (`src-tauri/src/lib.rs:839`) runs `df -k /`. On APFS since Catalina, `/` is the
**sealed, read-only system snapshot**; user data lives on `/System/Volumes/Data`. On this Mac:

```text
/dev/disk3s1s1   228Gi    12Gi   2.1Gi    86%   /
/dev/disk3s5     228Gi   194Gi   2.1Gi    99%   /System/Volumes/Data
```

`used_percent` is computed as `used / total`, so the dashboard would show **~5% used** on a disk that
was 99% full. Free space is correct (the volumes share one container), but used and percent are
not. **Fix:** read `/System/Volumes/Data`, or compute used as `container total − container free`
(`diskutil info /` → `Container Total Space` / `Container Free Space`).

### 2.2 Cargo `target` folders are invisible

The `project_build_caches` description promises `target`, but `build_cache_dir_name`
(`lib.rs:2318`) has no `target` entry. The single largest reclaimable item (13.7 GB) would never
have been listed.

`target` is a generic name, so don't match on the name alone. Cargo writes a **`CACHEDIR.TAG`** file
(first line `Signature: 8a477f597d28d172789f06886806bc55`) into every `target` directory. That
signature comes from the cross-tool [Cache Directory Tagging spec](https://bford.info/cachedir/),
so matching on it generalises: **any directory holding a valid `CACHEDIR.TAG` is a regenerable
cache**, whatever its name. A sibling `Cargo.toml` is a good second signal.

Prefer `cargo clean` when cleaning it: it knows about hard links and reports what it removed.

### 2.3 Sparse files are reported at their apparent size

`entry_size_bytes` (`lib.rs:2513`) uses `metadata.len()` for files. Docker Desktop's `Docker.raw`
is a sparse file: **228 GB apparent, 8.7 GB on disk**. The `large_files` category would list a
file larger than the used space of the whole disk. **Fix:** use allocated blocks
(`std::os::unix::fs::MetadataExt::blocks() * 512`), which is what `du` (used for directories)
already reports.

### 2.4 "Reclaimed" is counted when items go to the Trash

Cleanup moves items to the Trash through Finder (`move_to_trash`, `lib.rs:3484`) and then reports
their size as `reclaimed_bytes` (`lib.rs:3660`). Trash is on the same volume, so **free space does
not change until the Trash is emptied.** On a 99%-full disk this is the difference between fixing
the problem and appearing to. **Fix:** report "moved to Trash: X" separately from "freed: Y", measure
Y from the free-space delta, and offer to empty the Trash for items marked `regenerates`.

### 2.5 `.hermes` is misidentified

The profile at `lib.rs:2380` calls `~/.hermes` a React Native "Hermes build cache" (low risk,
regenerates). On this Mac it belongs to an AI agent of the same name and holds its **Node.js
runtime**. `~/.local/bin/node`, `npm`, and `npx` symlink into it, and several running MCP servers
executed from it. Following the profile's advice would have broken `node` system-wide.

Lesson: **dot-folder names collide.** Before labelling a folder as disposable, check its contents
(`node/bin/node`, `bin/`, executables) and whether anything is running from it or links into it.

---

## 3. Locations the scanner does not cover

| Location | Size here | What it is | Safe handling |
| --- | --- | --- | --- |
| `/private/var/folders/<id>/X/com.google.Chrome.code_sign_clone/` | 8.4 GB | A full copy of Chrome made when it restarts after an update. Chrome doesn't remove old ones | Delete clones no process has open (`lsof`). The clone whose timestamp matches the running Chrome's start time is live; keep it until Chrome quits. Other Chromium/Electron apps do the same (Bitrix24 had 778 MB) |
| `/Library/Application Support/<Vendor>/<App>` after the app was uninstalled | 6.2 GB (Adobe) | Uninstallers often leave shared support data | Resolve the owning bundle ID and look it up with `mdfind "kMDItemCFBundleIdentifier == '<id>*'"`. **Run a positive control** (a known-installed app must be found). Root-owned, so admin is required |
| `/Library/Developer/CoreSimulator/Caches` | 3.8 GB | Simulator dyld shared cache | Root-owned; regenerates |
| `/System/Library/AssetsV2/com_apple_MobileAsset_iOSSimulatorRuntime/` | 7.8 GB | iOS simulator runtime disk image | **SIP-restricted: `sudo rm` fails with "Operation not permitted".** See §4 |
| `~/Library/Android/sdk` | 7.0 GB | Android SDK (NDK, system images, emulator) | The `.android` profile exists, but the SDK itself lives here, not in `~/.android` |
| `~/Library/Application Support/Claude/vm_bundles` | 12 GB | Claude desktop's VM image | Re-downloads when the feature is used again |
| `~/Library/Caches/Yarn` | 2.1 GB | Yarn **1** cache | Yarn 4's `yarn cache clean` does not touch it |

The current `developer_artifacts` category only covers `~/Library/Developer/CoreSimulator`
(192 MB here). The 11.6 GB of simulator data sat in system locations.

---

## 4. Prefer the owning tool over `rm`

`rm` failed or would have caused damage in three places where the tool's own command worked:

| Case | Why `rm` is wrong | Use instead |
| --- | --- | --- |
| iOS simulator runtime | SIP blocks it even as root | `simctl runtime list -v` then `simctl runtime delete <UUID>`. **Xcode is not required:** Command Line Tools ship `simctl` at `/Library/Developer/PrivateFrameworks/CoreSimulator.framework/Resources/bin/simctl` even though `xcrun simctl` fails. Deletion is asynchronous; re-check the list and free space afterwards |
| uv cache | Running `uvx` processes execute Python from `~/.cache/uv/archive-v0` and hold `~/.cache/uv/.lock`; `uv cache clean` waited 300 s and gave up | `uv cache prune --force` removes only unreferenced entries (4.4 GB) and leaves live ones |
| Cargo `target` | Hard-linked incremental artifacts: `du` said ~10 GB, `cargo clean` removed 13.7 GiB of links | `cargo clean` |

Also: `npm cache clean --force`; `docker system prune` (**only with explicit consent**, see §5).

The general rule for Xclense: when a known tool owns a path, offer the tool's command and show it
to the user, rather than deleting files underneath it.

---

## 5. What the user must be able to protect

The user drew lines that no heuristic would have guessed:

- **Docker's disk image was their only backup.** By size it looked like the obvious target.
- **`node_modules` / `.next`** (10.7 GB) were off limits even though they regenerate.
- **Acrobat was Acrobat Pro, not the free Reader.** Pro (`com.adobe.Acrobat.Pro`) is licensed through
  the Creative Cloud desktop app, so Creative Cloud, Adobe Desktop Service, AdobeGCClient, ARMDC, and
  MACPDFM had to stay even while every other Adobe component went. Reader has no such dependency.

**Feature:** a persistent "never clean" list, per path or per category, set from the scan UI and
respected by every future scan and remediation plan. Vendor dependencies like Acrobat Pro → Creative
Cloud belong in the entry profiles, keyed by the installed bundle ID.

---

## 6. Operational lessons

- **Measure, don't estimate.** Record free space before and after each step and report the delta.
  Estimates were off in both directions (Cargo hard links: +37%; Docker sparse file: −96%). Free
  space also drifts by a few GB between readings from swap and caches.
- **Quitting a browser loses open tabs unless session restore is on.** All 8 Chrome profiles here
  were set to open a New Tab page. Before asking the user to quit Chrome, check
  `session.restore_on_startup` per profile (`1` = continue where you left off). Chrome protects
  that preference with an HMAC in `Secure Preferences`, so Xclense cannot flip it; tell the user to set it
  or to press ⌘⇧T after relaunch. Profiles, logins, and bookmarks are never at risk.
- **Batch admin work into one prompt.** Root-owned leftovers (Adobe, simulator cache) went into a
  single `sudo rm -rf` of exact, pre-verified paths. Show the full list before asking for the
  password.
- **Check in-use before deleting under `/private/var/folders`** and in tool caches: `lsof` on the
  path, the tool's lock file, and process start times.
