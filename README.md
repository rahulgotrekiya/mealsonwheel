# Meals on Wheels

A pet food marketplace built with Laravel. Customers shop, merchants supply, and the platform holds
the stock and handles delivery.

---

## What it does

**Customers** browse a catalog, search and filter it, build a basket as a guest or signed in, check
out, follow their orders and download invoices.

**Merchants** are suppliers, not shippers. They apply to join, list products for review, keep their
own stock levels current, and see what they have sold and earned — never who bought it.

**Admins** run the store: the catalog, the review queue for merchant listings, the order lifecycle,
merchant applications, accounts, and reporting.

## Screenshots

### Storefront

| Home | Category |
|---|---|
| ![Home page](docs/screenshots/home.png) | ![Dog category](docs/screenshots/shop.png) |
| **Product** | **Cart** |
| ![Product page](docs/screenshots/product.png) | ![Cart](docs/screenshots/cart.png) |
| **Checkout** | **Order confirmation email** |
| ![Checkout](docs/screenshots/checkout.png) | ![Confirmation email in Mailpit](docs/screenshots/email.png) |
| **My orders** | **Order detail** |
| ![Order history](docs/screenshots/orders.png) | ![Order detail](docs/screenshots/order.png) |

### Merchant panel

| Dashboard | My products |
|---|---|
| ![Merchant dashboard](docs/screenshots/merchant-dashboard.png) | ![Merchant products](docs/screenshots/merchant-products.png) |
| **My sales** | |
| ![Merchant sales](docs/screenshots/merchant-sales.png) | |

### Admin panel

| Dashboard | Merchant approvals |
|---|---|
| ![Admin dashboard](docs/screenshots/admin-dashboard.png) | ![Merchant approvals](docs/screenshots/admin-merchants.png) |
| **Merchant earnings** | |
| ![Merchant earnings](docs/screenshots/admin-earnings.png) | |

## Stack

- PHP 8.4, Laravel 13
- MariaDB 11 in development and production; the test suite runs on in-memory SQLite
- Bootstrap 5, served as static assets — no frontend build step
- Docker for a release image

## Setting up on a new machine

Three ways: install PHP and MariaDB yourself, let Docker run everything, or on Windows use XAMPP
for the database.

### Option A: on your machine

**1. Install**

- PHP 8.4 with the extensions `bcmath`, `curl`, `dom`, `fileinfo`, `gd`, `intl`, `mbstring`,
  `pdo_mysql`, `xml`, `zip` (and `pdo_sqlite` to run the tests). `php -m` lists what is enabled.
