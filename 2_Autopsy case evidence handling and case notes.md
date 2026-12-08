# PRACTICAL 2

**Title:** Forensic Disk Image Analysis Using Autopsy – NTFS Structure, MFT and Deleted File Examination.

**Aim:**

To load and analyse a forensic disk image in Autopsy, examine the NTFS filesystem, identify deleted files, inspect their metadata and document forensic findings.

**Software Required:**

FTK Imager, Autopsy 4.23.1, Windows 10/11.

**Procedure:**

**Step 1: Acquire the Disk Image Using FTK Imager**

1. Open FTK Imager and select File → Create Disk Image.
2. Choose Physical Drive and select the authorised 16GB USB device.
3. Enter the case number, evidence number, examiner name and description.
4. Select E01 as the image format.
5. Set the destination folder and filename as `NTFS_Evidence_001`.
6. Enable the option Verify images after they are created.
7. Start acquisition and wait for image creation and verification.

**Step 2: Verify the Acquired Image**

1. Allow FTK Imager to complete image verification.
2. Examine the verification results and SHA-1 hash.
3. Confirm that the computed and stored verification hashes match.
4. Check the bad-block report and preserve the acquisition report.

**Step 3: Create a Case in Autopsy**

1. Open Autopsy and select New Case.
2. Enter the case name, case number and examiner details.
3. Select Single-User case and complete the wizard.

**Step 4: Add the Disk Image**

1. Click Add Data Source.
2. Select Disk Image or VM File.
3. Browse and select `NTFS_Evidence_001.E01`.
4. Set the timezone to GMT +5:30 (Asia/Calcutta).
5. Keep the sector size as Auto Detect.
6. Configure the required ingest modules and start analysis.

**Step 5: Examine the NTFS Filesystem**

1. Expand the added data source in the left panel.
2. Examine the detected partitions and filesystem information.
3. Identify the allocated NTFS volume and its starting sector.
4. Examine the filesystem structure and available metadata.

**Step 6: Examine Deleted Files and Metadata**

1. Expand File Views and select Deleted Files.
2. Examine the deleted-file listing.
3. Identify deleted filenames, file sizes and original paths wherever available.
4. Select individual files and open the File Metadata tab.
5. Examine creation, modification, access and change timestamps.
6. Record the allocation status and other available metadata.

**Step 7: Examine MFT Information**

1. Examine the NTFS Master File Table (MFT), which stores metadata about files and directories.
2. Study the `$FILE_NAME` attribute, which contains filename and parent-directory information.
3. Examine the MFT record's in-use or not-in-use status.
4. Compare available timestamps in `$STANDARD_INFORMATION` and `$FILE_NAME` attributes.
5. Record differences and observations for deleted entries.

**Step 8: Document and Preserve Findings**

1. Record the deleted filenames, original paths, file sizes and timestamps.
2. Save relevant screenshots of the NTFS volume, deleted-file listing and metadata.
3. Preserve the original E01 image and perform further examination using a working copy.
4. Document any limitations or errors encountered during analysis.

**Observation:**

| Item | Observation |
|---|---|
| Evidence | 16GB USB device |
| Image Format | E01 |
| Verification | Hash match |
| Bad Blocks | No bad blocks reported |
| Forensic Tool | Autopsy 4.23.1 |
| Filesystem | NTFS |
| Deleted Files | Four PNG files identified |
| Metadata | Filenames, sizes and timestamps examined |

**Result:**

The forensic disk image was successfully acquired, verified and loaded into Autopsy. The NTFS volume was identified, and four deleted PNG files were detected and examined through their available metadata.

**Conclusion:**

The practical demonstrated forensic disk-image acquisition, integrity verification, NTFS filesystem examination and deleted-file analysis using Autopsy. It also provided an understanding of MFT records, file allocation status and timestamp attributes used in digital forensic investigations.