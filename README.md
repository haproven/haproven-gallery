# Haproven Gallery

**A visual collection of moments from the Haproven ecosystem.**

Haproven Gallery is a dedicated public repository for storing, organizing, and managing photos from Haproven events, projects, activities, and community moments.

## Repository Structure

```text
haproven-gallery/
├── data/
│   ├── gallery.json
│   ├── 2025.json
│   └── 2026.json
│
├── images/
│   ├── events/
│   ├── projects/
│   ├── community/
│   └── activities/
│
└── README.md
```

## Data Management

Gallery data is organized year-wise to keep photo records structured and easy to maintain.

### Master Index — `data/gallery.json`

The master file contains general gallery information and links to yearly JSON files. It does not store individual photo records.

### Yearly Files

Each year has a separate JSON file containing its photo records.

- `2025.json` — Photos from 2025.
- `2026.json` — Photos from 2026.
- `2027.json` — Photos from 2027.

Each yearly file contains its year and a collection of photos.

## Photo Information

Every photo record can include:

- `id` — Unique photo identifier.
- `title` — Photo title.
- `category` — Photo category.
- `location` — Photo location.
- `date` — Photo or event date.
- `image` — Image file path.

## Adding New Photos

1. Upload the image to its appropriate category folder.
2. Add its information to the relevant year-wise JSON file.
3. Add a new year file when needed.
4. Register that file in `data/gallery.json`.

## Website Integration

The Haproven website uses the master index to discover available year-wise files and load their photo records.

**Master JSON:**

```text
https://raw.githubusercontent.com/haproven/haproven-gallery/main/data/gallery.json
```

## Image Guidelines

- Prefer optimized WebP images.
- Use descriptive lowercase filenames.
- Keep images organized by category.
- Avoid duplicate images.
- Upload only photos approved for public display.

## About Haproven

Haproven is a technology ecosystem focused on hackathons, projects, events, tools, and community collaboration.

**Website:** https://haproven.netlify.app/  
**GitHub:** https://github.com/haproven

---

*Where Ideas Get Proven.*