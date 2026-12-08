**Aim:** To acquire the volatile memory (RAM) of an authorised system using FTK Imager, verify the acquired image and document the acquisition process.

**Software Required:** FTK Imager, Windows OS, and a separate storage drive with sufficient free space.

**Procedure:**

1. **Understand Volatile Memory:** RAM stores temporary data such as running processes, network connections, command history and possible fragments of documents or credentials. It is volatile because its contents are lost after shutdown or restart. Therefore, acquisition must be performed while the system is running.

2. **Pre-Acquisition Preparation:** Obtain written lab authorisation and identify the target system. Record the case ID, evidence ID, hostname, system details, OS, logged-in user (if authorised), date, time and time zone.

3. **Prepare Storage:** Connect a designated evidence drive with sufficient free space. Prefer a separate destination drive instead of saving the memory image on the system being investigated.

4. **Launch FTK Imager:** Start FTK Imager using the approved lab procedure and required privileges. Note the installed tool version.

5. **Start RAM Acquisition:** Locate the memory capture option supported by the installed version (commonly available under the File menu or acquisition workflow). Select the destination drive and enter the case details, examiner name and output filename.

6. **Perform Acquisition:** Start the acquisition and allow it to complete without interruption. Observe the progress and record any warnings or errors.

7. **Verify Output:** Confirm that the memory image exists, is non-zero and is saved at the correct location. Calculate its SHA-256 hash using an approved tool, if supported, and preserve any acquisition or verification logs.

8. **Document Results:** Record the output filename, file size, destination path, acquisition status, elapsed time, hash value and any errors or deviations.

9. **Preserve Evidence:** Protect the original memory image, maintain custody records and create a separate working copy for further analysis.

**Observation:**

| Parameter | Observation |
|---|---|
| Case / Evidence ID | Actual lab IDs |
| Target Host | Actual hostname |
| Examiner | Student name |
| Date and Time | Actual acquisition time with time zone |
| Tool Version | FTK Imager version |
| Output Filename | Actual filename |
| File Size | Actual size |
| Hash | SHA-256 value, if calculated |
| Acquisition Status | Successful / Failed |
| Errors | Actual errors, if any |

**Result:** Volatile memory acquisition was performed using FTK Imager, and the generated output was checked and documented.

**Conclusion:** RAM acquisition helps preserve temporary digital evidence that may disappear after shutdown. However, the acquisition process itself changes the live system, and a memory image does not guarantee that every artefact is captured or establish who operated the system.
