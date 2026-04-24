# synaura-legal

Static legal pages for the Synaura iOS app — served via GitHub Pages.

- `/privacy.html` — Privacy Policy
- `/terms.html` — Terms of Use (EULA)

Source of truth: the canonical markdown lives in the main Synaura
repository under `legal/PRIVACY.md` and `legal/TERMS.md`. HTML is
generated with:

```
pandoc legal/PRIVACY.md -t html5 --standalone --metadata title="Privacy Policy — Synaura" --css style.css -B _header.html -A _footer.html -o privacy.html
pandoc legal/TERMS.md -t html5 --standalone --metadata title="Terms of Use — Synaura" --css style.css -B _header.html -A _footer.html -o terms.html
```

Contact: hello@synaura.app
