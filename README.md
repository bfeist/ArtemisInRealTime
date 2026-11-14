# ArtemisInRealTime

Run `npm run dev` to open the local site on port 8000.

To develop without downloading or generating mission data, create a root `.env`
(or add to your existing one) with:

```dotenv
DEV_USE_PRODUCTION_DATA=true
```

Then run `npm ci` and `npm run dev`. Restart the dev server after changing the
setting. No API keys or batch pipeline setup are needed to browse published data.

With this enabled, Vite proxies `/artemis-assets/...` requests to
`https://media.artemisinrealtime.org/...`, including JSON, photos, audio, and video.
Requests stay on the local origin, so browser CORS permissions are not required.
Only assets published on that server are available; unpublished data and raw PDS
originals still require local storage. The switch applies only to `npm run dev`;
production builds keep their existing data source.

Set `DEV_USE_PRODUCTION_DATA=false` or remove it to use local assets from the
sibling `../ArtemisInRealTime_assets` directory again. With the switch enabled,
missing remote assets return the server's error without falling back to local data.

The `/mission-events-test` prototype visualizes the mission history with flight-day
navigation, category lanes, event clusters, filters and an event detail panel. It
loads the complete `artemis-ii/web/timeline.json` produced by batch stage 1h once;
day navigation and filtering use the in-memory data.
