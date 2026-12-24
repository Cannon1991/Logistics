# 🇳🇬 Nigeria Postcode Hub & Geo-Shield

A Streamlit web application for verifying **11-character Nigerian Digital Addressing & Postcode System (NDAPS)** building postcodes, protected by a reverse-proxy-aware **Nigeria-only (`NG`) geographic IP shield**.

Built for logistics routing, fintech KYC address verification, and emergency dispatch workflows across Nigeria.

---

## 📋 Table of Contents
* [Features](#features)
* [Project Structure](#project-structure)
* [Prerequisites](#prerequisites)
* [Quick Start](#quick-start)
* [Configuration Reference](#configuration-reference)
* [Production Security & Deployment](#production-security--deployment)
* [License](#license)

---

## ✨ Features
* **NDAPS Postcode Validation & Lookup**: Validates 11-character alphanumeric building postcodes (e.g., `LA101234567`, `EK360101234`) and resolves State, LGA, District, Street, Building Type, and GPS coordinates on an interactive map.
* **Nigeria-Only Geo-Shield (`NG`)**: Automatically screens incoming visitor IPs and blocks traffic originating outside Nigeria (`HTTP 403` UI block).
* **Reverse Proxy & CDN Aware**: Supports `X-Forwarded-For`, `X-Real-IP`, `X-Country-Code` (Nginx GeoIP2), and `CF-IPCountry` (Cloudflare) headers.
* **Zero-Config Demo Mode**: Runs out-of-the-box with simulated address data when `NIPOST_API_KEY` is not configured.

---

## 📁 Project Structure
```text
nigeria-postcode-hub/
├── .streamlit/
│   └── secrets.toml      # Local API secrets (git-ignored)
├── app.py                # Main Streamlit application & Geo-Shield logic
├── requirements.txt      # Python dependencies
└── README.md             # Project documentation
```

---

## 🛠️ Prerequisites
* **Python 3.10+**
* **Streamlit 1.37.0+** (required for `st.context.headers`)
* **NIPOST Postcode API Key** (optional — defaults to Demo Mode without one)

---

## 🚀 Quick Start

### 1. Set Up the Environment
Create a `requirements.txt` file:

```txt
streamlit>=1.37.0
requests>=2.31.0
```

Create a virtual environment and install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Configure Secrets (Optional)
Set `NIPOST_API_KEY` using **either** Streamlit secrets or an environment variable:

**Option A: `.streamlit/secrets.toml` (Recommended)**

```toml
NIPOST_API_KEY = "your_live_nipost_api_key_here"
```

**Option B: Environment Variable**

```bash
export NIPOST_API_KEY="your_live_nipost_api_key_here"
```

> **Note:** Localhost (`127.0.0.1`, `::1`) and private RFC 1918 networks (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) automatically resolve to `NG` for local development.

### 3. Run the Application
```bash
streamlit run app.py
```

---

## ⚙️ Configuration Reference

| Variable / Constant | Location | Default | Description |
| :--- | :--- | :--- | :--- |
| `NIPOST_API_KEY` | `secrets.toml` or Env Var | `""` | Bearer token for authenticating against the live NIPOST Postcode API. |
| `NIPOST_API_BASE_URL` | `app.py` | `https://postcode.gov.ng` | Base URL for the NIPOST API. |
| `WHITELISTED_IPS` | `app.py` | `{"127.0.0.1", "::1"}` | Static IPs allowed to bypass external geolocation checks. |
| `TRUSTED_PROXIES` | `app.py` | `{"127.0.0.1"}` | Trusted reverse proxy IP addresses. |

---

## 🛡️ Production Security & Deployment
Because the Geo-Shield relies on HTTP proxy headers (`X-Forwarded-For`, `X-Country-Code`), **never expose Streamlit port `8501` directly to the public internet** in production. External clients can otherwise spoof headers to bypass the geographic restriction.

1. **Firewall Port `8501`**: Restrict inbound traffic on port `8501` strictly to `127.0.0.1` or your reverse proxy's private IP.
2. **Enforce Header Overwrites at Reverse Proxy**: Place **Nginx** or **Cloudflare** in front of Streamlit and configure it to overwrite incoming `X-Forwarded-For` and country headers (`$remote_addr`).
3. **Avoid Geolocation Rate Limits**: Without reverse-proxy country headers, the app falls back to `ip-api.com` (free tier limit: **45 requests/minute**). For production traffic, inject `X-Country-Code` at the proxy level using a local **MaxMind GeoLite2** database or Cloudflare's `CF-IPCountry` header.

---

## 📄 License
Proprietary / Internal Use — Update as needed for your organization.
