# AlphaDrive Documentation

Welcome to the comprehensive AlphaDrive documentation. This documentation covers everything from initial server provisioning to advanced reverse proxy setups, REST API integration, security architecture, and disaster recovery.

---

## Documentation Index

### 1. Getting Started & Installation
- **[Getting Started](https://github.com/AlphaTechiess/alphadrive/wiki/Getting-Started-with-AlphaDrive)** Hardware requirements, operating system support, and first-time setup wizard.
- **[Installation Guide](https://github.com/AlphaTechiess/alphadrive/wiki/AlphaDrive-Installation-Guide)** One-line automated VPS installer, headless script options, manual binary installation, and building from source.
- **[Installer Deep-Dive](https://github.com/AlphaTechiess/alphadrive/wiki/AlphaDrive-One%E2%80%90Line-Installer-&-Deployment-Guide)** Detailed specification and operational mechanics of the `install.sh` deployment script.

### 2. Configuration & Networking
- **[Configuration Reference](https://github.com/AlphaTechiess/alphadrive/wiki/AlphaDrive-Configuration-Reference)** Environment variables, ports, directory paths, and runtime settings.
- **[Reverse Proxy & HTTPS Setup](https://github.com/AlphaTechiess/alphadrive/wiki/Reverse-Proxy-&-HTTPS-Configuration)** Production-ready configurations for Caddy, Nginx, Traefik, Apache, and Cloudflare.

### 3. Usage & Features
- **[User & Account Management](https://github.com/AlphaTechiess/alphadrive/wiki/User-&-Account-Management)** Initial owner setup, administrator privileges, creating users, changing usernames, and updating passwords.
- **[File & Storage Management](https://github.com/AlphaTechiess/alphadrive/wiki/File-&-Storage-Management)** File and folder uploads, nested navigation, media previews (image, video, audio, PDF, code), trash management, and VPS disk quota telemetry.
- **[Public Sharing Engine](https://github.com/AlphaTechiess/alphadrive/wiki/Public-Sharing-Engine)** Public links, custom slugs, Argon2id password protection, expiration timers, instant revocation, and streaming ZIP downloads.

### 4. Operations & Maintenance
- **[CLI Reference & Diagnostics](https://github.com/AlphaTechiess/alphadrive/wiki/CLI-Reference-&-Maintenance-Tools)** Server commands, `alphadrive doctor` diagnostics, `alphadrive-update`, and uninstallation.
- **[Backup & Disaster Recovery](https://github.com/AlphaTechiess/alphadrive/wiki/Backup,-Restore-&-Disaster-Recovery)** Hot online SQLite backups, opaque file archive exports, and complete multi-server restores.
- **[Troubleshooting & FAQs](https://github.com/AlphaTechiess/alphadrive/wiki/Troubleshooting-&-Frequently-Asked-Questions)** Solutions to common networking, permissions, proxy, and service issues.

### 5. Developer & Architecture
- **[Architecture & Security](https://github.com/AlphaTechiess/alphadrive/wiki/System-Architecture-&-Security-Model)** Single-binary philosophy, embedded SQLite WAL mode, Opaque Storage Engine, and defense-in-depth security model.
- **[REST API Reference](https://github.com/AlphaTechiess/alphadrive/wiki/AlphaDrive-REST-API-Reference)** Complete HTTP REST API specification with request/response payloads, authentication, and error codes.

---
[![GitHub Repository](https://img.shields.io/badge/GitHub-AlphaTechiess%2Falphadrive-blue?logo=github)](https://github.com/AlphaTechiess/alphadrive)
[![Contribute with Razorpay](https://img.shields.io/badge/Contribute-Razorpay-1688fe?logo=razorpay&logoColor=white)](https://rzp.io/rzp/alphadrive)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://github.com/AlphaTechiess/alphadrive/blob/main/LICENSE)