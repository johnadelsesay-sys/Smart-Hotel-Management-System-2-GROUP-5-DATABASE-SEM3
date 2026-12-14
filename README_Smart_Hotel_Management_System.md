# Smart Hotel Management System — Database README

## 1. Project overview

This repository/document set describes the PostgreSQL database for the **Smart Hotel Management System**. The supplied backup is named `FINAL PROJECT DATABASE.backup`, and the database name recorded in the archive is `smart_hotel_management_system`.

The database supports hotel records and operations such as:
- Hotel, room type, and room management
- Guest registration and reservations
- Check-in and check-out tracking
- Staff, departments, roles, and system users
- Invoices, payments, and refunds
- Additional hotel services and service usage
- Audit logging and night-audit summaries
- Reporting through SQL views

> **Scope:** The supplied file is a PostgreSQL custom-format database backup. It is not a plain `.sql` script and does not contain the separate application source code or user-interface project.

## 2. Database technology

- **DBMS:** PostgreSQL
- **Database:** `smart_hotel_management_system`
- **Schema:** `public`
- **Backup format:** PostgreSQL custom archive
- **Archive metadata version:** PostgreSQL 18.6

## 3. Main database tables

The archive identifies 18 tables:

| Table | Purpose |
|---|---|
| `hotel` | Hotel identity and contact details |
| `department` | Hotel departments |
| `staff` | Staff records and employment details |
| `role` | User roles |
| `system_users` | User accounts and role assignments |
| `guest` | Guest details |
| `room_type` | Room categories, capacity, and prices |
| `room` | Hotel rooms and room status |
| `reservation` | Guest room bookings and dates |
| `check_in` | Guest check-in records |
| `check_out` | Guest check-out records |
| `invoice` | Reservation invoices and status |
| `payment` | Payments received against invoices |
| `refund` | Refund records linked to payments |
| `service` | Additional hotel services |
| `service_usage` | Services used during reservations |
| `audit_log` | User/action history |
| `night_audit` | Daily operational audit totals and report content |

## 4. Views

Six reporting views are included:

- `hotel_booking_summary` — reservation, guest, room, and room-type details.
- `room_availability_report` — room number, type, price, and status.
- `guest_payment_report` — guest and payment information.
- `daily_revenue_report` — daily payment count and revenue total.
- `hotel_service_usage_report` — services used by guests and calculated cost.
- `staff_department_report` — staff information with department names.

## 5. Stored procedures

The archive contains these procedures:

- `register_guest`
- `create_reservation`
- `checkout_guest`
- `process_payment`
- `process_refund`
- `delete_payment`

They support guest registration, reservation creation, check-out, payment processing, refund processing, and payment deletion with audit logging.

## 6. Trigger functions

The archive contains five trigger functions:

- `check_reservation_dates()`
- `log_new_reservation()`
- `log_payment_delete()`
- `update_invoice_status()`
- `update_room_status()`

**Important:** The archive inspection identified the functions but did not show trigger objects attaching them to table events. After restoring the database, verify whether triggers are attached before relying on automatic trigger execution.

## 7. Restore the database

### Option A — pgAdmin

1. Open pgAdmin and connect to the PostgreSQL server.
2. Create a target database named `smart_hotel_management_system`, or choose another empty target database.
3. Right-click the target database and select **Restore**.
4. Browse to `FINAL PROJECT DATABASE.backup`.
5. Select/detect the **Custom** archive format.
6. Review the restore options and start the restore.
7. Open the **Messages** tab and check for errors.
8. Refresh the `public` schema and confirm that the tables, views, functions, and procedures are visible.

Do not restore over a database containing important information unless you have a separate backup and understand the overwrite/clean options.

### Option B — command line

Use a PostgreSQL `pg_restore` utility compatible with the server version. Example:

```bash
createdb -U postgres smart_hotel_management_system

pg_restore   -U postgres   -d smart_hotel_management_system   --verbose   "FINAL PROJECT DATABASE.backup"
```

If the target database already exists, do not add destructive options such as `--clean` unless you intentionally want existing objects dropped.

## 8. Basic verification queries

Run these in pgAdmin Query Tool after restoration:

```sql
-- Confirm the current database
SELECT current_database();

-- List tables in the public schema
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public'
  AND table_type = 'BASE TABLE'
ORDER BY table_name;

-- Check guest records
SELECT COUNT(*) FROM public.guest;

-- View a sample of bookings
SELECT *
FROM public.hotel_booking_summary
LIMIT 10;

-- Check room availability
SELECT *
FROM public.room_availability_report
ORDER BY room_number;

-- Review recent payments
SELECT *
FROM public.payment
ORDER BY payment_date DESC
LIMIT 10;

-- Inspect trigger attachment
SELECT event_object_table, trigger_name, action_timing, event_manipulation
FROM information_schema.triggers
WHERE trigger_schema = 'public'
ORDER BY event_object_table, trigger_name;
```

## 9. Operational testing checklist

Before using the database for real hotel operations, test with non-production data:

- Register a guest.
- Create a reservation and verify the room status.
- Test that check-out is later than check-in.
- Record check-in and check-out activity.
- Create an invoice and process a payment.
- Process a refund and verify the audit record.
- Test payment deletion and confirm audit behavior.
- Record a service usage item.
- Run each reporting view.
- Confirm user permissions and role restrictions.

## 10. Security notes

- Never store plaintext passwords in `system_users.password`. Use a secure password-hashing method in the application.
- Do not publish database passwords or real guest identity information.
- Grant database permissions according to each user's role.
- Keep regular backups and test that they can be restored.
- Restrict access to guest personal data and payment-related records.

## 11. Known inspection limitations

The backup is a binary PostgreSQL custom archive. Its object metadata was inspected to identify the database structure, but readable row contents and exact record counts were not available during this inspection. Confirm actual row counts and sample data after restoration. The archive includes trigger functions, but trigger attachment must be checked in the restored database.

## 12. Related report

See **Smart_Hotel_Management_System_Database_Report.docx** for the formal project report, including the database design, relationships, stored procedures, views, workflows, and recommendations.
