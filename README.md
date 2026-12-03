# Leading-Luxury-Real-Estate-Summit
International Summit to bring together guest, investors, brokers, and sponsors that have an affiliation with real estate, luxury, and hospitality in a cultural immersive experience.

Leading Luxury Real Estate Summit — Digital Summit Guide

LJF Consulting presents the Leading Luxury Real Estate Summit February 1–5, 2027 · A’ila Resort, Saint Lucia · By invitation only

A mobile-first digital concierge for Summit guests: the programme, speakers, resort information, destination experiences, guest logistics, and a personal itinerary builder.

Live site: https://ljfconsulting.github.io/Leading-Luxury-Real-Estate-Summit/

What guests can do
Explore the programme. The daily schedule for February 1–7, shown in Saint Lucia local time (AST, UTC−4).
Build a personal itinerary. Guests add or remove sessions and experiences, see them grouped by day, and share them by text, email or copy-and-paste, or download them as a text file.
No account needed. Itineraries are saved on the guest's own device and browser. There is no login, no database and no personal data collection.
Meet the speakers and team. Profiles for the host, speakers and the Summit team.
Plan their stay. Resort and stay information, the Discover Saint Lucia page, transportation and arrival details, dress codes, FAQs and a packing checklist.

Adding an activity to a personal itinerary does not constitute a reservation or confirmed booking. The programme is subject to change.

Project structure

The guide is a lightweight front-end site with no backend. If this repository contains the folder version:

index.html                  Page shell
core/
  guide.js                  Reusable guide engine (no event-specific content)
  guide.css                 Reusable layout and components
clients/ljf/
  summit-2027.js            Event content: programme, speakers, team, experiences, contacts
  theme.css                 LJF brand colours and typography
  img/                      Photography and headshots

If this repository contains a single index.html, all styles, content and images are built into that one file.

Updating content

All event content lives in clients/ljf/summit-2027.js. You can edit it without changing the engine.

Programme: edit the activities list. Each item has a day, start and end time, title, description, location and category.
Speakers and team: edit speakers and team. Add photos to clients/ljf/img/ and reference them by file name.
Photography: update images with new file paths.
Videos: add YouTube or Vimeo embed links under videos.
Partners: add approved partners to partners. Only list partners and guest benefits that LJF Consulting and the partner have approved.

Commit the change and the live site updates within a few minutes.

Publishing with GitHub Pages
Make sure index.html is at the top level of the repository.
Go to Settings → Pages.
Under Build and deployment, choose Deploy from a branch, then select main and / (root).
Save. The site appears at the live link above after a minute or two.
Optional custom domain

To serve the guide from an LJF address such as summit.ljfconsulting.com:

Under Settings → Pages → Custom domain, enter the domain and save.
With the domain provider, add a CNAME record pointing summit to ljfconsulting.github.io.
Once the domain is verified, turn on Enforce HTTPS.
Privacy
No guest accounts, logins or personal information are collected.
Itineraries and packing checklists are stored only in the guest's own browser.
The site sends no analytics data. The code includes placeholder event hooks so privacy-conscious analytics can be added later, with guest consent.
Credits

Digital Guest Experience by Softer Strategies LLC Briana Thrift, MPH · Founder & CEO · briana@softerstrategies.com

Content, programme and branding © LJF Consulting. All rights reserved.
