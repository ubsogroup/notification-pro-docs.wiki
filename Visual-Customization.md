# Visual Customization

**Topic Type:** Task  
**Difficulty:** Intermediate  
**Estimated Time:** 20 minutes

## Summary

This task guides you through customizing the visual appearance of your notifications to match your store's branding. You'll learn to adjust colors, fonts, positioning, and advanced styling to create a cohesive look.

## Prerequisites

- Notification PRO installed
- Basic notification created
- Brand colors and fonts identified
- (Optional) Basic CSS knowledge for advanced customization

## Steps

### Step 1: Access Style Settings

1. Open Notification PRO dashboard
2. Select notification to customize
3. Click "Style & Appearance" tab
4. Style editor opens with live preview

### Step 2: Customize Colors

**Notification Background:**
1. Click color picker next to "Background Color"
2. Enter hex code (e.g., #FFFFFF) or select from palette
3. Adjust opacity if needed (0-100%)

**Text Colors:**
1. Title color: Set primary text color
2. Message color: Set body text color
3. Ensure contrast ratio meets accessibility standards (4.5:1 minimum)

**Accent Color:**
1. Set color for icon, CTA buttons, red dot
2. Use your brand's primary color
3. Preview on both light and dark backgrounds

![Screenshot: Color customization panel]

### Step 3: Configure Fonts

1. **Font Family:**
   - Select from available fonts
   - Or enter custom font name if loaded in theme

2. **Font Sizes:**
   - Title: 16-24px recommended
   - Message: 14-16px recommended
   - Adjust for mobile (auto-scaling available)

3. **Font Weight:**
   - Title: Bold (600-700)
   - Message: Regular (400) or Medium (500)

![Screenshot: Font settings]

### Step 4: Adjust Positioning

**Icon Position:**
- Header Left
- Header Center  
- Header Right (default)

**Dropdown Alignment:**
- Left-aligned
- Center-aligned
- Right-aligned (follows icon position)

**Vertical Offset:**
- Adjust distance from top of page (0-50px)

### Step 5: Advanced CSS (Pro Plan)

For advanced users:

1. Enable "Custom CSS" toggle
2. Add custom styles:
   ```css
   .notification-pro-header {
     box-shadow: 0 4px 6px rgba(0,0,0,0.1);
     border-radius: 8px;
   }
   
   .notification-title {
     font-family: 'Your Custom Font', sans-serif;
   }
   ```
3. Test thoroughly across browsers

### Step 6: Mobile-Specific Styling

1. Switch to "Mobile View" in editor
2. Adjust mobile-only settings:
   - Smaller font sizes
   - Adjusted padding
   - Touch-friendly button sizes (minimum 44x44px)
3. Preview on actual mobile device

### Step 7: Save and Apply

1. Click "Save Styles"
2. Apply to:
   - This notification only
   - All notifications (create style preset)
3. Verify on live store

## Result

After customization:

✅ Notification matches brand colors  
✅ Fonts consistent with store theme  
✅ Positioning optimized for header layout  
✅ Mobile-responsive styling applied  
✅ Professional, cohesive appearance

## Example

**Before Customization:**
- Default blue colors
- Generic sans-serif font
- Standard positioning

**After Customization:**
- Brand Colors:
  - Background: #F8F9FA (light gray)
  - Title: #2C3E50 (dark blue)
  - Accent: #E74C3C (brand red)
- Custom Font: "Montserrat" (brand font)
- Position: Header right, 10px offset
- Mobile: Reduced padding, 14px fonts

Result: Notification seamlessly integrates with store design, customers perceive it as native to the site.

## Related Topics

- [Creating Your First Notification Banner](Creating-Your-First-Notification-Banner)
- [Optimizing for Mobile vs. Desktop](Optimizing-for-Mobile-vs-Desktop)
- [Configuration Reference Guide](Configuration-Reference-Guide)
