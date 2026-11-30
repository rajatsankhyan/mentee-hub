# Mentee Hub

A private dashboard for an LPU faculty mentor to track placement and fresher mentees:
attendance, classes attended, CGPA, 10th/12th marks, fee balance, placement status and contacts,
plus one-by-one WhatsApp Web and email messaging from templates.

## Privacy
This repository contains **code only**. Student data is never committed or uploaded.
It is read from UMS/ERP inside your own logged-in browser and stored in that browser's `localStorage`.
Use *Data & settings → Export backup* to move it to another computer.

## How sync works
1. Open the site and drag the **⟳ Mentee Sync** button to your bookmarks bar.
2. On **UMS → Student Counselling**, click the bookmark. This loads the mentee list (13 freshers and 38 appointment-based mentees).
3. On **ERP → Student Academic Details**, click the bookmark again. For each mentee it reads Profile, Attendance, Result and Placement and sends the data live to the Mentee Hub tab (about 10 s per student).

The bookmark only talks to `ums.lpu.in`, `erp.lpu.in` and this site (via `postMessage`). No password is stored.

## Files
- `index.html`: the whole app (no build step, no dependencies)
- `sync.js`: source of the bookmarklet (the site turns it into the bookmark link)
