# AI Agent Instructions for TailAdmin Next.js Template

This file provides guidance for AI coding agents customizing this Next.js admin dashboard template.

## Quick Start

1. **Dashboard**: Edit pages in `src/app/` directory
2. **Components**: Customize components in `src/components/`
3. **Styling**: Tailwind CSS is used throughout

---

## Files to MODIFY (Customize These)

### Pages
| Location | Purpose |
|----------|---------|
| `src/app/` | All page routes |
| `src/app/page.tsx` | Dashboard home |

### Components
| Location | Purpose |
|----------|---------|
| `src/components/` | Reusable UI components |
| `src/components/Sidebar/` | Navigation sidebar |
| `src/components/Header/` | Top header |

### Configuration
| File | Purpose |
|------|---------|
| `tailwind.config.js` | Theme customization |
| `next.config.js` | Next.js configuration |

---

## Files to KEEP (Don't Modify Unless Necessary)

```
src/components/Charts/    # Chart components
src/components/Tables/    # Table components
src/hooks/               # Custom React hooks
src/lib/                 # Utility libraries
```

---

## Admin Dashboard Features

This template includes:
- Sidebar navigation
- Dashboard charts
- Data tables
- Form components
- Authentication pages (sign-in, sign-up)

---

## Build and Test

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build

# Start production server
npm run start
```

---

## Deployment Notes

This is a Next.js app with server-side features.

For static export (limited functionality):
```javascript
// next.config.js
module.exports = {
  output: 'export',
  images: { unoptimized: true }
};
```

For full functionality, deploy to Vercel, Netlify (with Next.js runtime), or similar.
