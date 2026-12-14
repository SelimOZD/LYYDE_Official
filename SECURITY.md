# Security policy

LYYDE is closed-source commercial software. The source is not public, but security reports
are welcome and taken seriously.

## Reporting a vulnerability

**Please do not open a public issue for a security problem.**

Email **ewwanivo@gmail.com** with:

- what the issue is and what it affects (installer, plugin, account, website, licence keys);
- the steps to reproduce it;
- your Windows and FL Studio versions;
- whether you are willing to be credited.

You will get an acknowledgement, and an update when the issue is fixed. There is no bug
bounty; credit is given in the release notes if you want it.

## What is in scope

- The LYYDE installer and the VST3 plugin.
- The licence and account service behind sign-in and key activation.
- The website and its checkout links.

## What is out of scope

- FL Studio itself, Image-Line plugins, or Windows — report those to their vendors.
- The fact that the installer is not code-signed yet. It is a known limitation: Windows shows
  "unknown publisher", and the buyer instructions say so.
- Denial of service from your own machine or network.
