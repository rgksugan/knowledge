---
name: "book-notes"
description: "Use when Sugan sends book page photos, quotes or thoughts, or asks to add notes or highlights for a book, to add them to his knowledge repo and publish them."
---

# Book notes

Add reading notes to the GitHub repo `rgksugan/knowledge`. The notes site is public and publishes from `master`.

Two rules matter most:

1. **Show the exact text and wait for a yes before adding anything**, images included. Never edit the note first and ask later.
2. **After the yes, commit and push straight to `master`.** Do not open a PR. That one yes covers adding, committing and pushing the text shown. GitHub may report that a pull request rule was bypassed; Sugan has chosen direct pushes for these notes, so mention it only if the push is refused.

## Where things are

- Book notes: `3-resources/books/<Book Title>.md`
- Author pages: `3-resources/authors/`
- Template: `.foam/templates/book.md`
- Images: `assets/images/`
- His copy on the Mac: `~/play/knowledge`

## Steps

### 1. Find the note

Use the local copy of the repo, or clone it if there is none. Fetch the latest `master` and look for the book. Read the current note so nothing is added twice. If there is no note, plan a new one from the template with the tags, author, title and sub-title filled in, and include it in the text shown for approval.

Run `git status -sb` in `~/play/knowledge` if you can reach it. He often keeps unfinished notes uncommitted. If the book he is asking about has uncommitted changes there, tell him and ask how to combine them before editing.

If he hasn't said which book the photos are from, look for the title in the page headers. Ask if it isn't clear.

### 2. Read the photos

- Take only what he marked: highlighter, underlines and pencil brackets. Do not copy unmarked text.
- Join text that continues onto the next page, and remove line-break hyphens and footnote numbers.
- Copy quotes exactly. If only part of a sentence is marked, start it with a capital letter and tell him about any word dropped.
- If the author is quoting someone else, add the name at the end: `- John Gourville`.
- Read his handwritten notes too. Tidy the English and keep his meaning.
- If something is cut off or unreadable, say so. Never guess the words.

### 3. Show the proposed text

Group it by section:

- **Highlights:** quotes in page order, each as a `> ` blockquote with a blank line between them, after the existing ones
- **Contents:** his own thoughts, frameworks, and terms with a short meaning
- **Abbreviations:** `* CLTV - Customer Lifetime Value`
- Other template sections only when he asks

Use the book's own names for its ideas. Say which explanations come from general knowledge and not from his pages. End with one question asking for a yes to add and publish.

### 4. Images, only if he asks

Draw an original, simple diagram; do not copy the book's figure. Send it to him and wait for a yes before it goes in the repo. Save it as a PNG in `assets/images/` and add it with the full URL, because `../../assets/` paths break on the site:

```html
<img style="display: block; margin-left: auto; margin-right: auto; width: 80%;" src="https://rgksugan.github.io/knowledge/assets/images/NAME.png" alt="DESCRIPTION" />
```

### 5. Commit and push

After the yes:

1. Fetch again and start from the latest `master`.
2. Make the edit with a small script that checks each insertion point appears exactly once. Leave the rest of the file as it is.
3. Check the diff has only the approved text.
4. Commit only this book's files, using the author name and email from the repo's recent commits. Message style: `docs: Add highlights to <Book Title>`.
5. Push to `master`. Never force push.
6. Check that the "Deploy Quartz site to GitHub Pages" run succeeded, then open the page at `https://rgksugan.github.io/knowledge/3-resources/books/<Book-Title>` (spaces become hyphens). Check that the new text and any image show, and give him the link.

If the push is refused, do not work around it. Tell him the exact reason and which access is missing. If you have no way to push, leave the commit ready and give him the command to run.

### 6. Sync his local copy

Skip this if you worked directly in `~/play/knowledge`. If you worked in another clone and can reach his Mac, bring the local copy up to date:

- Fetch, then run `git merge --ff-only origin/master`. If SSH is not available, fetch over HTTPS: `git fetch https://github.com/rgksugan/knowledge master:refs/remotes/origin/master`
- Compare checksums of his uncommitted files before and after. Never commit, stash or change them.
- If the fast-forward isn't possible, stop and tell him.

If you can't reach the Mac, say so in one line.

## Replying

Use short, simple sentences. When done, say what was added, whether it is live, and anything he needs to check.
