# osu! Beatmap Downloads

This guide explains how to find and download osu! beatmap `.osz` files from WSL using a beatmap mirror API. It is written for osu!standard maps by default, but the same idea can be adapted for mania, taiko, or catch.

## Goal

Given a song title, artist, anime opening/ending, or difficulty range, search for a suitable osu! beatmap set, download the `.osz` file, verify it is valid, then import it into osu!.

## Default assumptions

- Game mode: osu!standard
- Download folder from WSL: `/mnt/c/Users/umerm/Downloads/`
- Windows download folder: `C:\Users\umerm\Downloads\`
- Beatmap mirror used: Catboy
- Search API: `https://catboy.best/api/search?query=<query>`
- Download URL: `https://catboy.best/d/<SetID>`

## Workflow

### 1. Understand the request

Interpret the song request generously.

Search multiple variants if needed:

- Exact song title
- Artist + title
- Anime/source + opening or ending name
- Common romanization or alternate spelling

If the user gives a star range, such as `2-4 stars`, use that range when filtering difficulties.

### 2. Search the Catboy API

Example search URL:

```text
https://catboy.best/api/search?query=unravel%20tk%20tokyo%20ghoul
```

The API returns beatmap sets. Important fields include:

- `SetID` — needed for downloading
- `Artist` — song artist
- `Title` — song title
- `Creator` — mapper
- `RankedStatus` — ranked, loved, qualified, pending, etc.
- `Favourites` — useful popularity signal
- `ChildrenBeatmaps` — individual difficulties inside the set

Star ratings live on the child beatmaps, not the parent set.

### 3. Filter by game mode and difficulty

For osu!standard, keep only child maps where:

```text
Mode == 0
```

Common mode values:

```text
0 = osu!standard
1 = taiko
2 = catch
3 = mania
```

Then filter by `DifficultyRating`.

Example:

```text
2.0 <= DifficultyRating <= 4.0
```

### 4. Pick the best candidate

Prefer maps that match the request well:

1. Correct title and artist/source
2. At least one difficulty in the requested star range
3. Ranked, qualified, or loved status when available
4. More favourites
5. A star rating close to the target difficulty

If the exact requested song only has one usable in-range map, choose it even if it is unranked.

### 5. Download the `.osz` file

Download URL format:

```text
https://catboy.best/d/<SetID>
```

Save it with a clear filename, for example:

```text
Song Title - Artist (Mapper) [2.40-3.30 stars].osz
```

Recommended WSL destination:

```text
/mnt/c/Users/umerm/Downloads/
```

### 6. Verify the download

Before claiming success, verify that:

- The file exists
- The file size is non-trivial
- The file is a zip archive

Run:

```bash
file "/mnt/c/Users/umerm/Downloads/example.osz"
```

Expected output should include something like:

```text
Zip archive data
```

`.osz` files are zip archives that osu! imports.

## Complete Python example

```python
import json
import os
import urllib.parse
import urllib.request

QUERY = "unravel tk tokyo ghoul"
MIN_STARS = 2.0
MAX_STARS = 4.0
TARGET_STARS = 3.0
OUT_DIR = "/mnt/c/Users/umerm/Downloads"

search_url = "https://catboy.best/api/search?query=" + urllib.parse.quote(QUERY)
req = urllib.request.Request(
    search_url,
    headers={
        "User-Agent": "Mozilla/5.0",
        "Accept": "application/json",
    },
)

with urllib.request.urlopen(req, timeout=30) as response:
    sets = json.loads(response.read().decode("utf-8", "replace"))

matches = []

for beatmap_set in sets:
    for beatmap in beatmap_set.get("ChildrenBeatmaps", []):
        stars = beatmap.get("DifficultyRating") or 0
        mode = beatmap.get("Mode")

        if mode == 0 and MIN_STARS <= stars <= MAX_STARS:
            favourites = beatmap_set.get("Favourites") or 0
            distance_from_target = abs(stars - TARGET_STARS)
            matches.append((distance_from_target, -favourites, beatmap_set, beatmap))

if not matches:
    raise SystemExit("No osu!standard beatmaps found in the requested star range.")

matches.sort()
_, _, chosen_set, chosen_diff = matches[0]

set_id = chosen_set["SetID"]
artist = chosen_set.get("Artist", "Unknown Artist")
title = chosen_set.get("Title", "Unknown Title")
mapper = chosen_set.get("Creator", "Unknown Mapper")
stars = chosen_diff.get("DifficultyRating", 0)
version = chosen_diff.get("DiffName", "Unknown Difficulty")

safe_name = f"{title} - {artist} ({mapper}) [{stars:.2f} stars].osz"
for bad_char in '<>:"/\\|?*':
    safe_name = safe_name.replace(bad_char, "-")

out_path = os.path.join(OUT_DIR, safe_name)
part_path = out_path + ".part"

download_url = f"https://catboy.best/d/{set_id}"
download_req = urllib.request.Request(
    download_url,
    headers={"User-Agent": "Mozilla/5.0"},
)

with urllib.request.urlopen(download_req, timeout=240) as response:
    with open(part_path, "wb") as file:
        while True:
            chunk = response.read(1024 * 256)
            if not chunk:
                break
            file.write(chunk)

os.replace(part_path, out_path)

size = os.path.getsize(out_path)
if size < 10_000:
    raise SystemExit(f"Downloaded file is suspiciously small: {size} bytes")

print("Downloaded:", out_path)
print("Song:", f"{artist} - {title}")
print("Mapper:", mapper)
print("Difficulty:", version)
print("Stars:", stars)
print("Beatmap page:", f"https://osu.ppy.sh/beatmapsets/{set_id}")
```

## Shell verification example

After running the script, verify the file:

```bash
file "/mnt/c/Users/umerm/Downloads/Song Title - Artist (Mapper) [3.00 stars].osz"
```

If it says `Zip archive data`, the `.osz` file should be importable.

## Importing into osu!

On Windows, either:

- Double-click the `.osz` file, or
- Drag the `.osz` file into osu!

osu! will import the beatmap automatically.

## Common pitfalls

- Official osu! search/download may require sign-in or be inconvenient. The mirror API is faster for automation.
- Search results may include different songs with similar names. Always verify title and artist/source.
- Star ratings are on child beatmaps inside `ChildrenBeatmaps`, not directly on the beatmap set.
- Some sets may only contain mania, taiko, or catch maps. Filter by `Mode`.
- A beatmap set can contain several difficulties in range. Report the useful ones instead of every difficulty.
- Downloads can timeout. Stream in chunks and retry if needed.
- Do not claim success until the file exists, has a reasonable size, and validates as a zip archive.

## Suggested final response after downloading

```text
Downloaded it.

C:\Users\umerm\Downloads\Song Title - Artist (Mapper) [3.00 stars].osz

Details:
- Song: Artist - Song Title
- Mapper: Mapper
- Difficulty: Normal / Hard, 3.00 stars
- Beatmap: https://osu.ppy.sh/beatmapsets/<SetID>

Double-click the .osz file, or drag it into osu!.
```
