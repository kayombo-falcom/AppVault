# AppVault

Official downloads for apps by **Hirorims Kayombo**.

### ➜ [Open the download page](https://kayombo-falcom.github.io/AppVault/)

Each app also has a short link that starts its newest download straight away, for example
**https://kayombo-falcom.github.io/AppVault/kayflix/**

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
