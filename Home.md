# AlphaDrive Wiki

Welcome to the **AlphaDrive Wiki** — the documentation hub for AlphaDrive, a lightweight, self-hosted file manager built for simplicity, speed, and easy deployment on Linux VPS servers.

---

## 🚀 What is AlphaDrive?

AlphaDrive is a modern, self-hosted cloud drive and file-sharing application designed to run efficiently on small VPS servers and standalone deployments.

It combines a clean web interface with a lightweight backend, local filesystem storage, SQLite metadata, and a single compiled binary.

### Core principles

- **Lightweight** — designed to run on low-resource VPS hardware.
- **Self-hosted** — your files stay on infrastructure you control.
- **Simple deployment** — no Node.js runtime, external database server, or heavy container stack required.
- **Fast** — Go backend with streaming file operations.
- **Private by default** — authentication and filesystem isolation are built into the application.
- **Easy sharing** — create public links for files and folders with optional passwords and expiry.

---

## 📚 Documentation

Use the pages below to learn how to install, configure, operate, and maintain AlphaDrive.

### 🖥️ Deployment & Setup

- **Self-Hosting & VPS Deployment**  
  Install AlphaDrive on a Linux VPS, configure it, run it with systemd, and put it behind Caddy or Nginx.

- **Configuration**  
  Learn about AlphaDrive's server settings, data directories, environment variables, and runtime options.

### 📁 Using AlphaDrive

- **File Management**  
  Learn how to upload, download, organize, move, rename, preview, and delete files and folders.

- **Trash & Restore**  
  Understand how deleted files are handled, restored, or permanently removed.

- **Public Sharing**  
  Create public file and folder links, configure expiry and password protection, revoke links, and use public downloads.

### 🔐 Administration & Security

- **Authentication & Users**  
  Manage the administrator account, passwords, sessions, and user access.

- **Security**  
  Understand AlphaDrive's authentication, authorization, CSRF protection, filesystem isolation, share security, and secure deployment recommendations.

- **CLI Reference**  
  Reference commands such as `serve`, `create-user`, `reset-password`, `backup`, `doctor`, and `version`.

### 💾 Maintenance & Recovery

- **Backup & Disaster Recovery**  
  Create backups, verify them, restore AlphaDrive, and prepare for server failures.

- **Upgrades & Migrations**  
  Safely upgrade AlphaDrive binaries and handle database migrations.

- **Troubleshooting**  
  Diagnose common installation, configuration, permission, storage, and runtime problems.

---

## 🏗️ Architecture

AlphaDrive intentionally keeps its production architecture small:

```text
Internet
   │
   ▼
Caddy / Nginx
   │
   ▼
AlphaDrive
   │
   ├── SQLite
   │
   └── Local Filesystem
```

The application uses:

- **Backend:** Go
- **HTTP:** Go `net/http`
- **Database:** SQLite
- **Frontend:** HTML, CSS, and vanilla JavaScript
- **Storage:** Local filesystem
- **Deployment:** Standalone binary + systemd
- **Reverse proxy:** Caddy or Nginx

The production runtime does not require a separate Node.js server or external database service.

---

## ⚡ Key Features

- File and folder management
- Drag-and-drop uploads
- Streaming downloads
- Trash and restore
- Permanent deletion
- File information
- Image, video, audio, PDF, and text/code previews
- Public file sharing
- Public folder sharing
- Custom or generated share slugs
- Optional share passwords
- Configurable share expiry
- Share revocation
- Multi-file ZIP downloads
- VPS filesystem storage overview
- CLI administration tools
- Built-in diagnostics
- Native backup and restore tooling
- Responsive desktop and mobile interface
- Linux `amd64` and `arm64` builds

---

## 💻 Quick Start

For a complete production installation, use the **Self-Hosting & VPS Deployment** documentation rather than treating this as a development setup.

A typical source build looks like:

```bash
go build -ldflags "-s -w" -o alphadrive ./cmd/alphadrive
```

Create the first administrator:

```bash
ALPHADRIVE_PASSWORD="YourStrongPassword" ./alphadrive create-user --username admin --admin=true
```

Start AlphaDrive:

```bash
./alphadrive serve
```

For production, run AlphaDrive as an unprivileged systemd service and place it behind a reverse proxy with HTTPS.

---

## 🛠️ CLI

AlphaDrive includes operational tooling in the same binary:

```text
alphadrive serve
alphadrive create-user
alphadrive reset-password
alphadrive backup
alphadrive doctor
alphadrive version
```

See the **CLI Reference** page for command-specific usage.

---

## 📦 Releases

Production releases are distributed as standalone binaries.

Supported Linux targets include:

- Linux `amd64`
- Linux `arm64`

Release artifacts should be accompanied by SHA-256 checksums.

Do not place AlphaDrive runtime data, SQLite databases, or uploaded files inside the source repository.

---

## 🧰 For Developers

AlphaDrive is intentionally designed to remain easy to build and maintain.

Before submitting changes, run:

```bash
gofmt -w .
go vet ./...
go test ./...
go build ./cmd/alphadrive
```

The repository also uses automated CI to validate formatting, static analysis, tests, Linux builds, and release checksums.

---

## 🤝 Contributing

Contributions, bug reports, documentation improvements, and security reports are welcome.

Before making a large change, review the existing architecture and keep AlphaDrive's lightweight design philosophy in mind.

Avoid introducing heavy dependencies or infrastructure when the existing Go, SQLite, and filesystem architecture can solve the problem.

---

## 🐛 Troubleshooting

If something is not working:

1. Check the **Troubleshooting** documentation.
2. Run:

```bash
alphadrive doctor
```

3. Check the AlphaDrive service logs when running under systemd.
4. Verify filesystem permissions and the configured data directory.
5. Verify your reverse-proxy configuration if the issue only occurs through the public domain.

---

## 🔒 Security

If you discover a security vulnerability, please report it responsibly rather than publicly disclosing exploitable details before a fix is available.

For deployment, always:

- use HTTPS for public access
- run AlphaDrive as an unprivileged user
- protect the AlphaDrive data directory
- keep backups
- keep the application updated

See the **Security** documentation for the full security model.

---

## 📖 About This Wiki

This wiki is intended to be the central reference for AlphaDrive users, administrators, and contributors.

Start here:

**New to AlphaDrive?** → Read **Self-Hosting & VPS Deployment**.

**Already installed?** → Read **File Management** and **Public Sharing**.

**Maintaining a server?** → Read **Backup & Disaster Recovery**, **Upgrades & Migrations**, and **Troubleshooting**.

**Developing AlphaDrive?** → Review the architecture and **CLI Reference**, then run the project's test suite before submitting changes.

---

**AlphaDrive**  
*Lightweight. Self-hosted. Yours.*