# Views

SwiftUI views organized by feature/screen.

## Structure

```
Views/
├── Authentication/     # Sign in, Sign up, Password reset
├── Onboarding/        # User profile setup, preferences, skills
├── Main/
│   ├── Home/          # Main tab/dashboard
│   ├── Swipe/         # Job swiping interface
│   ├── SavedJobs/     # Liked/saved jobs list
│   └── Profile/       # User profile & settings
└── Components/        # Reusable UI components
```

## Guidelines

- Each view file should contain a single view
- Use Preview providers for all views
- Keep views lightweight - delegate logic to ViewModels
