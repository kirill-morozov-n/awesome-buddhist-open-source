# Awesome Buddhist Open Source [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Open-source software, open data and tools for Buddhist texts, languages and practice.

This list collects code and datasets for working with the Buddhist canons in Pāḷi, Chinese, Tibetan and Sanskrit: text corpora, dictionaries, readers, language tools, translation platforms, calendars and practice tools. Every entry has public source code or data. Teachings, talks and general websites are out of scope; for those, see the related lists at the end. Licences vary, and some projects use non-commercial Creative Commons licences or have no licence file; this is noted in the description, so check the licence before reusing code or data.

## Contents

- [Canon and Text Corpora](#canon-and-text-corpora)
  - [Pāḷi](#pāḷi)
  - [Chinese](#chinese)
  - [Tibetan](#tibetan)
  - [Sanskrit and Multilingual](#sanskrit-and-multilingual)
- [Dictionaries and Lexicons](#dictionaries-and-lexicons)
- [Readers and Apps](#readers-and-apps)
  - [Web](#web)
  - [Desktop](#desktop)
  - [Mobile](#mobile)
  - [Extensions and Plugins](#extensions-and-plugins)
- [Language Tools](#language-tools)
  - [Transliteration](#transliteration)
  - [NLP and Search](#nlp-and-search)
  - [OCR and Text Conversion](#ocr-and-text-conversion)
- [Translation and Editing](#translation-and-editing)
- [Calendars](#calendars)
- [Meditation and Practice](#meditation-and-practice)
- [Study and Learning](#study-and-learning)
- [Datasets and APIs](#datasets-and-apis)
- [Fonts](#fonts)

## Canon and Text Corpora

### Pāḷi

- [SuttaCentral Bilara Data](https://github.com/suttacentral/bilara-data) - Segmented root texts of the early Buddhist texts and their translations in JSON, maintained with Bilara; translations are dedicated to the public domain.
- [SuttaCentral Editions](https://github.com/suttacentral/editions) - Generated HTML, EPUB and PDF editions of SuttaCentral translations.
- [Tipiṭaka XML (VRI)](https://github.com/VipassanaTech/tipitaka-xml) - Chaṭṭha Saṅgāyana Tipiṭaka with commentaries and sub-commentaries as XML in many scripts, from the Vipassana Research Institute. Free for non-commercial use with attribution.

### Chinese

- [CBETA Metadata](https://github.com/DILA-edu/cbeta-metadata) - Catalogues, categories, missing-character (gaiji) data, authors, translators and dynasties for the CBETA corpus.
- [CBETA XML P5](https://github.com/cbeta-org/xml-p5) - Official CBETA edition of the Chinese Buddhist canon (Taishō, Xuzangjing and other collections) in TEI P5 XML. CC BY-NC-SA 4.0 unless noted otherwise.

### Tibetan

- [84000 TEI Data](https://github.com/84000/data-tei) - TEI XML of 84000's English translations from the Kangyur and Tengyur. CC BY-NC-ND 3.0.
- [OpenPecha Data](https://github.com/OpenPecha-Data) - Organisation hosting thousands of Tibetan e-texts with layered annotations in OpenPecha Format, one repository per text. No licence file in the repositories checked.

### Sanskrit and Multilingual

- [Ambuda](https://github.com/ambuda-org/ambuda) - Online Sanskrit library with a reader, dictionaries and a proofreading workflow, covering Buddhist, Hindu and Jain works (Python).
- [FoJin](https://github.com/xr843/fojin) - Platform aggregating Buddhist texts from many open sources, with full-text and cross-canon search over Chinese, Pāḷi, Sanskrit and Tibetan, an API and LLM-based question answering (Python).
- [SuttaCentral Data](https://github.com/suttacentral/sc-data) - Texts, parallels, structure and metadata behind SuttaCentral, including Pāḷi, Chinese, Sanskrit and Tibetan sources. No licence file.

*Inactive but still useful:* [Classical Tibetan Corpus](https://github.com/tibetan-nlp/classical-tibetan-corpus) (linguistically annotated Classical Tibetan texts, CC BY 4.0, last updated 2021), [Derge Tengyur](https://github.com/Esukhia/derge-tengyur) (public-domain e-text, last updated 2021).

## Dictionaries and Lexicons

- [Cologne Digital Sanskrit Dictionaries](https://github.com/sanskrit-lexicon/csl-orig) - Source data of the Cologne Sanskrit dictionaries, including Edgerton's Buddhist Hybrid Sanskrit Dictionary and Monier-Williams.
- [Dharmamitra StarDict Dictionaries](https://github.com/dharmamitra/dharmamitra-stardict-dictionaries) - Sanskrit, Tibetan, Pāḷi and Buddhist Chinese lexicons generated from parallel texts, in StarDict format. CC BY-SA 4.0.
- [Digital Pāḷi Dictionary](https://github.com/digitalpalidictionary/dpd-db) - Pāḷi-English dictionary database with grammar, roots, compounds and deconstructions, exported for GoldenDict, DictTango, Kindle, Kobo and the web (Python). CC BY-NC-SA 4.0.
- [DPD App](https://github.com/digitalpalidictionary/dpd-flutter-app) - Offline Digital Pāḷi Dictionary app for Android (Flutter).
- [MS-DPD](https://github.com/sc-voice/ms-dpd) - JavaScript library for multilingual Digital Pāḷi Dictionary lookups on the early Buddhist texts of SuttaCentral. Non-commercial licence.
- [Tibetan Translator](https://github.com/jerefrer/tibetan-translator) - Offline lookup of Tibetan terms in Unicode or Wylie across more than 60 dictionaries, for desktop and mobile (Tauri).
- [Tibetan-English-Sanskrit Dictionary](https://github.com/christiansteinert/tibetan-dictionary) - Dictionary web app and Android app that searches many Tibetan dictionaries at once. Code under GPL; dictionary data belongs to its authors.

*Inactive but still useful:* [paligo](https://github.com/siongui/paligo) (Pāḷi dictionary and Tipiṭaka web app, last updated 2023).

## Readers and Apps

### Web

- [CBETA Reader 2](https://github.com/MrMYHuang/cbetar2) - Unofficial CBETA reader with full-text search, bookmarks, offline reading, text-to-speech and Buddhist dictionary lookup, available as a PWA (TypeScript).
- [Dhamma.Gift](https://github.com/dhammagift/dg-php) - Search engine and reader for Pāḷi suttas and Vinaya with voice playback, available as a website and PWA.
- [HH Suttas](https://github.com/bkhpanigha/hh-suttas) - Hillside Hermitage sutta translations as an offline-capable web app with search, bookmarks and glossary. Code under the Unlicense, translations CC BY-NC-SA 4.0.
- [NTI Reader](https://github.com/alexamies/buddhist-dictionary) - Chinese Buddhist text reader with the Taishō canon and an embedded Chinese-English Buddhist dictionary.
- [SuttaCentral](https://github.com/suttacentral/suttacentral) - Website and API for early Buddhist texts with parallels and translations in many languages (Python, Lit, ArangoDB).
- [SuttaCentral Static](https://github.com/benmneb/suttacentral-static) - Lightweight alternative frontend for SuttaCentral.
- [SuttaCentral Voice](https://github.com/sc-voice/sc-voice) - Web app that reads suttas aloud in Pāḷi and translation using speech synthesis.
- [Tipitaka.lk](https://github.com/pathnirvana/tipitaka.lk) - Buddha Jayanthi Tipiṭaka in Pāḷi and Sinhala with commentaries, as a website and offline desktop and mobile apps. Texts CC BY-ND 4.0.

### Desktop

- [CBETA Explorer](https://github.com/Yuanuo/cbeta-explorer) - Desktop app for reading, annotating and searching CBETA texts offline (JavaFX).
- [CST Reader](https://github.com/fsnow/cst) - Cross-platform Chaṭṭha Saṅgāyana Tipiṭaka reader showing the Pāḷi text in 15 scripts with search and built-in dictionaries (.NET, Avalonia). No licence file.
- [Pāli Platform](https://github.com/bhaddacak/paliplatform) - Desktop application for Pāḷi studies with a Tipiṭaka reader, dictionaries including DPD, grammar tools and full-text search (Java, JavaFX).
- [Read Zen](https://github.com/Fabulu/ReadZen) - Desktop and web workbench for reading, translating and comparing Chinese Chan/Zen texts from CBETA and the OpenZen corpus (.NET, Avalonia).
- [Simsapa](https://github.com/simsapa/simsapa) - Sutta reader and Pāḷi dictionary with full-text search, declension matching and side-by-side translations for Linux, macOS and Windows (Rust).

### Mobile

- [Buddha Quotes](https://github.com/russellbanks/BuddhaQuotes) - Android app with quotes attributed to the Buddha, available on F-Droid (Kotlin).
- [ePitaka](https://github.com/dhammanana/epitaka_app) - Offline Tipiṭaka reader with sentence-level parallel translations and dictionary lookup for mobile and desktop (Flutter). CC BY-NC 4.0.
- [Pariyatti](https://github.com/pariyatti/mobile-app) - Mobile app with daily Words of the Buddha, Pāḷi Word of the Day and Dhamma verses by S. N. Goenka (Flutter).
- [Tipitaka Pali Reader](https://github.com/bksubhuti/tipitaka-pali-reader) - Pāḷi Tipiṭaka reader with built-in dictionaries for Android, iOS, Linux, macOS and Windows (Flutter). No licence file.

### Extensions and Plugins

- [Dharmamitra for Emacs](https://github.com/dharmamitra/dharmamitra-emacs) - Emacs package for translating and grammatically analysing Sanskrit, Pāḷi, Tibetan and Chinese through the Dharmamitra API.
- [DPD for KOReader](https://github.com/digitalpalidictionary/dpd-koreader) - KOReader plugin that shows Digital Pāḷi Dictionary entries for Pāḷi words on e-readers (Lua).

*Inactive but still useful:* [Digital Pāli Reader](https://github.com/digitalpalireader/digitalpalireader) (Pāḷi reading and study web app, CC BY-NC-SA 4.0, last updated 2023), [Simsapa Extensions and Plugins](https://github.com/simsapa/simsapa-extensions-and-plugins) (Firefox, Chrome, Obsidian, Emacs and Neovim companions for Simsapa, last updated 2024), [Tibetan Dictionary Chrome Extension](https://github.com/KharagEdition/tibetan_dictionary_chrome_extension) (Tibetan dictionary lookup in Chrome, last updated 2024).

## Language Tools

### Transliteration

- [Aksharamukha](https://github.com/virtualvinodh/aksharamukha) - Converter between Indic and other Asian scripts and romanisation schemes, usable for Pāḷi and Buddhist Sanskrit (Python, Vue). AGPL-3.0.
- [ewts-converter](https://github.com/buda-base/ewts-converter) - Converter between Extended Wylie (EWTS) and Tibetan Unicode (Java).
- [ewts-js](https://github.com/rogerespel/ewts-js) - Converter between Extended Wylie (EWTS) and Tibetan Unicode (JavaScript).
- [indic_transliteration](https://github.com/indic-transliteration/indic_transliteration_py) - Transliteration between Indic scripts and romanisations such as IAST, ISO 15919 and Harvard-Kyoto (Python).
- [pyewts](https://github.com/WeBuddhist/pyewts) - Converter between Tibetan Unicode and Extended Wylie (Python).
- [Sanscript.js](https://github.com/indic-transliteration/sanscript.js) - Transliteration between Indic scripts and romanisation schemes (JavaScript).

### NLP and Search

- [bophono](https://github.com/Esukhia/bophono) - Tibetan phonetics engine that produces IPA and phonetic transcriptions (Python).
- [Botok](https://github.com/WeBuddhist/Botok) - Tibetan word tokenizer with lemmas and part-of-speech tags (Python).
- [lucene-bo](https://github.com/buda-base/lucene-bo) - Lucene analyzer for Tibetan (Java).
- [lucene-sa](https://github.com/buda-base/lucene-sa) - Lucene analyzer for Sanskrit (Java).
- [Monlam AI Web](https://github.com/MonlamAI/monlamai-app-web) - Web interface to Monlam AI's Tibetan machine translation, text-to-speech, speech recognition and OCR models (TypeScript).
- [tibetan-sort-js](https://github.com/buda-base/tibetan-sort-js) - Tibetan Unicode string comparison for dictionary sort order (JavaScript).
- [Vidyut](https://github.com/ambuda-org/vidyut) - Sanskrit language infrastructure for morphology, segmentation, dictionaries and transliteration, with Python bindings (Rust).

### OCR and Text Conversion

- [py-tiblegenc](https://github.com/buda-base/py-tiblegenc) - Converts PDFs that use legacy non-Unicode Tibetan fonts into Unicode text (Python).
- [Tibetan OCR App](https://github.com/buda-base/tibetan-ocr-app) - Offline desktop OCR application for Tibetan texts (Python).
- [Tibetan OCR Training](https://github.com/buda-base/tibetan-ocr-training) - Code for training Tibetan OCR models (Python).

*Inactive but still useful:* [TACL](https://github.com/ajenhl/tacl) (n-gram text analysis of the CBETA corpus, last updated 2023).

## Translation and Editing

- [Bilara](https://github.com/suttacentral/bilara) - Computer-assisted translation web app that SuttaCentral uses to translate Buddhist texts segment by segment (Python, Lit, ArangoDB).
- [Buddhist Text Collation](https://github.com/xr843/Buddhist-Text-Collation) - Workbench for collating Buddhist canonical texts across editions, with punctuation and variant comparison (Python).
- [Elastic Bilara](https://github.com/suttacentral/elastic-bilara) - New Elasticsearch-based version of Bilara for SuttaCentral translations.
- [OpenPecha Toolkit](https://github.com/WeBuddhist/Toolkit) - Tools to create, edit and export texts with standoff annotations in OpenPecha Format (Python).
- [Pydurma](https://github.com/WeBuddhist/Pydurma) - Collation engine with automatic variant selection for producing critical editions (Python).
- [SuttaCentral Publications](https://github.com/suttacentral/publications) - Scripts that build HTML, EPUB and PDF books from SuttaCentral texts (Python).

*Inactive but still useful:* [STITT](https://github.com/nickscottprior/stitt) (Sanskrit-Tibetan interlinear text tool, last updated 2023).

## Calendars

- [Buddhist Sun](https://github.com/bksubhuti/buddhist_sun) - App that shows dawn and solar noon times for monastic practice (Flutter).
- [date-tibetan](https://github.com/hnw/date-tibetan) - Tibetan (Phugpa), Mongolian and Bhutanese calendar calculations (JavaScript).
- [lunar-javascript](https://github.com/6tail/lunar-javascript) - Chinese calendar library with Buddhist calendar (佛历) dates and festivals; the same author maintains ports for Java, Python, TypeScript and other languages.
- [Sati](https://github.com/iitsldev/iit-calendar) - Buddhist calendar and practice companion with Sri Lankan, Myanmar and Thai calendars, dawn and solar noon times and a multi-script chanting book (TypeScript). CC BY-NC 4.0.
- [thai_lunar](https://github.com/ultramcu/thai_lunar.dart) - Thai lunisolar calendar engine with Buddhist holidays and wan phra days (Dart).
- [Tibetan Calendar](https://github.com/CodingWithTashi/tibetan_calendar) - Dart and Flutter API for the Tibetan lunar calendar.
- [tibetan-calendar-temporal](https://github.com/nyamlen/tibetan-calendar-temporal) - Phugpa and Bhutanese calendar engine with observances and moon phases, built on Temporal (JavaScript).
- [upCal](https://github.com/vpnry/upcal) - Myanmar uposatha calendar and dawn time widget for iOS (Scriptable).
- [Zanshin Calendar](https://github.com/Iverlein/Zanshin_Calendar) - Offline Android app with Tibetan (Phugpa) and old Japanese lunar calendars, available on F-Droid (Kotlin).

*Inactive but still useful:* [Splendid Moons](https://github.com/splendidmoons/splendidmoons) (Mahānikāya uposatha moonday calculations in Python, last updated 2023), [Tibetan Buddhist Practice Dates](https://github.com/christiansteinert/TibetanBuddhistPracticeDates) (practice-date calendar in Java, last updated 2021).

## Meditation and Practice

- [Bodhi Timer](https://github.com/yuttadhammo/BodhiTimer) - Minimalist Android countdown timer designed for meditation (Kotlin).
- [Dhammapuja](https://github.com/mark-tutton/dhammapuja) - Theravāda chanting in Pāḷi and English with karaoke-style display.
- [DIPI](https://github.com/VipassanaTech/dipi-web) - Online course registration system for Vipassana meditation centres (PHP).
- [DIPI Dana](https://github.com/VipassanaTech/dana) - Donation receipt system for Vipassana centres that reuses DIPI student data (PHP).
- [ekaTimer](https://github.com/vpnry/ekatimer) - Distraction-free meditation timer (Flutter).
- [Gongke](https://github.com/kyinwind/gongke) - Daily practice tracker for sūtra recitation, mantras and meditation with over 40 sūtras and home-screen widgets, in Chinese (Flutter).
- [Kinh Nhật Tụng](https://github.com/phineas-pta/kinh_nhat_tung) - Vietnamese Mahāyāna daily liturgy in several languages, published as a website.
- [Pāli Chanting](https://github.com/siongui/pali-chanting) - Pāḷi chanting texts published as a static website.
- [SBS Pāḷi-English Recitations](https://github.com/sasanarakkha/pali-english-recitations) - Pāḷi-English chanting book of Sāsanārakkha Buddhist Sanctuary. CC BY-NC-ND 4.0.

## Study and Learning

- [Kaccāyana Grammar](https://github.com/bhaddacak/ksut) - Translation of the grammatical suttas of Kaccāyana's Pāḷi grammar (LaTeX).
- [Open Buddhist University](https://github.com/buddhist-uni/buddhist-uni.github.io) - Source of the Open Buddhist University site with free courses and a curated library of books, papers and talks (Jekyll).
- [Pāli for New Learners](https://github.com/bhaddacak/pnl) - Pāḷi primer for beginners (LaTeX).
- [Pāli Text Reading](https://github.com/bhaddacak/ptr) - Handbook of Pāḷi text reading and translation (LaTeX).

## Datasets and APIs

- [84000 Translation Memory](https://github.com/84000/data-translation-memory) - Tibetan-English translation memory from 84000's canonical translations. CC BY-NC-ND 3.0.
- [BK-EVAL](https://github.com/DILA-edu/BK-EVAL) - Buddhist canon knowledge evaluation dataset from Dharma Drum Institute of Liberal Arts. CC BY-NC-SA 4.0.
- [CBETA API](https://github.com/DILA-edu/cbeta-api) - Source of the CBETA API service for querying the Chinese Buddhist canon (Ruby on Rails). No licence file.
- [DILA Authority Databases](https://github.com/DILA-edu/Authority-Databases) - Buddhist studies authority data on persons, places, times and texts. CC BY-SA 3.0.

## Fonts

- [KhaWa Betsugs Sans](https://github.com/Keedizhang/UmeSansBeta) - Sans-serif Tibetan font based on Ume scripts.
- [Monlam Bodyig](https://github.com/MonlamIT/Tibetan-Font-For-All-Devices) - Tibetan interface font with OpenType shaping for desktop and mobile systems.
- [Muktamsiddham](https://github.com/MihailJP/Muktamsiddham) - Siddhaṃ script font.
- [Tibetan Fonts](https://github.com/WeBuddhist/tibetan-fonts) - Catalogue of open-access Unicode and legacy Tibetan fonts with previews; each font keeps its own licence.

*Inactive but still useful:* [Gāndhārī Unicode Font](https://github.com/gandhariunicode/gandhari_unicode_font) (font for Latin transliteration of Gāndhārī, last updated 2019).

## Related Lists

- [Awesome SuttaCentral](https://github.com/suttacentral/awesome) - Projects built on SuttaCentral data.
- [Awesome Theravada](https://github.com/johnjago/awesome-theravada) - Theravāda teachings, texts and websites.
- [Awesome Tibetan NLP](https://github.com/tibetan-nlp/awesome-tibetan-nlp) - Tibetan natural language processing projects.

## Contributing

Contributions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) first.

