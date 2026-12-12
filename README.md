# BriefReady

BriefReady turns a raw client project request into a structured, editable draft brief without inventing missing details. Built for the **TryHackingMe Hackathon (Round 2 — The Build)** by **Adrian Josh** (Solo).

## Live Demo & Repository
* **Live Demo:** https://adrianjosh1309-gif.github.io/BriefReady/
* **Source Code:** https://github.com/adrianjosh1309-gif/BriefReady

## Problem & Solution
Freelancers, independent builders, and small project leads frequently receive incomplete client messages via chat or email that leave out page counts, concrete features, content ownership, timelines, or acceptance criteria. Guessing these details leads to scope creep and rework, while generic AI tools often invent assumptions instead of highlighting unknowns.

BriefReady keeps the original message visible alongside a structured audit so facts, ambiguities, and missing decisions stay clear before work begins.

## Key Features
* **Split-Pane Workspace:** Displays the original client request beside the review output for direct comparison.
* **Evidence-Backed Classification:** Categorizes project details as **Confirmed**, **Unclear**, or **Missing**, citing exact phrases from the request when present.
* **Vague Term & Unsettled Decision Flags:** Highlights ambiguous words (such as *"modern"*, *"quickly"*, *"ASAP"*, or *"soon"*) and surfaces open decisions around scope, assets, hosting, budget, and sign-off.
* **Editable Draft Brief & Checklist:** Populates confirmed details and uses `"To be confirmed"` placeholders for unresolved items, with inline editing and one-click copy.
* **Prioritized Client Questions:** Generates ranked follow-up questions ready to copy and send to the client.

## Architecture & Tech Stack
* **Frontend:** Single-file HTML5, CSS3, and vanilla JavaScript (`index.html`) with zero external runtime dependencies or backend servers.
* **Extraction & Grounding Logic:** Deterministic rule-based matching and exact-sentence/substring citation lookup against the pasted request, paired with `"To be confirmed"` fallbacks to avoid fabricated details.
* **Hosting:** Static deployment on GitHub Pages.

## Running Locally or on GitHub Pages
1. Open `index.html` directly in any modern web browser, or serve the repository folder with any static web server.
2. On GitHub Pages, host from the `main` branch (`/ (root)`) to serve `index.html` publicly.
