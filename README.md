# Database security audit of a desktop app

A security test of a demo stock-management app and its MySQL database, written up in the style of a professional audit.

**Team of 3, EPITA, 2025. My role: security tester.**

## Findings

| # | Vulnerability | CWE | CVSS 3.1 | Severity |
|---|---|---|---|---|
| 1 | Database password in a plain-text settings file | CWE-260 | 8.6 | High |
| 2 | Master password readable inside the program | CWE-256 | 7.3 | High |
| 3 | SQL injection in the login form | CWE-89 | 8.0 | High |
| 4 | Unencrypted traffic to the database | CWE-419 | 7.8 | High |
| 5 | System commands accepted through an input field | CWE-78 | 8.8 | High |
| 6 | Crash on oversized input (buffer overflow) | CWE-120 | 9.2 | Critical |

The scores are the team's own assessments.

## How the weaknesses connect

```mermaid
flowchart LR
    A["Read master password<br/>from the program"] --> B["SQL injection<br/>in the login"] --> C["Logged in<br/>without a password"] --> D["Run system commands<br/>in the connectivity check"]
    E["Read settings file"] --> F["Connect directly<br/>to the database"]
```

Each problem is serious alone, but together they let an attacker go from a locked app to running commands. The second path avoids the app completely.

## A closer look: SQL injection

The login placed the user's input directly inside the query:

```sql
SELECT priv FROM users WHERE username="USERNAME" AND password="PASSWORD"
```

Entering `admin"#` as the username closes the text early, and `#` turns the rest into a comment. The database only sees:

```sql
SELECT priv FROM users WHERE username="admin"
```

The password is never checked.

**Fix:** use a parameterised query, so that input is always treated as data and never as part of the command:

```sql
SELECT priv FROM users WHERE username = ? AND password = ?
```

## Recommended fixes

| # | Fix |
|---|---|
| 1 | Move database access to a separate server, so the app never holds the password |
| 2 | Store a hash made with a password algorithm such as Argon2, not the password itself |
| 3 | Use parameterised queries |
| 4 | Encrypt the connection to the database with TLS |
| 5 | Accept only valid IP addresses, and do not pass input to a system shell |
| 6 | Check the length of every input, and use safe string functions |

Fixes 1 and 2 share a lesson: anything stored inside a desktop app can be read by the person who has it.

## Method

1. **Discovery:** Nmap scan, which showed MySQL open on port 3306
2. **Static analysis:** Detect It Easy, to read text stored in the program
3. **Traffic analysis:** capturing the database traffic, then changing it with Echo Mirage
4. **Reporting:** a CWE reference, a CVSS score and an explanation for each finding

*The app was a demo provided for the course. No real system was tested, and no passwords are shown here.*
