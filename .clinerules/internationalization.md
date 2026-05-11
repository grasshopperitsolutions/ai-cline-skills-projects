## Brief overview
This rule captures the preferred approach for implementing internationalization (i18n) in web projects.

## i18n setup
- Every new web project must include localization support using a suitable i18n library (e.g., `react-i18next` for React projects).
- Locale files must be stored in a dedicated `src/locales/` directory.
- A US English locale file (`src/locales/en-US.json`) must always be created as the default/fallback locale.
- Translation keys should use dot notation (e.g., `common.save`, `auth.welcome`, `home.title`) for consistent organization.
- All user-facing text strings must use translation keys rather than hardcoded text, including placeholder attributes, aria-labels, and alt text.
- When adding or modifying a translation key in any locale file, always review all other locale files to ensure every key is present and up to date across all supported languages.
