# Property Management App

**A property management app for landlords and tenants. It handles documents, invoices, and property workflows. I built it with Flutter.**

<p>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/GetX-8E24AA?style=for-the-badge&logo=flutter&logoColor=white" alt="GetX" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

## Overview

I built this app for landlords who manage rentals from a phone. It moves rental workflows into the app. Landlords manage properties and tenants. They generate invoices and documents as PDFs. They draft rich-text notices. They handle document uploads.

## Key Features

- **Property & tenant management** - organize properties, units, and tenant records
- **Invoices & documents** - generate and print/share PDF invoices and agreements
- **Rich-text notices** - compose formatted notices and documents with an in-app editor
- **Document uploads** - attach files and photos to properties and tenants
- **Media galleries** - property photo carousels with cached network images
- **Secure auth flows** - PIN-based verification and persistent sessions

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

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.

## Developer

I'm [Md. Erfan Hasnat](https://github.com/erfanworks), a Flutter developer in Dhaka, Bangladesh. I build iOS and Android apps.
Portfolio: https://shawon-flutter.vercel.app
