# Google Maps Timeline Converter

Use the app in your browser: https://brandonml.github.io/google-maps-timeline-converter/

## What Is This App?

Have you ever wanted to see all the places you've been on a map? Google Maps tracks your location history, but in 2024, Google changed how this data is stored and exported. This makes it difficult to:

- **Combine data from multiple accounts** (like your personal and work accounts)
- **Merge old and new timeline data** into one complete history
- **Import your data into mapping tools** like Google My Maps
- **Clean up duplicate records** to make the data manageable

This app solves these problems by converting, cleaning, and merging your Google Timeline data into formats you can actually use.

## Why You Need This

**Common scenarios:**

- You had multiple Google accounts on your phone and your location data is split across them
- You want to see your complete travel history on a single map
- Google's new Timeline format (2024+) isn't compatible with the old format
- You have thousands of records and need to reduce them to under 2,000 (per layer) for Google My Maps
- You want to create a visual record of everywhere you've traveled

**What you can do with the converted data:**

- Create beautiful custom maps in Google My Maps showing everywhere you've been
- Import into spreadsheet software to analyze your travel patterns
- Keep a permanent backup of your location history in a usable format
- Share your travel map with friends and family
- Track business travel for expense reports or taxes

---

## How to Use

### Getting Your Timeline Data

**For OLD format data (pre-2024):**

1. Go to [Google Takeout](https://takeout.google.com/)
2. Deselect all, then select only "Location History"
3. Choose JSON format
4. Download and unzip
5. Find files in: `Location History\Semantic Location History\YEAR\YEAR_MONTH.json`

**For NEW format data (2024+):**

1. On your Android device: **Settings → Location → Location Services → Timeline → Export Timeline Data**
2. This creates a `Timeline.json` file with all your recent data
3. Transfer this file to your computer

### Using the App

1. **Open the Webapp** - Open [the webapp](https://brandonml.github.io/google-maps-timeline-converter/) in your browser.
2. **Add your files** - Drag and drop (or browse for) all your old monthly JSON files AND your new `Timeline.json` file. Each file is labeled **Pre-2024** or **2024+** so you can spot a wrong file before converting.
3. **Choose cleaning options** - Keep the three toggles on to remove activity segments, remove duplicates, and split the result into files of 2,000 records or fewer for Google My Maps.
4. **Click "Convert"** - The app merges and cleans everything. If a file can't be read, the error names it and offers to remove it and retry.
5. **Download your results** - Get CSV (for Google My Maps), KML (for mapping tools), or JSON (for backup). Use **Start over** to convert a new set of files.
6. **Getting place names** - Newer records in `timeline.json` don't include the place name. If you want to enhance your timeline data by retrieving the place name, you can use the apps script provided in the `tools` folder. Be sure to review the README in that directory for more information.

### Privacy Note

All file processing happens entirely in your web browser. Your location data never leaves your device or gets uploaded to any server.

The site uses Google Analytics to count anonymous usage events (for example page views, files processed, record counts and downloads). The contents of your files are never sent.

---

## For Developers

This is a React + TypeScript + Vite application using Tailwind CSS v4 for styling.

### Tech Stack

- **React 19** with TypeScript
- **Vite 8** for fast development and building
- **Tailwind CSS v4** via `@tailwindcss/vite` plugin
- **Lucide React** for icons
- **Vitest** for unit tests
- **Geist / Geist Mono** fonts, loaded from Google Fonts in `index.html`

### Project Setup

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Check formatting (Prettier) and lint
npm run format:check
npm run lint

# Apply formatting
npm run format

# Run unit tests
npm test

# Build for production
npm run build

# Preview production build
npm preview
```

A Husky pre-commit hook runs the format check, lint and tests, then rebuilds and stages `docs/` (the GitHub Pages output). Commit `docs/` with the source change that caused it; CI fails if `docs/` is stale.

The app will be available at `http://localhost:5173`

### File Structure

```
src/
  ├── App.tsx          # Main application component
  ├── components/      # Small UI pieces (option toggles and tooltips)
  ├── lib/             # Pure helpers with unit tests (file format detection, formatting)
  ├── main.tsx         # React app entry point
  └── index.css        # Tailwind import plus design tokens (colors, fonts, animations)
```

### Tailwind Configuration

This project uses **Tailwind CSS v4** with the Vite plugin. The configuration is minimal:

- **`vite.config.ts`** - Includes `@tailwindcss/vite` plugin
- **`postcss.config.js`** - Uses `@tailwindcss/postcss` adapter
- **`src/index.css`** - Contains `@import "tailwindcss" source(none);`, `@source` lines that limit class scanning to `src/` and `index.html` (so markdown edits never change the shipped bundle), and an `@theme` block with the design tokens and keyframes

**Important:** Do NOT mix Tailwind v3 and v4 syntax. Use `@import "tailwindcss"` in your CSS, not the old `@tailwind` directives.

### Key Features

- **Format Detection** - Automatically detects old (timelineObjects) vs new (semanticSegments) JSON formats, and labels each file in the list from a small sample of its contents
- **Data Conversion** - Converts new format to old format structure for compatibility
- **Smart Cleaning** - Removes activity records and duplicates while preserving valuable address data
- **Multi-Format Export** - Generates JSON, CSV, and KML outputs
- **Client-Side Processing** - All data processing happens in the browser using the File API

### Data Processing Logic

1. **Parse JSON** - Reads uploaded files and detects format
2. **Convert** - Transforms new format (semanticSegments) to old format (timelineObjects)
3. **Clean** - Optionally removes:
   - Activity records (walking, driving segments)
   - Duplicate visits (by PlaceId or coordinates, but only when Address is blank)
4. **Merge** - Combines all timeline objects from all uploaded files
5. **Export** - Converts to CSV/KML/JSON for download

### TypeScript Types

The app uses strict TypeScript with interfaces for:

- `Location` - Place coordinates and metadata
- `PlaceVisit` - Visit to a specific location
- `ActivitySegment` - Movement between locations
- `TimelineObject` - Union type of visits and activities

### Troubleshooting

**CSS not loading?**

- Ensure you have only ONE PostCSS config file (`postcss.config.js`)
- Check that `vite.config.ts` includes the `tailwindcss()` plugin
- Verify `index.css` uses `@import "tailwindcss";` (not `@tailwind` directives)
- Delete `node_modules` and reinstall if switching Tailwind versions

**Build errors?**

```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
npm run dev
```

### Contributing

This is a utility tool for personal use, but contributions are welcome! Feel free to:

- Report bugs or issues
- Suggest new features
- Submit pull requests
- Share your use cases

### License

This project is released under the [MIT License](LICENSE), free for personal and commercial use.

### Version History

Releases are tagged `v<version>` with generated notes on the [Releases page](https://github.com/BrandonML/google-maps-timeline-converter/releases). To release: bump `version` in `package.json` in a PR and add a row below; merging to `main` creates the tag and Release.

| Version | Date | Notes |
| --- | --- | --- |
| 1.0.0 | 2026-12-13 | First tagged release: MIT license, Prettier, CI checks for `docs/`, current dependencies (Vite 8, ESLint 10, React 19) |
