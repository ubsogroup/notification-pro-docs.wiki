# UAT & Previewing

**Topic Type:** Task   
**Difficulty:** Intermediate  
**Estimated Time:** 15 minutes

## Summary

This task covers User Acceptance Testing (UAT) and previewing notifications before publishing them live. You'll learn to test notifications in a safe environment, identify issues, and ensure quality before customer-facing deployment.

## Prerequisites

- Notification created and configured
- Access to test environment or preview mode
- Testing checklist prepared
- Multiple devices/browsers for testing

## Steps

### Step 1: Enable Preview Mode

1. In notification editor, click "Preview Mode"
2. Notification gets preview URL: `?npro_preview=notif_123`
3. Share preview link with team (doesn't show to public)

### Step 2: Desktop Testing

1. Open preview link on desktop browser
2. Test all functionality:
   - Icon appears in header
   - Red dot indicator displays
   - Dropdown opens on click
   - Content renders correctly
   - CTAs link to correct pages
   - Animations smooth (if enabled)

### Step 3: Mobile Testing

1. Open preview link on mobile device
2. Check mobile-specific issues:
   - Icon visible and tappable
   - Dropdown fits screen width
   - Text readable without zooming
   - Buttons large enough to tap
   - No horizontal scroll
   - Works in portrait and landscape

### Step 4: Cross-Browser Testing

Test in:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile Safari (iOS)
- Chrome Mobile (Android)

### Step 5: Content Review

UAT Checklist:
```
Content:
[ ] Title free of typos
[ ] Message clear and concise
[ ] Links go to correct destinations
[ ] CTAs have action-oriented text
[ ] Emojis display correctly
[ ] Special characters render properly

Design:
[ ] Colors match brand
[ ] Fonts consistent with store
[ ] Icon appropriate for message
[ ] Spacing and alignment correct
[ ] Mobile responsive

Functionality:
[ ] Notification dismisses properly
[ ] Click tracking works
[ ] Scheduled timing correct
[ ] Language variants display
[ ] Analytics recording events
```

### Step 6: Stakeholder Review

1. Share preview link with:
   - Marketing team
   - Design team
   - Store owner
2. Collect feedback
3. Make revisions
4. Re-preview until approved

### Step 7: Final Pre-Launch Check

1. Verify all feedback implemented
2. Test one more time end-to-end
3. Check scheduled dates/times
4. Confirm target audience settings
5. Ready to publish!

## Result

After UAT and previewing:

✅ Notification tested across devices/browsers  
✅ Content reviewed and approved  
✅ Issues identified and fixed  
✅ Stakeholder sign-off received  
✅ Confidence in quality before launch

## Example

**UAT Process for Holiday Campaign:**

Day 1: Preview created
- Marketing reviews content → Requests title change
- Designer reviews styling → Suggests darker blue

Day 2: Revisions made
- New preview shared
- Mobile testing reveals button too small
- Fixed: Increased button size to 48px

Day 3: Final approval
- All stakeholders approve
- Cross-browser testing complete
- Scheduled for launch

Day 4: Launch
- Notification goes live
- No issues reported
- High engagement from day one

## Related Topics

- [Creating Your First Notification Banner](Creating-Your-First-Notification-Banner)
- [Managing Active Notifications](Managing-Active-Notifications)
