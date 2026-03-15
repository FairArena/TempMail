<p align="center">
  <img src="https://fra.cloud.appwrite.io/v1/storage/buckets/697b974d001a7a80496e/files/697b9764002453409e98/view?project=69735edc00127d2033d8&mode=admin" alt="FairArena Logo" width="140" height="140">
</p>

---

<p align="center">
  <strong>Modern full-stack platform for fair and transparent skill assessment</strong>
</p>

---

# TempMail - Professional Temporary Email Service

<!--
  README TEMPLATE

  Instructions:
  1. Replace all [Placeholders] with your specific project details.
  2. Uncomment and fill in the sections relevant to your project.
  3. Remove these instruction comments before publishing.
-->

<p align="center">
  <!-- <img src="./path/to/your/logo.png" alt="Logo" width="150" height="150"> -->
</p>

<p align="center">
  <strong>A modern, secure, and user-friendly temporary email service built with FastAPI and powered by the mail.tm API.</strong>
</p>

<p align="center">
  <!-- Add your Badges here (e.g., License, Version, CI/CD Status) -->
  <!-- <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License"> -->
</p>

<p align="center">
  <a href="#features">Features</a> •
  <a href="#tech-stack">Stack</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#documentation">Docs</a>
</p>

---

## 🚀 Overview

TempMail provides disposable, professional-looking temporary email addresses instantly. It targets developers, privacy-conscious users, and testers who need ephemeral inboxes to avoid spam and protect their primary email. The service offers a clean web interface and a small REST API backed by FastAPI and the mail.tm integration.

---

## ✨ Features

- **Instant Email Creation**: Generate unique, professional temporary email addresses on demand.
- **Dark/Light Theme**: Modern UI with theme switching capability.
- **Responsive Design**: Works seamlessly on desktop and mobile devices.
- **Real-time Messages**: Fetch and display incoming emails instantly with auto-refresh.
- **Secure & Private**: No persistent data storage; accounts are ephemeral and anonymous.
- **RESTful API**: Programmatic access for creating accounts and fetching messages.

---

## 🛠 Tech Stack

| Category | Technology | Description |
|----------|------------|-------------|
| **Frontend** | HTML, CSS, Vanilla JavaScript | Lightweight UI with responsive design and theme support |
| **Backend** | FastAPI (Python) | ASGI web framework powering the API endpoints |
| **Server** | Uvicorn | ASGI server used for development and deployment |
| **API** | mail.tm | External temporary email provider used for mailbox management |
| **Libraries** | requests, tenacity | HTTP client and retry utilities for robust API calls |
| **Containerization** | Docker / docker-compose | Optional container deployment for easy hosting |

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.8 or higher**
- **pip** (Python package installer)
- **Docker** (optional, for containerized deployment)

### Installation (local, using virtualenv)

1. **Clone the repository**
  ```bash
  git clone https://github.com/fairarena/TempMail.git
  cd TempMail
  ```

2. **Create and activate a virtual environment**
  ```powershell
  python -m venv .venv
  .\.venv\Scripts\Activate.ps1
  ```

3. **Install dependencies**
  ```bash
  python -m pip install --upgrade pip
  python -m pip install -r Code/requirements.txt
  ```

4. **Run the application**
  ```bash
  cd Code
  python -m uvicorn app:app --reload
  ```

5. **Open in browser**
  ```text
  http://127.0.0.1:8000
  ```

### Docker (Recommended)

```bash
# Build and run with Docker Compose
docker-compose up --build
```

---

## 📁 Project Structure

```text
.
├── Code/               # FastAPI backend and static frontend files
├── scripts/            # Utility scripts for the project
├── styles/             # CSS styles used by the frontend
└── README.md
```

---

## 📚 Documentation

- [API Endpoints](Code/app.py)
- [Demo pages and docs](Code/README.md)

---

## 🤝 Contributing

Contributions are welcome — please follow the standard fork/branch/PR workflow.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -m "Add feature"`)
4. Push to your branch and open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Saksham Goel**

- GitHub: https://github.com/fairarena

<p align="center">
  <sub>Built with ❤️ by the FairArena Team</sub>
</p>
