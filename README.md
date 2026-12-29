<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-immowelt-de-real-estate-properties"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Immowelt Scraper for Python. Property listings and search." width="100%">
  </picture></a>
</p>

# Immowelt Scraper for Python

Use `scrape_search` with a filtered results URL. Select the properties to compare and pass their URLs to `scrape_properties`.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-immowelt-de-real-estate-properties) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/immowelt-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [immowelt.py](immowelt.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_properties` | `urls` | None |
| `scrape_search` | `url` | `max_scrape_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"url": "URL", "max_scrape_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "brand": {"type": ["string", "null"]},
      "id": {"type": "string"},
      "status": {"type": ["string", "null"]},
      "location": {
        "type": ["object", "null"],
        "properties": {
          "address": {
            "type": ["object", "null"],
            "properties": {
              "country": {"type": ["string", "null"]},
              "city": {"type": ["string", "null"]},
              "zipCode": {"type": ["string", "null"]}
            }
          }
        }
      },
      "hardFacts": {
        "type": ["object", "null"],
        "properties": {"title": {"type": ["string", "null"]}}
      },
      "mainDescription": {
        "type": ["object", "null"],
        "properties": {"headline": {"type": ["string", "null"]}}
      },
      "url": {"type": "string"}
    }
  }
}
```

<details>
<summary><code>scrape_properties</code> · brand, id, title, sections</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "brand": {"type": ["string", "null"]},
      "id": {"type": "string"},
      "title": {"type": "string"},
      "sections": {
        "type": ["object", "null"],
        "properties": {
          "location": {
            "type": ["object", "null"],
            "properties": {"address": {"type": ["object", "null"]}}
          },
          "features": {
            "type": ["object", "null"],
            "properties": {"preview": {"type": ["array", "null"]}}
          }
        }
      }
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/immowelt-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
