---
icon: lucide/list-tree
description: Category management with hierarchical tree and drag-and-drop rebookinging.
---

# Categories

Source: `servicebook-admin/src/pages/Categories/Categories.jsx`

## Overview

The categories page manages the service taxonomy with a hierarchical tree structure supporting infinite nesting.

## Components

| Component | File | Description |
|-----------|------|-------------|
| `CategoryTree` | `components/categories/CategoryTree.jsx` | Drag-and-drop sortable tree |
| `CategoryForm` | `components/categories/CategoryForm.jsx` | Add/edit form with image upload |
| `CategoryServiceList` | `components/categories/CategoryServiceList.jsx` | Services in selected category |

## Features

- **Drag-and-drop** rebookinging (uses `react-beautiful-dnd`)
- **Infinite nesting** via `parent_id` self-reference
- **Image upload** for category icons
- **Delete with dependency checking** — warns if subcategories or services exist

## Redux Slice

Source: `servicebook-admin/src/store/categorySlice.js`

| Action | Description |
|--------|-------------|
| `fetchCategories()` | Load full tree |
| `createCategory(data)` | Add new category |
| `updateCategory(id, data)` | Edit category |
| `deleteCategory(id)` | Remove (with checks) |
| `rebookingCategories(booking)` | Bulk upsert sort_booking |

## Related

- [Services](./services.md) — Service categories
