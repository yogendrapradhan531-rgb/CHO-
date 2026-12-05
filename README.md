# Course Plan Builder

A browser-based tool for creating university course plans and exporting them as a Word (`.docx`) document.

**Live demo:** https://course-planner.vercel.app *(update with your URL)*

## Features

- **Manual Entry:** fill in the course plan step by step: header details, course description, outcomes, units, assessments and references.
- **Smart Auto-Fill:** upload a course catalogue `.docx` (parsed in the browser with [Mammoth.js](https://github.com/mwilliamson/mammoth.js)) and the form fills itself in.
- **Program and course data:** program outcomes come from `data/programs.json`, and course details from `data/catalogue.json`.
- **Export to Word:** generates a ready-to-submit `<CourseCode>_Course_Plan.docx` that downloads straight to your device.
- **No backend:** everything runs client-side. Uploaded files never leave your browser.

## Project Structure

```
course-plan-builder/
├── index.html          # Entire app (HTML, CSS, JS and Mammoth bundled inline)
└── data/
    ├── catalogue.json  # Course catalogue (course code → details)
    └── programs.json   # Programs and their program outcomes
```

## Run Locally

The app fetches JSON files, so open it through a local server rather than double-clicking the file.

```bash
# Option 1: Python
python -m http.server 8000

# Option 2: Node
npx serve .
```

Then open http://localhost:8000.

## Deploy

It's a static site, so it needs no build step.

- **Vercel:** import the repo, set Application Preset to `Other`, leave the build command empty, and deploy.
- **Render:** create a Static Site, leave the build command empty, and set the Publish Directory to `.`.

## Updating Data

Edit `data/catalogue.json` or `data/programs.json`, commit and push. Vercel or Render redeploys automatically.

## Tech Stack

HTML, CSS and vanilla JavaScript, with Mammoth.js for reading `.docx` files.

## Author

Yogendra Pradhan, MCA, Presidency University, Bangalore