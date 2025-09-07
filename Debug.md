Run `aquatic-crawler` with following arguments:

``` bash
RUST_LOG=aquatic_crawler=trace aquatic-crawler {ARGUMENTS}
```
* or just `RUST_LOG=trace` - to debug all crates
* [supported debug levels](https://docs.rs/tracing-subscriber/latest/tracing_subscriber/filter/struct.LevelFilter.html)