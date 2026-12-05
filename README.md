# NovaBank | Authentication training lab

Apprentice • Python 3.9+ • No external dependencies

A fictional banking portal inspired by [PortSwigger's 2FA simple bypass lab](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass). This is an independent teaching application, not PortSwigger code.

## Run locally

Download or Clone and extract the ZIP, then open a terminal in `novabank-lab`:

```sh
python3 app.py
```

On Windows use `py -3 app.py` instead. Visit http://127.0.0.1:8000. If port 8000 is busy, use `python3 app.py --port 8001` and adjust the URL. Stop with Ctrl+C. Restarting clears all sessions. No database, Docker, or pip installation required.


## Student challenge

NovaBank requires a password and a security code. You have your own account and the password for a fictional target account, but not its mailbox. Access the target dashboard without completing the security code step. Capture the lab flag and document your ## Git cloning



| Account | Username | Password | Mailbox |
|---|---|---|---|
| Your account | alex | AlexLab123! | Available |
| Target account | jordan | JordanLab456! | Unavailable |

Use Burp Suite > Proxy > Open browser. Visit the local URL, keep interception off while browsing, and inspect HTTP history. Investigate the normal login flow with your own account first. Record session and redirect behavior. Then investigate the target account. The flag appears only when the target dashboard is accessed without completing verification.

## Deliverables

- Screenshots of normal login and the target's verification screen.
- Redacted HTTP evidence of the vulnerability, including response status.
- Flag and explanation of the authentication state mistake.
- Business impact and recommended server-side fix.
- Retest evidence against the corrected version.

For a corrected comparison, stop the application and start `python3 app.py --fixed` (or use a separate port). Log in again; old sessions will not carry over.

