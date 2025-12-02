# Services

Business logic and external service integrations.

## Structure

```
Services/
├── API/            # Network layer, API client, endpoints
├── Authentication/ # Auth service, token management
└── Storage/        # Local storage, caching, Keychain
```

## Planned Services

### API/
- `APIClient.swift` - Base networking client
- `JobsAPI.swift` - Job-related endpoints
- `UserAPI.swift` - User-related endpoints

### Authentication/
- `AuthService.swift` - Authentication logic
- `TokenManager.swift` - JWT/token handling

### Storage/
- `KeychainService.swift` - Secure storage
- `UserDefaultsService.swift` - App preferences
- `CacheService.swift` - Data caching

## Guidelines

- Services should be protocol-based for testability
- Use async/await for asynchronous operations
- Handle errors gracefully with custom error types
