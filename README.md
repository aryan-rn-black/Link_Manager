# Link_Manager

A professional and lightweight **Link & Resource Management System** developed using **HTML, CSS, and Vanilla JavaScript**.
The application helps users organize, track, manage, and maintain important links, study materials, references, certificates, work resources, and learning progress in a clean and user-friendly interface.

---

# Overview

Link_Manager is a browser-based management tool that allows users to:

* Store important links and resources
* Track progress using visual indicators
* Categorize records efficiently
* Search, filter, and sort data
* Import and export records in JSON format
* Recover deleted records
* Maintain persistent storage using LocalStorage

The project is fully client-side and requires no backend or database setup.

---

# Key Features

## Record Management

Users can create and manage records containing:

* Topic / Title
* URL / Link
* Description
* Date
* Progress Percentage
* Importance Rating
* Category

---

## Progress Tracking

* Visual progress bar display
* Completion percentage tracking
* Remaining progress indicator

---

## Star Rating System

* Interactive 1–5 importance rating
* Visual highlighting for priorities

---

## Search and Filtering

### Search Support

Search records by:

* Topic
* Description
* Link

### Filter Support

Filter records by:

* Category
* Star Rating

---

## Sorting Functionality

Sort records based on:

* Date
* Progress
* Importance
* Alphabetical Topic Order

Supports both ascending and descending order.

---

# Import & Export System

## Export Features

Download records as:

* `recordlink.json`
* `Deleterecordlink.json`

## Import Features

Supports:

* Merge Mode
* Replace Mode

This enables easy backup, migration, and data portability.

---

# Deleted Records Management

Deleted records are temporarily stored separately instead of being permanently removed.

Features include:

* Deleted records preview
* Individual restore option
* Restore all deleted records
* Permanent delete option

---

# Auto Export Functionality

Automatically downloads backup files after a specified interval.

Useful for:

* Backup automation
* Data safety
* Offline storage maintenance

---

# Data Storage

The application uses the browser's LocalStorage API.

Storage Keys:

```javascript id="85vtd4"
recordlink.json
Deleterecordlink.json
```

No external database is required.

---

# Technologies Used

* HTML5
* CSS3
* JavaScript (Vanilla JS)
* LocalStorage API

---

# User Interface Features

* Responsive layout
* Card-based UI design
* Interactive popup details view
* Dynamic rendering
* Modern button styling
* Clean and minimal design structure

---

# Project Structure

```bash id="t7sm2d"
Link_Manager/
│
├── index.html
├── README.md
└── monster.ico
```

---

# Installation & Usage

## Run Locally

1. Clone or download the repository
2. Open `index.html` in any modern web browser
3. Start managing your records

No installation or dependencies required.

---

# Future Enhancements

Potential future improvements:

* Dark Mode
* Cloud Synchronization
* User Authentication
* Advanced Tagging System
* Drag & Drop Record Organization
* Database Integration
* Progressive Web App (PWA) Support

---

# Use Cases

Link_Manager is suitable for:

* Students
* Developers
* Researchers
* Professionals
* Certification Tracking
* Study Resource Management
* Bookmark Organization

---

# License

This project is open-source and available for educational and personal use.

---

# Author

Developed by Aryan.
