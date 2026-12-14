# CargoLink Architecture Guide

## Overview
CargoLink is a two-sided freight marketplace connecting truck operators and cargo owners across Kenya and East Africa. The application is built natively for Android using Kotlin and Jetpack Compose Material 3, backed by Firebase cloud services (Firebase Authentication, Cloud Firestore, and Firebase Cloud Messaging).

## System Architecture Diagram

```
┌───────────────────────────────────────────────┐
│              CargoLink Android                │
│       Kotlin + Jetpack Compose Material 3     │
│   MVVM + Coroutines + Flow + StateFlow        │
└───────────────────────┬───────────────────────┘
                        │
                        │ Firebase Android SDK
                        ▼
┌───────────────────────────────────────────────┐
│             Firebase Cloud Services           │
├───────────────────────────────────────────────┤
│ 1. Firebase Authentication                    │
│    - Identity, Sign-Up, Login, Session Tokens │
├───────────────────────────────────────────────┤
│ 2. Cloud Firestore Database                   │
│    - Real-Time NoSQL Document Database        │
│    - Collections: users, trucks, cargo,       │
│      transportRequests, conversations,        │
│      notifications                            │
├───────────────────────────────────────────────┤
│ 3. Firebase Cloud Messaging (FCM)             │
│    - Push Notifications & Token Registration  │
├───────────────────────────────────────────────┤
│ 4. Firestore Security Rules (firestore.rules) │
│    - Database-Level Authorization & Access    │
└───────────────────────────────────────────────┘
```

## Core Architecture Layers

### 1. Presentation Layer (`presentation/`)
- **Jetpack Compose Material 3 UI:** Declarative UI screens (`HomeScreen`, `ExploreScreen`, `ActivityScreen`, `TruckDetailScreen`, `CargoDetailScreen`, `BookingDetailScreen`, `ChatScreen`, `NotificationsScreen`, `ProfileScreen`, etc.).
- **ViewModels:** Exposes reactive UI states via `StateFlow` and processes user interactions asynchronously via Kotlin Coroutines.
- **Navigation:** `CargoLinkNavGraph` handles role-based screen routing and backstack navigation.

### 2. Data & Repository Layer (`data/`)
- **Repositories:** Abstract database operations and return `Resource<T>` results (`Success`, `Error`, `Loading`).
- **Data Source (`FirestoreDataSource`):** Encapsulates Cloud Firestore CRUD operations, atomic transactions, batch writes, and real-time snapshot listeners.
- **Data Models / DTOs:** Strongly-typed models annotated with `@DocumentId`, `@PropertyName`, and `@ServerTimestamp`.

### 3. Security & Authorization (`firestore.rules`)
- Authorization and privacy rules are strictly enforced at the Firestore database level via `firestore.rules`.
- Ensures users can only access records they own or are authorized participants in (e.g. transport requests, conversations, notifications).
