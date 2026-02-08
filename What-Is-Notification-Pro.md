# What is Notification Pro?

## Summary

The Storefront Notification System is a customizable header notification feature in Notification PRO that allows Shopify merchants to display important announcements, promotions, and updates to customers visiting their store. 
For users that are not familiar with Shopify, can start from:
- What Shopify is
- How your Notification PRO app works inside Shopify
- How Notification PRO Behaves Inside Shopify
Then we will discuss the benefits of Notification Pro and comparison between other marketing tools.

## ✔ What is Shopify?
**Shopify is a cloud-based platform that allows merchants to create and manage their online stores.**  
It provides:
- A web-based **Admin dashboard** (for merchants)
- A **Storefront** (what customers see)
- A **Theme system** (templates written in Liquid)
- A marketplace of **Apps** that extend store functionality
This assignment covers documentation for **Notification PRO**, a Shopify App.
## ✔ What is a Shopify App?
A Shopify App works like a **plugin**.  
Merchants install apps to add extra features to their store.

Your app, **Notification PRO**, adds:
- **Custom notification banners**
- **Visual alerts** at the top of the storefront
- **Configurable text, colors, buttons**
## ✔ How Notification PRO Behaves Inside Shopify

Notification PRO is not a standalone software.  
It works **inside the Shopify ecosystem**.  
This means:
### 1. In **Shopify Admin**

![Shopify admin](https://cdn.shopify.com/s/files/1/0249/6376/files/ShopifyAlerts.gif?v=1748194811)

*Figure 1: Shopify Admin*

Merchants configure:
- Notification text
- Display rules
- Colors / fonts
- Scheduling
- Localization
### 2. In **Theme Editor (Customize)**
![theme editor](https://cdn.shopify.com/shopifycloud/help-center/manual/themes/theme-editor/double-sidebar.gif)

*Figure 2: Shopify Theme Editor*

Merchants preview the banner on their storefront.  
The app exposes blocks (components) that are inserted into the store’s theme.
### 3. In **Storefront**
Customers see the final notification banner.

### 4. How Everything Fits Together 

```pqsql
             ┌───────────────────────────┐
             │       Shopify Admin       │
             │  (Merchant configuration) │
             └──────────────┬────────────┘
                            │
                            │ App settings saved
                            ▼
        ┌──────────────────────────────────────┐
        │          Notification PRO App        │
        │ - Creates notification configuration │
        │ - Provides UI to edit banner design  │
        │ - Exposes API endpoints              │
        └──────────────┬──────────────┬────────┘
                       │              │
                       │              │ Provides preview
     Injects banner    │              │ 
     into theme Liquid │              ▼
                       │      Shopify Theme Editor
                       │    (Customize → Preview UI)
                       │
                       ▼
           ┌──────────────────────────────┐
           │        Storefront            │
           │ (What customers actually see)│
           │  → Banner displayed here     │
           └──────────────────────────────┘

```
*Figure 3: Diagram of a Very Simple Shopify Architecture*


## How It Compares to Alternatives

| Method | Visibility | Intrusiveness | User Control | Analytics |
|--------|-----------|---------------|--------------|-----------|
| **Notification System** | High | Low | Full | Yes |
| Popup/Modal | Very High | Very High | Limited | Yes |
| Banner Ad | High | Medium | None | Limited |
| Email | Medium | Low | Full | Yes |
| Social Media | Low | Low | Full | Limited |
## Business Benefits
- Affordable marketing tool (Free plan available)
- Quick to set up (no coding required)
- Professional appearance
- Measurable results

## Related Topics

- [System Architecture & Data Flow](System-Architecture-and-Data-Flow) - Technical details of how notifications work
- [Creating Your First Notification Banner](Creating%20Your%20First%20Notification%20Banner.md) - Quick start guide
- [Adding Interactive CTAs](Adding-Interactive-CTAs) - Learn to add clickable buttons