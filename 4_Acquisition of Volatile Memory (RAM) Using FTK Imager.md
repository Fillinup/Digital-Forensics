**Title:** Acquisition of Volatile Memory (RAM) Using FTK Imager.

**Aim:**

To acquire the volatile memory (RAM) of a system using FTK Imager, verify the acquired memory image using hashing and document the acquisition process.

**Software Required:** FTK Imager 4.23.1 (if confirmed in About), Windows OS, PowerShell.

**Procedure:**

**Step 1: Install FTK Imager**

1. Download the FTK Imager installer and extract the downloaded ZIP file.
2. Run `Exterro_FTK_Imager_(x64).exe` and complete the installation.
3. Launch FTK Imager with administrator privileges.
4. Note the installed software version.

**Step 2: Prepare the System**

1. Record the hostname, operating system, installed RAM, examiner details, date, time and time zone.
2. Obtain authorisation to acquire memory from the target system.
3. Prepare a destination drive with sufficient free space.

**Step 3: Configure Memory Capture**

1. Open FTK Imager and select File → Capture Memory.
2. Enter the destination path as:

   `C:\Digital Forensics\DF_Practical_3\RAM_Capture`

3. Enter the destination filename as `DF_LAB_RAM_20261208.mem`.
4. Initially, the Include Pagefile option was selected, but FTK Imager displayed an error: "Unable to obtain page file".
5. Disable Include Pagefile and leave Create AD1 File unchecked.

**Step 4: Perform RAM Acquisition**

1. Click Capture Memory to start the acquisition.
2. Monitor the progress displayed by FTK Imager.
3. Allow the process to complete without interruption.
4. FTK Imager displayed "Memory capture finished successfully".

**Step 5: Verify the Output**

1. Open the destination folder and confirm that the generated `.mem` file exists.
2. Check the output filename and file size.
3. Calculate its SHA-256 hash using PowerShell:

```powershell
Get-FileHash "C:\Digital Forensics\DF_Practical_3\RAM_Capture\DF_LAB_RAM_20261208.mem" -Algorithm SHA256
```

4. Record the complete hash value for integrity verification.

**Step 6: Preserve Evidence**

Keep the original memory image protected and create a separate working copy for further analysis. Document the acquisition settings, errors and limitations.

**Observation:**

| Parameter | Observation |
|---|---|
| Tool | FTK Imager |
| Destination | C:\Digital Forensics\DF_Practical_3\RAM_Capture |
| Output Filename | DF_LAB_RAM_20261208.mem |
| RAM Detected | 11 GB |
| Include Pagefile | Disabled |
| Create AD1 File | Unchecked |
| Acquisition Status | Memory capture finished successfully |
| Output File Size | 10.7 GB |
| SHA-256 | 76D135B8853A76EDC069F7617026D1E4C528AAC10AB7E47D3C262D54C54BC8B9 |

**Result:**

Volatile memory was successfully acquired using FTK Imager, generating a 10.7 GB memory image. The SHA-256 hash was calculated successfully, and the output file was preserved for further forensic analysis.

**Conclusion:**

The practical demonstrated live RAM acquisition using FTK Imager. It highlighted the importance of timely memory capture, appropriate destination storage and integrity verification. It also demonstrated troubleshooting of pagefile acquisition failure.