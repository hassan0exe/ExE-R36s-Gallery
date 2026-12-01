# ExE-R36s-Gallery

Find R36S ports, games and software that people publish on [Archive.org](https://archive.org), browse them in a cover-image gallery, and download the archives to your computer.

Two Python scripts do the work:

- `data_extractor.py`: turns any Archive.org search into a JSON catalog of items, cover images and download links.
- `exe_gallery.py`: a Tkinter desktop gallery that reads that catalog, lets you search it, and downloads the files you pick.

## Requirements

- Python 3.9 or newer (the project is written for 3.11).
- Tkinter, which comes with the standard Python installers on Windows and macOS. On Linux install it separately, for example `sudo apt install python3-tk`.
- Internet access: the catalog is scraped from Archive.org and the archives are downloaded from Archive.org.
- Optional: [Pillow](https://pypi.org/project/pillow/) for cover thumbnails. Without it the gallery still runs, but cards show "No Preview" instead of images.

```bash
pip install pillow
```

`data_extractor.py` needs nothing outside the standard library.

## Quick start

```bash
# 1. Build the catalog (writes r36s_archives.json next to the script)
python data_extractor.py

# 2. Open the gallery
python exe_gallery.py
```

You can skip step 1. If `r36s_archives.json` is missing, the gallery starts `data_extractor.py` itself on its splash screen and shows the extractor's progress until the catalog is ready.

## data_extractor.py

```
python data_extractor.py [--url ARCHIVE_SEARCH_URL] [-o OUTPUT] [-w WORKERS] [--only-with-archives]
```

| Option | Default | Meaning |
| --- | --- | --- |
| `--url` | the built-in R36S ports/software search | Any Archive.org search URL; its `query` and `sort` parameters are used |
| `-o`, `--output` | `r36s_archives.json` | Where to write the catalog |
| `-w`, `--workers` | `5` | Number of concurrent metadata requests |
| `--only-with-archives` | off | Drop items that contain no `.7z`, `.rar` or `.zip` file |

What it does:

1. Reads the search URL and queries Archive.org's Scraping API, following the cursor until every matching item is collected.
2. Fetches each item's metadata in parallel and picks one cover image: a file named `cover*` first, then `title*`, then any other original image, preferring PNG/JPG.
3. Collects direct download links for every `.7z`, `.rar` and `.zip` file in the item.
4. Writes the catalog, keeping the original search order. If an item's metadata cannot be fetched, the item is kept with `image: null` and an empty file list, so one bad item never stops a run.

Progress is printed to stderr. Failed requests are retried with exponential backoff on HTTP 429 and 5xx, honoring `Retry-After`.

### Catalog format

```json
[
  {
    "title": "Some R36S port",
    "image": "https://archive.org/download/<identifier>/cover.png",
    "file": [
      "https://archive.org/download/<identifier>/game.7z"
    ]
  }
]
```

`image` can be `null`, and `file` can be empty.

## exe_gallery.py

- A splash screen loads the catalog (building it first if needed), then the gallery opens.
- Cover cards, 24 per page, reflowing to the width of the window.
- The search box filters titles as you type, and Previous/Next move between pages.
- Clicking a card does one of three things: a single file downloads straight away, several files open a picker listing them all, and an item with no files shows a notice.
- The download window shows file size, percentage and speed, and can be cancelled. Files are saved in `downloads/` next to the scripts, and the "Downloads Folder" button in the header opens that folder in your file manager.
- Downloads stream to a `.part` file and are renamed only when complete, so a cancelled or failed download leaves no half file behind.
- Thumbnails are fetched in the background, resized to 210x140 and cached in `.cache/thumbnails/`, so a second visit is instant.

## Repo layout

```
data_extractor.py     Archive.org search -> JSON catalog
exe_gallery.py        Tkinter gallery and downloader
api/api.json          currently empty
r36s_archives.json    generated catalog (gitignored)
downloads/            downloaded archives (gitignored)
.cache/thumbnails/    thumbnail cache (gitignored)
```

## Notes and limits

- This is a desktop tool, not an app for the handheld itself. It needs a normal desktop display with a mouse and keyboard, and it saves archives to your computer; copying them onto the R36S SD card is a separate step.
- Downloads cannot be resumed. Cancelling a download starts that file over next time.
- Archive.org can be slow and rate-limited, so raise `--workers` with care.
- The files themselves are hosted by Archive.org and by whoever uploaded them. This repo only indexes public links; it does not host or vet those files.
- Forked from [hassanwork0/ExE-R36s-Gallery](https://github.com/hassanwork0/ExE-R36s-Gallery).
- License: not specified.
