# Research: OTA Install Page

**Date**: 2025-12-30
**Status**: Complete

## 1. URL Parameter Strategy

**Decision**: Use standard URL Query Parameters (e.g., `?title=My App&url=https://...`).
**Rationale**:
- **Zero Config File Dependency**: Allows the HTML file to be completely generic and hosted once, with Jenkins generating unique links for every build without uploading new HTML or config files.
- **Portability**: The state is entirely in the link.
- **Compatibility**: Universally supported by all browsers and easily parsed by vanilla JS (`new URLSearchParams(window.location.search)`).

**Alternatives Considered**:
- **External `config.json`**: Requires uploading a JSON file alongside the build. Adds an HTTP request (latency) and file management overhead. Rejected for "Simplicity".
- **Hash params (`#`)**: Valid, but query params are semantically better for "input data".

## 2. iOS OTA Link Format

**Decision**: `itms-services://?action=download-manifest&url=ENCODED_URL_TO_PLIST`
**Rationale**: This is the strict requirement for iOS OTA.
**Critical Constraint**: The `url` parameter within the itms link MUST be HTTPS. Nexus typically supports this.

## 3. Platform Detection

**Decision**: User Agent sniffing via `navigator.userAgent`.
**Rationale**: While often discouraged for feature detection, for *install intent* (showing an App Store style button vs an APK download button), knowing the OS is necessary.
- **iOS**: Match `/iPad|iPhone|iPod/`.
- **Android**: Match `/Android/`.
- **Fallback**: Show both options + QR Code (using a library like `qrcodejs` or similar, but to keep "Minimal Footprint", maybe just show the text link or use a lightweight inline SVG generator if strictly necessary, or just skip QR code if it adds too much weight. **Refinement**: Skip QR code lib for V1 to adhere to "Minimal Footprint". Just show links.).

## 4. Security (XSS Prevention)

**Decision**: Strict escaping of all user inputs from URL parameters before rendering.
**Rationale**: Since we are reflecting URL params into the DOM (App Title, Version), we are vulnerable to Reflected XSS.
- **Mitigation**: Use `textContent` for text (Title, Version) instead of `innerHTML`. For URLs, validate protocol is `http/https` before setting `href`.

## 5. Unknowns Resolved

- **Manifest Hosting**: Spec confirmed Jenkins handles this. We just need the URL.
- **HTTPS**: Assumed available on Nexus.
