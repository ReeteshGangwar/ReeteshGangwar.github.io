# Website Updates

This is the only document you need for routine content updates.

**To publish an update:** copy an example below to the **Active updates** section,
change its opening fence from `example` to `update`, fill in the details, then
click **Commit changes** in GitHub. Once GitHub Pages is connected, a successful
build places the information on the right page and publishes it automatically.

Keep active entries here: they are your saved records. Edit an existing block to
correct it; do not repeatedly add the same item. Examples do not appear online.
Your existing website content is preserved separately; updates are applied to it.

## Active updates

<!-- Paste your completed update blocks below this line. -->
```update
Type: Talk
ID: icpp-2026-invited-talk
Title: Optical Diagnostics for Energy-Efficient Nonthermal Atmospheric-Pressure Plasma Reactors for Various Applications
Date: 2026-12-06
EndDate: 2026-12-11
Event:  22nd International Congress on Plasma Physics (ICPP 2026), organised by TIFR Hyderabad & IIT Delhi, Hyderabad, India, 6–11 December 2026.
Kind: Invited talk
```

```update
Type: Talk
ID: fdp-oes-ml-2026-12-10
Title: Optical Emission Spectroscopy: From Physics-Based Diagnostics to Machine Learning
Date: 2026-12-10
Event: Department of Physics, KL University, Andhra Pradesh, India (with KL Academic Staff College and MRSI, Mumbai)
Kind: FDP lecture
```

```update
Type: Talk
ID: cofha-2026-invited-talk
Title: Time-resolved and integrated optical diagnostics for developing efficient nonthermal atmospheric-pressure plasma reactors for agriculture and food-processing applications
Date: 2026-12-15
Event:  3rd International Workshop on Cold Plasma & Pulsed Power Technologies for Food, Health & Agriculture (COFHA-2026), NECTAR, Shillong, Meghalaya, India, 14–15 December 2026.
Kind: Invited talk
```

```update
Type: Page
ID: home-lab-showcase-video
Page: index
Find: <section class="conference-feature" aria-labelledby="plasma-2025-title">
Replace: <section class="conference-feature" aria-labelledby="lab-video-title"><p class="eyebrow">FROM THE LAB</p><h2 id="lab-video-title">Plasma Processing Lab: from optical diagnostics to field-ready systems</h2><video controls muted playsinline preload="none" poster="assets/media/lab-showcase-poster.webp" width="1280" height="720" style="width:100%;height:auto;display:block;border-radius:6px;background:#0e1c30"><source src="assets/media/lab-showcase.mp4" type="video/mp4">Your browser cannot play this video. <a href="assets/media/lab-showcase.mp4">Download the video</a>.</video><p style="margin:12px 0 0">Plasma sources, food-safety reactors and plasma-activated water for agriculture · 1 min 45 s</p></section>
  <section class="conference-feature" aria-labelledby="plasma-2025-title">
```
```update
Type: Publication
ID: falling-film-plasma-uv-2026
Title: Synergistic falling film nonthermal plasma and UV-photon hybrid system: An advanced and energy-efficient approach for rapid dye degradation
Authors: T. Pushparaj Gandhi, S. Pal, S. Maniteja, R. K. Gangwar and S. M. Maliyekkal
Journal: Separation and Purification Technology
Year: 2026
DOI: 10.1016/j.seppur.2026.140781
Category: Journal
Announce: Yes
Date: 2026-11-06
Details: Our new paper on a falling-film nonthermal plasma and UV-photon hybrid system for rapid dye degradation has been published in Separation and Purification Technology.
```

```update
Type: News
ID: psst-editorial-board-announcement-2026
Title: Editorial Board appointment at Plasma Sources Science and Technology
Date: 2026-11-06
Details: Appointed Editorial Board Member of Plasma Sources Science and Technology (IOP Publishing), effective October 2026.
URL: https://publishingsupport.iopscience.iop.org/journals/plasma-sources-science-and-technology/editorial-board/
```

