# CargoLink Firestore Schema & Security Rules Guide

## Overview
CargoLink uses Cloud Firestore as its primary real-time database. All data access is authorized through database-level security rules defined in `firestore.rules`.

---

## Firestore Collections

### 1. `users/{userId}`
Stores user profiles and participation roles.
- **Fields:**
  - `firebaseUid`: String (User's Firebase Auth UID)
  - `name`: String
  - `email`: String
  - `phone`: String
  - `participationType`: String (`TRUCK_DRIVER`, `TRUCK_OPERATOR`, `CARGO_OWNER`)
  - `ownerKind`: String (`INDIVIDUAL` or `COMPANY`)
  - `companyName`: String?
  - `accountStatus`: String (`ACTIVE`)
  - `createdAt`: String / Timestamp

#### Sub-collection: `users/{userId}/fcmTokens/{tokenId}`
Stores registered FCM push notification tokens for each user device.

---

### 2. `trucks/{truckId}`
Stores truck availability listings.
- **Fields:**
  - `ownerUid`: String (Truck Driver UID)
  - `registrationNumber`: String
  - `truckType`: String (`Flatbed`, `Tanker`, `Refrigerated`, `Box Truck`, etc.)
  - `maxPayloadKg`: Double
  - `currentLocation`: String
  - `preferredDestination`: String?
  - `price`: Double?
  - `status`: String (`available`, `inactive`)
  - `description`: String?
  - `createdAt`: Timestamp
  - `updatedAt`: Timestamp

---

### 3. `cargo/{cargoId}`
Stores cargo transport requirements posted by cargo owners.
- **Fields:**
  - `ownerUid`: String (Cargo Owner UID)
  - `cargoType`: String
  - `weightKg`: Double
  - `pickupLocation`: String
  - `destination`: String
  - `preferredDate`: String?
  - `budget`: Double?
  - `currency`: String (`KES`)
  - `status`: String (`available`, `inactive`, `booked`)
  - `specialRequirements`: String?
  - `createdAt`: Timestamp
  - `updatedAt`: Timestamp

---

### 4. `transportRequests/{requestId}`
Stores transport bookings, requests, and offers between cargo owners and drivers.
- **Fields:**
  - `cargoRequestId`: String
  - `truckId`: String
  - `cargoOwnerUid`: String
  - `truckOwnerUid`: String
  - `cargoTitle`: String
  - `truckTitle`: String
  - `pickupLocation`: String
  - `destination`: String
  - `proposedPrice`: Double?
  - `currency`: String
  - `status`: String (`PENDING`, `ACCEPTED`, `IN_TRANSIT`, `DELIVERED`, `REJECTED`, `CANCELLED`)
  - `initiatedBy`: String (`CARGO_OWNER` or `TRUCK_DRIVER`)
  - `isConfirmedByOwner`: Boolean
  - `confirmedAt`: Timestamp?
  - `createdAt`: Timestamp
  - `updatedAt`: Timestamp

---

### 5. `conversations/{conversationId}` (`id = "conv_${requestId}"`)
Stores metadata for in-app messaging conversations.
- **Fields:**
  - `requestId`: String
  - `cargoOwnerUid`: String
  - `truckOwnerUid`: String
  - `cargoTitle`: String
  - `truckTitle`: String
  - `lastMessage`: String
  - `lastSenderUid`: String
  - `lastMessageTimestamp`: Timestamp
  - `createdAt`: Timestamp
  - `updatedAt`: Timestamp

#### Sub-collection: `conversations/{conversationId}/messages/{messageId}`
- **Fields:**
  - `conversationId`: String
  - `senderUid`: String
  - `senderName`: String
  - `messageText`: String
  - `timestamp`: Timestamp

---

### 6. `notifications/{notificationId}`
Stores in-app notification history.
- **Fields:**
  - `recipientUid`: String
  - `senderUid`: String
  - `title`: String
  - `body`: String
  - `eventType`: String (`BOOKING_REQUEST`, `BOOKING_ACCEPTED`, `BOOKING_REJECTED`, `BOOKING_CANCELLED`, `SHIPMENT_IN_TRANSIT`, `SHIPMENT_DELIVERED`, `DELIVERY_CONFIRMED`, `NEW_MESSAGE`)
  - `targetId`: String (`requestId` or `conversationId`)
  - `isRead`: Boolean
  - `createdAt`: Timestamp
