# Feature Specification: Outis logo in Open WebUI

**Feature Branch**: `brand/outis-logo`
**Created**: 2026-12-05
**Status**: Draft
**Goal**: G4 (visibility, portfolio-grade repos) · **Level**: L2 (changes the image; deploy is a separate CEO step)
**Input**: CEO made the "Nobody" mark the official Outis logo and asked for Open WebUI to use it.

## User Scenarios & Testing

### User Story 1 - Outis looks like Outis (Priority: P1)

When the CEO opens Outis, the browser tab, installed app, splash screen and assistant avatar show the official Outis mark.

**Acceptance Scenarios**:

1. **Given** the new image, **When** the CEO opens Outis, **Then** the tab icon is the amber open O on the dark tile.
2. **Given** the new image, **When** the page loads, **Then** the splash shows the mark (light and dark).
3. **Given** the app is installed to the home screen or dock, **Then** its icon is the mark.

## Requirements

- **FR-001**: Replace these files in `static/static/` and `backend/open_webui/static/` with renders of the official mark: `favicon.png` (512), `favicon-96x96.png`, `favicon.ico` (16/32/48), `favicon.svg`, `apple-touch-icon.png` (180), `web-app-manifest-192x192.png`, `web-app-manifest-512x512.png`, `logo.png` (500), `splash.png` (500), `splash-dark.png` (500). Same names and sizes as before.
- **FR-002**: The mark follows the geometry and colours in `outis-corp/assets/brand/README.md` (amber `#F2A93B`, tile `#141A22`; manifest and touch icons full-bleed with the mark at 60% width, inside the maskable safe zone).
- **FR-003**: No code changes. `README-OUTIS.md` names the new source.
- **FR-004**: Licence: replacing Open WebUI branding is allowed for deployments of at most 50 end users in any rolling 30 days (`LICENSE`, branding clause (i)); Outis is a personal instance.

## Success Criteria

- **SC-001**: After deploy, tab, splash, app icon and assistant avatar all show the mark; no other UI change.

## Rollback

Revert this PR, or pin the previous image tag in `outis-mneme/docker-compose.yml`.
