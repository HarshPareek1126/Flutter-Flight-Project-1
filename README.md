# navlog

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
```
flight_logger/
│
├── lib/
│   ├── main.dart                  # Entry point
│   ├── constants/                 # App constants
│   │   ├── app_constants.dart
│   │   └── colors.dart
│   │
│   ├── models/                    # Data models
│   │   ├── user_model.dart
│   │   ├── flight_log_model.dart
│   │   └── notification_model.dart
│   │
│   ├── screens/                   # UI screens
│   │   ├── authentication/
│   │   │   ├── login_screen.dart
│   │   │   └── registration_screen.dart
│   │   ├── student/
│   │   │   ├── student_home_screen.dart
│   │   │   ├── flight_detail_screen.dart
│   │   │   └── profile_screen.dart
│   │   ├── teacher/
│   │   │   ├── teacher_home_screen.dart
│   │   │   └── student_list_screen.dart
│   │   ├── dispatch/
│   │   │   ├── dispatch_home_screen.dart
│   │   │   └── flight_monitoring_screen.dart
│   │   └── admin/
│   │       ├── admin_home_screen.dart
│   │       ├── user_management_screen.dart
│   │       └── flight_logs_screen.dart
│   │
│   ├── services/                  # Core services
│   │   ├── auth_service.dart
│   │   ├── database_service.dart
│   │   ├── location_service.dart
│   │   ├── notification_service.dart
│   │   └── flight_log_service.dart
│   │
│   ├── widgets/                   # Reusable widgets
│   │   ├── custom_button.dart
│   │   ├── flight_log_card.dart
│   │   └── notification_item.dart
│   │
│   └── utils/                     # Utility functions
│       ├── validators.dart
│       └── location_utils.dart
│
├── android/                       # Android-specific files
├── ios/                           # iOS-specific files
├── web/                           # Web-specific files
│
├── pubspec.yaml                   # Dependencies
└── README.md                      # Project documentation
```