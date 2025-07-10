Run `aquatic-crawler` as `systemd` service.

## System user

To prevent permission issues, it is recommended to run the crawler under the same user as the [aquatic](https://github.com/greatest-ape/aquatic) service. Alternatively, you can change the group permissions and replace the `User` and `Group` below with your own values.

## Service configuration

Create new file `/etc/systemd/system/aquatic-crawler.service` with following settings:

``` snac.service
[Unit]
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=aquatic
Group=aquatic
# Uncomment if some service starting with delay
# ExecStartPre=/bin/sleep 60
ExecStart=/usr/local/bin/aquatic-crawler\
	--infohash=/var/www/aquatic/hash.bin\
	--listen=[302:68d0:f0d5:b88d::fdb]:6968\
	--tracker=udp://[302:68d0:f0d5:b88d::fdb]:6969\
	--export-rss=/var/www/aquatic/rss.xml\
	--export-trackers\
	--index-list\
	--enable-tcp
StandardOutput=file:/home/aquatic/crawler-debug.log
StandardError=file:/home/aquatic/crawler-error.log

[Install]
WantedBy=multi-user.target
```
* this configuration:
    * generates an RSS feed to a public location using the `hash.bin` source
    * appends the `--tracker` value (also required for info-hash resolution) to the magnet links
* to disable debug output, use `--debug` option or set `StandardError`|`StandardOutput` as `null`

### Manage

* `sudo systemctl daemon-reload` - apply new configuration
* `sudo systemctl enable aquatic-crawler` - autostart on system startup
* `sudo systemctl restart aquatic-crawler` - start the service