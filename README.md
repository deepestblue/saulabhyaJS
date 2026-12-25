# SaulabhyaJS

[![GitHub release (latest SemVer including pre‐releases)](https://img.shields.io/github/v/release/deepestblue/SaulabhyaJS?include_prereleases&sort=semver&style=for-the-badge)](https://github.com/deepestblue/SaulabhyaJS/releases) [![Licence: AGPL‐3.0](https://img.shields.io/github/license/deepestblue/SaulabhyaJS?label=LICENCE&style=for-the-badge)](https://www.gnu.org/licenses/agpl-3.0.en.html) [![GitHub issues](https://img.shields.io/github/issues/deepestblue/SaulabhyaJS?style=for-the-badge)](https://github.com/deepestblue/SaulabhyaJS/issues)

SaulabhyaJS is a Javascript transliteration library for Sanskrit and Tamil text to and from Brahmic scripts and the ISO‐15919 Latin transliteration scheme.

## Features

SaulabhyaJS Supports the following language/script combinations:

| Language |      Script     | ISO‐15924 code |
|:--------:|:---------------:|:--------------:|
|   Tamil  |      Tamil      |      Taml      |
|   Tamil  |    Malayalam    |      Mlym      |
|   Tamil  |     Kannada     |      Knda      |
|   Tamil  |      Telugu     |      Telu      |
|   Tamil  | ISO‐15919 Latin |      Latn      |
| Sanskrit |     Grantha     |      Gran      |
| Sanskrit |    Devanagari   |      Deva      |
| Sanskrit | ISO‐15919 Latin |      Latn      |

* Supports traditional Tamil/Malayalam numbers (not based on the place value system).
* Supports Yajurvedic and Samavedic accent marks for Sanskrit.
* Supports some commonly used Western punctuation marks (comma, question mark, exclamation mark, double quotes and full stop) for Tamil text.
* Supports some traditional symbols and signs for both Sanskrit and Tamil text. [If you find anything missing, please create an issue.]
* Outputs NFC text for Brahmic and NFD text for ISO‐15919.
    * NFD for Brahmic can result in stray characters like U+0BD7, the so‐called Tamil AU Length Mark, which is unattested in practice and is confusingly spurious. So we always output NFC for Brahmic.
    * NFC for ISO‐15919 can result in select diacritic marks being composed with the base character whereas others may not (because of the lack of such pre‐composed characters). This could result in rendering differences across different diacritic mark × base character combinations. So we always output NFD for ISO‐15919.

## Usage

SaulabhyaJS is available as an ES module. The easiest way to get SaulabhyaJS in the browser is through jsDelivr. Simply

    import { transliterate } from "https://cdn.jsdelivr.net/gh/deepestblue/SaulabhyaJS@latest/src/saulabhya.min.js";

In Node or in an app with a build tool such as Vite, install it from GitHub instead, naming a [release tag](https://github.com/deepestblue/SaulabhyaJS/releases):

    npm install github:deepestblue/SaulabhyaJS#<tag>

and import it by name:

    import { transliterate } from "saulabhyajs";

Either way, use it like:

    const sourceText = "சௌலப்பியம் எனும் இது ஓர் எழுத்து பெயர்ப்புக் கருவி."; // Valid tam text in Tamil script.
    const transliteratedLatinText = transliterate("Taml", "Latn", sourceText,); // The above source text in Latin script (ISO‐15919 transliteration format).
    const transliteratedTeluguText = transliterate("Taml", "Telu", sourceText,); // The above source text in Telugu script.

As above, `transliterate` takes as its 3rd parameter the source text and returns the transliterated text. The first two parameters represent the source and target scripts as [ISO‐15924 codes](https://en.wikipedia.org/wiki/ISO_15924).

Optionally, `transliterate` also takes an `options` parameter. The supported options are below:

* a string `vedicAccents`, which determines whether Sanskrit text should be interpreted as including Vedic accents, i.e. does the text represent `cls` or `vsn`, and which Vedaʼs accent marks it uses. Leave it out for `cls` text, in which accent marks are invalid. The supported values are:
    * `"yajurveda"`, for Yajurvedic accent marks. An unmarked Brahmic letter is udatta, and an unmarked ISO‐15919 Latin letter is anudatta: `𑌹𑌿` in Grantha is `hí` in ISO‐15919 Latin, and `hi` in ISO‐15919 Latin is `𑌹𑌿॒` in Grantha.
    * `"samaveda"`, for Samavedic accent marks, which are numerals and letters. A letter without a mark has no accent to spell out, so it stays unmarked in every script: `𑌹𑌿` in Grantha is `hi` in ISO‐15919 Latin, and vice versa.

  Each value accepts only its own Vedaʼs accent marks, so split text that mixes the two into separate calls. Use it as follows:

      const sourceText = "𑍐 𑌶𑌾𑌨𑍍𑌤𑌿॒𑌶𑍍𑌶𑌾𑌨𑍍𑌤𑌿॒𑌶𑍍𑌶𑌾𑌨𑍍𑌤𑌿᳴𑌃 ।"; // Valid Yajurvedic text in Grantha script.
      const transliteratedLatinText = transliterate("Gran", "Latn", sourceText, { vedicAccents: "yajurveda", },); // The above source text in Latin script (ISO‐15919 transliteration format).
      const transliteratedDevanagariText = transliterate("Gran", "Deva", sourceText, { vedicAccents: "yajurveda", },); // The above source text in Devanagari script.

      const samavedicSourceText = "𑌨𑌿𑍧 𑌹𑍋𑌤𑌾𑍨𑍦 𑌸𑌤𑍍𑌸𑌿 𑌬𑍩𑌰𑍍𑌹𑌿𑍧𑌷𑌿𑍨 ॥"; // Valid Samavedic text in Grantha script.
      const samavedicLatinText = transliterate("Gran", "Latn", samavedicSourceText, { vedicAccents: "samaveda", },); // ni¹ hōtā²⁰ satsi ba³rhi¹ṣi² ॥

* a boolean `modifiedISO15919ForTam`, which determines whether Tamil text in ISO‐15919 should be the format as defined by ISO, or a modified format the author prefers. In the modified format,
    * `ṯ` is used for the alveolar stop instead of `ṟ`, in parallel to `ṭ` for the retroflex stop and `t` for the dental (and in parallel to `ṉ` for the alveolar nasal).
    * `ṛ` is used for the retroflex approximant instead of `ḻ`, in parallel to `r` (often pronounced as an alveolar approximant), and eschewing any `l` variant, which are used for liquids.
    * `ḻ` is used for the alveolar liquid, to distinguish it from the Indo‐Aryan dental liquid `l` (and in correspondence with the underscore diacritic in other alveolars).

* a boolean `enableDiphthongsInTamil`, which determines whether Tamil text includes the diphthong letters ஐ and ஔ (and dependent marks ை and ௌ). The default is `true`. When `false`, those Brahmic characters are rejected; Latin `ai` and `au` are read as two vowels; and the hiatus separator `:` is not valid in Latin. Use it as follows:

      const transliteratedTamlText = transliterate("Latn", "Taml", "kai", { enableDiphthongsInTamil: false, },); // கஇ, not கை

* a string `omInISO15919`, which determines which Latin character is used for Om in ISO‐15919 to map against 𑍐 in Grantha, ௐ in Tamil and ॐ in Devanagari. The default is `Ω` (chosen because itʼs the symbol for “ohm”). Use the option as follows:

      const transliteratedLatinText = transliterate("Gran", "Latn", "𑍐 …", { omInISO15919: "🕉", },);
      const transliteratedGranthaText = transliterate("Latn", "Gran", "🕉 …", { omInISO15919: "🕉", },);

## Contributing

* Run tests via `npm test`. Set `PUPPETEER_EXECUTABLE_PATH` to your system Chrome as needed.
* Lint with `npm run lint`.
* Coverage: `npm run coverage` generates text summary. Coverage data is stored in `.nyc_output/`.
* When changing the public API, update the TypeScript declarations in `src/saulabhya.d.ts` to match.
* To release a new version:
    1. Set `version` in `package.json` to the new version, and commit that change on its own with the message `v<version>`, such as `v0.8.4`.
    2. Tag that commit with `git tag v<version>`.
    3. Push the commit and the tag with `git push origin main v<version>`.
    4. Create the release with `gh release create v<version> --repo deepestblue/saulabhyaJS --verify-tag --title v<version> --notes "TBD"`.
    5. Edit the release on GitHub, replacing `TBD` with a short summary of what changed for users and a “Full Changelog” link.

## History

SaulabhyaJS is a modernised and significantly enhanced JavaScript‐port of [SaulabhyaPerl](https://github.com/deepestblue/SaulabhyaPerl). I originally wrote SaulabhyaPerl circa 2007 as part of an abortive attempt to view music lyrics in the script of my choice.

In 2010, when I started blogging on blogspot, I was able to use [translipi](https://github.com/srikanthsubra/translipi) and its blogspot widget on my blog. Sometime in 2018, it looks like Google quietly removed support for blogspot widgets (breaking my blog). My pull‐request for Grantha support in translipi also has been stale for years now, confirming that translipi is now dead.

So I decided to port my old code to JavaScript. Originally included as part of my blog, it is now split out into its own library.

## Licence

[AGPL‐3.0](https://www.gnu.org/licenses/agpl-3.0.en.html) © Ambarish Sridharanarayanan
