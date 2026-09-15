🕵️ AutoDetect — Automated Code Plagiarism Checker
Interactive code similarity checker built with React + Vite

React Vite Tailwind CSS Framer Motion

📌 Project Overview
AutoDetect is a web app that compares two source code files and detects how much of their content overlaps.

The app transforms raw source files into a clear similarity report by analyzing:

📄 Line-by-line content overlap
📊 Overall similarity percentage
✅ Matched lines
🆕 Unique lines
🎨 Side-by-side highlighted comparison
🌗 Light/dark viewing mode
The app currently has 5 pages — Landing, Upload, Results, About, and Auth — with drag-and-drop upload, toast notifications, and an animated similarity meter.

🎯 Project Objectives
Detect copy-pasted or lightly reformatted source code.
Give a clear overall similarity score between two files.
Highlight exactly which lines matched and which didn't.
Support common code file types (.cpp, .java, .py, .js, .txt).
Provide a simple drag-and-drop upload experience.
Present results in an easy-to-read side-by-side view.
Offer a responsive UI with dark mode support.

🛠️ Tools & Technologies
Tool	Purpose
React 19	Component-based UI
Vite 8	Build tool & dev server
React Router v7	Client-side routing
Tailwind CSS v4	Styling
Framer Motion	Animations & transitions
Lucide React	Icons

🧠 How Detection Works
AutoDetect uses a line-based exact-match technique (not AST parsing or token fingerprinting like Moss/JPlag). The pipeline:

1. Split both files into lines.
2. Normalize each line — trim it and strip all internal whitespace, so `let x = 5;` and `let   x=5;` are treated as the same line.
3. Build a Set of normalized lines from File 2, then check each line of File 1 for membership (and vice versa) — an O(n + m) comparison.
4. Calculate similarity:
   ```
   similarity % = (max matched lines / max total valid lines) × 100
   ```
5. Render each line red (matched) or green (unique) in the side-by-side viewer, with the percentage animating up on load.

Catches ✅	Misses ❌
Exact copy-paste	Renamed variables/functions
Whitespace/formatting changes	Reordered statements or blocks
Reformatted/re-indented code	Logic that's equivalent but written differently

📈 Key Metrics Shown
Metric	Description
📊 Overall Similarity	Percentage overlap between the two files
✅ Matched Lines	Count of lines found in both files
🆕 Unmatched Lines	Count of lines unique to File 1
🚨 Risk Badge	"High Risk" flag shown above 70% similarity

🔍 Key Insights the Report Gives
1. Similarity Score
The results page reports an overall similarity percentage between the two uploaded files, color-coded green/yellow/red based on risk level.

2. Matched vs. Unique Lines
Each file is shown side-by-side with matched lines highlighted in red and unique lines in green, so overlap is easy to spot visually.

3. Risk Flagging
Any comparison scoring above 70% similarity is automatically flagged with a "High Risk" badge.

💡 Suggested Next Steps
Add tokenization so renamed variables still count as matches.
Use a proper LCS/diff algorithm to catch reordered code blocks.
Add n-gram/k-gram fingerprinting (Winnowing) for partial-match detection.
Support comparing more than 2 files at once.
Wire up the "Download Report" button to export results as PDF/CSV.
Connect the Auth pages to a real backend.

⚙️ App Features
📤 Drag-and-drop file upload with validation
🔔 Toast notifications for upload feedback
📊 Animated similarity meter
🖥️ Side-by-side code comparison viewer
🌗 Dark mode (persisted via localStorage)
🧭 Client-side routing across 5 pages
🔐 Login/Register UI (frontend only, no backend yet)

📄 App Pages
Page 1 — Landing Page
Introduces the app and its purpose.

Page 2 — Upload Page
Provides:

Drag-and-drop or browse-to-upload
File type validation (.cpp, .java, .py, .js, .txt)
Selected file list with remove option
"Compare Now" trigger (requires 2+ files)

Page 3 — Results Page
Provides:

Overall Similarity score
Matched / Unmatched line counts
Side-by-side highlighted code viewer
Risk badge for high-similarity results

Page 4 — About Page
Background information about the app.

Page 5 — Auth Page
Login and Register UI (not yet connected to a backend).

🔄 Project Workflow
```
Source Files (2)
      ↓
File Upload & Validation
      ↓
Text Extraction
      ↓
Line Splitting
      ↓
Whitespace Normalization
      ↓
Set-based Line Matching
      ↓
Similarity Score Calculation
      ↓
Side-by-side Rendering
      ↓
Risk Flagging
      ↓
Results Report
```

🚀 Getting Started

Prerequisites
- Node.js (v18+ recommended)
- npm

Installation
```bash
git clone https://github.com/ARUNTHAKURbignner/Automated-code-plagerism-detecter.git
cd Automated-code-plagerism-detecter
npm install
```

Run in development
```bash
npm run dev
```

Build for production
```bash
npm run build
npm run preview
```

Lint
```bash
npm run lint
```

## 👨‍💻 Author

### Arun Kumar Singh

**Aspiring Data Analyst | React & Web App Enthusiast**

I enjoy transforming data into meaningful insights and building interactive web applications to bring those insights to life.

**Technical Skills**

- SQL
- Python
- Excel
- Power BI
- Power Query
- DAX
- JavaScript / React
- HTML / CSS / Tailwind CSS
- Vite

**Project:** AutoDetect — Automated Code Plagiarism Checker

🔗 [GitHub Profile](https://github.com/ARUNTHAKURbignner)
