# MyStory

Tell your life story, one question at a time. By voice or typing, in chapters, year by year, or through general "Lifeline" questions. Makes a PDF book to share with family.

**Open it:** https://jonotrewin.github.io/MyStory/

In English and Spanish. The first screen asks which. To share a link that opens in one language, add `#es` or `#en` to the address.

## Privacy

Stories and recordings stay in the browser on the person's own device. There is no account and no server. Two features can use the internet:

- Dictation uses the browser's own speech service, which may process speech online.
- "Tidy up my words" sends that answer to Google only if someone switches on Gemini online in Settings and adds their own key.

## Files

- `index.html`: the whole app
- `manifest.webmanifest`, `icon-*.png`: home screen install
- `sw.js`: offline use
- `fonts/`: Albert Sans

There is no build step. Edit, commit to `main`, and GitHub Pages updates the site.

## Credits

Question structure adapted from Dan P. McAdams' Life Story Interview (Northwestern University), in our own wording. PDF: jsPDF. Fonts: Albert Sans, Source Serif 4. English spelling list: SCOWL, via `wordlist-english`. Spanish spelling: the LibreOffice dictionary by Santiago Bosio and contributors (used under MPL-1.1), checked with `nspell`. Licences are in `licences/`.
