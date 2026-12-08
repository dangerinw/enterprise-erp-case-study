# Enterprise ERP & Healthcare Information System (HIS) — Engineering Case Study

> **Note:** This repository documents my engineering contributions, architectural work, and production fixes as a **Full-Stack Developer & System Maintainer** on a large-scale internal ERP/HIS platform (2023–2026). To protect organizational intellectual property and data privacy, proprietary source code, internal endpoints, and sensitive data are intentionally omitted.

---

## Project Overview

- **System Scale:** Multi-tier enterprise web application built on **Yii2 Advanced Template** (`frontend`, `backend`, `common`, `console`) supporting daily operations across HR, Finance/OT, Electronic Document Approval, Inventory/Supply Chain, and Healthcare Information Modules (HIS).
- **Role:** System Maintainer & Full-Stack Developer (`370+ commits`, 2023–2026)
- **Core Stack:** `PHP 8.5` · `Yii2` · `MySQL / MariaDB` · `SQL Server` · `Redis` · `Docker (Nginx / Apache / PHP-FPM)` · `GitLab CI` · `RBAC` · `JasperReports` · `Python (Flask / FastAPI)` · `n8n` · `LINE Messaging API`

```mermaid
flowchart LR
    User["Internal Users & Staff"] --> Auth["Auth Layer (2FA TOTP / OAuth2 SSO / Bot Protection)"]
    Auth --> Nginx["Nginx + PHP-FPM 8.5 (Docker)"]
    Nginx --> App["Yii2 Multi-Tier App (Backend / API / Console)"]
    App --> Modules["ERP Modules: Digital Sign, OT, Inventory, Dynamic Forms, HIS"]
    App --> Redis["Redis & Background Queue"]
    App --> DB["Relational Database"]
    App --> Mail["SMTP / OAuth2 Mailer"]
```

---

## Key Engineering Contributions & Problem-Solving

### 1. Authentication & Security Modernization

#### A. Two-Factor Authentication (Google Authenticator / TOTP)
- **Challenge:** Standard username/password authentication lacked a second verification factor for sensitive administrative and ERP workflows.
- **Solution:** Designed and implemented an end-to-end TOTP-based 2FA system compatible with Google Authenticator:
  - Added database migration for per-user TOTP secrets and 2FA status.
  - Built a standalone RFC-compliant `TotpHelper` component for secret generation, QR provisioning URI generation, and time-window OTP verification.
  - Created dedicated setup and verification flows (`OtpLoginForm`, `setup_totp`, `login_otp`, `login_email`) integrated into the main authentication controller.
- **Outcome:** Strengthened account security for internal users without relying on paid third-party MFA SaaS services.

#### B. National Digital ID Integration (ThaID OAuth2 SSO)
- **Challenge:** Needed seamless, verified single sign-on using the government digital identity provider (ThaID).
- **Solution:** Implemented the OAuth2 Authorization Code callback flow:
  - Exchanged authorization codes for access tokens via Basic-authenticated server-to-server HTTP requests.
  - Mapped verified national ID claims (`pid`/`cid`) against internal user profiles to authenticate sessions automatically, with structured audit logging and error fallbacks.
- **Outcome:** Reduced password-reset friction and enabled identity-verified login for authorized personnel.

#### C. Login Bot Protection & Zero-Deploy Announcements
- **Challenge:** Needed flexible anti-bot protection on authentication endpoints, plus a way to publish operational login notices without code deployments.
- **Solution:**
  - Integrated and maintained server-side verification supporting **Cloudflare Turnstile** and **Google reCAPTCHA** within the login model and view layer.
  - Designed an announcement popup on the login screen backed by externally hosted assets so operational notices can be updated without Git push/pull cycles.

---

