# Hi, I'm Sajjad Mohammadi 👋

Backend developer based in **Zanjan, Iran**, with nearly 5 years of experience building web applications with **Laravel** and **PHP**.

I work with **Docker** and **Redis** in my day-to-day development, and I'm building **[TeronX](https://teronx.com)**. On the frontend side, I also work with **React**, **Vue**, and **Next.js** when a project calls for it.

## 🚀 Featured Projects

### [Clinic Booking & CRM API](https://github.com/Teon54/clinic-booking-api)
[![tests](https://github.com/Teon54/clinic-booking-api/actions/workflows/tests.yml/badge.svg)](https://github.com/Teon54/clinic-booking-api/actions/workflows/tests.yml)

Production-style REST API for dental & beauty clinics, built with **Laravel 13**:
online appointment booking plus a lightweight patient CRM. Sanctum token auth with
role-based access (admin / doctor / receptionist / patient), Redis-backed availability
caching with version-key invalidation, three-layer double-booking prevention
(row lock + overlap check + unique index), a gateway-agnostic payment layer shaped
after ZarinPal, and queued reminders. Ships with Docker Compose
(nginx + PHP-FPM + queue worker + MySQL + Redis) and 27 PHPUnit tests.

### [ستاره (Setareh) — Gym Management CRM](https://github.com/Teon54/setareh-gym)
[![CI](https://github.com/Teon54/setareh-gym/actions/workflows/ci.yml/badge.svg)](https://github.com/Teon54/setareh-gym/actions/workflows/ci.yml)

Persian (RTL) gym management platform built with **Next.js 16, React 19, TypeScript,
Prisma and PostgreSQL**: members, membership plans and lifecycle, payments, an
installable member PWA, and fingerprint access-control synchronization with a
background worker for the access-sync queue, expiry checks and device health.
Includes real screenshots, architecture docs and a Vitest test suite, all checked
by CI on every push.

### [Iranian Validators](https://github.com/Teon54/iranian-validators)
[![Tests](https://github.com/Teon54/iranian-validators/actions/workflows/tests.yml/badge.svg)](https://github.com/Teon54/iranian-validators/actions/workflows/tests.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/Teon54/iranian-validators/blob/main/LICENSE)

Zero-dependency **PHP 8.1+** package for the Iranian data every local backend ends up
checking by hand: national code (mod-11 checksum), mobile numbers (normalizes
`+98` / `0098` forms), IBAN / Sheba (ISO 13616 mod-97 + bank code), bank cards
(Luhn + bank name from BIN) and postal codes — plus Persian/Arabic digit conversion,
since users type `۰۹۱۲…` into your forms. 53 tests, CI across PHP 8.1–8.4,
bilingual README.

## 🛠 Tech Stack

- **Backend:** PHP · Laravel
- **Tools & Infrastructure:** Docker · Redis · Git · GitHub Actions
- **Frontend:** React · Vue · Next.js · JavaScript · TypeScript

## 🔗 Links

- 🌐 Website: [teronx.com](https://teronx.com)
- 💼 Ponisha: [ponisha.ir/profile/teon54](https://ponisha.ir/profile/teon54)
- 💼 LinkedIn: [sajjad-mohammadi](https://linkedin.com/in/sajjad-mohammadi-7b3851299)
- 📷 Instagram: [@sajad._.024](https://instagram.com/sajad._.024)
