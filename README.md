# BFA Result System

A web-based examination result management system developed for the **Department of Fine Arts** to digitize and streamline the entire result processing workflow — from internal marks entry to final result publication — within a multi-role, session-based web application.

---

## 🎓 Overview

The BFA Result System is a full-stack PHP/MySQL web application designed to replace the manual, paper-based result processing pipeline for undergraduate (Hons) programmes. It manages the full examination lifecycle: course and session management, teacher-wise internal marks entry, tabulator-led final marks processing, GPA/CGPA calculation, improvement exam handling, and PDF report generation — all within three dedicated portals for Admins, Teachers, and Tabulators (Exam Committee members).

---

## ✨ Features

### Admin Panel
- Secure admin login with session management and password reset via email OTP
- **Department Management** — add, update, delete university department records
- **Teacher Management** — add, update, delete teacher profiles with designations and contact info
- **Student Management** — add, update, delete student records; change student active/passed-out status
- **Course Management** — add, update, delete courses with credit hour and course type (theory/viva voce)
- **Assign Courses to Sessions** — map courses to specific academic sessions and semesters
- **Exam Committee Management** — create and manage exam committees (tabulators); assign committee members
- **External Member Management** — manage external examiner profiles linked to exam committees
- **Improvement Eligibility** — mark students as eligible for improvement examinations
- **Account Settings** — change admin email and password

### Teacher Panel
- Secure teacher login with session management
- **Assigned Course List** — view all courses assigned to the logged-in teacher by session and semester
- **Internal Marks Entry** — add and update internal (continuous assessment) marks for enrolled students
- **Course-wise Internal Marks PDF** — generate and download printable internal mark sheets per course
- **CGPA Calculation** — semester-wise CGPA calculation per student
- **Profile Update** — update personal profile information

### Tabulator Panel (Exam Committee)
- Secure tabulator login with session management
- **Final Marks Entry** — enter theory and viva voce final examination marks for each course
- **Improvement Marks Entry** — enter improvement examination marks for eligible students
- **Result Processing** — initiate, pause, and resume result computation; GPA/CGPA grading logic built in
- **Publish Result** — publish finalized semester results for student viewing
- **PDF Report Generation**
  - Course-wise mark sheets (theory and viva voce)
  - Course-wise improvement mark sheets
  - Internal marks report per course
  - Final result tabulation sheet
  - Student list for third examiner
- **1st & 2nd Semester Summary** — combined semester result views

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP 7.3+ |
| Database | MySQL (MariaDB) |
| Frontend | HTML, CSS, Bootstrap 4 |
| JavaScript | jQuery, Popper.js |
| PDF | mPDF (via Composer) |
| Icons | Font Awesome 5 |

---

## 📁 Project Structure

```
bfa_result_system/
├── index.php                          # Entry point / redirect
├── bfa_result_system.sql              # Full database dump
│
├── admin_panel/
│   ├── index.php                      # Admin login
│   ├── home.php                       # Dashboard
│   ├── add_department.php             # Department management
│   ├── view_department_information.php
│   ├── ...                            # modify, delete
│   ├── add_teacher.php                # Teacher management
│   ├── view_teacher_information.php
│   ├── ...                            # modify, delete
│   ├── add_student.php                # Student management
│   ├── view_student_information.php
│   ├── change_student_status.php
│   ├── ...                            # modify, delete
│   ├── add_course.php                 # Course management
│   ├── assign_course_to_session.php
│   ├── ...                            # view, modify, delete
│   ├── add_exam_committee.php         # Exam committee (tabulators)
│   ├── ...                            # view, modify, delete
│   ├── add_external_member.php        # External examiners
│   ├── ...                            # view, modify, delete
│   ├── improvement_eligibility.php
│   └── lib/                           # DB connection, shared layout
│
├── teacher/
│   ├── index.php                      # Teacher login
│   ├── assigned_course_list.php       # Home — assigned courses
│   ├── add_internal_marks.php         # Internal marks entry
│   ├── update_internal_marks.php
│   ├── course_wise_internal_marks_pdf.php
│   ├── semester_wise_cgpa_calculation.php
│   └── lib/
│
├── tabulator/
│   ├── index.php                      # Tabulator login
│   ├── home.php                       # Dashboard
│   ├── enter_final_marks.php          # Theory & viva voce final marks
│   ├── view_final_marks.php
│   ├── ...                            # viva voce variants
│   ├── enter_improvement_marks.php    # Improvement exam marks
│   ├── view_improvement_marks.php
│   ├── ...                            # viva voce variants
│   ├── start_result_processing.php
│   ├── pause_resume_result_processing.php
│   ├── publish_result.php
│   ├── course_wise_pdf.php            # PDF reports
│   ├── final_result_pdf.php
│   ├── student_list_of_3rd_examiner_pdf.php
│   ├── ...                            # improvement & internal mark PDFs
│   ├── vendor/                        # Composer dependencies (mPDF)
│   └── lib/
│
└── css / js / images /                # Static assets (per panel)
```

---

## ⚙️ Local Setup

### Prerequisites
- PHP 7.3+ (tested on PHP 7.3 / MariaDB 10.4)
- MySQL or MariaDB
- Apache (XAMPP/WAMP/LAMP) or PHP's built-in server
- Composer (for mPDF PDF generation in the tabulator panel)

### Steps

**1. Clone the repository**

```bash
git clone https://github.com/RejwanAhmed/bfa_result_system.git
cd bfa_result_system
```

**2. Set up the database**

Import `bfa_result_system.sql` into your MySQL server:

```bash
mysql -u root -p < bfa_result_system.sql
```

**3. Configure database connection**

Update the `lib/db_connection.php` file inside each panel directory (`admin_panel/lib/`, `teacher/lib/`, `tabulator/lib/`):

```php
<?php
    $conn = mysqli_connect("localhost", "your_db_user", "your_db_password", "bfa_result_system");
?>
```

**4. Install Composer dependencies** (for PDF generation in tabulator panel)

```bash
cd tabulator
composer install
```

**5. Run the project**

```bash
php -S localhost:8080
```

**6. Open in browser**

| Panel | URL |
|---|---|
| Admin Login | http://localhost:8080/admin_panel/ |
| Teacher Login | http://localhost:8080/teacher/ |
| Tabulator Login | http://localhost:8080/tabulator/ |

---

## 👨‍💻 Developer

**Rejwan Ahmed**
- GitHub: [@RejwanAhmed](https://github.com/RejwanAhmed)

---

## 📄 License

This project is intended for academic and institutional use. All rights reserved.
