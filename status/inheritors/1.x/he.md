# Hebrew inherited translations differences

Translations for Hebrew (`he`) are inherited from Flarum 1.x, but they can be adjusted
independently after inheritance. This page lists all strings which have the same source string on both
sides, but do not match between them: **1** are translated differently and **3** are
translated only in `he`. Altogether they cover **2** components.

<!-- {% raw %} -->


## Contents

| Component | Different translations | Missing translations |
| --- | --- | --- |
| `core` | [1](#core) | [2](#core-missing) |
| `flarum-bbcode` | 0 | [1](#flarum-bbcode-missing) |


## Different translations

Each entry contains the English source string, followed by a diff between the translation from Flarum 1.x (`-` line) and the translation from `he` (`+` line). Changed words are additionally marked as <del>removed</del> and <ins>added</ins> below the diff.


### `core`

#### [`core.admin.appearance.enter_hex_message`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.appearance.enter_hex_message%22)

> Please enter a hexadecimal color code.

```diff
-הכנס בבקשה צבע הקסדצימלי.
+הכניסו בבקשה צבע הקסדצימלי.
```

<del>הכנס</del><ins>הכניסו</ins> בבקשה צבע הקסדצימלי.


## Missing translations

These strings are translated only in `he`, so there is nothing to inherit from Flarum 1.x - they could be used to fill the gaps there. Each entry contains the English source string, followed by the translation available only in `he`.


### `core` (missing)

#### [`core.admin.basics.abandoned_extensions_heading`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.basics.abandoned_extensions_heading%22)

> Abandoned Extensions

```diff
+הרחבות נטושות
```

#### [`core.admin.basics.abandoned_extensions_text`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.basics.abandoned_extensions_text%22)

> Flarum maintains a &lt;a&gt;community list of abandoned extensions&lt;/a&gt;. When an installed extension appears on the list, it will be flagged in the admin panel.

```diff
+Flarum מתחזקת <a>רשימה קהילתית של הרחבות נטושות</a>. כאשר הרחבה מותקנת מופיעה ברשימה, היא תסומן בלוח הניהול.
```


### `flarum-bbcode` (missing)

#### [`flarum-bbcode.forum.quote.wrote`](https://weblate.rob006.net/translate/flarum2/flarum-bbcode/he/?q=context%3A%3D%22flarum-bbcode.forum.quote.wrote%22)

> wrote

```diff
+נכתב
```

<!-- {% endraw %} -->
