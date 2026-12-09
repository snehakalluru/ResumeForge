# ResumeForge

ResumeForge is a modern, browser-based resume builder for creating, previewing, optimizing, and exporting professional resumes. It provides a complete editing experience with real-time templates, local ATS analysis, theme controls, automatic saving, and PDF export.

## 1. Project Title and Description

**ResumeForge** is a responsive React application that helps job seekers build polished resumes without sending their personal data to a server. Users can enter resume details, switch between ATS-friendly designs, check keyword alignment, customize the interface, and download the selected layout as a PDF.

## 2. Problem Statement

Creating a resume that is both visually appealing and readable by applicant tracking systems can be difficult. Existing tools often require account creation, store sensitive personal information remotely, limit template customization, or produce PDFs with unwanted branding.

## 3. Solution Overview

ResumeForge combines a structured resume editor, live preview, template gallery, ATS scoring, and PDF export in one private browser experience.

- Resume data is maintained in React state.
- Drafts are stored locally in the browser using `localStorage`.
- A live preview updates as users enter or modify information.
- ATS analysis runs entirely in the browser.
- The selected resume layout is exported directly to an A4 PDF.

## 4. Key Features

- Complete sections for personal details, summary, skills, experience, projects, education, certifications, achievements, and languages
- Three resume templates:
  - Classic ATS
  - Modern Professional
  - Creative Professional
- Real-time resume preview with empty-section suppression
- Sample resume loading
- Local ATS readiness, completeness, keyword match, and improvement analysis
- Job-description keyword comparison
- Light and dark interface themes
- Custom accent colors and preview font sizing
- Automatic local saving of resume content, template, theme, and job description
- Watermark-free PDF export
- Responsive editing and preview workspace

## 5. Screenshots / Live Demo

### Screenshots

Screenshots can be added to a `screenshots/` directory and referenced here:

- `screenshots/resume-editor.png` - Resume editor and live preview
- `screenshots/template-gallery.png` - Available resume templates
- `screenshots/ats-analysis.png` - ATS score and keyword suggestions

### Live Demo

Vercel: <https://resume-forge-9a6q0wdaz-snehakallurus-projects.vercel.app/>

## 6. Technology Stack

| Area | Technology |
| --- | --- |
| Frontend | React 18 |
| Language | TypeScript |
| Build Tool | Vite 5 |
| Styling | CSS |
| PDF Export | html2pdf.js |
| Animation | Framer Motion |
| Persistence | Browser `localStorage` |
| Package Manager | npm |

## 7. Project Architecture

```text
User
  |
  v
React Interface
  |
  +--> Resume Editor --> ResumeData State
  |                         |
  |                         +--> Live Preview
  |                         |
  |                         +--> ATS Analysis Utility
  |
  +--> Template Gallery --> Selected Template
  |
  +--> Theme Controls --> CSS Theme Variables
  |
  +--> PDF Export --> html2pdf.js --> A4 PDF

State and drafts are persisted in browser localStorage.
```

The application entry point initializes the shared resume, template, theme, and job-description state. The editor and ATS dashboard consume that state through typed React components and utility functions.

## 8. Project Folder Structure

```text
ResumeForge/
|-- public/
|-- src/
|   |-- components/
|   |   |-- ATSDashboard.tsx
|   |   |-- Preview.tsx
|   |   |-- ResumeBuilder.tsx
|   |   |-- TemplateCard.tsx
|   |   |-- TemplateGallery.tsx
|   |   |-- TemplatePreviewModal.tsx
|   |   `-- ThemeCustomizer.tsx
|   |-- data/
|   |   |-- resume.ts
|   |   `-- templates.ts
|   |-- utils/
|   |   `-- ats.ts
|   |-- App.tsx
|   |-- html2pdf.d.ts
|   |-- index.css
|   |-- main.tsx
|   `-- types.ts
|-- index.html
|-- package.json
|-- tsconfig.json
|-- vite.config.ts
`-- README.md
```

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm

### Installation

```bash
git clone https://github.com/snehakalluru/ResumeForge.git
cd ResumeForge
npm install
```

### Development

```bash
npm run dev
```

Open the local URL shown by Vite, usually `http://localhost:5173`.

### Production Build

```bash
npm run build
npm run preview
```

## 12. Testing

The production build is verified with Vite.

```bash
npm run build
```

The build currently passes and generates the optimized application in `dist/`.

Recommended manual test coverage:

1. Enter and edit information in every resume section.
2. Add and remove repeated entries.
3. Switch among all three templates.
4. Refresh the browser and confirm that the draft is restored.
5. Run the ATS check with and without a job description.
6. Change the theme, accent color, and preview font size.
7. Export a populated resume and verify the PDF content and A4 layout.
8. Test the interface at desktop and mobile viewport sizes.

## 13. Limitations

- Resume data is stored only in the current browser and is not synchronized across devices.
- Clearing browser storage removes the locally saved draft.
- ATS analysis uses client-side keyword and completeness heuristics; it does not guarantee ranking or hiring outcomes.
- Job-description matching is based on text keywords rather than an external ATS service or model.
- PDF export quality depends on browser rendering and embedded font availability.
- The application does not currently provide authentication, cloud storage, or collaborative editing.
- No automated unit or end-to-end test suite is included yet.

## 14. Future Improvements

- Add automated unit and end-to-end tests
- Add drag-and-drop section ordering
- Support importing resume data from JSON or LinkedIn
- Add DOCX export
- Provide additional templates and print layouts
- Add multilingual resume support
- Add cloud accounts and cross-device draft synchronization
- Improve ATS analysis with semantic skill matching
- Add PDF and browser-based accessibility checks
- Optimize bundle size and PDF generation performance

## 15. Developer Information

**Developer:** Kalluru Sneha  
**Email:** <snehakalluru91@gmail.com>  
**GitHub:** <https://github.com/snehakalluru>

## Sponsor Link

The application footer includes a visible **Built for Digital Heroes** button linking to <https://digitalheroesco.com>.

## License

This project is available for educational and portfolio use. Add a license file if redistribution or commercial use needs to be defined.

