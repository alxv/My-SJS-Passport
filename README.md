# SJS Passport

SJS Passport is a secure, user-centric mobile application designed to help users manage their health information, medical documents, and generate digital health passports. Built with Flutter, it ensures a smooth and responsive experience across iOS and Android devices.

## 🚀 Features

- **Secure Authentication:** User accounts with secure local credential storage.
- **Health Profiles:** Create and manage comprehensive health profiles.
- **Document Management:** 
  - Scan and upload medical documents directly via the camera.
  - Pick images or files from your device's photo library or file system.
- **Digital Health Passport:** 
  - Generate secure QR codes for quick sharing of vital information.
  - Export health summaries as PDF documents.
- **Offline First:** Uses encrypted local storage (Hive & Flutter Secure Storage) to keep your sensitive medical data safe on your device.

## 🛠️ Technology Stack

- **Framework:** [Flutter](https://flutter.dev/)
- **State Management:** [Provider](https://pub.dev/packages/provider)
- **Routing:** [GoRouter](https://pub.dev/packages/go_router)
- **Local Storage:** 
  - [Hive](https://pub.dev/packages/hive) (Fast NoSQL database)
  - [Flutter Secure Storage](https://pub.dev/packages/flutter_secure_storage) (Keychain/Keystore)
- **Utilities:**
  - PDF Generation: `pdf`, `printing`
  - QR Codes: `qr_flutter`
  - Media & Files: `image_picker`, `file_picker`

## 📦 Getting Started

### Prerequisites

- Flutter SDK (version 3.12.2 or higher)
- Android Studio / VS Code
- Xcode (for iOS development)
- A physical device or emulator to run the app

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/sjspassport.git
   cd sjspassport
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Generate Hive Adapters (If applicable)**
   ```bash
   flutter pub run build_runner build --delete-conflicting-outputs
   ```

4. **Run the app**
   ```bash
   flutter run
   ```

## 🔒 Privacy & Security

SJS Passport prioritizes user privacy. All medical documents and personal health data are stored locally on the user's device using robust encryption mechanisms. 

For detailed information, please read our [Privacy Policy](PRIVACY_POLICY.md).

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