```update
Type: Service
ID: psst-editorial-board-2026
Title: Editorial Board Member, Plasma Sources Science and Technology
Period: 10/2026 – present
Details: IOP Publishing
Section: Service to the Scientific Community
URL: https://publishingsupport.iopscience.iop.org/journals/plasma-sources-science-and-technology/editorial-board/
Announce: No
```
```update
Type: Talk
Title: Quantum Gates, Quantum Circuits and Circuit Model
Date: 2026-11-24
Event: AICTE ATAL Faculty Development Programme “Practical Quantum Computing with Qiskit: From Fundamentals to Real Quantum Circuit Execution”, Siddharth Institute of Engineering & Technology (Autonomous), Puttur (Session 3)
Kind: FDP lecture
```

```update
Type: Talk
Title: Installing Python, Qiskit, IBM Quantum Platform and Development Environment (Hands-on)
Date: 2026-11-24
Event: AICTE ATAL Faculty Development Programme “Practical Quantum Computing with Qiskit: From Fundamentals to Real Quantum Circuit Execution”, Siddharth Institute of Engineering & Technology (Autonomous), Puttur (Session 4)
Kind: FDP lecture
```

```update
Type: Page
ID: scholar-link-home
Page: index
Find: https://scholar.google.co.in/citations?user=r6HvPAsAAAAJ&hl=en
Replace: https://scholar.google.com/citations?user=N4mJDmMAAAAJ&hl=en
```

```update
Type: Page
ID: scholar-link-contact
Page: contact
Find: https://scholar.google.co.in/citations?user=r6HvPAsAAAAJ&hl=en
Replace: https://scholar.google.com/citations?user=N4mJDmMAAAAJ&hl=en
```

```update
Type: Page
ID: scholar-link-publications-top
Page: publications
Find: [Google Scholar](https://scholar.google.co.in/citations?user=r6HvPAsAAAAJ&hl=en)
Replace: [Google Scholar](https://scholar.google.com/citations?user=N4mJDmMAAAAJ&hl=en)
```

```update
Type: Page
ID: scholar-link-publications-bottom
Page: publications
Find: [**Google Scholar profile**](https://scholar.google.co.in/citations?user=r6HvPAsAAAAJ&hl=en)
Replace: [**Google Scholar profile**](https://scholar.google.com/citations?user=N4mJDmMAAAAJ&hl=en)
```

## Examples — copy only the one you need


### News (homepage and full news archive)

```example
Type: News
Title: Your announcement title
Date: 2026-10-18
Details: Write your announcement here in normal sentences.
URL: https://example.com
```

The homepage shows the five newest entries added to this feed. The News page
keeps the full feed. Add newer announcements above older active blocks.

### Publication (Publications page, correct year)

```example
Type: Publication
Title: Full paper title
Authors: First Author, Second Author, and R. K. Gangwar
Journal: Full journal title
Year: 2026
DOI: 10.1234/example
Category: Journal
Announce: Yes
Date: 2026-10-18
Details: A brief description for the news announcement.
```

Category: `Journal`, `Preprint`, `Chapter`, or `Patent`.
Use `URL: https://...` instead of DOI when appropriate. DOI and URL are optional.
Use `Announce: No` to update Publications and the CV without News; Date is then optional.
For patents, Journal can identify the patent office or disclosure record.

### Student or researcher (Group page)

```example
Type: Student
Name: Full name
Programme: PhD
Status: Current
Topic: Research topic in one sentence
Year: 2026
Photo: assets/media/filename.webp
```

Programme: `PhD`, `Postdoc`, `MS`, `MSc`, `MTech`, or `Project`.
Status: `Current` or `Alumni`. For a PhD graduate, change Status to Alumni,
add `EndYear: 2026` and optionally `Position: Current appointment`.
An existing doctoral student's entry is replaced rather than duplicated.
Photo is optional; upload the photo first and give its local assets/ path.
When revising an existing student, include their photo path to keep the image.
For legacy master's names in a shared list, use the Page example instead.

