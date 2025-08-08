The default arguments configuration runs the crawler with DHT, UPnP forwarding and upload (listen) features disabled, but the current `librqbit` implementation still [likely handles PEX connections](https://github.com/ikatson/rqbit/issues/469). Use the following tips to enhance your privacy, in addition to the firewall rules.

## The P2P Blocklist

Use the P2P Blocklist argument to filter **outgoing** connections:

``` bash
aquatic-crawler --blocklist=file:///path/to/blocklist.txt {OTHER_ARGUMENTS}
```
or
``` bash
aquatic-crawler --blocklist=http://domain.to/blocklist.txt {OTHER_ARGUMENTS}
```

### Examples

To block Internet connections (restrict outgoing requests to local network peers only) add following lines to the `blocklist.txt` file:
``` blocklist.txt
Internet IPv4:0.0.0.0/0
Internet IPv6:2000::/7
```

## Debug connections

See the [Debug](https://github.com/YGGverse/aquatic-crawler/wiki/Debug) page. For system traffic debug, use [etherape](https://etherape.sourceforge.io) or similar software.