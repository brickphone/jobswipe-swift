# Models

Data models and entities used throughout the app.

## Planned Models

- `User.swift` - User profile and authentication data
- `Job.swift` - Job listing data
- `Company.swift` - Company information
- `SwipeAction.swift` - Swipe history/actions
- `UserPreferences.swift` - Job search preferences
- `OnboardingData.swift` - Onboarding flow data

## Guidelines

- Models should be `Codable` for API serialization
- Use `Identifiable` for SwiftUI list compatibility
- Keep models as simple data containers
