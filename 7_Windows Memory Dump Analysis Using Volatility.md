**PRACTICAL 7: Analyse a Windows Memory Dump Using Volatility Framework**

**Aim:**

To analyse a Windows memory dump using the Volatility Framework and identify operating system information, running processes, active network connections and command history.

**Software Required:**

1. Windows operating system
2. Python 3.12.3
3. Volatility 3 Framework (Version 2.28.2)
4. Windows memory dump file (.mem)

**Procedure:**

**Part A: Downloading and Installing Volatility 3**

1. Open PowerShell and check whether Python is installed:

   `py --version`

2. Install Volatility 3 using the Python package manager:

   `py -m pip install --user volatility3`

3. Verify the installation:

   `py -m pip show volatility3`

4. Locate the Volatility executable. In this practical, it was available at:

   `C:\Users\Admin\AppData\Roaming\Python\Python312\Scripts\vol.exe`

5. Verify that Volatility is working by executing:

   `& "C:\Users\Admin\AppData\Roaming\Python\Python312\Scripts\vol.exe" -h`

   The help menu displayed Volatility 3 Framework version 2.28.2.

**Part B: Analysing the Windows Memory Dump**

**Step 1: Set the executable and memory dump paths.**

The Volatility executable and acquired memory image paths were stored in PowerShell variables.

`$vol = "C:\Users\Admin\AppData\Roaming\Python\Python312\Scripts\vol.exe"`

`$dump = "C:\Digital Forensics\DF_Practical_3\RAM_Capture\DF_LAB_RAM_20261208.mem"`

**Step 2: Identify the operating system information.**

Execute:

`& $vol -f $dump windows.info`

This command retrieves information about the operating system and kernel from the memory dump.

The output showed:
- Windows NT major version: 10
- Build number: 26100
- System architecture: 64-bit
- Number of processors: 8
- System root: C:\WINDOWS

Volatility 3 automatically identifies the required memory structures; manual profile selection is not required.

**Step 3: Extract the list of running processes.**

Execute:

`& $vol -f $dump windows.pslist`

This command displays the processes found in the memory image, along with their process IDs (PID), parent process IDs (PPID), thread counts and other details.

The output included processes such as System, Secure System, Registry, smss.exe, csrss.exe, wininit.exe, services.exe and svchost.exe.

**Step 4: Identify network connections.**

Execute:

`& $vol -f $dump windows.netscan`

This command scans the memory image for network-related objects and connection information.

It can display details such as protocol, local and remote IP addresses, port numbers, connection state and associated process IDs, where available.

**Step 5: Extract command history.**

Execute:

`& $vol -f $dump windows.cmdscan`

This command searches memory for command history structures associated with Windows command prompt sessions.

The output displayed four console processes with the status **History Not Found**, indicating that command history was not recovered for those entries.

**Step 6: Save the analysis results.**

A folder named `Results` was created to store the output:

`New-Item -ItemType Directory -Force "C:\Digital_Forensics\DF_Practical_7\Results"`

The outputs of the analysis commands were saved as text files using `Out-File`:

- `system_info.txt` – Operating system information
- `process_list.txt` – List of processes
- `network_connections.txt` – Network scan results
- `command_history.txt` – Command history results

During process-list extraction, a Unicode encoding error occurred because of special characters in the output. It was resolved by setting Python's output encoding to UTF-8:

`$env:PYTHONIOENCODING = "utf-8"`

The commands were then executed again with UTF-8 output encoding.

**Observations:**

| Analysis | Observation |
|---|---|
| OS identification | Windows NT 10, build 26100, 64-bit |
| Process list | Multiple system and user processes were identified |
| Network scan | Netscan completed successfully; results were saved |
| Command history | History Not Found for the displayed console entries |

**Result:**

The Windows memory dump was successfully analysed using Volatility 3. Operating system information and process details were extracted, network scanning was performed, and command history was examined. The analysis results were saved in separate text files.

**Conclusion:**

Volatility 3 is useful for analysing Windows memory dumps and extracting important forensic information, including operating system details, running processes, network artefacts and command history. This practical demonstrated the use of memory forensics in investigating system activities.