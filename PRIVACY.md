# Privacy Policy for Surf

Last updated: December 26, 2026

Surf is a client-side link-preview browser extension. Your browsing activity and preferences stay in your browser. Surf has no developer server, analytics, or telemetry.

## Data collection and telemetry

Surf collects **no personal data, analytics, usage metrics, crash reports, or browsing history**, and it does not sell or share user data. Surf operates without any developer server, advertising network, or tracking service.

## Browsing activity and website content handled on your device

To provide previews and image inspection, Surf handles the following data locally in your browser:

- **Hovered link URLs** and information about the page you are hovering on, so Surf can recognize an eligible link and show its destination.
- **Hover, click, and keyboard interactions** used to trigger, navigate, pin, resize, or close preview cards and image controls. These are processed momentarily and are not logged.
- **Destination page content** — HTML, styles, images, and text — fetched and processed to build a preview card.
- **The active tab URL** when you open the Surf settings popup, so the **This site** control can reflect and toggle the current site.
- **Open HTTPS tab URLs** when you grant site access, so Surf can activate its content script in the relevant tabs. Surf does not build or retain a browsing-history log.
- **Your Surf preferences and added hostnames** stored through browser extension storage, as described below.

This processing happens only in your browser, is used solely to provide the preview and image-inspection features you trigger, and is never transmitted to the extension author or any analytics or advertising third party.

## Network requests made by Surf

Surf only performs network requests on your behalf to show a link preview or image control you triggered:

- **Hovered destination URLs**: When you hover an eligible link, Surf fetches that destination HTTPS URL as static HTML first (without sending cookies on cross-origin static fetches). When static HTML is insufficient for a heavier JavaScript page and permissions are granted, Surf may briefly open and close an inactive background tab to capture a sanitized rendered snapshot. That temporary tab loads using your normal browser session (including cookies and Firefox containers) and runs destination scripts solely to produce the snapshot. Surf skips rendered-tab fallback for obvious account-action URLs such as logout, sign-out, unsubscribe, or account-deletion links. Temporary capture tabs are not used for Radiopaedia or YouTube.
- **Page-referenced resources**: When a preview is displayed, your browser may request the stylesheets, images, fonts, or media referenced by that page directly from the hosts named in the page markup. These are ordinary browser requests made directly to those hosts, not through any developer service.
- **YouTube metadata**: If you hover a YouTube link, Surf may request public video metadata from YouTube's oEmbed endpoint to provide a fallback preview. YouTube receives that request.
- **Support links**: Surf's optional support controls open Ko-fi only when you choose it, and the Telebirr control displays a bundled local QR image inside the extension popup without contacting Telebirr from Surf. Third-party sites you choose to visit or pay through handle their own data under their own privacy policies.

No hovered URLs, page contents, or settings are ever transmitted to any analytics service, third-party aggregator, or the extension author.

## Local browser storage

Surf uses Chrome/Firefox extension storage strictly to persist your own preferences:

- **`storage.sync`**: UI preferences (enabled state, size, delays, Hover/Shift mode, theme, per-site preferences, custom site hostnames, keyboard shortcuts, and image-column width). If browser sync is enabled, your browser vendor (Chrome Sync or Firefox Sync) may sync these preferences through your browser account; the Surf developer does not receive them.
- **`storage.local`** & **`storage.session`**: The All-sites preview switch (`generalSiteAccessEnabled`), in-flight custom site setup state (`pendingCustomSite`), pending All-sites permission completion state (`pendingGeneralSiteAccess`), migration compatibility flag (`shiftNoticeDismissed`), and orphan temporary capture tab IDs cleaned up on startup/tab close. Extension-origin `localStorage` also holds temporary pending-setup fallback flags (`surf-pending-all-sites-activation`, `surf-pending-custom-site`) during browser permission prompts.
- **In-memory cache**: Fetched preview cards are cached transiently in the active tab's memory and cleared when navigating away or closing the tab.

## Limited Use disclosure

The use of information received from Google APIs will adhere to the Chrome Web Store User Data Policy, including the Limited Use requirements. Surf uses access to browsing activity and website content only to provide or improve its user-facing preview and image-inspection features. It does not use or transfer that data for advertising, profiling, creditworthiness, sale, or any purpose unrelated to those features.

## Permissions explained

- **`storage`**: Saves your preferences.
- **`activeTab`**: Reads the current tab URL when you open Surf settings so you can toggle Surf on that site.
- **`clipboardWrite`**: Copies a preview's destination link only when you choose **Copy link**.
- **Built-in curated site host matching**: Surf injects its content script at install on the default-enabled providers—Radiopaedia, Wikipedia, and The Radiology Assistant. Other providers and custom hosts are activated after site access is granted.
- **`scripting`** and **`https://*/*`** (optional): **This site** and custom-site additions request only that host's HTTPS origins plus `scripting`, once. **All sites** requests broad `https://*/*` plus `scripting`, once. Before requesting access, Surf shows a short panel stating that Surf does not collect personal data and uses this access only to fetch and display previews when you hover a link. The grant also lets Surf run on HTTPS pages, including open tabs, and briefly open an inactive tab to capture a rendered page when needed. Surf reuses an existing grant when the setting is toggled again; turning previews off or removing a site never silently revokes the grant. The site-access keyboard shortcut uses existing access and never opens a permission prompt. All three built-in providers remain available without the optional grant.

## Contact

Questions about this privacy policy or Surf can be sent to [tauri349@gmail.com](mailto:tauri349@gmail.com).
