# Configuration Reference Guide

**Topic Type:** Reference  

## Summary

This comprehensive reference guide documents all configuration fields, settings, and options available in Notification PRO. Use this as a technical reference when configuring notifications or troubleshooting issues.

## Notification Configuration Fields

### Basic Settings

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| Title | String (100 chars max) | Yes | - | Main heading displayed in notification |
| Message | String (500 chars max) | Yes | - | Body text of notification |
| Icon | Selection | Yes | Default bell | Visual icon from library |
| Link URL | URL | No | - | Destination when notification clicked |
| Status | Enum | Yes | Active | Active, Inactive, Scheduled, Archived |

### Display Settings

| Setting | Options | Default | Description |
|---------|---------|---------|-------------|
| Position | header-left, header-center, header-right | header-right | Icon placement in header |
| Show Red Dot | Boolean | true | Display unread indicator |
| Auto Dismiss | Number (seconds) | null | Auto-close dropdown after X seconds |
| Open in New Tab | Boolean | false | For external links |

### Styling Options

| Property | Type | Format | Default | Description |
|----------|------|--------|---------|-------------|
| Background Color | Color | Hex (#RRGGBB) | #FFFFFF | Dropdown background |
| Text Color | Color | Hex (#RRGGBB) | #000000 | Title and message color |
| Accent Color | Color | Hex (#RRGGBB) | #4A90E2 | Icon and CTA color |
| Font Family | String | CSS font-family | System default | Title and message font |
| Font Size Title | Number | px | 18px | Title font size |
| Font Size Message | Number | px | 15px | Message font size |
| Border Radius | Number | px | 8px | Corner rounding |
| Padding | Number | px | 16px | Internal spacing |

### Schedule Settings

| Field | Type | Format | Description |
|-------|------|--------|-------------|
| Start Date | DateTime | ISO 8601 | When notification becomes active |
| End Date | DateTime | ISO 8601 | When notification deactivates |
| Timezone | String | IANA TZ | Timezone for schedule |
| Recurrence | Enum | daily, weekly, custom | Repeat pattern (Pro) |

### CTA Button Configuration

| Field | Type | Limit | Description |
|-------|------|-------|-------------|
| Button Text | String (20 chars) | 3 buttons max | CTA button label |
| Button URL | URL | - | CTA destination |
| Button Style | primary, secondary, link | - | Visual treatment |
| Button Color | Color (Hex) | - | Custom button color |
| UTM Parameters | Object | - | Tracking parameters |

### Localization Settings (Pro)

| Field | Type | Description |
|-------|------|-------------|
| Language | ISO 639-1 code | Target language (e.g., 'es', 'fr') |
| Title (localized) | String | Translated title |
| Message (localized) | String | Translated message |
| CTAs (localized) | Array | Translated button texts |
| Fallback Language | ISO 639-1 | Default if translation missing |

## Plan Comparison

| Feature | Free Plan | Pro Plan ($9.99/mo) |
|---------|-----------|---------------------|
| Active Notifications | 3 | Unlimited |
| Icon Library | 3 basic icons | 100+ premium icons |
| Watermark | Yes ("Powered by Notification PRO") | No |
| Custom CSS | No | Yes |
| Localization | No | Yes |
| Advanced Scheduling | No | Yes (recurrence) |
| Priority Ordering | No | Yes |
| Analytics History | 30 days | 365 days |
| Support | Email (48h response) | Priority (24h response) |

## Analytics Metrics

| Metric | Type | Description | Calculation |
|--------|------|-------------|-------------|
| Impressions | Integer | Times notification displayed | Count unique sessions |
| Clicks | Integer | Times notification clicked | Count click events |
| CTR | Float (%) | Click-through rate | (Clicks / Impressions) × 100 |
| Unique Visitors | Integer | Distinct users who saw it | Count unique session IDs |
| Avg Time to Click | Float (seconds) | Average engagement time | Sum(time to click) / Clicks |

## Rate Limits

| Operation | Free Plan | Pro Plan |
|-----------|-----------|----------|
| API Requests | 100/hour | 1000/hour |
| Notification Updates | 60/hour | 300/hour |
| Analytics Queries | 20/hour | 100/hour |

## Data Types and Validation

### String Fields
- Title: 1-100 characters, UTF-8
- Message: 1-500 characters, UTF-8
- URL: Valid URL format, max 2048 chars

### Color Format
- Accepted: Hex (#RRGGBB or #RGB)
- Not accepted: RGB(), HSL(), color names
- Validation: Must start with #, followed by 3 or 6 hex digits

### DateTime Format
- ISO 8601: YYYY-MM-DDTHH:MM:SSZ
- Example: 2026-01-30T14:30:00Z
- Timezone aware

## Browser Compatibility

| Browser | Minimum Version | Notes |
|---------|----------------|-------|
| Chrome | 90+ | Full support |
| Firefox | 88+ | Full support |
| Safari | 14+ | Full support |
| Edge | 90+ | Full support |
| IE 11 | Partial | Degraded (no animations) |
| Mobile Safari | iOS 14+ | Full support |
| Chrome Android | 90+ | Full support |

## Related Topics

- [Visual Customization](Visual-Customization) - How to apply these settings
- [System Limitations & Dependencies](System-Limitations-and-Dependencies) - Technical constraints
