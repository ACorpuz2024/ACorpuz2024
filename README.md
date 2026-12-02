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
  <img src="https://skillicons.dev/icons?i=azure,nextjs,react,ts,nodejs,githubactions,github,vscode&perline=8" alt="Azure, Next.js, React, TypeScript, Node.js, GitHub Actions, GitHub, VS Code">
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

Every app follows the same security-first pattern. Only signed-in members of the school tenant can get in, and tokens never reach the browser.

```mermaid
flowchart LR
    U["👩‍🏫 Staff / 🎓 Students"] -->|Sign in| E["Microsoft Entra ID<br/>school tenant only"]
    E --> W["Next.js app<br/>server-first rendering"]
    W --> B["Backend-for-Frontend<br/>tokens stay on the server"]
    B --> C{"Access checks<br/>1. Microsoft sign-in<br/>2. School domain<br/>3. Allow-list<br/>4. Active account"}
    C -->|Pass| D[("Azure Cosmos DB")]
    G["GitHub Actions CI/CD"] -.deploys.-> W
```

| | |
|---|---|
| 🔐 **Security** | Tenant-restricted sign-in, signed HttpOnly session cookies, layered server-side checks |
| ⚙️ **Delivery** | GitHub → GitHub Actions → Azure Static Web Apps |
| 💴 **Cost** | Built to run on Azure free tiers |

---

## Systems I've built for my school

> 🔒 These are internal school systems, so the code is private. **I'm happy to show any of them in a live demo. Just email me.**

### 🗂️ School operations
| System | What it does |
|---|---|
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
| **Career Guidance** | Career planning app for students, with email notifications |
| **Transcript Converter** | Turns Japanese 調査書 records into English IBDP transcript PDFs |

---

## Current focus

- 📅 Moving timetabling and curriculum management off spreadsheets
- 🤖 Using AI-assisted development to deliver faster without cutting corners on security
- 🏫 Leading digital transformation and digital citizenship (情報モラル) at MOIS

---

## Contact

Glad to connect with educators and school IT teams working on Microsoft 365 and Azure, or to give a walkthrough of any system above.

[![Email](https://img.shields.io/badge/Email-a--corpuz--74%40hs.city--saitama.ed.jp-0B1F3A?style=for-the-badge&logo=microsoftoutlook&logoColor=white)](mailto:a-corpuz-74@hs.city-saitama.ed.jp)
