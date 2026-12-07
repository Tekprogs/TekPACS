## TekVault PACS 1.7.2

Server and agent are released together; update both. The database is unchanged.

### Fixed
- Compressed images (JPEG 2000, JPEG-LS, JPEG) still failed in 1.7.1 with "Unable to load DLL 'Dicom.Native.dll'": the codec library's Windows DLL is a mixed-mode file that the single-file packaging of the service put inside the bundle instead of on disk, so the loader never found it. It is now installed next to the service executable. The setup also bundles the Microsoft Visual C++ runtime the codecs need and installs it on every install path when it is missing or older than 14.16, and the Image codecs line under Maintenance names the missing file when the library cannot load.
- Full notes: https://tekprogs.com/docs/whats-new.html

### Files
| File | SHA-256 |
|---|---|
| TekVaultPACS-Setup-1.7.2.exe | (from publish\github-release\v1.7.2\SHA256SUMS.txt after the build) |
| DicomAgent-Setup-1.7.2.exe | (from publish\github-release\v1.7.2\SHA256SUMS.txt after the build) |

Runs on Windows Server 2016 or newer, or Windows 10 / 11 (64-bit). Windows SmartScreen may warn about a newly downloaded installer; choose *More info*, then *Run anyway*.
