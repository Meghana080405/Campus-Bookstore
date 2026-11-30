# Campus Bookstore

Campus Bookstore is an original PHP and MySQL project for an internship final review. Students can browse books, add them to a cart and place an order for campus pickup. Staff manage book listings, check stock and prepare orders. Customers pay at pickup.

## Run with XAMPP on Windows

1. Start **MySQL** in the XAMPP Control Panel. Start **Apache** to use phpMyAdmin.
2. Open [phpMyAdmin](http://localhost/phpmyadmin/). Import `database/schema.sql`, then import `database/demo.sql` for sample books.
3. In PowerShell, open the extracted `campus-bookstore` folder. If your MySQL settings differ from the defaults in `config.example.php`, copy it to `config.local.php` and enter your local values. Keep that file private.
4. Start the PHP server. Leave this window open.

   ```powershell
   C:\xampp\php\php.exe -S 127.0.0.1:8080 -t public
   ```

5. Open [localhost:8080](http://localhost:8080). Create a customer account through the website. To create an admin account, use a second terminal in the same folder and enter a password when prompted.

   ```powershell
   C:\xampp\php\php.exe scripts/create-admin.php "Demo Admin" admin@example.test
   ```

On macOS or Linux with PHP 8.1+ and `pdo_mysql`, use `php` in place of the Windows PHP path. In every setup, `public/` is the web root.

## Run with Docker Compose

1. Copy `.env.example` to `.env` and set two different local passwords.
2. Run `docker compose up --build -d` from the project folder.
3. Open [localhost:8080](http://localhost:8080). The database container imports the schema and demo books on its first start with an empty volume.
4. Run `docker compose exec web php scripts/create-admin.php "Demo Admin" admin@example.test` to add an admin.

## Demo in four steps

1. Register a customer. Search for **SQL for the Classroom** and add a copy to the cart.
2. Place an order for campus pickup. Show its order ID, total and status.
3. Sign in as admin in a separate browser session. Open the order and mark it **Ready for pickup**. Check that the inventory count dropped by one.
4. Refresh the customer’s **My orders** page to show the changed status.

## How the code works

- `public/index.php` handles requests, account sessions and access checks. `public/style.css` styles the pages.
- `src/store.php` holds catalog queries, inventory updates and the checkout transaction. `src/views.php` renders the interface.
- `users` and `books` hold account and inventory records. An `orders` row belongs to a customer and has one or more `order_items` rows. Each item stores its purchase price and title, so editing the catalog does not change a past receipt.
- Checkout locks the relevant book rows, confirms stock, creates the order and saves the new stock counts in a single transaction. Admin edits use a revision check to prevent a stale form from overwriting the latest stock.
- The app uses PDO prepared statements, password hashing, session cookies and per-form verification tokens.

The example catalog uses fictional titles and author names. Use sample accounts and data for a classroom demonstration.
