# Hebrew inherited translations differences

Translations for Hebrew (`he`) are inherited from Flarum 1.x, but they can be adjusted
independently after inheritance. This page lists all strings which have the same source string on both
sides, but do not match between them: **1** are translated differently and **39** are
translated only in `he`. Altogether they cover **2** components.

<!-- {% raw %} -->


## Contents

| Component | Different translations | Missing translations |
| --- | --- | --- |
| `core` | [1](#core) | [38](#core-missing) |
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

#### [`core.admin.announcements.about`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.announcements.about%22)

> Latest news and announcements pulled from the official Flarum community at discuss.flarum.org.

```diff
+חדשות והכרזות אחרונות שנמשכות מהקהילה הרשמית של Flarum ב-discuss.flarum.org.
```

#### [`core.admin.announcements.comments_label`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.announcements.comments_label%22)

> {count, plural, one {# comment} other {# comments}}

```diff
+{count, plural, one {תגובה #} other {# תגובות}}
```

#### [`core.admin.announcements.description`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.announcements.description%22)

> Latest news and announcements from the Flarum Team.

```diff
+חדשות ועדכונים אחרונים מצוות Flarum.
```

#### [`core.admin.announcements.empty`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.announcements.empty%22)

> No announcements found.

```diff
+לא נמצאו הכרזות.
```

#### [`core.admin.announcements.hide`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.announcements.hide%22)

> Hide announcements

```diff
+הסתר הכרזות
```

#### [`core.admin.announcements.load_error`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.announcements.load_error%22)

> Could not load announcements. Please try again later.

```diff
+לא ניתן היה לטעון את ההכרזות. אנא נסה שוב מאוחר יותר.
```

#### [`core.admin.announcements.read_more`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.announcements.read_more%22)

> Read more

```diff
+קרא עוד
```

#### [`core.admin.announcements.refresh`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.announcements.refresh%22)

> Refresh announcements

```diff
+רענן הכרזות
```

#### [`core.admin.announcements.retry`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.announcements.retry%22)

> Try again

```diff
+נסה שוב
```

#### [`core.admin.announcements.show`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.announcements.show%22)

> Show announcements

```diff
+הצג הכרזות
```

#### [`core.admin.announcements.title`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.announcements.title%22)

> Announcements

```diff
+הכרזות
```

#### [`core.admin.announcements.view_all`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.announcements.view_all%22)

> View all on discuss.flarum.org

```diff
+צפה בהכול ב-discuss.flarum.org
```

#### [`core.admin.basics.abandoned_extensions_heading`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.basics.abandoned_extensions_heading%22)

> Abandoned Extensions

```diff
+הרחבות נטושות
```

#### [`core.admin.basics.abandoned_extensions_notify_admins_label`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.basics.abandoned_extensions_notify_admins_label%22)

> Email admins when a newly abandoned extension is detected during the weekly check

```diff
+שלח אימייל למנהלים כאשר מתגלה הרחבה נטושה חדשה במהלך הבדיקה השבועית
```

#### [`core.admin.basics.abandoned_extensions_sync_button`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.basics.abandoned_extensions_sync_button%22)

> Check Now

```diff
+בדוק כעת
```

#### [`core.admin.basics.abandoned_extensions_sync_error`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.basics.abandoned_extensions_sync_error%22)

> Failed to fetch the abandoned extensions list. Please try again later.

```diff
+טעינת רשימת ההרחבות הנטושות נכשלה. אנא נסה שוב מאוחר יותר.
```

#### [`core.admin.basics.abandoned_extensions_sync_success`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.basics.abandoned_extensions_sync_success%22)

> Abandoned extensions list updated. {count} matching installed extension(s) found.

```diff
+רשימת ההרחבות הנטושות עודכנה. נמצאו {count} הרחבות מותקנות תואמות.
```

#### [`core.admin.basics.abandoned_extensions_text`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.basics.abandoned_extensions_text%22)

> Flarum maintains a &lt;a&gt;community list of abandoned extensions&lt;/a&gt;. When an installed extension appears on the list, it will be flagged in the admin panel.

```diff
+Flarum מתחזקת <a>רשימה קהילתית של הרחבות נטושות</a>. כאשר הרחבה מותקנת מופיעה ברשימה, היא תסומן בלוח הניהול.
```

#### [`core.admin.dashboard.info_button`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.dashboard.info_button%22)

> System Info

```diff
+מידע מערכת
```

#### [`core.admin.dashboard.info_modal.copy_button`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.dashboard.info_modal.copy_button%22)

> Copy to Clipboard

```diff
+העתק ללוח
```

#### [`core.admin.dashboard.info_modal.copy_error`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.dashboard.info_modal.copy_error%22)

> Failed to copy to clipboard

```diff
+ההעתקה ללוח נכשלה
```

#### [`core.admin.dashboard.info_modal.copy_success`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.dashboard.info_modal.copy_success%22)

> System information copied to clipboard

```diff
+מידע המערכת הועתק ללוח
```

#### [`core.admin.dashboard.info_modal.title`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.dashboard.info_modal.title%22)

> System Information

```diff
+מידע מערכת
```

#### [`core.admin.extension.abandoned_no_replacement`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.extension.abandoned_no_replacement%22)

> This extension is no longer maintained by its author and may not receive updates.

```diff
+הרחבה זו אינה מתוחזקת עוד על ידי יוצרה וייתכן שלא תקבל עדכונים.
```

#### [`core.admin.extension.abandoned_with_replacement`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.extension.abandoned_with_replacement%22)

> This extension has been replaced by {replacement}. Consider migrating to the replacement package.

```diff
+הרחבה זו הוחלפה על ידי {replacement}. שקול לעבור לחבילה החלופית.
```

#### [`core.admin.extension.deprecated`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.extension.deprecated%22)

> Deprecated

```diff
+מיושן
```

#### [`core.admin.extension.replaced`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.extension.replaced%22)

> Replaced

```diff
+הוחלפה
```

#### [`core.admin.nav.categories.forum-widget`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.nav.categories.forum-widget%22)

> Forum Widgets

```diff
+ווידג'טים של הפורום
```

#### [`core.admin.permissions.remove_scope_label`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.permissions.remove_scope_label%22)

> Remove scope of {scope}

```diff
+הסר היקף של {scope}
```

#### [`core.admin.users.grid.columns.user_actions.title`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.admin.users.grid.columns.user_actions.title%22)

> Actions

```diff
+פעולות
```

#### [`core.email.abandoned_extensions.subject`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.email.abandoned_extensions.subject%22)

> Action required: abandoned extension(s) detected

```diff
+נדרשת פעולה: זוהו הרחבות נטושות
```

#### [`core.lib.connection_restored_message`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.lib.connection_restored_message%22)

> Your connection has been restored.

```diff
+החיבור שלך שוחזר.
```

#### [`core.lib.datetime_formats.humanTimeLong`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.lib.datetime_formats.humanTimeLong%22)

> ll

```diff
+ll
```

#### [`core.lib.datetime_formats.humanTimeShort`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.lib.datetime_formats.humanTimeShort%22)

> D MMM

```diff
+D MMM
```

#### [`core.lib.datetime_formats.scrubber`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.lib.datetime_formats.scrubber%22)

> MMMM YYYY

```diff
+MMMM YYYY
```

#### [`core.lib.error.network_message`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.lib.error.network_message%22)

> Something seems to be wrong with your connection. Please check your network and try again.

```diff
+נראה שמשהו השתבש בחיבור שלך. אנא בדוק את הרשת ונסה שוב.
```

#### [`core.lib.error.offline_message`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.lib.error.offline_message%22)

> You appear to be offline. Please check your connection and try again.

```diff
+נראה שאתה לא מחובר לאינטרנט. אנא בדוק את החיבור שלך ונסה שוב.
```

#### [`core.views.error.method_not_allowed`](https://weblate.rob006.net/translate/flarum2/core/he/?q=context%3A%3D%22core.views.error.method_not_allowed%22)

> This page does not support that request method.

```diff
+דף זה אינו תומך בשיטת בקשה זו.
```


### `flarum-bbcode` (missing)

#### [`flarum-bbcode.forum.quote.wrote`](https://weblate.rob006.net/translate/flarum2/flarum-bbcode/he/?q=context%3A%3D%22flarum-bbcode.forum.quote.wrote%22)

> wrote

```diff
+נכתב
```

<!-- {% endraw %} -->