### Talk (Talks & Outreach, correct year)

```example
Type: Talk
Title: Full presentation title
Date: 2026-10-18
EndDate: 2026-10-20
Event: Conference or host institution and location
Kind: Invited talk
```

EndDate is optional. Kind may be `Invited talk`, `Keynote`, `FDP lecture`,
`Training`, `Popular talk`, or `Tutorial`. Dates can also be written as
`18 October 2026`. Use the event dates if the exact presentation date is unknown.

### Project (Projects page)

```example
Type: Project
Title: Project title
Agency: Funding agency or company
Role: PI
Year: 2026
EndYear: 2029
Status: Ongoing
Kind: Sponsored
Funding: INR 25 lakh
Details: Optional short description
```

Role: PI or Co-PI. Kind: Sponsored or Consultancy.
Funding, EndYear and Details are optional.

### Course (Teaching page)

```example
Type: Teaching
Code: PH605L
Title: Basics and Applications of Plasma Physics
Level: Postgraduate
Semesters: Jul–Dec 2026, Jul–Dec 2025
```

Level: Undergraduate or Postgraduate. Using the same course code replaces its
entry, so retain all semesters you want shown.

### Award (About page)

```example
Type: Award
Title: Name of award or honour
Year: 2026
Details: Awarding organization and relevant context
```

### Biography or homepage introduction

```example
Type: Profile
Field: research-introduction
Text: Write the complete replacement research introduction here.
```

Field: `research-introduction` for Home, or `biography` for About.
This replaces that paragraph; it does not append another one.

### Appointment or professional service (Service page and CV)

```example
Type: Service
Title: Editorial Board Member, Plasma Sources Science and Technology
Period: October 2026–present
Details: IOP Publishing
Section: Service to the Scientific Community
Announce: Yes
Date: 2026-11-07
```

Use a stable, specific Title. Section can also be
`Administrative Responsibilities at IIT Tirupati` or `Conference organization`.
URL is optional. Announce: Yes requires Date.

### Any other wording on a page

```example
Type: Page
Page: research
Find: Exact existing sentence copied from that page's source.
Replace: The replacement sentence you want.
```

Page names: index, about, research, publications, projects, group, teaching,
service, talks, news, contact, cv. Find must match exactly once.
For a substantial redesign, ask for a layout change rather than using this form.

## Important details

- An `update` block is active. An `example` block is not active.
- Type and field names are case-insensitive. Use one `Field: value` per line.
- A long Details or Text value can continue on the next line if indented.
- Student names, paper titles and course codes identify existing entries. Keep
  them consistent when revising an item. Use the Page example to correct a title.
- Optional `ID: my-stable-id` lets a later complete block supersede another
  active block with the same ID and Type.
- `Announce: Yes` plus a Date creates a matching homepage/news announcement for
  Publication, Student, Talk, Project, Award or Service updates. The news links to its page.
- Required fields, dates, photo paths and link formats are checked. Invalid
  updates stop the build; the previous successful live site stays available.
- Saving a file only on your Mac does not upload it. Commit the update on GitHub,
  or push your local changes. The live workflow begins only after GitHub setup.
- Publication, Student, Talk, Project, Teaching, Award and Service records update
  both their website page and the downloadable PDF CV. Announce controls News only.
- News, Profile and Page updates affect the website only. Use Service for
  appointments that should also update the CV.
- The website CV uses the newer brief v2 layout in `_content/cv-v2/` and applies active
  records. Keep active blocks to retain their changes.
- The detailed v1 CV remains a separate local personal document.
- Project changes hide the old manually calculated aggregate funding totals;
  individual project amounts remain available.
- CV compilation errors stop publication, preserving the last successful site.
