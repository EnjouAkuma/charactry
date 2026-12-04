# Charactry — Language Files

This folder contains all UI translation files for Charactry.

## How to add a language

1. Copy `en.json` and rename it to your language code (e.g. `nl.json`, `pl.json`, `sv.json`).
2. Translate every **value** in the file. Do **not** change the keys.
3. Update the `_meta` block at the top:
   - `language`: Full language name in English (e.g. `"German"`)
   - `nativeName`: Full name in the native language (e.g. `"Deutsch"`)
   - `code`: ISO 639-1 code (e.g. `"de"`). Use `pt-br` style for regional variants.
   - `flag`: Flag emoji for the language's country
   - `author`: Your name or handle
4. Add the language option to `index.html` in the settings language dropdown (and to `web/tools` sync list if you host the web build).
5. Add the new code + display string to the `languageOptions` block in **all** existing `.json` files so the dropdown label shows correctly in every language.

## Available languages

| File | Language | Native name | Author | Status |
|---|---|---|---|---|
| en.json | English | English | Yuuma Akira | ✅ Complete |
| ja.json | Japanese | 日本語 | 明優真 | ✅ Complete |
| zh.json | Chinese (Simplified) | 中文简体 | 明優真 | ✅ Complete |
| zh-tw.json | Chinese (Traditional, Taiwan) | 中文繁體 | 明優真 | ✅ Complete |
| yue.json | Cantonese | 粵語 | 明優真 | ✅ Complete |
| ko.json | Korean | 한국어 | 명우진 | ✅ Complete |
| es-es.json | Spanish (Spain) | Español – España | Community | ✅ Complete |
| es-mx.json | Spanish (Mexico) | Español – México | Community | ✅ Complete |
| fr.json | French | Français | Yuuma Akira | ✅ Complete |
| pt-br.json | Portuguese (Brazil) | Português BR | Yuuma Akira | ✅ Complete |
| pt.json | Portuguese (Portugal) | Português – Portugal | Community | ✅ Complete |
| de.json | German | Deutsch | — | ✅ Complete |
| it.json | Italian | Italiano | Community | ✅ Complete |
| ru.json | Russian | Русский | Yuuma Akira | ✅ Complete |
| tl.json | Filipino (Tagalog) | Filipino | Community | ✅ Complete |
| vi.json | Vietnamese | Tiếng Việt | Community | ✅ Complete |♡