---
description: "Task list for OTA Install Page implementation"
---

# Tasks: OTA Install Page

**Input**: Design documents from `/specs/001-ota-install-page/`
**Prerequisites**: plan.md, spec.md, data-model.md, research.md
**Feature**: 001-ota-install-page

**Organization**: Tasks are grouped by user story to enable independent implementation and testing.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel
- **[Story]**: [US1] = Configurable Install Page, [US2] = Platform Detection, [US3] = Link Generator UI

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [X] T001 Create project directory structure (src, assets) per plan
- [X] T002 Initialize src/index.html with HTML5 boilerplate and embedded CSS/JS structure
- [X] T003 Create README.md with deployment instructions

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core logic for parsing configuration that ALL stories depend on

- [X] T004 Implement `parseUrlParams()` function in src/index.html to extract config object (name, urls, etc.)
- [X] T005 Implement input validation and XSS sanitization (protocol checks, textContent usage)
- [X] T006 Implement basic Error UI state for when mandatory parameters are missing

**Checkpoint**: Page loads and can log parsed configuration object to console safely.

---

## Phase 3: User Story 1 - Configurable Install Page (Priority: P1) 🎯 MVP

**Goal**: A generic page that renders install links based on URL parameters.

**Independent Test**: Load page with `?name=Test&ipaUrl=...&manifestUrl=...`, verify "Install iOS" button appears and links to `itms-services://...`.

### Implementation for User Story 1

- [X] T007 [US1] Implement DOM elements for App Header (Icon, Name, Version) in src/index.html
- [X] T008 [US1] Implement logic to render App metadata from parsed config
- [X] T009 [US1] Implement helper function to generate `itms-services://` link from `manifestUrl`
- [X] T010 [US1] Implement DOM elements for Install Actions (iOS Button, Android Button)
- [X] T011 [US1] Bind install buttons to parsed URLs (iOS -> itms, Android -> direct apk)

**Checkpoint**: Page displays app info and functional install links (all visible by default).

---

## Phase 4: User Story 2 - Universal Platform Detection (Priority: P2)

**Goal**: Auto-detect device type to show the most relevant install option primary.

**Independent Test**: Open on iPhone (shows iOS button), Android (shows APK button), Desktop (shows both).

### Implementation for User Story 2

- [X] T012 [US2] Implement `detectPlatform()` function using navigator.userAgent (iOS/Android/Other)
- [X] T013 [US2] Add CSS classes for conditional visibility/highlighting based on platform
- [X] T014 [US2] Update render logic to highlight relevant platform button and de-emphasize/hide others
- [X] T015 [US2] Implement "Show All Options" toggle for desktop/fallback view

**Checkpoint**: Page adapts UI based on simulated or real device User Agent.

---

## Phase 5: User Story 3 - Link Generator UI (Priority: P3)

**Goal**: A built-in form to generate install links when parameters are missing.

**Independent Test**: Load page without parameters, use form to generate link, verify URL updates and Install UI loads.

### Implementation for User Story 3

- [X] T020 [US3] Implement Generator UI HTML structure (hidden by default)
- [X] T021 [US3] Implement logic to show Generator if parameters are missing
- [X] T022 [US3] Implement `generateAndLoad()` function to construct URLs and update history
- [X] T023 [US3] Implement LocalStorage persistence for Nexus Base URL
- [X] T024 [US3] Implement "Classifier" parameter and Maven-style filename construction
- [X] T025 [US3] Implement default Icon placeholder logic

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: visual refinement and documentation

- [X] T016 [P] Polish CSS styling (responsive layout, nice buttons, loading state)
- [X] T017 Add favicon support (use app icon if provided)
- [X] T018 Verify <500ms load time (optimize assets/inline code if needed)
- [X] T019 Final manual test across iOS, Android, and Desktop browsers

---