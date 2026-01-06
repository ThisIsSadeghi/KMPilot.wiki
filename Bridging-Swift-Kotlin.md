# Bridging Swift-Kotlin Skill

**Auto-activates when:** User mentions "Swift bridge", "iOS integration", "native SDK"

## Swift-to-Kotlin Integration Patterns

Uses interface injection to integrate iOS-specific SDKs while maintaining Clean Architecture.

## Pattern

```
1. Define Kotlin interface (commonMain)
2. Implement in Kotlin (androidMain) - usually stub
3. Implement in Swift (iosMain via expect/actual)
4. Inject via Koin DI
```

## Examples

### Biometric Authentication
```bash
> Integrate iOS Face ID authentication into the login feature
```

Generates:

```kotlin
// commonMain - Interface
interface BiometricAuthenticator {
    suspend fun authenticate(reason: String): Either<Boolean>
}

// androidMain - Android implementation
actual class BiometricAuthenticatorImpl : BiometricAuthenticator {
    override suspend fun authenticate(reason: String): Either<Boolean> {
        // Android BiometricPrompt implementation
    }
}

// iosMain - expect/actual bridge
expect class BiometricAuthenticatorImpl() : BiometricAuthenticator

// iosMain Swift bridge
@Composable
actual fun rememberBiometricAuthenticator(): BiometricAuthenticator {
    return remember { BiometricAuthenticatorSwiftBridge() }
}
```

```swift
// Swift implementation
class BiometricAuthenticatorSwiftBridge: BiometricAuthenticator {
    func authenticate(reason: String) async -> Either<Bool> {
        let context = LAContext()
        // Face ID implementation
    }
}
```

### Camera Integration
```bash
> Add iOS camera capture to the profile photo feature
```

### Payment Processing
```bash
> Integrate Apple Pay into the checkout feature
```

### Push Notifications
```bash
> Add iOS push notification handling to the messaging feature
```

---

Back to [[Skills]]
