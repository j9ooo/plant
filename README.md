# 🌱 PlantsApp — Your Smart Plant Care Companion

A native iOS app built with **SwiftUI** that makes daily plant care simple and rewarding. Instead of a plain reminder list, it gives real-time feedback on your progress so your plants stay happy and healthy.

Built with the **MVVM** pattern for a clean separation between UI and logic.

## ✨ Features

### Daily tracking (Today view)
- **Progress bar** that fills up as you complete today's tasks.
- **Smart header messages** that change with your progress:
  - 0% done: *"Your plants are waiting for a sip 💦"*
  - Partly done: *"3 of your plants feel loved today ✨"*
  - All done: *"All plants feel loved today! Great job! ✨"*
- **Quick check-off** — tap the checkmark on any plant to mark it done.

### Completion flow
When the progress bar reaches 100%, the app automatically returns to the welcome screen as a small celebration and clears completed reminders, ready for the next care cycle.

### Reminder management
- Add a plant with the floating **+** button: name, room, light, watering schedule and water amount.
- Swipe to delete, and edit details in the plant detail view.
- Local notifications remind you when it's time to water.

## ⚙️ Technical highlights
- **`ReminderListViewModel`** (`ObservableObject`) holds the `@Published` reminders, so every screen updates instantly.
- **Navigation** between the welcome and tracking states uses conditional rendering in `ContentView`.
- **SwiftUI**: `NavigationStack`, `.sheet` modals, and `.onChange()` to trigger the post-completion flow.

## 🗂️ Project structure
```
plant/
├── model/          # Data models
├── model view/     # ViewModels
├── views/          # SwiftUI screens
└── NotificationManager.swift
```

## 🛠️ Requirements
Xcode 26+ · iOS 26+ · Swift 5

---
Designed & built by [Jumanah Aldowaish](https://jumanah-portfolio.netlify.app)
