# Warkah Module

This module adds a simple `warkah` table and a form to upload associated documents.

Steps to enable:

1. Import the SQL file `database/002_create_warkah_table.sql` into your MySQL database `Arsip_Bon_Warkah` (use phpMyAdmin or `mysql` CLI).

2. Ensure folder `Assets/uploads/warkah/` is writable by the webserver (on Windows with XAMPP this typically works by default).

3. Access the module at: `http://localhost/Arsip_Bon_Warkah/Modules/Warkah/index.php` and add records via `tambah.php`.

Notes:
- Uploaded files are stored under `Assets/uploads/warkah/<nomor_warkah>/` and relative paths are saved in the DB.
- This is a minimal integration; you may want to add stricter file type/size validation and authentication checks.
