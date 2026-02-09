## Packages
react-leaflet | Map visualization for IP location
leaflet | Core map library
react-helmet-async | SEO meta tags management
clsx | Utility for constructing className strings conditionally
tailwind-merge | Utility for merging Tailwind CSS classes

## Notes
Tailwind Config - extend fontFamily:
fontFamily: {
  display: ["var(--font-display)"],
  body: ["var(--font-body)"],
}
API Endpoints:
GET /api/geolocation/:ip - Look up an IP (use 'me' for current user)
GET /api/history - Get recent searches
Map implementation needs 'leaflet' CSS import in index.css
