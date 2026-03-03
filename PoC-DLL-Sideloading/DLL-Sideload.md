> # Bypass AntiVirus technique
> ### DLL Sideloading

---
> ### Executive Summary
Bypass Windows Defender AV on Windows by exploiting the file library search order in Windows.

Execution environment:
- Windows 10
- Kali Linux
  
Tools used:
- PE-Bear
- ProcessMonitor
- xdbg debugger
- msfvenom
- metasploit-framework

---
## 1. Overview
### 1.1 DLL Search Order
On Windows systems, when an application is executed and requires specific DLL libraries, the operating system follows a mechanism known as the DLL Search Order to locate and load the required libraries.

If SafeDllSearchMode is <b>disabled</b>, the DLL search order is as follows:

- The directory from which the application was loaded (the directory containing the executable file).

- The Current Working Directory (CWD).

- The System directory (System32).

- The 16-bit System directory (System).

- The Windows directory.

- The directories listed in the PATH environment variable.

When SafeDllSearchMode is <b>enabled</b> (default configuration), the DLL search order changes to:

- The directory from which the application was loaded (the directory containing the executable file).

- The System directory (System32).

- The 16-bit System directory (System).

- The Windows directory.

- The Current Working Directory (CWD).

- The directories listed in the PATH environment variable.

![](images/DLL-SearchOrder.png)

### 1.2 DLL Sideloading
DLL side-loading is a technique that exploits Windows' search for DLL files for applications to load hacker-controlled DLLs with the same filename as the DLLs the application needs.

### 1.2 How to Antivirus detect suplicous program
Antivirus software typically relies on a multi-layered detection engine.
Many modern AV solutions apply a scoring system (e.g., 0–100) to evaluate the likelihood that a program is malicious. The higher the score, the greater the level of suspicion.

![](images/scoreAV.png)

### AV's scoring criteria
#### Signature-based
- Traditional detection method based on known malware patterns.

- Match file hash (MD5 / SHA1 / SHA256) against malware databases

- Static byte-pattern matching

- Known malicious strings or hardcoded indicators

- Detection of known packers commonly used by malware

#### Behavior-based
- Creation of suspicious files or processes

- Process injection into other processes

- Execution from unusual directories (e.g., Temp, AppData)

- Downloading files from the Internet

- Modifying registry keys (especially persistence-related keys)

- Creating scheduled tasks or services

- Abnormal parent-child process relationships

<b>To bypass AV, you need to minimize the number of points according to its criteria. </b>

### 1.3 How to find a pair of DLL sideloads
- Check which DLL the application is using.
- Check the function called when the application loads the DLL file.
- Try inserting a messagebox to print a message into that function.

If the application runs and displays a messagebox, it proves that DLL sideloading is possible for this application and DLL file pair.

---

## 2. Proof of Concept

### 2.1 Find a pair DLL-Sideload
Use Process Monitor to check what DLLs GUP.exe loads.
![](images/processmonitor.png)

Here, we see that GUP.exe loads a DLL named libcurl.dll. And the order displayed looks like Windows is searching for the DLL file in a search order.

Let's try creating a fake DLL file with the same name, libcurl.dll, and then run GUP.exe again.
![](images/error-function.png)

When using a dummy DLL file, it loads successfully but reports an "unable to start correctly" error, meaning the DLL file is not running correctly. It doesn't include the same functions as the original DLL. Therefore, to check which functions the original DLL uses, use the PE-bear tool.

![](images/PETool.png)

Here we see that the original DLL file contains four functions that need to be loaded for GUP.exe. Next, we need to identify which function is being used.

Use the xdbg debugger tool to determine which functions GUP will call.
![](images/debug.png)

The function loaded by GUP.exe has been identified.

### 2.2 Custom Messagebox in curl_easy_init function

```
void* __cdecl curl_easy_init(void)
{
    MessageBoxA(
        NULL,
        "This DLL is Side-Loaded.",
        "Success",
        MB_OK | MB_ICONINFORMATION
    );

    return NULL;
}
```
Copy the newly built DLL file into the GUP.exe folder, along with the gup.xml file (the file containing the GUP configuration).
![](images/test1.png)

And execute GUP.exe will return a MessageBox
![](images/test2.png)

### 2.3 Custom payload connect C2
Create payload with msfvenom
![](images/createPayload.png)

Custom function

![](images/customfunction.png)

And when GUP is executed. A new session meterpreter will be created
![](images/executed.png)

---
### 3. Demo PoC
[Watch video demo](https://youtu.be/IPLsn02-A5I)

---
# Repository Structure

```
PoC-DLL-Sideloading/
│
├── DLL-Sideload.md
└── images/
    └── *.png

```

