# JournalApp

A Windows desktop journaling application built with **WinUI 3**, **Windows App SDK**, and **.NET 8**.

## Features

- Rich block-based note editor with hero/banner images (local or Unsplash search)
- Mood tracking & native WinUI Canvas mood statistics
- Audio notes, local & cloud backup, and GitHub synchronization
- Integrated AI chat assistant and Zen writing mode

## Prerequisites

- Windows 10 (build 17763+) or Windows 11
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) with Windows App SDK / Visual Studio 2022 workload

## Configuration & Secrets

### Unsplash Cover Images
1. Open **Settings** inside the app and paste your Unsplash Access Key (from [unsplash.com/developers](https://unsplash.com/developers)), **or**
2. Set the `UNSPLASH_ACCESS_KEY` environment variable before launching the app.

### MSIX Package Signing
Private `.pfx` certificates and passwords are excluded from version control (`.gitignore` ignores `*.pfx`).

- **Unsigned Debug / Local Run:**
  ```powershell
  dotnet build -p:Platform=x64
  ```
- **Signed Release Build:** Place your local `.pfx` at `JournalAppDevKey.pfx` and pass its password via MSBuild property or environment variable:
  ```powershell
  dotnet publish -c Release -r win-x64 -p:GenerateAppxPackageOnBuild=true -p:PackageCertificatePassword="<your-cert-password>"
  ```
  Or set `$env:JOURNALAPP_CERT_PASSWORD` in your shell before running `dotnet publish`.
