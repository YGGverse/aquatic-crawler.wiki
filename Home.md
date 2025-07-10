Welcome to the aquatic-crawler wiki!

## Conception

```
torrent client > aquatic_udp > infohash.bin > aquatic-crawler > * xml.rss
torrent client                                                  * SQLite DB
..                                                              * Manticore full-text search index
                                                                * /.torrent
                                                                * /data-preload (to be used in the webapp)
```

### How to use

1. Run the [aquatic_udp](https://github.com/YGGverse/aquatic-crawler/wiki/Aquatic) tracker with binary export enabled.
2. Add this tracker to your BitTorrent client (and share with others).
3. Run the [aquatic-crawler](https://github.com/YGGverse/aquatic-crawler) connected to the `aquatic_udp` binary API.
4. Export the resolved aggregation results to any supported format, such as RSS.
5. Subscribe to RSS feed updates in your favorite client.

## Goals

### SSD-friendly

The crawler is designed to use an in-memory index; it writes data to disk only when specified options are requested and only when the data needs to be updated (through additional read-only filters).

### Memory-safe

This crawler also includes limitations on index length and member values, based on the custom argument options or its defaults.

### Privacy-oriented

Exported data values, such as RSS content, are sanitized for BOM characters, HTML entities, and XSS injections to ensure safe use in clients without additional setup. However, this project is still in development, so please use it with caution, or make your revision and report any [issues](https://github.com/YGGverse/aquatic-crawler/issues) found.