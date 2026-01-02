# Data Model: OTA Install Page

**Description**: Schema for the configuration data passed via URL Query Parameters.

## URL Parameters

The application state is derived entirely from `window.location.search`.

| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| `name` | String | Yes | Display name of the application | `MyApp` |
| `bundleId` | String | No | Application Bundle ID (display only) | `com.example.app` |
| `version` | String | No | Application Version string | `1.0.0 (42)` |
| `ipaUrl` | URL | Cond.* | URL to the iOS `.ipa` file (optional if only Android) | `https://nexus.com/builds/app.ipa` |
| `manifestUrl`| URL | Cond.* | URL to the iOS `.manifest` (required if `ipaUrl` present) | `https://nexus.com/builds/manifest.plist` |
| `apkUrl` | URL | Cond.* | URL to the Android `.apk` file (optional if only iOS) | `https://nexus.com/builds/app.apk` |
| `iconUrl` | URL | No | URL to an app icon to display | `https://nexus.com/assets/icon.png` |

\* **Condition**: At least one of (`ipaUrl` + `manifestUrl`) OR (`apkUrl`) must be present for the page to be useful.

## Internal State Entity

```typescript
// Conceptual Interface (not actual TS file)
interface AppConfig {
  name: string;
  bundleId?: string;
  version?: string;
  ios?: {
    ipaUrl: string;
    manifestUrl: string; // The ready-to-use manifest from Jenkins
  };
  android?: {
    apkUrl: string;
  };
  iconUrl?: string;
}
```

## Validation Rules

1. **`name`**: Defaults to "App Build" if missing.
2. **URLs**: Must start with `http://` or `https://` (warn on mixed content if host is HTTPS).
3. **`manifestUrl`**: If provided, is used to construct the `itms-services://` link.
