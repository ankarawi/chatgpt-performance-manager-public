# Privacy Policy — ChatGPT Performance Manager

Effective date: 2026-08-21

ChatGPT Performance Manager is a local-first Chrome extension that applies reversible browser rendering hints to ChatGPT pages to reduce browser-side rendering pressure in long conversations.

## Data collection

ChatGPT Performance Manager does not collect, transmit, sell, rent, or share personal data, browsing history, conversation content, prompts, responses, account information, credentials, cookies, authentication tokens, or analytics.

The extension does not operate a remote analytics, telemetry, advertising, login, licensing, or data-collection service.

## Local page processing

To provide its single purpose, the extension runs only on `https://chatgpt.com/*` and locally observes structural page information needed to apply rendering optimizations, such as mounted conversation-turn elements, code/pre elements, DOM counts, and runtime state. This processing occurs inside the user's browser.

The extension does not read, persist, or transmit the text of ChatGPT conversations for its production functionality. It does not intercept message-send requests or modify ChatGPT server-side conversation history.

## Local storage

The extension uses Chrome's `storage` permission only to save local user preferences and local safety/fallback state required for extension operation. These settings remain in Chrome extension storage and are not transmitted to the developer or third parties.

## Third-party sharing

No user data is sold or shared with third parties by the extension because the extension does not collect or transmit user data.

## Security and permissions

The extension requests only:

- `storage` — to persist local extension settings and safety state;
- host access to `https://chatgpt.com/*` — to run its browser-side optimization logic on the site it is designed to optimize.

No broader host access is requested.

## Changes

If a future version changes its data practices, this policy and the Chrome Web Store privacy disclosures must be updated before that version is distributed.

## Contact and source

Public project information and issue tracker:
https://github.com/ankarawi-org/chatgpt-performance-manager-public/issues

This extension is an independent project and is not affiliated with or endorsed by OpenAI.
