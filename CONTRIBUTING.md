# Contributing to the Resource List

This guide explains how to add books and online resources to the community learning page. No coding experience required — you only need to edit one section of one file.

---

## Table of Contents

1. [Editing the file on GitHub](#1-editing-the-file-on-github)
2. [Finding the resources section](#2-finding-the-resources-section)
3. [Understanding the fields](#3-understanding-the-fields)
4. [Finding an ISBN](#4-finding-an-isbn)
5. [Adding a book](#5-adding-a-book)
6. [Adding an online resource](#6-adding-an-online-resource)
7. [How cover images work](#7-how-cover-images-work)
8. [What counts as free](#8-what-counts-as-free)
9. [Common mistakes](#9-common-mistakes)

---

## 1. Editing the file on GitHub

You don't need to download anything. You can edit the file directly in your browser.

1. Go to the repository on GitHub
2. Click on `index.html` to open it
3. Click the pencil icon (Edit this file) in the top right
4. Make your changes (see sections below)
5. Scroll to the bottom and click **Commit changes**
6. Add a short description like `Add: Dive into Deep Learning` and click **Commit changes**

The live site will update automatically within a minute or two.

---

## 2. Finding the resources section

Once you have the file open, use your browser's find function (`Ctrl+F` on Windows, `Cmd+F` on Mac) and search for:

```
const resources = [
```

Everything between the `[` and the closing `];` is the list of resources. Each entry is a block that looks like this:

```js
{
  title:  "Understanding Deep Learning",
  author: "Simon J.D. Prince",
  isbn:   "9780262048644",
  type:   "book",
  free:   true,
  url:    "https://udlbook.github.io/udlbook/",
},
```

To add a new resource, copy one of the existing blocks and paste it at the end of the list, just before the closing `];`. Then update the fields.

---

## 3. Understanding the fields

| Field | What it means | Required |
|---|---|---|
| `title` | Full title of the book or resource | Yes |
| `author` | Author name(s) as a single string | Yes |
| `isbn` | 13-digit ISBN, no spaces or dashes | Only for books |
| `type` | Either `"book"` or `"online"` | Yes |
| `free` | `true` if officially free, `false` if paid | Yes |
| `url` | Where the card links to when clicked | Yes |

**Formatting rules:**
- Text values go inside double quotes: `"Like this"`
- `true` and `false` are written without quotes
- Every line ends with a comma, including the last field
- The closing `},` also needs its comma — this separates it from the next entry

---

## 4. Finding an ISBN

An ISBN is a unique identifier for a book. It is used to automatically fetch the cover image.

**Where to find it:**
- Search for the book at [openlibrary.org](https://openlibrary.org) and check the book's details page
- Check the back cover or copyright page of a physical copy
- Search on Google: `"Book Title" ISBN`

**Which ISBN to use:**

Always use the **ISBN-13** (13 digits, starts with 978 or 979). Remove any spaces or dashes before entering it.

For example, `978-0-262-04864-4` becomes `"9780262048644"`.

**What if there are multiple editions?**

Use the ISBN for the most recent or most commonly available edition. If in doubt, search Open Library and check which edition has a cover image available.

**What if there is no ISBN?**

Online resources (websites, blogs, interactive notebooks) do not have ISBNs. Set `isbn` to `null` and the site will show a text placeholder instead of a cover image.

---

## 5. Adding a book

Here is a template for a paid book:

```js
{
  title:  "Book Title Here",
  author: "Author Name",
  isbn:   "9780000000000",
  type:   "book",
  free:   false,
  url:    "https://openlibrary.org/search?q=Book+Title+Author",
},
```

Here is a template for a free book (one with an official free version):

```js
{
  title:  "Book Title Here",
  author: "Author Name",
  isbn:   "9780000000000",
  type:   "book",
  free:   true,
  url:    "https://link-to-the-free-version.com",
},
```

**Tips for the `url` field:**
- For free books, link directly to the official free version (the publisher's site, official GitHub repo, or author's site)
- For paid books, link to the Open Library page so users can borrow it or find it. Use this format: `https://openlibrary.org/search?q=Title+Author` — replace spaces with `+`
- Avoid linking to unofficial copies or aggregator sites

---

## 6. Adding an online resource

Online resources are websites, interactive notebooks, or articles that exist only on the web. They do not have ISBNs.

Template:

```js
{
  title:  "Resource Title",
  author: "Author or Organisation",
  isbn:   null,
  type:   "online",
  free:   true,
  url:    "https://the-resource-website.com",
},
```

Note that `isbn` is set to `null` (no quotes). The card will display the title as a text placeholder instead of a cover image.

---

## 7. How cover images work

Cover images are fetched automatically from [Open Library](https://openlibrary.org) using the ISBN you provide. You do not need to upload or host any images yourself.

**What the site does:**
1. It requests the cover image from Open Library using the ISBN
2. If the image is found, it displays it on the card
3. If the image is not found (or `isbn` is `null`), it shows a dark placeholder with the book title instead

**If a book has no cover on Open Library:**

The placeholder is a clean fallback — the card still looks good. If you want to improve it, you can search for the book on Open Library and add the cover yourself (Open Library is a community project and accepts cover uploads with a free account).

---

## 8. What counts as free

Set `free: true` only when the resource is **officially and legally** available at no cost. This means:

- The author or publisher has released it for free (e.g. MIT Press open access, author's personal site)
- It is available as an open-access book (e.g. the fastai book on GitHub)
- It is a website or interactive resource with no paywall

Do **not** set `free: true` for:
- Books available on unofficial piracy sites
- Books that are partially free (e.g. sample chapters only)
- Books available only through a library subscription like O'Reilly Learning

When in doubt, set `free: false`. Users can always borrow a paid book through the Open Library link.

---

## 9. Common mistakes

**Missing comma**

Every field line and every closing `},` must end with a comma. A missing comma will break the page.

```js
// Wrong — missing comma after the url
{
  title:  "Some Book",
  author: "Someone",
  isbn:   "9780000000000",
  type:   "book",
  free:   false,
  url:    "https://example.com"   ← no comma here will cause an error
},

// Correct
{
  title:  "Some Book",
  author: "Someone",
  isbn:   "9780000000000",
  type:   "book",
  free:   false,
  url:    "https://example.com",  ← comma here
},
```

**Missing quotes**

All text values must be wrapped in double quotes. `true`, `false`, and `null` are the only values that do not use quotes.

**ISBN with dashes or spaces**

`"978-0-262-04864-4"` will not find a cover. Use `"9780262048644"` instead.

**Wrong type value**

`type` must be exactly `"book"` or `"online"`. Other values will cause the filter buttons to behave incorrectly.

---

## Quick reference card

```js
// FREE BOOK
{
  title:  "",        // full title
  author: "",        // author name(s)
  isbn:   "",        // 13-digit ISBN, no dashes
  type:   "book",
  free:   true,
  url:    "",        // link to the free version
},

// PAID BOOK
{
  title:  "",
  author: "",
  isbn:   "",
  type:   "book",
  free:   false,
  url:    "",        // link to Open Library page
},

// ONLINE RESOURCE
{
  title:  "",
  author: "",
  isbn:   null,      // no ISBN for online resources
  type:   "online",
  free:   true,
  url:    "",        // link to the resource
},
```
