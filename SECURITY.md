# Security

If you find a security problem in awterm, please tell us privately first, so it can be fixed before others can use it.

**How to report:** use [Report a vulnerability](https://github.com/aishwaryawambule/awterm-releases/security/advisories/new)
on this repository (GitHub's private reporting; only the maintainer sees it). Please don't open a public issue for it.

Please include:

- the awterm version (`awterm --version`) and your system (macOS, Linux distribution, or Windows with WSL);
- what you did, what happened, and what an attacker could do with it;
- the steps to see it happen, if you have them.

You'll get a reply within a week. When it is fixed, the release notes say so, and you are thanked there unless you'd
rather not be named.

**Supported versions:** fixes go into the latest release. Update with the install command in the [README](README.md).

Examples of what counts: a way for a downloaded model, a file or a server's reply to run commands or change your terminal,
an API key leaking into a log or a notification, the installer accepting a file that doesn't match `SHA256SUMS`, or the
API relay accepting calls from another user on the same computer.
