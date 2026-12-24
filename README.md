<p><img src="assets/header.svg" width="640" alt="Yusuf Latipov, Full-Stack Developer"></p>

**React · React Native · TypeScript · Node.js**

I'm a full-stack developer based in Tashkent, Uzbekistan. I build web and mobile products end to end: the interface, the API behind it, and the database underneath.

I have been writing software for about two years, mostly through independent and team projects. My recent work is a multi-app marketplace with a NestJS backend, a React web app and a React Native mobile app. I'm looking for a team where I can work on real products, get my code reviewed, and keep growing as an engineer.

## Technical skills

| Area | Technologies |
| :-- | :-- |
| **Frontend** | React, React Native (Expo), TypeScript, JavaScript, HTML5, CSS3, Tailwind CSS |
| **Backend** | Node.js, NestJS, Express, REST APIs, Python (FastAPI) |
| **Data** | PostgreSQL, Prisma, Redis |
| **Testing** | Vitest, Jest, Supertest |
| **Tools** | Docker, Git, GitHub, GitHub Actions |

Each of these is used in at least one project I have worked on. Several of those projects are private, and I'm happy to walk through them in an interview.

## Featured projects

### Bazora: marketplace platform

*Private repositories · in active development*

A marketplace for buyers and sellers, built as three applications that share one REST API: an Android and iOS app, a web app with seller and admin areas, and the backend.

- Sign-in with one-time codes, and separate admin authentication with multi-factor login
- Product catalog, cart, orders, returns, reviews and group buying
- Seller accounts, admin moderation, chat, short videos and live streams
- PostgreSQL schema managed through Prisma migrations, with automated tests in all three applications

**Stack:** NestJS, Prisma, PostgreSQL, React, React Native (Expo), TypeScript, Docker<br>
**My role:** I built it from scratch as the only developer, covering the backend, web and mobile apps, database and Docker setup. AI agents wrote most of the code under my direction, as described [below](#ai-assisted-development).

### AI Home Visualizer

*Private repository · team project*

A Telegram bot and mini app that shows how a room would look with different materials and finishes. Image jobs run through a queue, and a separate Python service detects objects in the photo.

**Stack:** NestJS, PostgreSQL, Prisma, Redis (BullMQ), React, Python (FastAPI), Docker<br>
**My role:** main contributor, working with one other developer

### [DevShip](https://github.com/LatipovYusuf444/devship)

A command-line tool that makes pushing a feature branch safer. It scans for secrets, runs the project's checks, merges the base branch, and pushes only if everything passes. It has no runtime dependencies, and its tests run on Windows, macOS and Linux.

**Stack:** Node.js, Git, GitHub Actions<br>
**My role:** sole developer, working with AI coding agents

### [Tripzyy](https://github.com/LatipovYusuf444/Tripzyy)

A flight search and booking interface connected to an external airline booking API. It covers one-way, round-trip and multi-city search, fare comparison and passenger details, in Uzbek, Russian and English. Online payment is not connected yet.

**Stack:** React, TypeScript, Tailwind CSS, Axios · [Live site](https://tripzyy.vercel.app/)

## AI-assisted development

I use **Claude Code** and **OpenAI Codex** in my daily work, and I prefer to be open about it.

| Activity | How I use AI agents |
| :-- | :-- |
| **Architecture** | Discussing options and trade-offs before I decide on an approach |
| **Implementation** | Writing code from requirements that I define |
| **Code review** | Getting a second look at changes before they are merged |
| **Debugging** | Narrowing down causes and testing possible fixes |
| **Refactoring** | Restructuring existing code in small steps |
| **Testing** | Drafting test cases and finding gaps in coverage |

**What is mine and what is AI-assisted.** In my recent projects, AI agents write most of the code, and I don't present it as written by hand. My part is to set the requirements, make the product and technical decisions, and review the result: what was changed, where, and how it works. I take responsibility for what gets merged.

Commits made with Claude Code usually carry a `Co-Authored-By: Claude` line. In the Bazora repositories, that is most of them. My older repositories don't record this consistently, so a missing line there doesn't mean that no AI was used.

## Contact

- Email: [Ylatipov007@gmail.com](mailto:Ylatipov007@gmail.com)
- Telegram: [@YusufDev_Uz](https://t.me/YusufDev_Uz)
