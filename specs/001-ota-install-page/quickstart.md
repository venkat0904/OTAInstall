# Quickstart: OTA Install Page

**Description**: How to deploy and use the generic OTA Install Page.

## 1. Deployment

1. **Host the HTML**: Upload the single `index.html` file to a static location on your Nexus server (or any web server).
   - Example URL: `https://nexus.example.com/tools/ota-install/index.html`

## 2. Generating Links

To share a build, construct a link to the hosted page with the following parameters:

### Common Parameters
- `name`: The application name (e.g., "FieldService")
- `version`: Build version (e.g., "1.2.0-75")
- `iconUrl`: (Optional) Link to app icon PNG

### For iOS Builds
Requires `manifestUrl` (pointing to the plist uploaded by Jenkins).
- `manifestUrl`: `https://nexus.../manifest.plist`

### For Android Builds
Requires `apkUrl`.
- `apkUrl`: `https://nexus.../app-release.apk`

### Example Usage

**Hybrid Build (iOS + Android):**
```text
https://nexus.example.com/tools/ota-install/index.html?name=FieldApp&version=1.0&manifestUrl=https://.../manifest.plist&apkUrl=https://.../app.apk
```

**Android Only:**
```text
https://nexus.example.com/tools/ota-install/index.html?name=FieldApp&version=1.0&apkUrl=https://.../app.apk
```

## 3. Jenkins Integration

In your Jenkins pipeline/script:

1. Upload artifacts (`.ipa`, `.apk`, `.plist`) to Nexus.
2. Construct the URL using the base URL of your hosted `index.html` and the URLs of the uploaded artifacts.
3. Slack/Email the generated link to testers.
