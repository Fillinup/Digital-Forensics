**PRACTICAL 6: Capture and Analyse HTTP Traffic Using Wireshark**

**Aim:**

To capture and analyse network traffic using Wireshark and examine HTTP requests and responses to understand communication between a client and a web server.

**Software Required:**

1. Windows operating system
2. Wireshark 5.0.0 (64-bit)
3. Active internet connection
4. Wi-Fi network interface

**Procedure:**

**Step 1: Download and Install Wireshark**

1. Download the Wireshark installer for Windows (64-bit).
2. Run the installer and follow the installation wizard.
3. Complete the installation and launch Wireshark.
4. The Wireshark Network Analyzer interface appears.

**Step 2: Select the Network Interface**

1. Open Wireshark.
2. The available network interfaces are displayed on the home screen.
3. Select the **Wi-Fi** interface to capture wireless network traffic.
4. Double-click the interface to start capturing packets.

**Step 3: Capture Network Traffic**

1. After starting the capture, Wireshark begins displaying network packets in real time.
2. Generate network activity by accessing internet services.
3. Wireshark captures packets exchanged between the system and other network devices.
4. The packet list displays information such as packet number, time, source, destination, protocol, length and details.

**Step 4: Stop the Packet Capture**

1. Allow the capture to run until sufficient packets are collected.
2. Click the red Stop button on the toolbar.
3. The captured packets remain available for analysis.

**Step 5: Apply the HTTP Display Filter**

1. Locate the display filter bar at the top of the Wireshark window.
2. Enter the following filter:

   `http`

3. Press Enter.
4. Wireshark displays packets identified as HTTP traffic, making it easier to examine HTTP requests and responses.

**Step 6: Analyse HTTP Requests and Responses**

1. Select an HTTP packet from the packet list.
2. Examine the packet details in the middle panel.
3. Observe the HTTP request method, requested resource and response status.
4. The captured traffic included the following requests:

   - `GET /generate_204 HTTP/1.1`
   - `GET /connecttest.txt HTTP/1.1`

5. The corresponding responses included:

   - `HTTP/1.1 204 No Content`
   - `HTTP/1.1 200 OK`

6. The packet details and packet bytes can also be examined to understand the structure and contents of the captured communication.

**Step 7: Examine Packet Details**

Wireshark provides three main sections:

1. **Packet List:** Displays all captured packets with their source, destination, protocol and length.
2. **Packet Details:** Displays the decoded protocol information, including Ethernet, IP, TCP and HTTP fields.
3. **Packet Bytes:** Displays the hexadecimal and ASCII representation of the selected packet.

**Step 8: Save the Captured Traffic**

The captured network traffic can be saved using:

File → Save As

Select the `.pcapng` format and save the capture file for future examination.

**Observations:**

| Parameter | Observation |
|---|---|
| Network Interface | Wi-Fi |
| Wireshark Version | 5.0.0 (64-bit) |
| Captured Protocols | TCP, DNS, TLS, UDP and HTTP |
| Display Filter | `http` |
| HTTP Request Methods | GET |
| Requested Resources | `/generate_204`, `/connecttest.txt` |
| HTTP Response Codes | 204 No Content, 200 OK |
| Capture Format | PCAPNG |

**Result:**

Network traffic was successfully captured and analysed using Wireshark. The HTTP display filter was applied to identify HTTP requests and responses. GET requests and corresponding HTTP response codes were examined along with packet details and hexadecimal data.

**Conclusion:**

Wireshark is an effective network protocol analyser used for capturing and examining network traffic. This practical demonstrated live packet capture, protocol filtering and HTTP request-response analysis, which are useful for network troubleshooting and digital forensic investigations.