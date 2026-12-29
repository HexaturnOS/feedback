<p align="center"><img src=".github/assets/banner.png" alt="HexaturnOS — build and publish your own applications on your own server" width="100%"></p>

# HexaturnOS — reports

This repository collects reports for HexaturnOS and its applications — HexaturnDrive, HexaturnNotes and HexaturnDevLab: bugs, ideas and questions.

HexaturnOS is an operating system for developers: it takes care of the server so you can focus on your applications.

We do not recommend it for important production systems — it comes without warranty. Keep copies of important data outside the server too.

**Before you write, read [what we accept](CONTRIBUTING.md)** — one page: which reports we take, which files, and what we close at once.

## Where to report what

- **A bug in the system** — [a new report](../../issues/new/choose), the “Bug report — HexaturnOS” form. First look at the [known issues](KNOWN-ISSUES.md) and search whether somebody has already reported it.
- **A bug in an application** — [a new report](../../issues/new/choose), the form with the application's name: “Bug report — HexaturnDrive”, “— HexaturnNotes” or “— HexaturnDevLab”. Each report gets the application's label, so you can [search one application's reports](../../labels).
- **An idea** — [a new report](../../issues/new/choose), the “Idea” form (it asks whether it is for the system or an application), or a conversation in [Discussions](../../discussions) when you want to talk it over first.
- **A question, help, showing your own server** — [Discussions](../../discussions).
- **A security vulnerability — never in public.** Report it privately: [“Report a vulnerability”](../../security/advisories/new) in this repository or by e-mail to security@hexaturnos.org; more in [SECURITY.md](SECURITY.md).

## The report file from the panel

Your server's panel makes a small file that tells us the most: the versions of the system and its packages, the hardware, what did not pass in the latest compatibility test and the errors of the last 2 hours — with “Report this problem”, from half an hour before the matter. The server's name, accounts, addresses, e-mails, keys and disks' serial numbers are removed from it, and the names of pools, machines, shares and applications from outside the catalogue are replaced with stand-ins.

1. **System → System state → “Report a problem…”** — or **“Report this problem”** next to what the problem is about: an alert, a failed task, a compatibility test check with an error or a warning, or a failed update in the Update history.
2. Add what you were doing before it happened and click “Add the description to the file”.
3. The window shows **the whole file** before it goes anywhere, and the list of what was removed from it: the server's name, accounts, IP and MAC addresses, e-mails, passwords, keys, disks' serial numbers and the names of pools, machines, shares and applications from outside the catalogue (stand-ins). The names of applications from the catalogue stay — review the file before you send it.
4. “Has anyone reported it already?” searches the reports here — if you find the same thing, add to that report instead of opening a new one.
5. “Copy the report and open the bug form” copies the report file and opens the bug form here already filled in: the title, the version, what happened, what you were doing and the hardware. Paste the report into “Report file contents” (Ctrl+V; on a phone, press and hold, then Paste), review it all and submit it from your own account. When the clipboard does not work, the window shows the report selected — copy it by hand.

**The full system state** (“Add the full system state” in the same window: the whole compatibility test report with its logs and every error of the last 24 hours or 7 days) is not for a public report — do not attach it here. When we need it, we ask for it in the report and say how to send it privately.

The server sends nothing by itself — you send the file. To “Could this be a security vulnerability?” answer “Yes, it may”, and the window leads to the security contact instead of here.

**No archives and no programs:** we close a report with one at once and do not open the file ([what we accept](CONTRIBUTING.md#files)).

Do not paste passwords, keys or your server's addresses.
