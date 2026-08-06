# DSA Vault — Setup Guide

## How to open this vault
1. Download and install Obsidian (free): https://obsidian.md
2. Unzip this folder somewhere on your computer
3. Open Obsidian → "Open folder as vault" → select this unzipped `DSA-Vault` folder
4. Start at `00-Dashboard/Dashboard.md`

## Folder structure
- **00-Dashboard** — your home base, quick links, progress tracker
- **01-Algorithms** — 10 pattern notes: Arrays, Strings, Hashing, Two Pointers, Sliding Window, Trees, Graphs, Dynamic Programming, Greedy, Backtracking
- **02-Problems** — 80 problem notes (8 per pattern, mixed Easy/Medium/Hard), plus `Problem-Index.md` listing them all by topic
- **03-Flashcards** — active recall Q&A cards
- **04-Claude-Workflows** — copy-paste prompts to use with Claude (not automatic — see the README inside)
- **05-Data-Structures** — a Data Structures overview (arrays, linked lists, stacks, heaps, graphs, tries, etc.) and a full guide on how to calculate time/space complexity yourself
- **Templates** — blank templates for new algorithm/problem/flashcard notes

## Adding new notes
Copy the relevant file from `Templates/`, rename it, fill it in, and place it in the matching folder (e.g., a new problem note goes in `02-Problems/`).

## Sharing with your study group
This is a folder of plain text files — there's no built-in "invite" system in Obsidian. To share:
1. Zip this whole folder after adding your content
2. Send the zip file to your group (email, Drive, WhatsApp, etc.)
3. Each person unzips it and opens it as their own Obsidian vault

For live collaboration (everyone editing together), consider putting this folder in a GitHub repo or a shared Google Drive/Dropbox folder synced to everyone's computers instead of a one-time zip.

## Using Claude with this vault
Obsidian can't call Claude automatically. The "Claude Review," "Claude Explain," etc. sections in each note are just reminders to manually copy content into a Claude chat, use one of the prompts in `04-Claude-Workflows/README.md`, and paste the response back in.
