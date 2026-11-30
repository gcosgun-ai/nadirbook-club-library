# Nadirbook Club Library

A Kindle library as a 3D reading room: 1,832 books on walnut bookcases, shelved by genre.

**Open it:** https://gcosgun-ai.github.io/nadirbook-club-library/

- **Reading Desk** — Immediate TBR and Read
- **Classics Room** — a glass-fronted cabinet
- **The Stacks** — one bookcase per genre

Click a book to pull it off the shelf and see its catalogue card. Search finds any title or author (Turkish letters and accents are ignored).

## Files

- `index.html` — the library itself
- `books.json` — the book list: one `[title, author, genre number, language, shelf]` row per book, where shelf is `"t"` (Immediate TBR), `"r"` (Read) or empty
- `admin.html` — the **Librarian's Desk**: sign in with a GitHub token to add books or move them to Read / Immediate TBR. Saving commits `books.json`, and the site updates about a minute later.
