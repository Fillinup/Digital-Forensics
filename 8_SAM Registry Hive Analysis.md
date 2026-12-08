**PRACTICAL 8: Analyse SAM Registry Hive Using Registry Explorer and Identify User SID**

**Aim:**

To analyse the Windows SAM (Security Account Manager) registry hive using Registry Explorer, examine local user account information and identify the SID (Security Identifier) of the current Windows user.

**Software Required:**

1. Windows operating system
2. Registry Explorer
3. PowerShell
4. SAM registry hive

**Procedure:**

**Step 1: Export the SAM Registry Hive**

1. Open PowerShell with administrator privileges.
2. Create a folder to store the registry hive.
3. Export the SAM hive using the following command:

   `reg.exe save HKLM\SAM "C:\Digital Forensics\DF_Practical_8\Registry_Hives\SAM"`

4. The SAM hive is saved for forensic examination.

**Step 2: Open Registry Explorer**

1. Launch Registry Explorer.
2. Select File → Load Hive.
3. Browse to the exported SAM hive.
4. Select the SAM file and click Open.
5. The registry tree is displayed in the left panel.

**Step 3: Navigate to User Account Information**

Expand the following registry path:

`SAM → Domains → Account → Users`

This key contains subkeys representing local user accounts. Each account is identified by a Relative Identifier (RID).

**Step 4: Identify the Username and RID**

1. Navigate to:

   `SAM → Domains → Account → Users → Names`

2. Examine the available usernames.
3. The account `Admin` was identified.
4. Under the Users key, the corresponding account subkey `000003E9` was located.

The hexadecimal value `000003E9` represents the decimal RID `1001`.

**Step 5: Examine the User Registry Key**

Select the `000003E9` subkey.

Registry Explorer displays the associated values in the right panel, including:

- F
- V
- ResetData
- UserTile
- ForcePasswordReset
- SupplementalCredentials
- UserPasswordHint

These values contain account-related information stored in the SAM hive.

**Step 6: Identify the Complete User SID**

Open PowerShell and execute:

`whoami /user`

The command displays the current Windows username and its Security Identifier (SID).

The output obtained was:

- Username: `hp-proobook\admin`
- SID: `S-1-5-21-1897249124-1985526411-4098081607-1001`

**Step 7: Verify the RID**

The last component of the SID is the RID.

The decimal RID `1001` was converted into hexadecimal using:

`'{0:X}' -f 1001`

Output: `3E9`

This matches the SAM registry subkey `000003E9`, confirming the account mapping.

**Observations:**

| Parameter | Observed Value |
|---|---|
| Username | Admin |
| Computer Name | hp-proobook |
| SID | S-1-5-21-1897249124-1985526411-4098081607-1001 |
| RID (Decimal) | 1001 |
| RID (Hexadecimal) | 000003E9 |
| Registry Path | SAM\Domains\Account\Users\000003E9 |

**Result:**

The SAM registry hive was successfully loaded and examined using Registry Explorer. The local user account `Admin` was identified, and its RID was found to be `1001` (hexadecimal `000003E9`). The complete user SID was obtained using the Windows `whoami /user` command and verified against the RID in the SAM hive.

**Conclusion:**

The SAM registry hive stores information about local Windows user accounts. Registry Explorer helps examine this information, while the SID uniquely identifies a user account. The practical demonstrated how to identify a user's RID and verify the corresponding SID through registry analysis.