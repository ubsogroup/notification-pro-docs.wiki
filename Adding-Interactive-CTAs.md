# Adding Interactive CTAs

**Topic Type:** Task  
**Difficulty:** Intermediate  
**Estimated Time:** 15 minutes

## Summary

This task shows you how to add interactive Call-to-Action (CTA) buttons to your notifications. CTAs are clickable buttons that appear within the notification dropdown, allowing you to create multiple action options for customers (e.g., "Shop Now", "Learn More", "View Details").

## Prerequisites

- Notification PRO installed and configured
- At least one notification created
- Basic understanding of notification creation
- Destination URLs ready for each CTA

## Steps

### Step 1: Access CTA Configuration

1. Open Notification PRO dashboard
2. Edit an existing notification or create a new one
3. Scroll to the "Call-to-Action Buttons" section
4. Click "Add CTA" button

![Screenshot: CTA section in editor]

### Step 2: Configure First CTA Button

1. **Button Text:** Enter action text (e.g., "Shop Now", "Learn More")
   - Keep it short: 2-3 words maximum
   - Use action verbs
   
2. **Button URL:** Enter destination link
   - Product page, collection, blog post, or external URL
   
3. **Button Style:** Choose style:
   - Primary (bold, accent color)
   - Secondary (outlined, subtle)
   - Link (text-only, minimal)

4. **Open in New Tab:** Check if external link

![Screenshot: CTA configuration form]

### Step 3: Add Additional CTAs (Optional)

1. Click "Add Another CTA" (max 3 CTAs per notification)
2. Configure second CTA with different action
3. Example:
   - CTA 1: "Shop Collection" → Collection page
   - CTA 2: "Read More" → Blog post
   - CTA 3: "Watch Video" → YouTube link

![Screenshot: Multiple CTAs configured]

### Step 4: Style CTA Buttons

1. Click "Customize CTA Styling"
2. Adjust:
   - Button colors (background, text, border)
   - Button size (small, medium, large)
   - Button shape (square, rounded, pill)
   - Spacing between buttons

3. Preview changes in real-time

### Step 5: Configure Click Tracking

1. Enable "Track CTA Clicks" toggle
2. Add UTM parameters (optional):
   - Campaign name
   - Source
   - Medium
3. Each CTA click will be tracked separately in analytics

### Step 6: Preview and Test

1. Click "Preview" to see CTAs in notification
2. Test each button:
   - Correct destination?
   - Opens in new tab (if set)?
   - Visually distinct from each other?
3. Test on mobile view

### Step 7: Publish Changes

1. Click "Save" or "Update Notification"
2. Verify on live store
3. Test all CTA buttons from customer perspective

## Result

After completing these steps:

✅ Notification includes interactive CTA buttons  
✅ Multiple action options for customers  
✅ CTAs styled to match brand  
✅ Click tracking enabled  
✅ Mobile-optimized button display

## Example

**Example: Product Launch with Multiple CTAs**

Notification Title: "🎉 New iPhone Case Collection!"

Message: "Protect your phone in style. Check out our premium cases."

CTAs:
1. **"Shop Cases"** (Primary button, blue)
   → `/collections/iphone-cases`
2. **"Watch Video"** (Secondary button, outlined)
   → `https://youtube.com/watch?v=...`
3. **"Learn More"** (Link style)
   → `/blogs/news/iphone-case-guide`

Results:
- CTA 1: 1,200 clicks (most popular)
- CTA 2: 450 clicks
- CTA 3: 280 clicks
- Total engagement: 1,930 actions

## Related Topics

- [Creating Your First Notification Banner](Creating-Your-First-Notification-Banner)
- [Visual Customization](Visual-Customization)
- [Configuration Reference Guide](Configuration-Reference-Guide)
