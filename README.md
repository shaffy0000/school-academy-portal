# School & Academy Portal

**A multi-tenant school management portal with separate Admin, Teacher and Student workspaces, built on React and Supabase.**

> 🔒 **Source code is private.** This repository is a showcase of the project.

![Portal sign-in (Admin)](screenshots/01-login-admin.png)

---

## Overview

The School & Academy Portal is a web app that schools, academies and coaching centres use to run their day-to-day academics: classes, subjects, staff, students, attendance, marks, study material and announcements. One deployment serves **multiple institutions**. Each institution's data is isolated at the database level with Postgres **row-level security**, and each user sees only the workspace for their role.

The vocabulary can be customised per institution. A school may say *Class / Section / Exam* while an academy uses *Batch / Group / Test*, and the whole UI follows the institution's terminology.

## Key features

### Role-based sign-in
- One sign-in screen with **Admin**, **Teacher** and **Student** tabs, each styled for its role.
- Admin sign-in adds a **second factor** (a 6-digit security PIN) on top of the password.
- Protected routes send each user to their own area (`/admin`, `/teacher`, `/student`).

### Admin workspace
- **Dashboard** with counts of students, teachers, classes and assessments.
- **Classes / sections** (groups and subgroups) and **subjects**, including which subjects each class takes.
- **Teachers** and **students**: create accounts, roll numbers, contact and parent details, plus **bulk CSV import** of students.
- **Assessments**: define exam or test types and schedule assessments.
- **Study material**: upload notes and PDFs per class and subject (Supabase Storage).
- **Announcements** to the institution.
- **Settings**: institution profile, **custom terminology** (group, subgroup and assessment labels) and data cleanup tools.

### Teacher workspace
- **Daily attendance** for a class with one-click "Mark All Present" and an attendance history view.
- **Gradebook**: create a test or exam, enter marks per student, and see class average, highest and lowest.
- Upload **study notes** and post **announcements** to their classes.

### Student workspace
- **Dashboard** with attendance percentage, average marks, study items and the latest announcements.
- **My attendance**, **my marks** (per assessment), **notes / study material** and **announcements**.

## Tech stack

![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite_8-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?logo=tailwindcss&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router_7-CA4245?logo=reactrouter&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_+_RLS-4169E1?logo=postgresql&logoColor=white)

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite 8, Tailwind CSS v4, React Router 7 |
| Auth | Supabase Auth with role-based profiles |
| Database | Supabase Postgres with row-level security policies and helper SQL functions |
| Files | Supabase Storage (study material) |

## Screenshots

> The app sits behind authentication, so only the public sign-in screens are shown here.

| | |
|---|---|
| **Admin sign-in (password + security PIN)** | **Teacher sign-in** |
| ![Admin](screenshots/01-login-admin.png) | ![Teacher](screenshots/02-login-teacher.png) |
| **Student sign-in** | **Mobile** |
| ![Student](screenshots/03-login-student.png) | ![Mobile](screenshots/04-login-mobile.png) |

## Architecture

```
src/
  admin/pages/      Dashboard, Groups, Subjects, Teachers, Students,
                    Assessments, Notes, Announcements, Settings
  teacher/pages/    Dashboard, Attendance, Marks, Notes, Announcements
  student/pages/    Dashboard, Attendance, Marks, Notes, Announcements
  shared/           LoginPage, ProtectedRoute, AppLayout, Modal, StatCard ...
  hooks/            useAuth (session + role), useInstitution (tenant + terminology)
  lib/              supabase client, terminology helpers
supabase/
  migrations/       full schema: institutions, profiles, groups, subjects,
                    group_subjects, students, assessment_types, assessments,
                    marks, attendance, notes, announcements, fee_structures,
                    fee_payments + RLS policies
```

- **Multi-tenancy.** Every record belongs to an `institution`. SQL helper functions (`get_user_institution_id`, `get_user_role`) are used inside RLS policies, so users can only read and write their own institution's data and only what their role allows.
- **Profiles.** A trigger (`handle_new_user`) creates a profile with a role whenever an auth user is created.
- **Terminology layer.** UI labels come from the institution's settings, so the same app fits schools, colleges and academies.

## Status

🚧 **In development.** Admin, teacher and student workspaces are built on the full schema. Fee structures and payments exist in the database schema and are next on the roadmap for the UI.

---

<sub>Screenshots were taken from a local build. No accounts were signed in to.</sub>
