---
name: book-summary
description: >
  Writes a book summary page for the blog's Book Summaries section. Use when the
  user asks to summarise a book, or to expand or fix an existing book summary.
---

# Book Summary

The summary must **teach** the book. Someone who never opens the book should be able to explain
each main idea to a friend, say why the author believes it, and put it to use.

## 1. Research

Work from the user's own copy, notes or highlights if they have any. Otherwise use the author's
site, interviews, and at least three detailed sets of chapter notes.

Collect, for every main idea in the book:

- the claim, in one sentence
- the reasoning or evidence the author gives for it
- a story, example or worked number from the book that shows it
- what the author tells the reader to do about it

Also collect the strongest criticisms, from reviewers who engaged with the argument.

Trace each name, number and quotation to a source. Two sources that agree are enough for a fact; a
direct quotation needs its exact wording in a source. Where sources conflict or only one weak source
has a detail, leave the detail out. Recompute any arithmetic.

Done when every chapter or rule in the book is accounted for, either with the four items above or
with a decision to merge or drop it.

## 2. Write

Save to `content/page/booksummaries/<title-in-kebab-case>.md`. The list page picks it up by itself.
Copy the front matter from a neighbouring summary, with `draft: true` until the user has reviewed it.

Use this order:

1. **Title, author, and buy link.** The link goes in the `notice` shortcode the other summaries use.
   Only the user can create the `amzn.to` affiliate link: ask for it, and leave the notice out until
   it arrives.
2. **Core Thesis.** The argument in one or two paragraphs, including what the author is arguing against.
3. **The ideas.** One section each, in the order that makes the argument easiest to follow, which may
   differ from the chapter order. Merge chapters that make the same point.
4. **Putting It Into Practice.** Steps a reader could start this week, drawn from the book.
5. **Where to Be Careful.** Fair criticisms, who the advice suits least, and what the author concedes.
   Say whose criticism each one is.
6. **The Central Message.** What to remember if everything else fades, in a short paragraph.

### Depth

Each idea section carries the claim, the why, a concrete example, and the action. A section that only
names an idea is a table of contents entry: develop it or merge it. Explain the book's own terms the
first time they appear, and show a formula with numbers in it.

Most books need 1,500 to 2,500 words. Give the ideas the book is known for the most room, and
minor ones a paragraph. A book with few ideas gets a shorter page.

### Voice

- Write in paragraphs. Use a list for steps or parallel items, and a table for a real comparison.
- Use your own words, with at most a few short quotations.
- Attribute opinions: "Perkins argues", "Clear recommends". The reader should always be able to tell
  the author's view from a critic's.
- Paul is the page's author, so "I" means Paul. Use it only for reactions he has given you.

## 3. Check

- Cover each section's body and read its heading. Could a reader explain that idea after reading the
  body once, with the reason and an example? If not, add what is missing.
- Check every number, name and quotation in the page against the research.
- Build with `hugo -D -d <scratch directory>` and confirm the page and its tables render.

Tell the user which sources you worked from, whether you had the book's text, and anything you left
out because it could not be confirmed.
