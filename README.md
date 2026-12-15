# Property Management App

**A property management app for landlords and tenants — documents, invoices, and property workflows. Built with Flutter.**

<p>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/GetX-8E24AA?style=for-the-badge&logo=flutter&logoColor=white" alt="GetX" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

## Overview

A landlord-focused property management application that digitizes rental workflows: managing properties and tenants, generating invoices and documents as PDFs, drafting rich-text notices, and handling document uploads — all from a phone.

## Key Features

- **Property & tenant management** — organize properties, units, and tenant records
- **Invoices & documents** — generate and print/share PDF invoices and agreements
- **Rich-text notices** — compose formatted notices and documents with an in-app editor
- **Document uploads** — attach files and photos to properties and tenants
- **Media galleries** — property photo carousels with cached network images
- **Secure auth flows** — PIN-based verification and persistent sessions

## Tech Stack

| Area | Technology |
| :--- | :--- |
| Framework | Flutter (Dart) |
| State management | GetX |
| Networking | Dio (REST APIs) |
| Documents | PDF generation + printing, file picker, image picker |
| Rich text | flutter_quill |
| UI | ScreenUtil, Google Fonts, SVG assets, carousel sliders |

## Project Structure

```
lib/
  screens/     App screens (properties, tenants, documents, …)
  service/     API service layer
  models/      Data models
  routes/      GetX route definitions
  widget/      Shared widgets
  constant/    App constants
  utils/       Helpers and shared utilities
  initializer.dart   App bootstrap / dependency setup
```

## Getting Started

```bash
git clone https://github.com/erfanworks/property-management-app.git
cd property-management-app
flutter pub get
flutter run
```

Point the app at your backend API base URL in the service layer before running.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

## Developer

Built by [Md. Erfan Hasnat](https://github.com/erfanworks) — Flutter Developer | iOS & Android Apps | Full-Cycle Product Dev.
Portfolio: https://shawon-flutter.vercel.app
