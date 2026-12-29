# Lode Data CAD PDF QA Automation Tool

100% browser-local QA tool for **Lode Data / HFC Design Map PDFs** (`L352` AMP, `L353` EOL, `L344` Power Supply, `TEXT` vector layers) vs **Lode Network Excel** (`active.xlsx` + `tap.xlsx`, or a single combined workbook).

- **Zero install · Zero Python · Zero JSON · Files never leave your browser**
- Generates an **issues-only 4-color annotated PDF** (`<PDF>_QA_ISSUES.pdf`) with leader lines, sticky notes, and a summary legend:
  - **BLUE** — AMP Signal & Naming errors
  - **YELLOW** — Voltage & Power Supply errors
  - **PINK** — `FM902T` / `FM902B` Internal Splice Code errors
  - **RED** — EOL Value errors
- Includes **Clear & Check New Node** button and downloadable CSV report.

## Use Online (GitHub Pages)
Open the live web app link in Chrome, Edge, Firefox, or Safari. Everything runs locally in your browser.

## Download Offline HTML
Grab `Lode_Data_QA_Tool_Shareable_HTML.zip` from this repo, unzip, and double-click `Lode_Data_QA_Tool.html` on any Windows, Mac, or Linux PC.
