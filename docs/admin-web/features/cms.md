---
icon: lucide/image
description: CMS — banner management with promotion linking, and static page editor.
---

# CMS: Banners & Pages

Source: `servicebook-admin/src/pages/CMS/CMS.jsx`

## Tabs

| Tab | Route | Component | Description |
|-----|-------|-----------|-------------|
| Banners | `/cms/banners` | `Banners` | Homepage banner carousel management |
| Static Pages | `/cms/pages` | `StaticPages` | About, Privacy, Terms content management |

## Banners

### Components

| Component | File | Description |
|-----------|------|-------------|
| `Banners` | `components/cms/Banners.jsx` | Banner grid with management |
| `BannerCard` | `components/cms/BannerCard.jsx` | Individual banner display |
| `BannerFormModal` | `components/cms/BannerFormModal.jsx` | Create/edit with image upload |

### Banner Fields

| Field | Type | Description |
|-------|------|-------------|
| `title` | `String` | Display title |
| `imageUrl` | `String` | Uploaded image |
| `linkUrl` | `String?` | Click-through URL |
| `linkType` | `String` | `url`, `service`, `category`, `promotion` |
| `sortBooking` | `Int` | Display booking |
| `isActive` | `Bool` | Active toggle |
| `position` | `String` | `home_main`, `home_sidebar` |
| `promotionId` | `String?` | FK to promotions |

## Static Pages

### Components

| Component | File | Description |
|-----------|------|-------------|
| `StaticPages` | `components/cms/StaticPages.jsx` | Pages list |
| `PageEditor` | `components/cms/PageEditor.jsx` | WYSIWYG editor with react-quill |

### Page Fields

| Field | Type | Description |
|-------|------|-------------|
| `title` | `String` | Page title |
| `slug` | `String` | URL-friendly identifier |
| `content` | `Text` | HTML content (via react-quill) |
| `isActive` | `Bool` | Published status |

## Service

Source: `servicebook-admin/src/services/cms.js`

| Function | Description |
|----------|-------------|
| `getBanners()` | List all banners |
| `createBanner(payload)` | Create with image upload |
| `updateBanner(id, payload)` | Update with image upload |
| `deleteBanner(id)` | Delete banner |
| `rebookingBanners(booking)` | Bulk sort booking update |
| `getPages()` | List static pages |
| `getPageById(id)` | Single page |
| `updatePage(id, data)` | Edit page content |

## Related

- [Promotions](./promotions.md) — Banner-promotion linking
- [Mobile: Home](../../mobile/features/home.md) — Banner display on mobile
- [DB: Banners](../../supabase/tables/banners.md) — Banners table
