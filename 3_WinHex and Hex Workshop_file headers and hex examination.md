# PRACTICAL 3

**Title:** File Header Identification and Hexadecimal Examination Using WinHex.

**Aim:**

To examine file headers using WinHex, identify file formats through hexadecimal signatures (magic numbers), and detect mismatches between file extensions and actual file contents.

**Software Required:**

WinHex 21.9, Windows 10/11.

**Procedure:**

**Step 1: Prepare Sample Files**

1. Create a folder named `Header_Analysis` to store the sample files.
2. Collect the following files for examination:
   - Out_1.png
   - Unit_2.pdf
   - Assignment_2.zip
   - photo.jpg
3. Record their filenames, extensions and file sizes.

**Step 2: Open Files in WinHex**

1. Launch WinHex 21.9.
2. Select File → Open.
3. Browse to the sample files and open them individually.
4. Observe the hexadecimal values displayed on the left and their ASCII representation on the right.
5. Start examining each file from offset `00000000`.

**Step 3: Examine the PNG File**

1. Open `Out_1.png` in WinHex.
2. Examine the first eight bytes at offset `00000000`.
3. Observe the signature:

   `89 50 4E 47 0D 0A 1A 0A`

4. Identify the file format as PNG.

**Step 4: Examine the PDF File**

1. Open `Unit_2.pdf`.
2. Examine the initial hexadecimal bytes.
3. Observe the signature:

   `25 50 44 46 2D`

4. Its ASCII representation is `%PDF-`, confirming the PDF format.

**Step 5: Examine the ZIP File**

1. Open `Assignment_2.zip`.
2. Examine the first four bytes.
3. Observe the signature:

   `50 4B 03 04`

4. Identify the file format as ZIP.

**Step 6: Detect File Extension Mismatch**

1. Open `photo.jpg` in WinHex.
2. Examine the first eight bytes at offset `00000000`.
3. Observe:

   `89 50 4E 47 0D 0A 1A 0A`

4. These bytes match the PNG signature, although the filename has a `.jpg` extension.
5. Record the mismatch between the file extension and actual header signature.

**Step 7: Record and Document Findings**

1. Record the observed hexadecimal signatures and identified formats.
2. Compare the file extensions with their actual signatures.
3. Capture screenshots showing the filename, hexadecimal values and ASCII representation.
4. Preserve the original sample files without modifying them.

**Observation:**

| Evidence ID | Filename | Header Signature | Identified Format |
|---|---|---|---|
| S01 | Out_1.png | 89 50 4E 47 0D 0A 1A 0A | PNG |
| S02 | Unit_2.pdf | 25 50 44 46 2D | PDF |
| S03 | Assignment_2.zip | 50 4B 03 04 | ZIP |
| S04 | photo.jpg | 89 50 4E 47 0D 0A 1A 0A | PNG (extension mismatch) |

**Result:**

Four sample files were successfully examined using WinHex. Their file formats were identified through hexadecimal signatures, and a mismatch was detected in `photo.jpg`, whose header indicated PNG content.

**Conclusion:**

The practical demonstrated the use of WinHex for hexadecimal file examination and identification of file formats using magic numbers. It also highlighted that file extensions alone cannot reliably determine the actual format of a file.