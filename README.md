# Blessed Urlika Hospital Management System

## Project Title
Blessed Urlika hospital Management System

## Problem & Solution
Hospitals often manage patient records, appointments, doctor schedules, lab reports, and staff duties through disconnected processes, which can lead to delays, mistakes, and poor coordination. This system centralizes core hospital operations into a web-based platform, allowing administrators, doctors, lab staff, and dispensary users to manage appointments, availability, reports, and records from one place.

## Setup Instructions
1. Install XAMPP or WAMP and ensure Apache and MySQL are running.
2. Place the project folder in the web server root. For XAMPP, copy the project to `c:/xampp/htdocs/medical hospital`.
3. Start Apache and MySQL from the XAMPP control panel.
4. Create the database using the provided SQL files:
   - Import `hmsdb.sql`
   - If needed, also import `database_migration.sql`
5. Open the database configuration file at `include/config.php` and confirm the database credentials:
   - Host: `localhost`
   - Username: `root`
   - Password: empty by default
   - Database name: `hmsdb`
6. Open the project in your browser:
   - Visit `http://localhost/medical%20hospital/` or `http://localhost/medical hospital/` depending on your setup.
7. Log in using the appropriate credentials for the relevant module (admin, doctor, lab, dispensary, or staff).
8. If you encounter database connection issues, verify that MySQL is running and that the database name and credentials in `include/config.php` match your local setup.
