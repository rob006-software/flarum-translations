# Persian inherited translations differences

Translations for Persian (`fa`) are inherited from Flarum 1.x, but they can be adjusted
independently after inheritance. This page lists all strings which have the same source string on both
sides, but do not match between them: **1** are translated differently and **5** are
translated only in `fa`. Altogether they cover **3** components.

<!-- {% raw %} -->


## Contents

| Component | Different translations | Missing translations |
| --- | --- | --- |
| `core` | [1](#core) | 0 |
| `fof-links` | 0 | [1](#fof-links-missing) |
| `fof-rich-text` | 0 | [4](#fof-rich-text-missing) |


## Different translations

Each entry contains the English source string, followed by a diff between the translation from Flarum 1.x (`-` line) and the translation from `fa` (`+` line). Changed words are additionally marked as <del>removed</del> and <ins>added</ins> below the diff.


### `core`

#### [`core.admin.dashboard.info_modal.copy_button`](https://weblate.rob006.net/translate/flarum2/core/fa/?q=context%3A%3D%22core.admin.dashboard.info_modal.copy_button%22)

> Copy to Clipboard

```diff
-رونوشت به...
+رونوشت به...کپی به کلیپ‌بورد
```

رونوشت <del>به...</del><ins>به...کپی به کلیپ‌بورد</ins>


## Missing translations

These strings are translated only in `fa`, so there is nothing to inherit from Flarum 1.x - they could be used to fill the gaps there. Each entry contains the English source string, followed by the translation available only in `fa`.


### `fof-links` (missing)

#### [`fof-links.ref.links`](https://weblate.rob006.net/translate/flarum2/fof-links/fa/?q=context%3A%3D%22fof-links.ref.links%22)

> Links

```diff
+پیوندها
```


### `fof-rich-text` (missing)

#### [`fof-rich-text.lib.composer.code_block_tooltip`](https://weblate.rob006.net/translate/flarum2/fof-rich-text/fa/?q=context%3A%3D%22fof-rich-text.lib.composer.code_block_tooltip%22)

> Insert a code block

```diff
+یک بلوک کد درج کنید
```

#### [`fof-rich-text.lib.composer.horizontal_rule_tooltip`](https://weblate.rob006.net/translate/flarum2/fof-rich-text/fa/?q=context%3A%3D%22fof-rich-text.lib.composer.horizontal_rule_tooltip%22)

> Insert horizontal rule

```diff
+وارد کردن خط افقی
```

#### [`fof-rich-text.lib.composer.image_tooltip`](https://weblate.rob006.net/translate/flarum2/fof-rich-text/fa/?q=context%3A%3D%22fof-rich-text.lib.composer.image_tooltip%22)

> Add an image

```diff
+تصویری اضافه کنید
```

#### [`fof-rich-text.lib.composer.link_tooltip`](https://weblate.rob006.net/translate/flarum2/fof-rich-text/fa/?q=context%3A%3D%22fof-rich-text.lib.composer.link_tooltip%22)

> Add a link

```diff
+یک لینک اضافه کنید
```

<!-- {% endraw %} -->
