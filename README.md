# JobSwipe

A SwiftUI iOS app for job searching with a swipe-based interface.

## Project Structure

```
JobSwipe/
├── App/                    # App entry point & configuration
│   └── JobSwipeApp.swift
│
├── Views/                  # SwiftUI Views (UI Layer)
│   ├── Authentication/     # Sign in, Sign up, Password reset
│   ├── Onboarding/         # User onboarding flow
│   ├── Main/
│   │   ├── Home/           # Main dashboard
│   │   ├── Swipe/          # Job swiping cards
│   │   ├── SavedJobs/      # Liked jobs list
│   │   └── Profile/        # User profile & settings
│   └── Components/         # Reusable UI components
│
├── ViewModels/             # MVVM ViewModels
│
├── Models/                 # Data models & entities
│
├── Services/               # Business logic & external services
│   ├── API/                # Network layer
│   ├── Authentication/     # Auth services
│   └── Storage/            # Local storage & caching
│
├── Extensions/             # Swift type extensions
│
├── Utilities/              # Helpers & constants
│
└── Resources/              # Static assets
    ├── Assets/             # Images, colors
    ├── Fonts/              # Custom fonts
    └── Localization/       # Strings files
```

## Architecture

- **Pattern**: MVVM (Model-View-ViewModel)
- **UI Framework**: SwiftUI
- **Minimum iOS**: 17.0 (recommended)
- **Swift Version**: 5.9+

## App Flow

1. **Authentication** - Sign in / Create account
2. **Onboarding** - Extensive user profile setup
3. **Main App** - Swipe-based job discovery

## Getting Started

1. Open `JobSwipe.xcodeproj` in Xcode
2. Select your development team in Signing & Capabilities
3. Build and run on simulator or device

## Requirements

- Xcode 15.0+
- iOS 17.0+
- Swift 5.9+
