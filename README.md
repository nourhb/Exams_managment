# Exams Management

## Screenshots

![Home screen](screenshots/home.png)

![Mobile view](screenshots/mobile.png)


A simple exams management web app with role-based access for **Admin** and **Enseignant** (teacher).

Repository: `https://github.com/nourhb/Exams_managment.git`

## Tech stack

- PHP (server-side pages)
- MySQL (database)
- Tailwind CSS (styling) + PostCSS tooling (optional build step)

## Project structure (high level)

- `public/`: web root (PHP pages, assets, dashboards)
- `public/Admin_dash/`: admin dashboard
- `public/Ensg_dash/`: teacher dashboard
- `myissat (1).sql`: database dump
- `public/connexion.php`: authentication + database connection

## Database setup

1. Create a MySQL database named `myissat`.
2. Import `myissat (1).sql`.
3. Ensure there is a `login` table with at least:
   - `id`
   - `mot_de_passe`
   - `role` (values like `Admin` or `Enseignant`)

## Configure DB credentials

Update the connection in `public/connexion.php` to match your MySQL credentials:

```php
$bdd = new PDO('mysql:host=localhost;dbname=myissat;', 'root', '');
```

## Run locally (Windows)

- Use XAMPP/WAMP/Laragon (Apache + PHP + MySQL).
- Point the web server document root to the `public/` folder.
- Import the SQL dump, then open the app in the browser.

## (Optional) Tailwind build

If you want to rebuild Tailwind assets, install Node dependencies and run:

```bash
npm install
npm run build
```

