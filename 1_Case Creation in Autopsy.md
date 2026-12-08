# PRACTICAL 1

**Title:** Forensic Case Creation in Autopsy, Chain of Custody and Section 65B Documentation.

**Aim:**

To create a forensic case in Autopsy for simulated USB evidence (Evidence #001), examine its files and metadata, document evidence handling through a Chain of Custody form and prepare sample Section 65B documentation.

**Software Required:** Autopsy 4.23.1, MS Word / LibreOffice, Windows File Explorer.

**Procedure:**

**Step 1: Prepare Simulated Evidence**

1. Create a folder named `Evidence001_USB` containing three sample text files: `notes.txt`, `readme.txt` and `sample.txt`.
2. Record the filenames, file sizes and folder location.
3. Treat the folder as simulated USB evidence (Evidence #001) for the academic exercise.

**Step 2: Create a Case in Autopsy**

1. Open Autopsy and select New Case.
2. Enter the following details:
   - Case Name: USB Evidence Examination
   - Case Number: DF-2026-W1-001
   - Examiner Name: Prachi Kumari
   - Base Directory: Select a suitable storage location.
   - Organization: University of Delhi
3. Complete the wizard to create the case.

**Step 3: Add Data Source**

1. Open the case and select Add Data Source.
2. Select the Logical Files option.
3. Browse and add the `Evidence001_USB` folder.
4. Configure the required ingest modules and start processing.
5. Verify that all three sample files are successfully imported into Autopsy.

**Step 4: Examine Files and Metadata**

1. Select the imported files and examine their contents using the Text tab.
2. Open the File Metadata tab to inspect file paths, types, sizes, timestamps and hash values.
3. Examine the Hex tab to view the hexadecimal representation of a file.
4. Record the observations and capture relevant screenshots.

**Step 5: Maintain Forensic Notes**

Record the Case ID, Evidence ID, examiner details, date/time, data source, filenames, file sizes, metadata, hash values (if available), screenshots and examination observations.

**Step 6: Prepare Chain of Custody Form**

| Field | Details |
|---|---|
| Case ID | DF-2026-W1-001 |
| Evidence ID | Evidence #001 |
| Description | Simulated USB evidence folder |
| Received From | Authorised Lab Custodian / Simulated Source |
| Received By | Student/Examiner |
| Date/Time | Actual receipt details |
| Condition | Folder and files inspected |
| Transfer History | From, to, date, time and purpose |
| Storage | Designated evidence folder |
| Remarks | Simulated logical evidence source |

**Step 7: Prepare Sample Section 65B Documentation**

Consider a hypothetical electronic file named `secret_ledger.xlsx` for the academic exercise.

Record the following details:

1. Electronic Record: Filename, source, file path and file type.
2. Production Method: How the electronic record or copy was obtained and the software/system used.
3. Integrity Information: File size, hash value (if available) and evidence identifier.
4. Responsible Person: Details and basis of knowledge of the person responsible for the relevant system or process.
5. Certification: Include the required declaration and signature details for the historical academic exercise.

**Step 8: Final Verification**

Verify the case details, imported data source, file metadata, forensic notes, Chain of Custody form and sample certificate. Preserve relevant screenshots and document any limitations.

**Observation:**

| Item | Observation |
|---|---|
| Autopsy Version | 4.23.1 |
| Case Name | USB Evidence Examination |
| Case Number | DF-2026-W1-001 |
| Evidence Source | Evidence001_USB folder |
| Data Source Type | Logical Files |
| Files Imported | 3 text files |
| notes.txt | 91 bytes |
| readme.txt | 135 bytes |
| sample.txt | 88 bytes |
| File Type | text/plain |
| Integrity | MD5 and SHA-256 hashes displayed |
| Timestamps | Displayed as 0000-00-00 00:00:00 |
| Documentation | Chain of Custody and sample certificate prepared |

**Result:**

A forensic case was successfully created in Autopsy, and three simulated evidence files were imported and examined. Their file metadata and hash values were displayed, and the evidence-handling and electronic-record documentation were prepared.

**Conclusion:**

The practical demonstrated forensic case management, logical evidence examination, metadata analysis, evidence integrity verification and Chain of Custody documentation. It also provided an understanding of electronic-record certification through a historical Section 65B exercise.