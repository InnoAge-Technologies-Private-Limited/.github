<div align="center">

<!-- Replace the src below with your actual logo URL once available -->
<img src="https://avatars.githubusercontent.com/u/InnoAge-Technologies-Private-Limited" alt="InnoAge Technologies Logo" width="120" />

# InnoAge Technologies Private Limited

**Empowering Businesses Through Intelligent ERP Solutions**

[![Odoo Community](https://img.shields.io/badge/Odoo-Community-875A7B?logo=odoo&logoColor=white)](https://www.odoo.com/page/community)
[![Odoo Enterprise](https://img.shields.io/badge/Odoo-Enterprise-714B67?logo=odoo&logoColor=white)](https://www.odoo.com/odoo-enterprise)
[![GitHub Org](https://img.shields.io/badge/GitHub-InnoAge--Technologies-181717?logo=github&logoColor=white)](https://github.com/InnoAge-Technologies-Private-Limited)

</div>

---

## 🏢 About InnoAge Technologies

**InnoAge Technologies Private Limited** is a professional IT services company specialising in **Odoo ERP implementation, customisation, and support**. We partner with businesses of every size — from startups to large enterprises — to design, develop, and maintain tailor-made Odoo solutions that drive operational efficiency and growth.

Our expertise spans:

- 🔧 **Odoo Community** — open-source implementations, custom module development, and integrations
- 💼 **Odoo Enterprise** — licensed deployments with advanced features, dedicated hosting, and SLA-backed support
- 🔗 **Third-party Integrations** — payment gateways, logistics, e-commerce, accounting platforms, and more
- 🚀 **Migration & Upgrades** — seamless version migrations and data transformation

---

## 📂 Repository Structure

This GitHub Organisation hosts **one or more dedicated repositories per client company**, clearly separated by Odoo edition:

```
InnoAge-Technologies-Private-Limited/
│
├── <client-slug>-odoo-community/      # Odoo Community codebase for <Client Name>
├── <client-slug>-odoo-enterprise/     # Odoo Enterprise codebase for <Client Name>
│
├── <another-client>-odoo-community/
├── <another-client>-odoo-enterprise/
│
└── .github/                           # Org-level profile, templates & guidelines (this repo)
```

### Repository naming convention

| Pattern | Edition | Description |
|---|---|---|
| `<client-slug>-odoo-community` | Community | Odoo CE modules, configs and CI for a specific client |
| `<client-slug>-odoo-enterprise` | Enterprise | Odoo EE modules, configs and CI for a specific client |

> `<client-slug>` is a short, lowercase, hyphen-separated identifier for the client company, e.g. `acme-corp`, `techwave`, `bright-retail`.

---

## 🗂️ Client Repository Index

| Client | Community Repo | Enterprise Repo | Odoo Version | Status |
|---|---|---|---|---|
| *(Coming Soon)* | — | — | — | 🔄 Planned |

> This table is updated as new client projects are onboarded. Reach out to the InnoAge team to request access to a specific client repository.

---

## 🚀 Getting Started

### Prerequisites

- **Git** ≥ 2.x
- **Python** ≥ 3.10 (for Odoo 16/17)
- **PostgreSQL** ≥ 14
- **Node.js** ≥ 16 (for Odoo asset compilation)
- An **Odoo Enterprise license** (for enterprise repositories only)

### Clone a client repository

```bash
# Community
git clone https://github.com/InnoAge-Technologies-Private-Limited/<client-slug>-odoo-community.git

# Enterprise
git clone https://github.com/InnoAge-Technologies-Private-Limited/<client-slug>-odoo-enterprise.git
```

### Install dependencies

Each repository contains its own `requirements.txt` and setup instructions in its own `README.md`. Follow the steps there to spin up a local development environment.

---

## 🛠️ Development Guidelines

1. **Branch strategy** — use `main` for production-ready code; create feature branches as `feature/<short-description>` and bug-fix branches as `fix/<short-description>`.
2. **Commit messages** — follow [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, etc.
3. **Module naming** — prefix all custom modules with the client slug to avoid conflicts, e.g. `acme_sale_extension`.
4. **Code style** — Python code must pass `flake8` and `pylint-odoo`; JavaScript must pass `eslint`.
5. **No secrets in code** — credentials, API keys, and license strings must never be committed. Use environment variables or `.env` files (always listed in `.gitignore`).
6. **Pull requests** — all changes require a PR with at least one reviewer approval before merging into `main`.

---

## 🔒 Access & Permissions

| Role | Permissions |
|---|---|
| **InnoAge Developer** | Read + Write on assigned client repos |
| **InnoAge Lead / Architect** | Admin on assigned client repos |
| **Client Stakeholder** | Read-only (on request) |
| **External Contributor** | Per-PR collaboration (on invitation) |

Repository access is managed by the InnoAge DevOps team. Contact **devops@innoage.in** to request access.

---

## 📋 Issue & Project Tracking

We use **GitHub Issues** and **GitHub Projects** for task tracking within each repository:

- 🐛 **Bug** — unexpected behaviour in a live or staging environment
- ✨ **Enhancement** — new feature or improvement request
- 📖 **Documentation** — docs update needed
- 🔄 **Migration** — version upgrade tasks

Use the issue templates provided in each repository to file reports consistently.

---

## 🤝 Contributing

We welcome contributions from InnoAge team members and, where permitted, from client technical teams. Please read the **[CONTRIBUTING.md](.github/CONTRIBUTING.md)** (coming soon) for our full contribution workflow, code review checklist, and testing requirements.

---

## 📞 Contact & Support

| Channel | Details |
|---|---|
| 🌐 **Website** | [www.innoage.in](https://www.innoage.in) |
| 📧 **General Enquiries** | info@innoage.in |
| 🛠️ **Technical Support** | support@innoage.in |
| 👨‍💻 **DevOps / Repo Access** | devops@innoage.in |
| 📍 **Location** | India |

---

<div align="center">

© 2024 **InnoAge Technologies Private Limited** · All rights reserved

*Built with ❤️ on Odoo*

</div>
