# 🧮 ajibCalculator

A lightweight calculator application built with **Kotlin for Android**.

The project is organized into separate components for the calculator UI, operations, actions, state management, and ViewModel logic.

## ✨ Overview

**ajibCalculator** is a simple Android calculator project designed with a modular structure. Instead of keeping all calculator logic in one file, the project separates responsibilities across dedicated Kotlin classes.

## 🧩 Project Components

| File | Role |
|---|---|
| `MainActivity.kt` | Main Android activity and application entry point |
| `Calculator.kt` | Calculator UI/component |
| `CalculatorButton.kt` | Calculator button component |
| `CalculatorActions.kt` | Handles calculator actions |
| `CalculatorOperation.kt` | Represents calculator operations |
| `CalculatorState.kt` | Holds calculator state |
| `CalculatorViewModel.kt` | Manages calculator-related state and logic |

## 🏗️ Project Structure

```text
ajibCalculator/
│
├── Calculator.kt
├── CalculatorActions.kt
├── CalculatorButton.kt
├── CalculatorOperation.kt
├── CalculatorState.kt
├── CalculatorViewModel.kt
├── MainActivity.kt
│
└── README.md
```

## 🛠️ Tech Stack

- **Kotlin**
- **Android**
- **Android Studio**
- **Android SDK**

The repository is currently implemented entirely in Kotlin.

## 🧠 Architecture

The project separates the calculator into different responsibilities:

```text
                    MainActivity
                         │
                         ▼
                    Calculator
                         │
              ┌──────────┴──────────┐
              ▼                     ▼
      CalculatorButton      CalculatorActions
                                     │
                                     ▼
                           CalculatorViewModel
                              │          │
                              ▼          ▼
                    CalculatorState  CalculatorOperation
```

This structure helps keep the UI, state, actions, and calculator operations separated, making the code easier to maintain and extend.

## 🎯 Project Goals

- Build a functional Android calculator
- Practice Kotlin development
- Separate UI components from application logic
- Work with calculator state
- Practice ViewModel-based state management
- Create reusable calculator UI components

## 🚀 Getting Started

### Prerequisites

Install:

- [Android Studio](https://developer.android.com/studio)
- Android SDK
- A physical Android device or Android emulator

### Run the Project

1. Clone the repository:

```bash
git clone https://github.com/tivarso/ajibCalculator.git
```

2. Open the project in **Android Studio**.

3. Allow Android Studio to sync the project and download required dependencies.

4. Connect an Android device or start an emulator.

5. Click **Run ▶** to build and launch the application.

> **Note:** The repository screenshot does not expose the exact package name, Android SDK versions, or Gradle configuration, so those details are intentionally not specified here.

## 📱 Application Design

The calculator uses dedicated components for:

- Calculator interface
- Calculator buttons
- User actions
- Calculator operations
- Application state
- ViewModel/state management

This provides a cleaner structure than placing all calculator functionality directly inside the activity.

## 🔮 Future Improvements

Possible improvements for the project:

- [ ] Add calculation history
- [ ] Add scientific calculator functions
- [ ] Add dark/light theme support
- [ ] Improve UI animations
- [ ] Add unit tests for calculator operations
- [ ] Add UI tests
- [ ] Add landscape layout
- [ ] Add error handling for invalid expressions

## 👨‍💻 Author

**Siddharth Tiwari**

---

⭐ If you like this project, consider giving the repository a star.
