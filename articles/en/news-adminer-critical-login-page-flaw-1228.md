# Critical Adminer vulnerability: update to version 6.3.4

> Originally published at [https://shandaliuk.dev/en/blog/news-adminer-critical-login-page-flaw-1228/](https://shandaliuk.dev/en/blog/news-adminer-critical-login-page-flaw-1228/) by [shandaliuk.dev](https://shandaliuk.dev/).

News 28 Dec 2026 Author: [Serhii Shandaliuk](https://shandaliuk.dev/en/) Updated 28 Dec 2026

## What happened

Version 6.3.4 of Adminer came out on 25 December 2026 and repairs a critical vulnerability. Adminer is a web program for working with databases. Because of an error on its sign-in screen, someone with no account could launch their own code on the server.

The issue concerns 6.3.3 and older releases. Its developers scored it 9.8 out of 10 and published a working attack example together with the description. According to The Hacker News, nobody had publicly reported attacks on live sites by the time its article appeared.

Docker has an additional problem. As of 25 December 2026, the latest tag of the official image was still leading to 6.3.2, a vulnerable release.

## What it means for your firm

Without Adminer on your servers, this news changes nothing for you. It is still worth checking: developers often keep such a page open for quick access to a database, and the owner may be unaware of it.

A complex password offers no protection here, as the program verifies it too late. Working only with MySQL is no guarantee either, because the PostgreSQL driver needed for the attack may have been installed along with PHP.

Certain server settings are required, so the attack will not succeed everywhere. The consequences are serious, though: in the Docker variant, an intruder can modify Adminer itself and gather the database passwords of all its users.

## What to do now

- Find out from whoever runs your site or server whether Adminer is on it. They should also search for copies stored under different file names.

- Request an update to 6.3.4 for every copy. When the program is no longer needed, deleting it is easier.

- With Docker, confirm the version within the running container and do not rely on the tag name.

- When an immediate update is impossible, restrict access to the sign-in screen at network or web server level.

- If that screen was reachable from the internet, get the access logs reviewed. The word sslkey in the user name field is a suspicious sign.

- In that case, also check the Adminer files against the originals. Updating does not reverse changes someone has already made. Should you find traces of interference, replace the database passwords.

Release 6.3.4 also corrects another error, linked to importing MySQL and MariaDB database copies, which is one more reason to update.

**Author:** Serhii Shandaliuk, a programmer in Warsaw. I automate business processes and build CRM systems. Updated 28 Dec 2026.

A short news item in my own words. See the sources for the exact terms.

## Sources

1. [Adminer (GitHub Security Advisory)](https://github.com/vrana/adminer/security/advisories/GHSA-ppcf-545x-q33p)

1. [Forethreat](https://forethreat.com/news/adminer-preauth-rce-ghsa-ppcf-545x-q33p/)

---

Originally published at [https://shandaliuk.dev/en/blog/news-adminer-critical-login-page-flaw-1228/](https://shandaliuk.dev/en/blog/news-adminer-critical-login-page-flaw-1228/). More on [shandaliuk.dev](https://shandaliuk.dev/).
