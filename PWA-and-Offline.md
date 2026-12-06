# PWA and Offline Mode

DOCSight is a mobile-first Progressive Web App. You can install it from a modern browser and open it like an app from your phone, tablet, or desktop.

Offline support is intentionally conservative. DOCSight is a monitoring tool, so it should never make stale modem or connection data look live. When the network is unavailable, the app can keep the dashboard shell usable, but live readings, API data, modem polls, and health checks still require a connection to the DOCSight server and your modem.

## What you can expect

- Install DOCSight from supported browsers as a standalone app.
- Open the installed app at the dashboard start URL.
- Use home-screen or browser shortcut entries for common sections where the platform supports them.
- Keep the core app shell, styles, icons, fonts, and built-in module assets available from the browser cache.
- See a clear offline banner when DOCSight is offline or when a cached shell is being shown.
- Avoid confusing cached pages with fresh monitoring data.

## Installability

DOCSight ships a web app manifest with:

- App identity: `DOCSight`, with scope, start URL, and app id that follow the address DOCSight is served from (see below).
- Standalone display mode for installed-app surfaces.
- Start URL: the dashboard with `?source=pwa`.
- 512x512 PNG and SVG icons.
- Narrow and wide dashboard screenshots for install prompts and app stores that use manifest screenshots.
- Shortcuts for the live dashboard, event log, and channels.

### Scope, start URL, and app id

These follow the path DOCSight is served under:

| Served at | Scope | Start URL | App id |
|---|---|---|---|
| Root (`https://docsight.example.com/`) | `/` | `/?source=pwa` | `/` |
| Path prefix (`https://example.com/docsight/`) | `/docsight/` | `/docsight/?source=pwa` | `/docsight/` |

The service worker is registered under the same path, and its caches are kept separate per path. An app installed from one path is a different app from one installed from another path, so after moving DOCSight to a different path, install it again from the new address. See [Reverse Proxy](Reverse-Proxy#path-prefixes) for path prefixes.

Install prompts depend on the browser and operating system. If your browser does not show an install button automatically, use the browser menu and choose **Install app**, **Add to Home Screen**, or the closest equivalent.

## Offline behavior

DOCSight uses a service worker with separate strategies for app shell, static assets, and live data.

### App shell

The dashboard shell is handled with a network-first strategy:

1. Try to load the current dashboard from the DOCSight server.
2. Store a successful shell response for later.
3. If the network fails, fall back to the cached shell.
4. Mark the cached response as an offline shell so the UI can show the offline state.

When a cached shell is used, DOCSight adds an offline marker internally and shows the offline status banner in the UI.

The cached dashboard belongs to the signed-in session. The service worker deletes it when you log out, when a page is redirected to the login page (for example after the session expired) and before the login page loads, so the login page never shows it, not even offline.

### Static assets

Static assets use a cache-first strategy:

- CSS and JavaScript
- icons and manifest
- fonts and bundled vendor assets
- built-in module styles and scripts
- manifest screenshots

This keeps the installed app responsive and avoids blank screens when the network is temporarily unavailable.

Module files are cache-first only when their URL carries the module version (`m`), as the URLs DOCSight builds for module templates, `main.js` and `style.css` do. A module update then gets new URLs. Module files without it, such as a module's own imports, come from the network first and from the cache only offline.

When the service worker installs, it also caches the scripts and styles the cached shell loads. The offline shell then works even if the browser has dropped them from its own cache since the first visit.

### Live data and API requests

Live data is not generically cached by the service worker.

Requests such as API calls, health checks, modem polling, and mutating actions go to the network. If the DOCSight server, modem, or local network is unavailable, those requests should fail visibly instead of reusing stale values as if they were fresh.

This is deliberate. Signal levels, errors, speedtest state, outages, and health summaries are time-sensitive. Showing old values as live data would make the monitoring experience less trustworthy.

## Offline banner and read-only state

When DOCSight detects that the browser is offline or that the service worker returned a cached offline shell, it shows an offline banner.

The offline state means:

- The visible app shell may come from cache.
- Live dashboard values may not refresh.
- The refresh button is kept disabled while the app is in the offline shell state.
- You should reconnect before treating health status, modem values, or event state as current.

## What offline mode does not do

DOCSight does not currently provide:

- Background sync of modem readings.
- Offline creation of new measurements or incidents that sync later.
- Cached API snapshots presented as current values.
- A complete historical offline browser database.

Historical data is still stored by the DOCSight backend, usually in SQLite. The PWA cache is only for browser-side app shell resilience, not a replacement for DOCSight's database or backups.

## Push notifications

The same service worker also receives optional **PWA Web Push** alerts. Push is separate from offline mode: a subscribed browser or installed app can show DOCSight alerts even when no DOCSight tab is open, and clicking a notification opens the matching DOCSight page under the same path prefix. Push requires HTTPS (or `localhost`), a VAPID key pair, and an explicit subscription from Settings. See [Notifications](Notifications#pwa-web-push) for setup, payload contents, and troubleshooting.

## Local development and testing

For local development on `localhost` or `127.0.0.1`, DOCSight normally disables the service worker. This avoids stale development caches while editing the UI.

The PWA test gate can opt in explicitly with:

```text
?enable-sw-test=1
```

That test mode lets automated browser tests verify service worker registration and offline shell behavior without changing the normal local development experience.

## Troubleshooting

### The install button does not appear

Check that you are using a supported browser, that DOCSight is served from a secure context, and that the manifest is reachable at `static/manifest.json` below DOCSight's address, for example `/static/manifest.json` at the root or `/docsight/static/manifest.json` under a path prefix.

For local network installs, browser behavior varies. Some browsers allow installation from private-network origins, while others are stricter.

### The app shows an offline banner

The browser is offline, the DOCSight server cannot be reached, or the service worker is serving a cached shell after a failed network request.

Reconnect to the DOCSight host and reload before relying on current modem values.

### Data looks stale after reconnecting

Refresh the app after connectivity returns. If the browser still behaves unexpectedly, close the installed app and reopen it. As a last resort, clear site data for the DOCSight origin from your browser settings.

## Related pages

- [Dashboard](Features-Dashboard)
- [Notifications](Notifications)
- [Installation](Installation)
- [Configuration](Configuration)
- [Backup and Restore](Backup-and-Restore)
