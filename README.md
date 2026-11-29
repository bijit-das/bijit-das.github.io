# Personal website (bijit-das.github.io)

Personal academic website of Bijit Das: <https://bijit-das.github.io> (English) and <https://bijit-das.github.io/fr/> (French).

GitHub builds the site automatically from the files below. To change anything, open a file here on GitHub, click the **pencil icon** (Edit), make your change, and click **Commit changes**. The live site updates about a minute later. You can follow the build in the **Actions** tab: a green tick means it's live; a red cross means something is mistyped, and the previous version stays online until you fix it.

## Where things are

| To change… | Edit this file |
|---|---|
| English About text | `index.md` |
| French About text | `fr/index.md` |
| Papers (working papers, journal articles, other publications) | `_data/research.yml` |
| Op-eds, interviews, podcasts, videos | `_data/media.yml` |
| Courses | `_data/teaching.yml` |
| Email, profile links (icons), CV file name, Google verification | `_config.yml` |
| Photo | replace `photo.webp` (480×480) and `photo.jpg` (600×600, used for link previews) |
| CV | upload a new `cv.pdf` (same name, it overwrites the old one) |
| Menu words, headings and labels in both languages | `_data/i18n.yml` (rarely needed) |

## Writing text and links (Markdown)

- A link: `[Serge Paugam](https://www.serge-paugam.fr/)`
- Bold: `**text**`
- A new paragraph: leave one empty line between paragraphs.

## Adding a paper

In `_data/research.yml`, copy an existing block (from its `- title:` line down to the line before the next `- title:`), paste it under the right heading (`working_papers:`, `journal_articles:` or `other_publications:`), and change the text.

```yaml
  - title: "My new paper"
    meta: "With [Co-author](https://link). Revise and resubmit, Sociologie."
    meta_fr: "Avec [Co-author](https://link). En révision, Sociologie."
    buttons:
      PDF: https://link-to-the-pdf
      Slides: https://link-to-the-slides
    abstract: "The abstract, in English."
    abstract_fr: "Le résumé, en français."
    press: "[Le Monde](https://link), [The Conversation](https://link)."
```

Only `title` is required; leave out any line you don't need.

- **French versions are optional:** without `meta_fr`, `abstract_fr` or `press_fr`, the French page shows the English text.
- **Buttons:** any name works (`Data`, `Code`, `Replication files`…). Common names are translated automatically on the French page.
- **Placeholders:** `placeholder: true` shows the yellow "placeholder" label; delete that line once the entry is real.
- **Removing a paper:** delete its whole block.
- **Empty lists:** a heading with no entries disappears automatically, and a whole section (Research, Media) with no entries disappears from the page and the menu. An empty list is written `[]`, as in `interviews: []`. When you add the first entry, replace `[]` with the entry block (indented on the lines below, like the example in the file).

## Three rules for the .yml files

1. **Keep the spaces at the start of each line exactly as in the other blocks.** Spaces matter; tabs are not allowed.
2. **Put text in "double quotes"**, especially if it contains a colon `:` or starts with a special character.
3. Inside quoted text, write a double quote as `\"`, or use typographic quotes “ ” instead.

If the build fails (red cross in **Actions**), the message usually names the file and line. Undo the last change or check the spacing on that line.

---

Fonts: Source Serif 4 and Source Sans 3 (SIL Open Font License, see `fonts/`). Icons: Font Awesome Free (CC BY 4.0).
