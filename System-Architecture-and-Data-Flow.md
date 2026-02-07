# System Architecture & Data Flow

## Summary

This page explains the technical architecture of the Notification PRO system, including how it integrates with Shopify stores, the data flow from configuration to customer display, and the underlying technologies that power the notification system. Understanding the architecture helps developers troubleshoot issues, optimize performance, and integrate notifications with other systems.

## Detailed Overview

### High-Level Architecture

The Notification PRO system consists of four main components:
1. **Admin Interface** - Configuration UI within Shopify Admin
2. **Backend API** - Processes and stores notification data
3. **Frontend Renderer** - Displays notifications on storefront
4. **Analytics Tracker** - Collects and aggregates user interaction data
![Architecture Diagram](https://raw.githubusercontent.com/ubsogroup/notification-pro-docs/caf131c3410ef34a0e54f774374d13f9716c98a6/Architecture-Diagram.svg)
*Figure 1: Architecture Diagram of Notification Pro*

### Integration with Shopify Admin

**App Embed Block**  
Notification PRO uses Shopify's App Embed system (introduced in Online Store 2.0):
- Installed as a theme app extension
- Appears in Theme Customizer under "App embeds"
- Merchants can enable/disable without code
- Automatically updates across theme changes

**Configuration Storage**  
Notification settings are stored using Shopify's Metafields API:
- Namespace: `notification_pro`
- Stored at shop level for global notifications
- Encrypted for security
- Synced in real-time

**Permission Requirements**  
The app requests the following OAuth scopes:
- `read_content` - Access store content for previews
- `write_script_tags` - Inject notification renderer
- `read_themes` - Detect theme compatibility
- `read_analytics` - Provide performance insights

### Storefront Theme Integration

**Rendering Mechanism**  
Notifications render using a combination of:

1. **Liquid Template Injection**
   ```liquid
   {% render 'notification-pro-header' %}
   ```
   - Inserted into theme's `theme.liquid` or `header.liquid`
   - Automatically positioned based on configuration

2. **JavaScript Loader**
   ```javascript
   <script src="https://cdn.notificationpro.app/loader.js"></script>
   ```
   - Asynchronously loads notification data
   - Minimal impact on page load time (~50ms)
   - Deferred execution to avoid blocking

3. **CSS Styling**
   ```css
   <link rel="stylesheet" href="https://cdn.notificationpro.app/styles.css">
   ```
   - Base styles from CDN
   - Custom styles injected inline
   - Supports CSS custom properties for theming

**Theme Compatibility**  
Compatible with:
- All Shopify Online Store 2.0 themes
- Most legacy themes (1.0) with manual integration
- Custom themes (developer support required)
- Headless storefronts via API

Not compatible with:
- Themes that heavily modify header structure
- Extremely old themes (pre-2018)
- Custom checkout pages (Shopify restriction)

### Performance Considerations

**Page Load Impact**
- Initial script: ~15 KB gzipped
- Loads asynchronously (non-blocking)
- Cached by browser (1 week expiry)
- Typical overhead: <50ms on page load

**Rendering Performance**
- CSS animations use GPU acceleration
- Lazy loading of notification content
- Debounced scroll and resize events
- No impact on Lighthouse scores when properly configured

**Caching Strategy**
- Configuration cached at multiple levels:
  - CDN cache (CloudFlare): 5 minutes
  - Application cache (Redis): 5 minutes
  - Browser localStorage: 24 hours
- Cache invalidated on notification update

**Rate Limiting**
- API requests: 1000 per hour (Pro), 100 per hour (Free)
- Analytics events: Unlimited (batch processed)
- Configuration updates: 60 per hour

### Security and Privacy

**Data Protection**
- All API communication over HTTPS/TLS 1.3
- Notification content encrypted at rest
- No PII collected from customers
- GDPR compliant

**XSS Prevention**
- All user input sanitized
- HTML entities encoded
- Content Security Policy (CSP) headers
- No inline JavaScript execution

**Cookie Usage**
- Session cookie for analytics (first-party)
- No tracking across domains
- Respects Do Not Track (DNT) headers
- Cookie consent compatible

### Browser Compatibility

**Fully Supported:**
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- Mobile browsers (iOS Safari 14+, Chrome Android 90+)

**Partial Support:**
- IE 11 (degraded experience, no animations)
- Older mobile browsers (basic display only)

**Not Supported:**
- IE 10 and below
- Very old Android browsers (<4.4)

### Known Behaviors and Constraints

**Session-Based Display**
- Notifications marked as "read" persist per browser session
- Clearing cookies resets read status
- Incognito mode always shows as unread

**Theme Conflicts**
- May conflict with other header-modifying apps
- Z-index issues with sticky headers (solvable via CSS)
- Custom fonts may not load if theme blocks external fonts

## Example

### Example: Tracking a Notification Through the System

**Scenario:** An e-commerce manager creates a Black Friday notification.

**1. Configuration (Admin)**
```json
{
  "id": "notif_bf2026",
  "title": "Black Friday: Up to 70% Off!",
  "message": "Biggest sale of the year starts NOW!",
  "icon_id": "icon_gift_003",
  "link_url": "/collections/black-friday",
  "schedule": {
    "start": "2026-11-27T00:00:00Z",
    "end": "2026-11-30T23:59:59Z"
  },
  "styling": {
    "color": "#FF0000",
    "position": "header-center"
  },
  "status": "active"
}
```

**2. Storage (Backend)**
- Stored in PostgreSQL database
- Cached in Redis with key: `shop:store123:notifications:active`
- CDN edge cache updated globally

**3. Retrieval (Frontend)**
```javascript
// Customer visits https://mystore.com
fetch('https://api.notificationpro.app/v1/notifications?shop_id=store123')
  .then(res => res.json())
  .then(data => renderNotifications(data));
```

**4. Display (Browser)**
```html
<div class="notification-pro-header" style="position: relative;">
  <button class="notification-icon" aria-label="View notifications">
    <img src="/icons/gift.svg" alt="Gift icon">
    <span class="red-dot"></span>
  </button>
</div>
```

**5. Analytics (Tracking)**
```javascript
// Impression event
analytics.track('notification_impression', {
  notification_id: 'notif_bf2026',
  timestamp: '2026-11-27T10:30:00Z',
  session_id: 'sess_abc123'
});

// Click event
analytics.track('notification_click', {
  notification_id: 'notif_bf2026',
  timestamp: '2026-11-27T10:30:15Z',
  session_id: 'sess_abc123'
});
```

This flow demonstrates how a notification travels from merchant configuration through the system to customer display and finally to analytics tracking.

## Related Topics

- [What is the Storefront Notification System?](What-is-the-Storefront-Notification-System) - Overview and use cases
- [Installing Notification PRO](Installing-Notification-PRO) - How to add the app to your store
- [System Limitations & Dependencies](System%20Limitations%20and%20Dependencies.md) - Technical constraints