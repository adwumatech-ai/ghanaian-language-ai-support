# Ghanaian Language AI Support Tracker

Which AI services and models support **Twi, Fante, Ewe and Ga**? This dataset records what 32 services and models publish about each of the four languages, across **speech recognition, translation, text-to-speech and chat**, with the licence or type of access, a link to the provider's own page and the date it was checked.

Browsable version, with notes on every row: https://adwumatech.ai/blog/ghanaian-language-ai-support-tracker

## Files

| File | Contents |
| --- | --- |
| `ghanaian-language-ai-support.csv` | One row per service and capability (32 rows) |
| `ghanaian-language-ai-support.json` | The same rows, the language codes and field notes |
| `ghanaian-language-codes.csv` | ISO 639-1, 639-2 and 639-3 codes for Akan, Twi, Fante, Ewe, Ga and Dagbani |

## Columns

| Column | What it holds |
| --- | --- |
| `capability` | `speech_recognition`, `translation`, `text_to_speech` or `chat` |
| `system` | The service or model, as the provider names it |
| `provider` | The company or project behind it |
| `kind` | `API`, `Open model`, or both |
| `twi`, `fante`, `ewe`, `ga` | What the provider publishes for that language, in its own terms |
| `licence_or_access` | Paid API, or the licence of the open weights |
| `source_url` | The provider's page that was checked |
| `checked_on` | The date it was checked |
| `guide_url` | The guide that explains the row |

The language columns keep the provider's wording. "Through Akan" means the model covers Akan without separating Twi from Fante. "Not listed" means the provider's language list leaves the language out. "Not tested" means the provider publishes no test for it. "No list" means the provider gives a count of languages without naming them.

## Summary

| Capability | Rows | Cover all four languages |
| --- | --- | --- |
| Speech recognition | 10 | GhanaNLP Khaya, KhayaAI DONDO |
| Translation | 7 | GhanaNLP Khaya |
| Text-to-speech | 7 | GhanaNLP Khaya |
| Chat | 8 | None |

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may copy, change and use the data, including commercially, with credit to AdwumaTech AI.

## How to cite

AdwumaTech AI (2026). *Ghanaian Language AI Support Tracker* (version 2026-12-27). https://adwumatech.ai/blog/ghanaian-language-ai-support-tracker

See also `CITATION.cff`.

## Corrections

Providers add and remove languages without notice. Open an issue with the provider's page, or email info@adwumatech.ai.

Maintained by [AdwumaTech AI](https://adwumatech.ai), Accra, Ghana.
