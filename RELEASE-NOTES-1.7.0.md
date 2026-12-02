## TekVault PACS 1.7.0

Server and agent are released together; update both. The console offers the agent download to every user whose agent is older. The database is unchanged from 1.6.4.

### Changes
- One viewer for the console and for every disc and USB export. Discs carry the stored pixel values instead of pictures, so window/level, presets and Hounsfield values are real on the disc too.
- Layouts from 1 × 1 to 2 × 3 with linked scrolling by slice position, linked window and zoom, cross-reference lines and R L A P H F orientation markers.
- Window presets (soft tissue, lung, bone, brain, liver, abdomen, mediastinum, stroke), typed window values, Auto, and W/L from ROI.
- Length, angle and Cobb angle with calibration; rectangle, ellipse and freehand ROI with mean, deviation, minimum, maximum and area; pixel probe; text and arrow labels; drawings can be selected, moved, deleted and exported as CSV.
- MPR: axial, coronal and sagittal planes with a crosshair, slab MIP / MinIP / average, and a rotating 3D projection with a threshold. Fuse overlays another series in colour (PET on CT); Highlight colours a value range.
- Tag inspector with filter, export of the view as PNG or JPEG, print, and download of the original DICOM file. Cine uses the frame rate stored in the file. Every toolbar button has an icon.
- **Image codecs check**: at every start the server proves it can decode JPEG 2000, JPEG-LS, JPEG lossless, JPEG and RLE images; the result is a health line on the dashboard and a detailed list under Settings, Maintenance, with what to do when a codec fails. The setup program now installs the Microsoft Visual C++ runtime the codecs need.
- An export whose images cannot be prepared for the built-in viewer says so in the job's error list, with the reason and the count; the viewer itself lists such series as "not shown" with the reason instead of leaving them out. A compressed image the server cannot decode shows a clear message in the browser viewer instead of a server error.
- CSV exports (Audit Log) open correctly in Excel: names in Cyrillic and other scripts no longer come out garbled.
- Full notes: https://tekprogs.com/docs/whats-new.html

### Files
| File | SHA-256 |
|---|---|
| TekVaultPACS-Setup-1.7.0.exe | (from publish\github-release\v1.7.0\SHA256SUMS.txt after the build) |
| DicomAgent-Setup-1.7.0.exe | (from publish\github-release\v1.7.0\SHA256SUMS.txt after the build) |

Runs on Windows Server 2016 or newer, or Windows 10 / 11 (64-bit). Windows SmartScreen may warn about a newly downloaded installer; choose *More info*, then *Run anyway*.
