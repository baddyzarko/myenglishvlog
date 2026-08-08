# My English Vlog — Steward Pérez

Field log for **English Communicative Competence VII** at Universidad Pontificia Bolivariana.
Professor: Blanca Ivonne Montes De Oca Ospina.

**Live site → https://baddyzarko.github.io/myenglishvlog/**

## What's here

**Vlog Entry #1 — Beyond Human Language.** Discourse analysis presented as a semiotic system:
what its "grammar" is, why it counts as a language, and what it reveals that the words alone don't.

The entry is laid out to follow the three submission components in the assignment brief:

| Component | On the page | Brief requirement |
|---|---|---|
| 1 — The Introduction | `#introduction` | 500 words, thesis statement, 3 academic sources |
| 1b — The Peer Perspective | `#peers` | Comparative analysis of at least two peer languages |
| 2 — The Podcast | `#podcast` | Conversational oral defence, 12–15 min |
| 3 — Visual Support | `#visual` | Infographic embedded in the post, not linked |

Plus **About me**, two applied **class topics** (Nike / Michael Jordan and Napoleon Bonaparte),
and an APA 7 **reference list**.

## Structure

```
index.html      the whole site — markup, styles and scripts in one file
gengar.jpg      hero background
anami.jpg       profile portrait
jordanph.jpg    Michael Jordan, 1992 NBA Finals
napoleon.jpg    David, Napoleon Crossing the Alps (1801), public domain
cyber.jpg       illustration used in the About section
nike.mp4        Air Jordan advertising reel
docs/           the assignment brief and rubric
```

## Still to add

- `podcast.mp3` in the repository root — the player at `#podcast` goes live as soon as the file
  is there, and shows a neutral placeholder until then.
- The two classmate names in the **Peer Perspective** cards (`#peers`), and their topics if they
  presented something other than food and coding.

## Running it locally

It's a single static page, so opening `index.html` in a browser is enough. To serve it over HTTP:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.
