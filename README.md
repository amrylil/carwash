```markdown
# 🚗 Car Wash Booking - Backend (Laravel 12)

Project ini adalah aplikasi sederhana untuk **booking layanan cuci mobil**, dibuat dengan Laravel 12 sebagai bagian dari challenge backend.

## 📌 Fitur Utama

-   Manajemen **Users** (pelanggan)
-   Manajemen **Cars** (mobil milik user)
-   Manajemen **Services** (layanan cuci mobil)
-   **Booking** layanan cuci mobil
-   **Payment** untuk booking

## 🗄️ ERD (Entity Relationship Diagram)
```

Users (id, name, email, password)
└── hasMany Cars
└── hasMany Bookings

Cars (id, user_id, plate_number, brand, model)
└── belongsTo User
└── hasMany Bookings

Services (id, name, description, price)
└── hasMany Bookings

Bookings (id, user_id, car_id, service_id, booking_date, status)
└── belongsTo User
└── belongsTo Car
└── belongsTo Service
└── hasOne Payment

Payments (id, booking_id, amount, payment_method, status)
└── belongsTo Booking
