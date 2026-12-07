# GA4 starter GTM container

An import-ready Google Tag Manager web container with the Google tag, lead and sign-up events, and the full GA4 ecommerce funnel. Every tag reads from the data layer.

Made by [noxtag](https://noxtag.com/), the team that fixes GA4 and GTM tracking.

## What's inside

- **14 tags:** the Google tag, plus GA4 event tags for `generate_lead`, `sign_up`, `login` and the ecommerce funnel from `view_item_list` through to `purchase`.
- **13 Custom Event triggers,** one per event, all named `CE - <event>`.
- **8 variables:** a constant for your measurement ID, plus Data Layer Variables for `form_id`, `lead_type`, `method`, `value`, `currency`, `page_type` and `ecommerce.transaction_id`.

## How to use it

1. Download `noxtag-ga4-starter-gtm-container.json`.
2. In GTM, go to **Admin → Import Container**. Choose a **new workspace** and **Merge**, then **Rename conflicting tags, triggers and variables**.
3. Set **Const - GA4 Measurement ID** to your own `G-` ID.
4. Push the matching events to the data layer from your site. The [data layer guide](https://noxtag.com/data-layer-guide/) has the exact pushes.
5. Test everything in Preview and in GA4 DebugView, then publish.

## Related

- [Data layer guide](https://noxtag.com/data-layer-guide/)
- [GTM triggers guide](https://noxtag.com/google-tag-manager-triggers/)
- [Free tracking tools](https://noxtag.com/tools/)

## License

MIT. Use it, change it and ship it. A link back to [noxtag.com](https://noxtag.com/) is appreciated.
