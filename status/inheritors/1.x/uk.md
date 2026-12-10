# Ukrainian inherited translations differences

Translations for Ukrainian (`uk`) are inherited from Flarum 1.x, but they can be adjusted
independently after inheritance. This page lists all strings which have the same source string on both
sides, but do not match between them: **42** are translated differently and **14** are
translated only in `uk`. Altogether they cover **7** components.

<!-- {% raw %} -->


## Contents

| Component | Different translations | Missing translations |
| --- | --- | --- |
| `clarkwinkelmann-popular-discussion-badge` | [11](#clarkwinkelmann-popular-discussion-badge) | 0 |
| `clarkwinkelmann-who-read` | [23](#clarkwinkelmann-who-read) | 0 |
| `core` | [2](#core) | 0 |
| `flarum-extension-manager` | [2](#flarum-extension-manager) | 0 |
| `flarum-likes` | [4](#flarum-likes) | 0 |
| `forumfortress-flarum` | 0 | [7](#forumfortress-flarum-missing) |
| `huoxin-filter-rule-manager` | 0 | [7](#huoxin-filter-rule-manager-missing) |


## Different translations

Each entry contains the English source string, followed by a diff between the translation from Flarum 1.x (`-` line) and the translation from `uk` (`+` line). Changed words are additionally marked as <del>removed</del> and <ins>added</ins> below the diff.


### `clarkwinkelmann-popular-discussion-badge`

#### [`clarkwinkelmann-popular-discussion-badge.admin.settings.add`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-popular-discussion-badge/uk/?q=context%3A%3D%22clarkwinkelmann-popular-discussion-badge.admin.settings.add%22)

> Add another condition

```diff
-Додайте ще одну умову
+Додати умову
```

<del>Додайте ще одну</del><ins>Додати</ins> умову

#### [`clarkwinkelmann-popular-discussion-badge.admin.settings.conditions`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-popular-discussion-badge/uk/?q=context%3A%3D%22clarkwinkelmann-popular-discussion-badge.admin.settings.conditions%22)

> Conditions for popular badge

```diff
-Умови для популярного бейджа
+Умови показу позначки «Популярне»
```

Умови <del>для</del><ins>показу</ins> <del>популярного</del><ins>позначки</ins> <del>бейджа</del><ins>«Популярне»</ins>

#### [`clarkwinkelmann-popular-discussion-badge.admin.settings.conditions_help`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-popular-discussion-badge/uk/?q=context%3A%3D%22clarkwinkelmann-popular-discussion-badge.admin.settings.conditions_help%22)

> Comments is the total number of comment posts including the first post. Views are retrieved from either MichaelBelgium or Flarumite extensions. The timeframe given will be used to count the comments or views within the last n hours. Only MichaelBelgium extension is supported for timeframed views. Leave timeframe empty or set 0 hours to count all comments or views ever.
>

```diff
-Коментарі - це загальна кількість дописів з коментарями, включно з першим дописом. Перегляди отримуються з розширень MichaelBelgium або Flarumite. Вказаний проміжок часу буде використано для підрахунку коментарів або переглядів за останні n годин. Тільки розширення MichaelBelgium підтримується для переглядів з часовими рамками. Залиште таймфрейм порожнім або встановіть 0 годин, щоб порахувати всі коментарі або перегляди за весь час.
+До кількості коментарів зараховуються всі дописи з коментарями, зокрема перший допис. Дані про перегляди надходять із розширення MichaelBelgium або Flarumite. Якщо вказати період у годинах, враховуватимуться лише коментарі або перегляди за цей період. Перегляди за період підтримує лише розширення MichaelBelgium. Залиште поле порожнім або вкажіть 0 годин, щоб враховувати всі коментарі або перегляди.

```

<del>Коментарі</del><ins>До</ins> <del>-</del><ins>кількості</ins> <del>це</del><ins>коментарів</ins> <del>загальна</del><ins>зараховуються</ins> <del>кількість</del><ins>всі</ins> <del>дописів</del><ins>дописи</ins> з коментарями, <del>включно</del><ins>зокрема</ins> <del>з</del><ins>перший</ins> <del>першим</del><ins>допис.</ins> <del>дописом.</del><ins>Дані</ins> <del>Перегляди</del><ins>про</ins> <del>отримуються</del><ins>перегляди</ins> <del>з</del><ins>надходять</ins> <del>розширень</del><ins>із розширення</ins> MichaelBelgium або Flarumite. <del>Вказаний</del><ins>Якщо</ins> <del>проміжок</del><ins>вказати</ins> <del>часу</del><ins>період</ins> <del>буде</del><ins>у</ins> <del>використано</del><ins>годинах,</ins> <del>для</del><ins>враховуватимуться</ins> <del>підрахунку</del><ins>лише</ins> <del>коментарів</del><ins>коментарі</ins> або <del>переглядів</del><ins>перегляди</ins> за<del> останні n годин.</del> <del>Тільки</del><ins>цей</ins> <del>розширення</del><ins>період.</ins> <del>MichaelBelgium</del><ins>Перегляди</ins> <del>підтримується</del><ins>за</ins> <del>для</del><ins>період</ins> <del>переглядів</del><ins>підтримує</ins> <del>з</del><ins>лише</ins> <del>часовими</del><ins>розширення</ins> <del>рамками.</del><ins>MichaelBelgium.</ins> Залиште <del>таймфрейм</del><ins>поле</ins> порожнім або <del>встановіть</del><ins>вкажіть</ins> 0 годин, щоб <del>порахувати</del><ins>враховувати</ins> всі коментарі або<del> перегляди за весь</del> <del>час.</del><ins>перегляди.</ins><br />

#### [`clarkwinkelmann-popular-discussion-badge.admin.settings.mode_help`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-popular-discussion-badge/uk/?q=context%3A%3D%22clarkwinkelmann-popular-discussion-badge.admin.settings.mode_help%22)

> Frontend mode is an efficient solution that doesn't use the database. Scheduler mode requires a CRON setup and allows timeframes in the conditions.
>

```diff
-Фронтенд-режим - це ефективне рішення, яке не використовує базу даних. Режим планувальника вимагає налаштування CRON і дозволяє використовувати часові рамки в умовах.
+Режим інтерфейсу працює без звернень до бази даних. Режим планувальника потребує налаштування CRON і дає змогу обмежувати умови за часом.

```

<del>Фронтенд-режим - це</del><ins>Режим</ins> <del>ефективне</del><ins>інтерфейсу</ins> <del>рішення,</del><ins>працює</ins> <del>яке</del><ins>без</ins> <del>не</del><ins>звернень</ins> <del>використовує</del><ins>до</ins> <del>базу</del><ins>бази</ins> даних. Режим планувальника <del>вимагає</del><ins>потребує</ins> налаштування CRON і <del>дозволяє</del><ins>дає</ins> <del>використовувати</del><ins>змогу</ins> <del>часові</del><ins>обмежувати</ins> <del>рамки</del><ins>умови</ins> <del>в</del><ins>за</ins> <del>умовах.</del><ins>часом.</ins><br />

#### [`clarkwinkelmann-popular-discussion-badge.admin.settings.mode_options.frontend`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-popular-discussion-badge/uk/?q=context%3A%3D%22clarkwinkelmann-popular-discussion-badge.admin.settings.mode_options.frontend%22)

> Frontend

```diff
-Фоонтенд
+Інтерфейс
```

#### [`clarkwinkelmann-popular-discussion-badge.admin.settings.or`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-popular-discussion-badge/uk/?q=context%3A%3D%22clarkwinkelmann-popular-discussion-badge.admin.settings.or%22)

> OR

```diff
-ЧИ
+АБО
```

#### [`clarkwinkelmann-popular-discussion-badge.admin.settings.scheduler_frequency`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-popular-discussion-badge/uk/?q=context%3A%3D%22clarkwinkelmann-popular-discussion-badge.admin.settings.scheduler_frequency%22)

> Frequency for the scheduled mode

```diff
-Періодичність для запланованого режиму
+Частота оновлення за розкладом
```

#### [`clarkwinkelmann-popular-discussion-badge.admin.settings.scheduler_frequency_help`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-popular-discussion-badge/uk/?q=context%3A%3D%22clarkwinkelmann-popular-discussion-badge.admin.settings.scheduler_frequency_help%22)

> How often the popular status will be updated in Scheduler (CRON) mode. (In Frontend mode, the status is always immediately updated)
>

```diff
-Як часто буде оновлюватися популярний статус у режимі Планувальника (CRON). (У режимі Frontend статус завжди оновлюється негайно)
+Як часто оновлювати статус популярності в режимі планувальника (CRON). У режимі інтерфейсу статус завжди оновлюється одразу.

```

Як часто <del>буде оновлюватися популярний</del><ins>оновлювати</ins> статус <del>у</del><ins>популярності в</ins> режимі <del>Планувальника</del><ins>планувальника</ins> (CRON). <del>(У</del><ins>У</ins> режимі <del>Frontend</del><ins>інтерфейсу</ins> статус завжди оновлюється <del>негайно)</del><ins>одразу.</ins><br />

#### [`clarkwinkelmann-popular-discussion-badge.admin.settings.within`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-popular-discussion-badge/uk/?q=context%3A%3D%22clarkwinkelmann-popular-discussion-badge.admin.settings.within%22)

> within

```diff
-в межах
+за останні
```

#### [`clarkwinkelmann-popular-discussion-badge.admin.settings.within_placeholder`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-popular-discussion-badge/uk/?q=context%3A%3D%22clarkwinkelmann-popular-discussion-badge.admin.settings.within_placeholder%22)

> all

```diff
-усі
+увесь час
```

#### [`clarkwinkelmann-popular-discussion-badge.forum.badge_label`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-popular-discussion-badge/uk/?q=context%3A%3D%22clarkwinkelmann-popular-discussion-badge.forum.badge_label%22)

> Popular

```diff
-Популярний
+Популярне
```


### `clarkwinkelmann-who-read`

#### [`clarkwinkelmann-who-read.admin.permissions.mark-unread`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.admin.permissions.mark-unread%22)

> Mark discussions as unread for own user

```diff
-Позначити обговорення як непрочитані для свого користувача
+Позначати обговорення як непрочитані для себе
```

<del>Позначити</del><ins>Позначати</ins> обговорення як непрочитані для<del> свого</del> <del>користувача</del><ins>себе</ins>

#### [`clarkwinkelmann-who-read.admin.permissions.see-read`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.admin.permissions.see-read%22)

> See read status

```diff
-Подивіться стан зчитування
+Переглядати стан прочитання
```

<del>Подивіться</del><ins>Переглядати</ins> стан <del>зчитування</del><ins>прочитання</ins>

#### [`clarkwinkelmann-who-read.admin.permissions.see-subscription`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.admin.permissions.see-subscription%22)

> See subscription status

```diff
-Переглянути стан підписки
+Переглядати стан підписки
```

<del>Переглянути</del><ins>Переглядати</ins> стан підписки

#### [`clarkwinkelmann-who-read.admin.permissions.see-unread`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.admin.permissions.see-unread%22)

> See unread status of other users

```diff
-Переглядайте стан непрочитаних повідомлень інших користувачів
+Переглядати непрочитані обговорення інших користувачів
```

<del>Переглядайте стан</del><ins>Переглядати</ins> <del>непрочитаних</del><ins>непрочитані</ins> <del>повідомлень</del><ins>обговорення</ins> інших користувачів

#### [`clarkwinkelmann-who-read.admin.settings.hide-when-behind`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.admin.settings.hide-when-behind%22)

> Hide a user completely if they are behind that many posts

```diff
-Повністю приховати користувача, якщо він має таку кількість повідомлень
+Приховувати користувача, якщо він відстав на стільки дописів
```

<del>Повністю приховати</del><ins>Приховувати</ins> користувача, якщо він <del>має</del><ins>відстав</ins> <del>таку</del><ins>на</ins> <del>кількість</del><ins>стільки</ins> <del>повідомлень</del><ins>дописів</ins>

#### [`clarkwinkelmann-who-read.admin.settings.max-visible`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.admin.settings.max-visible%22)

> Maximum number of users to show before "read more"

```diff
-Максимальна кількість користувачів, яку потрібно показати перед "читати далі"
+Максимальна кількість видимих користувачів перед посиланням «Показати ще»
```

Максимальна кількість <del>користувачів, яку потрібно</del><ins>видимих</ins> <del>показати</del><ins>користувачів</ins> перед <del>"читати</del><ins>посиланням</ins> <del>далі"</del><ins>«Показати ще»</ins>

#### [`clarkwinkelmann-who-read.admin.settings.only-groups`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.admin.settings.only-groups%22)

> Only show read status of users belonging to those groups

```diff
-Показувати статус читання лише для користувачів, які належать до цих груп
+Показувати стан прочитання лише для користувачів із цих груп
```

Показувати <del>статус</del><ins>стан</ins> <del>читання</del><ins>прочитання</ins> лише для<del> користувачів, які</del> <del>належать</del><ins>користувачів</ins> <del>до</del><ins>із</ins> цих груп

#### [`clarkwinkelmann-who-read.admin.settings.show-between-posts`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.admin.settings.show-between-posts%22)

> Show read status between posts

```diff
-Показувати статус прочитання між повідомленнями
+Показувати стан прочитання між дописами
```

Показувати <del>статус</del><ins>стан</ins> прочитання між <del>повідомленнями</del><ins>дописами</ins>

#### [`clarkwinkelmann-who-read.admin.settings.show-count-of-readers-who-stopped`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.admin.settings.show-count-of-readers-who-stopped%22)

> Show the number of users who stopped reading instead of total read between posts

```diff
-Показувати кількість користувачів, які припинили читати, замість загальної кількості прочитаних між публікаціями
+Між дописами показувати кількість користувачів, які перестали читати, замість загальної кількості читачів
```

<del>Показувати</del><ins>Між дописами показувати</ins> кількість користувачів, які <del>припинили</del><ins>перестали</ins> читати, замість загальної кількості<del> прочитаних між</del> <del>публікаціями</del><ins>читачів</ins>

#### [`clarkwinkelmann-who-read.admin.settings.show-in-discussion-list`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.admin.settings.show-in-discussion-list%22)

> Show readers in discussion list

```diff
-Показати читачів у списку обговорення
+Показувати читачів у списку обговорень
```

<del>Показати</del><ins>Показувати</ins> читачів у списку <del>обговорення</del><ins>обговорень</ins>

#### [`clarkwinkelmann-who-read.admin.settings.show-in-hero`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.admin.settings.show-in-hero%22)

> Show readers in discussion hero

```diff
-Показати читачам героя дискусії
+Показувати читачів у шапці обговорення
```

#### [`clarkwinkelmann-who-read.admin.settings.unread-icon`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.admin.settings.unread-icon%22)

> Icon for the unread badge

```diff
-Іконка для непрочитаного бейджа
+Піктограма позначки «Непрочитане»
```

#### [`clarkwinkelmann-who-read.forum.controls.remove-unread`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.forum.controls.remove-unread%22)

> Remove unread

```diff
-Видалити непрочитане
+Зняти позначку «Непрочитане»
```

#### [`clarkwinkelmann-who-read.forum.footer.read-no-further`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.forum.footer.read-no-further%22)

> {count, plural, =0 {Everybody read further} one {One user did not read further} other {# did not read further}}

```diff
-{count, plural, =0 {Читати далі} one {Один користувач не дочитав} other {# користувачів не дочитали}}
+{count, plural, =0 {Усі читали далі} one {Далі не читав # користувач} few {Далі не читали # користувачі} many {Далі не читали # користувачів} other {Далі не читали # користувача}}
```

{count, plural, =0 <del>{Читати</del><ins>{Усі читали</ins> далі} one <del>{Один</del><ins>{Далі</ins> <del>користувач</del><ins>не читав # користувач} few {Далі</ins> не <del>дочитав}</del><ins>читали</ins> <del>other</del><ins>#</ins> <del>{#</del><ins>користувачі}</ins> <del>користувачів</del><ins>many {Далі</ins> не <del>дочитали}}</del><ins>читали # користувачів} other {Далі не читали # користувача}}</ins>

#### [`clarkwinkelmann-who-read.forum.footer.read-this-post`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.forum.footer.read-this-post%22)

> {count, plural, =0 {Nobody read this post} one {One user read this post} other {# users read this post}}

```diff
-{count, plural, =0 {Ніхто не прочитав допис} one {Один користувач прочитав допис} other {# користувачів прочитали допис}}
+{count, plural, =0 {Цей допис ще ніхто не прочитав} one {Цей допис прочитав # користувач} few {Цей допис прочитали # користувачі} many {Цей допис прочитали # користувачів} other {Цей допис прочитали # користувача}}
```

{count, plural, =0 <del>{Ніхто</del><ins>{Цей</ins> <del>не</del><ins>допис</ins> <del>прочитав</del><ins>ще</ins> <del>допис}</del><ins>ніхто не прочитав}</ins> one <del>{Один</del><ins>{Цей</ins> <del>користувач</del><ins>допис</ins> прочитав <del>допис}</del><ins># користувач} few {Цей допис прочитали # користувачі} many {Цей допис прочитали # користувачів}</ins> other <del>{#</del><ins>{Цей</ins> <del>користувачів</del><ins>допис</ins> прочитали <del>допис}}</del><ins># користувача}}</ins>

#### [`clarkwinkelmann-who-read.forum.footer.read-to-end`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.forum.footer.read-to-end%22)

> {count, plural, =0 {Nobody read to the end} one {One user read to the end} other {# users read to the end}}

```diff
-{count, plural, =0 {Ніхто не дочитав до кінця} one {Один користувач дочитав до кінця} other {# користувачів дочитали до кінця}}
+{count, plural, =0 {До кінця ще ніхто не дочитав} one {До кінця дочитав # користувач} few {До кінця дочитали # користувачі} many {До кінця дочитали # користувачів} other {До кінця дочитали # користувача}}
```

{count, plural, =0 <del>{Ніхто</del><ins>{До</ins> <del>не</del><ins>кінця</ins> <del>дочитав</del><ins>ще</ins> <del>до</del><ins>ніхто</ins> <del>кінця}</del><ins>не дочитав}</ins> one <del>{Один</del><ins>{До</ins> <del>користувач</del><ins>кінця</ins> дочитав <del>до</del><ins>#</ins> <del>кінця}</del><ins>користувач} few {До кінця дочитали # користувачі} many {До кінця дочитали # користувачів}</ins> other <del>{#</del><ins>{До</ins> <del>користувачів</del><ins>кінця</ins> дочитали <del>до</del><ins>#</ins> <del>кінця}}</del><ins>користувача}}</ins>

#### [`clarkwinkelmann-who-read.forum.modal.past-this-post`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.forum.modal.past-this-post%22)

> Users who read past this post

```diff
-Користувачі, які дочитали до цього повідомлення
+Користувачі, які читали далі після цього допису
```

Користувачі, які <del>дочитали</del><ins>читали</ins> <del>до</del><ins>далі після</ins> цього <del>повідомлення</del><ins>допису</ins>

#### [`clarkwinkelmann-who-read.forum.modal.up-to-this-post`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.forum.modal.up-to-this-post%22)

> Users who read up to this post

```diff
-Користувачі, які дочитали до цього посту
+Користувачі, які дочитали до цього допису
```

Користувачі, які дочитали до цього <del>посту</del><ins>допису</ins>

#### [`clarkwinkelmann-who-read.forum.more.info`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.forum.more.info%22)

> And {count} more

```diff
-І {count} більше
+І ще {count}
```

І <del>{count}</del><ins>ще</ins> <del>більше</del><ins>{count}</ins>

#### [`clarkwinkelmann-who-read.forum.more.show`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.forum.more.show%22)

> Show {count} more

```diff
-Показати {count} більше
+Показати ще {count}
```

Показати <del>{count}</del><ins>ще</ins> <del>більше</del><ins>{count}</ins>

#### [`clarkwinkelmann-who-read.forum.tooltip.last-read-at`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.forum.tooltip.last-read-at%22)

> {username} read {ago}

```diff
-Користувач {username} прочитав {ago}
+Останнє читання від {username}: {ago}
```

<del>Користувач</del><ins>Останнє</ins> <del>{username}</del><ins>читання</ins> <del>прочитав</del><ins>від {username}:</ins> {ago}

#### [`clarkwinkelmann-who-read.forum.tooltip.last-read-at-behind`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.forum.tooltip.last-read-at-behind%22)

> {username} last read {ago} and is behind

```diff
-Користувач {username} в останнє прочитав {ago} і знаходиться позаду
+Останнє читання від {username}: {ago}. Є непрочитані дописи.
```

#### [`clarkwinkelmann-who-read.forum.tooltip.last-read-at-up-to-date`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/uk/?q=context%3A%3D%22clarkwinkelmann-who-read.forum.tooltip.last-read-at-up-to-date%22)

> {username} read the last post {ago}

```diff
-Користувач {username} прочитав останній допис {ago}
+{username} — останній допис прочитано {ago}
```

<del>Користувач </del>{username} <del>прочитав</del><ins>—</ins> останній допис<ins> прочитано</ins> {ago}


### `core`

#### [`core.ref.some_others`](https://weblate.rob006.net/translate/flarum2/core/uk/?q=context%3A%3D%22core.ref.some_others%22)

> {count, plural, one {# other} other {# others}}

```diff
-{count, plural, one {# іншому} other {# іншим}}
+{count, plural, other {ще #}}
```

{count, plural, <del>one {# іншому} </del>other <del>{#</del><ins>{ще</ins> <del>іншим}}</del><ins>#}}</ins>

#### [`core.views.content.load_error_message`](https://weblate.rob006.net/translate/flarum2/core/uk/?q=context%3A%3D%22core.views.content.load_error_message%22)

> Something went wrong while trying to load the full version of this site. Try hard-refreshing this page to fix the error.

```diff
-Щось пішло не так під час спроби завантаження повної версії цього сайту.
+Не вдалося завантажити повну версію сайту. Спробуйте перезавантажити сторінку без кешу.
```


### `flarum-extension-manager`

#### [`flarum-extension-manager.admin.auth_config.types.gitlab-token`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/uk/?q=context%3A%3D%22flarum-extension-manager.admin.auth_config.types.gitlab-token%22)

> GitLab Token

```diff
-GitLab Token
+Токен GitLab
```

#### [`flarum-extension-manager.admin.updater.flarum`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/uk/?q=context%3A%3D%22flarum-extension-manager.admin.updater.flarum%22)

> Flarum Core

```diff
-Flarum Core
+Ядро Flarum
```


### `flarum-likes`

#### [`flarum-likes.forum.post.like_link`](https://weblate.rob006.net/translate/flarum2/flarum-likes/uk/?q=context%3A%3D%22flarum-likes.forum.post.like_link%22)

> Like

```diff
-Вподобайка
+Вподобати
```

#### [`flarum-likes.forum.post.unlike_link`](https://weblate.rob006.net/translate/flarum2/flarum-likes/uk/?q=context%3A%3D%22flarum-likes.forum.post.unlike_link%22)

> Unlike

```diff
-Не подобається
+Скасувати вподобання
```

#### [`flarum-likes.forum.post_likes.title`](https://weblate.rob006.net/translate/flarum2/flarum-likes/uk/?q=context%3A%3D%22flarum-likes.forum.post_likes.title%22)

> Users Who Like This

```diff
-Користувачі які вподобали це
+Користувачі, які вподобали цей допис
```

<del>Користувачі</del><ins>Користувачі,</ins> які вподобали <del>це</del><ins>цей допис</ins>

#### [`flarum-likes.forum.settings.notify_post_liked_label`](https://weblate.rob006.net/translate/flarum2/flarum-likes/uk/?q=context%3A%3D%22flarum-likes.forum.settings.notify_post_liked_label%22)

> Someone likes one of my posts

```diff
-Комусь подобається одне з моїх повідомлень
+Хтось уподобав мій допис
```


## Missing translations

These strings are translated only in `uk`, so there is nothing to inherit from Flarum 1.x - they could be used to fill the gaps there. Each entry contains the English source string, followed by the translation available only in `uk`.


### `forumfortress-flarum` (missing)

#### [`forumfortress-flarum.admin.settings.add_detected_proxy`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/uk/?q=context%3A%3D%22forumfortress-flarum.admin.settings.add_detected_proxy%22)

> Add detected proxy

```diff
+Додати виявлений проксі
```

#### [`forumfortress-flarum.admin.settings.advanced_proxy_settings`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/uk/?q=context%3A%3D%22forumfortress-flarum.admin.settings.advanced_proxy_settings%22)

> Advanced reverse proxy settings

```diff
+Розширені налаштування зворотного проксі
```

#### [`forumfortress-flarum.admin.settings.forwarded_ip_header_help`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/uk/?q=context%3A%3D%22forumfortress-flarum.admin.settings.forwarded_ip_header_help%22)

> With trusted proxies configured, select the header your proxy sets. Automatic detection tries X-Forwarded-For, Forwarded, X-Real-IP, CF-Connecting-IP and True-Client-IP in that order. Configure the proxy to replace incoming values or append the verified peer for list headers.

```diff
+Якщо довірені проксі налаштовано, виберіть заголовок, який установлює ваш проксі. Автовизначення перевіряє X-Forwarded-For, Forwarded, X-Real-IP, CF-Connecting-IP і True-Client-IP саме в такому порядку. Налаштуйте проксі так, щоб він замінював вхідні значення або додавав перевірену адресу вузла до заголовків зі списком адрес.
```

#### [`forumfortress-flarum.admin.settings.forwarded_ip_header_label`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/uk/?q=context%3A%3D%22forumfortress-flarum.admin.settings.forwarded_ip_header_label%22)

> Forwarded client IP header

```diff
+Заголовок із переданою IP-адресою клієнта
```

#### [`forumfortress-flarum.admin.settings.proxy_hint`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/uk/?q=context%3A%3D%22forumfortress-flarum.admin.settings.proxy_hint%22)

> This connection came from {address} with {header}. Add this address if it belongs to a proxy you control.

```diff
+Це з’єднання надійшло з {address} із заголовком {header}. Додайте цю адресу, якщо вона належить проксі, яким ви керуєте.
```

#### [`forumfortress-flarum.admin.settings.trusted_proxies_help`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/uk/?q=context%3A%3D%22forumfortress-flarum.admin.settings.trusted_proxies_help%22)

> Enter the IP addresses or CIDR ranges of your trusted proxies, separated by commas. With the default header selection and this field blank, Forum Fortress checks supported headers when the connection comes from a local or reserved address.

```diff
+Укажіть IP-адреси або діапазони CIDR довірених проксі через кому. Якщо вибрано типовий заголовок і поле порожнє, Forum Fortress перевіряє підтримувані заголовки для з’єднань із локальних або зарезервованих адрес.
```

#### [`forumfortress-flarum.admin.settings.trusted_proxies_label`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/uk/?q=context%3A%3D%22forumfortress-flarum.admin.settings.trusted_proxies_label%22)

> Trusted reverse proxies

```diff
+Довірені зворотні проксі
```


### `huoxin-filter-rule-manager` (missing)

#### [`huoxin-filter-rule-manager.admin.config_groups_help`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/uk/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.config_groups_help%22)

> The rule triggers if the user belongs to any of the selected groups. The matched group ID is available as '{{ matched\_group }}'.

```diff
+Правило спрацьовує, якщо користувач належить до однієї з вибраних груп. Ідентифікатор знайденої групи доступний під токеном «'{{ matched_group }}'».
```

#### [`huoxin-filter-rule-manager.admin.config_patterns_help`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/uk/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.config_patterns_help%22)

> One pattern per line. Bare patterns are matched case-insensitively; use PCRE form like /pattern/flags for full control. The first match is available as '{{ matched\_pattern }}' and '{{ matched\_string }}'.

```diff
+Один вираз на рядок. Вирази без обмежувачів перевіряються без урахування регістру. Для точного налаштування використовуйте формат PCRE, наприклад /pattern/flags. Перший збіг доступний під токенами «'{{ matched_pattern }}'» і «'{{ matched_string }}'».
```

#### [`huoxin-filter-rule-manager.admin.config_words_help`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/uk/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.config_words_help%22)

> One word or phrase per line. The rule triggers if the post contains any of them (case-insensitive). The first match is available as '{{ matched\_word }}' in the alert message.

```diff
+По одному слову або фразі на рядок. Правило спрацьовує, якщо допис містить будь-яке з них без урахування регістру. Перший збіг доступний у повідомленні попередження як «'{{ matched_word }}'».
```

#### [`huoxin-filter-rule-manager.admin.message_help`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/uk/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.message_help%22)

> Use '{{ token }}' to interpolate values returned by rules. Token values are HTML-escaped automatically; the template itself is rendered trusted so you can use simple HTML like '&lt;br&gt;'. Supports translation keys.

```diff
+Використовуйте «'{{ token }}'», щоб підставляти значення, які повертають правила. Значення токенів автоматично екрануються для HTML. Сам шаблон вважається довіреним, тому можна використовувати просту розмітку HTML, наприклад '<br>'. Підтримуються ключі перекладу.
```

#### [`huoxin-filter-rule-manager.admin.ruleset_custom_title_help`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/uk/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.ruleset_custom_title_help%22)

> Optional. Overrides the default translated title for modals and toasts. Use '{{ token }}' to interpolate values returned by rules. Token values are HTML-escaped automatically; the title itself is rendered trusted so you can use simple HTML like '&lt;br&gt;'. Supports translation keys.

```diff
+Необов’язково. Замінює типовий переклад заголовка діалогових вікон і спливних сповіщень. Використовуйте «'{{ token }}'», щоб підставляти значення, які повертають правила. Значення токенів автоматично екрануються для HTML. Сам заголовок вважається довіреним, тому можна використовувати просту розмітку HTML, наприклад '<br>'. Підтримуються ключі перекладу.
```

#### [`huoxin-filter-rule-manager.admin.ruleset_flag_message_placeholder`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/uk/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.ruleset_flag_message_placeholder%22)

> e.g. Matched words: '{{ matched\_word }}'

```diff
+Наприклад: знайдені слова — «'{{ matched_word }}'»
```

#### [`huoxin-filter-rule-manager.admin.ruleset_message_placeholder`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/uk/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.ruleset_message_placeholder%22)

> Your post contains a restricted word: '{{ matched\_word }}'

```diff
+Ваш допис містить заборонене слово: «'{{ matched_word }}'»
```

<!-- {% endraw %} -->
