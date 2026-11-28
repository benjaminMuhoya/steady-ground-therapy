# Steady Ground Therapy

[Visit the live Steady Ground Therapy website](https://benjaminmuhoya.github.io/steady-ground-therapy/)

A standalone, build-free website for Roseann Wangechi Muhoya. It uses HTML and CSS and has no package dependencies.

## Local preview

From this directory, run the following with Python 3 installed.

```sh
python3 -m http.server 4173 --bind 127.0.0.1 --directory dist
```

Open [the local site](http://127.0.0.1:4173/). Press `Ctrl+C` in the terminal to stop the server. The files in `dist/` are the site and can be served directly. There is no build step.

## Deployment

GitHub Actions publishes `dist/` to GitHub Pages on pushes to `main`. The workflow also supports a manual run from the repository’s Actions tab.

## Editing content

- `dist/index.html` contains the introduction, audiences, and services.
- `dist/about/index.html` contains Roseann’s biography. Add her approved portrait and public CV link here when available.
- `dist/contact/index.html` contains the contact message and a hidden reviews section. Replace the message with approved contact details. Add approved testimonials to the reviews section and remove its `hidden` attribute once it has content.
- `dist/assets/site.css` contains the shared styles and color palette.
- The site bundles Bricolage Grotesque Regular in `dist/assets/`. The font’s SIL Open Font License is included alongside it.

## Before publishing

- Have Roseann approve the biography, preferred professional title, service descriptions, and where she can see clients.
- Use her CV to confirm the details of her experience at Mathare Hospital, training at Kenya Medical Training College (KMTC), and the exact name of her advanced mental health qualification and institution.
- Confirm how Roseann supports people experiencing psychosis or living with schizophrenia and when she refers them to specialist care before adding either topic to the site.
- Confirm the specific sign language Roseann uses and how people can request sign-language access.
- Confirm contact details, availability, and how to request a consultation or school visit. Obtain permission before publishing any testimonials.
