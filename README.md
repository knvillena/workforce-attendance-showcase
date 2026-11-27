# Workforce & Attendance System

A web app for tracking employee attendance, schedules, leaves, and the records HR keeps around them.

> The source code is private. This repository holds an overview and screenshots. All data shown is sample data.

![Dashboard with today's headcount, schedules, and pending leaves](screenshots/dashboard.png)

## Features

- **Time clock:** clock in and out with webcam photo capture; each punch gets an early, late, or on-time status.
- **Attendance:** filter, add, edit, and archive entries, review the photo for each punch, and export to Excel.
- **Schedules:** a monthly calendar for everyone or one employee, and a personal "my schedule" view.
- **Leaves:** requests with approve, reject, and pending states, plus configurable leave types and groups.
- **Employees:** profiles with attendance history, violations, issued items, and rate history.
- **Reports:** attendance with hours and estimated pay, exportable to Excel, plus birthday, employee, schedule, and account reports.
- **Access control:** roles with a permission matrix, and user impersonation.
- **Audit log:** a record of changes across the system.
- **Interface:** light and dark themes.

## Built with

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, TanStack Router, Query and Table, React Hook Form, Zod, Tailwind CSS 4, shadcn/ui, Recharts |
| Backend | Laravel 13, Sanctum, spatie/laravel-permission, spatie/laravel-activitylog, Laravel Excel |
| Data | MySQL |
| Testing and tooling | PHPUnit, Biome, pnpm |

## Screenshots

### Attendance trends

![Attendance for the last 14 days split into present, late, and absent](screenshots/trends.png)

### Attendance records

![Attendance table with filters and clock-in and clock-out statuses](screenshots/attendances.png)

### Schedules

![Monthly shift calendar](screenshots/schedules.png)

### Employees

![Employee directory with department, job title, and status](screenshots/employees.png)

### Employee attendance history

![One employee's attendance history with statuses](screenshots/employee-history.png)

### Attendance report

![Attendance report with total hours and estimated pay](screenshots/attendance-report.png)

### Login

![Login page with a link to the time clock](screenshots/login.png)
