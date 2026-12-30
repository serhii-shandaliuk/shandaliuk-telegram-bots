# Livewire security hole: find out if your website is affected

> Originally published at [https://shandaliuk.dev/en/blog/news-livewire-critical-flaw-website-update-1230/](https://shandaliuk.dev/en/blog/news-livewire-critical-flaw-website-update-1230/) by [shandaliuk.dev](https://shandaliuk.dev/).

News 30 Dec 2026 Author: [Serhii Shandaliuk](https://shandaliuk.dev/en/) Updated 30 Dec 2026

## What happened

Livewire's developers disclosed a critical vulnerability on 29 December 2026 and shipped a corrected release, 4.4.14. Their software is used in Laravel websites and internal business systems. Because of the bug, someone without any login could execute code on the server, look through database records and see how the application is configured.

The problem sits in releases from 4.3.2 up to 4.4.13. If you are on 3.x, or on anything from 4.0.0 to 4.3.1, this bug does not touch you. The developers' notice does not say if it has already been abused.

## What it means for your firm

Nothing changes for you if your site or system works without Livewire, or if it runs 3.x. You are unlikely to see the name while using the site, so the answer has to come from the person who built it or looks after it.

You are at risk where a vulnerable release is installed and outsiders can open a list divided into pages (the WithPagination feature). Think of a catalogue, an order history or a client account area. Password protection does little when anybody is free to register.

For an owner, the main worry is data. Your database may hold client contacts and orders, and the configuration may contain passwords for email and other services.

## What to do now

- **Write to your developer.** Find out if Livewire is part of any of your systems and what release is running today. The command composer show livewire/livewire gives the answer.

- **Update a vulnerable system.** It needs 4.4.14 or later. The developers give no other way to protect it, so please do not put this off.

- **Request confirmation in writing.** It should name the system, the installed release and the day of the update.

- **Try the site afterwards.** Open lists, forms and the client login to make sure they still work.

- **Change the keys if you suspect an attack.** This covers the APP_KEY plus any database, email and external service passwords kept in the configuration. Replacing the APP_KEY means people must log in again and encrypted data must be re-encrypted, so talk it through with your developer first.

- **Name a responsible person.** Write down who follows urgent updates in your firm and whom to call when the next arrives.

**Author:** Serhii Shandaliuk, a programmer in Warsaw. I automate business processes and build CRM systems. Updated 30 Dec 2026.

A short news item in my own words. See the sources for the exact terms.

## Sources

1. [Livewire (GitHub Security Advisory)](https://github.com/livewire/livewire/security/advisories/GHSA-cj62-77f8-5j8p)

1. [Laravel News](https://laravel-news.com/livewire-rce-vulnerability)

---

Originally published at [https://shandaliuk.dev/en/blog/news-livewire-critical-flaw-website-update-1230/](https://shandaliuk.dev/en/blog/news-livewire-critical-flaw-website-update-1230/). More on [shandaliuk.dev](https://shandaliuk.dev/).
