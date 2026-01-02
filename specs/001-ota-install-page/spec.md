# Feature Specification: OTA Install Page

**Feature Branch**: `001-ota-install-page`  
**Created**: 2025-12-30  
**Status**: Draft  
**Input**: User description: "There's an existing process whereby the iOS and Android builds are built on Jenkins and hosted on nexus storage but currently they can't be installed OTA and need a mac to first download the build and then install it to a connected phone. Build a small html that can be hosted on nexus that can help generate a link pointing to manifest to enable OTA install."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Configurable Install Page (Priority: P1)

A user (QA or Developer) visits the HTML page hosted on Nexus and uses it to install an app build directly to their device.

**Why this priority**: Solves the core problem of requiring a Mac/PC to install builds, enabling true Over-The-Air distribution.

**Independent Test**: Can be tested by placing the HTML file on any web server (or local server), navigating to it with mobile devices, and verifying installation triggers correctly.

**Acceptance Scenarios**:

1. **Given** an iOS device, **When** the user opens the page and taps "Install", **Then** the device prompts to install the application.
2. **Given** an Android device, **When** the user opens the page and taps "Install", **Then** the APK download begins directly.
3. **Given** the page is loaded with query parameters (e.g. `?name=MyApp&url=...`), **Then** the displayed info and install target update to match.

### User Story 2 - Universal Platform Detection (Priority: P2)

The page automatically detects or presents appropriate options for the user's device type.

**Why this priority**: Improves usability by showing only relevant install methods or handling platform specific nuances (like `itms-services` vs direct download).

**Independent Test**: Open page on iPhone, Android, and Desktop browser; verify UI adapts.

**Acceptance Scenarios**:

1. **Given** an iOS device, **When** page loads, **Then** the primary action uses the `itms-services://` protocol.
2. **Given** an Android device, **When** page loads, **Then** the primary action is a direct link to the APK.
3. **Given** a Desktop browser, **When** page loads, **Then** both options or a QR code for mobile scanning are visible.

### User Story 3 - Link Generator UI (Priority: P3)

If the page is loaded without parameters, a form allows users to generate the correct link by entering build details.

**Why this priority**: Simplifies usage by removing the need to manually construct complex URLs.

**Acceptance Scenarios**:

1. **Given** no query parameters, **When** page loads, **Then** a "Generate Link" form is displayed.
2. **Given** build details (Name, Version, Platform, Classifier), **When** "Generate" is clicked, **Then** the URL updates and the Install UI renders.
3. **Given** a generated link, **When** revisited, **Then** the Nexus Base URL is remembered (via LocalStorage).

### Edge Cases

- What happens when mandatory parameters (like IPA URL) are missing? (Generator UI shown)
- How does the system handle HTTPS requirements for iOS OTA? (Validation checks)

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST be a single HTML file (with embedded CSS/JS) deployable to Nexus static storage.
- **FR-002**: System MUST accept application metadata via URL query parameters. Key params: App Name, Version, Classifier, Platform.
- **FR-003**: System MUST generate an `itms-services://` link for iOS installation.
- **FR-004**: System MUST assume the mandatory `manifest.plist` (for iOS) is uploaded by the Jenkins build process to the same directory as the IPA.
- **FR-005**: System MUST provide a direct download link for Android APKs.
- **FR-006**: System MUST NOT require any server-side processing.
- **FR-007**: System MUST provide a UI to input build details and generate the install URL if parameters are missing.
- **FR-008**: System MUST support Maven-style artifact naming (`Name-Version[-Classifier].ext`).

### Key Entities *(include if feature involves data)*

- **Manifest**: The `.plist` file required by iOS.
- **Configuration**: The set of parameters (Name, Version, Classifier, Platform) defining the artifact.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Users can install an iOS build from the page in under 3 clicks.
- **SC-002**: Users can download an Android build from the page in under 2 clicks.
- **SC-003**: Page load time is under 500ms on 4G networks.
- **SC-004**: Users can generate a valid link using the UI in under 15 seconds.