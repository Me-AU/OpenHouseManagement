# Local setup

Use PHP 8.1 or later, Composer, Node.js with npm, and a local MySQL database.

1. Clone the application and install its dependencies.

   ```sh
   git clone https://github.com/Me-AU/OpenHouseManagement.git
   cd OpenHouseManagement
   composer install
   npm ci
   ```

2. Copy `.env.example` to `.env`. Set the MySQL connection values for a local database. Then generate the application key and run the migrations.

   ```sh
   php artisan key:generate
   php artisan migrate
   ```

3. Build the frontend assets and start Laravel.

   ```sh
   npm run build
   php artisan serve
   ```

Open `http://localhost:8000`. For frontend development, run `npm run dev` in a separate terminal. The evaluator, student, group, and administrator workflows depend on the roles and project data available in the local database.
