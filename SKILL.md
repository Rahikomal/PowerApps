---
name: powerapps-canvas-employee-app
description: >
  Best practices for building a PowerApps Canvas Employee Management App.
  Use when the user asks about employee directory, leave management, 
  attendance tracking, onboarding, Power Fx formulas, SharePoint/Dataverse 
  connections, galleries, forms, navigation, or HR app layout.
---

# PowerApps Canvas App — Employee Management Skill

## App Overview
Build a multi-screen Canvas App covering:
- Employee Directory (browse + search)
- Employee Profile (view + edit)
- Leave Request Form
- Attendance Tracker
- Announcements / Notice Board
- Admin Panel (HR-only access)

---

## Screens & Navigation

### Screen List
| Screen Name       | Purpose                          |
|-------------------|----------------------------------|
| SplashScreen      | Loading + role detection         |
| HomeScreen        | Dashboard with quick actions     |
| DirectoryScreen   | Search & browse all employees    |
| ProfileScreen     | View/edit individual employee    |
| LeaveScreen       | Submit & track leave requests    |
| AttendanceScreen  | Clock in/out + history           |
| AnnouncementScreen| Company-wide notices             |
| AdminScreen       | HR admin controls (role-gated)   |

### Navigation Formula
```powerfx