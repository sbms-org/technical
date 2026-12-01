---
icon: lucide/receipt
description: Booking, BookingItem, Payment, and BookingStatusHistory data models.
---

# Booking Models

Source: `servicebook/lib/core/models/booking_model.dart`

## Booking — `@freezed`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `String` | UUID |
| `bookingNumber` | `String` | Human-readable booking # |
| `userId` | `String?` | FK to profiles |
| `addressId` | `String?` | FK to addresses |
| `shippingAddress` | `Map<String, dynamic>?` | Snapshot of address |
| `subtotal` | `double` | Pre-shipping total |
| `shippingCost` | `double` | Default: 0 |
| `taxAmount` | `double` | Default: 0 |
| `discountAmount` | `double` | Default: 0 |
| `totalAmount` | `double` | Final total |
| `paymentMethod` | `String?` | Payment method used |
| `paymentStatus` | `String` | `pending`, `paid`, `failed`, `refunded` |
| `bookingStatus` | `String` | `pending`, `confirmed`, `processing`, `shipped`, `delivered`, `cancelled` |
| `notes` | `String?` | Customer notes |
| `adminNotes` | `String?` | Admin/Seller notes |
| `trackingNumber` | `String?` | Delivery tracking |
| `carrier` | `String?` | Delivery carrier |
| `booking requestUrl` | `String?` | Uploaded Rx image |
| `booking requestStatus` | `String` | `pending`, `verified`, `rejected` |
| `user` | `Profile?` | Included user data |
| `items` | `List<BookingItem>?` | Booking line items |

## BookingItem — `@freezed`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `String` | UUID |
| `bookingId` | `String` | FK to bookings |
| `serviceId` | `String?` | FK to services |
| `sellerId` | `String?` | FK to sellers |
| `variantCombinationId` | `String?` | FK to variant combos |
| `quantity` | `int` | Units bookinged |
| `priceAtPurchase` | `double` | Price snapshot |
| `status` | `String` | Per-item status |
| `services` | `Service?` | Included service |

## Payment — `@freezed`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `String` | UUID |
| `bookingId` | `String` | FK to bookings |
| `transactionId` | `String?` | Chapa transaction ID |
| `paymentMethod` | `String?` | Method used |
| `amount` | `double` | Payment amount |
| `currency` | `String` | Default: `ETB` |
| `status` | `String` | `pending`, `success`, `failed` |
| `chapaTxRef` | `String?` | Chapa reference |
| `chapaResponse` | `Map<String, dynamic>?` | Raw webhook data |
| `paymentData` | `Map<String, dynamic>?` | Additional data |
| `paidAt` | `DateTime?` | Payment timestamp |
| `refundedAt` | `DateTime?` | Refund timestamp |
| `refundReason` | `String?` | Refund reason |

## BookingStatusHistory — `@freezed`

| Field | Type | Description |
|-------|------|-------------|
| `id` | `String` | UUID |
| `bookingId` | `String` | FK to bookings |
| `oldStatus` | `String?` | Previous status |
| `newStatus` | `String` | New status |
| `updatedBy` | `String?` | Who made the change |
| `notes` | `String?` | Change reason |
| `createdAt` | `DateTime?` | Timestamp |

## Related

- [Bookings Feature](../features/bookings.md) — Booking management
- [Payments Feature](../features/payments.md) — Chapa integration
- [DB: Bookings](../../supabase/tables/bookings.md) — Bookings table schema
