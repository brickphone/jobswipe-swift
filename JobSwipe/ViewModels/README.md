# ViewModels

MVVM ViewModels for managing view state and business logic.

## Planned ViewModels

- `AuthenticationViewModel.swift` - Login/signup logic
- `OnboardingViewModel.swift` - Onboarding flow management
- `SwipeViewModel.swift` - Job swiping logic
- `SavedJobsViewModel.swift` - Saved jobs management
- `ProfileViewModel.swift` - User profile management

## Guidelines

- Use `@MainActor` for UI-bound ViewModels
- Conform to `ObservableObject`
- Use `@Published` for reactive properties
- Keep API calls in Services layer
