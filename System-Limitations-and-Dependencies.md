# System Limitations & Dependencies

**Topic Type:** Reference  

## Summary

This reference documents technical limitations, theme compatibility requirements, known behaviors, and system constraints for Notification PRO. Consult this guide before implementation or when troubleshooting issues.
## Technical Constraints

### File Size Limits

| Resource | Limit | Notes |
|----------|-------|-------|
| Notification title | 100 characters | Hard limit |
| Notification message | 500 characters | Hard limit |
| Icon image (custom) | 50 KB | Pro plan only |
| Total notifications | 3 (Free), Unlimited (Pro) | Active notifications |
### Performance Limits

| Metric | Constraint | Impact |
|--------|------------|--------|
| Page load overhead | ~50ms | Async loading |
| Script size | ~15 KB gzipped | Cached 7 days |
| API response time | <200ms | 95th percentile |
| Animation duration | 300ms max | Smooth at 60fps |
## Theme Compatibility

### Fully Supported Themes
**Online Store 2.0 Themes (Recommended):**
- Dawn (Shopify default)
- Refresh
- Sense
- Craft
- All themes built on OS 2.0 architecture
**Requirements:**
- App embed support
- Theme blocks enabled
- Modern Liquid syntax

### Partially Supported Themes
**Legacy Themes (1.0):**
- Brooklyn
- Debut
- Minimal
- Supply
- Venture
- Boundless
- Simple

**Limitations:**
- Manual theme.liquid editing required
- No app embed support
- May conflict with theme updates
- Requires developer assistance

### Unsupported Themes
- Heavily customized themes (custom header structure)
- Pre-2018 themes (very old Liquid syntax)
- Custom checkout pages (Shopify restriction)
- Headless commerce (use API instead)

**Workaround:** Contact support for custom integration assistance.
### Display Constraints
**Simultaneous Notifications:**
- Free: Maximum 3 active
- Pro: Unlimited active
- Display: 1 at a time (priority-based)

**Screen Size Requirements:**
- Minimum width: 320px (iPhone SE)
- Maximum width: No limit
- Recommended: 375px+ for optimal experience

## Known Behaviors
### Session-Based Display

**Behavior:**
- Notifications marked "read" per browser session
- Closing browser clears read status
- Incognito always shows as unread
These are intended behaviors

### Theme Conflicts
**Common Conflicts:**
- Other header-modifying apps
- Custom sticky headers (z-index issues)
- Theme header customizations

**Solutions:**
- Adjust z-index via CSS (Pro plan)
- Coordinate with other app developers
- Contact support for theme-specific fixes
## Integration Constraints
### Shopify API Scopes Required

```
read_content: Access store content
write_script_tags: Inject notification code
read_themes: Check theme compatibility
read_analytics: Provide performance insights
```
## Troubleshooting Common Limitations

### "Notification not appearing"

**Possible causes:**
1. Theme not compatible → Check theme list above
2. App embed not enabled → Enable in Theme Customizer
3. Browser blocking scripts → Check console for errors

### "Styling looks broken"

**Possible causes:**
1. Theme CSS conflicts → Use more specific selectors
2. Custom CSS syntax error → Validate CSS
3. Z-index issue → Adjust z-index value

### "Analytics not tracking"

**Possible causes:**
1. Ad blocker enabled → Cannot bypass
2. Cookie consent not granted → Enable cookies
3. Network issue → Check browser network tab

## Getting Help

**For theme compatibility issues:**
- Contact support with theme name/version
- Provide link to store (development/test store preferred)
- Allow 1-2 business days for response

**For technical limitations:**
- Check if Pro plan removes limitation
- Review API documentation for workarounds
- Contact support for custom solutions

## Related Topics

- [Installing Notification PRO](Installing-Notification-PRO) - Installation requirements
- [System Architecture & Data Flow](System-Architecture-and-Data-Flow) - Technical details
- [Configuration Reference Guide](Configuration-Reference-Guide) - All settings documented
