# AppVault

Official downloads for apps by **Hirorims Kayombo**.

<p align="center">
  <a href="https://kayombo-falcom.github.io/AppVault/">
    <img src="https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20%20Download%20the%20apps-FF5A36?style=for-the-badge&labelColor=FF5A36" alt="Download the apps" height="56">
  </a>
</p>

<p align="center"><b>Windows and Android installers, always the newest version.</b></p>

---

<details>
<summary>For the maintainer: publishing a new version</summary>

1. **New app?** Add it to `apps.json` (id, name, tagline, icon, accent colour, platform) and its icon to `icons/`.
2. On GitHub, **Releases → Draft a new release**.
3. Tag: `<app id>-v<version>`, for example `kayflix-v0.2.0`. Title: `KayFlix 0.2.0`.
4. Attach the installer (`.exe`, `.msi`, `.msix`, `.zip` or Android `.apk`) and publish.

The **Site** workflow then adds the checksum to the release, points the app's button and short link at the new version, and republishes the page. Nothing else to edit.

One-time setup: **Settings → Pages → Source: GitHub Actions**.
</details>
