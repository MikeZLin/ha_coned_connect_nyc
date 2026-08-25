# Con Edison Interval Usage

A Home Assistant custom integration for the
[HA Con Edison NYC Scraper](https://github.com/MikeZLin/HA-ConEd-NYC-Scraper).
It reads the scraper's local HTTP API and creates sensors for the latest Con
Edison electricity interval.

This repository contains only the Home Assistant connector. Deploy and verify
the scraper before installing this integration. Home Assistant never receives
the Con Edison password, TOTP secret, session cookies, or bearer tokens.

## Entities

- **Latest Interval Energy**: energy consumed during the latest interval in kWh.
- **Latest Interval Average Power**: average power during that interval in W.

Both entities expose interval start/end, fetch time, source, source resolution,
and measured/estimated quality as attributes. The integration polls the local
scraper every five minutes.

The integration also imports complete UTC hours into Home Assistant's recorder
as external long-term statistics. Four 15-minute energy readings are summed for
each hour, while power is duration-weighted. In the Energy dashboard, select the
`Con Edison Hourly Energy` statistic. Its timestamps reflect the utility usage
window rather than the later time at which the scraper fetched the data.

The scraper's daily history is imported independently as `Con Edison Daily
Energy`. Use that statistic for day-aggregated, multi-day dashboard graphs so
the chart uses Con Edison's daily totals rather than rebuilding days from the
shorter interval history.

The device also provides an **Electricity Rate** number entity, defaulting to
`30 ¢/kWh`. Changing it recalculates the `Con Edison Estimated Cost`
and `Con Edison Daily Estimated Cost` external statistics across the retained
usage history.

## Install with HACS

1. Install HACS if it is not already installed.
2. In HACS, open the three-dot menu and select **Custom repositories**.
3. Add this repository URL:

   ```text
   https://github.com/MikeZLin/ha_coned_connect_nyc
   ```

4. Select **Integration** as the repository type and choose **Add**.
5. Open the new **Con Edison Interval Usage** entry in HACS and select
   **Download**.
6. Restart Home Assistant.
7. Go to **Settings → Devices & services → Add integration** and search for
   **Con Edison Interval Usage**.

## Configure

Enter the scraper URL and port separately. For a scraper at
`http://192.168.1.50:8000`, use:

```text
Collector URL:  http://192.168.1.50
Collector port: 8000
```

Do not use `localhost` unless Home Assistant and the scraper share the same
network namespace. For Home Assistant OS or separate containers, use the
scraper host's LAN address or a resolvable Docker hostname.

Before adding the integration, verify that Home Assistant can reach:

```text
http://SCRAPER_HOST:PORT/health
http://SCRAPER_HOST:PORT/api/meter-reading/latest
```

The first configuration refresh must return a stored reading. If the scraper
has just started, wait for its initial collection cycle and try again.

## Manual installation

Copy this repository's integration files into:

```text
/config/custom_components/coned_connect/
```

The destination must contain `manifest.json`, `__init__.py`, `config_flow.py`,
and the other Python/translation files directly. Restart Home Assistant, then
add the integration through **Devices & services**.

## Troubleshooting

- Confirm the scraper dashboard opens from another device on the same network.
- Check the collector host firewall for inbound TCP access to the configured
  port.
- Check **Settings → System → Logs** for `coned_connect` errors.
- A `404` from the latest-reading endpoint means the scraper has not stored a
  reading yet.
- A connection error usually means the URL resolves differently inside the Home
  Assistant container.

## Security

Keep the scraper on a trusted private network. Its API does not currently offer
HTTP authentication or TLS by itself. Do not expose it directly to the public
internet; use a firewall or authenticated reverse proxy when crossing network
boundaries.

## Support

Report connector issues in the
[GitHub issue tracker](https://github.com/MikeZLin/ha_coned_connect_nyc/issues).
Scraper, authentication, and upstream-data issues belong in the
[scraper repository](https://github.com/MikeZLin/HA-ConEd-NYC-Scraper/issues).
