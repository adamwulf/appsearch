# appsearch

A command-line tool to search the Apple App Store and list app names, ratings, and URLs. Searches across iPhone, iPad, and Mac stores simultaneously, deduplicating results and summing rating counts across platforms.

## Installation

Clone the repo and ensure the `appsearch` script is on your PATH:

```bash
chmod +x appsearch
ln -s "$(pwd)/appsearch" /usr/local/bin/appsearch
```

### Requirements

- bash
- curl
- python3

## Usage

```
appsearch [--strict] <search term>
```

### Options

- `--strict` -- Only show apps whose name contains all words in the search term (case-insensitive, any order). Without this flag, all results from the App Store search are returned, including keyword matches.

### Examples

```bash
# Search for apps matching "photo editor"
appsearch "photo editor"

# Only show apps with "photo" and "editor" in the name
appsearch --strict "photo editor"

# Flag can go before or after the search term
appsearch "mural" --strict
```

### Output

Each result is printed as a Markdown-formatted line:

```
[App Name](https://apps.apple.com/us/app/app-name/id123456789) -- Subtitle (4.5 stars, 1200 ratings) [iPhone, iPad, Mac]
```

Apps available on multiple platforms are shown once with all platforms listed. Rating counts are summed across platforms.
