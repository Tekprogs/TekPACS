## TekVault PACS 1.7.2

Server and agent are released together; update both. The database is unchanged.

### Fixed
- The setup now bundles the Microsoft Visual C++ runtime that the image codecs need and installs it on every install path (wizard or silent update) when it is missing or older than 14.16; the build refuses to produce an installer without it. When the codec library still cannot load, the Image codecs line under Maintenance names the missing file (Dicom.Native.dll, vcruntime140.dll, msvcp140.dll).
- Full notes: https://tekprogs.com/docs/whats-new.html

### Files
| File | SHA-256 |
|---|---|
| TekVaultPACS-Setup-1.7.2.exe | (from publish\github-release\v1.7.2\SHA256SUMS.txt after the build) |
| DicomAgent-Setup-1.7.2.exe | (from publish\github-release\v1.7.2\SHA256SUMS.txt after the build) |

Runs on Windows Server 2016 or newer, or Windows 10 / 11 (64-bit). Windows SmartScreen may warn about a newly downloaded installer; choose *More info*, then *Run anyway*.
