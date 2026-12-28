# Hardtack books

Small offline books for [Hardtack](https://oxdev.net/hardtack), a survival kit app that works without internet. The app downloads them by itself. They are plain ZIM files, so [Kiwix](https://kiwix.org) opens them too.

The articles come from Wikipedia, picked for emergencies: first aid, water, food, shelter, repairs. Footnotes and web links are left out.

| Language | Book | Title | Articles | Size |
|---|---|---|---|---|
| Arabic | survival | موسوعة النجاة | 1,325 | 55 MB |
| Chinese (Simplified) | survival | 生存百科 | 1,332 | 61 MB |
| Chinese (Traditional) | survival | 求生百科 | 1,332 | 61 MB |
| Dutch | medicine | Medische encyclopedie | 3,491 | 49 MB |
| Dutch | survival | Encyclopedie voor noodgevallen | 1,347 | 55 MB |
| English | survival | Survival encyclopedia | 1,585 | 113 MB |
| French | survival | Encyclopédie de survie | 1,464 | 96 MB |
| German | survival | Überlebenslexikon | 1,426 | 80 MB |
| Hindi | survival | सर्वाइवल विश्वकोश | 865 | 25 MB |
| Italian | survival | Enciclopedia di sopravvivenza | 1,351 | 57 MB |
| Japanese | survival | サバイバル百科事典 | 1,391 | 66 MB |
| Korean | medicine | 의학 백과 | 2,843 | 53 MB |
| Korean | survival | 생존 백과 | 1,334 | 44 MB |
| Polish | medicine | Encyklopedia medyczna | 3,755 | 52 MB |
| Polish | survival | Encyklopedia przetrwania | 1,249 | 40 MB |
| Portuguese | survival | Enciclopédia de sobrevivência | 1,312 | 55 MB |
| Russian | survival | Энциклопедия выживания | 1,431 | 75 MB |
| Spanish | survival | Enciclopedia de supervivencia | 1,475 | 78 MB |
| Turkish | medicine | Tıp ansiklopedisi | 2,729 | 39 MB |
| Turkish | survival | Hayatta kalma ansiklopedisi | 1,185 | 39 MB |

Download them from [Releases](https://github.com/0xProbabillity/hardtack-books/releases).

## Plant names

`Hardtack.plants` is the download behind “Name a plant”: the app looks at a photo of a plant and says what it could be. It works without internet, and the photo stays on the phone.

It holds two things in one file:

- the picture part of [BioCLIP 2](https://huggingface.co/imageomics/bioclip-2) by the Imageomics Institute, made smaller (MIT license)
- a list of more than 240,000 plants, with common names in 16 languages from [Wikidata](https://www.wikidata.org) (CC0)

In our test with 722 photos the first name was right 6 times out of 10. When the app said “Most likely”, it was right 9 times out of 10. **So it is a guess, never proof.** Many poisonous plants look like safe ones. Never eat or use a plant because of this answer. The app does not name mushrooms.

## For information only

This is not medical advice. The articles are written by volunteers and can be wrong or out of date. You alone are responsible for what you do with them.

## License

Text: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), by the authors of Wikipedia. Every page links to its article, where the authors are listed. Pictures come from Wikipedia and Wikimedia Commons and keep their own licenses, shown on their pages there.

Not affiliated with the Wikimedia Foundation or Kiwix.
