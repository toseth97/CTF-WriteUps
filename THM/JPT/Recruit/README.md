# TryHackMe: Recruit --- Web Challenge Write-up

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Focus](https://img.shields.io/badge/Focus-Web%20Application%20Security-blue)

A practical walkthrough of my investigation of the **Recruit** web
application on TryHackMe. The exercise covered web reconnaissance,
directory enumeration, local file disclosure, credential discovery, SQL
injection, database enumeration, and administrative access.

> **Disclaimer:** This write-up documents testing performed in the
> authorized TryHackMe lab environment only. Do not attempt these
> techniques against systems without explicit permission.

## Table of Contents

- [Lab Information](#lab-information)
- [Challenge Overview](#challenge-overview)
- [Methodology and Exploitation](#methodology-and-exploitation)
  - [1. Initial Reconnaissance](#1-initial-reconnaissance)
  - [2. Mail Directory and Credential
    Clue](#2-mail-directory-and-credential-clue)
  - [3. Local File Disclosure and HR Credential
    Discovery](#3-local-file-disclosure-and-hr-credential-discovery)
  - [4. Initial Access: HR Account](#4-initial-access-hr-account)
  - [5. SQL Injection Discovery](#5-sql-injection-discovery)
  - [6. Source-Code Review and Union-Based SQL
    Injection](#6-source-code-review-and-union-based-sql-injection)
  - [7. Administrative Access](#7-administrative-access)
- [Attack Chain Summary](#attack-chain-summary)
- [Findings Summary](#findings-summary)
- [Remediation Recommendations](#remediation-recommendations)
- [Key Takeaways](#key-takeaways)
- [Evidence Checklist](#evidence-checklist)

---

## Lab Information

---

Item Details

---

Platform TryHackMe

Room [Recruit Web
Challenge](https://tryhackme.com/room/recruitwebchallenge)

Difficulty Medium

Target IP recorded during testing `10.128.141.148`

Application Recruit

Status Completed

---

**Note:** TryHackMe target IP addresses can change between deployments.
The address above is the one recorded during this session.

## Challenge Overview

The target was a web application named **Recruit**, designed to support
HR candidate and CV management.

The objective was to investigate the application, obtain the user-level
flag, and continue through the available weaknesses to gain
administrative access and retrieve the final flag.

### Techniques encountered

- Web application reconnaissance
- Directory enumeration with Gobuster
- Review of exposed application resources and logs
- Local file disclosure through a file-handling endpoint
- Credential discovery and authenticated access
- Manual SQL injection testing
- Source-code inspection through the application's API functionality
- Union-based SQL injection and database enumeration
- Administrative access

## Methodology and Exploitation

### 1. Initial Reconnaissance

I started by browsing the target application and identifying the
available entry points. The application exposed a login interface and an
**Access API** link.

I then performed directory enumeration with Gobuster to identify
additional resources.

The enumeration revealed a `/mail` directory, which was investigated
further.

**Screenshot:** [`Screenshots/recruit 2.png`](Screenshots/recruit 2.png)

### 2. Mail Directory and Credential Clue

Inside the discovered `/mail` directory, I found a `mail.log` file.

Reviewing the log revealed the HR username, `hr`, along with a clue that
the account's password was stored in the application's `config.php`
file.

This provided a direction for further investigation of the application's
file-handling functionality.

### 3. Local File Disclosure and HR Credential Discovery

The application contained a `file.php` endpoint that accepted a `cv`
parameter. During controlled testing, I found that the parameter could
be supplied with a local `file://` URI to retrieve the application's
configuration file.

The request used during validation was:

```http
GET /file.php?cv=file://config.php HTTP/1.1
Host: 10.128.141.148
```

The response exposed application configuration details, including a
plaintext password associated with the HR account.

**Disclosed account:**

- Username: `hr`
- Password: `[REDACTED — exposed credential]`

The credential is intentionally omitted from this public write-up.

**Finding:** Arbitrary local file read / local file disclosure.

**Impact:** An attacker able to exploit this behaviour could potentially
read sensitive local application files, including configuration files
containing secrets or credentials.

**Screenshot:**
[`Screenshots/recruit 5.png`](Screenshots/recruit 5.png)

### 4. Initial Access: HR Account

I used the credentials disclosed in the configuration file to
authenticate to the HR interface.

After logging in, I reached the Candidate Applications dashboard. The
dashboard displayed candidate records, a search bar, an **Access API**
link, and the HR flag.

The flag is represented in this public write-up as:

```text
THM{LOGGED_IN_USER}
```

**Screenshot:** [`Screenshots/recruit 6.png`](Screenshots/recruit 6.png)

### 5. SQL Injection Discovery

I examined the candidate search functionality and tested how it handled
unexpected input.

Submitting a single quotation mark (`'`) caused the application to
return a MySQL syntax error. This was an initial indication that the
search functionality might be constructing SQL queries unsafely.

The error was useful evidence, but an error message alone would not be
enough to establish exploitability. I continued investigating the
application's query handling.

### 6. Source-Code Review and Union-Based SQL Injection

I used the application's API functionality to inspect the relevant
dashboard source code. Reviewing `dashboard.php` helped me understand
how the search query was constructed.

**Screenshot:** [`Screenshots/recruit 7.png`](Screenshots/recruit 7.png)

I then continued with manual SQL injection testing. During this process,
I found that the SQL comment syntax I initially tried did not work as
expected. Further testing revealed the comment syntax accepted by the
backend.

I was then able to use a **Union-Based SQL injection** approach to
enumerate database information.

The database investigation included:

1.  Identifying the relevant database table.
2.  Finding the `users` table.
3.  Extracting the administrator account credentials.

The actual password is intentionally excluded from this public report.

**Screenshot:**
[`Screenshots/recruit 7.png`](Screenshots/recruit 7.png)

**Finding:** SQL injection in the candidate search functionality,
allowing unauthorized database information disclosure.

### 7. Administrative Access

After obtaining the administrator credentials through database
enumeration, I authenticated to the administrative interface.

This provided access beyond the HR account and allowed me to retrieve
the final flag, completing the room.

**Screenshot:**
[`Screenshots/recruit 8.png`](Screenshots/recruit 8.png)

---

## Attack Chain Summary

The investigation followed this high-level sequence:

1.  Enumerated the web application and discovered additional
    directories.
2.  Found `/mail/mail.log` and identified the HR username and a
    configuration-file clue.
3.  Investigated the file-handling endpoint.
4.  Confirmed local file disclosure through the `cv` parameter.
5.  Retrieved the HR credential from the application configuration.
6.  Authenticated to the HR dashboard and obtained the user-level flag.
7.  Investigated the candidate search functionality and identified SQL
    injection.
8.  Reviewed the relevant dashboard source code through the API
    functionality.
9.  Used Union-Based SQL injection to enumerate the database and obtain
    administrator credentials.
10. Authenticated to the administrator interface and retrieved the final
    flag.

## Findings Summary

---

Finding Evidence Security impact

---

Exposed mail directory `recruit 2.png` Revealed account
and log information and a
useful
configuration-file clue

Arbitrary local file `recruit 3.png` Exposed sensitive
read application
configuration and
credentials

Plaintext credential Configuration-file Enabled access to the
storage response HR account

SQL injection Search behaviour and Enabled database
source-code review enumeration and
credential disclosure

Administrative `recruit 7.png` Enabled administrative
credential exposure authentication

---

## Remediation Recommendations

### File Handling

- Do not pass user-controlled file paths directly to file-reading
  functions.
- Restrict file access to a fixed, approved directory.
- Validate filenames against a strict allowlist.
- Reject URI schemes that are not explicitly required.
- Keep configuration files and secrets outside publicly accessible
  locations.

### Credential Management

- Do not store plaintext passwords in application source files.
- Use an appropriate secrets-management mechanism.
- Rotate credentials exposed through file disclosure.
- Use unique credentials and enforce appropriate authentication
  controls.

### SQL Injection Prevention

- Use prepared statements and parameterized queries.
- Do not concatenate untrusted input into SQL statements.
- Validate input on the server side.
- Return generic errors to users instead of exposing database syntax
  details.
- Give the application's database account only the permissions it
  requires.

### Access Control

- Enforce role-based access control on the server.
- Keep HR and administrator permissions separate.
- Check authorization for every sensitive operation and API request.
- Review authentication and access logs for suspicious activity.

## Key Takeaways

The Recruit room demonstrated how multiple weaknesses can combine into a
larger application compromise.

The local file disclosure exposed credentials that enabled HR access.
The SQL injection vulnerability then provided a route to database
enumeration and administrator credential discovery.

The exercise reinforced several practical lessons:

- Thorough enumeration can reveal useful application resources.
- Application logs may expose sensitive operational information.
- File-handling functionality requires strict validation and access
  controls.
- Source-code review can help explain unexpected application
  behaviour.
- SQL injection should be validated through evidence, not inferred
  from an error message alone.
- Clear screenshots and accurate notes make a technical report more
  useful and reproducible.

## Evidence Checklist

The repository's `Screenshots/` directory should contain:

- [ ] `recruit 2.png` --- discovered mail directory
- [ ] `recruit 3.png` --- configuration disclosure, with credentials
      redacted
- [ ] `recruit 6` --- HR dashboard and user-level flag
- [ ] `recruit 7` --- relevant SQL query/source-code evidence
- [ ] `recruit 7.png` --- administrator credential discovery, with
      password redacted
- [ ] `recruit 8.png` --- administrative access and final flag

## Conclusion

Completing Recruit provided hands-on experience with web application
reconnaissance, local file disclosure, credential discovery, SQL
injection, database enumeration, and privilege escalation.

The most important lesson was how weaknesses in file handling and
database query construction can combine with poor secret management to
expose sensitive accounts and application data.

**Room status: Completed.**

---

**Author:** Tobiloba Lawal (Toseth97)
**Room:** [TryHackMe ---
Recruit](https://tryhackme.com/room/recruitwebchallenge)\
**Evidence:** [`Screenshots/`](Screenshots/)
