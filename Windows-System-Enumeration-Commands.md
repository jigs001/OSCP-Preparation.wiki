Get Windows Version:

**Command Line (CMD):**

**Command:** `systeminfo | findstr /B /C:"OS Name" /C:"OS Version"`

**Sample Output:**

![image](https://github.com/user-attachments/assets/dca705ee-4c18-46a7-8df7-6adfee82e157)

**PowerShell:**

**Command:** `Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, ServicePackMajorVersion, OSArchitecture`

**Sample Output:**

![image](https://github.com/user-attachments/assets/245a5bbb-6f95-47cd-9d26-359510bf5ac8)

