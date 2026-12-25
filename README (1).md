# Company Story: Tarangini Packaging Private Limited

A one-page site that turns a made-up company's filings into a story a business owner can read in a minute.

**Live page:** https://shubhamshubham66.github.io/company-story-filesure/

## What it shows
- Year-by-year timeline of filings (founding, funding, loan, director changes, accounts)
- Revenue and profit charts, on one unit (lakhs)
- A "Data checks" section that lists every problem found in the data and how it was handled
- Works on phone and laptop, with light and dark mode
- Upload your own filings JSON, with clear messages for empty, wrong or very large files

## Problems found in the data
- Accounts filed in mixed units (rupees, lakhs, crores): converted to lakhs
- FY 2023-24 looks 100 times too small: treated as a unit slip, marked "corrected" (needs checking against the original)
- Duplicate filing S1081, and two date formats
- FY 2021-22 has revised accounts: revised numbers used
- Loan repaid before it was registered: shown with a "date needs checking" tag
- No accounts for FY 2020-21: shown as a gap, not guessed
- Annual returns missing for several years
- Filings listed out of date order: sorted by date

## Run it
Open `index.html` in a browser. No build step, no dependencies.

## AI chats
All AI conversations used for this project are in the `ai-chats` folder (Markdown).
