# Product Management App

A Flutter app for managing products and categories, backed by a Laravel REST API. It saves the lists on the phone, so you can still view them offline.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)

<p align="center">
  <img src="docs/images/products.jpg" alt="Products grouped by category" width="24%">
  <img src="docs/images/filters.jpg" alt="Filter by category and price" width="24%">
  <img src="docs/images/add-product.jpg" alt="Add product form" width="24%">
  <img src="docs/images/categories.jpg" alt="Category list" width="24%">
</p>

The products shown are sample data.

## Features

- List, add, update and delete products and categories
- Upload product images
- Search products, and filter them by category and price
- View the last loaded products and categories offline, from a local Hive database
- Deleting a category also deletes its products

## Tech stack

| Part | Technology |
|---|---|
| Mobile app | Flutter, Provider, Hive |
| API | Laravel 12, PHP 8.2+ |
| Database | SQLite by default, or MySQL |

## Run it

You need PHP 8.2+, Composer and a Flutter version that includes Dart 3.10.7 or newer.

```bash
git clone https://github.com/DahamiSathsarani/Product-Management-App.git
```

### 1. API

```bash
cd Product-Management-App/backend/product_api
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve --host=0.0.0.0
```

To use MySQL, set the `DB_*` values in `.env` before running the migrations.

### 2. Mobile app

Create a `.env` file in `frontend/product_mobile_app` with the API address:

```env
API_BASE_URL=http://10.0.2.2:8000/api
```

`10.0.2.2` is your computer as seen from the Android emulator. On a real phone, use your computer's local IP address.

```bash
cd Product-Management-App/frontend/product_mobile_app
flutter pub get
flutter run
```

## API

All paths start with `/api`. Replace `{type}` with `product` or `product-category`.

| Method | Path | Action |
|---|---|---|
| POST | `/{type}/create` | Create |
| GET | `/{type}/get-all` | List all |
| GET | `/{type}/get-one/{id}` | Get one |
| PUT | `/{type}/update/{id}` | Update |
| PATCH | `/{type}/soft-delete/{id}` | Change status |
| DELETE | `/{type}/delete/{id}` | Delete |

## Known limitations

- Offline mode is for viewing. Adding, editing and deleting need a connection, and product pictures don't load offline.
- The API has no sign-in, so keep it on a trusted network.
- Search and filters run on the server, so they need a connection.

## Author

**[Dahami Sathsarani](https://github.com/DahamiSathsarani)**
