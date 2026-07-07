# Image Guide — South Trails Website

All decorative illustrations have been replaced with `<img>` placeholders.
Each one is marked in the HTML with a comment like `<!-- IMAGE SLOT #N -->`
right above the tag, so you can search for "IMAGE SLOT" in VS Code
(Ctrl+Shift+F / Cmd+Shift+F) to jump to each one.

Drop your real photos into the `images/` folder using the exact filenames
below (or update the `src=""` in the HTML if you name them differently).

## Folder structure to fill in

```
images/
├── hero-temple.jpg
├── about-story.jpg
├── destinations/
│   ├── madurai.jpg
│   ├── alleppey.jpg
│   ├── munnar.jpg
│   ├── kanyakumari.jpg
│   ├── ooty.jpg
│   └── rameshwaram.jpg
└── team/
    ├── karthik.jpg
    ├── lakshmi.jpg
    ├── ravi.jpg
    └── meera.jpg
```

## Slot-by-slot reference

| Slot # | Page | File to add | Recommended size | Subject |
|---|---|---|---|---|
| 1 | index.html | `images/hero-temple.jpg` | 800×920px (portrait) | Hero banner — a striking temple, hill, or backwater shot |
| 2 | index.html | `images/destinations/madurai.jpg` | 800×400px (2:1) | Meenakshi Amman Temple, Madurai |
| 3 | index.html | `images/destinations/alleppey.jpg` | 800×400px (2:1) | Backwater houseboat, Alleppey |
| 4 | index.html | `images/destinations/munnar.jpg` | 800×400px (2:1) | Tea estates, Munnar |
| 5 | index.html | `images/destinations/kanyakumari.jpg` | 800×400px (2:1) | Coastline, Kanyakumari |
| 6 | index.html | `images/destinations/ooty.jpg` | 800×400px (2:1) | Nilgiri hills, Ooty |
| 7 | index.html | `images/destinations/rameshwaram.jpg` | 800×400px (2:1) | Ramanathaswamy Temple, Rameshwaram |
| 8 | about.html | `images/about-story.jpg` | 840×760px | Team, office, or a signature destination shot |
| 9 | about.html | `images/team/karthik.jpg` | 200×200px (square) | Team headshot — Karthik R. |
| 10 | about.html | `images/team/lakshmi.jpg` | 200×200px (square) | Team headshot — Lakshmi N. |
| 11 | about.html | `images/team/ravi.jpg` | 200×200px (square) | Team headshot — Ravi S. |
| 12 | about.html | `images/team/meera.jpg` | 200×200px (square) | Team headshot — Meera P. |

## What was intentionally left as vector (not photo) content

These are interface elements, not stock photography, so they're still SVG:
- The logo mark in the header/footer (small gopuram icon)
- The small line-icons in the "Why Choose Us" / "Services" / "Trip Styles" cards
- The reviewer initials on the Reviews page (e.g. "P", "A") — a common UI
  pattern; swap these for real customer photos too if you'd like, just ask
- The WhatsApp floating button icon
- The thin arch "tier divider" strips between sections (a design motif, not a photo)

## Notes on swapping images in

- Keep the same aspect ratio as listed above so the layout doesn't shift or crop oddly — `object-fit: cover` is already applied, so slightly-off ratios will still crop gracefully.
- Use `.jpg` or `.webp` for photos (smaller file size than `.png`).
- Compress images before uploading (e.g. via [squoosh.app](https://squoosh.app)) — aim under 300KB each so the site stays fast, which also helps SEO.
- Every `<img>` already has descriptive `alt` text for accessibility and SEO — update the wording if the photo you use shows something slightly different from the description.
