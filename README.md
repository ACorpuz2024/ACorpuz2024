<p align="center">
  <img src="./banner.svg" alt="Argel Davis Corpuz — Teacher and ICT Lead at MOIS" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Microsoft%20Showcase%20School-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" alt="Microsoft Showcase School">
  <img src="https://img.shields.io/badge/MIEE-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" alt="Microsoft Innovative Educator Expert">
  <img src="https://img.shields.io/badge/IB%20DP%20Business%20Management-1E3A5F?style=for-the-badge" alt="IB DP Business Management">
</p>

## About

I lead ICT at **Saitama City Omiya International Secondary School (MOIS)**, where I also teach Language Acquisition and IB DP Business Management.

I design and build **internal school systems** that replace paper forms, Excel workbooks and manual workflows. I also run the school's Microsoft 365 and Azure environment, along with its security.

さいたま市立大宮国際中等教育学校にて、英語・IB DP ビジネスの授業と ICT 統括を担当しています。紙・Excel 中心の校務を、安全なクラウドアプリへ移行する取り組みを進めています。

---

## Technology

<p>
  <img src="https://skillicons.dev/icons?i=azure,nextjs,react,ts,vite,tailwind,nodejs,dotnet,githubactions,github,vscode&perline=11" alt="Azure, Next.js, React, TypeScript, Vite, Tailwind CSS, Node.js, .NET, GitHub Actions, GitHub, VS Code">
</p>

![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-0078D4?logo=microsoft&logoColor=white)
![Azure Static Web Apps](https://img.shields.io/badge/Azure%20Static%20Web%20Apps-0078D4?logo=microsoftazure&logoColor=white)
![Cosmos DB](https://img.shields.io/badge/Azure%20Cosmos%20DB-0078D4?logo=microsoftazure&logoColor=white)
![Microsoft 365](https://img.shields.io/badge/Microsoft%20365-D83B01?logo=microsoft&logoColor=white)
![Teams](https://img.shields.io/badge/Microsoft%20Teams-6264A7?logo=microsoftteams&logoColor=white)
![Power Apps](https://img.shields.io/badge/Power%20Apps-742774?logo=powerapps&logoColor=white)
![Power Automate](https://img.shields.io/badge/Power%20Automate-0066FF?logo=powerautomate&logoColor=white)

---

## How my apps are built

Every app follows the same security-first pattern. Only signed-in members of the school tenant can get in, permissions are enforced on the server, and tokens never reach the browser.

```mermaid
flowchart LR
    U["👩‍🏫 Staff / 🎓 Students"] -->|Sign in| E["Microsoft Entra ID<br/>school tenant only"]
    E --> W["Web app<br/>Next.js or React + Vite"]
    W --> B["Server API<br/>BFF / Azure Functions<br/>tokens stay on the server"]
    B --> C{"Access checks<br/>1. Microsoft sign-in<br/>2. School domain<br/>3. Allow-list<br/>4. Active account"}
    C -->|Pass| D[("Azure Cosmos DB")]
    G["GitHub Actions CI/CD"] -.deploys.-> W
```

| | |
|---|---|
| 🔐 **Security** | Tenant-restricted sign-in, signed HttpOnly session cookies, layered server-side checks |
| ⚙️ **Delivery** | GitHub → GitHub Actions → Azure Static Web Apps |
| 💴 **Cost** | Built to run on Azure free tiers |
| 🧱 **Reusable foundation** | My own **Azure School App Starter**: separate student and staff portals and APIs, deny-by-default authorization, Bicep infrastructure, and unit, integration and Playwright tests |

---

## ⭐ Featured: BM EdgeAI

**An AI-powered study partner for IB Diploma Programme Business Management.**

Students get feedback on their answers within seconds, written in the IB's own terms (command terms, markbands and mark schemes). The app tracks where each student loses marks by unit, skill and command term, then has AI write new practice questions aimed at those weak points. Teachers stay in control of every mark.

![React](https://img.shields.io/badge/React-18-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Azure Functions](https://img.shields.io/badge/Azure%20Functions-v4-0062AD?logo=azurefunctions&logoColor=white)
![Cosmos DB](https://img.shields.io/badge/Azure%20Cosmos%20DB-0078D4?logo=microsoftazure&logoColor=white)
![Entra ID](https://img.shields.io/badge/Sign--in-Microsoft%20Entra%20ID-0078D4?logo=microsoft&logoColor=white)
![Tests](https://img.shields.io/badge/tests-1%2C556%20passing-2ea44f)

---

## Systems I've built for my school

> 🔒 These are internal school systems, so the code is private. **I'm happy to show any of them in a live demo. Just email me.**

### 🗂️ School operations
| System | What it does |
|---|---|
| **English Dept Calendar** | Scheduling hub for the English department: timetables, lessons, unit plans and calendar sync |
| **ICT Asset Management** | Tracks school devices and equipment, with role-based access |
| **Student Activity Approval** | Replaces the paper 公欠願 (activity absence) approval process with an online workflow |
| **Student Hub** | One sign-in page where students find the school apps they're allowed to use |

### 🎓 Teaching & assessment
| System | What it does |
|---|---|
| **Exam Monitor** | Students join by QR code; the teacher sees every screen in one panel during tests |
| **MOIS English** | English practice app with a teacher view of student activity and accuracy |
| **LAP Workspace** | An all-in-one space for the Language Acquisition Projects course |

### 🧭 Student support & records
| System | What it does |
|---|---|
| **Career Guidance** | Tracks university applications across students, teachers and admins (now being migrated to .NET) |
| **Transcript Converter** | Turns Japanese 調査書 records into English IBDP transcript PDFs |

---

## Beyond school

Projects I build outside my school role, for clients and as products.

| Project | What it is |
|---|---|
| **Business CRM** *(client project)* | Desktop CRM for Windows and Mac, built as one Avalonia (.NET) app, with updates pushed to installed copies |
| **Shipping Line Monitor** *(demo)* | Vessel monitoring and logging dashboard for a shipping operations team |
| **BusFlow** *(in planning)* | Japanese-first, map-first bus information platform for web, Android and iOS |

---

## Current focus

- 📅 Building an AI timetabling app to replace weeks of manual timetable checking, and moving curriculum management off spreadsheets
- 🤖 Using AI-assisted development to deliver faster without cutting corners on security
- 🏫 Leading digital transformation and digital citizenship (情報モラル) at MOIS

---

## Contact

Glad to connect with educators and school IT teams working on Microsoft 365 and Azure, or to give a walkthrough of any system above.

[![Email](https://img.shields.io/badge/Email-a--corpuz--74%40hs.city--saitama.ed.jp-0B1F3A?style=for-the-badge&logo=microsoftoutlook&logoColor=white)](mailto:a-corpuz-74@hs.city-saitama.ed.jp)
