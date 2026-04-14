![CTF](https://img.shields.io/badge/CTF-Web%20Exploitation-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)
![Vulnerability](https://img.shields.io/badge/Vulnerability-RCE-red)

# 🔐 TimeTracker – Flagyard CTF Writeup

> Exploiting a Remote Code Execution (RCE) vulnerability caused by unsafe dynamic function calls in a web application.

---
✍️ Author

Sagar Ali
Cybersecurity Student | CTF Player

## 📌 Challenge Info

| Field       | Value |
|------------|------|
| Platform   | Flagyard |
| Category   | Web Exploitation |
| Difficulty | Easy |
| Vulnerability | Remote Code Execution (RCE) |

---

## 🎯 Objective

Analyze the application, identify vulnerabilities, and exploit them to retrieve the flag.

---

## 🚪 Initial Access

The application presented a login page.  
After reviewing the source code, authentication was found to rely on **hardcoded credentials**.

> ⚠️ Credentials are intentionally hidden.

After login, access to internal functionality was obtained.

---

## 🔎 Vulnerability Analysis

A critical vulnerability exists in the `process_data` endpoint:

```php
$processor($data);
🚨 Issue
User controls function name (processor)
User controls argument (data)
No validation is applied

➡️ Leads to Remote Code Execution

---
💥 Exploitation

By passing a system function, arbitrary commands can be executed:

/index.php?action=process_data&processor=<function>&data=<command>
✅ RCE Confirmation
id
→ uid=1000 gid=1000 groups=1000
🖥️ Post Exploitation

After gaining command execution:

Enumerated system directories
Accessed application files
Located sensitive data
🔍 Finding the Flag
find / -name flag.txt
→ /app/flag.txt
🏁 Flag
flag{REDACTED}
<img width="1581" height="224" alt="TimeTracker" src="https://github.com/user-attachments/assets/61d906c5-c08a-4ee2-8fa2-00600f4e5514" />


Add screenshots in the screenshots/ folder

Login page
RCE proof (id command)
Flag output
🧠 Key Takeaways
Never execute user-controlled function names
Avoid hardcoded credentials
Always validate and sanitize inputs
Restrict access to sensitive endpoints
🛡️ Mitigation
Replace dynamic execution with strict whitelisting
Implement secure authentication
Validate all user inputs
Disable dangerous PHP functions if not required
