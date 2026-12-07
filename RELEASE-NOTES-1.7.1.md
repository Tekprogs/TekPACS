## TekVault PACS 1.7.1

Server and agent are released together; update both. The database is unchanged.

### Fixed
- Compressed images (JPEG 2000, JPEG-LS, JPEG lossless, JPEG) could not be decoded by the server, so the browser viewer and the disc viewer showed nothing for a CT or MR that arrived compressed while uncompressed X-rays worked. The cause was a platform-detection fault in the codec library used since 1.6.x (every codec failed with "Unsupported OS Platform"); the library is updated and the server also corrects the detection itself. The **Image codecs** line on the dashboard confirms it: all five codecs OK.
- Full notes: https://tekprogs.com/docs/whats-new.html

### Files
| File | SHA-256 |
|---|---|
| TekVaultPACS-Setup-1.7.1.exe | (from publish\github-release\v1.7.1\SHA256SUMS.txt after the build) |
| DicomAgent-Setup-1.7.1.exe | (from publish\github-release\v1.7.1\SHA256SUMS.txt after the build) |

Runs on Windows Server 2016 or newer, or Windows 10 / 11 (64-bit). Windows SmartScreen may warn about a newly downloaded installer; choose *More info*, then *Run anyway*.
