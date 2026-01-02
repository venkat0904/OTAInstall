# Implementation Plan: OTA Install Page

**Branch**: `001-ota-install-page` | **Date**: 2025-12-30 | **Spec**: [Link](./spec.md)
**Input**: Feature specification from `/specs/001-ota-install-page/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/commands/plan.md` for the execution workflow.

## Summary

Build a single-file, zero-backend HTML/JS page deployable to Nexus static storage that enables OTA installation of iOS and Android builds. It parses metadata from URL parameters to generate dynamic `itms-services://` links (pointing to a Jenkins-generated manifest) for iOS and direct APK download links for Android, adhering to "Minimal Footprint" and "Configuration over Code" principles.

## Technical Context

**Language/Version**: HTML5, CSS3, JavaScript (ES6+)  
**Primary Dependencies**: None (Vanilla JS)  
**Storage**: Static file hosting (Nexus) + LocalStorage (for Base URL preference)  
**Testing**: Manual testing on devices  
**Target Platform**: iOS Safari (for OTA), Android Chrome/System (for APK), Desktop Browsers (fallback)  
**Project Type**: Single static web page  
**Performance Goals**: <500ms load time, instant interaction  
**Constraints**: Zero backend, HTTPS required for iOS, single file deployment  
**Scale/Scope**: Single file, supports unlimited builds via generated URLs  

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- **I. Zero Backend Dependency**: ✅ Plan uses pure HTML/JS/CSS. No server-side logic.
- **II. Configuration over Code**: ✅ Plan drives content via URL parameters or Generator UI.
- **III. Universal OTA Compatibility**: ✅ Plan supports `itms-services` (iOS) and direct links (Android) with platform detection.
- **IV. Minimal Footprint**: ✅ Single file, no build step, vanilla JS.
- **V. Simplicity**: ✅ Simple UI, immediate options, built-in link generator.

## Project Structure

### Documentation (this feature)

```text
specs/001-ota-install-page/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output (URL Parameter Schema)
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output (N/A)
└── tasks.md             # Phase 2 output
```

### Source Code (repository root)

```text
# Single project structure
src/
├── index.html           # Main entry point (includes Generator UI)
├── assets/              # Optional icons/logos
└── README.md            # Usage instructions
```

**Structure Decision**: Single `src/index.html` file to maximize portability and ease of deployment to Nexus. Generator UI is embedded to avoid external dependencies.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| N/A | | |