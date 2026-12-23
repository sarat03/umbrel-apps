<div align="center">

<img src="https://raw.githubusercontent.com/sarat03/lanlookout/main/assets/logo.svg" width="96" height="96" alt="LanLookout logo" />

<h1>Sarat's Umbrel App Store</h1>

<p>
  <strong>Community App Store for UmbrelOS packaging <a href="https://github.com/sarat03/lanlookout">LanLookout</a> — a self-hosted home network monitor for device discovery, internet health, security audits, and per-device DNS.</strong>
</p>

<p>
  <a href="https://github.com/sarat03/lanlookout">
    <img src="https://img.shields.io/badge/App_Repo-sarat03%2Flanlookout-24292f?style=flat-square&logo=github" alt="LanLookout Repository" />
  </a>
  <a href="https://github.com/sarat03/lanlookout/releases/latest">
    <img src="https://img.shields.io/github/v/release/sarat03/lanlookout?style=flat-square&color=blue&label=LanLookout" alt="Latest LanLookout Release" />
  </a>
  <img src="https://img.shields.io/badge/platform-UmbrelOS-5351FB?style=flat-square" alt="Platform: UmbrelOS" />
</p>

<p>
  <a href="#install-on-umbrelos">
    <img src="https://img.shields.io/badge/Install_on_UmbrelOS-5351FB?style=for-the-badge" alt="Install on UmbrelOS" />
  </a>
  <a href="https://github.com/sarat03/lanlookout">
    <img src="https://img.shields.io/badge/View_LanLookout_Repo-24292f?style=for-the-badge&logo=github&logoColor=white" alt="View LanLookout Repository" />
  </a>
</p>

<p>
  <sub>UmbrelOS Community App Store · Add URL below in Umbrel App Store · Runs LanLookout on port 8841</sub>
</p>

<p>
  <a href="#available-apps">Available Apps</a> ·
  <a href="#install-on-umbrelos">Install on UmbrelOS</a> ·
  <a href="#updating-releases">Updating</a>
</p>

</div>

```text
https://github.com/sarat03/umbrel-apps
```

---

## Available Apps

| App | Version | Port | Category | Source |
|---|---|---|---|---|
| **[LanLookout](https://github.com/sarat03/lanlookout)** (`sarat-lan-look-out`) | `0.2.0` | `8841` | Networking | [sarat03/lanlookout](https://github.com/sarat03/lanlookout) |

---

## Install on UmbrelOS

1. Open **Umbrel → App Store → ⋯ → Community App Stores** and paste:
   ```text
   https://github.com/sarat03/umbrel-apps
   ```
2. Open the **Sarat** store → **LanLookout** → **Install**. Once running, it opens on port `8841`.

> [!TIP]
> **Devices not showing up after install?**
> Open **Settings → Scanning** inside LanLookout and enter your network interface names (run `ip link show` in the Umbrel terminal to list them). For full documentation, alerts, and Pi-hole/AdGuard Home setup, see the [LanLookout README](https://github.com/sarat03/lanlookout#readme).

---

## Updating Releases

Container images are built on every push to [`sarat03/lanlookout`](https://github.com/sarat03/lanlookout)'s `main` branch (`ghcr.io/sarat03/lanlookout`). To publish an update to this store:

1. Update the `image:` tag and digest in [`sarat-lan-look-out/docker-compose.yml`](sarat-lan-look-out/docker-compose.yml).
2. Bump `version` (and `releaseNotes`) in [`sarat-lan-look-out/umbrel-app.yml`](sarat-lan-look-out/umbrel-app.yml) so Umbrel surfaces the **Update** button.
