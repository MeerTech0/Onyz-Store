<p align="center">
  <img src="assets/onyz-logo.svg" alt="Onyz Store logo" width="120">
</p>

<h1 align="center">Onyz Store</h1>

<p align="center">
  <strong>Onyz Store By Sameer</strong><br>
  Created by <strong>Onyz Team</strong>
</p>

<p align="center">
  A transparent app store built around public releases, inspectable metadata, and automation you can actually follow.<br>
  <strong>Fully native. Zero trackers. Open source.</strong>
</p>

<p align="center">
  <a href="https://github.com/MeerTech0/Onyz-Store/releases"><img src="https://img.shields.io/badge/Version-3.0.0-7C6CF0?style=for-the-badge" alt="Version"></a>
  <a href="https://github.com/MeerTech0/Onyz-Store/releases"><img src="https://img.shields.io/badge/Downloads-APK-B14BF4?style=for-the-badge&logo=android&logoColor=white" alt="Download APK"></a>
  <a href="https://onyz-store.vercel.app"><img src="https://img.shields.io/badge/Website-onyz--store.vercel.app-EC4899?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0-A3E635?style=for-the-badge" alt="License"></a>
</p>

<p align="center">
  <a href="https://onyz-store.vercel.app">
    <img src="assets/onyz-badge.png" alt="Get it on Onyz Store" height="72">
  </a>
</p>

---

## ✨ What is Onyz Store?

**Onyz Store** is an open source Android app store, crafted by **Sameer** and maintained by the **Onyz Team**.
It ships as a fully native Kotlin + Jetpack Compose app with Material 3 Expressive design.

- 📦 **Public releases** — every app comes from public, inspectable release channels (GitHub, GitLab, Codeberg)
- 🔍 **Transparent metadata** — see exactly what you install, where it comes from, and how it is built
- 🛡️ **Zero trackers** — no analytics, no data mining, no data selling
- 🤖 **Built-in automation** — auto updates, APK insights, VirusTotal scanning, signature verification
- 📺 **Phone + TV** — Android phone and Android TV support

## 📥 Download

| | |
|---|---|
| **APK (latest)** | [GitHub Releases](https://github.com/MeerTech0/Onyz-Store/releases/latest) |
| **Website** | [onyz-store.vercel.app](https://onyz-store.vercel.app) |

> Install the APK on your phone: allow "Install from unknown sources", open the file, and you are done.

## 🧱 Tech

- Native **Kotlin** + **Jetpack Compose**
- **Material 3 Expressive** design
- Minimum Android 7.0 (API 24), target SDK 35
- Zero trackers, 100% open source

## 🛠️ Build from source

```bash
git clone https://github.com/MeerTech0/Onyz-Store.git
cd Onyz-Store
./gradlew :app:assembleRelease
```

The signed APK lands in `app/build/outputs/apk/release/`.
Release builds sign with `keystore.properties` when present, otherwise the debug key.

## 🤝 Credits

Onyz Store is a fork of **[Orion Store](https://github.com/RookieEnough/Orion-Store)** by **RookieZ**.
Huge thanks to the original author for the amazing groundwork — the app catalog data plane is still served by the upstream [Orion-Data](https://github.com/RookieEnough/Orion-Data) project.

## 📄 License

Onyz Store is released under the **GNU General Public License v3.0** — see [LICENSE](LICENSE).
Modifications © 2026 Onyz Team. Original work © 2024–2026 RookieZ.

---

<p align="center">
  <img src="assets/onyz-logo.svg" width="48" alt="Onyz"><br>
  <strong>Onyz Store By Sameer</strong> · Created by <strong>Onyz Team</strong><br>
  <sub>Made with 💜 by Onyz Team</sub>
</p>