- [Composer](https://getcomposer.org/download/) 2
- MariaDB 11
- Git

**2. Get the code**

```sh
git clone https://github.com/rahulgotrekiya/mealsonwheel.git
cd mealsonwheel
composer install
```

**3. Create the database**

```sh
sudo mariadb      # or: mariadb -u root -p
```

```sql
CREATE DATABASE mow_marketplace CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'mow_market'@'localhost' IDENTIFIED BY 'choose-a-password';
GRANT ALL PRIVILEGES ON mow_marketplace.* TO 'mow_market'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

**4. Configure**

```sh
cp .env.example .env
php artisan key:generate
```

Open `.env` and set `DB_PASSWORD` to the password chosen above. `DB_DATABASE` and `DB_USERNAME`
already match.

**5. Build the tables and demo data, then start**

```sh
php artisan migrate --seed
php artisan serve            # http://localhost:8000
```

### Option B: with Docker

Needs only Docker. MariaDB and a mail catcher come with it; the database settings are set in
`compose.yaml`, so `.env` needs no editing.

```sh
git clone https://github.com/rahulgotrekiya/mealsonwheel.git
cd mealsonwheel
cp .env.example .env
# The source folder is mounted into the container, so vendor/ must exist on the host.
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD":/app -w /app composer:2 install --ignore-platform-reqs
docker compose up -d --build                           # http://localhost:8000
docker compose exec app php artisan key:generate
docker compose exec app php artisan migrate --seed
```

Outgoing mail is caught at http://localhost:8025.

### Option C: Windows with XAMPP

XAMPP's own PHP is 8.2 and this project needs **PHP 8.4**, so XAMPP is used **only for its database**
(MariaDB and phpMyAdmin). The site runs on a separate PHP 8.4 with `php artisan serve`. Do not
replace the `php` folder inside XAMPP.

**1. Install**

- [XAMPP](https://www.apachefriends.org/) — any recent version
- [PHP 8.4 for Windows](https://windows.php.net/download/) — the **VS17 x64 Non Thread Safe** zip
- [Visual C++ Redistributable](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist) (x64),
  which PHP needs to start
- [Git for Windows](https://git-scm.com/download/win)

**2. Set up PHP 8.4**

1. Extract the zip to `C:\php84`.
2. In that folder, copy `php.ini-development` and rename the copy to `php.ini`.
3. Open `php.ini` and remove the `;` at the start of these lines:
   ```ini
   extension_dir = "ext"
   extension=curl
   extension=fileinfo
   extension=gd
   extension=intl
   extension=mbstring
   extension=openssl
   extension=pdo_mysql
   extension=pdo_sqlite
   extension=zip
   ```
4. Add `C:\php84` to the Windows `Path` (Start → "Edit the system environment variables" →
   Environment Variables → Path → New). If `C:\xampp\php` is also in `Path`, remove it or move
   `C:\php84` above it.
5. Open a **new** PowerShell window and check:
   ```powershell
   php -v     # must say PHP 8.4
   php -m     # must list the extensions from Option A
   ```

**3. Install Composer**

Run [Composer-Setup.exe](https://getcomposer.org/Composer-Setup.exe). When it asks for PHP, choose
`C:\php84\php.exe`, not the one in XAMPP.

**4. Start the database and create it**

1. Open the **XAMPP Control Panel** and click **Start** next to **MySQL** (and **Apache**, which
   phpMyAdmin needs).
2. Go to http://localhost/phpmyadmin → **Databases** → name `mow_marketplace`, collation
   `utf8mb4_unicode_ci` → **Create**.

**5. Get the code and configure**

```powershell
git clone https://github.com/rahulgotrekiya/mealsonwheel.git
cd mealsonwheel
composer install
copy .env.example .env
php artisan key:generate
```

Open `.env` in a text editor and change the database user to XAMPP's default, which has no password:

```ini
DB_USERNAME=root
DB_PASSWORD=
```

**6. Build the tables and demo data, then start**

```powershell
php artisan migrate --seed
php artisan serve            # http://localhost:8000
```

Each time after this: start **MySQL** in the XAMPP Control Panel, then run `php artisan serve` in the
project folder.

| Windows problem | Fix |
|---|---|
| `'php' is not recognized` | `C:\php84` is not in `Path`, or the terminal was opened before you added it |
| Composer says it needs `php >=8.4` | Composer is using XAMPP's PHP. `where php` shows which one runs; fix `Path` and reinstall Composer with `C:\php84\php.exe` |
| `VCRUNTIME140.dll was not found` | Install the Visual C++ Redistributable |
| `could not find driver` | `extension=pdo_mysql` is still commented out in `C:\php84\php.ini` (`php --ini` shows which file is used) |
| Composer SSL / `openssl` error | `extension=openssl` is still commented out |
| MySQL will not start in XAMPP | Port 3306 is taken by another MySQL; stop that service or change XAMPP's port and `DB_PORT` |

### Email

`.env.example` sets `MAIL_MAILER=log`: nothing is sent, and every email is written to
`storage/logs/laravel.log`, so the site works with no network. To send real mail, set
`MAIL_MAILER=smtp` with your provider's `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`
and `MAIL_FROM_ADDRESS`, then run `php artisan config:clear`.

### If something goes wrong

| Error | Fix |
|---|---|
| `could not find driver` | Enable `pdo_mysql` in `php.ini` |
| `Access denied for user 'mow_market'` | `DB_PASSWORD` in `.env` does not match step 3 |
| `Connection refused` on port 3306 | Start MariaDB (`sudo systemctl start mariadb`) |
| `No application encryption key` | `php artisan key:generate` |
| Permission denied writing logs or uploads | Make `storage/`, `bootstrap/cache/` and `public/images/` writable |
| Changed `.env` but nothing happened | `php artisan config:clear` |
| Start the demo data over | `php artisan migrate:fresh --seed` (deletes everything) |

Seeded accounts, all with the password `password`:

| Account | Role |
|---|---|
| `admin@mealsonwheels.test` | admin |
| `customer@mealsonwheels.test` | customer, with an address and order history |
| `pawsome@` `whiskers@` `featherfur@` | approved merchants |
| `newsupplier@` | merchant awaiting approval |

## Checks

```sh
php artisan test             # 282 tests
./vendor/bin/pint            # formatting; --test to check without writing
```

CI runs both on every push, once against SQLite and once against MariaDB, then builds the Docker
image and smoke-tests the running container.

The MariaDB job is not redundant. `SELECT … FOR UPDATE` is a no-op under SQLite, so the row locking
that protects checkout from overselling is only genuinely exercised there.

---

## Decisions worth explaining

### Merchants supply; the platform fulfils

A merchant sends stock to the warehouse and is paid for what sells. They never handle delivery, so
an order carries a **single status that only an admin advances** — no sub-orders, no per-line status,
and nothing identifying a customer ever reaches a supplier's screen.

This keeps a multi-supplier basket simple: one order, one status, one delivery, with each merchant
seeing only their own lines and their own share of the value.

### Order lines are a historical record

`order_items` stores the `unit_price`, `seller_id` and `commission_rate` that applied **at the moment
of sale**, and nothing recomputes them afterwards. Editing a product's price, changing its supplier,
or altering the commission rate cannot rewrite what an order was worth or what a merchant earned.

Without this, every historical total would drift whenever the catalog was edited. It is the single
most important decision in the schema, and `OrderTotalsTest` exists to hold it.

### Checkout is atomic and takes a lock

Placing an order creates the order, its lines, decrements stock and empties the basket inside one
transaction. Products are re-read under `lockForUpdate` inside that transaction rather than trusted
from the basket, so two customers racing for the last unit cannot both win.

### Rich text is cleaned on the way in

Product descriptions are written in an editor and rendered as HTML, which makes them the one place
where somebody else's markup reaches a customer's browser — and merchants sign themselves up. The
text is sanitised by a model mutator, so every write is covered: forms, seeders, console commands,
anything added later.

### Two panels, one layout

Admin and merchant share `layouts/panel`. Only `App\Support\PanelMenu` differs between them, so
adding a screen means adding a menu entry, not duplicating markup.

### Figures come from one place

`App\Support\SalesReport` computes every money figure, optionally narrowed to one supplier. The
admin dashboard, the merchant dashboard and the earnings report are the same class asked different
questions, so the store and its suppliers cannot end up reading different books. A test reconciles
the admin's grouped query against each merchant's own report.

## Where things live

| Concern | Code |
|---|---|
| Basket, for guests and signed-in customers alike | `app/Support/Cart.php` |
| Turning a basket into an order | `app/Actions/PlaceOrder.php` |
| Creating and updating products, including uploads | `app/Actions/SaveProduct.php` |
| Sales figures, whole-store or per supplier | `app/Support/SalesReport.php` |
| Sanitising editor output | `app/Support/RichText.php` |
| Staff sidebar, per role | `app/Support/PanelMenu.php` |
| Roles, statuses and order states | `app/Enums/` |
| Invoices and reports | `resources/views/pdf/` |

## Conventions

- Routes are named and referenced with `route()`, never a hand-written path.
- Authorization lives in policies, not in controller conditionals.
- Money is `decimal(10,2)` everywhere. Never a float column.
- Uploads are validated for type and size, and the framework names every stored file — a
  client-supplied filename is never trusted.
- Deliberate simplifications carry a `// NOTE:` comment naming the ceiling and what would lift it.
- One branch per stage of work, one pull request, merged only when CI is green.
