# Full Stack Developer

I build and operate web systems end to end — from React/TypeScript front ends and Node.js APIs to Linux servers, security hardening, and the legacy PHP sites that still run real businesses.

---

## Work Highlights

_Company work. Names and source code are withheld; only the engineering is described._

### Internal Groupware Rebuild

Replaced a long-running legacy PHP groupware with a new stack while the whole company kept using it every day.

**Engineering notes**
- Kept the screens and fields people already knew, but redesigned what sat underneath: permissions, department codes, approval rules, and data constraints.
- Modeled multi-step approval lines with delegated approvers, staged states before final sign-off, and automatic handling of approvals left open across month boundaries.
- Separated leave balance deduction from approval state so attendance data no longer depended on how a document moved through the approval line.
- Built re-runnable migration from the legacy database and file storage into the new schema, refreshed from fresh production dumps before cutover.
- Cut over to a dedicated VPS with office-IP-only access, Let's Encrypt, scheduled DB and file backups, and a DNS switch that changed only the A record so mail kept flowing.
- Wrote an internal design-token and interaction guide and applied it across the app.

`React` `TypeScript` `Node.js` `MySQL 8` `Nginx` `Linux VPS`

---

### In-House Web Platform

A company-owned web platform designed so that data access rules are enforced by the database, not just by application code.

**Engineering notes**
- Enforces access boundaries with PostgreSQL Row-Level Security policies, so a missed `WHERE` clause cannot expose rows the caller should not see.
- Splits database roles by duty (application vs. background worker) with least-privilege grants.
- Ships versioned SQL migrations with a verification command that checks schema, policies, and grants in multiple modes.
- Runs secret scanning on every change and documents each false positive by fingerprint, reason, and scope instead of renaming code to silence the scanner.
- Holds deployment behind explicit gates until the target environment and standards document are signed off.

`TypeScript` `Hono` `PostgreSQL 18` `Row-Level Security` `Gitleaks`

---

### Korean AI Phone Agent (R&D)

Research toward a self-hosted Korean voice agent that can handle inbound phone consultations.

**Engineering notes**
- Splits the system into a training engine, audio preprocessing (silence trimming and segmentation), and a dialogue engine.
- Puts licensing first: every dataset carries rights metadata, and training is blocked by default when commercial-use rights are missing.
- Excludes non-commercial-licensed datasets and toolkits from the pipeline so the result stays usable in a commercial product.
- Evaluates local LLMs (Ollama) for on-premise inference where call data should not leave the network.

`Python` `Speech Processing` `LLM` `Ollama`

---

### Ad Conversion & Lead Pipeline

Server-side integration that feeds qualified consultations back to an ad platform so campaigns optimize for real leads.

**Engineering notes**
- Matches conversions by internal lead IDs, so no personal data (names, phone numbers) is sent to the ad platform.
- Uses an outbox table and a separate sender, staged dormant with zero sends until credentials and test events are verified.
- Automatically attributes leads to individual ads by enriching combined tracking tokens.
- Diagnosed long-running workers whose network connections went stale and caused delayed syncs and false failure alerts.

`Node.js` `TypeScript` `Meta Conversions API` `Google Sheets API` `Queue / Worker`

---

## What I Do

**Legacy site operations**
- Maintain a portfolio of production websites on PHP (Gnuboard, EUC-KR and UTF-8), shared hosting, FTP/SFTP.
- Handle PHP version upgrades, SSL renewal and reinstallation, spam cleanup, and responsive conversions without breaking existing forms and CRMs.
- Reverse-engineer PHP sites into static HTML / Astro / React builds.

**Server & security**
- Operate Linux VPS environments: Nginx, SSH key-only access, fail2ban, Let's Encrypt, scheduled backups, DNS cutovers.
- Run web-shell and vulnerability sweeps across sites, contain incidents with reversible, zero-downtime changes first.

**Automation**
- Browser automation and regression testing with Playwright.

---

## Stack

### Core

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Hono](https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-24C8D8?style=flat-square&logo=tauri&logoColor=white)

### Languages

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=111111)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=111111)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Lua](https://img.shields.io/badge/Lua-2C2D72?style=flat-square&logo=lua&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=databricks&logoColor=white)

### Frontend / Web

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=flat-square&logo=jquery&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-433E38?style=flat-square)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)

### Backend / Platform

![Spring](https://img.shields.io/badge/Spring-6DB33F?style=flat-square&logo=spring&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Gnuboard](https://img.shields.io/badge/Gnuboard-555555?style=flat-square)
![Discord.js](https://img.shields.io/badge/Discord.js-5865F2?style=flat-square&logo=discord&logoColor=white)
![discord.py](https://img.shields.io/badge/discord.py-5865F2?style=flat-square&logo=discord&logoColor=white)

### Infra / Security

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=111111)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Let's Encrypt](https://img.shields.io/badge/Let's_Encrypt-003A70?style=flat-square&logo=letsencrypt&logoColor=white)
![fail2ban](https://img.shields.io/badge/fail2ban-B22222?style=flat-square)
![Gitleaks](https://img.shields.io/badge/Gitleaks-1F2937?style=flat-square)
![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

### Integrations / AI

![Meta](https://img.shields.io/badge/Meta_Conversions_API-0467DF?style=flat-square&logo=meta&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?style=flat-square&logo=googlesheets&logoColor=white)
![Gemini API](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)

### Mobile

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-F05138?style=flat-square&logo=swift&logoColor=white)

### Game Development

![Unreal Engine](https://img.shields.io/badge/Unreal_Engine-0E1128?style=flat-square&logo=unrealengine&logoColor=white)
![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white)

### Testing / Automation

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)

### Design

![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white)
![Adobe Photoshop](https://img.shields.io/badge/Photoshop-31A8FF?style=flat-square&logo=adobephotoshop&logoColor=white)
![Adobe Illustrator](https://img.shields.io/badge/Illustrator-FF9A00?style=flat-square&logo=adobeillustrator&logoColor=white)
![Adobe Premiere Pro](https://img.shields.io/badge/Premiere_Pro-9999FF?style=flat-square&logo=adobepremierepro&logoColor=white)
![Adobe After Effects](https://img.shields.io/badge/After_Effects-9999FF?style=flat-square&logo=adobeaftereffects&logoColor=white)

### Tools

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)

---

## How I Work

- Find where production actually serves from before touching a file, then verify with a real request.
- Back up first, prefer changes that can be undone with one file, and keep services up while fixing them.
- Keep the original content and behavior intact when redesigning — nothing gets quietly dropped.
- Treat AI output as a draft and keep facts tied to their sources.
