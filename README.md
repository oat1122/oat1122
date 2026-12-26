<img src="./hero.svg" alt="Nutthawut Phosrithong, Lead Developer. ERP, AI and SEO for Thai SMEs." width="100%" />

<p align="center">
  <a href="https://oat1122.github.io/Nutthawut/"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="mailto:nutthawut1.pho@gmail.com"><b>Email</b></a> &nbsp;·&nbsp;
  Bangkok, Thailand 🇹🇭
</p>

## Hi, I'm Nutthawut 👋

I build the software small businesses run on. For about a year and a half I've worked across two Bangkok companies at the same time: **Thana Plus**, a custom apparel manufacturer, and **SEO Prime**, a search marketing agency.

At Thana Plus I lead a three-person dev team. I plan the architecture, write a lot of the code, and look after the servers once it's live. My favourite part is sitting with the people who'll use a system, seeing the spreadsheet they've been fighting with, and replacing it with something better.

Most of that work lives in private repos, so here's the tour.

## 🏭 Systems that run the business

The ERP covers **10 modules** and is used by **around 40 people every day**.

| System | What it does | Built with |
|:--|:--|:--|
| **Factory ERP** | Takes a custom clothing order from sales, through the worksheet, to the production floor | Laravel, React, MySQL, now also Next.js and NestJS |
| **CRM** | Grades customers A to D and tells sales who to call today | Next.js, NestJS, Drizzle |
| **Accounting** | Quotations, invoices and receipts, with PDFs that render Thai properly | Next.js, Drizzle, MariaDB |
| **Stock** | Barcode scanning on mobile, job reservations and a 3D warehouse map | Next.js, NestJS, Three.js |
| **Executive dashboard** | Shows management where jobs and money are right now | Next.js, NestJS, Recharts |
| **SEO reporting** | Client reports and a shared workspace for the agency team | Next.js, Prisma, Socket.IO |

## 🤖 AI that does a real job

I use AI where it takes repetitive work off someone's plate.

- **A company AI hub.** Chat, document search (RAG) and content tools in one place. It can answer questions from ERP data, and Postgres enforces what each role is allowed to see. Go, Python, Next.js, pgvector and NATS.
- **A content pipeline.** Articles go from draft to live site without anyone copying and pasting.
- **Our own model gateway.** Open models running on cloud GPUs, shared with the team through a gateway written in Rust.
- **Cost controls.** Token usage is logged per job, with daily limits to keep the bill predictable.

```mermaid
flowchart LR
  A[Topic] --> B[AI hub writes<br/>article and images]
  B --> C[Commit to<br/>the site's repo]
  C --> D[GitHub Actions<br/>builds the site]
  D --> E[Live page]
```

## 🔎 SEO, from the code up

I treat SEO as an engineering problem first. That means static or server-rendered HTML, one clear search intent per page, clean canonicals and sitemaps, structured data, sensible internal links, and images that don't wreck the loading time. I also work on how content gets found in AI search, not just the classic results page.

These are live, so have a look:

| Site | What it is | Framework |
|:--|:--|:--|
| [thanaplus.com](https://thanaplus.com) | Main company site | Next.js |
| [thanaplusgarment.com](https://thanaplusgarment.com) | CUTSIDE, clothing production for brands | Astro |
| [thanaplusshirt.com](https://thanaplusshirt.com) | YOUR TEE, custom T-shirts | Astro |
| [thanaplusfactory.com](https://thanaplusfactory.com) | Dusit Garment Works, factory catalogue | Astro |
| [tnpshirt.com](https://tnpshirt.com) | Shirt and uniform order planner | Astro |
| [seoprime-th.com](https://seoprime-th.com) | SEO agency site, rebuilt from WordPress | Astro |

**Google PageSpeed performance, October 2026**

| Site | Mobile | Desktop |
|:--|:-:|:-:|
| thanaplusshirt.com | **98** | **100** |
| thanaplusgarment.com | **96** | **100** |

Both scored 100 for accessibility, best practices and SEO.

I've also built websites for clients beyond Thana Plus, including a clinic and a chemical company.

## 🧰 What I work with

![TypeScript](https://img.shields.io/badge/TypeScript-14202b?style=flat-square&logo=typescript)
![Go](https://img.shields.io/badge/Go-14202b?style=flat-square&logo=go)
![Python](https://img.shields.io/badge/Python-14202b?style=flat-square&logo=python)
![PHP](https://img.shields.io/badge/PHP-14202b?style=flat-square&logo=php)
![Rust](https://img.shields.io/badge/Rust-14202b?style=flat-square&logo=rust&logoColor=ffb454)

![Next.js](https://img.shields.io/badge/Next.js-14202b?style=flat-square&logo=nextdotjs)
![React](https://img.shields.io/badge/React-14202b?style=flat-square&logo=react)
![Astro](https://img.shields.io/badge/Astro-14202b?style=flat-square&logo=astro)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-14202b?style=flat-square&logo=tailwindcss)
![NestJS](https://img.shields.io/badge/NestJS-14202b?style=flat-square&logo=nestjs&logoColor=E0234E)
![Laravel](https://img.shields.io/badge/Laravel-14202b?style=flat-square&logo=laravel)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14202b?style=flat-square&logo=postgresql)
![MySQL](https://img.shields.io/badge/MySQL-14202b?style=flat-square&logo=mysql)
![Docker](https://img.shields.io/badge/Docker-14202b?style=flat-square&logo=docker)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-14202b?style=flat-square&logo=githubactions)
![Linux](https://img.shields.io/badge/Linux_VPS-14202b?style=flat-square&logo=linux)

## ☕ Say hello

Got a process that's held together by spreadsheets and chat messages? I'd love to hear about it: **[nutthawut1.pho@gmail.com](mailto:nutthawut1.pho@gmail.com)**
