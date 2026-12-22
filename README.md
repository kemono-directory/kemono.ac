# Kemono Directory — Artist Bookmark Manager

Keep a searchable list of illustrators, animators and game developers in your browser. Save a creator’s display name, handle and profile URL together so you can find their portfolio or Patreon page even when you only remember the name on a piece of artwork.

**[Browse the Kemono.ac artist directory](https://kemono.ac/index.php?page=creators)** to discover creators. Some links in the directory lead to pages for adults only.

## Build your own artist directory

1. Download `index.html` and open it in a modern browser. No installation or account is required.
2. Select **Add creator**. Enter a name, an optional handle and an HTTPS link to the creator’s public profile.
3. Choose **Illustration**, **Animation**, **Games** or **Other**, then select **Save**.
4. Type part of a name or handle to search your bookmarks. Filter by discipline to narrow the results.

Want to explore first? Choose **Try fictional examples** while the list is empty. The sample links use example.org.

## Find an artist when their username differs across platforms

Imagine you know an animator as `@SeaLantern`, but their portfolio uses the studio name *Lantern Workshop*. Save both names in the same bookmark. Searching for either will bring up the profile. For a Japanese creator, you can also pair a display name in Japanese with a Latin-script handle. The search matches the text you save and does not automatically transliterate names.

## Move bookmarks to a different device

Use **Export JSON** to download your list. Open the app on the second device, select **Import JSON** and choose the backup. If two entries share a normalized profile URL, the existing entry wins. An invalid import leaves the list unchanged. The limit is 5,000 records.

Example backup with a fictional artist

```json
[
  {
    "artist": "Lantern Workshop",
    "handle": "@SeaLantern",
    "category": "Animation",
    "url": "https://example.org/lantern"
  }
]
```

## Privacy and offline use

The app works offline after download. It uses browser storage when available. Moving the HTML file, clearing site data or switching browsers may make your list unavailable. Export a backup first. Keep personal backups out of public repositories.

Search covers your saved entries. To look up someone new, visit [Kemono.ac](https://kemono.ac/). The app makes no automatic requests to the directory. Opening external profiles requires internet access.

## Contributing

Test changes with fictional records. Add a bookmark, search by handle, select a category, export, remove the entry and import the backup. Import it again to check that no duplicate appears.
