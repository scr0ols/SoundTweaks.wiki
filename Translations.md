# Translations

SoundTweaks ships with built-in translations for 19 languages. The game automatically uses the correct translation based on your in-game language setting. No extra setup is needed.

---

## Supported languages

| Flag | Language | Locale code |
|:---:|---|:---:|
| ![US](https://raw.githubusercontent.com/stevenrskelton/flag-icon/master/png/16/country-4x3/us.png) | English (US) (*base language*) | `en_us` |
| ![DE](https://raw.githubusercontent.com/stevenrskelton/flag-icon/master/png/16/country-4x3/de.png) | German | `de_de` |
| ![ES](https://raw.githubusercontent.com/stevenrskelton/flag-icon/master/png/16/country-4x3/es.png) | Spanish (Spain) | `es_es` |
| ![MX](https://raw.githubusercontent.com/stevenrskelton/flag-icon/master/png/16/country-4x3/mx.png) | Spanish (Mexico) | `es_mx` |
| ![FR](https://raw.githubusercontent.com/stevenrskelton/flag-icon/master/png/16/country-4x3/fr.png) | French | `fr_fr` |
| ![ID](https://raw.githubusercontent.com/stevenrskelton/flag-icon/master/png/16/country-4x3/id.png) | Indonesian | `id_id` |
| ![IT](https://raw.githubusercontent.com/stevenrskelton/flag-icon/master/png/16/country-4x3/it.png) | Italian | `it_it` |
| ![JP](https://raw.githubusercontent.com/stevenrskelton/flag-icon/master/png/16/country-4x3/jp.png) | Japanese | `ja_jp` |
| ![KR](https://raw.githubusercontent.com/stevenrskelton/flag-icon/master/png/16/country-4x3/kr.png) | Korean | `ko_kr` |
| ![NL](https://raw.githubusercontent.com/stevenrskelton/flag-icon/master/png/16/country-4x3/nl.png) | Dutch | `nl_nl` |
| ![PL](https://raw.githubusercontent.com/stevenrskelton/flag-icon/master/png/16/country-4x3/pl.png) | Polish | `pl_pl` |
| ![BR](https://raw.githubusercontent.com/stevenrskelton/flag-icon/master/png/16/country-4x3/br.png) | Portuguese (Brazil) | `pt_br` |
| ![PT](https://raw.githubusercontent.com/stevenrskelton/flag-icon/master/png/16/country-4x3/pt.png) | Portuguese (Portugal) | `pt_pt` |
| ![RU](https://raw.githubusercontent.com/stevenrskelton/flag-icon/master/png/16/country-4x3/ru.png) | Russian | `ru_ru` |
| ![TR](https://raw.githubusercontent.com/stevenrskelton/flag-icon/master/png/16/country-4x3/tr.png) | Turkish | `tr_tr` |
| ![UA](https://raw.githubusercontent.com/stevenrskelton/flag-icon/master/png/16/country-4x3/ua.png) | Ukrainian | `uk_ua` |
| ![CN](https://raw.githubusercontent.com/stevenrskelton/flag-icon/master/png/16/country-4x3/cn.png) | Chinese (Simplified) | `zh_cn` |
| ![TW](https://raw.githubusercontent.com/stevenrskelton/flag-icon/master/png/16/country-4x3/tw.png) | Chinese (Traditional) | `zh_tw` |
| 🏴‍☠️ | Pirate English | `en_pt` |

---

## Contributing a translation

Translation files are plain JSON located at:

```
common/src/main/resources/assets/soundtweaks/lang/<locale>.json
```

Each key maps a translation key to its localised string. The `en_us.json` file is the reference: all keys in that file should be present in every other translation.

**To add or improve a translation:**

1. Fork the repository
2. Copy `en_us.json` into a new file named `<locale>.json` (using the standard [Minecraft locale code](https://minecraft.wiki/w/Language))
3. Translate each value, but do not change the keys
4. Open a pull request against the repository's default branch (`main`)

If your language is already listed above but has missing or incorrect strings, the same process applies: just edit the existing file.

You can also open a [Discussion](https://github.com/scr0ols/SoundTweaks/discussions) to request a translation for a specific language if you'd prefer not to contribute directly.
