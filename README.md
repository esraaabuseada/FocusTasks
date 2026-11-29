# FocusTasks

A simple iOS app that helps people organize their daily tasks, focus on what matters most, and track their progress.

Everything works offline. No account and no internet connection are needed, and all data stays on the user's phone.

---

## What the App Does

- **Add and manage tasks** with a title, notes, priority (Low / Medium / High) and an optional due date
- **Mark tasks as done** and reopen them when needed
- **See what matters first**: tasks are sorted automatically by status and priority
- **Spot late tasks**: overdue tasks are highlighted in red
- **Search and filter** by All, Active or Done
- **Track progress** on a statistics screen with a completion percentage and task counts

---

## Screens

| Screen | Purpose |
|---|---|
| **Tasks** | Main list with progress summary, search and filters |
| **Add / Edit Task** | Form to create or update a task |
| **Task Details** | Full information about one task |
| **Statistics** | Completion rate, totals, overdue tasks and breakdown by priority |

---

## Tech Stack

| | |
|---|---|
| Platform | iOS 17+ |
| Language | Swift 6 |
| UI | SwiftUI |
| Reactive updates | Combine |
| Architecture | MVVM with Clean Architecture layers |
| Storage | Local (UserDefaults) |
| Testing | XCTest unit tests |
| Dependencies | None |

---

## How the Code Is Organized

The project is split into clear layers, each with one responsibility, which keeps it easy to read, test and extend.

```
FocusTasks/
├── App/            App entry point, navigation, and wiring of all parts
├── Core/           Shared styles, helpers and constants
├── Domain/         Business rules: task model and what the app can do with tasks
├── Data/           Saving and loading tasks on the device
├── Presentation/   Screens and their logic (Home, Add/Edit, Details, Statistics)
└── FocusTasksTests/  Automated tests
```

**Why this matters:** the business rules are independent from the screens and from the storage. Changing the design or switching to a cloud database does not require rewriting the core logic.

---

## Quality

- Input validation (a task needs a title, with length limits) and clear error messages
- Automated unit tests for business rules, storage and each screen's logic
- Data is saved safely: if saving fails, the app keeps the previous data intact
- Supports Light and Dark mode and adjustable text size

---

## Run the Project

1. Open `FocusTasks.xcodeproj` in Xcode 16 or later
2. Select an iOS 17+ simulator
3. Press **Run** (⌘R), or **Test** (⌘U) to run the tests
