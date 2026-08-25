# Privacy Policy — TurboThread

**Effective date:** 2026-08-25  
**Chrome Web Store item:** `hfbiicpfmdlgddbkhjfbjpiefdbjdaeb`

This is the public privacy policy for **TurboThread — AI Chat Performance Optimizer** (Arabic product identity: **TurboThread — محسّن أداء محادثات AI**), a local-first Chrome extension. Version `0.4.1` currently supports ChatGPT at `https://chatgpt.com/*`.

## Data collection

TurboThread does **not** collect, transmit, sell, rent, or share personal data, browsing history, conversation content, prompts, responses, account information, credentials, cookies, authentication tokens, or analytics.

TurboThread does not operate a remote analytics, telemetry, advertising, login, licensing, or data-collection service.

## Local page processing

To provide its single purpose, TurboThread runs on `https://chatgpt.com/*` and locally observes structural page information needed to apply reversible rendering optimizations, such as mounted conversation-turn elements, code/pre elements, DOM counts, and local runtime state.

This processing occurs inside the user's browser. TurboThread does not read, persist, or transmit the text of ChatGPT conversations for its production functionality. It does not intercept message-send requests and does not modify ChatGPT server-side conversation history.

## Local storage

TurboThread uses Chrome's `storage` permission only to save local user preferences and local safety/fallback state required for extension operation. These settings remain in Chrome extension storage and are not transmitted to the developer or third parties.

## Third-party sharing

TurboThread does not sell or share user data with third parties because the extension does not collect or transmit user data.

## Permissions

Version `0.4.1` requests only:

- `storage` — to persist local extension settings and safety state;
- host access to `https://chatgpt.com/*` — to run browser-side optimization logic on the currently supported site.

No broader host access is requested.

## Remote code and external services

TurboThread does not execute remote code and does not depend on an external backend for its production functionality.

## Future platform support

TurboThread is intentionally platform-neutral as a product identity. Future versions may add support for additional AI chat websites. Any additional host permission, supported-site disclosure, or data-practice change must be reviewed and disclosed before that version is distributed.

## Changes to this policy

If a future version changes its data practices, this policy and the Chrome Web Store privacy disclosures will be updated before that version is distributed.

## Contact and support

Public support and issue tracker:

https://github.com/ankarawi-org/chatgpt-performance-manager-public/issues

TurboThread is an independent project and is not affiliated with or endorsed by OpenAI or any supported AI platform provider.

---

## ملخص الخصوصية بالعربية

TurboThread يعمل محليًا داخل المتصفح. الإصدار `0.4.1` يعمل حاليًا على `https://chatgpt.com/*` فقط. لا يجمع محتوى المحادثات أو المطالبات أو الردود أو بيانات الحساب أو كلمات المرور أو ملفات تعريف الارتباط أو رموز المصادقة، ولا يرسلها إلى المطور أو إلى أطراف ثالثة. لا يستخدم تحليلات أو تتبعًا أو إعلانات أو خادمًا خارجيًا أو كودًا بعيدًا. تُستخدم صلاحية `storage` فقط لحفظ الإعدادات وحالة الأمان محليًا داخل Chrome.