### 2. Platform & Runtime Modernization (PHP 8.5 + Docker + WAMP FCGI)
- **Challenge:** Legacy runtime configurations limited compatibility with modern PHP versions, security patches, and local/containerized parity.
- **Solution:** Upgraded the full runtime stack to **PHP 8.5**:
  - Updated multi-stage/service `Dockerfile` definitions (`nginx-php-fpm`, `php:8.5-fpm`, and custom PHP images) alongside `php.ini` and Xdebug 3.x configuration.
  - Updated `composer.json` constraints and migrated deprecated dependencies (`SwiftMailer` → `SymfonyMailer`, `moonlandsoft/yii2-phpexcel` → `phpoffice/phpspreadsheet`, `intervention/image` v3).
  - Configured Apache FCGI support on local Windows/WAMP environments to match production PHP 8.5 behavior.
- **Outcome:** Modernized the runtime baseline across both containerized deployments and local developer environments.

---

### 3. Digital Signature & Multi-Tier Document Approval Workflows
- **Challenge:** Multi-approver electronic documents (up to 6 approval tiers: Department Head → Planning → Reviewer → Mission Group Deputy → Deputy Director → Director) required accurate state aggregation across partial approvals, rejections, rewrites, duplicate approver roles, and reliable synchronization back to dynamic forms.
- **Solution:**
  - Refined multi-signer status evaluation logic in the Digital Signature controller (`APPROVE`, `REJECT`, `REWRITE`, `NOT_FINISH`) so rejection or rewrite statuses take precedence and approver comments propagate accurately.
  - Fixed token generation, reset logic on non-approval actions, `sign_uuid` matching edge cases, and PHP 8 `Countable` compatibility errors (`count()`) in the signing controller.
  - Integrated post-signature hooks (`after_sign`) and jQuery workflow guards with the dynamic form engine (`ezforms2`) to prevent skipped statuses, handle duplicate approver roles, enforce single-confirm rejection prompts, validate budget-plan selections, and trigger LINE notifications to planning groups or requesters on rejection.
- **Outcome:** Eliminated stuck approval states and ensured document status remained consistent across the signing service and underlying form records.

---

### 4. Dynamic Form Engine, Inventory Alerts & Operational Modules

#### A. AJAX Record Cloning API (`ezforms2`)
- **Challenge:** Record cloning previously relied on full-page redirects with URL-encoded initialization payloads, limiting programmatic/modal reuse and field overrides.
- **Solution:** Refactored the clone endpoint into a JSON AJAX background-insert workflow supporting dynamic `POST` field overrides, session metadata initialization, and structured exception logging.

#### B. Inventory Reorder & Stock Monitoring Widget
- **Challenge:** Procurement and pharmacy/supply staff needed a clear, actionable view of items falling below reorder thresholds without noisy non-actionable rows.
- **Solution:** Refined the stock alert widget to classify inventory categories (pharmaceuticals, medical supplies, scientific/general supplies), surface reorder points vs. target stock vs. current balance, and track "already ordered" states cleanly.

#### C. Overtime (OT), HIS, Messaging Audit Log & Module Maintenance
- **LINE Messaging Audit Log:** Implemented database audit logging (`actionSaveLineMessagingLog`) with jQuery pre-send hooks to record recipient, form ID, and document reference before dispatching supervisor LINE notifications.
- **Email Leave Notifications & Mailer:** Maintained leave-request notification endpoints, improved notification feed UI, and updated internal PHPMailer/SMTP/OAuth components—including resolving SMTP timeouts by migrating transport from legacy SSL (port 465) to TLS (port 587).
- **OT Wage Configuration:** Fixed active-status filtering so inactive wage configurations are excluded from OT scheduling views.
- **HIS & User Profile APIs:** Added dynamic sorting modes, fixed variable casing bugs, and resolved user profile level metadata mappings.
- **Custom Dynamic Form Workflows & HR/Facility Modules:** Built `ezform` approval routing (`getHeadApprove`), annual leave quota validation guards, radiopharmaceutical inventory workflows, radiation-exposure & facility inspection logs (Accordion UI + export queries), department/radio conditional UI logic, shift/contact auto-mapping, `rstat` draft/submitted guards, and resolved PHP 8 `Undefined index` form-rendering issues.
- **Model Validation:** Fixed attribute validation rules (e.g., integer vs. string type mismatches) in core module models.

