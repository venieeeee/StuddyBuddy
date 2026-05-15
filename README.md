# StudyBuddy

A gamified study productivity web application developed using ASP.NET Core MVC and C#. The system applies Object-Oriented Programming (OOP) principles and separates frontend and backend logic for cleaner architecture and maintainability.

---

# Features

* Gamified study sessions
* XP and leveling system
* Streak tracking
* Behavioral analysis
* Unlockable features
* Music mode unlock at Level 8
* Session history tracking
* Frontend and backend separation
* ASP.NET Core MVC architecture

---

# Technologies Used

## Frontend

* HTML
* CSS
* Razor Views (.cshtml)

## Backend

* C#
* ASP.NET Core MVC

## OOP Principles Applied

* Encapsulation
* Inheritance
* Abstraction
* Polymorphism

---

# Project Structure

```text
StudyBuddy
│
├── Controllers
│   └── HomeController.cs
│
├── Models
│   ├── SessionBase.cs
│   ├── StudySession.cs
│   ├── GamificationManager.cs
│   ├── BehaviorAnalyzer.cs
│   └── StudyBuddyViewModel.cs
│
├── Services
│   └── StudyBuddyService.cs
│
├── Views
│   └── Home
│       └── Index.cshtml
│
├── wwwroot
│   ├── css
│   │   └── style.css
│   │
│   └── music
│       └── focus-music.mp3
│
└── Program.cs
```

---

# System Architecture

## Frontend

The frontend is responsible for:

* User Interface
* Dashboard layout
* Session forms
* Visual design
* Responsive styling

Files:

```text
Views/
wwwroot/css/
```

---

## Backend

The backend is responsible for:

* XP calculations
* Level progression
* Session processing
* Behavioral analysis
* Streak tracking
* Gamification logic

Files:

```text
Models/
Services/
Controllers/
```

---

# OOP Implementation

## Encapsulation

Applied through controlled properties and methods.

Example:

```csharp
public int XP { get; private set; }
```

---

## Abstraction

Applied using the abstract base class:

```csharp
public abstract class SessionBase
```

---

## Inheritance

Applied through:

```csharp
public class StudySession : SessionBase
```

---

## Polymorphism

Applied through method overriding:

```csharp
public override string GetSummary()
```

---

# Unlockable Music Feature

The system includes an unlockable music feature.

## Logic

Music mode unlocks when the user reaches:

```text
Level 8
```

The level system is handled in:

```text
GamificationManager.cs
```

## Music File Location

```text
wwwroot/music/focus-music.mp3
```

---

# How to Run

## Requirements

* Visual Studio 2022
* .NET 8 SDK

---

## Setup Steps

1. Open Visual Studio
2. Create a new project
3. Choose:

```text
ASP.NET Core Web App (Model-View-Controller)
```

4. Name the project:

```text
StudyBuddy
```

5. Framework:

```text
.NET 8
```

6. Replace the generated files with the provided project files.

7. Press:

```text
F5
```

8. The browser will automatically open:

```text
https://localhost:xxxx
```

---

# Developers

Developed for academic purposes to demonstrate:

* Object-Oriented Programming
* Clean Code Architecture
* Frontend and Backend Separation
* ASP.NET Core MVC Development
* Gamification Systems
* Behavioral Tracking

---

# License

This project is for educational purposes only.
