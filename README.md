# OTA Install Page

A lightweight, single-file generic OTA installation page for iOS and Android builds.

## Features

- **Zero Backend**: Runs entirely in the browser using HTML/JS/CSS.
- **Universal**: Supports iOS (via `itms-services`) and Android (via direct APK download).
- **Configurable**: Driven by URL parameters, allowing one hosted file to serve unlimited builds.
- **Link Generator**: Built-in UI to construct links if you don't have one handy.
- **Smart Detection**: Automatically highlights the correct install button for your device.

## Quick Start

1. **Deploy**: Upload `src/index.html` to any static web server (e.g., Nexus, S3, Apache).
2. **Access**: Open the hosted URL in your browser.
3. **Generate**: If no parameters are provided, the **Link Generator** will appear.
   - Enter your **Nexus Group URL** (saved to your browser for next time).
   - Select **Platform** (iOS or Android).
   - Enter **App Name**, **Version**, and optional **Classifier**.
   - Click **Generate & Load** to view the install page.

## URL Parameters

| Parameter | Description | Required | Example |
|-----------|-------------|----------|---------|
| `name`    | App Name    | Yes      | `MyApp` |
| `version` | App Version | No       | `1.0.0` |
| `classifier` | Maven Classifier | No | `enterprise` |
| `manifestUrl` | .plist URL | Cond.* | `https://.../manifest.plist` |
| `ipaUrl`  | .ipa URL    | Cond.*   | `https://.../app.ipa` |
| `apkUrl`  | .apk URL    | Cond.*   | `https://.../app.apk` |
| `iconUrl` | Icon URL    | No       | `https://.../icon.png` |

\* *Either (`ipaUrl` + `manifestUrl`) OR `apkUrl` is required.*

## Usage Example

**Generated Link:**
```
https://your-server.com/ota/index.html?name=FieldApp&version=1.2&classifier=beta&manifestUrl=...
```

**Artifact Path Convention (Generator):**
The generator constructs URLs using the standard Maven-style convention:
- **Base**: `[NexusURL]/[Platform]/[Name]/[Version]`
- **File**: `[Name]-[Version](-[Classifier]).[ext]`

## Development

- **Edit**: Modify `src/index.html`. All CSS and JS are embedded for single-file portability.
- **Test**: Open `src/index.html` in your browser. Use the Generator UI to test different configurations.