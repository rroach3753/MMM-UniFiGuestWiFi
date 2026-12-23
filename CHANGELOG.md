# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

## [2.2.0] - 2026-12-22

### Added

- Display the guest SSID's configured WiFi bands when the controller reports
  recognizable band settings.
- Add opt-in `oweQRCompatibility` for scanners that reject OWE QR metadata.
  Joining an OWE-only network using this option is not guaranteed.
- Add a configuration schema for renderer options.

### Changed

- Refine network headers, badge alignment, and voucher formatting.
- Reuse controller sessions and AP inventory to reduce controller requests.

## [2.1.0] - 2026-10-20

### Changed

- Improve vertical and horizontal layouts, including aligned network details
  and consistent network, WiFi standard, encryption, and voucher badges.
- Keep the horizontal voucher or permitted portal-password fallback alongside
  network details, while preserving voucher-first display behavior.

## [2.0.1] - 2026-10-18

### Changed

- Treat successful empty controller responses as success rather than triggering
  login; preserve errors when every endpoint fails.
- Show optional voucher/portal-password failures as non-blocking warnings while
  retaining usable WiFi details.
- Honor validated QR color options in server-generated images and scope CSS to
  this module. Retain legacy QR assets and methods for compatibility.
- Enable recommended environment-aware ESLint checks and lint/test CI on
  Node.js 20, 22, and 24; add regression tests and frontend timer cleanup.
- Correct documentation: captive-portal QR payloads do not contain passwords.
- Updated ESLint to 10.12.0 and `micromark-factory-space` to 2.1.0
- Restore automatic guest SSID discovery by preferring portal/hotspot WLANs
  over networks that only use UniFi guest policy, and never fall back to an
  unrelated WLAN.

### Security

- Validate socket configuration, bound retained instances, and prevent
  duplicate or overlapping polling requests.
- Restrict portal-password fallback to explicitly guest/portal-scoped settings.

## [2.0.0] - 2026-10-04

### Security

- Frontend defaults now favor safer mirror displays: `showPassword: false`, `maskPassword: true`, and `includeHotspotPassword: false`.
- Added instance-scoped socket payload routing (`instanceId`) between module frontend and node helper to reduce cross-instance data leakage.
- Updated the `brace-expansion` override to 5.0.9 to address a denial-of-service vulnerability.
- Updated the `smol-toml` override to 1.8.0 to address a development-tool denial-of-service vulnerability.
- Limited UniFi controller responses to 1 MB.
- Made the canonical controller origin, credentials, API keys, and API key
  header server-only environment settings; renderer-supplied destinations and
  controller authentication fields are ignored.
- Controller HTTP failures now expose only sanitized status information, never
  response bodies.
- Password fields are returned to the renderer only when their corresponding
  display option is enabled.
- Required HTTPS for authenticated UniFi controller origins so credentials,
  API keys, and session cookies cannot be transmitted over plaintext HTTP.
- Moved data-source mode, site selection, TLS verification, and all sensitive
  disclosure permissions to server-only environment policy. Renderer socket
  payloads can no longer enable WiFi passwords, vouchers, hotspot passwords,
  alternate sites, authentication modes, or disabled TLS verification.

### Migration

- Existing API-mode installations using `http://` controller URLs must enable
  HTTPS and update `UNIFI_GUEST_WIFI_URL`. Use `NODE_EXTRA_CA_CERTS` for a
  private controller CA rather than reverting to plaintext HTTP.
- API/auto installations must set `UNIFI_GUEST_WIFI_AUTH_MODE`; sensitive
  values now require explicit `UNIFI_GUEST_WIFI_ALLOW_*` server opt-ins.

### Changed

- Refresh timers are keyed only by stable instance identity and replaced when
  mutable configuration changes.
- Refresh intervals are normalized to finite integers and clamped to 1
  minute–24 hours.
- Updated README configuration examples to be directly pasteable into the MagicMirror modules array.
- Updated ESLint to 10.10.0.
- Updated the transitive development dependency `fastq` to 1.20.3.

### Added

- Backend-generated QR image support using server-side QR rendering for improved runtime compatibility.
- WiFi standard badge support in the UI (`showWiFiStandard`) with labels such as WiFi 6E and WiFi 7 when detectable.
- Enhanced WiFi generation detection mode (`enhancedWiFiStandardDetection`, default `true`) that optionally uses AP capability data from UniFi `stat/device`.
- Captive portal onboarding hint below the QR code (`captivePortalHint`).
- Explicit failure state after backend retry exhaustion so loading does not remain indefinite.

### Changed (continued)

- QR payload behavior is now captive-portal friendly: QR encodes SSID join metadata only and does not embed portal/voucher passwords.
- Security badge text is now user-friendly (for example, `OWE TRANSITION` instead of `OWE_TRANSITION`).
- Security and WiFi standard badges now render side-by-side in a shared row.
- Voucher section alignment and centering improved for consistent visual layout.
- UniFi API parsing improved to support additional response wrapper shapes and nested record patterns.
- Authentication flow in API mode now more reliably falls back between API key and controller-login paths.

### Fixed

- Fixed stale/inaccurate security classification for Open/OWE/OWE Transition and WPA2/WPA3 edge cases.
- Fixed WPA3 detection when UniFi exposes capability booleans (`wpa3_support`) instead of explicit string markers.
- Fixed Open + OWE non-transition networks being mislabeled as plain OPEN.
- Fixed Open + Enhanced Open with Transition networks being mislabeled as OPEN/WPA3.
- Fixed false WiFi 7 positives in enhanced detection from loose text matching.
- Fixed perpetual loading condition by surfacing a clear UI error after retries are exhausted.
- Fixed voucher card left accent line styling artifact.
- Fixed hidden-network QR payloads by including the standard `H:true` field.

### Removed

- Removed legacy voucher sourcing references tied to `MMM-UniFiHotspotVouchers`; voucher retrieval is now documented and supported as API-only.

## [1.0.0] - 2026-04-30

### Added

- Initial release of MMM-UniFiGuestWiFi module
- Support for displaying UniFi guest WiFi network details
- Config-based and API-based data source modes
- Support for all WiFi security types: Open, OWE, OWE Transition, WPA/WPA2/WPA3
- Hidden SSID support with proper QR code encoding
- QR code generation with WiFi connection string format
- Special character URL-encoding for complex passwords and SSIDs
- Integration with MMM-UniFiHotspotVouchers for voucher display
- Hotspot portal password fallback when no vouchers available
- Optional password masking for display
- Vertical and horizontal layout options
- Configurable QR code size and colors
- Responsive styling for various display sizes
- Comprehensive error handling and fallback support
- Auto-refresh with configurable intervals
- SSL verification options for UniFi API connections
