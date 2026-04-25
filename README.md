# Blood Bank Management System

## Overview
A web-based Blood Bank Management System where hospital staff can manage blood donors, track blood inventory, and handle queries through an admin panel.

## Technologies Used
- PHP (Backend)
- MySQL (Database)
- HTML, CSS, JavaScript (Frontend)
- Bootstrap (UI Design)
- XAMPP (Local Server)

## Features
- Donor Registration and Login
- Search Blood by Blood Group
- Donate Blood Form
- Need Blood Request Form
- Admin Dashboard to manage donors and queries
- Contact Us page
- Dynamic content managed through database

## Database Tables
- donor_details — stores donor information
- donor_info — stores registered user details
- admin_info — stores admin credentials
- blood — stores blood groups
- pages — stores dynamic page content
- contact_info — stores contact details
- contact_query — stores user queries
- query_stat — stores query status

## How to Run
1. Install XAMPP
2. Copy project folder to C:\xampp\htdocs\BDMS
3. Start Apache and MySQL in XAMPP
4. Open phpMyAdmin and create database: blood_donation
5. Import sql/blood_bank_database.sql
6. Open browser and go to: localhost/BDMS/bank/home.php

## Admin Login
- URL: localhost/BDMS/admin/login.php
- Username: admin
- Password: admin123

## Author
Pranav Ravindra Ghadi — BSc IT Graduate | Aspiring Data Analyst
Mumbai, Maharashtra
