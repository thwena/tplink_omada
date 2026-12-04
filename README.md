# TP-Link Omada PoE (No Client Tracking)

A Home Assistant custom integration for TP-Link Omada controllers, based on the Home Assistant Core integration.

This variant removes the client-list dependency and client tracker discovery. It also omits firmware update checking and firmware installation entities. Device status, gateway entities, switch port sensors, and PoE port controls remain.

## Why this exists

The built-in integration refreshes Omada's known-client list during setup. A controller account that is denied access to the Clients page can therefore cause setup to fail, even when the intended use is switch and PoE control.

This custom component skips both known-client and connected-client API coordinators, does not create client trackers, and does not request firmware update information.

## Install with HACS

1. In HACS, open **Integrations**.
2. Open the menu and choose **Custom repositories**.
3. Add `https://github.com/thwena/ha-omada-poe` as an **Integration**.
4. Install **TP-Link Omada PoE (No Client Tracking)**.
5. Restart Home Assistant.
6. Add the integration from **Settings → Devices & services**.

For manual installation, copy `custom_components/tplink_omada_poe` into the `custom_components` directory in your Home Assistant configuration, then restart.

## Omada permissions

Use a dedicated local Omada account scoped to the site you want Home Assistant to manage. The component needs access to the site's devices and permission to modify device settings for PoE control. **Clients Page can remain blocked.** This variant does not request client lists or firmware update data.

## What is omitted

- Wi-Fi client tracker entities and discovery
- Client name/reconnect services
- Controller/device firmware update status and installation entities

If you already have the built-in TP-Link Omada integration configured for the same controller and site, disable or remove that entry before adding this variant to avoid duplicate entities and API sessions.

## Upstream

The device, gateway, sensor, and switch implementation is adapted from [Home Assistant Core's TP-Link Omada integration](https://github.com/home-assistant/core/tree/dev/homeassistant/components/tplink_omada). The custom integration is separately named and uses its own domain, `tplink_omada_poe`; it is not a fork of the Home Assistant Core repository.

## License

Apache-2.0. See [LICENSE](LICENSE).
