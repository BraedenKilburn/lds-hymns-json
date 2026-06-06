# LDS Hymns JSON

JSON data for Latter-day Saint hymns, including hymn names and hymn numbers.

This repository provides simple JSON files for people looking for LDS hymns in JSON format, including hymns from:

- `hymns.json`
- `hymns-for-home-and-church.json`

The included script is only a helper for regenerating the JSON files from the public Church music API.

## JSON Format

Each file contains an array of hymn objects:

```json
[
  {
    "hymnName": "The Morning Breaks",
    "hymnNumber": "1"
  },
  {
    "hymnName": "The Spirit of God",
    "hymnNumber": "2"
  }
]
```

## Available JSON Files

### LDS Hymns

Classic Latter-day Saint hymns.

```text
hymns.json
```

### Hymns for Home and Church

Newer hymns from the Hymns for Home and Church collection.

```text
hymns-for-home-and-church.json
```

## Use Cases

This LDS hymns JSON data can be useful for:

- Church apps
- Ward tools
- Music planning tools
- Hymn lookup tools
- Sacrament meeting programs
- Worship planning
- Personal study apps
- Search indexes
- Static websites
- API seed data

## Keywords

LDS hymns JSON, Latter-day Saint hymns JSON, Church of Jesus Christ hymns JSON, Mormon hymns JSON, hymn numbers JSON, hymn names JSON, hymnal JSON, LDS music data, Latter-day Saint music data.

## Regenerating the Data

Requires:

- `curl`
- `jq`

Run:

```bash
./fetch-hymns.sh
```

This will regenerate:

```text
hymns.json
hymns-for-home-and-church.json
```

## Data Source

Data is fetched from the publicly accessible music API on:

```text
churchofjesuschrist.org
```

This repository is not affiliated with or endorsed by The Church of Jesus Christ of Latter-day Saints.

## License

Check the terms of the original data source before using this data in commercial or public applications.