---

### 5. Production Infrastructure, Server Migration & SSL Operations
- **Legacy Inventory/Pharmacy System Migration & PHP 8.5 Upgrade:** Cloned and migrated a production Yii2 inventory platform from RHEL/CentOS + Nginx to an updated Apache + PHP 8.5 environment, transferred production databases via SSH `mysqldump` into MariaDB, fixed `.htaccess` routing and asset caches, and resolved Yii2 `InvalidConfigException` HTTP 500 dashboard errors.
- **Nginx & SSL Certificate Management:** Renewed and configured SSL certificate bundles/private keys on Nginx reverse proxies fronting Dockerized ERP backend containers (`:80`/`:443`), verified SSL expiration across chatbot/panel services, and checked outbound CA certificate bundles (`cacert.pem`) for PHP APIs.
- **Staging Server Provisioning:** Deployed local/staging ERP environments from GitLab, resolved Composer dependency conflicts (`yii2-bootstrap5-dropdown`), cleared Yii2 DB schema caches, and debugged login redirect loops.

---

### 6. Database Engineering, JasperReports & Analytics
- **JasperReports (JRXML / PDF):** Designed and debugged enterprise PDF report templates—covering **payroll summaries, tax/income reports (Section 40(1)), P4P/HA quality compensation, and overtime withdrawal reports**—resolving `JRException` SQL/XML compilation errors (`BigDecimal`, duplicate `REPORT_LOCALE`, text measurer/font issues), parameter filtering from UI report buttons, and print-friendly grayscale styling.
- **SQL Query Optimization & Data Operations:** Wrote and optimized complex queries across **MySQL/MariaDB** and **SQL Server**—including utility-deduction eligibility rules, meeting-room booking overlap checks via raw-SQL APIs, multi-day attendance/OT aggregation, Excel export datasets, **SQL Triggers**, SQL parameter-binding fixes, and CLI PHP batch data-repair scripts.
- **Business Intelligence:** Built operational monitoring dashboards using **Power BI**.

---

### 7. External Integrations, LINE Bot & Workflow Automation
- **National e-GP Procurement Integration:** Integrated public procurement announcement APIs using cURL, a scheduled PHP sync service, and **Google Apps Script + Google Sheets** hourly triggers with embeddable web views.
- **Time Attendance & Dockerized LINE Bot:** Maintained a ReactJS LINE LIFF attendance web app + PHP API (`rsync` deployments) alongside a containerized **Python Flask LINE Bot** and **`cron-mysql`** scheduled job container.
- **AI / Voice Microservice (`Edge-TTS` + `n8n`):** Built and maintained a Dockerized **Python Flask Edge-TTS** service (hardening `asyncio` event loop handling for concurrent requests) integrated with **n8n** workflow automation.

---

## What I Learned
- **Safe Legacy Modernization:** Upgrading a large multi-module PHP/Yii2 codebase to PHP 8.5 requires aligning Docker images, Composer packages, and local FCGI setups simultaneously.
- **State Machine Discipline in Workflows:** Multi-actor approval systems break subtly on edge cases (re-signing, partial rejections, group UUID mismatches); explicit state precedence rules prevent silent data drift.
- **Security in Depth:** Combining 2FA (TOTP), OAuth2 SSO, and anti-bot verification while auditing legacy hardcoded credentials highlights the importance of moving secrets into environment configuration.

---

## Related Public Demo
- **[yii2-totp-2fa-demo](https://github.com/dangerinw/yii2-totp-2fa-demo)** ([Live Demo](https://dangerinw.github.io/yii2-totp-2fa-demo/)) — Clean-room RFC 6238 TOTP Two-Factor Authentication implementation in PHP 8+ with Yii2 MVC integration examples, an interactive browser demo, and PHPUnit test vectors.
