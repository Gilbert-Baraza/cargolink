# CargoLink

## Project Purpose
CargoLink is a two-sided freight marketplace Android application connecting truck operators who have available truck capacity with cargo owners who need cargo transported across Kenya and East Africa.

## Architecture
CargoLink is built as a modern Android application using Firebase cloud services:
- **Kotlin** & **Jetpack Compose Material 3** for declarative UI.
- **MVVM Architecture** with Kotlin Coroutines and StateFlow.
- **Repository & Data Source Pattern** for clean data abstraction.
- **Firebase Authentication** for identity, registration, login, and session management.
- **Cloud Firestore** for real-time data persistence (users, trucks, cargo, bookings, conversations, messages, notifications).
- **Firebase Cloud Messaging (FCM)** & Android system notifications for real-time event delivery.
- **Firestore Security Rules** for database-level authorization and privacy.

## Package Structure (`app/src/main/java/com/example/cargolink/`)
```
com.example.cargolink/
├── core/
│   ├── common/         # AppErrorMapper, Resource / Result wrappers
│   ├── constants/      # App constants
│   └── notifications/  # CargoLinkMessagingService, NotificationHelper
├── data/
│   ├── models/         # DTOs (UserDto, TruckDto, CargoDto, TransportRequestDto, ConversationDto, MessageDto, NotificationDto)
│   ├── remote/         # FirestoreDataSource implementation
│   └── repository/     # UserRepository, TruckRepository, CargoRepository, TransportRequestRepository, ChatRepository, NotificationRepository
└── presentation/
    ├── navigation/     # NavGraph & Screen routes
    ├── screens/        # Welcome, Login, Register, Home, Explore, Activity, MyListings, TruckAddEdit, TruckDetail, CargoDetail, BookingDetail, Conversations, Chat, Notifications, Profile
    └── viewmodel/      # AuthViewModel, ProfileViewModel, TruckViewModel, CargoViewModel, TransportRequestViewModel, ChatViewModel, NotificationViewModel
```

## Documentation
- [Architecture Guide](docs/ARCHITECTURE.md)
- [Firestore Schema & Security Rules Guide](docs/API.md)
- [Development & Setup Guide](docs/DEVELOPMENT.md)

## How to Build and Run
1. Obtain `google-services.json` from your Firebase Console project and place it in `app/google-services.json`.
2. Open the project in Android Studio.
3. Sync project with Gradle files.
4. Build and run the app on an Android emulator or physical device (API 26+).
