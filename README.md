# Prathviraj Singh — Portfolio

Personal portfolio built with **React (CRA)** showcasing experience, skills, projects, and GitHub activity. Deployed on **GitHub Pages**.

## Live Site
`https://prithvirajz.github.io/Protfolio`

## Tech Stack
- React 18 (Create React App)
- React Icons, React Scroll, React Markdown + rehype-raw
- Axios (GitHub API for repos)
- CSS (custom components, Matrix background)

## Features
- Terminal-style sections with typing effect for resume content.
- Radial side menu for quick navigation between sections.
- GitHub repos section (points to `prithvirajz`).
- Download Resume button (Google Drive link).
- Project “Try” button (DrowseGuard Streamlit demo).
- Back-to-top button and Matrix background.

## Getting Started
```bash
git clone https://github.com/prithvirajz/Protfolio.git
cd Protfolio
npm install
npm start
```
App runs at `http://localhost:3000`.

## Build
```bash
npm run build
```

## Deploy to GitHub Pages
Configured in `package.json`:
```bash
npm run deploy
```
This builds the site and publishes to the `gh-pages` branch.

## Update Resume Link
Edit `src/components/ResumeButton.js` and replace the `href` with your PDF/Drive link.

## Update Projects / “Try” Buttons
Edit `src/resumeData.js` under the `projects` section. Buttons are standard `<a>` tags with class `project-button`.

## GitHub Repos Feed
Edit `src/components/GitHubRepos.js` and change the GitHub username in the axios URL if needed.

## Scripts
- `npm start` — run dev server
- `npm run build` — production build
- `npm run deploy` — build + deploy to GitHub Pages

## Notes
- CRA shows some deprecation/source map warnings; builds still succeed.
- The site assumes the homepage `/Protfolio` as set in `package.json`.

