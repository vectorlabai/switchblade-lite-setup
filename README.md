# Switchblade Lite: setup package for Azure Marketplace

Switchblade Lite assesses Tableau workbooks: it reads them from your Tableau site and reports, for each one, what it holds and how complex it is. It runs in your own Azure subscription. It is published by Vector Lab.

This repository holds the setup package for an install from Azure Marketplace. You need it before you fill in the Marketplace form.

**Download:** [switchblade-lite-marketplace-setup-2026.12.29.1.zip](https://github.com/vectorlabai/switchblade-lite-setup/releases/download/2026.12.29.1/switchblade-lite-marketplace-setup-2026.12.29.1.zip), release 2026.12.29.1.

It holds two files:

- `MARKETPLACE-GUIDE.md`: the install guide. Start here.
- `installers.ps1`: the PowerShell script that makes the install's two Microsoft Entra app registrations before the form, and completes the sign-in after the install.

**Check the download** in PowerShell, in the folder you saved it to:

```powershell
(Get-FileHash .\switchblade-lite-marketplace-setup-2026.12.29.1.zip -Algorithm SHA256).Hash.ToLower()
```

It must print `fdba6ec48271450522bd8a244f57910b732187587cea80cfd283ecf3d01baf4f`.

For help, use the support contact on the offer's Azure Marketplace page.
