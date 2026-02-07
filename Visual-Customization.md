# Visual Customization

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
2. Click "Settings" tab
![Settings tab](https://github.com/ubsogroup/notification-pro-docs/blob/main/images/style%20settings.png?raw=true)

### Step 2: Customize Styles

**Notification Header:** the title of the dropdown menu
1. Font size
2. Font weight
3. Font color
4. Top and bottom paddings
![[title.png]](https://github.com/ubsogroup/notification-pro-docs/blob/main/images/title.png?raw=true)

**Notification Card Header and Body**: Both parts can customize seperatly
1. Font size
2. Font weight
3. Text color
4. Text hover color: The color the text changes to when someone moves their mouse over it
5. Top and bottom paddings
6. Text alignment
![Preview card body](https://github.com/ubsogroup/notification-pro-docs/blob/main/images/body.png?raw=true)
*All setting can be previewed on the right side in real time*

**Icons:**
1. Icon color
2. Icon hover color
3. Icon size
4. Badge color
![Preview Icon](https://github.com/ubsogroup/notification-pro-docs/blob/main/images/icon.png?raw=true)
*All setting can be previewed on the bottom side in real time*

### Step 3: Advanced CSS (Pro Plan)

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
1. Test thoroughly across browsers

### Step 4: Save and Apply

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
## Example

**Before Customization:**
![before customization](https://github.com/ubsogroup/notification-pro-docs/blob/main/images/before%20customization.png?raw=true)
- Default black color, so cannot see on the black heading
- The font size is too big and not fit the theme
- background is white and doesn't match the style of the page.

**After Customization:**
![after customization](https://github.com/ubsogroup/notification-pro-docs/blob/main/images/after%20customization.png?raw=true)
- Notification header
	- Change the font color
	- Change the font size
- Notification text
	- Change the padding
	- Change the text color
- Icon 
	- Change the style from "File" to "Bell"
	- Change the default color from black to white
	- Change the hover color from black to blue

Result: Notification seamlessly integrates with store design, customers perceive it as native to the site.

## Related Topics

- [Creating Your First Notification Banner](Creating%20Your%20First%20Notification%20Banner.md)
- [Optimizing for Mobile vs. Desktop](Optimizing-for-Mobile-vs-Desktop)
- [Configuration Reference Guide](Configuration%20Reference%20Guide.md)
