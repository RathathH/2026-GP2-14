# DIR'A (درع) — Graduation Project 2

DIR'A is a web platform that helps parents and players judge how safe an online game's community is. It collects player comments about games (from YouTube and from users of the platform), classifies them with a multi-label toxicity model, and turns the results into a risk score for each game. High-risk games are passed on to a government authority for follow-up.

This repository holds the GP2 work: the full implementation of the platform, building on the data and model prepared in GP1.

## Repository structure

| Folder / file | Contents |
|---|---|
| `Data_Cleaning/` | Scripts and notebooks used to clean the collected comments |
| `Dir'a Platform Implementation/` | Full source code of the DIR'A website and its AI service |
| `Documents/` | Project report, presentations and other deliverables |
| `Labeled_Data/` | Labeled comment datasets used to train and test the model |
| `Model_Training/` | Training notebooks and the trained model details |
| `YouTube_updates/` | Progress update videos and links |
| `AUTHORS.md` | Project team |

## User types

- **Parent / player** – browse games, see risk scores, track games, write reports and comments.
- **Admin** – manage games, users, complaints, suggestions and announcements, and run the analysis.
- **Government authority employee** – reviews high-risk games and complaints and takes action.

## Tech stack

- **Website:** HTML, CSS, JavaScript (English and Arabic, with a language switch)
- **Backend:** PHP 8.3 on Apache, MySQL
- **AI service:** Python, Flask, Hugging Face Transformers (multi-label toxicity model)
- **Hosting:** website on Railway, model on Hugging Face Spaces

## Running the platform

See [`Dir'a Platform Implementation/README.md`](Dir'a%20Platform%20Implementation/README.md).
