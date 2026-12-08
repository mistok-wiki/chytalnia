# Читальня «Містка»

[English](#in-english)

![Читальня «Містка»](.github/media/hero.jpg)

Поки ми пишемо історії сіл для [«Містка»](https://mistok.wiki), накопичується знання: де шукати документи, як їх читати і як не помилитися. Тут воно зібране для всіх. Беріть і користуйтеся.

## Шукаєте своє село чи родину

- [Де шукати](materials/kanaly.md) - десять архівів і сайтів (FamilySearch, ДАКО, «Реабілітовані історією», старі газети та інші) і де кожен може збити з пантелику.
- [Пастки пошуку](materials/pastky.md) - коли джерело каже про себе неправду, а пошук мовчить замість сказати «немає».
- [Як перевірити написане про своє село](materials/perevirka.md) - три найчастіші помилки і як їх помітити.
- [Покажчики](pokazhchyky/) - у якій справі й на якому аркуші шукати своє село: ревізькі казки 1795-1834 років, «Історія міст і сіл» 1971 року.
- [Тексти старих книжок](teksty/) - 35 томів до 1917 року, у яких можна знайти прізвище чи село звичайним пошуком.
- [Бібліографія](dzherela/) - усі джерела «Містка» одним файлом.
- [Чи можна показати скан](materials/prava-na-skany.md) - що з архівних сканів, газет і книжок можна викласти на свій сайт і як підписати. Не юридична консультація.

## Працюєте з Claude чи іншою мовною моделлю

Скіл - це інструкція, яку модель читає перед роботою. Їх тут чотири:

| | Для чого |
|---|---|
| [**metryky**](skills/metryky/SKILL.md) | прочитати метричну книгу чи акт ЗАГС зі скану |
| [**zvirka**](skills/zvirka/SKILL.md) | перевірити готовий текст проти джерел |
| [**presa**](skills/presa/SKILL.md) | шукати в оцифрованих старих газетах |
| [**rozvidka**](skills/rozvidka/SKILL.md) | розділити пошук між кількома агентами |

Поставити в Claude Code:

```bash
git clone https://github.com/mistok-wiki/chytalnia.git
ln -s "$PWD/chytalnia/skills/metryky" ~/.claude/skills/metryky
```

Так само для решти. Скіли - звичайний текст, тож годяться й для інших інструментів.

Щоб побачити роботу цілком: [одне село від початку до кінця](materials/prohin-sela.md), [як доробляємо вже опубліковане](materials/dozbir.md), [наші виміри](materials/doslidzhennia/), [чому машині поки не можна доручити читати рукопис](skills/metryky/references/htr.md). Приклад результату: [один аркуш, прочитаний скілом](examples/posimeinyi-spysok/).

## Знайшли помилку

Більшість матеріалу зібрав Claude, а я перечитую, що встигаю, тож помилка могла проскочити. Відкрийте issue чи pull request і напишіть, звідки ви знаєте: справа, сторінка, посилання.

Що додалося нового - у [ZMINY.md](ZMINY.md).

Ліцензія [MIT](LICENSE): робіть що завгодно. Єдине прохання - часом згадуйте «Місток» :)

## In English

Here we share what we learn while writing village histories for [Mistok](https://mistok.wiki), a Ukrainian local-history site: where to find archival records, how to read them, and how to check what was written. Everything is in Ukrainian.

- **Looking for your village or family:** [where to search](materials/kanaly.md), [pitfalls](materials/pastky.md), [finding aids](pokazhchyky/), [OCR text of pre-1917 books](teksty/), [bibliography](dzherela/), [can I show this scan](materials/prava-na-skany.md) (Ukrainian law, not legal advice).
- **Working with Claude or another language model:** four skills - [metryky](skills/metryky/SKILL.md) (reading parish registers and civil records from scans), [zvirka](skills/zvirka/SKILL.md) (fact-checking a text against its sources), [presa](skills/presa/SKILL.md) (searching digitized old newspapers), [rozvidka](skills/rozvidka/SKILL.md) (splitting research across parallel agents). They are plain Markdown, so any tool can use them.

Most of this was gathered by Claude and reviewed by me as far as I can reach, so mistakes may slip through. If you spot one, open an issue or a pull request. Licensed under [MIT](LICENSE).
