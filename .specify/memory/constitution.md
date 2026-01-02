<!--
Sync Impact Report:
- Version: 1.0.0 -> 1.1.0
- Principles Defined:
  - Added VI. Living Documentation
- Templates Status: ✅ All templates generic/compatible
-->
# OTAInstall Constitution

## Core Principles

### I. Zero Backend Dependency
The solution must rely exclusively on HTML, CSS, and Client-side JavaScript. No server-side logic (Node.js, PHP, Python, etc.) is permitted for the core functionality. It must be deployable to any static file host (S3, GitHub Pages, Apache/Nginx static dir) or even run locally.

### II. Configuration over Code
Project-specific details (app name, bundle ID, version, IPA/APK paths) must be decoupled from the core logic. Use a configuration file (e.g., `config.json` or `manifest.json`) or URL parameters to drive the display, allowing the same codebase to serve different apps without code changes.

### III. Universal OTA Compatibility
Must generate correct `itms-services://` manifests dynamically for iOS and provide direct download links for Android. The UI must handle platform detection or provide clear choices for the user.

### IV. Minimal Footprint
Codebase should remain small and portable. Dependencies should be avoided unless absolutely necessary. Vanilla JS is preferred over heavy frameworks to ensure immediate utility and ease of inspection/modification.

### V. Simplicity
Keep it simple. YAGNI (You Aren't Gonna Need It). The interface should immediately present installation options upon load with no complex navigation.

### VI. Living Documentation (NON-NEGOTIABLE)
Documentation is a first-class citizen. Features and changes are not considered complete unless all associated design artifacts (spec.md, plan.md, tasks.md, README.md) are updated to reflect the current state of the implementation. Stale documentation is technical debt.

## Technology Constraints

Strictly HTML5, CSS3, and ES6+ JavaScript. No build steps (like Webpack/Vite) should be required for basic usage if possible, or they should be optional/extremely simple. HTTPS is required for iOS OTA installation (managed by host).

## Deployment

Deployment is effectively "copy files to web server". No containerization or backend process management required.

## Governance

This constitution supersedes all other development practices. Amendments require a documented pull request and approval from project maintainers. Versioning follows Semantic Versioning 2.0.0.

**Version**: 1.1.0 | **Ratified**: 2025-12-30 | **Last Amended**: 2025-12-30
