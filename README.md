# JnU Canteen

JnU Canteen is an Android app for ordering food from the Jagannath University canteen, built with Flutter and Firebase. Students order and pay from their phones, then collect their food with a QR code, so they don't have to wait in long queues between classes and exams. Canteen staff manage the menu, orders and sales from the same app.

This repository holds the mobile app. The web interface is in [Canteen-SE](https://github.com/Susmita-Priya/Canteen-SE).

## Features

### For students

- Sign up and log in with Firebase Authentication
- Browse and search the menu, view item details and save favourites
- Add items to the cart and pay with bKash
- Get a QR code for each confirmed order and show it to collect the food
- Track order status and get push notifications
- Cancel an order, send feedback and update your profile picture and details
- Use the app in English or Bangla

### For canteen staff

- Separate staff sign-up and login
- Add, edit and update food items, and mark them as available or unavailable
- See incoming orders and scan the student's QR code to hand over the food
- Send notifications and handle cancellations and feedback
- View monthly and yearly sales charts on a dashboard
- Export invoices and sales reports as PDF files

## Tech stack

- **App** Flutter and Dart, with GetX for navigation and translations
- **Backend** Firebase Authentication, Cloud Firestore, Firebase Storage and Firebase Cloud Messaging
- **Payment** bKash
- **QR codes** qr_flutter to create codes and qr_code_scanner to read them
- **Reports** pdf, charts_flutter, pie_chart and syncfusion_flutter_charts

## Getting started

You need the Flutter SDK, Android Studio or VS Code, and an Android device or emulator. The project's Dart SDK constraint is below Dart 3, so use Flutter 3.7 or earlier (Dart 2.17 to 2.19).

```bash
git clone https://github.com/Susmita-Priya/JnU_Cateen.git
cd JnU_Cateen
flutter pub get
flutter run
```

The app connects to the Firebase project set in `android/app/google-services.json` and `lib/firebase_options.dart`. To use your own Firebase project, create one in the [Firebase console](https://console.firebase.google.com/), then replace both files, for example by running `flutterfire configure`.

## Project structure

```
lib/
├── screen/        Student screens (login, menu, cart, payment, QR code, order tracking, profile)
├── stuff/         Canteen staff screens (menu management, orders, QR scanner, notifications)
├── barchat/       Sales dashboard charts
├── pdf/           Invoice and report PDFs
├── translation/   English and Bangla text
├── widgets/       Shared widgets
└── main.dart      App entry point
```

## Media coverage

The project was covered by Bangladeshi newspapers and news sites in November 2023, including [The Daily Campus](https://thedailycampus.com/innovation-research/128215) and [Somoyer Konthosor](https://www.somoyerkonthosor.com/post/2023/11/08/654b13381a85d).

## Developers

- Susmita Rani Saha
- Tanvir Ahammed Hridoy

Department of Computer Science and Engineering, Jagannath University, Dhaka, Bangladesh
