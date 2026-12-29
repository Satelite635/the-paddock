# The Paddock: news and updates

The Paddock reads two files from this repo when it starts: `news.json` and `update.json`. Players don't need an account, and nothing is sent from their PC. If they're offline, the app shows the copy it saved last time.

## Post news

1. Open `news.json` on GitHub and press the pencil (Edit this file).
2. Add a new post at the top of the `posts` list. Copy an old one and change it:

```json
{
  "id": "track-photos",
  "date": "2027-01-05",
  "title": "Track photos are coming",
  "text": "First paragraph.\n\nSecond paragraph.",
  "link": "https://drive.google.com/...",
  "linkText": "Open the folder"
}
```

- `id`: any short name, different for every post. The app uses it to know what a player has read.
- `date`: year-month-day. Newest posts show first.
- `text`: write `\n\n` where a new paragraph starts.
- `link` and `linkText` are optional. Links must start with `https://`.

3. Put a comma between posts, then press Commit changes. Players see the post within a few minutes, and get a Windows notification if they leave that on.

## Release an app update

1. Upload the new exe to Google Drive and copy its share link.
2. Open `update.json`, press the pencil, and add the new version at the top of `versions`:

```json
{
  "version": 114,
  "date": "2027-01-10",
  "download": "https://drive.google.com/...",
  "notes": ["What changed, one line each", "Another change"]
}
```

3. Commit. Players on an older version see "Version 114 is ready" with a button that opens the link. Players already on 114 see the notes under "What's new in version 114".

## Check before you commit

Paste the whole file into a JSON checker (any "JSON validator" site) if you're not sure about commas and quotes. If a file is broken, the app keeps showing the last good copy, so nothing breaks for players.
