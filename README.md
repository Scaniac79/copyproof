# CopyProof

**Verify that a folder survived a move, backup, or handoff.** CopyProof saves a fingerprint of the original folder and later checks another copy against it. The original files can be offline or gone by the time you verify the copy.

## Try it

Open `index.html` in a current desktop browser and click **Try a sample** to explore a report. For a real backup or move:

1. Choose the original folder and save its fingerprint JSON outside the folder you plan to copy.
2. Copy the folder. When you’re ready, open CopyProof, load the fingerprint, and choose the copied folder.
3. Review the differences or save the report as JSON.

CopyProof works offline and reads files without modifying them. The page makes no network requests. A fingerprint contains file names, sizes, and content hashes. Keep it next to the backup folder or separately in a trusted location.

## What the report means

| Result | Meaning |
| --- | --- |
| Matched | The relative path, size, and fingerprint match. |
| Changed | The relative path exists in both folders, with different contents. |
| Renamed | One missing path and one extra path share the same content fingerprint and size. This also covers moves between subfolders. |
| Missing | The original path is absent, with no unique matching extra path. |
| Extra | The destination path has no counterpart in the fingerprint. |

If multiple unmatched paths share the same content, CopyProof leaves them listed as missing or extra because several pairings are possible. The folder name itself can change. Relative paths are case-sensitive. Each folder you select must contain at least one file the browser can read. The comparison covers file contents and paths. It excludes empty directories, timestamps, and permissions.

## Implementation

The app uses plain HTML, CSS, JavaScript, and the browser’s native Web Crypto API. Files up to 8 MiB use SHA-256 directly. Larger files are read in 8 MiB blocks, then fingerprinted by hashing the ordered binary SHA-256 digest of each block. This bounds the amount of raw file data loaded into memory at once. The versioned JSON format lets the original and copied folders be scanned in separate sessions.

Deploy `index.html` from the root of a static site to share the demo. The same version runs directly from disk.
