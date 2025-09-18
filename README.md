# Car Wash Booking - Backend (Laravel 12)

Project ini adalah aplikasi sederhana untuk **booking layanan cuci mobil**, dibuat dengan Laravel 12 sebagai bagian dari challenge backend.

### Database Schema (ERD)

#### 👤 Users Table

| Field        | Type      | Constraints      | Description                  |
| ------------ | --------- | ---------------- | ---------------------------- |
| `id`         | UUID      | Primary Key      | Unique user identifier       |
| `name`       | VARCHAR   | Required         | Full name of the user        |
| `email`      | VARCHAR   | Required, Unique | User email address           |
| `password`   | VARCHAR   | Required         | Encrypted password hash      |
| `created_at` | TIMESTAMP | Auto             | Record creation timestamp    |
| `updated_at` | TIMESTAMP | Auto             | Record last update timestamp |

#### 🚙 Cars Table

| Field          | Type      | Constraints      | Description                    |
| -------------- | --------- | ---------------- | ------------------------------ |
| `id`           | UUID      | Primary Key      | Unique car identifier          |
| `user_id`      | UUID      | Foreign Key      | References `users.id`          |
| `plate_number` | VARCHAR   | Required, Unique | Vehicle license plate number   |
| `brand`        | VARCHAR   | Required         | Car manufacturer (Toyota, etc) |
| `model`        | VARCHAR   | Required         | Car model (Camry, Avanza, etc) |
| `created_at`   | TIMESTAMP | Auto             | Record creation timestamp      |
| `updated_at`   | TIMESTAMP | Auto             | Record last update timestamp   |

#### 🧽 Services Table

| Field         | Type      | Constraints | Description                        |
| ------------- | --------- | ----------- | ---------------------------------- |
| `id`          | UUID      | Primary Key | Unique service identifier          |
| `name`        | VARCHAR   | Required    | Service name (Basic Wash, Premium) |
| `description` | TEXT      | Nullable    | Detailed service description       |
| `price`       | DECIMAL   | Required    | Service price (precision: 10,2)    |
| `created_at`  | TIMESTAMP | Auto        | Record creation timestamp          |
| `updated_at`  | TIMESTAMP | Auto        | Record last update timestamp       |

#### 📅 Bookings Table

| Field          | Type      | Constraints      | Description                                              |
| -------------- | --------- | ---------------- | -------------------------------------------------------- |
| `id`           | UUID      | Primary Key      | Unique booking identifier                                |
| `user_id`      | UUID      | Foreign Key      | References `users.id`                                    |
| `car_id`       | UUID      | Foreign Key      | References `cars.id`                                     |
| `service_id`   | UUID      | Foreign Key      | References `services.id`                                 |
| `booking_date` | DATETIME  | Required         | Scheduled service date and time                          |
| `status`       | ENUM      | Default: pending | Status: `pending`, `confirmed`, `completed`, `cancelled` |
| `created_at`   | TIMESTAMP | Auto             | Record creation timestamp                                |
| `updated_at`   | TIMESTAMP | Auto             | Record last update timestamp                             |

#### 💳 Payments Table

| Field            | Type      | Constraints         | Description                            |
| ---------------- | --------- | ------------------- | -------------------------------------- |
| `id`             | UUID      | Primary Key         | Unique payment identifier              |
| `booking_id`     | UUID      | Foreign Key, Unique | References `bookings.id` (one-to-one)  |
| `amount`         | DECIMAL   | Required            | Payment amount (precision: 10,2)       |
| `payment_method` | ENUM      | Required            | Method: `cash`, `transfer`, `e-wallet` |
| `status`         | ENUM      | Default: unpaid     | Status: `paid`, `unpaid`               |
| `created_at`     | TIMESTAMP | Auto                | Record creation timestamp              |
| `updated_at`     | TIMESTAMP | Auto                | Record last update timestamp           |

## 🔗 Entity Relationships

-   **Users** → **Cars**: One-to-Many
-   **Users** → **Bookings**: One-to-Many
-   **Cars** → **Bookings**: One-to-Many
-   **Services** → **Bookings**: One-to-Many
-   **Bookings** → **Payments**: One-to-One
