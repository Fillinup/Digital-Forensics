# PRACTICAL 2

**Title:** Exploring WinHex and Hex Workshop to Analyse and Examine Various File Headers.

**Aim:**

To examine file headers using WinHex and Hex Workshop, identify file signatures through hexadecimal bytes, compare file extensions with actual content and validate the identified file formats.

**Software Required:**
1. WinHex
2. Hex Workshop
3. File signature reference

**Procedure:**

**Step 1: Prepare Evidence Samples**

1. Collect the instructor-provided sample files.
2. Assign unique Evidence IDs such as S01, S02, S03 and S04.
3. Record the filename, extension and file size.
4. Calculate the hash value (MD5/SHA-256), if available.
5. Work only on authorised copies and do not modify the original samples.

**Step 2: Examine Files Using WinHex**

1. Open WinHex.
2. Select File → Open and choose a sample file.
3. Navigate to offset 00000000 to examine the file header.
4. Observe the hexadecimal bytes in the hex pane.
5. Note the corresponding text representation, if available.
6. Record the exact byte sequence and offset.
7. Repeat the process for all sample files.

**Step 3: Examine Files Using Hex Workshop**

1. Open Hex Workshop.
2. Select and open the same sample files.
3. Navigate to offset 0.
4. Examine the hexadecimal representation of the file header.
5. Compare the observed bytes with those obtained using WinHex.
6. Record the observations and identify any differences.

**Step 4: Identify File Signatures**

Compare the observed hexadecimal bytes with a trusted file signature reference.

| Evidence ID | Filename | Observed Bytes | Likely Format |
|---|---|---|---|
| S01 | photo.png | 89 50 4E 47 0D 0A 1A 0A | PNG |
| S02 | letter.pdf | 25 50 44 46 2D | PDF |
| S03 | archive.zip | 50 4B 03 04 | ZIP |
| S04 | picture.jpg | 89 50 4E 47 0D 0A 1A 0A | PNG |

**Step 5: Validate File Formats**

1. Open an authorised working copy using an appropriate format-aware parser or viewer.
2. Check whether the file's internal structure can be read successfully.
3. Compare the supplied extension with the identified signature.
4. Record the validation result and any limitations.

For example, S04 has a `.jpg` extension, but its initial bytes match the PNG signature. This indicates a possible extension/content mismatch.

**Step 6: Capture Screenshots**

Capture useful screenshots from WinHex and Hex Workshop showing:

1. Filename and Evidence ID, wherever possible.
2. Offset column.
3. Complete signature bytes.
4. Sufficient surrounding hexadecimal data.
5. Relevant warnings or tool details.

Record the screenshot filename, examiner name, date/time and corresponding worksheet entry.

**Step 7: Prepare Practical Worksheet and Mini-Report**

For each sample, record the following details:

| Field | Details |
|---|---|
| Case ID | Unique practical ID |
| Evidence ID | S01 / S02 / S03 / etc. |
| Filename | Exact supplied filename and extension |
| File Size | Size in bytes |
| Hash | Algorithm and hash value, if available |
| Offset | Offset inspected (usually 0) |
| Observed Bytes | Exact hexadecimal sequence |
| Likely Signature | Format suggested by reference |
| Validation | Parser/tool result and checks |
| Finding | Evidence-based interpretation and limitation |

**Step 8: Separate Observation, Interpretation and Conclusion**

- Observation: Record exactly what was found. Example: At offset 0, bytes 89 50 4E 47 0D 0A 1A 0A are present.
- Interpretation: Explain what the bytes indicate. Example: The sequence matches the PNG signature.
- Validation: Record the independent check performed. Example: A PNG-aware parser successfully reads the file structure.
- Conclusion: State what is supported by the findings, including limitations.

**Step 9: Final Verification**

Verify all recorded filenames, file sizes, hashes, offsets, byte sequences, validation results and screenshots. Mention any limitations such as truncated files, malformed structures or unsupported parsers.

**Observation:**

The file signatures were examined using WinHex and Hex Workshop. The observed hexadecimal sequences were compared with standard file signatures to identify the likely formats.

In sample S04, the `.jpg` extension did not match the PNG signature found at offset 0, indicating a possible extension/content mismatch.

**Result:**

File headers of the given samples were successfully examined using WinHex and Hex Workshop, and their likely formats were identified through hexadecimal signatures and structural validation.

**Conclusion:**

The practical demonstrated how hex editors are used to examine raw file data, identify file signatures and detect possible mismatches between file extensions and actual content. It also highlighted the importance of validation, proper documentation and evidence-based conclusions.
