# Student Result Management System (Microsoft Excel)

A structured Excel workbook to manage and evaluate student academic performance.

## What’s included

- **Student Marks** — Per-student marks across subjects with Total, Average, Percentage, and nested **IF** grade logic.
- **Grade Report** — PASS/FAIL and class-level summaries.
- **Subject Analysis** — **AVERAGE** / **MAX** / **MIN** per subject and a bar chart.
- **Student Card** — **VLOOKUP** by Student ID with **data validation** for quick lookup.

## Files

| File | Purpose |
|------|---------|
| `Student_Result_Management.xlsx` | Main workbook (open in Excel or Google Sheets) |

## Run locally

1. Download or clone this repository.
2. Open `Student_Result_Management.xlsx` in **Microsoft Excel** or **Google Sheets** (upload the file). Formulas recalculate automatically when you edit data.

## Live preview on GitHub (browser)

After you push this repo to **GitHub** and turn on **GitHub Pages** (see below), open your Pages URL. The site loads the workbook in **Excel for the web** (view/edit in browser) via Microsoft’s viewer.

**Requirements:** Public repository (or the raw file URL must be reachable by Microsoft’s servers).

### Enable GitHub Pages

1. On GitHub: **Settings → Pages**.
2. **Build and deployment**: Source = **Deploy from a branch**.
3. Branch = **main** (or **master**), folder = **/ (root)** → Save.
4. Wait a minute, then open the URL shown (e.g. `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`).

If your default branch is not `main`, edit the `branch` value in `index.html` (see comment at top of the script) or rename the branch on GitHub to match.

## Push this project to a new GitHub repository

```bash
cd path/to/Student_Result_Management
git init
git add .
git commit -m "Add Student Result Management System Excel workbook"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

Use a [Personal Access Token](https://github.com/settings/tokens) as the password when Git prompts you (GitHub no longer accepts account passwords for HTTPS Git).

## License

Use and modify for personal or portfolio use.
