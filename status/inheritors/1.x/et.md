# Estonian inherited translations differences

Translations for Estonian (`et`) are inherited from Flarum 1.x, but they can be adjusted
independently after inheritance. This page lists all strings which have the same source string on both
sides, but do not match between them: **7** are translated differently and **1812** are
translated only in `et`. Altogether they cover **81** components.

<!-- {% raw %} -->


## Contents

| Component | Different translations | Missing translations |
| --- | --- | --- |
| `antoinefr-money` | 0 | [2](#antoinefr-money-missing) |
| `datlechin-passkey` | 0 | [14](#datlechin-passkey-missing) |
| `el-choco-admin-console` | 0 | [50](#el-choco-admin-console-missing) |
| `ernestdefoe-aurora` | 0 | [20](#ernestdefoe-aurora-missing) |
| `ffans-creator-declarations` | 0 | [20](#ffans-creator-declarations-missing) |
| `ffans-threadmarks` | 0 | [22](#ffans-threadmarks-missing) |
| `flarum-audit` | 0 | [39](#flarum-audit-missing) |
| `flarum-gdpr` | 0 | [1](#flarum-gdpr-missing) |
| `floxum-payments` | 0 | [16](#floxum-payments-missing) |
| `fof-badges` | 0 | [155](#fof-badges-missing) |
| `fof-best-answer` | 0 | [8](#fof-best-answer-missing) |
| `fof-blog` | 0 | [6](#fof-blog-missing) |
| `fof-bookmarks` | 0 | [6](#fof-bookmarks-missing) |
| `fof-categories` | 0 | [1](#fof-categories-missing) |
| `fof-default-user-preferences` | 0 | [4](#fof-default-user-preferences-missing) |
| `fof-follow-tags` | 0 | [10](#fof-follow-tags-missing) |
| `fof-gamification` | 0 | [1](#fof-gamification-missing) |
| `fof-geoip` | 0 | [46](#fof-geoip-missing) |
| `fof-horizon` | 0 | [7](#fof-horizon-missing) |
| `fof-linguist` | 0 | [4](#fof-linguist-missing) |
| `fof-mailing` | 0 | [19](#fof-mailing-missing) |
| `fof-moderator-warnings` | 0 | [1](#fof-moderator-warnings-missing) |
| `fof-move-posts` | 0 | [7](#fof-move-posts-missing) |
| `fof-polls` | 0 | [32](#fof-polls-missing) |
| `fof-rich-text` | 0 | [6](#fof-rich-text-missing) |
| `fof-sentry` | 0 | [3](#fof-sentry-missing) |
| `fof-seo` | 0 | [33](#fof-seo-missing) |
| `fof-signature` | 0 | [8](#fof-signature-missing) |
| `fof-upgrade-advisor` | 0 | [60](#fof-upgrade-advisor-missing) |
| `fof-user-bio` | [1](#fof-user-bio) | 0 |
| `forumaker-magicbb` | 0 | [5](#forumaker-magicbb-missing) |
| `forumaker-magicread` | [1](#forumaker-magicread) | [13](#forumaker-magicread-missing) |
| `forumaker-magicslider` | 0 | [26](#forumaker-magicslider-missing) |
| `forumfortress-flarum` | 0 | [1](#forumfortress-flarum-missing) |
| `huoxin-filter-rule-manager` | 0 | [110](#huoxin-filter-rule-manager-missing) |
| `huoxin-money-reward` | 0 | [16](#huoxin-money-reward-missing) |
| `huoxin-money-with-history` | 0 | [39](#huoxin-money-with-history-missing) |
| `huseyinfiliz-awards` | 0 | [90](#huseyinfiliz-awards-missing) |
| `huseyinfiliz-bump` | 0 | [31](#huseyinfiliz-bump-missing) |
| `huseyinfiliz-custom-profile-page` | 0 | [34](#huseyinfiliz-custom-profile-page-missing) |
| `huseyinfiliz-diff` | 0 | [13](#huseyinfiliz-diff-missing) |
| `huseyinfiliz-language-detection` | 0 | [30](#huseyinfiliz-language-detection-missing) |
| `huseyinfiliz-leaderboard` | 0 | [42](#huseyinfiliz-leaderboard-missing) |
| `huseyinfiliz-notificationhub` | 0 | [1](#huseyinfiliz-notificationhub-missing) |
| `huseyinfiliz-pickem` | 0 | [54](#huseyinfiliz-pickem-missing) |
| `huseyinfiliz-sticky-title` | 0 | [4](#huseyinfiliz-sticky-title-missing) |
| `huseyinfiliz-traderfeedback` | 0 | [34](#huseyinfiliz-traderfeedback-missing) |
| `ianm-gravatar` | 0 | [3](#ianm-gravatar-missing) |
| `ianm-syndication` | [1](#ianm-syndication) | 0 |
| `import-ai-webhook-notification` | 0 | [6](#import-ai-webhook-notification-missing) |
| `kbexit-badge-labels` | 0 | [11](#kbexit-badge-labels-missing) |
| `kbexit-birdseye` | 0 | [49](#kbexit-birdseye-missing) |
| `kbexit-discussion-banners` | 0 | [36](#kbexit-discussion-banners-missing) |
| `kbexit-link-gate` | 0 | [2](#kbexit-link-gate-missing) |
| `michaelbelgium-ai-autoreply` | 0 | [3](#michaelbelgium-ai-autoreply-missing) |
| `peopleinside-antiflood` | 0 | [7](#peopleinside-antiflood-missing) |
| `peopleinside-fla-powcaptcha` | 0 | [46](#peopleinside-fla-powcaptcha-missing) |
| `pianotell-flamoji` | 0 | [63](#pianotell-flamoji-missing) |
| `prm-forum-activity` | 0 | [3](#prm-forum-activity-missing) |
| `prm-hero-image` | [1](#prm-hero-image) | 0 |
| `prm-messages` | 0 | [3](#prm-messages-missing) |
| `prm-moderation` | 0 | [1](#prm-moderation-missing) |
| `prm-rank-banner` | 0 | [21](#prm-rank-banner-missing) |
| `prm-trade-feedback` | 0 | [52](#prm-trade-feedback-missing) |
| `quasimo-carousel-grids` | 0 | [23](#quasimo-carousel-grids-missing) |
| `quasimo-tag-sidebar` | 0 | [5](#quasimo-tag-sidebar-missing) |
| `ralkage-account-lockout` | 0 | [7](#ralkage-account-lockout-missing) |
| `ralkage-ad-management` | 0 | [105](#ralkage-ad-management-missing) |
| `ralkage-cap-captcha` | 0 | [10](#ralkage-cap-captcha-missing) |
| `ralkage-civility-filter` | 0 | [44](#ralkage-civility-filter-missing) |
| `ralkage-linked-accounts` | 0 | [54](#ralkage-linked-accounts-missing) |
| `ralkage-profile-messages` | 0 | [27](#ralkage-profile-messages-missing) |
| `resofire-blog-cards` | 0 | [25](#resofire-blog-cards-missing) |
| `resofire-digest-mail` | 0 | [6](#resofire-digest-mail-missing) |
| `resofire-menu-control` | [1](#resofire-menu-control) | 0 |
| `tapao-auto-ai-moderation` | 0 | [19](#tapao-auto-ai-moderation-missing) |
| `tapao-custom-landing-page` | [1](#tapao-custom-landing-page) | 0 |
| `tapao-line-notification` | 0 | [28](#tapao-line-notification-missing) |
| `vlssu-cravatar` | 0 | [2](#vlssu-cravatar-missing) |
| `walsgit-recycle-bin` | [1](#walsgit-recycle-bin) | 0 |
| `yippy-auth-ldap` | 0 | [7](#yippy-auth-ldap-missing) |


## Different translations

Each entry contains the English source string, followed by a diff between the translation from Flarum 1.x (`-` line) and the translation from `et` (`+` line). Changed words are additionally marked as <del>removed</del> and <ins>added</ins> below the diff.


### `fof-user-bio`

#### [`fof-user-bio.admin.setting.allowFormatting_help`](https://weblate.rob006.net/translate/flarum2/fof-user-bio/et/?q=context%3A%3D%22fof-user-bio.admin.setting.allowFormatting_help%22)

> By design, this formatting is separate from post formatting. If the BBCode and/or Markdown extensions are enabled, they will be available to format the bio. No images or embeds are allowed. Extensions that add to the Flarum formatter must \*explicitly\* add support for the bio formatter.

```diff
-See vormindamine ei sõltu postituse vormindamisest. Kui BB-koodi ja/või Markdown laiendused on sisse lülitatud, siis võib neid ka isikukirjelduse vormindamiseks kasutada. Piltide või multimeedia lisamine pole lubatud. Lisaprogrammid, mis laiendavad Flarumi vormindajat, peavad *otseselt* otseselt lubama isiku lühitutvustuses kasutamist.
+See vormindamine ei sõltu postituse vormindamisest. Kui BB-koodi ja/või Markdown laiendused on sisse lülitatud, siis võib neid ka isikukirjelduse vormindamiseks kasutada. Piltide või multimeedia lisamine pole lubatud. Lisaprogrammid, mis laiendavad Flarumi vormindajat, peavad otseselt lubama isiku lühitutvustuses kasutamist.
```

See vormindamine ei sõltu postituse vormindamisest. Kui BB-koodi ja/või Markdown laiendused on sisse lülitatud, siis võib neid ka isikukirjelduse vormindamiseks kasutada. Piltide või multimeedia lisamine pole lubatud. Lisaprogrammid, mis laiendavad Flarumi vormindajat, peavad <del>\*otseselt\* </del>otseselt lubama isiku lühitutvustuses kasutamist.


### `forumaker-magicread`

#### [`forumaker-magicread.admin.settings.enable_pagination`](https://weblate.rob006.net/translate/flarum2/forumaker-magicread/et/?q=context%3A%3D%22forumaker-magicread.admin.settings.enable_pagination%22)

> Add page navigation below the scroll bar

```diff
-Lehekülgedeks jagmine vestluse sees
+Lisa navigeerimine kerimisriba alla
```


### `ianm-syndication`

#### [`ianm-syndication.admin.settings.forum-link-format.help`](https://weblate.rob006.net/translate/flarum2/ianm-syndication/et/?q=context%3A%3D%22ianm-syndication.admin.settings.forum-link-format.help%22)

> The format (Atom or RSS) of the feeds advertised to browsers and feed readers, and of the feed icons when they are shown.

```diff
-Vali, mis vormingut (Atom või RSS) peaks foorumi linkidel kasutama.
+Vali, mis vormingut (Atom või RSS) peaks veebisirvijatele ja uudivoolugejatele ning uudisvoo ikoonidel, kui neid näidatakse.
```

Vali, mis vormingut (Atom või RSS) peaks <del>foorumi</del><ins>veebisirvijatele</ins> <del>linkidel</del><ins>ja</ins> <del>kasutama.</del><ins>uudivoolugejatele ning uudisvoo ikoonidel, kui neid näidatakse.</ins>


### `prm-hero-image`

#### [`prm-hero-image.admin.title`](https://weblate.rob006.net/translate/flarum2/prm-hero-image/et/?q=context%3A%3D%22prm-hero-image.admin.title%22)

> Homepage image

```diff
-Avalehe pilt
+Avalehe pildid
```

Avalehe <del>pilt</del><ins>pildid</ins>


### `resofire-menu-control`

#### [`resofire-menu-control.admin.nav_order.title`](https://weblate.rob006.net/translate/flarum2/resofire-menu-control/et/?q=context%3A%3D%22resofire-menu-control.admin.nav_order.title%22)

> Menu Item Order

```diff
-Menüükirjete järjekord
+Menüülinkide järjekord
```

<del>Menüükirjete</del><ins>Menüülinkide</ins> järjekord


### `tapao-custom-landing-page`

#### [`tapao-custom-landing-page.admin.settings.enabled_label`](https://weblate.rob006.net/translate/flarum2/tapao-custom-landing-page/et/?q=context%3A%3D%22tapao-custom-landing-page.admin.settings.enabled_label%22)

> Enable Custom Landing Page

```diff
-Lülita kohandatud avaleht sisse
+Lülita sisse kohandatud avaleht
```

Lülita <ins>sisse </ins>kohandatud avaleht<del> sisse</del>


### `walsgit-recycle-bin`

#### [`walsgit-recycle-bin.admin.mass_delete_modal.text_start`](https://weblate.rob006.net/translate/flarum2/walsgit-recycle-bin/et/?q=context%3A%3D%22walsgit-recycle-bin.admin.mass_delete_modal.text_start%22)

> Are you sure you want to &lt;u&gt;forever delete&lt;/u&gt; these 

```diff
-Oled sa kindel, et soovid need 
+Oled sa kindel, et soovid need <u>jäädavalt kustutada</u> 
```

Oled sa kindel, et soovid need <ins>&lt;u&gt;jäädavalt kustutada&lt;/u&gt; </ins>


## Missing translations

These strings are translated only in `et`, so there is nothing to inherit from Flarum 1.x - they could be used to fill the gaps there. Each entry contains the English source string, followed by the translation available only in `et`.


### `antoinefr-money` (missing)

#### [`antoinefr-money.admin.settings.cascaderemove`](https://weblate.rob006.net/translate/flarum2/antoinefr-money/et/?q=context%3A%3D%22antoinefr-money.admin.settings.cascaderemove%22)

> Remove money for posts when a discussion is deleted

```diff
+Eemalda postituste eest antud raha, kui vestlus kustutatakse
```

#### [`antoinefr-money.admin.settings.ignore_notifying_users`](https://weblate.rob006.net/translate/flarum2/antoinefr-money/et/?q=context%3A%3D%22antoinefr-money.admin.settings.ignore_notifying_users%22)

> When checking the word count of replies, only focus on the content section

```diff
+Kui kontrollitakse sõnade arvu vastustes, siis keskendu ainult sisu osale
```


### `datlechin-passkey` (missing)

#### [`datlechin-passkey.admin.settings.user_verification_label`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/et/?q=context%3A%3D%22datlechin-passkey.admin.settings.user_verification_label%22)

> User verification

```diff
+Kasutaja kinnitamine
```

#### [`datlechin-passkey.forum.required.set_up`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/et/?q=context%3A%3D%22datlechin-passkey.forum.required.set_up%22)

> Set up now

```diff
+Seadista kohe
```

#### [`datlechin-passkey.forum.settings.add_modal.cancel_button`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/et/?q=context%3A%3D%22datlechin-passkey.forum.settings.add_modal.cancel_button%22)

> Cancel

```diff
+Loobu
```

#### [`datlechin-passkey.forum.settings.add_modal.register_button`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/et/?q=context%3A%3D%22datlechin-passkey.forum.settings.add_modal.register_button%22)

> Register

```diff
+Registreeri
```

#### [`datlechin-passkey.forum.settings.list.added_label`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/et/?q=context%3A%3D%22datlechin-passkey.forum.settings.list.added_label%22)

> Added

```diff
+Lisatud
```

#### [`datlechin-passkey.forum.settings.list.device_only`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/et/?q=context%3A%3D%22datlechin-passkey.forum.settings.list.device_only%22)

> This device only

```diff
+Ainult see seade
```

#### [`datlechin-passkey.forum.settings.list.last_used_label`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/et/?q=context%3A%3D%22datlechin-passkey.forum.settings.list.last_used_label%22)

> Last used

```diff
+Viimati kasutatud
```

#### [`datlechin-passkey.forum.settings.list.never_used`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/et/?q=context%3A%3D%22datlechin-passkey.forum.settings.list.never_used%22)

> Never used

```diff
+Mitte kunagi kasutatud
```

#### [`datlechin-passkey.forum.settings.list.rename_button`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/et/?q=context%3A%3D%22datlechin-passkey.forum.settings.list.rename_button%22)

> Rename

```diff
+Nimeta ümber
```

#### [`datlechin-passkey.forum.settings.list.synced`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/et/?q=context%3A%3D%22datlechin-passkey.forum.settings.list.synced%22)

> Synced

```diff
+Sünkroonitud
```

#### [`datlechin-passkey.forum.settings.rename_modal.cancel_button`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/et/?q=context%3A%3D%22datlechin-passkey.forum.settings.rename_modal.cancel_button%22)

> Cancel

```diff
+Loobu
```

#### [`datlechin-passkey.forum.settings.rename_modal.save_button`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/et/?q=context%3A%3D%22datlechin-passkey.forum.settings.rename_modal.save_button%22)

> Save

```diff
+Salvesta
```

#### [`datlechin-passkey.forum.settings.revoke_modal.cancel_button`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/et/?q=context%3A%3D%22datlechin-passkey.forum.settings.revoke_modal.cancel_button%22)

> Cancel

```diff
+Loobu
```

#### [`datlechin-passkey.forum.suggest.not_now`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/et/?q=context%3A%3D%22datlechin-passkey.forum.suggest.not_now%22)

> Not now

```diff
+Mitte kohe
```


### `el-choco-admin-console` (missing)

#### [`el-choco-admin-console.admin.check`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.check%22)

> {name}: {state}

```diff
+{name}: {state}
```

#### [`el-choco-admin-console.admin.check_cache`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.check_cache%22)

> Cache

```diff
+Vahemälu
```

#### [`el-choco-admin-console.admin.command`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.command%22)

> Command

```diff
+Käsk
```

#### [`el-choco-admin-console.admin.command_placeholder`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.command_placeholder%22)

> e.g. cache:clear

```diff
+nt. cache:clear
```

#### [`el-choco-admin-console.admin.composer_show`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.composer_show%22)

> Show installed packages

```diff
+Näita paigaldatud pakette
```

#### [`el-choco-admin-console.admin.duration`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.duration%22)

> {seconds} s

```diff
+{seconds} s
```

#### [`el-choco-admin-console.admin.error_binary_missing`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.error_binary_missing%22)

> Program {program} was not found.

```diff
+Programmi {program} ei leitud.
```

#### [`el-choco-admin-console.admin.error_command_required`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.error_command_required%22)

> Enter a command.

```diff
+Sisesta käsk.
```

#### [`el-choco-admin-console.admin.error_confirmation`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.error_confirmation%22)

> Changes must be explicitly confirmed.

```diff
+Muudatused tuleb eraldi heaks kiita.
```

#### [`el-choco-admin-console.admin.error_help_usage`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.error_help_usage%22)

> Usage: help command-name

```diff
+Kasutamine: help käsu-nimi
```

#### [`el-choco-admin-console.admin.error_job_file_invalid`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.error_job_file_invalid%22)

> Invalid job file.

```diff
+Vigane töö fail.
```

#### [`el-choco-admin-console.admin.error_job_id_invalid`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.error_job_id_invalid%22)

> Invalid job ID.

```diff
+Vigane töö ID.
```

#### [`el-choco-admin-console.admin.error_job_id_used`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.error_job_id_used%22)

> This job ID is already in use.

```diff
+See töö ID on juba kasutuses.
```

#### [`el-choco-admin-console.admin.error_job_missing`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.error_job_missing%22)

> Job not found.

```diff
+Tööd ei leitud.
```

#### [`el-choco-admin-console.admin.error_lock_file_invalid`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.error_lock_file_invalid%22)

> Invalid lock file.

```diff
+Vigane luku fail.
```

#### [`el-choco-admin-console.admin.error_lock_invalid`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.error_lock_invalid%22)

> Invalid lock.

```diff
+Vigane lukk.
```

#### [`el-choco-admin-console.admin.error_lock_open`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.error_lock_open%22)

> The lock file cannot be opened.

```diff
+Luku faili avamine ebaõnnestus.
```

#### [`el-choco-admin-console.admin.error_method`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.error_method%22)

> Method not allowed.

```diff
+Meetod pole lubatud.
```

#### [`el-choco-admin-console.admin.error_path_unwritable`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.error_path_unwritable%22)

> {path} is not writable.

```diff
+{path} pole kirjutatav.
```

#### [`el-choco-admin-console.admin.error_state_create`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.error_state_create%22)

> The status file cannot be created.

```diff
+Olekufaili loomine ebaõnnestus.
```

#### [`el-choco-admin-console.admin.execute`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.execute%22)

> Run

```diff
+Käivita
```

#### [`el-choco-admin-console.admin.executing`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.executing%22)

> Running …

```diff
+Käib…
```

#### [`el-choco-admin-console.admin.exit`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.exit%22)

> Exit {code}

```diff
+Välju {code}
```

#### [`el-choco-admin-console.admin.eyebrow`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.eyebrow%22)

> MAINTENANCE · ADMINISTRATOR

```diff
+HOOLDAMINE · ADMINISTRAATOR
```

#### [`el-choco-admin-console.admin.helper`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.helper%22)

> CrazyMax helper active

```diff
+CrazyMax aitaja on aktiivne
```

#### [`el-choco-admin-console.admin.history`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.history%22)

> Recent jobs

```diff
+Viimased tööd
```

#### [`el-choco-admin-console.admin.no_commands`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.no_commands%22)

> No matching commands found.

```diff
+Vastavat käsku ei leitud.
```

#### [`el-choco-admin-console.admin.no_history`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.no_history%22)

> No jobs yet.

```diff
+Töid pole veel.
```

#### [`el-choco-admin-console.admin.not_writable`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.not_writable%22)

> not writable

```diff
+pole kirjutatav
```

#### [`el-choco-admin-console.admin.output`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.output%22)

> Output

```diff
+Väljund
```

#### [`el-choco-admin-console.admin.output_label`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.output_label%22)

> Command output

```diff
+Käsu väljund
```

#### [`el-choco-admin-console.admin.queued`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.queued%22)

> Saved. Waiting for the background service.

```diff
+Salvestatud. Oodatakse taustateenust.
```

#### [`el-choco-admin-console.admin.request_failed`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.request_failed%22)

> Request failed. Check the server log.

```diff
+Päring ebaõnnestus. Vaata serveri logi.
```

#### [`el-choco-admin-console.admin.running`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.running%22)

> Command running …

```diff
+Käsk töötab…
```

#### [`el-choco-admin-console.admin.save`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.save%22)

> Save

```diff
+Salvesta
```

#### [`el-choco-admin-console.admin.saving`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.saving%22)

> Saving job …

```diff
+Töö salvestamine …
```

#### [`el-choco-admin-console.admin.search_label`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.search_label%22)

> Search commands

```diff
+Otsi käske
```

#### [`el-choco-admin-console.admin.search_placeholder`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.search_placeholder%22)

> Search commands …

```diff
+Otsi käske…
```

#### [`el-choco-admin-console.admin.status_acknowledged`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.status_acknowledged%22)

> Reviewed in terminal

```diff
+Käsureal üle vaadatud
```

#### [`el-choco-admin-console.admin.status_failed`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.status_failed%22)

> Failed

```diff
+Ebaõnnestus
```

#### [`el-choco-admin-console.admin.status_interrupted`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.status_interrupted%22)

> Interrupted

```diff
+Katkestatud
```

#### [`el-choco-admin-console.admin.status_queued`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.status_queued%22)

> Waiting

```diff
+Ootab
```

#### [`el-choco-admin-console.admin.status_running`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.status_running%22)

> Running

```diff
+Käib
```

#### [`el-choco-admin-console.admin.status_succeeded`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.status_succeeded%22)

> Completed

```diff
+Lõpetatud
```

#### [`el-choco-admin-console.admin.title`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.title%22)

> Admin Console

```diff
+Adminikonsool
```

#### [`el-choco-admin-console.admin.uid`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.uid%22)

> PHP user ID: {uid}

```diff
+PHP kasutaja ID: {uid}
```

#### [`el-choco-admin-console.admin.unknown`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.unknown%22)

> unknown

```diff
+tundmatu
```

#### [`el-choco-admin-console.admin.use_command`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.use_command%22)

> Use command

```diff
+Kasuta käsku
```

#### [`el-choco-admin-console.admin.version`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.version%22)

> Console {version}

```diff
+Konsool {version}
```

#### [`el-choco-admin-console.admin.writable`](https://weblate.rob006.net/translate/flarum2/el-choco-admin-console/et/?q=context%3A%3D%22el-choco-admin-console.admin.writable%22)

> writable

```diff
+kirjutatav
```


### `ernestdefoe-aurora` (missing)

#### [`ernestdefoe-aurora.admin.settings.accent_color`](https://weblate.rob006.net/translate/flarum2/ernestdefoe-aurora/et/?q=context%3A%3D%22ernestdefoe-aurora.admin.settings.accent_color%22)

> Accent color

```diff
+Aksendi värv
```

#### [`ernestdefoe-aurora.admin.settings.animate_background`](https://weblate.rob006.net/translate/flarum2/ernestdefoe-aurora/et/?q=context%3A%3D%22ernestdefoe-aurora.admin.settings.animate_background%22)

> Animate aurora background

```diff
+Animeeri virmalise tausta
```

#### [`ernestdefoe-aurora.admin.settings.glassmorphism`](https://weblate.rob006.net/translate/flarum2/ernestdefoe-aurora/et/?q=context%3A%3D%22ernestdefoe-aurora.admin.settings.glassmorphism%22)

> Enable glassmorphism (frosted panels)

```diff
+Lülita klaasi imitatsioon sisse (matt klaas)
```

#### [`ernestdefoe-aurora.admin.settings.glow`](https://weblate.rob006.net/translate/flarum2/ernestdefoe-aurora/et/?q=context%3A%3D%22ernestdefoe-aurora.admin.settings.glow%22)

> Enable glow effects

```diff
+Luba värvi kumamine
```

#### [`ernestdefoe-aurora.admin.settings.gradient_end`](https://weblate.rob006.net/translate/flarum2/ernestdefoe-aurora/et/?q=context%3A%3D%22ernestdefoe-aurora.admin.settings.gradient_end%22)

> Primary gradient — end color

```diff
+Peamine värviüleminek - lõpu värv
```

#### [`ernestdefoe-aurora.admin.settings.gradient_start`](https://weblate.rob006.net/translate/flarum2/ernestdefoe-aurora/et/?q=context%3A%3D%22ernestdefoe-aurora.admin.settings.gradient_start%22)

> Primary gradient — start color

```diff
+Peamine värviüleminek - alguse värv
```

#### [`ernestdefoe-aurora.forum.palette.apply`](https://weblate.rob006.net/translate/flarum2/ernestdefoe-aurora/et/?q=context%3A%3D%22ernestdefoe-aurora.forum.palette.apply%22)

> Apply {palette} palette

```diff
+Rakenda värviskeem {palette}
```

#### [`ernestdefoe-aurora.forum.palette.aurora`](https://weblate.rob006.net/translate/flarum2/ernestdefoe-aurora/et/?q=context%3A%3D%22ernestdefoe-aurora.forum.palette.aurora%22)

> Aurora

```diff
+Virmalised
```

#### [`ernestdefoe-aurora.forum.palette.button_label`](https://weblate.rob006.net/translate/flarum2/ernestdefoe-aurora/et/?q=context%3A%3D%22ernestdefoe-aurora.forum.palette.button_label%22)

> Choose color palette

```diff
+Vali värviskeem
```

#### [`ernestdefoe-aurora.forum.palette.ember`](https://weblate.rob006.net/translate/flarum2/ernestdefoe-aurora/et/?q=context%3A%3D%22ernestdefoe-aurora.forum.palette.ember%22)

> Ember

```diff
+Süsi
```

#### [`ernestdefoe-aurora.forum.palette.forest`](https://weblate.rob006.net/translate/flarum2/ernestdefoe-aurora/et/?q=context%3A%3D%22ernestdefoe-aurora.forum.palette.forest%22)

> Forest

```diff
+Mets
```

#### [`ernestdefoe-aurora.forum.palette.nebula`](https://weblate.rob006.net/translate/flarum2/ernestdefoe-aurora/et/?q=context%3A%3D%22ernestdefoe-aurora.forum.palette.nebula%22)

> Nebula

```diff
+Udukogu
```

#### [`ernestdefoe-aurora.forum.palette.ocean`](https://weblate.rob006.net/translate/flarum2/ernestdefoe-aurora/et/?q=context%3A%3D%22ernestdefoe-aurora.forum.palette.ocean%22)

> Ocean

```diff
+Ookean
```

#### [`ernestdefoe-aurora.forum.palette.palette`](https://weblate.rob006.net/translate/flarum2/ernestdefoe-aurora/et/?q=context%3A%3D%22ernestdefoe-aurora.forum.palette.palette%22)

> Palette

```diff
+Skeem
```

#### [`ernestdefoe-aurora.forum.palette.sunset`](https://weblate.rob006.net/translate/flarum2/ernestdefoe-aurora/et/?q=context%3A%3D%22ernestdefoe-aurora.forum.palette.sunset%22)

> Sunset

```diff
+Päikeseloojang
```

#### [`ernestdefoe-aurora.forum.palette.title`](https://weblate.rob006.net/translate/flarum2/ernestdefoe-aurora/et/?q=context%3A%3D%22ernestdefoe-aurora.forum.palette.title%22)

> Color palette

```diff
+Värviskeem
```

#### [`ernestdefoe-aurora.forum.widgets.discussions`](https://weblate.rob006.net/translate/flarum2/ernestdefoe-aurora/et/?q=context%3A%3D%22ernestdefoe-aurora.forum.widgets.discussions%22)

> Discussions

```diff
+Vestlused
```

#### [`ernestdefoe-aurora.forum.widgets.members`](https://weblate.rob006.net/translate/flarum2/ernestdefoe-aurora/et/?q=context%3A%3D%22ernestdefoe-aurora.forum.widgets.members%22)

> Members

```diff
+Liikmed
```

#### [`ernestdefoe-aurora.forum.widgets.online`](https://weblate.rob006.net/translate/flarum2/ernestdefoe-aurora/et/?q=context%3A%3D%22ernestdefoe-aurora.forum.widgets.online%22)

> Online now

```diff
+Praegu lehel
```

#### [`ernestdefoe-aurora.forum.widgets.posts`](https://weblate.rob006.net/translate/flarum2/ernestdefoe-aurora/et/?q=context%3A%3D%22ernestdefoe-aurora.forum.widgets.posts%22)

> Posts

```diff
+Postitused
```


### `ffans-creator-declarations` (missing)

#### [`ffans-creator-declarations.forum.display.declaration_separator`](https://weblate.rob006.net/translate/flarum2/ffans-creator-declarations/et/?q=context%3A%3D%22ffans-creator-declarations.forum.display.declaration_separator%22)

> ; 

```diff
+; 
```

#### [`ffans-creator-declarations.forum.display.reference_notice`](https://weblate.rob006.net/translate/flarum2/ffans-creator-declarations/et/?q=context%3A%3D%22ffans-creator-declarations.forum.display.reference_notice%22)

> This content references {source}.

```diff
+See sisu viitab allikale {source}.
```

#### [`ffans-creator-declarations.forum.display.reference_summary`](https://weblate.rob006.net/translate/flarum2/ffans-creator-declarations/et/?q=context%3A%3D%22ffans-creator-declarations.forum.display.reference_summary%22)

> Content was referenced or quoted

```diff
+Sisule viidati või seda tsiteeriti
```

#### [`ffans-creator-declarations.forum.display.repost_notice`](https://weblate.rob006.net/translate/flarum2/ffans-creator-declarations/et/?q=context%3A%3D%22ffans-creator-declarations.forum.display.repost_notice%22)

> This content comes from {source}.

```diff
+See sisu tuleb allikast {source}.
```

#### [`ffans-creator-declarations.forum.info_modal.author_note`](https://weblate.rob006.net/translate/flarum2/ffans-creator-declarations/et/?q=context%3A%3D%22ffans-creator-declarations.forum.info_modal.author_note%22)

> Author's note: 

```diff
+Autori märkus: 
```

#### [`ffans-creator-declarations.forum.info_modal.heading`](https://weblate.rob006.net/translate/flarum2/ffans-creator-declarations/et/?q=context%3A%3D%22ffans-creator-declarations.forum.info_modal.heading%22)

> Why am I seeing this notice?

```diff
+Miks ma seda teadet näen?
```

#### [`ffans-creator-declarations.forum.info_modal.reference`](https://weblate.rob006.net/translate/flarum2/ffans-creator-declarations/et/?q=context%3A%3D%22ffans-creator-declarations.forum.info_modal.reference%22)

> Reference: 

```diff
+Viide: 
```

#### [`ffans-creator-declarations.forum.info_modal.source`](https://weblate.rob006.net/translate/flarum2/ffans-creator-declarations/et/?q=context%3A%3D%22ffans-creator-declarations.forum.info_modal.source%22)

> Source: 

```diff
+Allikas: 
```

#### [`ffans-creator-declarations.forum.modal.link_title_placeholder`](https://weblate.rob006.net/translate/flarum2/ffans-creator-declarations/et/?q=context%3A%3D%22ffans-creator-declarations.forum.modal.link_title_placeholder%22)

> Link name (optional)

```diff
+Lingi nimi (valikuline)
```

#### [`ffans-creator-declarations.forum.modal.selection_count`](https://weblate.rob006.net/translate/flarum2/ffans-creator-declarations/et/?q=context%3A%3D%22ffans-creator-declarations.forum.modal.selection_count%22)

> Selected {selected} / {max}

```diff
+Valitud {selected} / {max}
```

#### [`ffans-creator-declarations.lib.categories.authenticity`](https://weblate.rob006.net/translate/flarum2/ffans-creator-declarations/et/?q=context%3A%3D%22ffans-creator-declarations.lib.categories.authenticity%22)

> Authenticity

```diff
+Autentsus
```

#### [`ffans-creator-declarations.lib.categories.source`](https://weblate.rob006.net/translate/flarum2/ffans-creator-declarations/et/?q=context%3A%3D%22ffans-creator-declarations.lib.categories.source%22)

> Content source

```diff
+Sisu allikas
```

#### [`ffans-creator-declarations.lib.declarations.ai_generated.label`](https://weblate.rob006.net/translate/flarum2/ffans-creator-declarations/et/?q=context%3A%3D%22ffans-creator-declarations.lib.declarations.ai_generated.label%22)

> AI-generated content

```diff
+AI-ga loodud sisu
```

#### [`ffans-creator-declarations.lib.declarations.fictional.label`](https://weblate.rob006.net/translate/flarum2/ffans-creator-declarations/et/?q=context%3A%3D%22ffans-creator-declarations.lib.declarations.fictional.label%22)

> Fictional or staged content

```diff
+Väljamõeldud või lavastatud sisu
```

#### [`ffans-creator-declarations.lib.declarations.original.label`](https://weblate.rob006.net/translate/flarum2/ffans-creator-declarations/et/?q=context%3A%3D%22ffans-creator-declarations.lib.declarations.original.label%22)

> Original content

```diff
+Originaalsisu
```

#### [`ffans-creator-declarations.lib.declarations.personal_opinion.label`](https://weblate.rob006.net/translate/flarum2/ffans-creator-declarations/et/?q=context%3A%3D%22ffans-creator-declarations.lib.declarations.personal_opinion.label%22)

> Personal opinions or perspectives

```diff
+Isiklikud arvamused või vaatenurgad
```

#### [`ffans-creator-declarations.lib.declarations.professional.label`](https://weblate.rob006.net/translate/flarum2/ffans-creator-declarations/et/?q=context%3A%3D%22ffans-creator-declarations.lib.declarations.professional.label%22)

> Dangerous behavior; do not imitate

```diff
+Ohtlik käitumine. Ära jäljenda
```

#### [`ffans-creator-declarations.lib.declarations.reference.label`](https://weblate.rob006.net/translate/flarum2/ffans-creator-declarations/et/?q=context%3A%3D%22ffans-creator-declarations.lib.declarations.reference.label%22)

> Referenced or quoted content

```diff
+Viidatud või tsiteeritud sisu
```

#### [`ffans-creator-declarations.lib.declarations.repost.label`](https://weblate.rob006.net/translate/flarum2/ffans-creator-declarations/et/?q=context%3A%3D%22ffans-creator-declarations.lib.declarations.repost.label%22)

> Reposted content

```diff
+Uuesti postitatud sisu
```

#### [`ffans-creator-declarations.lib.declarations.sensitive.label`](https://weblate.rob006.net/translate/flarum2/ffans-creator-declarations/et/?q=context%3A%3D%22ffans-creator-declarations.lib.declarations.sensitive.label%22)

> Potentially disturbing

```diff
+Otentsiaalselt häiriv
```


### `ffans-threadmarks` (missing)

#### [`ffans-threadmarks.admin.edit_type_modal.delete_button`](https://weblate.rob006.net/translate/flarum2/ffans-threadmarks/et/?q=context%3A%3D%22ffans-threadmarks.admin.edit_type_modal.delete_button%22)

> =&gt; core.ref.delete

```diff
+=> core.ref.delete
```

#### [`ffans-threadmarks.admin.edit_type_modal.submit_button`](https://weblate.rob006.net/translate/flarum2/ffans-threadmarks/et/?q=context%3A%3D%22ffans-threadmarks.admin.edit_type_modal.submit_button%22)

> =&gt; ffans-threadmarks.ref.save

```diff
+=> ffans-threadmarks.ref.save
```

#### [`ffans-threadmarks.admin.types.add_button`](https://weblate.rob006.net/translate/flarum2/ffans-threadmarks/et/?q=context%3A%3D%22ffans-threadmarks.admin.types.add_button%22)

> Add Type

```diff
+Lisa liik
```

#### [`ffans-threadmarks.admin.types.key_heading`](https://weblate.rob006.net/translate/flarum2/ffans-threadmarks/et/?q=context%3A%3D%22ffans-threadmarks.admin.types.key_heading%22)

> =&gt; ffans-threadmarks.ref.key

```diff
+=> ffans-threadmarks.ref.key
```

#### [`ffans-threadmarks.admin.types.source_heading`](https://weblate.rob006.net/translate/flarum2/ffans-threadmarks/et/?q=context%3A%3D%22ffans-threadmarks.admin.types.source_heading%22)

> Source

```diff
+Allikas
```

#### [`ffans-threadmarks.admin.types.type_heading`](https://weblate.rob006.net/translate/flarum2/ffans-threadmarks/et/?q=context%3A%3D%22ffans-threadmarks.admin.types.type_heading%22)

> =&gt; ffans-threadmarks.ref.type

```diff
+=> ffans-threadmarks.ref.type
```

#### [`ffans-threadmarks.forum.directory.discussion_filter`](https://weblate.rob006.net/translate/flarum2/ffans-threadmarks/et/?q=context%3A%3D%22ffans-threadmarks.forum.directory.discussion_filter%22)

> =&gt; ffans-threadmarks.ref.discussion

```diff
+=> ffans-threadmarks.ref.discussion
```

#### [`ffans-threadmarks.forum.directory.hide_button`](https://weblate.rob006.net/translate/flarum2/ffans-threadmarks/et/?q=context%3A%3D%22ffans-threadmarks.forum.directory.hide_button%22)

> =&gt; ffans-threadmarks.ref.threadmarks

```diff
+=> ffans-threadmarks.ref.threadmarks
```

#### [`ffans-threadmarks.forum.directory.personal_filter`](https://weblate.rob006.net/translate/flarum2/ffans-threadmarks/et/?q=context%3A%3D%22ffans-threadmarks.forum.directory.personal_filter%22)

> =&gt; ffans-threadmarks.ref.mine

```diff
+=> ffans-threadmarks.ref.mine
```

#### [`ffans-threadmarks.forum.directory.show_button`](https://weblate.rob006.net/translate/flarum2/ffans-threadmarks/et/?q=context%3A%3D%22ffans-threadmarks.forum.directory.show_button%22)

> =&gt; ffans-threadmarks.ref.threadmarks

```diff
+=> ffans-threadmarks.ref.threadmarks
```

#### [`ffans-threadmarks.forum.directory.title`](https://weblate.rob006.net/translate/flarum2/ffans-threadmarks/et/?q=context%3A%3D%22ffans-threadmarks.forum.directory.title%22)

> =&gt; ffans-threadmarks.ref.threadmarks

```diff
+=> ffans-threadmarks.ref.threadmarks
```

#### [`ffans-threadmarks.forum.discussion_controls.show_threadmarks_button`](https://weblate.rob006.net/translate/flarum2/ffans-threadmarks/et/?q=context%3A%3D%22ffans-threadmarks.forum.discussion_controls.show_threadmarks_button%22)

> =&gt; ffans-threadmarks.ref.threadmarks

```diff
+=> ffans-threadmarks.ref.threadmarks
```

#### [`ffans-threadmarks.forum.manage_modal.delete_button`](https://weblate.rob006.net/translate/flarum2/ffans-threadmarks/et/?q=context%3A%3D%22ffans-threadmarks.forum.manage_modal.delete_button%22)

> =&gt; core.ref.delete

```diff
+=> core.ref.delete
```

#### [`ffans-threadmarks.forum.manage_modal.discussion_tab`](https://weblate.rob006.net/translate/flarum2/ffans-threadmarks/et/?q=context%3A%3D%22ffans-threadmarks.forum.manage_modal.discussion_tab%22)

> =&gt; ffans-threadmarks.ref.discussion

```diff
+=> ffans-threadmarks.ref.discussion
```

#### [`ffans-threadmarks.forum.manage_modal.loading_text`](https://weblate.rob006.net/translate/flarum2/ffans-threadmarks/et/?q=context%3A%3D%22ffans-threadmarks.forum.manage_modal.loading_text%22)

> =&gt; core.ref.loading

```diff
+=> core.ref.loading
```

#### [`ffans-threadmarks.forum.manage_modal.save_button`](https://weblate.rob006.net/translate/flarum2/ffans-threadmarks/et/?q=context%3A%3D%22ffans-threadmarks.forum.manage_modal.save_button%22)

> =&gt; ffans-threadmarks.ref.save

```diff
+=> ffans-threadmarks.ref.save
```

#### [`ffans-threadmarks.forum.manage_modal.type_label`](https://weblate.rob006.net/translate/flarum2/ffans-threadmarks/et/?q=context%3A%3D%22ffans-threadmarks.forum.manage_modal.type_label%22)

> =&gt; ffans-threadmarks.ref.type

```diff
+=> ffans-threadmarks.ref.type
```

#### [`ffans-threadmarks.forum.threadmark.mine_badge`](https://weblate.rob006.net/translate/flarum2/ffans-threadmarks/et/?q=context%3A%3D%22ffans-threadmarks.forum.threadmark.mine_badge%22)

> =&gt; ffans-threadmarks.ref.mine

```diff
+=> ffans-threadmarks.ref.mine
```

#### [`ffans-threadmarks.lib.type_form.color_label`](https://weblate.rob006.net/translate/flarum2/ffans-threadmarks/et/?q=context%3A%3D%22ffans-threadmarks.lib.type_form.color_label%22)

> =&gt; core.ref.color

```diff
+=> core.ref.color
```

#### [`ffans-threadmarks.lib.type_form.icon_label`](https://weblate.rob006.net/translate/flarum2/ffans-threadmarks/et/?q=context%3A%3D%22ffans-threadmarks.lib.type_form.icon_label%22)

> =&gt; core.ref.icon

```diff
+=> core.ref.icon
```

#### [`ffans-threadmarks.lib.type_form.key_label`](https://weblate.rob006.net/translate/flarum2/ffans-threadmarks/et/?q=context%3A%3D%22ffans-threadmarks.lib.type_form.key_label%22)

> =&gt; ffans-threadmarks.ref.key

```diff
+=> ffans-threadmarks.ref.key
```

#### [`ffans-threadmarks.ref.save`](https://weblate.rob006.net/translate/flarum2/ffans-threadmarks/et/?q=context%3A%3D%22ffans-threadmarks.ref.save%22)

> Save

```diff
+Salvesta
```


### `flarum-audit` (missing)

#### [`flarum-audit.admin.limitedSettings.introduction`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.admin.limitedSettings.introduction%22)

> Configure what users with the limited access permissions can see

```diff
+Seadista, mida piiratud õigustega kasutajad näevad
```

#### [`flarum-audit.admin.limitedSettings.requiresExtension`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.admin.limitedSettings.requiresExtension%22)

> Requires extension {extension}

```diff
+Nõuab lisaprogrammi {extension}
```

#### [`flarum-audit.admin.limitedSettings.title`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.admin.limitedSettings.title%22)

> Limited access settings

```diff
+Piiratud ligipääsuseaded
```

#### [`flarum-audit.admin.permissions.viewLimited`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.admin.permissions.viewLimited%22)

> View limited audit log

```diff
+Piiratud logi vaatamine
```

#### [`flarum-audit.forum.modal.all-title`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.forum.modal.all-title%22)

> Audit Log

```diff
+Auditi logi
```

#### [`flarum-audit.forum.modal.discussion-title`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.forum.modal.discussion-title%22)

> Discussion Audit Log

```diff
+Vestluse logi
```

#### [`flarum-audit.forum.modal.user-title`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.forum.modal.user-title%22)

> User Audit Log

```diff
+Kasutaja auditi logi
```

#### [`flarum-audit.lib.browser.cache_cleared`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.cache_cleared%22)

> Manually cleared the cache

```diff
+Tühjendas käsitsi vahemälu
```

#### [`flarum-audit.lib.browser.client.access_token`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.client.access_token%22)

> Access token

```diff
+Ligipääsu kontrollkood
```

#### [`flarum-audit.lib.browser.controls.filterClient`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.controls.filterClient%22)

> Show logs by this client type

```diff
+Näita selle kliendi liigi logisid
```

#### [`flarum-audit.lib.browser.controls.filterDiscussion`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.controls.filterDiscussion%22)

> Show logs affecting the same discussion

```diff
+Näita logisid, mis mõjutavad sama vestlust
```

#### [`flarum-audit.lib.browser.controls.filterIp`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.controls.filterIp%22)

> Show logs by this IP

```diff
+Näita selle IP logisid
```

#### [`flarum-audit.lib.browser.controls.hideRaw`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.controls.hideRaw%22)

> Hide raw log

```diff
+Peida toorlogi
```

#### [`flarum-audit.lib.browser.controls.showRaw`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.controls.showRaw%22)

> Show raw log

```diff
+Näita toorlogi
```

#### [`flarum-audit.lib.browser.deletedResource.discussion`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.deletedResource.discussion%22)

> Discussion #{id}

```diff
+Vestlus {id}
```

#### [`flarum-audit.lib.browser.deletedResource.group`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.deletedResource.group%22)

> Group #{id}

```diff
+Grupp {id}
```

#### [`flarum-audit.lib.browser.deletedResource.post`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.deletedResource.post%22)

> Post #{id}

```diff
+Postitus {id}
```

#### [`flarum-audit.lib.browser.discussion.created`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.discussion.created%22)

> Started discussion {discussion}

```diff
+Alusti vestlust {discussion}
```

#### [`flarum-audit.lib.browser.discussion.deleted`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.discussion.deleted%22)

> Deleted discussion {discussion}

```diff
+Kustutatud vestlused {discussion}
```

#### [`flarum-audit.lib.browser.discussion.hidden`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.discussion.hidden%22)

> Hid discussion {discussion}

```diff
+Peida vestlus {discussion}
```

#### [`flarum-audit.lib.browser.discussion.restored`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.discussion.restored%22)

> Restored discussion {discussion}

```diff
+Vestlus {discussion} taastati
```

#### [`flarum-audit.lib.browser.empty`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.empty%22)

> No results

```diff
+Tulemusi pole
```

#### [`flarum-audit.lib.browser.extension.disabled`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.extension.disabled%22)

> Disabled extension {package}

```diff
+Lisaprogrammi {package} lülitati välja
```

#### [`flarum-audit.lib.browser.extension.enabled`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.extension.enabled%22)

> Enabled extension {package}

```diff
+Lisaprogramm {package} lülitati sisse
```

#### [`flarum-audit.lib.browser.extension.uninstalled`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.extension.uninstalled%22)

> Uninstalled extension {package}

```diff
+Eemaldati lisaprogramm {package}
```

#### [`flarum-audit.lib.browser.filterPlaceholder`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.filterPlaceholder%22)

> Filter logs

```diff
+Filtreeri logi
```

#### [`flarum-audit.lib.browser.filters.user`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.filters.user%22)

> The user the action affected, by username.

```diff
+Kasutaja, keda toiming mõjutas, kasutajanime järgi.
```

#### [`flarum-audit.lib.browser.help.toggle`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.help.toggle%22)

> Search help

```diff
+Otsingu abi
```

#### [`flarum-audit.lib.browser.post.created`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.post.created%22)

> Created a {post} in {discussion}

```diff
+Lõi postituse {post} vestlusesse {discussion}
```

#### [`flarum-audit.lib.browser.setting_changed`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.setting_changed%22)

> Edited setting {key}

```diff
+Muudeti sätet {key}
```

#### [`flarum-audit.lib.browser.user.activated`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.user.activated%22)

> Activated {username}'s account manually

```diff
+Aktiveeris kasutaja {username} konto käsitsi
```

#### [`flarum-audit.lib.browser.user.activated_with_email`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.user.activated_with_email%22)

> Activated {username}'s account via confirmation link

```diff
+Aktiveeris kasutaja {username} konto kinnituslingiga
```

#### [`flarum-audit.lib.browser.user.avatar_changed`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.user.avatar_changed%22)

> Changed {username}'s avatar

```diff
+Muutis kasutaja {username} avatari
```

#### [`flarum-audit.lib.browser.user.avatar_removed`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.user.avatar_removed%22)

> Removed {username}'s avatar

```diff
+Kasutaja {username} avatar eemaldati
```

#### [`flarum-audit.lib.browser.user.created`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.user.created%22)

> Created {username}'s account

```diff
+Loodi kasutaja {username} konto
```

#### [`flarum-audit.lib.browser.user.deleted`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.user.deleted%22)

> Deleted {username}

```diff
+Kustutati {username}
```

#### [`flarum-audit.lib.browser.user.logged_in`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.user.logged_in%22)

> Logged in {username} account

```diff
+Logis sisse kasutaja {username} konto
```

#### [`flarum-audit.lib.browser.user.logged_out`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.user.logged_out%22)

> Logged out {username} account

```diff
+Logis välja kasutaja {username} konto
```

#### [`flarum-audit.lib.browser.user.password_changed`](https://weblate.rob006.net/translate/flarum2/flarum-audit/et/?q=context%3A%3D%22flarum-audit.lib.browser.user.password_changed%22)

> Changed {username}'s password

```diff
+Muutis kasutaja {username} parooli
```


### `flarum-gdpr` (missing)

#### [`flarum-gdpr.admin.gdpr_page.user_table_data.nullable`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/et/?q=context%3A%3D%22flarum-gdpr.admin.gdpr_page.user_table_data.nullable%22)

> Nullable

```diff
+Nullitav
```


### `floxum-payments` (missing)

#### [`core.forum.index_sort.mostBacked_button`](https://weblate.rob006.net/translate/flarum2/floxum-payments/et/?q=context%3A%3D%22core.forum.index_sort.mostBacked_button%22)

> Most backed

```diff
+Enim toetatud
```

#### [`floxum-payments.forum.accept-terms-modal.continue_button`](https://weblate.rob006.net/translate/flarum2/floxum-payments/et/?q=context%3A%3D%22floxum-payments.forum.accept-terms-modal.continue_button%22)

> Continue Payment

```diff
+Jätka maksmist
```

#### [`floxum-payments.forum.accept-terms-modal.title`](https://weblate.rob006.net/translate/flarum2/floxum-payments/et/?q=context%3A%3D%22floxum-payments.forum.accept-terms-modal.title%22)

> Accept Terms

```diff
+Nõustu tingimustega
```

#### [`floxum-payments.forum.access-portal.options`](https://weblate.rob006.net/translate/flarum2/floxum-payments/et/?q=context%3A%3D%22floxum-payments.forum.access-portal.options%22)

> options

```diff
+valikud
```

#### [`floxum-payments.forum.access-portal.purchase`](https://weblate.rob006.net/translate/flarum2/floxum-payments/et/?q=context%3A%3D%22floxum-payments.forum.access-portal.purchase%22)

> purchase

```diff
+osta
```

#### [`floxum-payments.forum.access-portal.subscribed`](https://weblate.rob006.net/translate/flarum2/floxum-payments/et/?q=context%3A%3D%22floxum-payments.forum.access-portal.subscribed%22)

> subscribed

```diff
+tellitud
```

#### [`floxum-payments.forum.backers-widget.none`](https://weblate.rob006.net/translate/flarum2/floxum-payments/et/?q=context%3A%3D%22floxum-payments.forum.backers-widget.none%22)

> No backers yet.

```diff
+Toetajaid pole veel
```

#### [`floxum-payments.forum.choose-bounty-amount-modal.checkout-control`](https://weblate.rob006.net/translate/flarum2/floxum-payments/et/?q=context%3A%3D%22floxum-payments.forum.choose-bounty-amount-modal.checkout-control%22)

> Checkout

```diff
+Kassa
```

#### [`floxum-payments.forum.nav.user_subscriptions`](https://weblate.rob006.net/translate/flarum2/floxum-payments/et/?q=context%3A%3D%22floxum-payments.forum.nav.user_subscriptions%22)

> Subscriptions

```diff
+Tellimused
```

#### [`floxum-payments.forum.pay-to-post.purchase`](https://weblate.rob006.net/translate/flarum2/floxum-payments/et/?q=context%3A%3D%22floxum-payments.forum.pay-to-post.purchase%22)

> Purchase to Publish

```diff
+Osta avaldamisõigus
```

#### [`floxum-payments.forum.pay-to-post.purchase-control`](https://weblate.rob006.net/translate/flarum2/floxum-payments/et/?q=context%3A%3D%22floxum-payments.forum.pay-to-post.purchase-control%22)

> Pay to Publish

```diff
+Avaldamiseks maksa
```

#### [`floxum-payments.forum.pay-to-view.purchase-completed`](https://weblate.rob006.net/translate/flarum2/floxum-payments/et/?q=context%3A%3D%22floxum-payments.forum.pay-to-view.purchase-completed%22)

> Unlocked

```diff
+Lukustamata
```

#### [`floxum-payments.forum.pay-to-view.purchase-control`](https://weblate.rob006.net/translate/flarum2/floxum-payments/et/?q=context%3A%3D%22floxum-payments.forum.pay-to-view.purchase-control%22)

> Pay to View

```diff
+Vaatamiseks maksa
```

#### [`floxum-payments.forum.subscription-card.cancel-control`](https://weblate.rob006.net/translate/flarum2/floxum-payments/et/?q=context%3A%3D%22floxum-payments.forum.subscription-card.cancel-control%22)

> Cancel

```diff
+Loobu
```

#### [`floxum-payments.forum.subscription-card.pta`](https://weblate.rob006.net/translate/flarum2/floxum-payments/et/?q=context%3A%3D%22floxum-payments.forum.subscription-card.pta%22)

> Paid to access

```diff
+Ligipääsemiseks maksa
```

#### [`floxum-payments.forum.subscription-card.ptv`](https://weblate.rob006.net/translate/flarum2/floxum-payments/et/?q=context%3A%3D%22floxum-payments.forum.subscription-card.ptv%22)

> Paid to view

```diff
+Vaatamiseks maksa
```


### `fof-badges` (missing)

#### [`fof-badges.admin.active`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.active%22)

> Active

```diff
+Aktiivne
```

#### [`fof-badges.admin.appearance`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.appearance%22)

> Appearance

```diff
+Välimus
```

#### [`fof-badges.admin.assign`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.assign%22)

> Assign

```diff
+Määra
```

#### [`fof-badges.admin.assign_badge`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.assign_badge%22)

> Assign: {badge}

```diff
+Määra: {badge}
```

#### [`fof-badges.admin.assign_reason`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.assign_reason%22)

> Reason (optional)

```diff
+Põhjus (valik)
```

#### [`fof-badges.admin.automatic`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.automatic%22)

> Automatic

```diff
+Automaatne
```

#### [`fof-badges.admin.background_color`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.background_color%22)

> Background Color

```diff
+Taustavärv
```

#### [`fof-badges.admin.badge_category`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.badge_category%22)

> Category

```diff
+Kategooria
```

#### [`fof-badges.admin.badge_description`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.badge_description%22)

> Description

```diff
+Kirjeldus
```

#### [`fof-badges.admin.badge_name`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.badge_name%22)

> Name

```diff
+Nimi
```

#### [`fof-badges.admin.cancel`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.cancel%22)

> Cancel

```diff
+Loobu
```

#### [`fof-badges.admin.category_enabled`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.category_enabled%22)

> Enabled

```diff
+Sisse lülitatud
```

#### [`fof-badges.admin.category_name`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.category_name%22)

> Name

```diff
+Nimi
```

#### [`fof-badges.admin.category_name_placeholder`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.category_name_placeholder%22)

> e.g., "Achievement Badges"

```diff
+nt. "Saavutuste märgid"
```

#### [`fof-badges.admin.category_slug_placeholder`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.category_slug_placeholder%22)

> e.g., "achievements"

```diff
+nt. "saavutused"
```

#### [`fof-badges.admin.clear_selection`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.clear_selection%22)

> Clear selection

```diff
+Tühjenda valik
```

#### [`fof-badges.admin.create_badge`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.create_badge%22)

> Create Badge

```diff
+Loo märk
```

#### [`fof-badges.admin.create_category`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.create_category%22)

> Create Category

```diff
+Loo kategooria
```

#### [`fof-badges.admin.delete`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.delete%22)

> Delete

```diff
+Kustuta
```

#### [`fof-badges.admin.disabled`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.disabled%22)

> Disabled

```diff
+Välja lülitatud
```

#### [`fof-badges.admin.earned_count`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.earned_count%22)

> {count} earned

```diff
+{count} teenitud
```

#### [`fof-badges.admin.edit`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.edit%22)

> Edit

```diff
+Muuda
```

#### [`fof-badges.admin.edit_badge`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.edit_badge%22)

> Edit Badge

```diff
+Muuda märki
```

#### [`fof-badges.admin.edit_category`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.edit_category%22)

> Edit Category

```diff
+Muuda kategooriat
```

#### [`fof-badges.admin.enabled`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.enabled%22)

> Enabled

```diff
+Sisse lülitatud
```

#### [`fof-badges.admin.granted_by_system`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.granted_by_system%22)

> System

```diff
+Süsteem
```

#### [`fof-badges.admin.headers.badges`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.headers.badges%22)

> Badges

```diff
+Märgid
```

#### [`fof-badges.admin.headers.description`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.headers.description%22)

> Description

```diff
+Kirjeldus
```

#### [`fof-badges.admin.headers.earned`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.headers.earned%22)

> Earned

```diff
+Teenitud
```

#### [`fof-badges.admin.headers.icon`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.headers.icon%22)

> Icon

```diff
+Ikoon
```

#### [`fof-badges.admin.headers.name`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.headers.name%22)

> Name

```diff
+Nimi
```

#### [`fof-badges.admin.headers.order`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.headers.order%22)

> Order

```diff
+Järjekord
```

#### [`fof-badges.admin.headers.rarity`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.headers.rarity%22)

> Rarity

```diff
+Haruldus
```

#### [`fof-badges.admin.headers.status`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.headers.status%22)

> Status

```diff
+Staatus
```

#### [`fof-badges.admin.headers.type`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.headers.type%22)

> Type

```diff
+Liik
```

#### [`fof-badges.admin.icon_color`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.icon_color%22)

> Icon Color

```diff
+Ikooni värv
```

#### [`fof-badges.admin.icon_picker.collapse`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.icon_picker.collapse%22)

> Hide icon picker

```diff
+Peida ikoonivalija
```

#### [`fof-badges.admin.icon_picker.expand`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.icon_picker.expand%22)

> Show icon picker

```diff
+Näita ikoonivalijat
```

#### [`fof-badges.admin.inactive`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.inactive%22)

> Inactive

```diff
+Mitteaktiivne
```

#### [`fof-badges.admin.is_active`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.is_active%22)

> Active

```diff
+Aktiivne
```

#### [`fof-badges.admin.manual`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.manual%22)

> Manual

```diff
+Käsitsi
```

#### [`fof-badges.admin.metrics.has_avatar`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.metrics.has_avatar%22)

> Has Avatar

```diff
+On avatar
```

#### [`fof-badges.admin.metrics.member_days`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.metrics.member_days%22)

> Days as Member

```diff
+Päevi liikmena
```

#### [`fof-badges.admin.metrics.post_count`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.metrics.post_count%22)

> Post Count

```diff
+Postituste arv
```

#### [`fof-badges.admin.move_down`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.move_down%22)

> Move down

```diff
+Liiguta alla
```

#### [`fof-badges.admin.move_up`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.move_up%22)

> Move up

```diff
+Liiguta üles
```

#### [`fof-badges.admin.next`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.next%22)

> Next

```diff
+Järgmine
```

#### [`fof-badges.admin.no_category`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.no_category%22)

> No category

```diff
+Kategooriat pole
```

#### [`fof-badges.admin.no_users_found`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.no_users_found%22)

> No users found

```diff
+Kasutajat ei leitud
```

#### [`fof-badges.admin.permissions.give_manually`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.permissions.give_manually%22)

> Manually assign badges

```diff
+Määra märke käsitsi
```

#### [`fof-badges.admin.permissions.moderate`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.permissions.moderate%22)

> Manage badges

```diff
+Halda märke
```

#### [`fof-badges.admin.preview`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.preview%22)

> Preview

```diff
+Eelvaade
```

#### [`fof-badges.admin.previous`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.previous%22)

> Previous

```diff
+Eelmine
```

#### [`fof-badges.admin.recalculate`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.recalculate%22)

> Recalculate

```diff
+Arvuta uuesti
```

#### [`fof-badges.admin.recalculate_tab.badges_to_check`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.recalculate_tab.badges_to_check%22)

> Badges to check

```diff
+Märgid, mida kontrollida
```

#### [`fof-badges.admin.recalculate_tab.jobs_title`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.recalculate_tab.jobs_title%22)

> Job History

```diff
+Töö ajalugu
```

#### [`fof-badges.admin.recalculate_tab.show_more`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.recalculate_tab.show_more%22)

> Show {count} more

```diff
+Näita veel {count}
```

#### [`fof-badges.admin.recalculate_tab.title`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.recalculate_tab.title%22)

> Start Recalculation

```diff
+Alusta uuesti arvutamist
```

#### [`fof-badges.admin.recalculate_tab.total_users`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.recalculate_tab.total_users%22)

> Total users

```diff
+Kasutajaid kokku
```

#### [`fof-badges.admin.recalculation.auto_refresh_off`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.recalculation.auto_refresh_off%22)

> Auto-refresh

```diff
+Värskenda automaatselt
```

#### [`fof-badges.admin.recalculation.cancel`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.recalculation.cancel%22)

> Cancel

```diff
+Loobu
```

#### [`fof-badges.admin.recalculation_jobs.button`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.recalculation_jobs.button%22)

> Jobs

```diff
+Tööd
```

#### [`fof-badges.admin.recalculation_jobs.cancel`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.recalculation_jobs.cancel%22)

> Cancel

```diff
+Loobu
```

#### [`fof-badges.admin.recalculation_jobs.mark_failed`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.recalculation_jobs.mark_failed%22)

> Mark as Failed

```diff
+Märgi ebaõnnestunuks
```

#### [`fof-badges.admin.recalculation_jobs.status.cancelled`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.recalculation_jobs.status.cancelled%22)

> Cancelled

```diff
+Tühistatud
```

#### [`fof-badges.admin.recalculation_jobs.status.completed`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.recalculation_jobs.status.completed%22)

> Completed

```diff
+Lõpetatud
```

#### [`fof-badges.admin.recalculation_jobs.status.failed`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.recalculation_jobs.status.failed%22)

> Failed

```diff
+Ebaõnnestus
```

#### [`fof-badges.admin.recalculation_jobs.status.pending`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.recalculation_jobs.status.pending%22)

> Pending

```diff
+Ootel
```

#### [`fof-badges.admin.recalculation_jobs.status.running`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.recalculation_jobs.status.running%22)

> Running

```diff
+Käimas
```

#### [`fof-badges.admin.revoke`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.revoke%22)

> Revoke

```diff
+Tühista
```

#### [`fof-badges.admin.save`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.save%22)

> Save

```diff
+Salvesta
```

#### [`fof-badges.admin.settings.display_title`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.settings.display_title%22)

> Display Settings

```diff
+Näitamise seaded
```

#### [`fof-badges.admin.settings.new_badge_highlight`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.settings.new_badge_highlight%22)

> Show "NEW" tag on recently earned badges

```diff
+Näita hiljuti teenitud märkide kõrval silti "UUS"
```

#### [`fof-badges.admin.settings.new_badge_highlight_help`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.settings.new_badge_highlight_help%22)

> Displays a "NEW" tag on badges earned within the last 7 days.

```diff
+Näitab viimase 7 päeva jooksul teenitud märkide kõrval silti "UUS".
```

#### [`fof-badges.admin.settings.primary_badge_hidden`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.settings.primary_badge_hidden%22)

> Hidden

```diff
+Peidetud
```

#### [`fof-badges.admin.settings.primary_badge_icon`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.settings.primary_badge_icon%22)

> Icon only

```diff
+Ainult ikoon
```

#### [`fof-badges.admin.settings.primary_badge_icon_name`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.settings.primary_badge_icon_name%22)

> Icon and name

```diff
+Ikoon ja nimi
```

#### [`fof-badges.admin.settings.save`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.settings.save%22)

> Save Settings

```diff
+Salvesta seaded
```

#### [`fof-badges.admin.settings.save_error`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.settings.save_error%22)

> Failed to save settings.

```diff
+Seadete salvestamine ebaõnnestus.
```

#### [`fof-badges.admin.settings.saved`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.settings.saved%22)

> Settings saved successfully.

```diff
+Seaded on salvestatud.
```

#### [`fof-badges.admin.settings.show_badges_on_user_card`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.settings.show_badges_on_user_card%22)

> Show badges on user card

```diff
+Näita märke kasutaja kaardil
```

#### [`fof-badges.admin.status`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.status%22)

> Status

```diff
+Staatus
```

#### [`fof-badges.admin.tab_assign`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.tab_assign%22)

> Assign

```diff
+Määra
```

#### [`fof-badges.admin.tabs.badges`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.tabs.badges%22)

> Badges

```diff
+Märgid
```

#### [`fof-badges.admin.tabs.categories`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.tabs.categories%22)

> Categories

```diff
+Kategooriad
```

#### [`fof-badges.admin.tabs.recalculation`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.tabs.recalculation%22)

> Recalculation

```diff
+Ümberarvutamine
```

#### [`fof-badges.admin.tabs.settings`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.tabs.settings%22)

> Settings

```diff
+Seaded
```

#### [`fof-badges.admin.trigger_builder.add_condition`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.trigger_builder.add_condition%22)

> Add Condition

```diff
+Lisa tingimus
```

#### [`fof-badges.admin.trigger_builder.date_end`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.trigger_builder.date_end%22)

> End Date

```diff
+Lõpu kuupäev
```

#### [`fof-badges.admin.trigger_builder.date_start`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.trigger_builder.date_start%22)

> Start Date

```diff
+Alguse kuupäev
```

#### [`fof-badges.admin.trigger_builder.loading_tags`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.trigger_builder.loading_tags%22)

> Loading tags...

```diff
+Sildi laadimine...
```

#### [`fof-badges.admin.trigger_builder.remove_condition`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.trigger_builder.remove_condition%22)

> Remove condition

```diff
+Eemalda tingimus
```

#### [`fof-badges.admin.trigger_builder.select_tag`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.trigger_builder.select_tag%22)

> Select a tag...

```diff
+Vali silt...
```

#### [`fof-badges.admin.trigger_builder.tag_filter`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.trigger_builder.tag_filter%22)

> Tag Filter

```diff
+Siltide filter
```

#### [`fof-badges.admin.trigger_config`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.trigger_config%22)

> Automatic Trigger

```diff
+Automaatne päästik
```

#### [`fof-badges.admin.uncategorized`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.admin.uncategorized%22)

> Uncategorized

```diff
+Liigitamata
```

#### [`fof-badges.defaults.badges.active-member.description`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.defaults.badges.active-member.description%22)

> Post 50 replies

```diff
+Postita 50 vastust
```

#### [`fof-badges.defaults.badges.active-member.name`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.defaults.badges.active-member.name%22)

> Active Member

```diff
+Aktiivne liige
```

#### [`fof-badges.defaults.badges.anniversary.description`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.defaults.badges.anniversary.description%22)

> Be a member for one year

```diff
+Ole liige üks aasta
```

#### [`fof-badges.defaults.badges.anniversary.name`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.defaults.badges.anniversary.name%22)

> Anniversary

```diff
+Aastapäev
```

#### [`fof-badges.defaults.badges.conversation-starter.name`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.defaults.badges.conversation-starter.name%22)

> Conversation Starter

```diff
+Vestlusealustaja
```

#### [`fof-badges.defaults.badges.editor.description`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.defaults.badges.editor.description%22)

> Edit 10 posts to improve them

```diff
+Muuda 10 postitust, et neid parandada
```

#### [`fof-badges.defaults.badges.editor.name`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.defaults.badges.editor.name%22)

> Editor

```diff
+Toimetaja
```

#### [`fof-badges.defaults.badges.first-post.description`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.defaults.badges.first-post.description%22)

> Write your first reply

```diff
+Kirjuta oma esimene vastus
```

#### [`fof-badges.defaults.badges.first-post.name`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.defaults.badges.first-post.name%22)

> First Post

```diff
+Esimene postitus
```

#### [`fof-badges.defaults.badges.first-week.description`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.defaults.badges.first-week.description%22)

> Be a member for 7 days

```diff
+Ole liige 7 päeva
```

#### [`fof-badges.defaults.badges.first-week.name`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.defaults.badges.first-week.name%22)

> First Week

```diff
+Esimene nädal
```

#### [`fof-badges.defaults.badges.profile-picture.description`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.defaults.badges.profile-picture.description%22)

> Upload a profile picture

```diff
+Laadi üles profiilipilt
```

#### [`fof-badges.defaults.badges.profile-picture.name`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.defaults.badges.profile-picture.name%22)

> Profile Picture

```diff
+Profiilipilt
```

#### [`fof-badges.defaults.badges.prolific.description`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.defaults.badges.prolific.description%22)

> Post 200 replies

```diff
+Postita 200 vastust
```

#### [`fof-badges.defaults.badges.regular.description`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.defaults.badges.regular.description%22)

> Be a member for 30 days

```diff
+Ole liige 30 päeva
```

#### [`fof-badges.defaults.badges.regular.name`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.defaults.badges.regular.name%22)

> Regular

```diff
+Tavaline
```

#### [`fof-badges.defaults.badges.topic-starter.description`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.defaults.badges.topic-starter.description%22)

> Start 10 discussions

```diff
+Alusta 10 vestlust
```

#### [`fof-badges.defaults.badges.topic-starter.name`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.defaults.badges.topic-starter.name%22)

> Topic Starter

```diff
+Teema alustaja
```

#### [`fof-badges.defaults.categories.getting-started.name`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.defaults.categories.getting-started.name%22)

> Getting Started

```diff
+Alustamine
```

#### [`fof-badges.defaults.categories.milestones.name`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.defaults.categories.milestones.name%22)

> Milestones

```diff
+Eesmärgid
```

#### [`fof-badges.defaults.categories.posting.name`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.defaults.categories.posting.name%22)

> Posting

```diff
+Postitamine
```

#### [`fof-badges.forum.all_badges`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.all_badges%22)

> All Badges

```diff
+Kõik märgid
```

#### [`fof-badges.forum.badges_title`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.badges_title%22)

> Badges

```diff
+Märgid
```

#### [`fof-badges.forum.loading`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.loading%22)

> Loading...

```diff
+Laadimine...
```

#### [`fof-badges.forum.more_users_earned`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.more_users_earned%22)

> And more users...

```diff
+Ja veel kasutajaid...
```

#### [`fof-badges.forum.my_badges`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.my_badges%22)

> My Badges

```diff
+Minu märgid
```

#### [`fof-badges.forum.nav.badges`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.nav.badges%22)

> Badges

```diff
+Märgid
```

#### [`fof-badges.forum.new_tag`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.new_tag%22)

> NEW

```diff
+UUS
```

#### [`fof-badges.forum.notification.a_badge`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.notification.a_badge%22)

> a badge

```diff
+märk
```

#### [`fof-badges.forum.notification.badge_earned`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.notification.badge_earned%22)

> You earned {badge}

```diff
+Teenisid märgi {badge}
```

#### [`fof-badges.forum.other_badges`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.other_badges%22)

> Other Badges

```diff
+Muud märgid
```

#### [`fof-badges.forum.owned_badge`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.owned_badge%22)

> You own this badge

```diff
+Sul on see märk
```

#### [`fof-badges.forum.user.assign_button`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.user.assign_button%22)

> Assign Badge

```diff
+Määra märk
```

#### [`fof-badges.forum.user.assign_reason`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.user.assign_reason%22)

> Reason (optional)

```diff
+Põhjus (valikuline)
```

#### [`fof-badges.forum.user.badge_actions`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.user.badge_actions%22)

> Badge actions

```diff
+Märgi toimingud
```

#### [`fof-badges.forum.user.badges_tab`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.user.badges_tab%22)

> Badges

```diff
+Märgid
```

#### [`fof-badges.forum.user.badges_title`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.user.badges_title%22)

> {username}'s Badges

```diff
+{username} märgid
```

#### [`fof-badges.forum.user.cancel`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.user.cancel%22)

> Cancel

```diff
+Loobu
```

#### [`fof-badges.forum.user.favorite_badge`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.user.favorite_badge%22)

> Favorite badge

```diff
+Lemmik märk
```

#### [`fof-badges.forum.user.hidden_badge`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.user.hidden_badge%22)

> Hidden from profile

```diff
+Peidetud profiililt
```

#### [`fof-badges.forum.user.hide_badge`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.user.hide_badge%22)

> Hide from profile

```diff
+Peida profiililt
```

#### [`fof-badges.forum.user.load_more`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.user.load_more%22)

> Load More

```diff
+Laadi rohkem
```

#### [`fof-badges.forum.user.no_badges_available`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.user.no_badges_available%22)

> No badges available.

```diff
+Ühtegi märki pole saadaval.
```

#### [`fof-badges.forum.user.recalculate_modal.all_badges`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.user.recalculate_modal.all_badges%22)

> All automatic badges

```diff
+Kõik automaatsed märgid
```

#### [`fof-badges.forum.user.recalculate_modal.manual`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.user.recalculate_modal.manual%22)

> manual

```diff
+käsitsi
```

#### [`fof-badges.forum.user.recalculate_modal.submit`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.user.recalculate_modal.submit%22)

> Recalculate

```diff
+Arvuta uuesti
```

#### [`fof-badges.forum.user.recalculate_modal.title`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.user.recalculate_modal.title%22)

> Recalculate Badges

```diff
+Arvuta märgid uuesti
```

#### [`fof-badges.forum.user.remove_favorite`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.user.remove_favorite%22)

> Remove favorite

```diff
+Eemalda lemmik
```

#### [`fof-badges.forum.user.revoke_badge`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.user.revoke_badge%22)

> Revoke badge

```diff
+Tühsita märk
```

#### [`fof-badges.forum.user.select_badge`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.user.select_badge%22)

> Select a badge...

```diff
+Vali märk...
```

#### [`fof-badges.forum.user.select_badge_label`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.user.select_badge_label%22)

> Select Badge

```diff
+Vali märk
```

#### [`fof-badges.forum.user.set_favorite`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.user.set_favorite%22)

> Set as favorite

```diff
+Märgi lemmikuks
```

#### [`fof-badges.forum.user.show_badge`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.user.show_badge%22)

> Show on profile

```diff
+Näita profiilil
```

#### [`fof-badges.forum.user.view_all_badges`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.forum.user.view_all_badges%22)

> View all badges

```diff
+Vaata kõiki märke
```

#### [`fof-badges.lib.rarity_common`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.lib.rarity_common%22)

> Common

```diff
+Tavaline
```

#### [`fof-badges.lib.rarity_epic`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.lib.rarity_epic%22)

> Epic

```diff
+Eepiline
```

#### [`fof-badges.lib.rarity_legendary`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.lib.rarity_legendary%22)

> Legendary

```diff
+Legendaarne
```

#### [`fof-badges.lib.rarity_rare`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.lib.rarity_rare%22)

> Rare

```diff
+Haruldane
```

#### [`fof-badges.lib.rarity_uncommon`](https://weblate.rob006.net/translate/flarum2/fof-badges/et/?q=context%3A%3D%22fof-badges.lib.rarity_uncommon%22)

> Uncommon

```diff
+Ebatavaline
```


### `fof-best-answer` (missing)

#### [`flarum-audit.lib.browser.discussion.best_answer_set`](https://weblate.rob006.net/translate/flarum2/fof-best-answer/et/?q=context%3A%3D%22flarum-audit.lib.browser.discussion.best_answer_set%22)

> Set {post} as best answer in {discussion}

```diff
+Määra postitus {post} parimaks vestuseks vestluses {discussion}
```

#### [`flarum-audit.lib.browser.discussion.best_answer_unset`](https://weblate.rob006.net/translate/flarum2/fof-best-answer/et/?q=context%3A%3D%22flarum-audit.lib.browser.discussion.best_answer_unset%22)

> Unset best answer for {post} in {discussion}

```diff
+Võta ära parima vastuse märge postituselt {post} vestluses {discussion}
```

#### [`fof-best-answer.admin.permissions.allow_select_own_post`](https://weblate.rob006.net/translate/flarum2/fof-best-answer/et/?q=context%3A%3D%22fof-best-answer.admin.permissions.allow_select_own_post%22)

> Select own post as Best Answer

```diff
+Oma postituse valimine parimaks vastuseks
```

#### [`fof-best-answer.admin.settings.discussion_sidebar_jump_button`](https://weblate.rob006.net/translate/flarum2/fof-best-answer/et/?q=context%3A%3D%22fof-best-answer.admin.settings.discussion_sidebar_jump_button%22)

> Display jump to Best Answer button in discussion sidebar

```diff
+Näita hüpet parima vastuse nupule vestluse külgribal
```

#### [`fof-best-answer.admin.settings.discussion_sidebar_jump_button_help`](https://weblate.rob006.net/translate/flarum2/fof-best-answer/et/?q=context%3A%3D%22fof-best-answer.admin.settings.discussion_sidebar_jump_button_help%22)

> Adds a button to the discussion sidebar which jumps to the Best Answer in the stream of posts.

```diff
+Lisab arutelu külgribale nupu, mis hüppab postituste voos otse parima vastuse juurde.
```

#### [`fof-best-answer.admin.settings.select_best_answer_tags_help`](https://weblate.rob006.net/translate/flarum2/fof-best-answer/et/?q=context%3A%3D%22fof-best-answer.admin.settings.select_best_answer_tags_help%22)

> Select which tags, if any, to add to discussions when a Best Answer is set. Only secondary tags are allowed. These tags will be removed if the Best Answer is removed.

```diff
+Valib, millised sildid (kui üldse) lisatakse vestlusele, kui parim vastus on määratud. Lubatud on ainult teisejärgulised sildid. Need sildid eemaldatakse, kui parim vastus eemaldatakse.
```

#### [`fof-best-answer.admin.settings.show_filter_help`](https://weblate.rob006.net/translate/flarum2/fof-best-answer/et/?q=context%3A%3D%22fof-best-answer.admin.settings.show_filter_help%22)

> For tags which have Best Answers enabled, choose to display solved/unsolved filter option in the discussion list

```diff
+Siltidel, millel on parima vastuse määramine sisse lülitatud saad valida, kas vestluste nimekirjas näidatakse lahendatud/lahendamata filtri valikut
```

#### [`fof-best-answer.admin.settings.show_max_lines_help`](https://weblate.rob006.net/translate/flarum2/fof-best-answer/et/?q=context%3A%3D%22fof-best-answer.admin.settings.show_max_lines_help%22)

> Set to 0 to disable. If a post is longer than the configured amount of lines, it will be truncated in the post preview with a fade out effect.

```diff
+Sisesta 0 et välja lülitada. Kui postitus on pikem, kui määratud ridade arv, siis see lõigatakse postituse eelvaates sujuva üleminekuefektiga ära.
```


### `fof-blog` (missing)

#### [`fof-blog.admin.settings.allow_comments_text`](https://weblate.rob006.net/translate/flarum2/fof-blog/et/?q=context%3A%3D%22fof-blog.admin.settings.allow_comments_text%22)

> By default, allow comments on blog posts. When disabled, it can be enabled individually per blog post. &lt;b&gt;Note:&lt;/b&gt; Changing this setting will not affect pre-existing blog posts.

```diff
+Vaikimisi on blogi postituste kommenteerimine lubatud. Kui see on välja lülitatud, siis seda saab iga blogi postituse puhul ükshaaval sisse lülitada. <b>Märkus:</b> Selle seade muutmine ei mõjuta olemasolevaid blogipostitusi.
```

#### [`fof-blog.admin.settings.featured_count_text`](https://weblate.rob006.net/translate/flarum2/fof-blog/et/?q=context%3A%3D%22fof-blog.admin.settings.featured_count_text%22)

> How many posts should be displayed in a big grid at the top of a blog page?

```diff
+Kui palju postitusi peaks näitama suures ruudustikus blogi lehe kohal?
```

#### [`fof-blog.admin.settings.hide_tags_in_taglist_text`](https://weblate.rob006.net/translate/flarum2/fof-blog/et/?q=context%3A%3D%22fof-blog.admin.settings.hide_tags_in_taglist_text%22)

> When enabled, this extension will hide the blog tags from your homepage.

```diff
+Kui see on sisse lülitatud, siis see lisaprogramm peidab blogi sildid sinu avalehelt.
```

#### [`fof-blog.admin.settings.selected_category_count`](https://weblate.rob006.net/translate/flarum2/fof-blog/et/?q=context%3A%3D%22fof-blog.admin.settings.selected_category_count%22)

> {count, plural, one {You have # category selected} other {You have # categories selected}}

```diff
+{count, plural, one {# kategooria on valitud} other {# kategooriat on valitud}}
```

#### [`fof-blog.admin.settings.show_tag_hierarchy_text`](https://weblate.rob006.net/translate/flarum2/fof-blog/et/?q=context%3A%3D%22fof-blog.admin.settings.show_tag_hierarchy_text%22)

> Add spacing to child-categories and give the category-list a hierarchy.

```diff
+Lisa alamkategooriatele vahed ja anna kategooriate nimekirjale hierarhia.
```

#### [`fof-blog.forum.article.slug`](https://weblate.rob006.net/translate/flarum2/fof-blog/et/?q=context%3A%3D%22fof-blog.forum.article.slug%22)

> Slug

```diff
+Lehe tunnus
```


### `fof-bookmarks` (missing)

#### [`fof-bookmarks.admin.settings.independent_button`](https://weblate.rob006.net/translate/flarum2/fof-bookmarks/et/?q=context%3A%3D%22fof-bookmarks.admin.settings.independent_button%22)

> Show the discussion bookmark control in the sidebar

```diff
+Näita järjehoidja nuppu külgribal
```

#### [`fof-bookmarks.admin.settings.post_button_position`](https://weblate.rob006.net/translate/flarum2/fof-bookmarks/et/?q=context%3A%3D%22fof-bookmarks.admin.settings.post_button_position%22)

> Post bookmark button position

```diff
+Postituse järjehoidjatesse lisamise nupu asukoht
```

#### [`fof-bookmarks.admin.settings.post_button_position_actions`](https://weblate.rob006.net/translate/flarum2/fof-bookmarks/et/?q=context%3A%3D%22fof-bookmarks.admin.settings.post_button_position_actions%22)

> Below post (quick actions)

```diff
+Postituse all (kiirtegevused)
```

#### [`fof-bookmarks.admin.settings.post_button_position_menu`](https://weblate.rob006.net/translate/flarum2/fof-bookmarks/et/?q=context%3A%3D%22fof-bookmarks.admin.settings.post_button_position_menu%22)

> In post menu (three dots)

```diff
+Postituse menüüs (kolm täppi)
```

#### [`fof-bookmarks.admin.settings.post_header_badge`](https://weblate.rob006.net/translate/flarum2/fof-bookmarks/et/?q=context%3A%3D%22fof-bookmarks.admin.settings.post_header_badge%22)

> Label bookmarked posts

```diff
+Märgista järjehoidjatesse lisatud postitused
```

#### [`fof-bookmarks.forum.postButton.remove`](https://weblate.rob006.net/translate/flarum2/fof-bookmarks/et/?q=context%3A%3D%22fof-bookmarks.forum.postButton.remove%22)

> Bookmarked

```diff
+Järjehoidjates
```


### `fof-categories` (missing)

#### [`fof-categories.admin.help.small_forum_optimized`](https://weblate.rob006.net/translate/flarum2/fof-categories/et/?q=context%3A%3D%22fof-categories.admin.help.small_forum_optimized%22)

> This will give more accurate discussion/post counts, but will slow medium and large forums dramatically.

```diff
+See annab täpsema vestluste ja postituste arvu, aga see muudab keskmise suurusega ja suuri foorumeid oluliselt aeglasemaks.
```


### `fof-default-user-preferences` (missing)

#### [`fof-default-user-preferences.admin.settings.discloseOnline`](https://weblate.rob006.net/translate/flarum2/fof-default-user-preferences/et/?q=context%3A%3D%22fof-default-user-preferences.admin.settings.discloseOnline%22)

> Disclose Online

```diff
+Näita staatust
```

#### [`fof-default-user-preferences.admin.settings.discloseOnline-help`](https://weblate.rob006.net/translate/flarum2/fof-default-user-preferences/et/?q=context%3A%3D%22fof-default-user-preferences.admin.settings.discloseOnline-help%22)

> When enabled, new users will allow others to see when they are online. Admins and other users with permission will still be able to see online status regardless of this setting.

```diff
+Kui see on sisse lülitatud, siis uued kasutajad lubavad teistel näha, kas nad on foorumis. Adminid ja teised kasutajad, kellel on vastavad õigused näevad veebis olevaid kasutajaid sõltumata sellest sättest.
```

#### [`fof-default-user-preferences.admin.settings.indexProfile`](https://weblate.rob006.net/translate/flarum2/fof-default-user-preferences/et/?q=context%3A%3D%22fof-default-user-preferences.admin.settings.indexProfile%22)

> Index Profile

```diff
+Profiili indekseerimine
```

#### [`fof-default-user-preferences.admin.settings.indexProfile-help`](https://weblate.rob006.net/translate/flarum2/fof-default-user-preferences/et/?q=context%3A%3D%22fof-default-user-preferences.admin.settings.indexProfile-help%22)

> When enabled, new users will allow search engines to index their profile page, unless blocked by other site or extension settings.

```diff
+Kui see on sisse lülitatud, siis uued kasutajad lubavad otsingumootoritel oma profiili indekseerida, kui see pole just mõne muu saidi või lisaprogrammi seadete poolt blokeeritud.
```


### `fof-follow-tags` (missing)

#### [`fof-follow-tags.admin.basics.following_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/et/?q=context%3A%3D%22fof-follow-tags.admin.basics.following_label%22)

> =&gt; flarum-subscriptions.forum.index.following\_link

```diff
+=> flarum-subscriptions.forum.index.following_link
```

#### [`fof-follow-tags.admin.settings.prompt_tag_ids_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/et/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_tag_ids_label%22)

> Tags to offer

```diff
+Sildid, mis on pakkumisel
```

#### [`fof-follow-tags.admin.settings.prompt_tag_strategy_options.all`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/et/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_tag_strategy_options.all%22)

> All tags

```diff
+Kõik sildid
```

#### [`fof-follow-tags.admin.settings.prompt_tag_strategy_options.list`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/et/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_tag_strategy_options.list%22)

> Tags selected below

```diff
+All valitud sildid
```

#### [`fof-follow-tags.admin.settings.prompt_tag_strategy_options.primary`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/et/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_tag_strategy_options.primary%22)

> First-level primary tags

```diff
+Esimese taseme peamised sildid
```

#### [`fof-follow-tags.admin.settings.prompt_tag_strategy_options.secondary`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/et/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_tag_strategy_options.secondary%22)

> Only secondary tags

```diff
+Ainult teisejärgulised sildid
```

#### [`fof-follow-tags.forum.prompt.choose_button`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/et/?q=context%3A%3D%22fof-follow-tags.forum.prompt.choose_button%22)

> Choose tags to follow

```diff
+Vali sildid, mida jälgida
```

#### [`fof-follow-tags.forum.prompt.continue_button`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/et/?q=context%3A%3D%22fof-follow-tags.forum.prompt.continue_button%22)

> Continue to forum

```diff
+Edasi foorumisse
```

#### [`fof-follow-tags.forum.prompt.later_button`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/et/?q=context%3A%3D%22fof-follow-tags.forum.prompt.later_button%22)

> Remind me later

```diff
+Tuleta mulle hiljem meelde
```

#### [`fof-follow-tags.forum.prompt.modal_title`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/et/?q=context%3A%3D%22fof-follow-tags.forum.prompt.modal_title%22)

> Choose tags to follow

```diff
+Vali sildid, mida jälgida
```


### `fof-gamification` (missing)

#### [`fof-gamification.admin.page.groups.help`](https://weblate.rob006.net/translate/flarum2/fof-gamification/et/?q=context%3A%3D%22fof-gamification.admin.page.groups.help%22)

> The selected groups will be automatically added or removed as needed when the number of points of a user changes. If you made changes to the configuration, you should run the &lt;code&gt;php flarum fof:gamification:assign-groups&lt;/code&gt; command to update existing users. If you wish to delete a rule and remove all users from the group, set both minimum and maximum values to an empty string, save the settings and run the command line command. Finally you can delete the rule entirely from the settings.
>

```diff
+Valitud grupid lisatakse või eemaldatakse vajaduse korral automaatselt, kui kasutaja punktide arv muutub. Kui tegid seadistuses muudatusi, käivita olemasolevate kasutajate uuendamiseks käsk <code>php flarum fof:gamification:assign-groups</code>. Kui soovid reegli kustutada ja kõik kasutajad grupist eemaldada, määra nii miinimum- kui ka maksimumväärtuseks tühi string, salvesta seaded ja käivita käsureakäsk. Lõpuks võid reegli seadetest täielikult kustutada.
+
```


### `fof-geoip` (missing)

#### [`fof-geoip.admin.settings.allow_custom_flag_help`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.allow_custom_flag_help%22)

> When enabled, users can pick a country flag to display on their posts via their profile settings. A user-selected flag is shown to everyone and takes precedence over the IP-based flag. Requires "Show country flag for each post" to be enabled.

```diff
+Kui see on sisse lülitatud, saavad kasutajad valida oma profiili seadetes riigilipu, mida näidatakse nende postituste juures. Kasutaja valitud lippu näidatakse kõigile ja see on näidatakse IP-põhise lipu asemel. Eeldab, et valik „Näita iga postituse juures riigilipp“ on sisse lülitatud.
```

#### [`fof-geoip.admin.settings.allow_custom_flag_label`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.allow_custom_flag_label%22)

> Allow users to choose a custom country flag

```diff
+Luba kasutajatel valida kohandatud riigi lipp
```

#### [`fof-geoip.admin.settings.error_code_prefix`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.error_code_prefix%22)

> Code:

```diff
+Kood:
```

#### [`fof-geoip.admin.settings.error_prefix`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.error_prefix%22)

> Error:

```diff
+Viga:
```

#### [`fof-geoip.admin.settings.raw_http_response_label`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.raw_http_response_label%22)

> Raw HTTP Response Body

```diff
+Töötlemata HTTP-vastuse sisu
```

#### [`fof-geoip.admin.settings.request_options_label`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.request_options_label%22)

> Request Options

```diff
+Päringu valikud
```

#### [`fof-geoip.admin.settings.request_url_label`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.request_url_label%22)

> Request URL

```diff
+Päringu URL
```

#### [`fof-geoip.admin.settings.response_headers_label`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.response_headers_label%22)

> Response Headers

```diff
+Vastuse päised
```

#### [`fof-geoip.admin.settings.service_ipinfo-lite_description`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.service_ipinfo-lite_description%22)

> Use &lt;b&gt;https://ipinfo.io&lt;/b&gt; to retrieve IP information without any rate limiting or restrictions. Requires registration for a free API key.

```diff
+Kasuta teenust <b>https://ipinfo.io</b> IP-teabe hankimiseks ilma päringupiirangute või muude kitsendusteta. Nõuab tasuta API-võtme registreerimist.
```

#### [`fof-geoip.admin.settings.service_ipinfo-lite_label`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.service_ipinfo-lite_label%22)

> IPInfo Lite

```diff
+IPinfo Lite
```

#### [`fof-geoip.admin.settings.status_error`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.status_error%22)

> ✗ Error

```diff
+✗ Viga
```

#### [`fof-geoip.admin.settings.status_success`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.status_success%22)

> ✓ Success

```diff
+✓ OK
```

#### [`fof-geoip.admin.settings.status_unknown`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.status_unknown%22)

> Unknown

```diff
+Tundmatu
```

#### [`fof-geoip.admin.settings.test.heading`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.test.heading%22)

> Test Service Configuration

```diff
+Testi teenuse seadistusi
```

#### [`fof-geoip.admin.settings.test.help`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.test.help%22)

> Test your IP lookup service configuration with a sample IP address. Make sure to save your settings first before testing.

```diff
+Testi oma IP-otsinguteenuse seadistust näidis-IP-aadressiga. Enne testimist salvesta kindlasti oma seaded.
```

#### [`fof-geoip.admin.settings.test_button`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.test_button%22)

> Test Service

```diff
+Testi teenust
```

#### [`fof-geoip.admin.settings.test_error`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.test_error%22)

> An error occurred while testing the service.

```diff
+Teenuse testimisel tekkis tõrge.
```

#### [`fof-geoip.admin.settings.test_error_details_label`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.test_error_details_label%22)

> Error Details:

```diff
+Veateate üksikasjad:
```

#### [`fof-geoip.admin.settings.test_http_status_code_label`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.test_http_status_code_label%22)

> HTTP Status Code:

```diff
+HTTP staatuse kood:
```

#### [`fof-geoip.admin.settings.test_ip_required`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.test_ip_required%22)

> Please enter an IP address to test.

```diff
+Testimiseks sisesta palun IP aadress.
```

#### [`fof-geoip.admin.settings.test_processed_service_response_label`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.test_processed_service_response_label%22)

> Processed Service Response:

```diff
+Töödeldud teenuse vastus:
```

#### [`fof-geoip.admin.settings.test_response_time_label`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.test_response_time_label%22)

> Response Time:

```diff
+Vastuse aeg:
```

#### [`fof-geoip.admin.settings.test_result_title`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.test_result_title%22)

> Test Result

```diff
+Testi tulemused
```

#### [`fof-geoip.admin.settings.test_service_help`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.test_service_help%22)

> Enter an IPv4 or IPv6 address to test your current service configuration.

```diff
+Sisesta IPv4- või IPv6-aadress, et testida oma praegust teenuse seadistust.
```

#### [`fof-geoip.admin.settings.test_service_label`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.test_service_label%22)

> Test IP Lookup Service

```diff
+Testi IP-otsinguteenust
```

#### [`fof-geoip.admin.settings.test_service_label_result`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.test_service_label_result%22)

> Service:

```diff
+Teenus:
```

#### [`fof-geoip.admin.settings.test_status_label`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.test_status_label%22)

> Status:

```diff
+Staatus:
```

#### [`fof-geoip.admin.settings.test_timestamp_label`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.test_timestamp_label%22)

> Timestamp:

```diff
+Ajatempel:
```

#### [`fof-geoip.admin.settings.testing`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.admin.settings.testing%22)

> Testing...

```diff
+Testimine...
```

#### [`fof-geoip.forum.user.settings.custom_flag_help`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.forum.user.settings.custom_flag_help%22)

> Choose a country flag to display on your posts. This flag is visible to everyone and is shown instead of the flag based on your IP address.

```diff
+Vali riigilipp, mida näidatakse sinu postituste juures. See lipp on nähtav kõigile ja seda näidatakse sinu IP-aadressil põhineva lipu asemel.
```

#### [`fof-geoip.forum.user.settings.custom_flag_label`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.forum.user.settings.custom_flag_label%22)

> Custom country flag

```diff
+Kohandatud riigi lipp
```

#### [`fof-geoip.lib.alerts.ip_copied`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.lib.alerts.ip_copied%22)

> Copied IP Address

```diff
+Kopeeritud IP aadress
```

#### [`fof-geoip.lib.copy_ip_label`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.lib.copy_ip_label%22)

> Copy IP to clipboard

```diff
+Kopeeri IP lõikelauale
```

#### [`fof-geoip.lib.custom_flag.none`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.lib.custom_flag.none%22)

> No custom flag

```diff
+Kohandatud lipp puudub
```

#### [`fof-geoip.lib.map_button_label`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.lib.map_button_label%22)

> IP Info

```diff
+IP info
```

#### [`fof-geoip.lib.map_modal.as`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.lib.map_modal.as%22)

> ASN

```diff
+ASN
```

#### [`fof-geoip.lib.map_modal.error`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.lib.map_modal.error%22)

> Error

```diff
+Viga
```

#### [`fof-geoip.lib.map_modal.ip_address`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.lib.map_modal.ip_address%22)

> IP Address

```diff
+IP aadress
```

#### [`fof-geoip.lib.map_modal.isp`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.lib.map_modal.isp%22)

> ISP

```diff
+ISP
```

#### [`fof-geoip.lib.map_modal.mobile`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.lib.map_modal.mobile%22)

> Cellular network

```diff
+Mobiilivõrk
```

#### [`fof-geoip.lib.map_modal.not_enough_data`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.lib.map_modal.not_enough_data%22)

> Not enough data to draw a map

```diff
+Pole piisavalt andmeid, et kaarti joonistada
```

#### [`fof-geoip.lib.map_modal.organization`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.lib.map_modal.organization%22)

> Organization

```diff
+Organisatsioon
```

#### [`fof-geoip.lib.map_modal.threat_level`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.lib.map_modal.threat_level%22)

> Threat Level

```diff
+Ohu tase
```

#### [`fof-geoip.lib.map_modal.threat_types`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.lib.map_modal.threat_types%22)

> Threat Types

```diff
+Ohu liigid
```

#### [`fof-geoip.lib.map_modal.title`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.lib.map_modal.title%22)

> IP Information

```diff
+IP informatsioon
```

#### [`fof-geoip.lib.map_modal.zip_code`](https://weblate.rob006.net/translate/flarum2/fof-geoip/et/?q=context%3A%3D%22fof-geoip.lib.map_modal.zip_code%22)

> Zip Code

```diff
+Postiindeks
```


### `fof-horizon` (missing)

#### [`fof-horizon.admin.stats.error.fetch_failed`](https://weblate.rob006.net/translate/flarum2/fof-horizon/et/?q=context%3A%3D%22fof-horizon.admin.stats.error.fetch_failed%22)

> Unable to fetch Horizon statistics. Please check your Redis configuration.

```diff
+Horizoni statistika tõmbamine ebaõnnestus. Palun kontrolli oma Redise seadeid.
```

#### [`fof-horizon.admin.stats.error.setup_docs`](https://weblate.rob006.net/translate/flarum2/fof-horizon/et/?q=context%3A%3D%22fof-horizon.admin.stats.error.setup_docs%22)

> View Redis Setup Documentation

```diff
+Vaata Redise seadistamise dokumentatsiooni
```

#### [`fof-horizon.admin.stats.error.title`](https://weblate.rob006.net/translate/flarum2/fof-horizon/et/?q=context%3A%3D%22fof-horizon.admin.stats.error.title%22)

> Connection Error

```diff
+Ühenduse viga
```

#### [`fof-horizon.admin.stats.health.critical`](https://weblate.rob006.net/translate/flarum2/fof-horizon/et/?q=context%3A%3D%22fof-horizon.admin.stats.health.critical%22)

> Critical

```diff
+Kriitiline
```

#### [`fof-horizon.admin.stats.health.excellent`](https://weblate.rob006.net/translate/flarum2/fof-horizon/et/?q=context%3A%3D%22fof-horizon.admin.stats.health.excellent%22)

> Excellent

```diff
+Suurepärane
```

#### [`fof-horizon.admin.stats.health.good`](https://weblate.rob006.net/translate/flarum2/fof-horizon/et/?q=context%3A%3D%22fof-horizon.admin.stats.health.good%22)

> Good

```diff
+Hea
```

#### [`fof-horizon.admin.stats.health.poor`](https://weblate.rob006.net/translate/flarum2/fof-horizon/et/?q=context%3A%3D%22fof-horizon.admin.stats.health.poor%22)

> Poor

```diff
+Vilets
```


### `fof-linguist` (missing)

#### [`fof-linguist.admin.export.include-all`](https://weblate.rob006.net/translate/flarum2/fof-linguist/et/?q=context%3A%3D%22fof-linguist.admin.export.include-all%22)

> Include translations defined for "All" languages

```diff
+Kaasa "Kõigile" keeltele määratud tõlked
```

#### [`fof-linguist.admin.export.locale-all`](https://weblate.rob006.net/translate/flarum2/fof-linguist/et/?q=context%3A%3D%22fof-linguist.admin.export.locale-all%22)

> Pseudo-locale "All"

```diff
+Liba tõlge "Kõik"
```

#### [`fof-linguist.admin.filters.missing-middle-label`](https://weblate.rob006.net/translate/flarum2/fof-linguist/et/?q=context%3A%3D%22fof-linguist.admin.filters.missing-middle-label%22)

> translations in

```diff
+tõlked
```

#### [`fof-linguist.admin.import.locale-all`](https://weblate.rob006.net/translate/flarum2/fof-linguist/et/?q=context%3A%3D%22fof-linguist.admin.import.locale-all%22)

> Pseudo-locale "All"

```diff
+Pseudokeel „Kõik“
```


### `fof-mailing` (missing)

#### [`fof-mailing.admin.permissions.mail_all`](https://weblate.rob006.net/translate/flarum2/fof-mailing/et/?q=context%3A%3D%22fof-mailing.admin.permissions.mail_all%22)

> Send emails to groups or all users

```diff
+Saada kirju kasutajagruppidele või kõigile kasutajatele
```

#### [`fof-mailing.admin.permissions.mail_individual`](https://weblate.rob006.net/translate/flarum2/fof-mailing/et/?q=context%3A%3D%22fof-mailing.admin.permissions.mail_individual%22)

> Send emails to individual users

```diff
+Saada kirju üksikutele kasutajatele
```

#### [`fof-mailing.api.no_recipients`](https://weblate.rob006.net/translate/flarum2/fof-mailing/et/?q=context%3A%3D%22fof-mailing.api.no_recipients%22)

> No recipient were matched

```diff
+Ühtegi saajat ei leitud
```

#### [`fof-mailing.email.default_subject`](https://weblate.rob006.net/translate/flarum2/fof-mailing/et/?q=context%3A%3D%22fof-mailing.email.default_subject%22)

> =&gt; fof-mailing.ref.default\_subject

```diff
+=> fof-mailing.ref.default_subject
```

#### [`fof-mailing.forum.links.mail_all`](https://weblate.rob006.net/translate/flarum2/fof-mailing/et/?q=context%3A%3D%22fof-mailing.forum.links.mail_all%22)

> Send Email

```diff
+Saada e-post
```

#### [`fof-mailing.forum.links.mail_individual`](https://weblate.rob006.net/translate/flarum2/fof-mailing/et/?q=context%3A%3D%22fof-mailing.forum.links.mail_individual%22)

> Email This User

```diff
+E-post sellele kasutajale
```

#### [`fof-mailing.forum.modal_mail.default_subject`](https://weblate.rob006.net/translate/flarum2/fof-mailing/et/?q=context%3A%3D%22fof-mailing.forum.modal_mail.default_subject%22)

> =&gt; fof-mailing.ref.default\_subject

```diff
+=> fof-mailing.ref.default_subject
```

#### [`fof-mailing.forum.modal_mail.message_label`](https://weblate.rob006.net/translate/flarum2/fof-mailing/et/?q=context%3A%3D%22fof-mailing.forum.modal_mail.message_label%22)

> Message

```diff
+Sõnum
```

#### [`fof-mailing.forum.modal_mail.recipients_label`](https://weblate.rob006.net/translate/flarum2/fof-mailing/et/?q=context%3A%3D%22fof-mailing.forum.modal_mail.recipients_label%22)

> Recipients

```diff
+Saajad
```

#### [`fof-mailing.forum.modal_mail.recipients_placeholder`](https://weblate.rob006.net/translate/flarum2/fof-mailing/et/?q=context%3A%3D%22fof-mailing.forum.modal_mail.recipients_placeholder%22)

> Add more recipients...

```diff
+Lisa rohkem saajaid...
```

#### [`fof-mailing.forum.modal_mail.subject_label`](https://weblate.rob006.net/translate/flarum2/fof-mailing/et/?q=context%3A%3D%22fof-mailing.forum.modal_mail.subject_label%22)

> Subject

```diff
+Teema
```

#### [`fof-mailing.forum.modal_mail.submit_button`](https://weblate.rob006.net/translate/flarum2/fof-mailing/et/?q=context%3A%3D%22fof-mailing.forum.modal_mail.submit_button%22)

> Send

```diff
+Saada
```

#### [`fof-mailing.forum.modal_mail.title_text`](https://weblate.rob006.net/translate/flarum2/fof-mailing/et/?q=context%3A%3D%22fof-mailing.forum.modal_mail.title_text%22)

> Compose Mail

```diff
+Koosta kiri
```

#### [`fof-mailing.forum.modal_sent.on_its_way`](https://weblate.rob006.net/translate/flarum2/fof-mailing/et/?q=context%3A%3D%22fof-mailing.forum.modal_sent.on_its_way%22)

> High Five! Your mail is on its way to {recipientsCount} recipients!

```diff
+Super! Sinu kiri on teel {recipientsCount} saajani!
```

#### [`fof-mailing.forum.modal_sent.title_text`](https://weblate.rob006.net/translate/flarum2/fof-mailing/et/?q=context%3A%3D%22fof-mailing.forum.modal_sent.title_text%22)

> Mail Sent!

```diff
+Kiri on saadetud!
```

#### [`fof-mailing.forum.recipient_kinds.email`](https://weblate.rob006.net/translate/flarum2/fof-mailing/et/?q=context%3A%3D%22fof-mailing.forum.recipient_kinds.email%22)

> Email

```diff
+E-kiri
```

#### [`fof-mailing.forum.recipient_kinds.group`](https://weblate.rob006.net/translate/flarum2/fof-mailing/et/?q=context%3A%3D%22fof-mailing.forum.recipient_kinds.group%22)

> Group

```diff
+Grupp
```

#### [`fof-mailing.forum.recipient_kinds.user`](https://weblate.rob006.net/translate/flarum2/fof-mailing/et/?q=context%3A%3D%22fof-mailing.forum.recipient_kinds.user%22)

> User

```diff
+Kasutaja
```

#### [`fof-mailing.ref.default_subject`](https://weblate.rob006.net/translate/flarum2/fof-mailing/et/?q=context%3A%3D%22fof-mailing.ref.default_subject%22)

> Message from forum administration

```diff
+Sõnum foorumi haldurilt
```


### `fof-moderator-warnings` (missing)

#### [`fof-moderator-warnings.forum.warning_modal.strikes_heading`](https://weblate.rob006.net/translate/flarum2/fof-moderator-warnings/et/?q=context%3A%3D%22fof-moderator-warnings.forum.warning_modal.strikes_heading%22)

> How many strikes should be applied?

```diff
+Kui palju hoiatusi peaks antama?
```


### `fof-move-posts` (missing)

#### [`fof-move-posts.admin.settings.moved_first_post_content`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/et/?q=context%3A%3D%22fof-move-posts.admin.settings.moved_first_post_content%22)

> Moved Discussion (First Post) Content

```diff
+Liigutatud vestluse (esimene postitus) sisu
```

#### [`fof-move-posts.forum.post.move`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/et/?q=context%3A%3D%22fof-move-posts.forum.post.move%22)

> Select to move

```diff
+Vali, et liigutada
```

#### [`fof-move-posts.forum.post.moving`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/et/?q=context%3A%3D%22fof-move-posts.forum.post.moving%22)

> Moving Post

```diff
+Postituse liigutamine
```

#### [`fof-move-posts.forum.post.unmove`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/et/?q=context%3A%3D%22fof-move-posts.forum.post.unmove%22)

> Unselect to move

```diff
+Tühista valik, et mitte liigutada
```

#### [`fof-move-posts.forum.post_stream.post_moved`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/et/?q=context%3A%3D%22fof-move-posts.forum.post_stream.post_moved%22)

> {count, plural, one {{username} moved a post to {target\_discussion}.} other {{username} moved {count} posts to {target\_discussion}.}}

```diff
+{count, plural, one {{username} liigutas postituse {target_discussion}.} other {{username} liigutas {count} postitust vestlusesse {target_discussion}.}}
```

#### [`fof-move-posts.ref.move_posts`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/et/?q=context%3A%3D%22fof-move-posts.ref.move_posts%22)

> Move Posts

```diff
+Liiguta postitusi
```

#### [`fof-move-posts.ref.status.old_to_new_move`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/et/?q=context%3A%3D%22fof-move-posts.ref.status.old_to_new_move%22)

> Cannot move an old post to a newer discussion.

```diff
+Vana postitust ei saa liigutada uuemasse vestlusesse.
```


### `fof-polls` (missing)

#### [`fof-polls.forum.compose.draft_saved`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.compose.draft_saved%22)

> Draft saved

```diff
+Mustand on salvestatud
```

#### [`fof-polls.forum.compose.publish`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.compose.publish%22)

> Publish

```diff
+Avalda
```

#### [`fof-polls.forum.compose.save_as_draft`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.compose.save_as_draft%22)

> Save as draft

```diff
+Salvesta mustandina
```

#### [`fof-polls.forum.compose.schedule`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.compose.schedule%22)

> Schedule

```diff
+Ajasta
```

#### [`fof-polls.forum.compose.schedule_datetime_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.compose.schedule_datetime_label%22)

> Publish at

```diff
+Avaldatud
```

#### [`fof-polls.forum.compose.schedule_publication`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.compose.schedule_publication%22)

> Schedule publication

```diff
+Ajastatud avaldamine
```

#### [`fof-polls.forum.compose.schedule_publication_edit`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.compose.schedule_publication_edit%22)

> Edit scheduled publication

```diff
+Muuda ajastatud avaldamist
```

#### [`fof-polls.forum.compose.schedule_submit`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.compose.schedule_submit%22)

> Schedule

```diff
+Ajastata
```

#### [`fof-polls.forum.compose.submit`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.compose.submit%22)

> Submit

```diff
+OK
```

#### [`fof-polls.forum.compose.update_draft`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.compose.update_draft%22)

> Update draft

```diff
+Uuenda mustandit
```

#### [`fof-polls.forum.modal.empty_answers`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.modal.empty_answers%22)

> {count, plural, one {# answer is empty — please fill it in or remove it.} other {# answers are empty — please fill them in or remove them.}}

```diff
+{count, plural, one {# vastus on tühi — palun täida see või eemalda see.} other {# vastust on tühjad — palun täida need või eemalda need.}}
```

#### [`fof-polls.forum.poll.draft_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.poll.draft_label%22)

> Draft

```diff
+Mustand
```

#### [`fof-polls.forum.poll.scheduled_error_tooltip`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.poll.scheduled_error_tooltip%22)

> This scheduled publication failed. Open the poll to see why.

```diff
+Ajastatud avaldamine ebaõnnestus. Ava küsitlus, et näha miks.
```

#### [`fof-polls.forum.poll.scheduled_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.poll.scheduled_label%22)

> Scheduled for {date}

```diff
+Ajastatud {date}
```

#### [`fof-polls.forum.poll_controls.cancel_schedule_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.poll_controls.cancel_schedule_label%22)

> Cancel scheduled publication

```diff
+Tühista ajastatud avaldamine
```

#### [`fof-polls.forum.poll_controls.cancel_schedule_success`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.poll_controls.cancel_schedule_success%22)

> Scheduled publication cancelled.

```diff
+Ajastatud avaldamine tühistati.
```

#### [`fof-polls.forum.poll_controls.edit_schedule_publish_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.poll_controls.edit_schedule_publish_label%22)

> Edit scheduled publication

```diff
+Muuda ajastatud avaldamist
```

#### [`fof-polls.forum.poll_controls.publish_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.poll_controls.publish_label%22)

> Publish now

```diff
+Avalda kohe
```

#### [`fof-polls.forum.poll_controls.publish_success`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.poll_controls.publish_success%22)

> Poll published.

```diff
+Küsitlus on avaldatud.
```

#### [`fof-polls.forum.poll_controls.schedule_publish_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.poll_controls.schedule_publish_label%22)

> Schedule publication

```diff
+Ajasta avaldamine
```

#### [`fof-polls.forum.poll_controls.unpublish_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.poll_controls.unpublish_confirmation%22)

> Move this poll back to draft? It will disappear from the showcase.

```diff
+Kas teha see küsitlus tagasi mustandiks? See pole seejärel enam nähtav.
```

#### [`fof-polls.forum.poll_controls.unpublish_error_has_votes`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.poll_controls.unpublish_error_has_votes%22)

> Cannot unpublish — the poll already has votes. Delete it instead.

```diff
+Ei saa peita. Küsitlusele on juba vastatud. Alternatiivina võid selle hoopis kustutada.
```

#### [`fof-polls.forum.poll_controls.unpublish_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.poll_controls.unpublish_label%22)

> Move back to draft

```diff
+Mine tagasi mustandisse
```

#### [`fof-polls.forum.poll_controls.unpublish_success`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.poll_controls.unpublish_success%22)

> Poll moved to draft.

```diff
+Küsitlus tehti mustandiks.
```

#### [`fof-polls.forum.polls_list.sort_dropdown.least_voted`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.polls_list.sort_dropdown.least_voted%22)

> Least Voted

```diff
+Vähim hääletatud
```

#### [`fof-polls.forum.polls_list.sort_dropdown.most_voted`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.polls_list.sort_dropdown.most_voted%22)

> Most Voted

```diff
+Enim hääletatud
```

#### [`fof-polls.forum.polls_list.sort_dropdown.newest`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.polls_list.sort_dropdown.newest%22)

> Newest

```diff
+Uusimad
```

#### [`fof-polls.forum.polls_list.sort_dropdown.oldest`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.polls_list.sort_dropdown.oldest%22)

> Oldest

```diff
+Vanimad
```

#### [`fof-polls.forum.polls_list.sort_dropdown.sort_dropdown.default`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.polls_list.sort_dropdown.sort_dropdown.default%22)

> =&gt; fof-polls.forum.polls\_list.sort\_dropdown.newest

```diff
+=> fof-polls.forum.polls_list.sort_dropdown.newest
```

#### [`fof-polls.forum.polls_list.status_filter.all`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.polls_list.status_filter.all%22)

> All

```diff
+Kõik
```

#### [`fof-polls.forum.polls_list.status_filter.draft`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.polls_list.status_filter.draft%22)

> Drafts

```diff
+Mustandid
```

#### [`fof-polls.forum.polls_list.status_filter.published`](https://weblate.rob006.net/translate/flarum2/fof-polls/et/?q=context%3A%3D%22fof-polls.forum.polls_list.status_filter.published%22)

> Published

```diff
+Avaldatud
```


### `fof-rich-text` (missing)

#### [`fof-rich-text.forum.settings.composer_heading`](https://weblate.rob006.net/translate/flarum2/fof-rich-text/et/?q=context%3A%3D%22fof-rich-text.forum.settings.composer_heading%22)

> Composer

```diff
+Redaktor
```

#### [`fof-rich-text.forum.settings.rich_text_compact_paragraphs_label`](https://weblate.rob006.net/translate/flarum2/fof-rich-text/et/?q=context%3A%3D%22fof-rich-text.forum.settings.rich_text_compact_paragraphs_label%22)

> Don't separate paragraphs with newline.

```diff
+Ära eralda lõike uue reaga.
```

#### [`fof-rich-text.lib.composer.additional_items_tooltip`](https://weblate.rob006.net/translate/flarum2/fof-rich-text/et/?q=context%3A%3D%22fof-rich-text.lib.composer.additional_items_tooltip%22)

> Additional Controls

```diff
+Lisanupud
```

#### [`fof-rich-text.lib.composer.image_tooltip`](https://weblate.rob006.net/translate/flarum2/fof-rich-text/et/?q=context%3A%3D%22fof-rich-text.lib.composer.image_tooltip%22)

> Add an image

```diff
+Lisa pilt
```

#### [`fof-rich-text.lib.composer.spoiler_block_tooltip`](https://weblate.rob006.net/translate/flarum2/fof-rich-text/et/?q=context%3A%3D%22fof-rich-text.lib.composer.spoiler_block_tooltip%22)

> Block Spoiler/Dropdown

```diff
+Blokeeri spoiler/Rippvalik
```

#### [`fof-rich-text.lib.composer.toggle_button`](https://weblate.rob006.net/translate/flarum2/fof-rich-text/et/?q=context%3A%3D%22fof-rich-text.lib.composer.toggle_button%22)

> Toggle Rich Text Mode

```diff
+Vormindatud teksti lüliti
```


### `fof-sentry` (missing)

#### [`fof-sentry.admin.sections.general`](https://weblate.rob006.net/translate/flarum2/fof-sentry/et/?q=context%3A%3D%22fof-sentry.admin.sections.general%22)

> General Settings

```diff
+Üldised seaded
```

#### [`fof-sentry.admin.sections.user_context`](https://weblate.rob006.net/translate/flarum2/fof-sentry/et/?q=context%3A%3D%22fof-sentry.admin.sections.user_context%22)

> User Context

```diff
+Kasutaja kontekst
```

#### [`fof-sentry.admin.sentry_settings`](https://weblate.rob006.net/translate/flarum2/fof-sentry/et/?q=context%3A%3D%22fof-sentry.admin.sentry_settings%22)

> Sentry Settings

```diff
+Sentry seaded
```


### `fof-seo` (missing)

#### [`fof-seo.admin.pages.health.checks.description.button`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.description.button%22)

> Update description

```diff
+Uuenda kirjeldust
```

#### [`fof-seo.admin.pages.health.checks.description.reason_missing`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.description.reason_missing%22)

> You did not set up a forum description yet!

```diff
+Sa pole veel foorumi kirjeldust määranud!
```

#### [`fof-seo.admin.pages.health.checks.search_engines.button`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.search_engines.button%22)

> More information

```diff
+Veel infot
```

#### [`fof-seo.admin.pages.health.checks.social_media.button`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.social_media.button%22)

> Update image

```diff
+Laadi pilt üles
```

#### [`fof-seo.admin.pages.health.status.passed`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.admin.pages.health.status.passed%22)

> All set!

```diff
+Kõik on tehtud!
```

#### [`fof-seo.admin.pages.health.status.warning`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.admin.pages.health.status.warning%22)

> Warning!

```diff
+Hoiatus!
```

#### [`fof-seo.admin.pages.health.table.status`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.admin.pages.health.table.status%22)

> Status

```diff
+Staatus
```

#### [`fof-seo.admin.pages.health.table.technique`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.admin.pages.health.table.technique%22)

> Technique

```diff
+Tehnika
```

#### [`fof-seo.admin.permissions.configure_seo`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.admin.permissions.configure_seo%22)

> Allow configuring SEO

```diff
+Luba SEO seadistamine
```

#### [`fof-seo.forum.controls.configure_seo`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.controls.configure_seo%22)

> Configure SEO

```diff
+Seadista SEO
```

#### [`fof-seo.forum.controls.reset_seo`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.controls.reset_seo%22)

> Reset SEO

```diff
+Nulli SEO
```

#### [`fof-seo.forum.controls.update_seo`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.controls.update_seo%22)

> Update SEO

```diff
+Uuenda SEO-d
```

#### [`fof-seo.forum.meta_seo.auto_update.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.meta_seo.auto_update.label%22)

> Auto update meta tags

```diff
+Uuenda meta-silte automaatselt
```

#### [`fof-seo.forum.meta_seo.close.close`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.meta_seo.close.close%22)

> Close

```diff
+Sulge
```

#### [`fof-seo.forum.meta_seo.close.save`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.meta_seo.close.save%22)

> Save

```diff
+Salvesta
```

#### [`fof-seo.forum.meta_seo.close.save_autofill`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.meta_seo.close.save_autofill%22)

> Save &amp; auto-fill

```diff
+Salvesta ja täida automaatselt
```

#### [`fof-seo.forum.meta_seo.image.help`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.meta_seo.image.help%22)

> Displays an image.

```diff
+Näitab pilti.
```

#### [`fof-seo.forum.meta_seo.image.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.meta_seo.image.label%22)

> Meta image

```diff
+Meta pilt
```

#### [`fof-seo.forum.meta_seo.image.placeholder`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.meta_seo.image.placeholder%22)

> Enter image URL

```diff
+Sisesta pildi URL
```

#### [`fof-seo.forum.meta_seo.image.upload`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.meta_seo.image.upload%22)

> Upload file

```diff
+Laadi fail üles
```

#### [`fof-seo.forum.meta_seo.keywords.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.meta_seo.keywords.label%22)

> Keywords

```diff
+Võtmesõnad
```

#### [`fof-seo.forum.meta_seo.managed`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.meta_seo.managed%22)

> Managed

```diff
+Hallatud
```

#### [`fof-seo.forum.meta_seo.meta_description.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.meta_seo.meta_description.label%22)

> Meta description

```diff
+Meta kirjeldus
```

#### [`fof-seo.forum.meta_seo.meta_title.help`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.meta_seo.meta_title.help%22)

> Title in search engines.

```diff
+Pealkiri otsingumootorites.
```

#### [`fof-seo.forum.meta_seo.meta_title.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.meta_seo.meta_title.label%22)

> Meta title

```diff
+Meta pealkiri
```

#### [`fof-seo.forum.meta_seo.meta_title.placeholder`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.meta_seo.meta_title.placeholder%22)

> Enter page title

```diff
+Sisesta lehe pealkiri
```

#### [`fof-seo.forum.meta_seo.note_prefix`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.meta_seo.note_prefix%22)

> Note:

```diff
+Märkus:
```

#### [`fof-seo.forum.meta_seo.robots.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.meta_seo.robots.label%22)

> Robots

```diff
+Robotid
```

#### [`fof-seo.forum.meta_seo.saved`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.meta_seo.saved%22)

> Saved!

```diff
+Salvestatud!
```

#### [`fof-seo.forum.meta_seo.title`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.meta_seo.title%22)

> SEO settings - Meta

```diff
+SEO seaded - Meta
```

#### [`fof-seo.forum.meta_seo.twitter.image.reset`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.meta_seo.twitter.image.reset%22)

> Reset image

```diff
+Taasta pilt
```

#### [`fof-seo.forum.meta_seo.unsupported_object.docs_link`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.meta_seo.unsupported_object.docs_link%22)

> Documentation

```diff
+Dokumentatsioon
```

#### [`fof-seo.forum.profile_title`](https://weblate.rob006.net/translate/flarum2/fof-seo/et/?q=context%3A%3D%22fof-seo.forum.profile_title%22)

> Profile of {username}

```diff
+{username} profiil
```


### `fof-signature` (missing)

#### [`fof-signature.admin.permissions.allow_signature`](https://weblate.rob006.net/translate/flarum2/fof-signature/et/?q=context%3A%3D%22fof-signature.admin.permissions.allow_signature%22)

> Can have a signature

```diff
+Võib lisada allkirja
```

#### [`fof-signature.admin.settings.allow_inline_editing.description`](https://weblate.rob006.net/translate/flarum2/fof-signature/et/?q=context%3A%3D%22fof-signature.admin.settings.allow_inline_editing.description%22)

> Inline editing of signature.

```diff
+Allkira otsene muutmine.
```

#### [`fof-signature.admin.settings.allow_inline_editing.help`](https://weblate.rob006.net/translate/flarum2/fof-signature/et/?q=context%3A%3D%22fof-signature.admin.settings.allow_inline_editing.help%22)

> When enabled, users can edit their signature while viewing a post.

```diff
+Kui see on sisse lülitatud, siis kasutajad saavad oma allkirja muuta postitust vaadates.
```

#### [`fof-signature.admin.settings.maximum_char_limit.description`](https://weblate.rob006.net/translate/flarum2/fof-signature/et/?q=context%3A%3D%22fof-signature.admin.settings.maximum_char_limit.description%22)

> Maximum character limit of signature.

```diff
+Maksimaalne märkide arv allkirjas.
```

#### [`fof-signature.admin.settings.maximum_char_limit.help`](https://weblate.rob006.net/translate/flarum2/fof-signature/et/?q=context%3A%3D%22fof-signature.admin.settings.maximum_char_limit.help%22)

> When the user exceeds the maximum character limit in their signature, they will be prevented from saving until the character count is accordingly.

```diff
+Kui kasutaja ületab allkirja maksimaalse märkide arvu, siis nad ei saa seda salvestada enne, kui märkide arv on õige.
```

#### [`fof-signature.admin.settings.maximum_image_count.description`](https://weblate.rob006.net/translate/flarum2/fof-signature/et/?q=context%3A%3D%22fof-signature.admin.settings.maximum_image_count.description%22)

> Maximum inserted images.

```diff
+Maksimaalne sisestatud piltide arv.
```

#### [`fof-signature.admin.settings.maximum_image_count.help`](https://weblate.rob006.net/translate/flarum2/fof-signature/et/?q=context%3A%3D%22fof-signature.admin.settings.maximum_image_count.help%22)

> When the user exceeds the maximum image count in their signature, they will be prevented from saving until the image count is accordingly.

```diff
+Kui kasutaja ületab maksimaalse lubatud piltide arvu, siis nad ei saa seda salvestada enne, kui piltide arv on õige.
```

#### [`fof-signature.forum.errors.save_failed`](https://weblate.rob006.net/translate/flarum2/fof-signature/et/?q=context%3A%3D%22fof-signature.forum.errors.save_failed%22)

> Something went wrong while saving your signature.

```diff
+Sinu allkirja salvestamisel läks midagi valesti.
```


### `fof-upgrade-advisor` (missing)

#### [`fof-upgrade-advisor.admin.checks.database-version.pass`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.checks.database-version.pass%22)

> Running {current}.

```diff
+Praegune {current}.
```

#### [`fof-upgrade-advisor.admin.checks.database-version.title`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.checks.database-version.title%22)

> Database version

```diff
+Andmebaasi versioon
```

#### [`fof-upgrade-advisor.admin.checks.database-version.warning_unknown`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.checks.database-version.warning_unknown%22)

> Could not determine the database server version.

```diff
+Andmebaasi serveri versiooni tuvastamine ebaõnnestus.
```

#### [`fof-upgrade-advisor.admin.checks.extension-compatibility.title`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.checks.extension-compatibility.title%22)

> Extension compatibility

```diff
+Lisaprogrammide ühilduvus
```

#### [`fof-upgrade-advisor.admin.checks.php-version.chip`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.checks.php-version.chip%22)

> PHP {current}

```diff
+PHP {current}
```

#### [`fof-upgrade-advisor.admin.checks.php-version.fail`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.checks.php-version.fail%22)

> PHP {current} is installed, but {required} or newer is required.

```diff
+PHP {current} on paigaldatud, aga nõutud on versioon {required} või uuem.
```

#### [`fof-upgrade-advisor.admin.checks.php-version.pass`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.checks.php-version.pass%22)

> Running PHP {current}.

```diff
+Töötav PHP {current}.
```

#### [`fof-upgrade-advisor.admin.checks.php-version.title`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.checks.php-version.title%22)

> PHP version

```diff
+PHP versioon
```

#### [`fof-upgrade-advisor.admin.checks.php-version.warning`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.checks.php-version.warning%22)

> Could not determine the PHP version.

```diff
+PHP versiooni tuvastamine ebaõnnestus.
```

#### [`fof-upgrade-advisor.admin.errors.load_failed`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.errors.load_failed%22)

> Could not run the readiness checks. Please try again.

```diff
+Valmisoleku kontrollide käivitamine ebaõnnestus. Palun proovi uuesti.
```

#### [`fof-upgrade-advisor.admin.extensions.contact.issues`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.extensions.contact.issues%22)

> Issues

```diff
+Probleemid
```

#### [`fof-upgrade-advisor.admin.extensions.contact.source`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.extensions.contact.source%22)

> Source

```diff
+Allikas
```

#### [`fof-upgrade-advisor.admin.hints.no_path_abandoned`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.hints.no_path_abandoned%22)

> Abandoned with no replacement. Plan to remove it or find an alternative.

```diff
+Hüljatud ja asendust pole. Võta plaani selle eemaldamine või alternatiivi leidmine.
```

#### [`fof-upgrade-advisor.admin.hints.swap_after_upgrade`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.hints.swap_after_upgrade%22)

> Remove before upgrading, then install {replacement} after the upgrade.

```diff
+Eemalda enne uuendamist ja seejärel pärast uuendamist paigalda {replacement}.
```

#### [`fof-upgrade-advisor.admin.list.after`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.list.after%22)

> After upgrading

```diff
+Pärast uuendamist
```

#### [`fof-upgrade-advisor.admin.list.before`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.list.before%22)

> Before upgrading

```diff
+Enne uuendamist
```

#### [`fof-upgrade-advisor.admin.list.configure`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.list.configure%22)

> Configure repository access

```diff
+Seadista ligipääsu hoidlale
```

#### [`fof-upgrade-advisor.admin.list.copied`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.list.copied%22)

> Copied

```diff
+Kopeeritud
```

#### [`fof-upgrade-advisor.admin.list.copy`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.list.copy%22)

> Copy

```diff
+Kopeeri
```

#### [`fof-upgrade-advisor.admin.list.details.abandoned`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.list.details.abandoned%22)

> Abandoned, no replacement

```diff
+Hüljatud, asendust pole
```

#### [`fof-upgrade-advisor.admin.list.details.none`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.list.details.none%22)

> {version}

```diff
+{version}
```

#### [`fof-upgrade-advisor.admin.list.details.remove`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.list.details.remove%22)

> Built into core

```diff
+Tuuma sisse ehitatud
```

#### [`fof-upgrade-advisor.admin.list.details.replacement`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.list.details.replacement%22)

> → {replacement}

```diff
+→ {replacement}
```

#### [`fof-upgrade-advisor.admin.list.details.unknown`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.list.details.unknown%22)

> Not found

```diff
+Ei leitud
```

#### [`fof-upgrade-advisor.admin.list.groups.decision.title`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.list.groups.decision.title%22)

> Needs a decision

```diff
+Vajab otsust
```

#### [`fof-upgrade-advisor.admin.list.groups.environment.description`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.list.groups.environment.description%22)

> Fix these before upgrading.

```diff
+Paranda need enne uuendamist.
```

#### [`fof-upgrade-advisor.admin.list.groups.environment.title`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.list.groups.environment.title%22)

> Server environment

```diff
+Serveri keskond
```

#### [`fof-upgrade-advisor.admin.list.groups.ready.title`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.list.groups.ready.title%22)

> Ready

```diff
+Valmis
```

#### [`fof-upgrade-advisor.admin.list.groups.replace.title`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.list.groups.replace.title%22)

> Remove or replace

```diff
+Eemalda või asenda
```

#### [`fof-upgrade-advisor.admin.list.groups.unknown.title`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.list.groups.unknown.title%22)

> Couldn't check

```diff
+Kontrollimine ebaõnnestus
```

#### [`fof-upgrade-advisor.admin.overall.blocked`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.overall.blocked%22)

> Blocked: {reasons}

```diff
+Blokeeritud: {reasons}
```

#### [`fof-upgrade-advisor.admin.overall.reasons.check`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.overall.reasons.check%22)

> {title} needs fixing

```diff
+{title} vajab parandamist
```

#### [`fof-upgrade-advisor.admin.overall.reasons.unchecked`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.overall.reasons.unchecked%22)

> {count, plural, one {# extension} other {# extensions}} couldn't be checked

```diff
+{count, plural, one {# lisaprogrammi} other {# lisaprogrammi}} ei saanud kontrollida
```

#### [`fof-upgrade-advisor.admin.overall.unchecked_only`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.overall.unchecked_only%22)

> Nearly ready: {count, plural, one {# extension} other {# extensions}} couldn't be checked

```diff
+Peaaegu valmis: {count, plural, one {# lisaprogrammi} other {# lisaprogrammi}} ei saanud kontrollida
```

#### [`fof-upgrade-advisor.admin.repositories.add_composer`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.repositories.add_composer%22)

> Add repository

```diff
+Lisa hoidla
```

#### [`fof-upgrade-advisor.admin.repositories.add_floxum`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.repositories.add_floxum%22)

> Add Floxum

```diff
+Lisa Floxum
```

#### [`fof-upgrade-advisor.admin.repositories.empty`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.repositories.empty%22)

> No additional repositories configured.

```diff
+Lisahoidlaid pole seadistatud.
```

#### [`fof-upgrade-advisor.admin.repositories.remove`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.repositories.remove%22)

> Remove repository

```diff
+Eemalda hoidla
```

#### [`fof-upgrade-advisor.admin.repositories.test`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.repositories.test%22)

> Test connection

```diff
+Testi ühendust
```

#### [`fof-upgrade-advisor.admin.repositories.test_fail_auth`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.repositories.test_fail_auth%22)

> Authentication failed — check the token

```diff
+Autentimine ebaõnnestus - kontrolli kinnituskoodi
```

#### [`fof-upgrade-advisor.admin.repositories.test_fail_invalid`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.repositories.test_fail_invalid%22)

> Invalid response — check the URL

```diff
+Vigane vastus - kontrolli URL-i
```

#### [`fof-upgrade-advisor.admin.repositories.test_fail_unreachable`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.repositories.test_fail_unreachable%22)

> Could not reach the repository

```diff
+Koguga ühenduse loomine ebaõnnestus
```

#### [`fof-upgrade-advisor.admin.repositories.test_ok`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.repositories.test_ok%22)

> Connected

```diff
+Ühendatud
```

#### [`fof-upgrade-advisor.admin.repositories.token`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.repositories.token%22)

> Token

```diff
+Kontrollkood
```

#### [`fof-upgrade-advisor.admin.repositories.type_composer`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.repositories.type_composer%22)

> Private Packagist / Custom

```diff
+Privaatne Packagist / Kohandatud
```

#### [`fof-upgrade-advisor.admin.repositories.type_floxum`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.repositories.type_floxum%22)

> Floxum

```diff
+Floxum
```

#### [`fof-upgrade-advisor.admin.repositories.url`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.repositories.url%22)

> Repository URL

```diff
+Hoidla URL
```

#### [`fof-upgrade-advisor.admin.repositories.username`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.repositories.username%22)

> Username

```diff
+Kasutajanimi
```

#### [`fof-upgrade-advisor.admin.summary.blocked`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.summary.blocked%22)

> {count} blocked

```diff
+{count} blokeeritud
```

#### [`fof-upgrade-advisor.admin.summary.checked`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.summary.checked%22)

> Checked {time}

```diff
+Kontrollitud {time}
```

#### [`fof-upgrade-advisor.admin.summary.data_as_of`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.summary.data_as_of%22)

> Package data from {time}

```diff
+Paki andmed ajast {time}
```

#### [`fof-upgrade-advisor.admin.summary.export`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.summary.export%22)

> Export CSV

```diff
+Ekspordi CSV
```

#### [`fof-upgrade-advisor.admin.summary.progress`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.summary.progress%22)

> {percent}% of extensions ready as-is

```diff
+{percent}% lisaprogrammi on valmis praegusel kujul
```

#### [`fof-upgrade-advisor.admin.summary.ready`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.summary.ready%22)

> {count} ready as-is

```diff
+{count} valmis praegusel kujul
```

#### [`fof-upgrade-advisor.admin.summary.recommended`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.summary.recommended%22)

> {version} recommended

```diff
+Soovitatud versioon {version}
```

#### [`fof-upgrade-advisor.admin.summary.refresh`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.summary.refresh%22)

> Refresh

```diff
+Värskenda
```

#### [`fof-upgrade-advisor.admin.summary.refresh_cooldown`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.summary.refresh_cooldown%22)

> Refresh ({seconds}s)

```diff
+Värskenda ({seconds}s)
```

#### [`fof-upgrade-advisor.admin.summary.unknown`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.summary.unknown%22)

> {count} couldn't be checked

```diff
+{count} ei saanud kontrollida
```

#### [`fof-upgrade-advisor.admin.tabs.report`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.tabs.report%22)

> Readiness report

```diff
+Valmiduse aruanne
```

#### [`fof-upgrade-advisor.admin.tabs.repositories`](https://weblate.rob006.net/translate/flarum2/fof-upgrade-advisor/et/?q=context%3A%3D%22fof-upgrade-advisor.admin.tabs.repositories%22)

> Repositories

```diff
+Hoidlad
```


### `forumaker-magicbb` (missing)

#### [`forumaker-magicbb.admin.settings.bb_audio`](https://weblate.rob006.net/translate/flarum2/forumaker-magicbb/et/?q=context%3A%3D%22forumaker-magicbb.admin.settings.bb_audio%22)

> Audio

```diff
+Heli
```

#### [`forumaker-magicbb.admin.settings.bb_color`](https://weblate.rob006.net/translate/flarum2/forumaker-magicbb/et/?q=context%3A%3D%22forumaker-magicbb.admin.settings.bb_color%22)

> Color

```diff
+Värv
```

#### [`forumaker-magicbb.admin.settings.bb_image`](https://weblate.rob006.net/translate/flarum2/forumaker-magicbb/et/?q=context%3A%3D%22forumaker-magicbb.admin.settings.bb_image%22)

> Image alignment

```diff
+Pildi joondus
```

#### [`forumaker-magicbb.admin.settings.bb_justify`](https://weblate.rob006.net/translate/flarum2/forumaker-magicbb/et/?q=context%3A%3D%22forumaker-magicbb.admin.settings.bb_justify%22)

> Justify

```diff
+Mõlemale poole joondatud
```

#### [`forumaker-magicbb.admin.settings.bb_spoiler`](https://weblate.rob006.net/translate/flarum2/forumaker-magicbb/et/?q=context%3A%3D%22forumaker-magicbb.admin.settings.bb_spoiler%22)

> Spoiler

```diff
+Spoiler
```


### `forumaker-magicread` (missing)

#### [`forumaker-magicread.admin.settings.enable_counter_help`](https://weblate.rob006.net/translate/flarum2/forumaker-magicread/et/?q=context%3A%3D%22forumaker-magicread.admin.settings.enable_counter_help%22)

> Adds a character counter to the top-right corner of the message input

```diff
+Lisab vestluse tekstiakna üles paremale nurka märkide loenduri
```

#### [`forumaker-magicread.admin.settings.enable_discussion_pager`](https://weblate.rob006.net/translate/flarum2/forumaker-magicread/et/?q=context%3A%3D%22forumaker-magicread.admin.settings.enable_discussion_pager%22)

> Show page navigation instead of scroll bar

```diff
+Kerimisriba asemel näidatakse lehekülgedeks jagamist
```

#### [`forumaker-magicread.admin.settings.enable_discussion_pager_help`](https://weblate.rob006.net/translate/flarum2/forumaker-magicread/et/?q=context%3A%3D%22forumaker-magicread.admin.settings.enable_discussion_pager_help%22)

> Removes the discussion scrubber, adds page navigation above and below the page and disables auto-scrolling

```diff
+Eemaldab vestluse kerimisriba, lisab lehe algusesse ja lõppu lehekülgedeks jagamise valiku ning lülitab automaatse kerimise välja
```

#### [`forumaker-magicread.admin.settings.enable_pagination_help`](https://weblate.rob006.net/translate/flarum2/forumaker-magicread/et/?q=context%3A%3D%22forumaker-magicread.admin.settings.enable_pagination_help%22)

> Keeps the discussion scrubber visible and adds a page picker below it

```diff
+Vestluse kerimisriba on nähtav ja lisab selle alla lehekülje valiku
```

#### [`forumaker-magicread.admin.settings.enable_readmore_help`](https://weblate.rob006.net/translate/flarum2/forumaker-magicread/et/?q=context%3A%3D%22forumaker-magicread.admin.settings.enable_readmore_help%22)

> Hides long posts on profile pages and adds a button to expand them

```diff
+Peidab profiili lehelt pikad postitused ja lisab nupud nende laiendamiseks
```

#### [`forumaker-magicread.admin.settings.section_pagination`](https://weblate.rob006.net/translate/flarum2/forumaker-magicread/et/?q=context%3A%3D%22forumaker-magicread.admin.settings.section_pagination%22)

> Pagination

```diff
+Lehekülgedeks jagamine
```

#### [`forumaker-magicread.forum.pager.first`](https://weblate.rob006.net/translate/flarum2/forumaker-magicread/et/?q=context%3A%3D%22forumaker-magicread.forum.pager.first%22)

> Return to the beginning

```diff
+Tagasi algusesse
```

#### [`forumaker-magicread.forum.pager.go`](https://weblate.rob006.net/translate/flarum2/forumaker-magicread/et/?q=context%3A%3D%22forumaker-magicread.forum.pager.go%22)

> Go

```diff
+Mine
```

#### [`forumaker-magicread.forum.pager.input_label`](https://weblate.rob006.net/translate/flarum2/forumaker-magicread/et/?q=context%3A%3D%22forumaker-magicread.forum.pager.input_label%22)

> Jump to page

```diff
+Mine lehele
```

#### [`forumaker-magicread.forum.pager.last`](https://weblate.rob006.net/translate/flarum2/forumaker-magicread/et/?q=context%3A%3D%22forumaker-magicread.forum.pager.last%22)

> Go to the last page

```diff
+Mine viimasele lehele
```

#### [`forumaker-magicread.forum.pager.next`](https://weblate.rob006.net/translate/flarum2/forumaker-magicread/et/?q=context%3A%3D%22forumaker-magicread.forum.pager.next%22)

> Next page

```diff
+Järgmine leht
```

#### [`forumaker-magicread.forum.pager.page`](https://weblate.rob006.net/translate/flarum2/forumaker-magicread/et/?q=context%3A%3D%22forumaker-magicread.forum.pager.page%22)

> Page

```diff
+Leht
```

#### [`forumaker-magicread.forum.pager.prev`](https://weblate.rob006.net/translate/flarum2/forumaker-magicread/et/?q=context%3A%3D%22forumaker-magicread.forum.pager.prev%22)

> Previous page

```diff
+Eelmine leht
```


### `forumaker-magicslider` (missing)

#### [`forumaker-magicslider.admin.settings.add_slide`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.add_slide%22)

> Add slide

```diff
+Lisa slaid
```

#### [`forumaker-magicslider.admin.settings.autoplay`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.autoplay%22)

> Autoplay interval

```diff
+Automaatse esitamise intervall
```

#### [`forumaker-magicslider.admin.settings.autoplay_help`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.autoplay_help%22)

> 0 disables auto slide. In seconds

```diff
+0 lülitab automaatse slaidivahetuse välja. Väärtus on sekundites
```

#### [`forumaker-magicslider.admin.settings.delete`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.delete%22)

> Delete

```diff
+Kustuta
```

#### [`forumaker-magicslider.admin.settings.disable_desktop`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.disable_desktop%22)

> Disable slider on desktop

```diff
+Lülita slaidid töölaual välja
```

#### [`forumaker-magicslider.admin.settings.disable_desktop_help`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.disable_desktop_help%22)

> Hide on screens wider than 768px

```diff
+Peida ekraanidel, mis on laiemad kui 768 pikslit
```

#### [`forumaker-magicslider.admin.settings.disable_mobile`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.disable_mobile%22)

> Disable slider on mobile

```diff
+Lülita slaidid mobiilil välja
```

#### [`forumaker-magicslider.admin.settings.disable_mobile_help`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.disable_mobile_help%22)

> Hide on screens up to 768px

```diff
+Peida ekraanidel, mis on kitsamad kui 768 pikslit
```

#### [`forumaker-magicslider.admin.settings.drag`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.drag%22)

> Drag to reorder

```diff
+Järjekorra muutmiseks lohista
```

#### [`forumaker-magicslider.admin.settings.fit_to_layout`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.fit_to_layout%22)

> Align slider to main layout width

```diff
+Lisa slaidid peamisele paigutuse laiusele
```

#### [`forumaker-magicslider.admin.settings.fit_to_layout_help`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.fit_to_layout_help%22)

> When enabled, the slider spans exactly the width of the main content container on tags or discussion list

```diff
+Kui see on sisse lülitatud, siis slaidide laius on täpselt peamise siltide või vestluse konteineri laius
```

#### [`forumaker-magicslider.admin.settings.height`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.height%22)

> Height

```diff
+Kõrgus
```

#### [`forumaker-magicslider.admin.settings.height_help`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.height_help%22)

> Fixed height for this screen type

```diff
+Fikseeritud kõrgus selle ekraanitüübi jaoks
```

#### [`forumaker-magicslider.admin.settings.hide_on_tag_pages`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.hide_on_tag_pages%22)

> Hide slider on tag pages

```diff
+Peida slaidid siltide leheküljel
```

#### [`forumaker-magicslider.admin.settings.hide_on_tag_pages_help`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.hide_on_tag_pages_help%22)

> Show Flarum's default tag hero on tag pages instead of the slider

```diff
+Näita slaidide asemel Flarumi enda siltide teksti ja kirjeldust
```

#### [`forumaker-magicslider.admin.settings.image_placeholder`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.image_placeholder%22)

> Image URL

```diff
+Pildi URL
```

#### [`forumaker-magicslider.admin.settings.link_placeholder`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.link_placeholder%22)

> Link URL

```diff
+Lingi URL
```

#### [`forumaker-magicslider.admin.settings.new_tab`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.new_tab%22)

> Open in new tab

```diff
+Ava uuel vahekaardil
```

#### [`forumaker-magicslider.admin.settings.padding`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.padding%22)

> Outer padding

```diff
+Väline polster
```

#### [`forumaker-magicslider.admin.settings.padding_help`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.padding_help%22)

> Space around the slider block

```diff
+Slaideri ploki ümber olev ruum
```

#### [`forumaker-magicslider.admin.settings.radius`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.radius%22)

> Border radius

```diff
+Piirjoone raadius
```

#### [`forumaker-magicslider.admin.settings.radius_help`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.radius_help%22)

> Corner rounding

```diff
+Nurga ümarus
```

#### [`forumaker-magicslider.admin.settings.section_behavior`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.section_behavior%22)

> Behavior

```diff
+KÄitumine
```

#### [`forumaker-magicslider.admin.settings.section_mobile`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.section_mobile%22)

> Mobile

```diff
+Mobiil
```

#### [`forumaker-magicslider.admin.settings.section_slides`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.section_slides%22)

> Slides

```diff
+Slaidid
```

#### [`forumaker-magicslider.admin.settings.upload_error`](https://weblate.rob006.net/translate/flarum2/forumaker-magicslider/et/?q=context%3A%3D%22forumaker-magicslider.admin.settings.upload_error%22)

> Could not upload image

```diff
+Pildi üleslaadimine ebaõnnestus
```


### `forumfortress-flarum` (missing)

#### [`forumfortress-flarum.admin.settings.add_detected_proxy`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/et/?q=context%3A%3D%22forumfortress-flarum.admin.settings.add_detected_proxy%22)

> Add detected proxy

```diff
+Lisa kaitstud proksi
```


### `huoxin-filter-rule-manager` (missing)

#### [`huoxin-filter-rule-manager.admin.active`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.active%22)

> Active

```diff
+Aktiivne
```

#### [`huoxin-filter-rule-manager.admin.add_ruleset`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.add_ruleset%22)

> Add ruleset

```diff
+Lisa reeglite komplekt
```

#### [`huoxin-filter-rule-manager.admin.cancel`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.cancel%22)

> Cancel

```diff
+Loobu
```

#### [`huoxin-filter-rule-manager.admin.config_groups_label`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.config_groups_label%22)

> Select Groups

```diff
+Otsi gruppe
```

#### [`huoxin-filter-rule-manager.admin.config_words_label`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.config_words_label%22)

> Words / phrases

```diff
+Sõnu / Fraase
```

#### [`huoxin-filter-rule-manager.admin.delete`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.delete%22)

> Delete

```diff
+Kustuta
```

#### [`huoxin-filter-rule-manager.admin.delete_success`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.delete_success%22)

> Ruleset deleted.

```diff
+Reeglite komplekt on kustutatud.
```

#### [`huoxin-filter-rule-manager.admin.discard_changes`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.discard_changes%22)

> Discard Changes

```diff
+Loobu muudatustest
```

#### [`huoxin-filter-rule-manager.admin.duplicate`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.duplicate%22)

> Duplicate

```diff
+Tee koopia
```

#### [`huoxin-filter-rule-manager.admin.edit`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.edit%22)

> Edit

```diff
+Muuda
```

#### [`huoxin-filter-rule-manager.admin.edit_ruleset`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.edit_ruleset%22)

> Edit ruleset

```diff
+Muuda reeglite komplekti
```

#### [`huoxin-filter-rule-manager.admin.export`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.export%22)

> Export

```diff
+Ekspordi
```

#### [`huoxin-filter-rule-manager.admin.export_all`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.export_all%22)

> Export All

```diff
+Ekspordi kõik
```

#### [`huoxin-filter-rule-manager.admin.headers.active`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.headers.active%22)

> Active

```diff
+Aktiivne
```

#### [`huoxin-filter-rule-manager.admin.headers.component`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.headers.component%22)

> Component Class

```diff
+Komponendi klass
```

#### [`huoxin-filter-rule-manager.admin.headers.display`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.headers.display%22)

> Display

```diff
+Vaade
```

#### [`huoxin-filter-rule-manager.admin.headers.identifier`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.headers.identifier%22)

> Identifier

```diff
+Identifikaator
```

#### [`huoxin-filter-rule-manager.admin.headers.label`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.headers.label%22)

> Label

```diff
+Silt
```

#### [`huoxin-filter-rule-manager.admin.headers.name`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.headers.name%22)

> Name

```diff
+Nimi
```

#### [`huoxin-filter-rule-manager.admin.headers.order`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.headers.order%22)

> Order

```diff
+Järjekord
```

#### [`huoxin-filter-rule-manager.admin.headers.rules`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.headers.rules%22)

> Rules

```diff
+Reeglid
```

#### [`huoxin-filter-rule-manager.admin.headers.runs`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.headers.runs%22)

> Runs

```diff
+Käivitab
```

#### [`huoxin-filter-rule-manager.admin.headers.scope`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.headers.scope%22)

> Scope

```diff
+Ulatus
```

#### [`huoxin-filter-rule-manager.admin.headers.status`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.headers.status%22)

> Status

```diff
+Staatus
```

#### [`huoxin-filter-rule-manager.admin.headers.template`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.headers.template%22)

> Template

```diff
+Mall
```

#### [`huoxin-filter-rule-manager.admin.headers.type`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.headers.type%22)

> Type

```diff
+Liik
```

#### [`huoxin-filter-rule-manager.admin.import`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.import%22)

> Import

```diff
+Impordi
```

#### [`huoxin-filter-rule-manager.admin.import_override_mode`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.import_override_mode%22)

> Override existing rulesets

```diff
+Kirjuta olemasolevad reeglite komplektid üle
```

#### [`huoxin-filter-rule-manager.admin.import_rulesets`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.import_rulesets%22)

> Import Rulesets

```diff
+Impordi reeglite komplekt
```

#### [`huoxin-filter-rule-manager.admin.inactive`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.inactive%22)

> Inactive

```diff
+Mitteaktiivne
```

#### [`huoxin-filter-rule-manager.admin.interventions.block`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.interventions.block%22)

> Block

```diff
+Blokeeri
```

#### [`huoxin-filter-rule-manager.admin.interventions.info`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.interventions.info%22)

> Info

```diff
+Info
```

#### [`huoxin-filter-rule-manager.admin.interventions.silent`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.interventions.silent%22)

> Silent

```diff
+Vaikne
```

#### [`huoxin-filter-rule-manager.admin.interventions.warning`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.interventions.warning%22)

> Warning

```diff
+Hoiatus
```

#### [`huoxin-filter-rule-manager.admin.keep_editing`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.keep_editing%22)

> Keep Editing

```diff
+Jätka muutmist
```

#### [`huoxin-filter-rule-manager.admin.modifiers.multiple_selected`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.modifiers.multiple_selected%22)

> {count} Modifiers

```diff
+{count} muutujat
```

#### [`huoxin-filter-rule-manager.admin.modifiers.strip_mentions`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.modifiers.strip_mentions%22)

> Strip Mentions

```diff
+Eemalda mainimised
```

#### [`huoxin-filter-rule-manager.admin.more_actions`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.more_actions%22)

> More Actions

```diff
+Veel tegevusi
```

#### [`huoxin-filter-rule-manager.admin.move_down`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.move_down%22)

> Move down

```diff
+Liiguta alla
```

#### [`huoxin-filter-rule-manager.admin.move_to_bottom`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.move_to_bottom%22)

> Move to bottom

```diff
+Liiguta alla
```

#### [`huoxin-filter-rule-manager.admin.move_to_top`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.move_to_top%22)

> Move to top

```diff
+Liiguta üles
```

#### [`huoxin-filter-rule-manager.admin.move_up`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.move_up%22)

> Move up

```diff
+Liiguta üles
```

#### [`huoxin-filter-rule-manager.admin.post_contexts.all`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.post_contexts.all%22)

> All Posts

```diff
+Kõik postitused
```

#### [`huoxin-filter-rule-manager.admin.post_contexts.discussion_start`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.post_contexts.discussion_start%22)

> New Discussions Only (First Post)

```diff
+Ainult uued vestlused (esimene postitus)
```

#### [`huoxin-filter-rule-manager.admin.post_contexts.reply`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.post_contexts.reply%22)

> Replies Only

```diff
+Ainult vastused
```

#### [`huoxin-filter-rule-manager.admin.preview`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.preview%22)

> Preview

```diff
+Eelvaade
```

#### [`huoxin-filter-rule-manager.admin.preview_placeholder`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.preview_placeholder%22)

> Your message will appear here.

```diff
+Sinu sõnumit näidatakse siin.
```

#### [`huoxin-filter-rule-manager.admin.registry_headers.global_tokens`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.registry_headers.global_tokens%22)

> Global

```diff
+Üldine
```

#### [`huoxin-filter-rule-manager.admin.registry_tabs.modes`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.registry_tabs.modes%22)

> Display Modes

```diff
+Näitamise režiimid
```

#### [`huoxin-filter-rule-manager.admin.registry_tabs.providers`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.registry_tabs.providers%22)

> Condition Providers

```diff
+Tingimuste pakkujad
```

#### [`huoxin-filter-rule-manager.admin.registry_tabs.templates`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.registry_tabs.templates%22)

> Display Templates

```diff
+Näita malle
```

#### [`huoxin-filter-rule-manager.admin.rule_builder.add_rule`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.rule_builder.add_rule%22)

> Add Rule

```diff
+Lisa reegel
```

#### [`huoxin-filter-rule-manager.admin.rule_builder.and`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.rule_builder.and%22)

> AND

```diff
+JA
```

#### [`huoxin-filter-rule-manager.admin.rule_builder.delete_rule`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.rule_builder.delete_rule%22)

> Delete Rule

```diff
+Kustuta reegel
```

#### [`huoxin-filter-rule-manager.admin.rule_builder.not`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.rule_builder.not%22)

> NOT

```diff
+MITTE
```

#### [`huoxin-filter-rule-manager.admin.rule_builder.or`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.rule_builder.or%22)

> OR

```diff
+VÕI
```

#### [`huoxin-filter-rule-manager.admin.rule_builder.value_placeholder`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.rule_builder.value_placeholder%22)

> Value...

```diff
+Väärtus...
```

#### [`huoxin-filter-rule-manager.admin.rule_scan_all`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.rule_scan_all%22)

> Find all matches

```diff
+Leia kõik kattuvused
```

#### [`huoxin-filter-rule-manager.admin.ruleset_custom_bg_color`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.ruleset_custom_bg_color%22)

> Background Color

```diff
+Taustavärv
```

#### [`huoxin-filter-rule-manager.admin.ruleset_custom_color_clear`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.ruleset_custom_color_clear%22)

> Clear to default

```diff
+Taasta vaikeväärtused
```

#### [`huoxin-filter-rule-manager.admin.ruleset_custom_color_transparent`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.ruleset_custom_color_transparent%22)

> Set transparent

```diff
+Tee läbipaistvaks
```

#### [`huoxin-filter-rule-manager.admin.ruleset_custom_icon`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.ruleset_custom_icon%22)

> Icon

```diff
+Ikoon
```

#### [`huoxin-filter-rule-manager.admin.ruleset_custom_icon_color`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.ruleset_custom_icon_color%22)

> Icon Color

```diff
+Ikooni värv
```

#### [`huoxin-filter-rule-manager.admin.ruleset_custom_text_color`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.ruleset_custom_text_color%22)

> Text Color

```diff
+Teksti värv
```

#### [`huoxin-filter-rule-manager.admin.ruleset_custom_title`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.ruleset_custom_title%22)

> Custom Title

```diff
+Kohandatud pealkiri
```

#### [`huoxin-filter-rule-manager.admin.ruleset_custom_title_placeholder`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.ruleset_custom_title_placeholder%22)

> e.g. Warning!

```diff
+nt. Hoiatus!
```

#### [`huoxin-filter-rule-manager.admin.ruleset_display_mode`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.ruleset_display_mode%22)

> Display mode

```diff
+Näitamise režiim
```

#### [`huoxin-filter-rule-manager.admin.ruleset_display_template`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.ruleset_display_template%22)

> Display Template

```diff
+Näitamise mall
```

#### [`huoxin-filter-rule-manager.admin.ruleset_intervention_type`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.ruleset_intervention_type%22)

> Intervention

```diff
+Sekkumine
```

#### [`huoxin-filter-rule-manager.admin.ruleset_is_active`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.ruleset_is_active%22)

> Enabled

```diff
+Sisse lülitatud
```

#### [`huoxin-filter-rule-manager.admin.ruleset_message`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.ruleset_message%22)

> Message

```diff
+Sõnum
```

#### [`huoxin-filter-rule-manager.admin.ruleset_name`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.ruleset_name%22)

> Name

```diff
+Nimi
```

#### [`huoxin-filter-rule-manager.admin.ruleset_no_icon`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.ruleset_no_icon%22)

> None

```diff
+Pole
```

#### [`huoxin-filter-rule-manager.admin.ruleset_primary_tags`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.ruleset_primary_tags%22)

> =&gt; flarum-tags.admin.tags.primary\_heading

```diff
+=> flarum-tags.admin.tags.primary_heading
```

#### [`huoxin-filter-rule-manager.admin.ruleset_scope_tags`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.ruleset_scope_tags%22)

> Tag IDs

```diff
+Sildi ID-d
```

#### [`huoxin-filter-rule-manager.admin.ruleset_scope_type`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.ruleset_scope_type%22)

> Applies to

```diff
+Rakendatakse
```

#### [`huoxin-filter-rule-manager.admin.ruleset_secondary_tags`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.ruleset_secondary_tags%22)

> =&gt; flarum-tags.admin.tags.secondary\_heading

```diff
+=> flarum-tags.admin.tags.secondary_heading
```

#### [`huoxin-filter-rule-manager.admin.runs.backend`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.runs.backend%22)

> Backend

```diff
+Admin
```

#### [`huoxin-filter-rule-manager.admin.runs.both`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.runs.both%22)

> Frontend + Backend

```diff
+Sait + Admin
```

#### [`huoxin-filter-rule-manager.admin.runs.frontend`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.runs.frontend%22)

> Frontend

```diff
+Sait
```

#### [`huoxin-filter-rule-manager.admin.runs.global`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.runs.global%22)

> Global

```diff
+Üldine
```

#### [`huoxin-filter-rule-manager.admin.save`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.save%22)

> Save

```diff
+Salvesta
```

#### [`huoxin-filter-rule-manager.admin.save_error`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.save_error%22)

> Could not save ruleset. Check the form for errors.

```diff
+Reeglite komplekti salvestamine ebaõnnestus. Vaata vigasid vormil.
```

#### [`huoxin-filter-rule-manager.admin.save_success`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.save_success%22)

> Ruleset saved.

```diff
+Reeglite komplekt on salvestatud.
```

#### [`huoxin-filter-rule-manager.admin.scope_filters.all`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.scope_filters.all%22)

> All

```diff
+Kõik
```

#### [`huoxin-filter-rule-manager.admin.scope_filters.global`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.scope_filters.global%22)

> Global

```diff
+Üldine
```

#### [`huoxin-filter-rule-manager.admin.scope_filters.normal_post`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.scope_filters.normal_post%22)

> Normal posts

```diff
+Tavalised postitused
```

#### [`huoxin-filter-rule-manager.admin.scope_filters.private_post`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.scope_filters.private_post%22)

> Private posts

```diff
+Privaatne postitus
```

#### [`huoxin-filter-rule-manager.admin.scope_filters.tag`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.scope_filters.tag%22)

> Tagged

```diff
+Sildiga
```

#### [`huoxin-filter-rule-manager.admin.scopes.global`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.scopes.global%22)

> All posts

```diff
+Kõik postitused
```

#### [`huoxin-filter-rule-manager.admin.scopes.normal_post`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.scopes.normal_post%22)

> Normal Discussions

```diff
+Tavalised vestlused
```

#### [`huoxin-filter-rule-manager.admin.scopes.private_post`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.scopes.private_post%22)

> Private Discussions

```diff
+Privaatsed vestlused
```

#### [`huoxin-filter-rule-manager.admin.scopes.tag`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.scopes.tag%22)

> Specific tags

```diff
+Konkreetsed sildid
```

#### [`huoxin-filter-rule-manager.admin.section_general`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.section_general%22)

> General

```diff
+Üldine
```

#### [`huoxin-filter-rule-manager.admin.section_moderation`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.section_moderation%22)

> Moderation Actions

```diff
+Modereerimise toimingud
```

#### [`huoxin-filter-rule-manager.admin.section_rules`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.section_rules%22)

> Rules

```diff
+Reeglid
```

#### [`huoxin-filter-rule-manager.admin.section_scope`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.section_scope%22)

> Scope

```diff
+Ulatus
```

#### [`huoxin-filter-rule-manager.admin.settings.global_require_approval`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.settings.global_require_approval%22)

> Require Approval

```diff
+Nõua heakskiitu
```

#### [`huoxin-filter-rule-manager.admin.settings_header`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.settings_header%22)

> Global Settings

```diff
+Üldised seaded
```

#### [`huoxin-filter-rule-manager.admin.tabs.registry`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.tabs.registry%22)

> Registry

```diff
+Register
```

#### [`huoxin-filter-rule-manager.admin.tabs.rulesets`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.tabs.rulesets%22)

> Rulesets

```diff
+Reeglitekomplekt
```

#### [`huoxin-filter-rule-manager.admin.tabs.settings`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.tabs.settings%22)

> Settings

```diff
+Seaded
```

#### [`huoxin-filter-rule-manager.admin.unsaved_changes_title`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.unsaved_changes_title%22)

> Unsaved Changes

```diff
+Salvestamata muudatused
```

#### [`huoxin-filter-rule-manager.admin.upload_json`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.admin.upload_json%22)

> Upload .json file

```diff
+Laadi üles .json fail
```

#### [`huoxin-filter-rule-manager.forum.modal_ok`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.forum.modal_ok%22)

> OK

```diff
+OK
```

#### [`huoxin-filter-rule-manager.forum.modal_title_block`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.forum.modal_title_block%22)

> Post blocked

```diff
+Postitus on blokeeritud
```

#### [`huoxin-filter-rule-manager.forum.modal_title_info`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.forum.modal_title_info%22)

> Heads up

```diff
+Infoks
```

#### [`huoxin-filter-rule-manager.forum.modal_title_warning`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.forum.modal_title_warning%22)

> Warning

```diff
+Hoiatus
```

#### [`huoxin-filter-rule-manager.forum.warning_modal_cancel`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.forum.warning_modal_cancel%22)

> Go back &amp; edit

```diff
+Mine tagasi ja muuda
```

#### [`huoxin-filter-rule-manager.forum.warning_modal_continue`](https://weblate.rob006.net/translate/flarum2/huoxin-filter-rule-manager/et/?q=context%3A%3D%22huoxin-filter-rule-manager.forum.warning_modal_continue%22)

> Continue anyway

```diff
+Jätka sellegipoolest
```


### `huoxin-money-reward` (missing)

#### [`huoxin-money-reward.api.error.decimals`](https://weblate.rob006.net/translate/flarum2/huoxin-money-reward/et/?q=context%3A%3D%22huoxin-money-reward.api.error.decimals%22)

> The amount is limited to {decimals} decimals.

```diff
+Summa on piiratud {decimals} komakohaga.
```

#### [`huoxin-money-reward.api.error.notEnoughFunds`](https://weblate.rob006.net/translate/flarum2/huoxin-money-reward/et/?q=context%3A%3D%22huoxin-money-reward.api.error.notEnoughFunds%22)

> Not enough funds.

```diff
+Pole piisavalt raha.
```

#### [`huoxin-money-reward.forum.modal.balance`](https://weblate.rob006.net/translate/flarum2/huoxin-money-reward/et/?q=context%3A%3D%22huoxin-money-reward.forum.modal.balance%22)

> Your balance: {amount}

```diff
+Sinu saldo: {amount}
```

#### [`huoxin-money-reward.forum.modal.label.comment`](https://weblate.rob006.net/translate/flarum2/huoxin-money-reward/et/?q=context%3A%3D%22huoxin-money-reward.forum.modal.label.comment%22)

> Comment (public)

```diff
+Kommentaar (avalik)
```

#### [`huoxin-money-reward.forum.modal.label.custom`](https://weblate.rob006.net/translate/flarum2/huoxin-money-reward/et/?q=context%3A%3D%22huoxin-money-reward.forum.modal.label.custom%22)

> Custom amount

```diff
+Kohandatud summa
```

#### [`huoxin-money-reward.forum.modal.optionCustom`](https://weblate.rob006.net/translate/flarum2/huoxin-money-reward/et/?q=context%3A%3D%22huoxin-money-reward.forum.modal.optionCustom%22)

> Custom

```diff
+Kohandatud
```

#### [`huoxin-money-reward.forum.modal.submit`](https://weblate.rob006.net/translate/flarum2/huoxin-money-reward/et/?q=context%3A%3D%22huoxin-money-reward.forum.modal.submit%22)

> Submit

```diff
+Saada
```

#### [`huoxin-money-reward.forum.notification.moneyReceived`](https://weblate.rob006.net/translate/flarum2/huoxin-money-reward/et/?q=context%3A%3D%22huoxin-money-reward.forum.notification.moneyReceived%22)

> You have received {amount}

```diff
+Said just {amount}
```

#### [`huoxin-money-reward.forum.profile.loadMore`](https://weblate.rob006.net/translate/flarum2/huoxin-money-reward/et/?q=context%3A%3D%22huoxin-money-reward.forum.profile.loadMore%22)

> Load More

```diff
+Laadi rohkem
```

#### [`huoxin-money-reward.forum.record.comment`](https://weblate.rob006.net/translate/flarum2/huoxin-money-reward/et/?q=context%3A%3D%22huoxin-money-reward.forum.record.comment%22)

> Comment:

```diff
+Kommentaar:
```

#### [`huoxin-money-reward.forum.record.privatePost`](https://weblate.rob006.net/translate/flarum2/huoxin-money-reward/et/?q=context%3A%3D%22huoxin-money-reward.forum.record.privatePost%22)

> in a private or hidden post

```diff
+privaatne või peidetud postitus
```

#### [`huoxin-money-reward.lib.modal.amount`](https://weblate.rob006.net/translate/flarum2/huoxin-money-reward/et/?q=context%3A%3D%22huoxin-money-reward.lib.modal.amount%22)

> Amount

```diff
+Summa
```

#### [`huoxin-money-reward.lib.modal.message`](https://weblate.rob006.net/translate/flarum2/huoxin-money-reward/et/?q=context%3A%3D%22huoxin-money-reward.lib.modal.message%22)

> Message

```diff
+Sõnum
```

#### [`huoxin-money-reward.lib.modal.messagePlaceholder`](https://weblate.rob006.net/translate/flarum2/huoxin-money-reward/et/?q=context%3A%3D%22huoxin-money-reward.lib.modal.messagePlaceholder%22)

> Enable notification to include a message

```diff
+Luba teavitusele sõnumi lisamine
```

#### [`huoxin-money-reward.lib.modal.notify`](https://weblate.rob006.net/translate/flarum2/huoxin-money-reward/et/?q=context%3A%3D%22huoxin-money-reward.lib.modal.notify%22)

> Send web notification to users

```diff
+Saada kasutajatele veebis teavitus
```

#### [`huoxin-money-reward.lib.modal.submit`](https://weblate.rob006.net/translate/flarum2/huoxin-money-reward/et/?q=context%3A%3D%22huoxin-money-reward.lib.modal.submit%22)

> Send

```diff
+Saada
```


### `huoxin-money-with-history` (missing)

#### [`huoxin-money-with-history.admin.permissions.disable_money_label`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.admin.permissions.disable_money_label%22)

> Disable money reward

```diff
+Lülita rahalised auhinnad välja
```

#### [`huoxin-money-with-history.admin.permissions.edit_money_label`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.admin.permissions.edit_money_label%22)

> Edit money

```diff
+Muuda raha
```

#### [`huoxin-money-with-history.admin.permissions.query_others_history`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.admin.permissions.query_others_history%22)

> View Others' Money History

```diff
+Teiste raha ajaloo vaatamine
```

#### [`huoxin-money-with-history.admin.remove_money_trigger.0`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.admin.remove_money_trigger.0%22)

> Never remove money

```diff
+Ära kunagi eemalda raha
```

#### [`huoxin-money-with-history.admin.remove_money_trigger.1`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.admin.remove_money_trigger.1%22)

> When a discussion/post is hidden or restored (default)

```diff
+Kui vestlus või postitus on peidetud või taastatud (vaikeväärtus)
```

#### [`huoxin-money-with-history.admin.remove_money_trigger.2`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.admin.remove_money_trigger.2%22)

> When a discussion/post is deleted

```diff
+Kui postitus või vestlus kustutatakse
```

#### [`huoxin-money-with-history.admin.settings.discussion_reward_amount`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.admin.settings.discussion_reward_amount%22)

> Money given for a new discussion

```diff
+Uue vestluse eest antud raha
```

#### [`huoxin-money-with-history.admin.settings.post_reward_amount`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.admin.settings.post_reward_amount%22)

> Money given for a new post

```diff
+Uue postituse eest antud raha
```

#### [`huoxin-money-with-history.admin.settings.remove_money_trigger`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.admin.settings.remove_money_trigger%22)

> Automatically update money

```diff
+Uuenda raha automaatselt
```

#### [`huoxin-money-with-history.forum.list-empty`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.list-empty%22)

> No records found

```diff
+Andmeid ei leitud
```

#### [`huoxin-money-with-history.forum.modal.current`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.modal.current%22)

> Current:

```diff
+Praegune:
```

#### [`huoxin-money-with-history.forum.modal.reason`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.modal.reason%22)

> Reason / Note (optional)

```diff
+Põhjus /Märkus (valikuline)
```

#### [`huoxin-money-with-history.forum.modal.reason_placeholder`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.modal.reason_placeholder%22)

> Explain why this adjustment was made...

```diff
+Selgita, miks see muudatus tehti...
```

#### [`huoxin-money-with-history.forum.modal.submit_button`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.modal.submit_button%22)

> =&gt; core.ref.save\_changes

```diff
+=> core.ref.save_changes
```

#### [`huoxin-money-with-history.forum.modal.title`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.modal.title%22)

> {username}'s money

```diff
+{username} raha
```

#### [`huoxin-money-with-history.forum.money-history.discussion-hidden`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.money-history.discussion-hidden%22)

> Discussion hidden deduction

```diff
+Vähendamine vestluse peitmisel
```

#### [`huoxin-money-with-history.forum.money-history.discussion-restored`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.money-history.discussion-restored%22)

> Discussion restore reward

```diff
+Tasu vestluse taastamise eest
```

#### [`huoxin-money-with-history.forum.money-history.discussion-reward`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.money-history.discussion-reward%22)

> Discussion reward

```diff
+Vestluse tasu
```

#### [`huoxin-money-with-history.forum.money-history.manual-adjustment`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.money-history.manual-adjustment%22)

> Manual balance adjustment

```diff
+Saldo käsitsi muutmine
```

#### [`huoxin-money-with-history.forum.money-history.manual-adjustment-with-reason`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.money-history.manual-adjustment-with-reason%22)

> Manual adjustment: {reason}

```diff
+Käsitsi muutmine: {reason}
```

#### [`huoxin-money-with-history.forum.money-history.post-deleted`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.money-history.post-deleted%22)

> Post deletion deduction

```diff
+Vähendamine postituse kustutamisel
```

#### [`huoxin-money-with-history.forum.money-history.post-hidden`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.money-history.post-hidden%22)

> Post hidden deduction

```diff
+Vähendamine postituse peitmisel
```

#### [`huoxin-money-with-history.forum.money-history.post-liked`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.money-history.post-liked%22)

> Post like reward

```diff
+Postituse meeldimise tasu
```

#### [`huoxin-money-with-history.forum.money-history.post-restored`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.money-history.post-restored%22)

> Post restore reward

```diff
+Postituse taastamise tasu
```

#### [`huoxin-money-with-history.forum.money-history.post-reward`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.money-history.post-reward%22)

> Post reward

```diff
+Postituse tasu
```

#### [`huoxin-money-with-history.forum.money-history.post-unliked`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.money-history.post-unliked%22)

> Post unlike deduction

```diff
+Vähendamine postituse mittemeeldimisel
```

#### [`huoxin-money-with-history.forum.nav`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.nav%22)

> Money History

```diff
+Raha ajalugu
```

#### [`huoxin-money-with-history.forum.record.money-in`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.record.money-in%22)

> Reward

```diff
+Tasu
```

#### [`huoxin-money-with-history.forum.record.money-list-amount`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.record.money-list-amount%22)

> Amount

```diff
+Summa
```

#### [`huoxin-money-with-history.forum.record.money-list-assign-at`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.record.money-list-assign-at%22)

> Time

```diff
+Aeg
```

#### [`huoxin-money-with-history.forum.record.money-list-balance`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.record.money-list-balance%22)

> Balance

```diff
+Saldo
```

#### [`huoxin-money-with-history.forum.record.money-list-from-user`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.record.money-list-from-user%22)

> Operator

```diff
+Operaator
```

#### [`huoxin-money-with-history.forum.record.money-list-id`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.record.money-list-id%22)

> ID

```diff
+ID
```

#### [`huoxin-money-with-history.forum.record.money-list-target-user`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.record.money-list-target-user%22)

> Operation account

```diff
+Opereerimise konto
```

#### [`huoxin-money-with-history.forum.record.money-list-transfer-notes`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.record.money-list-transfer-notes%22)

> Purpose

```diff
+Eesmärk
```

#### [`huoxin-money-with-history.forum.record.money-list-type`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.record.money-list-type%22)

> Type

```diff
+Liik
```

#### [`huoxin-money-with-history.forum.record.money-out`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.record.money-out%22)

> Charging

```diff
+Laadimine
```

#### [`huoxin-money-with-history.forum.title`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.title%22)

> Money History

```diff
+Raha ajalugu
```

#### [`huoxin-money-with-history.forum.user_controls.money_button`](https://weblate.rob006.net/translate/flarum2/huoxin-money-with-history/et/?q=context%3A%3D%22huoxin-money-with-history.forum.user_controls.money_button%22)

> Edit money

```diff
+Muuda raha
```


### `huseyinfiliz-awards` (missing)

#### [`huseyinfiliz-awards.admin.awards.categories`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.awards.categories%22)

> Categories

```diff
+Kategooriad
```

#### [`huseyinfiliz-awards.admin.awards.create`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.awards.create%22)

> Create Award

```diff
+Loo auhind
```

#### [`huseyinfiliz-awards.admin.awards.create_title`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.awards.create_title%22)

> Create New Award

```diff
+Loo uus auhind
```

#### [`huseyinfiliz-awards.admin.awards.delete_confirm`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.awards.delete_confirm%22)

> Are you sure you want to delete this award?

```diff
+Oled sa kindel, et soovid selle auhinna kustutada?
```

#### [`huseyinfiliz-awards.admin.awards.edit_title`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.awards.edit_title%22)

> Edit Award

```diff
+Muuda auhinda
```

#### [`huseyinfiliz-awards.admin.awards.empty`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.awards.empty%22)

> No awards created yet.

```diff
+Ühtegi auhinda pole veel loodud
```

#### [`huseyinfiliz-awards.admin.awards.name`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.awards.name%22)

> Award Name

```diff
+Auhinna nimi
```

#### [`huseyinfiliz-awards.admin.awards.publish`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.awards.publish%22)

> Publish Results

```diff
+Avalda tulemused
```

#### [`huseyinfiliz-awards.admin.awards.status`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.awards.status%22)

> Status

```diff
+Staatus
```

#### [`huseyinfiliz-awards.admin.awards.status_active`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.awards.status_active%22)

> Active

```diff
+Aktiivne
```

#### [`huseyinfiliz-awards.admin.awards.status_draft`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.awards.status_draft%22)

> Draft

```diff
+Mustand
```

#### [`huseyinfiliz-awards.admin.awards.status_ended`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.awards.status_ended%22)

> Ended

```diff
+Lõpetatud
```

#### [`huseyinfiliz-awards.admin.awards.status_published`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.awards.status_published%22)

> Published

```diff
+Avaldatud
```

#### [`huseyinfiliz-awards.admin.awards.title`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.awards.title%22)

> Manage Awards

```diff
+Halda auhindasid
```

#### [`huseyinfiliz-awards.admin.awards.year`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.awards.year%22)

> Year

```diff
+Aasta
```

#### [`huseyinfiliz-awards.admin.categories.create`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.categories.create%22)

> Create Category

```diff
+Loo kategooria
```

#### [`huseyinfiliz-awards.admin.categories.create_title`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.categories.create_title%22)

> Create New Category

```diff
+Loo uus kategooria
```

#### [`huseyinfiliz-awards.admin.categories.edit_title`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.categories.edit_title%22)

> Edit Category

```diff
+Muuda kategooriat
```

#### [`huseyinfiliz-awards.admin.categories.empty`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.categories.empty%22)

> No categories found.

```diff
+Kategooriaid ei leitud.
```

#### [`huseyinfiliz-awards.admin.categories.name`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.categories.name%22)

> Category Name

```diff
+Kategooria nimi
```

#### [`huseyinfiliz-awards.admin.categories.select_award`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.categories.select_award%22)

> Select Award

```diff
+Vali auhind
```

#### [`huseyinfiliz-awards.admin.categories.title`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.categories.title%22)

> Manage Categories

```diff
+Halda kategooriaid
```

#### [`huseyinfiliz-awards.admin.nav.description`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.nav.description%22)

> Manage community awards and voting

```diff
+Halda kogukonna auhindasid ja hääletamist
```

#### [`huseyinfiliz-awards.admin.nav.title`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.nav.title%22)

> Awards

```diff
+Auhinnad
```

#### [`huseyinfiliz-awards.admin.nominees.adjustment`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.nominees.adjustment%22)

> Adjustment

```diff
+Kohandamine
```

#### [`huseyinfiliz-awards.admin.nominees.image`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.nominees.image%22)

> Image

```diff
+Pilt
```

#### [`huseyinfiliz-awards.admin.nominees.image_url`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.nominees.image_url%22)

> Image URL

```diff
+Pildi URL
```

#### [`huseyinfiliz-awards.admin.nominees.reset`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.nominees.reset%22)

> Reset

```diff
+Nulli
```

#### [`huseyinfiliz-awards.admin.nominees.select_category`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.nominees.select_category%22)

> Select Category

```diff
+Vali kategooria
```

#### [`huseyinfiliz-awards.admin.permissions.manage`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.permissions.manage%22)

> Manage Awards

```diff
+Halda auhindasid
```

#### [`huseyinfiliz-awards.admin.permissions.view`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.permissions.view%22)

> View Awards

```diff
+Vaata auhindasid
```

#### [`huseyinfiliz-awards.admin.settings.nav_icon`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.settings.nav_icon%22)

> Navigation Icon

```diff
+Menüü ikoon
```

#### [`huseyinfiliz-awards.admin.settings.nav_title`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.settings.nav_title%22)

> Navigation Title

```diff
+Menüükirje nimi
```

#### [`huseyinfiliz-awards.admin.settings.title`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.settings.title%22)

> Settings

```diff
+Seaded
```

#### [`huseyinfiliz-awards.admin.suggestions.approve`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.suggestions.approve%22)

> Approve

```diff
+Kiida heaks
```

#### [`huseyinfiliz-awards.admin.suggestions.category`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.suggestions.category%22)

> Category

```diff
+Kategooria
```

#### [`huseyinfiliz-awards.admin.suggestions.date`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.suggestions.date%22)

> Date

```diff
+Kuupäev
```

#### [`huseyinfiliz-awards.admin.suggestions.empty`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.suggestions.empty%22)

> No pending suggestions

```diff
+Ootel olevaid soovitusi pole
```

#### [`huseyinfiliz-awards.admin.suggestions.merge`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.suggestions.merge%22)

> Merge

```diff
+Liida
```

#### [`huseyinfiliz-awards.admin.suggestions.merge_title`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.suggestions.merge_title%22)

> Merge Suggestion

```diff
+Liida soovitused
```

#### [`huseyinfiliz-awards.admin.suggestions.name`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.suggestions.name%22)

> Suggested Name

```diff
+Soovitatud nimi
```

#### [`huseyinfiliz-awards.admin.suggestions.reject`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.suggestions.reject%22)

> Reject

```diff
+Lükka tagasi
```

#### [`huseyinfiliz-awards.admin.suggestions.reject_confirm`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.suggestions.reject_confirm%22)

> Reject this suggestion?

```diff
+Kas lükata see soovitus tagasi?
```

#### [`huseyinfiliz-awards.admin.suggestions.user`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.suggestions.user%22)

> Submitted By

```diff
+Soovitaja
```

#### [`huseyinfiliz-awards.admin.tabs.awards`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.tabs.awards%22)

> Awards

```diff
+Auhinnad
```

#### [`huseyinfiliz-awards.admin.tabs.categories`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.tabs.categories%22)

> Categories

```diff
+Kategooriad
```

#### [`huseyinfiliz-awards.admin.tabs.settings`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.tabs.settings%22)

> Settings

```diff
+Seaded
```

#### [`huseyinfiliz-awards.admin.tabs.suggestions`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.tabs.suggestions%22)

> Suggestions

```diff
+Soovitused
```

#### [`huseyinfiliz-awards.admin.title`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.admin.title%22)

> Awards Management

```diff
+Auhindade haldamine
```

#### [`huseyinfiliz-awards.forum.empty.no_awards`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.empty.no_awards%22)

> No Active Awards

```diff
+Aktiivseid auhindasid pole
```

#### [`huseyinfiliz-awards.forum.hero.draft_preview`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.hero.draft_preview%22)

> Draft Preview

```diff
+Mustandi eelvaade
```

#### [`huseyinfiliz-awards.forum.hero.results_preview`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.hero.results_preview%22)

> Results Preview

```diff
+Tulemuste eelvaade
```

#### [`huseyinfiliz-awards.forum.hero.voting_ended`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.hero.voting_ended%22)

> Voting has ended

```diff
+Hääletamine on lõppenud
```

#### [`huseyinfiliz-awards.forum.my_votes.add_vote`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.my_votes.add_vote%22)

> Add Vote

```diff
+Lisa hääl
```

#### [`huseyinfiliz-awards.forum.my_votes.categories_remaining`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.my_votes.categories_remaining%22)

> Categories Without Votes

```diff
+Ilma häälteta kategooriad
```

#### [`huseyinfiliz-awards.forum.my_votes.change`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.my_votes.change%22)

> Change

```diff
+Muuda
```

#### [`huseyinfiliz-awards.forum.my_votes.no_votes`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.my_votes.no_votes%22)

> You haven't voted yet

```diff
+Sa pole veel hääletanud
```

#### [`huseyinfiliz-awards.forum.my_votes.remove`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.my_votes.remove%22)

> Remove

```diff
+Eemalda
```

#### [`huseyinfiliz-awards.forum.my_votes.vote_now`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.my_votes.vote_now%22)

> Vote Now

```diff
+Hääleta kohe
```

#### [`huseyinfiliz-awards.forum.nav.all_categories`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.nav.all_categories%22)

> All Categories

```diff
+Kõik kategooriad
```

#### [`huseyinfiliz-awards.forum.nav.categories`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.nav.categories%22)

> Categories

```diff
+Kategooriad
```

#### [`huseyinfiliz-awards.forum.nav.title`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.nav.title%22)

> Awards

```diff
+Auhinnad
```

#### [`huseyinfiliz-awards.forum.other.cancel`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.other.cancel%22)

> Cancel

```diff
+Loobu
```

#### [`huseyinfiliz-awards.forum.other.cancel_confirm`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.other.cancel_confirm%22)

> Cancel this suggestion?

```diff
+Kas tühistada see soovitus?
```

#### [`huseyinfiliz-awards.forum.other.my_suggestions`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.other.my_suggestions%22)

> My Suggestions

```diff
+Minu soovitused
```

#### [`huseyinfiliz-awards.forum.other.status_approved`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.other.status_approved%22)

> Approved

```diff
+Heaks kiidetud
```

#### [`huseyinfiliz-awards.forum.other.status_merged`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.other.status_merged%22)

> Merged

```diff
+Liidetud
```

#### [`huseyinfiliz-awards.forum.other.status_pending`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.other.status_pending%22)

> Pending

```diff
+Ootel
```

#### [`huseyinfiliz-awards.forum.other.status_rejected`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.other.status_rejected%22)

> Rejected

```diff
+Tagasi lükatud
```

#### [`huseyinfiliz-awards.forum.other.submit`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.other.submit%22)

> Submit Suggestion

```diff
+Saada soovitus
```

#### [`huseyinfiliz-awards.forum.page.select_award`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.page.select_award%22)

> Select Award

```diff
+Vali auhind
```

#### [`huseyinfiliz-awards.forum.prediction.correct`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.prediction.correct%22)

> Correct:

```diff
+Tõene:
```

#### [`huseyinfiliz-awards.forum.prediction.wrong`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.prediction.wrong%22)

> Wrong:

```diff
+Vale:
```

#### [`huseyinfiliz-awards.forum.progress.complete`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.progress.complete%22)

> Complete!

```diff
+Valmis!
```

#### [`huseyinfiliz-awards.forum.progress.next`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.progress.next%22)

> Next

```diff
+Järgm
```

#### [`huseyinfiliz-awards.forum.progress.prev`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.progress.prev%22)

> Prev

```diff
+Eelm
```

#### [`huseyinfiliz-awards.forum.results.full_results`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.results.full_results%22)

> Full Results

```diff
+Täielikud tulemused
```

#### [`huseyinfiliz-awards.forum.results.percentage`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.results.percentage%22)

> {percent}%

```diff
+{percent}%
```

#### [`huseyinfiliz-awards.forum.results.view_all`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.results.view_all%22)

> View All Results

```diff
+Vaata kõiki tulemusi
```

#### [`huseyinfiliz-awards.forum.results.winner`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.results.winner%22)

> Winner

```diff
+Võitja
```

#### [`huseyinfiliz-awards.forum.tabs.categories`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.tabs.categories%22)

> Categories

```diff
+Kategooriad
```

#### [`huseyinfiliz-awards.forum.tabs.results`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.tabs.results%22)

> Results

```diff
+Tulemused
```

#### [`huseyinfiliz-awards.forum.voting.select`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.forum.voting.select%22)

> Select

```diff
+Vali
```

#### [`huseyinfiliz-awards.lib.description`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.lib.description%22)

> Description

```diff
+Kirjeldus
```

#### [`huseyinfiliz-awards.lib.move_down`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.lib.move_down%22)

> Move Down

```diff
+Liiguta alla
```

#### [`huseyinfiliz-awards.lib.move_up`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.lib.move_up%22)

> Move Up

```diff
+Liiguta üles
```

#### [`huseyinfiliz-awards.lib.save`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.lib.save%22)

> Save Changes

```diff
+Salvesta muudatused
```

#### [`huseyinfiliz-awards.lib.upload_error`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.lib.upload_error%22)

> Failed to upload image

```diff
+Pildi üleslaadimine ebaõnnestus
```

#### [`huseyinfiliz-awards.lib.upload_image`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.lib.upload_image%22)

> Upload Image

```diff
+Laadi pilt üles
```

#### [`huseyinfiliz-awards.lib.upload_success`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-awards/et/?q=context%3A%3D%22huseyinfiliz-awards.lib.upload_success%22)

> Image uploaded successfully

```diff
+Pilt on üles laaditud
```


### `huseyinfiliz-bump` (missing)

#### [`huseyinfiliz-bump.admin.absorber_tags_label`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.absorber_tags_label%22)

> Apply to Tags

```diff
+Rakenda siltidele
```

#### [`huseyinfiliz-bump.admin.group_override_modal.add_title`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.group_override_modal.add_title%22)

> Add Group Override

```diff
+Lisa grupi ülekirjutus
```

#### [`huseyinfiliz-bump.admin.group_override_modal.cancel`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.group_override_modal.cancel%22)

> Cancel

```diff
+Loobu
```

#### [`huseyinfiliz-bump.admin.group_override_modal.custom_value`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.group_override_modal.custom_value%22)

> Custom value:

```diff
+Kohandatud väärtus:
```

#### [`huseyinfiliz-bump.admin.group_override_modal.edit_title`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.group_override_modal.edit_title%22)

> Edit Group Override

```diff
+Muuda grupi ülekirjutust
```

#### [`huseyinfiliz-bump.admin.group_override_modal.save`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.group_override_modal.save%22)

> Save Override

```diff
+Salvesta ülekirjutus
```

#### [`huseyinfiliz-bump.admin.group_override_modal.select_group`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.group_override_modal.select_group%22)

> Select Group

```diff
+Vali grupp
```

#### [`huseyinfiliz-bump.admin.group_overrides.edit`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.group_overrides.edit%22)

> Edit

```diff
+Muuda
```

#### [`huseyinfiliz-bump.admin.group_overrides.remove`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.group_overrides.remove%22)

> Remove

```diff
+Eemalda
```

#### [`huseyinfiliz-bump.admin.group_overrides.unlimited`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.group_overrides.unlimited%22)

> Unlimited

```diff
+Piiramatu
```

#### [`huseyinfiliz-bump.admin.group_overrides.using_global`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.group_overrides.using_global%22)

> (using global)

```diff
+(kasutatakse vaikeväärtust)
```

#### [`huseyinfiliz-bump.admin.manual_bump_tags_label`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.manual_bump_tags_label%22)

> Available in Tags

```diff
+Saadaval siltides
```

#### [`huseyinfiliz-bump.admin.recent_bumps.loading`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.recent_bumps.loading%22)

> Loading...

```diff
+Laadimine...
```

#### [`huseyinfiliz-bump.admin.recent_bumps.showing`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.recent_bumps.showing%22)

> Showing {count} activities

```diff
+Näitatakse {count} tegevust
```

#### [`huseyinfiliz-bump.admin.recent_bumps.system`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.recent_bumps.system%22)

> System

```diff
+Süsteem
```

#### [`huseyinfiliz-bump.admin.recent_bumps.type_auto`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.recent_bumps.type_auto%22)

> Automatic

```diff
+Automaatne
```

#### [`huseyinfiliz-bump.admin.recent_bumps.type_manual`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.recent_bumps.type_manual%22)

> Manual

```diff
+Käsitsi
```

#### [`huseyinfiliz-bump.admin.recent_bumps.untitled`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.recent_bumps.untitled%22)

> Untitled Discussion

```diff
+Pealkirjata vestulused
```

#### [`huseyinfiliz-bump.admin.recent_bumps.view_discussion`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.recent_bumps.view_discussion%22)

> View Discussion

```diff
+Vaata vestlust
```

#### [`huseyinfiliz-bump.admin.select_groups_modal.cancel`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.select_groups_modal.cancel%22)

> Cancel

```diff
+Loobu
```

#### [`huseyinfiliz-bump.admin.select_groups_modal.no_groups`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.select_groups_modal.no_groups%22)

> No groups available

```diff
+Ühtegi gruppi pole saadaval
```

#### [`huseyinfiliz-bump.admin.select_groups_modal.no_groups_selected`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.select_groups_modal.no_groups_selected%22)

> No groups selected

```diff
+Ühtegi gruppi pole valitud
```

#### [`huseyinfiliz-bump.admin.select_groups_modal.save`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.select_groups_modal.save%22)

> Save

```diff
+Salvesta
```

#### [`huseyinfiliz-bump.admin.select_groups_modal.select_button`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.select_groups_modal.select_button%22)

> Select Groups

```diff
+Vali grupid
```

#### [`huseyinfiliz-bump.admin.select_groups_modal.title`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.select_groups_modal.title%22)

> Select Groups

```diff
+Vali grupid
```

#### [`huseyinfiliz-bump.admin.stats.active`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.stats.active%22)

> Active

```diff
+Aktiivne
```

#### [`huseyinfiliz-bump.admin.stats.inactive`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.stats.inactive%22)

> Inactive

```diff
+Mitteaktiivne
```

#### [`huseyinfiliz-bump.admin.stats.week_bumps`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.stats.week_bumps%22)

> This Week

```diff
+See nädal
```

#### [`huseyinfiliz-bump.admin.tabs.group_overrides`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.tabs.group_overrides%22)

> Group Overrides

```diff
+Grupi ülekirjutused
```

#### [`huseyinfiliz-bump.admin.tabs.recent_bumps`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.admin.tabs.recent_bumps%22)

> Recent Activity

```diff
+Viimane tegevus
```

#### [`huseyinfiliz-bump.forum.bump_disabled`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/et/?q=context%3A%3D%22huseyinfiliz-bump.forum.bump_disabled%22)

> Disabled

```diff
+Välja lülitatud
```


### `huseyinfiliz-custom-profile-page` (missing)

#### [`huseyinfiliz-custom-profile-page.admin.permissions.edit_own`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.admin.permissions.edit_own%22)

> Edit own custom profile page

```diff
+Oma profiili lehe muutmine
```

#### [`huseyinfiliz-custom-profile-page.admin.permissions.moderate`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.admin.permissions.moderate%22)

> Moderate custom profile pages (edit any user's page)

```diff
+Kohandatud profiili lehekülgede modereerimine (iga kasutaja lehe muutmine)
```

#### [`huseyinfiliz-custom-profile-page.admin.permissions.view`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.admin.permissions.view%22)

> View custom profile pages

```diff
+Kohandatud profiililehe vaatamine
```

#### [`huseyinfiliz-custom-profile-page.admin.settings.allowed_html_tags`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.admin.settings.allowed_html_tags%22)

> Allowed HTML Tags

```diff
+Lubatud HTML sildid
```

#### [`huseyinfiliz-custom-profile-page.admin.settings.allowed_html_tags_help`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.admin.settings.allowed_html_tags_help%22)

> Comma-separated list of allowed HTML tags (e.g., b,i,u,strong,em,a). Only these tags will be displayed to users.

```diff
+Komaga eraldatud lubatud HTML-märgendite loend (nt b,i,u,strong,em,a). Kasutajatele kuvatakse ainult neid märgendeid.
```

#### [`huseyinfiliz-custom-profile-page.admin.settings.content_format`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.admin.settings.content_format%22)

> Content Format

```diff
+Sisu vorming
```

#### [`huseyinfiliz-custom-profile-page.admin.settings.default_template`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.admin.settings.default_template%22)

> Default Template

```diff
+Vaikimisi mall
```

#### [`huseyinfiliz-custom-profile-page.admin.settings.default_template_help`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.admin.settings.default_template_help%22)

> This content will automatically appear in the editor when users first create their custom page. Leave blank for an empty editor.

```diff
+See sisu ilmub redaktorisse automaatselt, kui kasutaja loob oma kohandatud lehe esmakordselt. Tühja redaktori jaoks jäta väli tühjaks.
```

#### [`huseyinfiliz-custom-profile-page.admin.settings.enable_media_embeds`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.admin.settings.enable_media_embeds%22)

> Enable Media Embeds

```diff
+Luba meedia põimimine
```

#### [`huseyinfiliz-custom-profile-page.admin.settings.enable_media_embeds_help`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.admin.settings.enable_media_embeds_help%22)

> Automatically convert YouTube links to embedded video players. If disabled, links will display as regular text links.

```diff
+Teisenda YouTube'i lingid automaatselt manustatud videopleieriteks. Kui see on keelatud, kuvatakse linke tavaliste tekstilinkidena.
```

#### [`huseyinfiliz-custom-profile-page.admin.settings.format_html`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.admin.settings.format_html%22)

> HTML

```diff
+HTML
```

#### [`huseyinfiliz-custom-profile-page.admin.settings.format_markdown`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.admin.settings.format_markdown%22)

> Markdown

```diff
+Markdown
```

#### [`huseyinfiliz-custom-profile-page.admin.settings.format_text`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.admin.settings.format_text%22)

> Plain Text

```diff
+Lihttekst
```

#### [`huseyinfiliz-custom-profile-page.admin.settings.tab_icon`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.admin.settings.tab_icon%22)

> Tab Icon (FontAwesome class)

```diff
+Kaardi ikoon (FontAwesome klass)
```

#### [`huseyinfiliz-custom-profile-page.admin.settings.tab_icon_help`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.admin.settings.tab_icon_help%22)

> Example: fas fa-file-alt, fas fa-user, fas fa-star

```diff
+Näiteks: fas fa-file-alt, fas fa-user, fas fa-star
```

#### [`huseyinfiliz-custom-profile-page.admin.settings.tab_title`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.admin.settings.tab_title%22)

> Profile Tab Title

```diff
+Profiili kaardi pealkiri
```

#### [`huseyinfiliz-custom-profile-page.admin.settings.url_slug`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.admin.settings.url_slug%22)

> URL Slug

```diff
+URL-i nimeosa
```

#### [`huseyinfiliz-custom-profile-page.admin.settings.url_slug_help`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.admin.settings.url_slug_help%22)

> The URL path for the custom page (e.g., 'customPage' makes /u/username/customPage). Use only letters, numbers, dashes, and underscores.

```diff
+Kohandatud lehe URL-tee (nt customPage loob aadressi /u/username/customPage). Kasuta ainult tähti, numbreid, sidekriipse ja allkriipse.
```

#### [`huseyinfiliz-custom-profile-page.forum.edit_modal.content_label`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.forum.edit_modal.content_label%22)

> Content

```diff
+Sisu
```

#### [`huseyinfiliz-custom-profile-page.forum.edit_modal.content_placeholder`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.forum.edit_modal.content_placeholder%22)

> Write your content here...

```diff
+Kirjuta oma sisu...
```

#### [`huseyinfiliz-custom-profile-page.forum.edit_modal.error`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.forum.edit_modal.error%22)

> Failed to save changes. Please try again.

```diff
+Muudatuste salvestamine ebaõnnestus. Palun proovi uuesti.
```

#### [`huseyinfiliz-custom-profile-page.forum.edit_modal.html_help`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.forum.edit_modal.html_help%22)

> You can use the following HTML tags: {tags}

```diff
+Võid kasutada neid HTML silte: {tags}
```

#### [`huseyinfiliz-custom-profile-page.forum.edit_modal.markdown_help`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.forum.edit_modal.markdown_help%22)

> You can use Markdown formatting: \*\*bold\*\*, \*italic\*, \[link\](url), \`code\`, etc.

```diff
+Toetab Markdown-vormindust: **paks**, *kaldkiri*, [link](url), `kood` jm.
```

#### [`huseyinfiliz-custom-profile-page.forum.edit_modal.submit_button`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.forum.edit_modal.submit_button%22)

> Save Changes

```diff
+Salvesta muudatused
```

#### [`huseyinfiliz-custom-profile-page.forum.edit_modal.text_help`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.forum.edit_modal.text_help%22)

> Plain text only. No HTML or Markdown formatting allowed.

```diff
+Ainult lihttekst. HTML või Markdown pole lubatud.
```

#### [`huseyinfiliz-custom-profile-page.forum.edit_modal.title`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.forum.edit_modal.title%22)

> Edit Custom Profile Page

```diff
+Muuda kohandatud profiili lehekülge
```

#### [`huseyinfiliz-custom-profile-page.forum.errors.load_failed`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.forum.errors.load_failed%22)

> Failed to load custom page

```diff
+Kohandatud lehe laadimine ebaõnnestus
```

#### [`huseyinfiliz-custom-profile-page.forum.errors.permission_denied`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.forum.errors.permission_denied%22)

> You do not have permission to view this page

```diff
+Sul pole õigusi selle lehekülje nägemiseks
```

#### [`huseyinfiliz-custom-profile-page.forum.profile_tab.cancel_button`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.forum.profile_tab.cancel_button%22)

> Cancel

```diff
+Loobu
```

#### [`huseyinfiliz-custom-profile-page.forum.profile_tab.edit_button`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.forum.profile_tab.edit_button%22)

> Edit Page

```diff
+Muuda lehekülge
```

#### [`huseyinfiliz-custom-profile-page.forum.profile_tab.empty_other`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.forum.profile_tab.empty_other%22)

> It looks like there is no content here.

```diff
+Näib, et siin pole sisu.
```

#### [`huseyinfiliz-custom-profile-page.forum.profile_tab.empty_own`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.forum.profile_tab.empty_own%22)

> It looks like you haven't created your custom page yet.

```diff
+Näib, et sa pole veel oma kohandatud lehekügle loonud.
```

#### [`huseyinfiliz-custom-profile-page.forum.profile_tab.loading`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.forum.profile_tab.loading%22)

> Loading...

```diff
+Laadimine...
```

#### [`huseyinfiliz-custom-profile-page.forum.profile_tab.save_button`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-custom-profile-page/et/?q=context%3A%3D%22huseyinfiliz-custom-profile-page.forum.profile_tab.save_button%22)

> Save

```diff
+Salvesta
```


### `huseyinfiliz-diff` (missing)

#### [`huseyinfiliz-diff.forum.deleteButton`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/et/?q=context%3A%3D%22huseyinfiliz-diff.forum.deleteButton%22)

> =&gt; core.forum.post\_controls.delete\_button

```diff
+=> core.forum.post_controls.delete_button
```

#### [`huseyinfiliz-diff.forum.deletedText`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/et/?q=context%3A%3D%22huseyinfiliz-diff.forum.deletedText%22)

> (deleted)

```diff
+(kustutatud)
```

#### [`huseyinfiliz-diff.forum.differences.currentContent`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/et/?q=context%3A%3D%22huseyinfiliz-diff.forum.differences.currentContent%22)

> =&gt; huseyinfiliz-diff.ref.currentContent

```diff
+=> huseyinfiliz-diff.ref.currentContent
```

#### [`huseyinfiliz-diff.forum.differences.originalContent`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/et/?q=context%3A%3D%22huseyinfiliz-diff.forum.differences.originalContent%22)

> =&gt; huseyinfiliz-diff.ref.originalContent

```diff
+=> huseyinfiliz-diff.ref.originalContent
```

#### [`huseyinfiliz-diff.forum.differences.revisionWithNumber`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/et/?q=context%3A%3D%22huseyinfiliz-diff.forum.differences.revisionWithNumber%22)

> =&gt; huseyinfiliz-diff.ref.revisionWithNumber

```diff
+=> huseyinfiliz-diff.ref.revisionWithNumber
```

#### [`huseyinfiliz-diff.forum.editedInfo`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/et/?q=context%3A%3D%22huseyinfiliz-diff.forum.editedInfo%22)

> =&gt; core.forum.post.edited\_tooltip

```diff
+=> core.forum.post.edited_tooltip
```

#### [`huseyinfiliz-diff.forum.editedText`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/et/?q=context%3A%3D%22huseyinfiliz-diff.forum.editedText%22)

> =&gt; core.forum.post.edited\_text

```diff
+=> core.forum.post.edited_text
```

#### [`huseyinfiliz-diff.forum.previewMode.currentContent`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/et/?q=context%3A%3D%22huseyinfiliz-diff.forum.previewMode.currentContent%22)

> =&gt; huseyinfiliz-diff.ref.currentContent

```diff
+=> huseyinfiliz-diff.ref.currentContent
```

#### [`huseyinfiliz-diff.forum.previewMode.originalContent`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/et/?q=context%3A%3D%22huseyinfiliz-diff.forum.previewMode.originalContent%22)

> =&gt; huseyinfiliz-diff.ref.originalContent

```diff
+=> huseyinfiliz-diff.ref.originalContent
```

#### [`huseyinfiliz-diff.forum.previewMode.revisionWithNumber`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/et/?q=context%3A%3D%22huseyinfiliz-diff.forum.previewMode.revisionWithNumber%22)

> =&gt; huseyinfiliz-diff.ref.revisionWithNumber

```diff
+=> huseyinfiliz-diff.ref.revisionWithNumber
```

#### [`huseyinfiliz-diff.forum.tooltips.originalContent`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/et/?q=context%3A%3D%22huseyinfiliz-diff.forum.tooltips.originalContent%22)

> =&gt; huseyinfiliz-diff.ref.originalContent

```diff
+=> huseyinfiliz-diff.ref.originalContent
```

#### [`huseyinfiliz-diff.forum.tooltips.preview`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/et/?q=context%3A%3D%22huseyinfiliz-diff.forum.tooltips.preview%22)

> =&gt; core.forum.composer.preview\_tooltip

```diff
+=> core.forum.composer.preview_tooltip
```

#### [`huseyinfiliz-diff.forum.tooltips.revisionWithNumber`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/et/?q=context%3A%3D%22huseyinfiliz-diff.forum.tooltips.revisionWithNumber%22)

> =&gt; huseyinfiliz-diff.ref.revisionWithNumber

```diff
+=> huseyinfiliz-diff.ref.revisionWithNumber
```


### `huseyinfiliz-language-detection` (missing)

#### [`huseyinfiliz-language-detection.admin.cleanup.button`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.cleanup.button%22)

> Delete old statistics now

```diff
+Kustuta vana statistika kohe
```

#### [`huseyinfiliz-language-detection.admin.dashboard.card_countries_label`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.dashboard.card_countries_label%22)

> Countries

```diff
+Riigid
```

#### [`huseyinfiliz-language-detection.admin.dashboard.card_requests_label`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.dashboard.card_requests_label%22)

> Pageviews

```diff
+Lehevaatamisi
```

#### [`huseyinfiliz-language-detection.admin.dashboard.card_unstated_label`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.dashboard.card_unstated_label%22)

> No preference

```diff
+Pole eelistust
```

#### [`huseyinfiliz-language-detection.admin.dashboard.card_visitors_label`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.dashboard.card_visitors_label%22)

> Daily visitors

```diff
+Päevaseid külastajaid
```

#### [`huseyinfiliz-language-detection.admin.dashboard.countries_column_country`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.dashboard.countries_column_country%22)

> Country

```diff
+Riik
```

#### [`huseyinfiliz-language-detection.admin.dashboard.countries_column_requests`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.dashboard.countries_column_requests%22)

> Pageviews

```diff
+Lehevaatamisi
```

#### [`huseyinfiliz-language-detection.admin.dashboard.countries_column_visitors`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.dashboard.countries_column_visitors%22)

> Daily visitors

```diff
+Päevaseid külastusi
```

#### [`huseyinfiliz-language-detection.admin.dashboard.languages_no_preference`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.dashboard.languages_no_preference%22)

> No language stated

```diff
+Ühtegi keelt pole märgitud
```

#### [`huseyinfiliz-language-detection.admin.dashboard.load_failed`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.dashboard.load_failed%22)

> The statistics could not be loaded.

```diff
+Statistika laadimine ebaõnnestus.
```

#### [`huseyinfiliz-language-detection.admin.dashboard.missing_column_language`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.dashboard.missing_column_language%22)

> Language

```diff
+Keel
```

#### [`huseyinfiliz-language-detection.admin.dashboard.missing_column_package`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.dashboard.missing_column_package%22)

> Language pack

```diff
+Keelepakk
```

#### [`huseyinfiliz-language-detection.admin.dashboard.missing_column_requests`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.dashboard.missing_column_requests%22)

> Pageviews

```diff
+Lehevaatamisi
```

#### [`huseyinfiliz-language-detection.admin.dashboard.missing_column_visitors`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.dashboard.missing_column_visitors%22)

> Daily visitors

```diff
+Päevaseid külastusi
```

#### [`huseyinfiliz-language-detection.admin.dashboard.missing_no_package`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.dashboard.missing_no_package%22)

> No single language pack

```diff
+Ühtegi keelepakki pole
```

#### [`huseyinfiliz-language-detection.admin.dashboard.tab_countries`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.dashboard.tab_countries%22)

> Countries

```diff
+Riigid
```

#### [`huseyinfiliz-language-detection.admin.dashboard.tab_languages`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.dashboard.tab_languages%22)

> Languages

```diff
+Keeled
```

#### [`huseyinfiliz-language-detection.admin.dashboard.tab_missing`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.dashboard.tab_missing%22)

> Missing

```diff
+Puudub
```

#### [`huseyinfiliz-language-detection.admin.dashboard.tab_settings`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.dashboard.tab_settings%22)

> Settings

```diff
+Seaded
```

#### [`huseyinfiliz-language-detection.admin.dashboard.trend_title`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.dashboard.trend_title%22)

> Pageviews per day

```diff
+Lehevaatamisi päeva kohta
```

#### [`huseyinfiliz-language-detection.admin.dashboard.window_30`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.dashboard.window_30%22)

> 30 days

```diff
+30 päeva
```

#### [`huseyinfiliz-language-detection.admin.dashboard.window_7`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.dashboard.window_7%22)

> 7 days

```diff
+7 päeva
```

#### [`huseyinfiliz-language-detection.admin.dashboard.window_90`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.dashboard.window_90%22)

> 90 days

```diff
+90 päeva
```

#### [`huseyinfiliz-language-detection.admin.settings.default_locale_label`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.settings.default_locale_label%22)

> Fallback language

```diff
+Tagavara keel
```

#### [`huseyinfiliz-language-detection.admin.settings.enable_analytics_label`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.settings.enable_analytics_label%22)

> Collect language statistics

```diff
+Kogu keele statistikat
```

#### [`huseyinfiliz-language-detection.admin.settings.retention_days_180`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.settings.retention_days_180%22)

> 180 days

```diff
+180 päeva
```

#### [`huseyinfiliz-language-detection.admin.settings.retention_days_30`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.settings.retention_days_30%22)

> 30 days

```diff
+30 päeva
```

#### [`huseyinfiliz-language-detection.admin.settings.retention_days_365`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.settings.retention_days_365%22)

> 365 days

```diff
+365 päeva
```

#### [`huseyinfiliz-language-detection.admin.settings.retention_days_90`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.settings.retention_days_90%22)

> 90 days

```diff
+90 päeva
```

#### [`huseyinfiliz-language-detection.admin.settings.retention_days_never`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-language-detection/et/?q=context%3A%3D%22huseyinfiliz-language-detection.admin.settings.retention_days_never%22)

> Never delete

```diff
+Ära kustuta kunagi
```


### `huseyinfiliz-leaderboard` (missing)

#### [`huseyinfiliz-leaderboard.admin.modals.cancel`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.modals.cancel%22)

> Cancel

```diff
+Loobu
```

#### [`huseyinfiliz-leaderboard.admin.modals.close`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.modals.close%22)

> Close

```diff
+Sulge
```

#### [`huseyinfiliz-leaderboard.admin.modals.none_selected`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.modals.none_selected%22)

> None selected

```diff
+Midagi pole valitud
```

#### [`huseyinfiliz-leaderboard.admin.modals.save`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.modals.save%22)

> Save

```diff
+Salvesta
```

#### [`huseyinfiliz-leaderboard.admin.modals.select_groups`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.modals.select_groups%22)

> Select Groups

```diff
+Vali grupid
```

#### [`huseyinfiliz-leaderboard.admin.modals.select_tags`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.modals.select_tags%22)

> Select Tags

```diff
+Vali sildid
```

#### [`huseyinfiliz-leaderboard.admin.settings.excluded_groups_label`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.settings.excluded_groups_label%22)

> Excluded Groups

```diff
+Eiratud grupid
```

#### [`huseyinfiliz-leaderboard.admin.settings.excluded_tags_label`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.settings.excluded_tags_label%22)

> Excluded Tags

```diff
+Eiratud sildid
```

#### [`huseyinfiliz-leaderboard.admin.settings.extension_not_enabled`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.settings.extension_not_enabled%22)

> This extension is not enabled.

```diff
+See lisaprogramm pole sisse lülitatud.
```

#### [`huseyinfiliz-leaderboard.admin.settings.points_best_answer_label`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.settings.points_best_answer_label%22)

> Points for best answer

```diff
+Punktid parima vastuse eest
```

#### [`huseyinfiliz-leaderboard.admin.settings.recalculate_points_button`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.settings.recalculate_points_button%22)

> Recalculate All Activity

```diff
+Arvuta kogu tegevus uuesti
```

#### [`huseyinfiliz-leaderboard.admin.settings.recalculate_points_failed`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.settings.recalculate_points_failed%22)

> Recalculation failed. You can try again.

```diff
+Uuesti arvutamine ebaõnnestus. Võid hiljem uuesti proovida.
```

#### [`huseyinfiliz-leaderboard.admin.settings.recalculate_points_retry`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.settings.recalculate_points_retry%22)

> Try Again

```diff
+Proovi uuesti
```

#### [`huseyinfiliz-leaderboard.admin.settings.recalculate_points_success`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.settings.recalculate_points_success%22)

> All activity recalculated successfully.

```diff
+Kõik tegevused on uuesti arvutatud.
```

#### [`huseyinfiliz-leaderboard.admin.settings.recalculate_points_title`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.settings.recalculate_points_title%22)

> Recalculate All Activity

```diff
+Arvuta kogu tegevus uuesti
```

#### [`huseyinfiliz-leaderboard.admin.settings.section_best_answer`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.settings.section_best_answer%22)

> Best Answer

```diff
+Parim vastus
```

#### [`huseyinfiliz-leaderboard.admin.settings.section_likes`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.settings.section_likes%22)

> Likes

```diff
+Meeldimisi
```

#### [`huseyinfiliz-leaderboard.admin.settings.section_reactions`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.settings.section_reactions%22)

> Reactions

```diff
+Reaktsioone
```

#### [`huseyinfiliz-leaderboard.admin.settings.sync_step_best_answer`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.settings.sync_step_best_answer%22)

> Scanning best answers...

```diff
+Parimate vastuste skännimine...
```

#### [`huseyinfiliz-leaderboard.admin.settings.sync_step_discussion_started`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.settings.sync_step_discussion_started%22)

> Scanning discussions...

```diff
+Vestluste skännimine...
```

#### [`huseyinfiliz-leaderboard.admin.settings.sync_step_like_given`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.settings.sync_step_like_given%22)

> Scanning likes given...

```diff
+Antud meeldimiste skännimine...
```

#### [`huseyinfiliz-leaderboard.admin.settings.sync_step_like_received`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.settings.sync_step_like_received%22)

> Scanning likes received...

```diff
+Saadud meeldimiste skännimine...
```

#### [`huseyinfiliz-leaderboard.admin.settings.sync_step_post_created`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.settings.sync_step_post_created%22)

> Scanning posts...

```diff
+Postituste skännimine...
```

#### [`huseyinfiliz-leaderboard.admin.settings.sync_step_reaction_given`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.settings.sync_step_reaction_given%22)

> Scanning reactions given...

```diff
+Antud reaktsioonide skännimine...
```

#### [`huseyinfiliz-leaderboard.admin.settings.sync_step_reaction_received`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.settings.sync_step_reaction_received%22)

> Scanning reactions received...

```diff
+Saadud reageeringute skännimine...
```

#### [`huseyinfiliz-leaderboard.admin.tabs.maintenance`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.tabs.maintenance%22)

> Maintenance

```diff
+Hooldus
```

#### [`huseyinfiliz-leaderboard.admin.tabs.points`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.admin.tabs.points%22)

> Points

```diff
+Punktid
```

#### [`huseyinfiliz-leaderboard.forum.list.load_more`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.forum.list.load_more%22)

> Show More

```diff
+Näita rohkem
```

#### [`huseyinfiliz-leaderboard.forum.list.no_results`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.forum.list.no_results%22)

> No results for this period.

```diff
+Sellest perioodist tulemusi pole.
```

#### [`huseyinfiliz-leaderboard.forum.list.points`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.forum.list.points%22)

> {points} {label}

```diff
+{points} {label}
```

#### [`huseyinfiliz-leaderboard.forum.list.rank`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.forum.list.rank%22)

> Rank

```diff
+Koht
```

#### [`huseyinfiliz-leaderboard.forum.period.all`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.forum.period.all%22)

> All Time

```diff
+Kogu aeg
```

#### [`huseyinfiliz-leaderboard.forum.period.daily`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.forum.period.daily%22)

> Daily

```diff
+Igapäevaselt
```

#### [`huseyinfiliz-leaderboard.forum.period.monthly`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.forum.period.monthly%22)

> Monthly

```diff
+Igakuiselt
```

#### [`huseyinfiliz-leaderboard.forum.period.quarterly`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.forum.period.quarterly%22)

> Quarterly

```diff
+Kord kvartalis
```

#### [`huseyinfiliz-leaderboard.forum.period.weekly`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.forum.period.weekly%22)

> Weekly

```diff
+Iganädalaselt
```

#### [`huseyinfiliz-leaderboard.forum.period.yearly`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.forum.period.yearly%22)

> Yearly

```diff
+Iga-aastaselt
```

#### [`huseyinfiliz-leaderboard.forum.podium.first`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.forum.podium.first%22)

> 1st

```diff
+1.
```

#### [`huseyinfiliz-leaderboard.forum.podium.second`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.forum.podium.second%22)

> 2nd

```diff
+2.
```

#### [`huseyinfiliz-leaderboard.forum.podium.stat_comments`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.forum.podium.stat_comments%22)

> Comments

```diff
+Kommentaarid
```

#### [`huseyinfiliz-leaderboard.forum.podium.stat_discussions`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.forum.podium.stat_discussions%22)

> Discussions

```diff
+Vestlused
```

#### [`huseyinfiliz-leaderboard.forum.podium.third`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-leaderboard/et/?q=context%3A%3D%22huseyinfiliz-leaderboard.forum.podium.third%22)

> 3rd

```diff
+3.
```


### `huseyinfiliz-notificationhub` (missing)

#### [`huseyinfiliz-notificationhub.admin.recipient_kinds.user`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-notificationhub/et/?q=context%3A%3D%22huseyinfiliz-notificationhub.admin.recipient_kinds.user%22)

> =&gt; huseyinfiliz-notificationhub.forum.recipient\_kinds.user

```diff
+=> huseyinfiliz-notificationhub.forum.recipient_kinds.user
```


### `huseyinfiliz-pickem` (missing)

#### [`huseyinfiliz-pickem.admin.permissions.manage`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.admin.permissions.manage%22)

> Manage pick'em system

```diff
+Halda valimis esüsteemi
```

#### [`huseyinfiliz-pickem.forum.picks.your_pick`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.forum.picks.your_pick%22)

> Your Pick

```diff
+Sinu valik
```

#### [`huseyinfiliz-pickem.lib.actions.create`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.actions.create%22)

> Create

```diff
+Loo
```

#### [`huseyinfiliz-pickem.lib.actions.edit`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.actions.edit%22)

> Edit

```diff
+Muuda
```

#### [`huseyinfiliz-pickem.lib.actions.enter_result`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.actions.enter_result%22)

> Enter Result

```diff
+Sisesta tulemus
```

#### [`huseyinfiliz-pickem.lib.buttons.cancel`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.buttons.cancel%22)

> Cancel

```diff
+Loobu
```

#### [`huseyinfiliz-pickem.lib.buttons.create`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.buttons.create%22)

> Create

```diff
+Loo
```

#### [`huseyinfiliz-pickem.lib.buttons.delete`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.buttons.delete%22)

> Delete

```diff
+Kustuta
```

#### [`huseyinfiliz-pickem.lib.buttons.edit`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.buttons.edit%22)

> Edit

```diff
+Muuda
```

#### [`huseyinfiliz-pickem.lib.buttons.load_more`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.buttons.load_more%22)

> Load More

```diff
+Laadi rohkem
```

#### [`huseyinfiliz-pickem.lib.buttons.save`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.buttons.save%22)

> Save

```diff
+Salvesta
```

#### [`huseyinfiliz-pickem.lib.common.away`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.common.away%22)

> Away

```diff
+Eemal
```

#### [`huseyinfiliz-pickem.lib.common.home`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.common.home%22)

> Home

```diff
+Avaleht
```

#### [`huseyinfiliz-pickem.lib.common.pick`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.common.pick%22)

> Pick

```diff
+Vali
```

#### [`huseyinfiliz-pickem.lib.common.points`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.common.points%22)

> Points

```diff
+Punkte
```

#### [`huseyinfiliz-pickem.lib.common.result`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.common.result%22)

> Result

```diff
+Tulemus
```

#### [`huseyinfiliz-pickem.lib.common.score`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.common.score%22)

> Score

```diff
+Skoor
```

#### [`huseyinfiliz-pickem.lib.common.status`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.common.status%22)

> Status

```diff
+Staatus
```

#### [`huseyinfiliz-pickem.lib.common.team`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.common.team%22)

> Team

```diff
+Meeskond
```

#### [`huseyinfiliz-pickem.lib.common.vs`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.common.vs%22)

> vs

```diff
+vs
```

#### [`huseyinfiliz-pickem.lib.common.week`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.common.week%22)

> Week

```diff
+Nädal
```

#### [`huseyinfiliz-pickem.lib.filters.all`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.filters.all%22)

> All

```diff
+Kõik
```

#### [`huseyinfiliz-pickem.lib.filters.newest`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.filters.newest%22)

> Newest First

```diff
+Uuemad eespool
```

#### [`huseyinfiliz-pickem.lib.filters.oldest`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.filters.oldest%22)

> Oldest First

```diff
+Vanemad eespool
```

#### [`huseyinfiliz-pickem.lib.filters.sort`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.filters.sort%22)

> Sort

```diff
+Sorteeri
```

#### [`huseyinfiliz-pickem.lib.form.end_date`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.form.end_date%22)

> End Date

```diff
+Lõpu kuupäev
```

#### [`huseyinfiliz-pickem.lib.form.logo_url`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.form.logo_url%22)

> Logo URL

```diff
+Logo URL
```

#### [`huseyinfiliz-pickem.lib.form.name`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.form.name%22)

> Name

```diff
+Nimi
```

#### [`huseyinfiliz-pickem.lib.form.search_team`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.form.search_team%22)

> Search Team...

```diff
+Otsi meeskonda...
```

#### [`huseyinfiliz-pickem.lib.form.select_season`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.form.select_season%22)

> Select Season

```diff
+Vali hooaeg
```

#### [`huseyinfiliz-pickem.lib.form.select_week`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.form.select_week%22)

> Select Week

```diff
+Vali nädal
```

#### [`huseyinfiliz-pickem.lib.form.start_date`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.form.start_date%22)

> Start Date

```diff
+Alguse kuupäev
```

#### [`huseyinfiliz-pickem.lib.headers.accuracy`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.headers.accuracy%22)

> Accuracy

```diff
+Täpsus
```

#### [`huseyinfiliz-pickem.lib.headers.correct`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.headers.correct%22)

> Correct

```diff
+Korrektne
```

#### [`huseyinfiliz-pickem.lib.headers.logo`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.headers.logo%22)

> Logo

```diff
+Logo
```

#### [`huseyinfiliz-pickem.lib.headers.name`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.headers.name%22)

> Name

```diff
+Nimi
```

#### [`huseyinfiliz-pickem.lib.headers.total`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.headers.total%22)

> Total

```diff
+Kokku
```

#### [`huseyinfiliz-pickem.lib.headers.week_number`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.headers.week_number%22)

> Week Number

```diff
+Nädala number
```

#### [`huseyinfiliz-pickem.lib.messages.invalid_outcome`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.messages.invalid_outcome%22)

> Invalid selection.

```diff
+Vigane valik.
```

#### [`huseyinfiliz-pickem.lib.messages.login_required`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.messages.login_required%22)

> Please login to play.

```diff
+Mängimiseks logi palun sisse.
```

#### [`huseyinfiliz-pickem.lib.messages.same_team`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.messages.same_team%22)

> Teams must be different.

```diff
+Meeskonnad peavad olema erinevad.
```

#### [`huseyinfiliz-pickem.lib.messages.scores_required`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.messages.scores_required%22)

> Enter both scores.

```diff
+Sisesta mõlemad punktisummad.
```

#### [`huseyinfiliz-pickem.lib.nav.leaderboard`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.nav.leaderboard%22)

> Leaderboard

```diff
+Edetabel
```

#### [`huseyinfiliz-pickem.lib.nav.my_picks`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.nav.my_picks%22)

> My Picks

```diff
+Minu valikud
```

#### [`huseyinfiliz-pickem.lib.nav.seasons`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.nav.seasons%22)

> Seasons

```diff
+Hooajad
```

#### [`huseyinfiliz-pickem.lib.nav.settings`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.nav.settings%22)

> Settings

```diff
+Seaded
```

#### [`huseyinfiliz-pickem.lib.nav.teams`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.nav.teams%22)

> Teams

```diff
+Meeskonnad
```

#### [`huseyinfiliz-pickem.lib.nav.weeks`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.nav.weeks%22)

> Weeks

```diff
+Nädalad
```

#### [`huseyinfiliz-pickem.lib.status.closed`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.status.closed%22)

> Closed

```diff
+Suletud
```

#### [`huseyinfiliz-pickem.lib.status.correct`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.status.correct%22)

> Correct

```diff
+Korrektne
```

#### [`huseyinfiliz-pickem.lib.status.finished`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.status.finished%22)

> Finished

```diff
+Lõpetatud
```

#### [`huseyinfiliz-pickem.lib.status.incorrect`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.status.incorrect%22)

> Incorrect

```diff
+Ebakorrektne
```

#### [`huseyinfiliz-pickem.lib.status.pending`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.status.pending%22)

> Pending

```diff
+Ootel
```

#### [`huseyinfiliz-pickem.lib.status.scheduled`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/et/?q=context%3A%3D%22huseyinfiliz-pickem.lib.status.scheduled%22)

> Scheduled

```diff
+Ajastatud
```


### `huseyinfiliz-sticky-title` (missing)

#### [`huseyinfiliz-sticky-title.admin.settings.tag_color_style_label`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-sticky-title/et/?q=context%3A%3D%22huseyinfiliz-sticky-title.admin.settings.tag_color_style_label%22)

> Tag Color Style

```diff
+Sildi värvi stiil
```

#### [`huseyinfiliz-sticky-title.admin.settings.tag_color_style_options.background`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-sticky-title/et/?q=context%3A%3D%22huseyinfiliz-sticky-title.admin.settings.tag_color_style_options.background%22)

> Background Color (Default)

```diff
+Taustavärv (vaikimisi)
```

#### [`huseyinfiliz-sticky-title.admin.settings.tag_color_style_options.border`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-sticky-title/et/?q=context%3A%3D%22huseyinfiliz-sticky-title.admin.settings.tag_color_style_options.border%22)

> Border Color Only

```diff
+Ainult piirjoone värv
```

#### [`huseyinfiliz-sticky-title.admin.settings.tag_color_style_options.text`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-sticky-title/et/?q=context%3A%3D%22huseyinfiliz-sticky-title.admin.settings.tag_color_style_options.text%22)

> Text Color Only

```diff
+Ainult teksti värv
```


### `huseyinfiliz-traderfeedback` (missing)

#### [`huseyinfiliz-traderfeedback.admin.settings.max_length_label`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.admin.settings.max_length_label%22)

> Maximum comment length

```diff
+Maksimaalne kommentaari pikkus
```

#### [`huseyinfiliz-traderfeedback.admin.settings.min_length_label`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.admin.settings.min_length_label%22)

> Minimum comment length

```diff
+Minimaalne kommentaari pikkus
```

#### [`huseyinfiliz-traderfeedback.admin.settings.section_comment`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.admin.settings.section_comment%22)

> Comment Settings

```diff
+Kommentaari seaded
```

#### [`huseyinfiliz-traderfeedback.admin.settings.section_discussion`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.admin.settings.section_discussion%22)

> Discussion Settings

```diff
+Vestluse seaded
```

#### [`huseyinfiliz-traderfeedback.admin.settings.section_general`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.admin.settings.section_general%22)

> General Settings

```diff
+Üldised seaded
```

#### [`huseyinfiliz-traderfeedback.admin.settings.section_requirements`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.admin.settings.section_requirements%22)

> User Requirements

```diff
+Kasutaja nõuded
```

#### [`huseyinfiliz-traderfeedback.admin.settings.submit_button`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.admin.settings.submit_button%22)

> Save Settings

```diff
+Salvesta seaded
```

#### [`huseyinfiliz-traderfeedback.admin.tabs.settings`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.admin.tabs.settings%22)

> Settings

```diff
+Seaded
```

#### [`huseyinfiliz-traderfeedback.api.validation.negative_not_allowed`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.api.validation.negative_not_allowed%22)

> Negative feedback is not allowed.

```diff
+Negatiivne tagasiside pole lubatud.
```

#### [`huseyinfiliz-traderfeedback.forum.badge.format_count_percentage`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.badge.format_count_percentage%22)

> {total} ({score}%)

```diff
+{total} ({score}%)
```

#### [`huseyinfiliz-traderfeedback.forum.badge.format_letters`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.badge.format_letters%22)

> {positive}P / {neutral}N / {negative}N

```diff
+{positive}P / {neutral}N / {negative}N
```

#### [`huseyinfiliz-traderfeedback.forum.badge.format_percentage`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.badge.format_percentage%22)

> {score}%

```diff
+{score}%
```

#### [`huseyinfiliz-traderfeedback.forum.badge.format_symbols`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.badge.format_symbols%22)

> \+{positive} ={neutral} -{negative}

```diff
++{positive} ={neutral} -{negative}
```

#### [`huseyinfiliz-traderfeedback.forum.discussion_actions.continue`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.discussion_actions.continue%22)

> Continue

```diff
+Jätka
```

#### [`huseyinfiliz-traderfeedback.forum.discussion_actions.give_feedback`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.discussion_actions.give_feedback%22)

> Give Feedback

```diff
+Anna tagasisidet
```

#### [`huseyinfiliz-traderfeedback.forum.discussion_actions.search_user_placeholder`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.discussion_actions.search_user_placeholder%22)

> Search users...

```diff
+Otsi kasutajaid...
```

#### [`huseyinfiliz-traderfeedback.forum.discussion_actions.select_user_label`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.discussion_actions.select_user_label%22)

> Select User

```diff
+Vali kasutaja
```

#### [`huseyinfiliz-traderfeedback.forum.feedback_item.delete_button`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.feedback_item.delete_button%22)

> Delete

```diff
+Kustuta
```

#### [`huseyinfiliz-traderfeedback.forum.feedback_item.discussion_deleted`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.feedback_item.discussion_deleted%22)

> Discussion deleted

```diff
+Vestlus on kustutatud
```

#### [`huseyinfiliz-traderfeedback.forum.feedback_item.discussion_link`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.feedback_item.discussion_link%22)

> View Discussion

```diff
+Vaata vestlust
```

#### [`huseyinfiliz-traderfeedback.forum.feedback_item.discussion_locked`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.feedback_item.discussion_locked%22)

> Discussion locked

```diff
+Vestlus on lukustatud
```

#### [`huseyinfiliz-traderfeedback.forum.feedback_item.edit_button`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.feedback_item.edit_button%22)

> Edit

```diff
+Muuda
```

#### [`huseyinfiliz-traderfeedback.forum.feedback_item.unknown_user`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.feedback_item.unknown_user%22)

> Unknown User

```diff
+Tundmatu kasutaja
```

#### [`huseyinfiliz-traderfeedback.forum.feedback_page.filter.all`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.feedback_page.filter.all%22)

> All Feedbacks

```diff
+Kogu tagasiside
```

#### [`huseyinfiliz-traderfeedback.forum.feedback_page.filter.negative`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.feedback_page.filter.negative%22)

> Negative Only

```diff
+Ainult negatiivne
```

#### [`huseyinfiliz-traderfeedback.forum.feedback_page.filter.neutral`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.feedback_page.filter.neutral%22)

> Neutral Only

```diff
+Ainult neutraalne
```

#### [`huseyinfiliz-traderfeedback.forum.feedback_page.filter.positive`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.feedback_page.filter.positive%22)

> Positive Only

```diff
+Ainult positiivne
```

#### [`huseyinfiliz-traderfeedback.forum.feedback_page.give_feedback_button`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.feedback_page.give_feedback_button%22)

> Give Feedback

```diff
+Anna tagasisidet
```

#### [`huseyinfiliz-traderfeedback.forum.feedback_page.give_feedback_button_short`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.feedback_page.give_feedback_button_short%22)

> Give

```diff
+Anna
```

#### [`huseyinfiliz-traderfeedback.forum.feedback_page.stats.negative`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.feedback_page.stats.negative%22)

> Negative

```diff
+Negatiivne
```

#### [`huseyinfiliz-traderfeedback.forum.feedback_page.stats.neutral`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.feedback_page.stats.neutral%22)

> Neutral

```diff
+Neutraalne
```

#### [`huseyinfiliz-traderfeedback.forum.post_actions.give_feedback`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.post_actions.give_feedback%22)

> Give Feedback

```diff
+Anna tagsisidet
```

#### [`huseyinfiliz-traderfeedback.forum.post_actions.give_feedback_short`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.post_actions.give_feedback_short%22)

> Feedback

```diff
+Tagasiside
```

#### [`huseyinfiliz-traderfeedback.forum.report_modal.reason_label`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-traderfeedback/et/?q=context%3A%3D%22huseyinfiliz-traderfeedback.forum.report_modal.reason_label%22)

> Reason

```diff
+Põhjus
```


### `ianm-gravatar` (missing)

#### [`ianm-gravatar.admin.settings.defaults.helptext`](https://weblate.rob006.net/translate/flarum2/ianm-gravatar/et/?q=context%3A%3D%22ianm-gravatar.admin.settings.defaults.helptext%22)

> What happens when an email address has no matching Gravatar image? Gravatar has a number of built in options which you can use as defaults. Most of these work by taking the requested email hash and using it to generate a themed image that is unique to that email address.

```diff
+Mis juhtub, kui e-posti aadressil puudub vastav Gravatari pilt? Gravataril on mitu sisseehitatud valikut, mida saad vaikeväärtusena kasutada. Enamik neist võtab päritud e-posti räsi ja genereerib selle põhjal temaatilise pildi, mis on just sellele e-posti aadressile ainulaadne.
```

#### [`ianm-gravatar.admin.settings.proxy.helptext`](https://weblate.rob006.net/translate/flarum2/ianm-gravatar/et/?q=context%3A%3D%22ianm-gravatar.admin.settings.proxy.helptext%22)

> By default, gravatar URLs are fetched directly from gravatar.com. This enables all gravatar requests to be served directly by the forum itself.

```diff
+Vaikimisi laaditakse Gravatari URL-id otse saidilt gravatar.com. Selle sisselülitamisel teenindab kõiki Gravatari päringuid foorum otse.
```

#### [`ianm-gravatar.admin.settings.rating.helptext`](https://weblate.rob006.net/translate/flarum2/ianm-gravatar/et/?q=context%3A%3D%22ianm-gravatar.admin.settings.rating.helptext%22)

> Gravatar allows users to self-rate their images so that they can indicate if an image is appropriate for a certain audience. By default, only 'G' rated images are displayed unless you indicate that you would like to see higher ratings. You may specify one of the following ratings to request images up to and including that rating.

```diff
+Gravatar lubab kasutajatel oma pilte ise hinnata, et näidata, kas pilt sobib teatud vaatajaskonnale. Vaikimisi kuvatakse ainult hinnanguga „G“ pilte, kui sa ei määra, et soovid näha kõrgema hinnanguga pilte. Saad valida ühe järgmistest hinnangutest, et pärida pilte kuni selle hinnanguni (kaasa arvatud).
```


### `import-ai-webhook-notification` (missing)

#### [`import-ai-webhook-notification.admin.settings.retry_count_help`](https://weblate.rob006.net/translate/flarum2/import-ai-webhook-notification/et/?q=context%3A%3D%22import-ai-webhook-notification.admin.settings.retry_count_help%22)

> Number of retry attempts on failure. Default is 3.

```diff
+Korduskatsete arv ebaõnnestumise korral. Vaikeväärtus on 3.
```

#### [`import-ai-webhook-notification.admin.settings.webhook_token_help`](https://weblate.rob006.net/translate/flarum2/import-ai-webhook-notification/et/?q=context%3A%3D%22import-ai-webhook-notification.admin.settings.webhook_token_help%22)

> Optional Bearer token for Authorization header.

```diff
+Valikuline kandjaluba Authorization-päise jaoks.
```

#### [`import-ai-webhook-notification.admin.settings.webhook_token_label`](https://weblate.rob006.net/translate/flarum2/import-ai-webhook-notification/et/?q=context%3A%3D%22import-ai-webhook-notification.admin.settings.webhook_token_label%22)

> Bearer Token

```diff
+Kandjaluba
```

#### [`import-ai-webhook-notification.admin.settings.webhook_url_help`](https://weblate.rob006.net/translate/flarum2/import-ai-webhook-notification/et/?q=context%3A%3D%22import-ai-webhook-notification.admin.settings.webhook_url_help%22)

> The URL to send notification webhooks to. Leave empty to disable.

```diff
+URL, kuhu saadetakse teavituste veebihaagid. Keelamiseks jäta tühjaks.
```

#### [`import-ai-webhook-notification.admin.settings.webhook_url_label`](https://weblate.rob006.net/translate/flarum2/import-ai-webhook-notification/et/?q=context%3A%3D%22import-ai-webhook-notification.admin.settings.webhook_url_label%22)

> Webhook URL

```diff
+Veebihaagi URL
```

#### [`import-ai-webhook-notification.forum.settings.notify_webhook_label`](https://weblate.rob006.net/translate/flarum2/import-ai-webhook-notification/et/?q=context%3A%3D%22import-ai-webhook-notification.forum.settings.notify_webhook_label%22)

> Webhook

```diff
+Veebihaak
```


### `kbexit-badge-labels` (missing)

#### [`linkrobins-badge-labels.admin.settings.arrangement_centered`](https://weblate.rob006.net/translate/flarum2/kbexit-badge-labels/et/?q=context%3A%3D%22linkrobins-badge-labels.admin.settings.arrangement_centered%22)

> One per row, centered

```diff
+Üks rea kohta, keskel
```

#### [`linkrobins-badge-labels.admin.settings.arrangement_rows`](https://weblate.rob006.net/translate/flarum2/kbexit-badge-labels/et/?q=context%3A%3D%22linkrobins-badge-labels.admin.settings.arrangement_rows%22)

> One per row

```diff
+Üks rea kohta
```

#### [`linkrobins-badge-labels.admin.settings.header_position_after`](https://weblate.rob006.net/translate/flarum2/kbexit-badge-labels/et/?q=context%3A%3D%22linkrobins-badge-labels.admin.settings.header_position_after%22)

> After the time

```diff
+Pärast kellaaega
```

#### [`linkrobins-badge-labels.admin.settings.header_position_before`](https://weblate.rob006.net/translate/flarum2/kbexit-badge-labels/et/?q=context%3A%3D%22linkrobins-badge-labels.admin.settings.header_position_before%22)

> Before the time, next to the username

```diff
+Enne kellaaega, kasutajanime kõrval
```

#### [`linkrobins-badge-labels.admin.settings.layout_below`](https://weblate.rob006.net/translate/flarum2/kbexit-badge-labels/et/?q=context%3A%3D%22linkrobins-badge-labels.admin.settings.layout_below%22)

> Below the avatar

```diff
+Avatari all
```

#### [`linkrobins-badge-labels.admin.settings.layout_beside`](https://weblate.rob006.net/translate/flarum2/kbexit-badge-labels/et/?q=context%3A%3D%22linkrobins-badge-labels.admin.settings.layout_beside%22)

> Beside the username

```diff
+Kasutajanime kõrval
```

#### [`linkrobins-badge-labels.admin.settings.phone_label`](https://weblate.rob006.net/translate/flarum2/kbexit-badge-labels/et/?q=context%3A%3D%22linkrobins-badge-labels.admin.settings.phone_label%22)

> Apply on phones too

```diff
+Rakenda ka telefonides
```

#### [`linkrobins-badge-labels.admin.settings.post_count_placement_below`](https://weblate.rob006.net/translate/flarum2/kbexit-badge-labels/et/?q=context%3A%3D%22linkrobins-badge-labels.admin.settings.post_count_placement_below%22)

> Below the avatar

```diff
+Avatari all
```

#### [`linkrobins-badge-labels.admin.settings.post_count_placement_beside`](https://weblate.rob006.net/translate/flarum2/kbexit-badge-labels/et/?q=context%3A%3D%22linkrobins-badge-labels.admin.settings.post_count_placement_beside%22)

> Beside the username

```diff
+Kasutajanime kõrval
```

#### [`linkrobins-badge-labels.admin.settings.post_count_placement_label`](https://weblate.rob006.net/translate/flarum2/kbexit-badge-labels/et/?q=context%3A%3D%22linkrobins-badge-labels.admin.settings.post_count_placement_label%22)

> Post count placement

```diff
+Postituste arvu asendamine
```

#### [`linkrobins-badge-labels.forum.post_count`](https://weblate.rob006.net/translate/flarum2/kbexit-badge-labels/et/?q=context%3A%3D%22linkrobins-badge-labels.forum.post_count%22)

> {count, plural, one {# post} other {# posts}}

```diff
+{count, plural, one {# postitus} other {# postitust}}
```


### `kbexit-birdseye` (missing)

#### [`linkrobins-birdseye.admin.permissions.view_stats_label`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.admin.permissions.view_stats_label%22)

> View forum analytics

```diff
+Vaata foorumi statistikat
```

#### [`linkrobins-birdseye.admin.settings.collect_label`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.admin.settings.collect_label%22)

> Collect analytics

```diff
+Kogu statistikat
```

#### [`linkrobins-birdseye.email.digest.heading`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.email.digest.heading%22)

> {forum} — week of {start}–{end}

```diff
+{forum} — nädal {start}–{end}
```

#### [`linkrobins-birdseye.email.digest.pageviews_line`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.email.digest.pageviews_line%22)

> Pageviews: {count} ({change})

```diff
+Leheküljevaatamisi: {count} ({change})
```

#### [`linkrobins-birdseye.email.digest.posts_line`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.email.digest.posts_line%22)

> Posts: {count} ({change})

```diff
+Postitusi: {count} ({change})
```

#### [`linkrobins-birdseye.email.digest.subject`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.email.digest.subject%22)

> {forum} last week: {visitors} visitors

```diff
+{forum} eelmine nädal: {visitors} visitors
```

#### [`linkrobins-birdseye.email.digest.visitors_line`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.email.digest.visitors_line%22)

> Visitors: {count} ({change})

```diff
+Külastajaid: {count} ({change})
```

#### [`linkrobins-birdseye.forum.session_menu.analytics_button`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.forum.session_menu.analytics_button%22)

> Analytics

```diff
+Analüüs
```

#### [`linkrobins-birdseye.lib.dashboard.avg_visit`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.avg_visit%22)

> Avg. visit

```diff
+Keskm. külastusi
```

#### [`linkrobins-birdseye.lib.dashboard.col_label`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.col_label%22)

> Label

```diff
+Silt
```

#### [`linkrobins-birdseye.lib.dashboard.col_members`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.col_members%22)

> New members

```diff
+Uusi liikmeid
```

#### [`linkrobins-birdseye.lib.dashboard.col_searches`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.col_searches%22)

> Searches

```diff
+Otsinguid
```

#### [`linkrobins-birdseye.lib.dashboard.col_section`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.col_section%22)

> Section

```diff
+Sektsioon
```

#### [`linkrobins-birdseye.lib.dashboard.col_value`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.col_value%22)

> Value

```diff
+Väärtus
```

#### [`linkrobins-birdseye.lib.dashboard.col_views`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.col_views%22)

> Views

```diff
+Vaatamisi
```

#### [`linkrobins-birdseye.lib.dashboard.col_visitors`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.col_visitors%22)

> Visitors

```diff
+Külastajaid
```

#### [`linkrobins-birdseye.lib.dashboard.countries`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.countries%22)

> Countries

```diff
+Riigid
```

#### [`linkrobins-birdseye.lib.dashboard.devices`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.devices%22)

> Devices

```diff
+Seadmed
```

#### [`linkrobins-birdseye.lib.dashboard.direct`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.direct%22)

> Direct / unknown

```diff
+Otsene/ teadmata
```

#### [`linkrobins-birdseye.lib.dashboard.export`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.export%22)

> Export as CSV

```diff
+Ekspordi CSV-na
```

#### [`linkrobins-birdseye.lib.dashboard.export_all`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.export_all%22)

> Export CSV

```diff
+Ekspordi CSV
```

#### [`linkrobins-birdseye.lib.dashboard.map_collapse`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.map_collapse%22)

> Exit full screen

```diff
+Välju täisekraanilt
```

#### [`linkrobins-birdseye.lib.dashboard.map_expand`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.map_expand%22)

> Full screen

```diff
+Täisekraan
```

#### [`linkrobins-birdseye.lib.dashboard.members_word`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.members_word%22)

> members

```diff
+liiget
```

#### [`linkrobins-birdseye.lib.dashboard.new_members`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.new_members%22)

> New members

```diff
+Uusi liikmeid
```

#### [`linkrobins-birdseye.lib.dashboard.no_data`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.no_data%22)

> No data yet.

```diff
+Andmeid pole veel.
```

#### [`linkrobins-birdseye.lib.dashboard.no_visitors`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.no_visitors%22)

> No visitors

```diff
+Külastajaid pole
```

#### [`linkrobins-birdseye.lib.dashboard.other`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.other%22)

> Other

```diff
+Muu
```

#### [`linkrobins-birdseye.lib.dashboard.pageviews`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.pageviews%22)

> Pageviews

```diff
+Lehevaatamisi
```

#### [`linkrobins-birdseye.lib.dashboard.posts`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.posts%22)

> Posts

```diff
+Postitusi
```

#### [`linkrobins-birdseye.lib.dashboard.range_30d`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.range_30d%22)

> 30 days

```diff
+30 päeva
```

#### [`linkrobins-birdseye.lib.dashboard.range_7d`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.range_7d%22)

> 7 days

```diff
+7 päeva
```

#### [`linkrobins-birdseye.lib.dashboard.searches`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.searches%22)

> Searches

```diff
+Otsingud
```

#### [`linkrobins-birdseye.lib.dashboard.searches_word`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.searches_word%22)

> searches

```diff
+otsingut
```

#### [`linkrobins-birdseye.lib.dashboard.signups`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.signups%22)

> Signups

```diff
+Liitumisi
```

#### [`linkrobins-birdseye.lib.dashboard.sources`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.sources%22)

> Sources

```diff
+Allikad
```

#### [`linkrobins-birdseye.lib.dashboard.title`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.title%22)

> Analytics

```diff
+Analüüs
```

#### [`linkrobins-birdseye.lib.dashboard.today`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.today%22)

> Today so far

```diff
+Täna siiani
```

#### [`linkrobins-birdseye.lib.dashboard.totals`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.totals%22)

> Totals

```diff
+Kokku
```

#### [`linkrobins-birdseye.lib.dashboard.unknown`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.unknown%22)

> Unknown

```diff
+Teadmata
```

#### [`linkrobins-birdseye.lib.dashboard.view_bars`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.view_bars%22)

> Bars

```diff
+Ribad
```

#### [`linkrobins-birdseye.lib.dashboard.view_pie`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.view_pie%22)

> Pie

```diff
+Sektordiagramm
```

#### [`linkrobins-birdseye.lib.dashboard.views_word`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.views_word%22)

> views

```diff
+vaatamist
```

#### [`linkrobins-birdseye.lib.dashboard.visitors`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.visitors%22)

> Visitors

```diff
+Külastajaid
```

#### [`linkrobins-birdseye.lib.dashboard.visitors_per_day`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.visitors_per_day%22)

> Visitors per day

```diff
+Külastajaid päevas
```

#### [`linkrobins-birdseye.lib.dashboard.visitors_word`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.visitors_word%22)

> visitors

```diff
+külastajat
```

#### [`linkrobins-birdseye.lib.dashboard.world`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.world%22)

> World

```diff
+Maailm
```

#### [`linkrobins-birdseye.lib.dashboard.zoom_in`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.zoom_in%22)

> Zoom in

```diff
+Suumi sisse
```

#### [`linkrobins-birdseye.lib.dashboard.zoom_out`](https://weblate.rob006.net/translate/flarum2/kbexit-birdseye/et/?q=context%3A%3D%22linkrobins-birdseye.lib.dashboard.zoom_out%22)

> Zoom out

```diff
+Suumi välja
```


### `kbexit-discussion-banners` (missing)

#### [`linkrobins-discussion-banners.admin.settings.banners_add`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.banners_add%22)

> Add banner

```diff
+Lisa bänner
```

#### [`linkrobins-discussion-banners.admin.settings.banners_empty`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.banners_empty%22)

> No banners yet.

```diff
+Bännereid pole veel.
```

#### [`linkrobins-discussion-banners.admin.settings.banners_label`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.banners_label%22)

> Banners

```diff
+Bännerid
```

#### [`linkrobins-discussion-banners.admin.settings.bottom_heading`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.bottom_heading%22)

> Below the discussion

```diff
+Vestluse all
```

#### [`linkrobins-discussion-banners.admin.settings.bottom_short`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.bottom_short%22)

> Bottom

```diff
+All
```

#### [`linkrobins-discussion-banners.admin.settings.color_label`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.color_label%22)

> Accent color

```diff
+Aktsendi värv
```

#### [`linkrobins-discussion-banners.admin.settings.content_label`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.content_label%22)

> Banner content (HTML)

```diff
+Bänneri sisu (HTML)
```

#### [`linkrobins-discussion-banners.admin.settings.delete`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.delete%22)

> Delete banner

```diff
+Kustuta bänner
```

#### [`linkrobins-discussion-banners.admin.settings.icon_emoji`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.icon_emoji%22)

> Emoji

```diff
+Emoji
```

#### [`linkrobins-discussion-banners.admin.settings.icon_emoji_placeholder`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.icon_emoji_placeholder%22)

> Type or paste

```diff
+Trüki või aseta
```

#### [`linkrobins-discussion-banners.admin.settings.icon_image`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.icon_image%22)

> Uploaded image

```diff
+Üles laetud pildid
```

#### [`linkrobins-discussion-banners.admin.settings.icon_label`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.icon_label%22)

> Icon

```diff
+Ikoon
```

#### [`linkrobins-discussion-banners.admin.settings.icon_none`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.icon_none%22)

> No icon

```diff
+Ikoon ipole
```

#### [`linkrobins-discussion-banners.admin.settings.icon_remove`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.icon_remove%22)

> Remove

```diff
+Eemalda
```

#### [`linkrobins-discussion-banners.admin.settings.icon_replace_image`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.icon_replace_image%22)

> Replace image

```diff
+Asenda pilt
```

#### [`linkrobins-discussion-banners.admin.settings.icon_upload_image`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.icon_upload_image%22)

> Upload image

```diff
+Laadi pilt üles
```

#### [`linkrobins-discussion-banners.admin.settings.label_label`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.label_label%22)

> Small heading

```diff
+Väike pealkiri
```

#### [`linkrobins-discussion-banners.admin.settings.placement_label`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.placement_label%22)

> Where it appears

```diff
+Kus seda näidatakse
```

#### [`linkrobins-discussion-banners.admin.settings.scope_all`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.scope_all%22)

> All discussions

```diff
+Kõik vestlused
```

#### [`linkrobins-discussion-banners.admin.settings.scope_label`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.scope_label%22)

> Which discussions

```diff
+Millised vestlused
```

#### [`linkrobins-discussion-banners.admin.settings.stream_every_label`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.stream_every_label%22)

> Show after every N posts

```diff
+Näidatakse pärast igat N postitust
```

#### [`linkrobins-discussion-banners.admin.settings.stream_heading`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.stream_heading%22)

> Between posts

```diff
+Postituste vahel
```

#### [`linkrobins-discussion-banners.admin.settings.stream_short`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.stream_short%22)

> Between posts

```diff
+Postituste vahel
```

#### [`linkrobins-discussion-banners.admin.settings.summary_all`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.summary_all%22)

> In every discussion

```diff
+Igas vestluses
```

#### [`linkrobins-discussion-banners.admin.settings.summary_discussion_many`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.summary_discussion_many%22)

> {count} discussions

```diff
+{count} vestlust
```

#### [`linkrobins-discussion-banners.admin.settings.summary_discussion_one`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.summary_discussion_one%22)

> 1 discussion

```diff
+1 vestlus
```

#### [`linkrobins-discussion-banners.admin.settings.summary_tag_many`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.summary_tag_many%22)

> {count} tags

```diff
+{count} silti
```

#### [`linkrobins-discussion-banners.admin.settings.summary_tag_one`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.summary_tag_one%22)

> 1 tag

```diff
+1 silt
```

#### [`linkrobins-discussion-banners.admin.settings.target_tags_label`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.target_tags_label%22)

> Tags

```diff
+Sildid
```

#### [`linkrobins-discussion-banners.admin.settings.target_tags_loading`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.target_tags_loading%22)

> Loading tags...

```diff
+Siltide laadimine...
```

#### [`linkrobins-discussion-banners.admin.settings.top_heading`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.top_heading%22)

> Above the discussion

```diff
+Vestluse kohal
```

#### [`linkrobins-discussion-banners.admin.settings.top_short`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.top_short%22)

> Top

```diff
+Üleval
```

#### [`linkrobins-discussion-banners.admin.settings.visibility_everyone`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.visibility_everyone%22)

> Everyone

```diff
+Kõik
```

#### [`linkrobins-discussion-banners.admin.settings.visibility_guests`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.visibility_guests%22)

> Guests only

```diff
+Ainult külalised
```

#### [`linkrobins-discussion-banners.admin.settings.visibility_label`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.visibility_label%22)

> Who sees it

```diff
+Kes seda näevad
```

#### [`linkrobins-discussion-banners.admin.settings.visibility_members`](https://weblate.rob006.net/translate/flarum2/kbexit-discussion-banners/et/?q=context%3A%3D%22linkrobins-discussion-banners.admin.settings.visibility_members%22)

> Logged-in users only

```diff
+Ainult sisseloginud kasutajad
```


### `kbexit-link-gate` (missing)

#### [`linkrobins-link-gate.admin.settings.fallback_label`](https://weblate.rob006.net/translate/flarum2/kbexit-link-gate/et/?q=context%3A%3D%22linkrobins-link-gate.admin.settings.fallback_label%22)

> Plain wording

```diff
+Lihtne sõnastus
```

#### [`linkrobins-link-gate.admin.settings.html_label`](https://weblate.rob006.net/translate/flarum2/kbexit-link-gate/et/?q=context%3A%3D%22linkrobins-link-gate.admin.settings.html_label%22)

> What to show instead

```diff
+Mida selle asemel näidata
```


### `michaelbelgium-ai-autoreply` (missing)

#### [`michaelbelgium-ai-autoreply.admin.settings.api_key_label`](https://weblate.rob006.net/translate/flarum2/michaelbelgium-ai-autoreply/et/?q=context%3A%3D%22michaelbelgium-ai-autoreply.admin.settings.api_key_label%22)

> API Key

```diff
+API võti
```

#### [`michaelbelgium-ai-autoreply.admin.settings.platform_help`](https://weblate.rob006.net/translate/flarum2/michaelbelgium-ai-autoreply/et/?q=context%3A%3D%22michaelbelgium-ai-autoreply.admin.settings.platform_help%22)

> Select the AI platform to use.

```diff
+Vali, mis AI platformi kasutada.
```

#### [`michaelbelgium-ai-autoreply.admin.settings.platform_label`](https://weblate.rob006.net/translate/flarum2/michaelbelgium-ai-autoreply/et/?q=context%3A%3D%22michaelbelgium-ai-autoreply.admin.settings.platform_label%22)

> Platform

```diff
+Platform
```


### `peopleinside-antiflood` (missing)

#### [`peopleinside-antiflood.admin.settings.flood_limit_help`](https://weblate.rob006.net/translate/flarum2/peopleinside-antiflood/et/?q=context%3A%3D%22peopleinside-antiflood.admin.settings.flood_limit_help%22)

> Maximum number of new topics a user can create within the flood interval before being blocked. Default: 3. Note: Flarum already enforces a built-in 10-second cooldown between all posts and topics.

```diff
+Maksimaalne uute vestluste arv, mille kasutaja saab tulvapiirangu intervalli jooksul enne blokeerimist luua. Vaikeväärtus: 3. Märkus: Flarum rakendab juba sisseehitatud 10-sekundilist ooteaega kõigi postituste ja vestluste vahel.
```

#### [`peopleinside-antiflood.admin.settings.flood_limit_message_label`](https://weblate.rob006.net/translate/flarum2/peopleinside-antiflood/et/?q=context%3A%3D%22peopleinside-antiflood.admin.settings.flood_limit_message_label%22)

> Custom message: flood limit reached

```diff
+Kohandatud sõnum: ülepostitamise limiit on täis
```

#### [`peopleinside-antiflood.admin.settings.flood_limit_message_suggestion`](https://weblate.rob006.net/translate/flarum2/peopleinside-antiflood/et/?q=context%3A%3D%22peopleinside-antiflood.admin.settings.flood_limit_message_suggestion%22)

> You are posting too quickly. Please wait {minutes} minutes before posting again.

```diff
+Sa postitad liiga kiiresti. Palun oota {minutes} minutit enne, kui sa uuesti postitad.
```

#### [`peopleinside-antiflood.admin.settings.pending_limit_message_label`](https://weblate.rob006.net/translate/flarum2/peopleinside-antiflood/et/?q=context%3A%3D%22peopleinside-antiflood.admin.settings.pending_limit_message_label%22)

> Custom message: pending limit reached

```diff
+Kohandatud sõnum: ootel olevate postituse limiit on täis
```

#### [`peopleinside-antiflood.admin.settings.pending_limit_message_suggestion`](https://weblate.rob006.net/translate/flarum2/peopleinside-antiflood/et/?q=context%3A%3D%22peopleinside-antiflood.admin.settings.pending_limit_message_suggestion%22)

> You have too many posts or topics pending approval. Please wait until some are reviewed before creating new content.

```diff
+Sul on liiga palju postitusi, mis ootavad heakskiitu. Enne uue sisu loomist palun oota kuni mõni neist on üle vaadatud.
```

#### [`peopleinside-antiflood.admin.settings.post_flood_limit_label`](https://weblate.rob006.net/translate/flarum2/peopleinside-antiflood/et/?q=context%3A%3D%22peopleinside-antiflood.admin.settings.post_flood_limit_label%22)

> Reply flood limit

```diff
+Vastuste tulva limiit
```

#### [`peopleinside-antiflood.admin.settings.reset_button`](https://weblate.rob006.net/translate/flarum2/peopleinside-antiflood/et/?q=context%3A%3D%22peopleinside-antiflood.admin.settings.reset_button%22)

> Reset

```diff
+Nulli
```


### `peopleinside-fla-powcaptcha` (missing)

#### [`peopleinside-powcaptcha.admin.logs.actions.forgot`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.logs.actions.forgot%22)

> Password reset

```diff
+Parooli taastamine
```

#### [`peopleinside-powcaptcha.admin.logs.actions.login`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.logs.actions.login%22)

> Login

```diff
+Sisselogimine
```

#### [`peopleinside-powcaptcha.admin.logs.actions.signup`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.logs.actions.signup%22)

> Registration

```diff
+Liitumine
```

#### [`peopleinside-powcaptcha.admin.logs.actions.token`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.logs.actions.token%22)

> API login

```diff
+API sisselogimine
```

#### [`peopleinside-powcaptcha.admin.logs.clear`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.logs.clear%22)

> Clear log

```diff
+Tühjenda logi
```

#### [`peopleinside-powcaptcha.admin.logs.col_ip`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.logs.col_ip%22)

> IP address

```diff
+IP aadress
```

#### [`peopleinside-powcaptcha.admin.logs.col_reason`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.logs.col_reason%22)

> Reason

```diff
+Põhjus
```

#### [`peopleinside-powcaptcha.admin.logs.col_result`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.logs.col_result%22)

> Result

```diff
+Tulemus
```

#### [`peopleinside-powcaptcha.admin.logs.col_time`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.logs.col_time%22)

> Time

```diff
+Aeg
```

#### [`peopleinside-powcaptcha.admin.logs.counter`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.logs.counter%22)

> {label}: {count} / {keep}

```diff
+{label}: {count} / {keep}
```

#### [`peopleinside-powcaptcha.admin.logs.filter_all`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.logs.filter_all%22)

> All

```diff
+Kõik
```

#### [`peopleinside-powcaptcha.admin.logs.filter_fail`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.logs.filter_fail%22)

> Failed

```diff
+Ebaõnnestus
```

#### [`peopleinside-powcaptcha.admin.logs.filter_ok`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.logs.filter_ok%22)

> Passed

```diff
+Läbitud
```

#### [`peopleinside-powcaptcha.admin.logs.reasons.cache_error`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.logs.reasons.cache_error%22)

> Cache unavailable

```diff
+Vahemälu pole saadaval
```

#### [`peopleinside-powcaptcha.admin.logs.reasons.ok`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.logs.reasons.ok%22)

> Verified

```diff
+Kinnitatud
```

#### [`peopleinside-powcaptcha.admin.logs.reasons.replayed`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.logs.reasons.replayed%22)

> Token already used

```diff
+Kinnituskoodi on juba kasutatatud
```

#### [`peopleinside-powcaptcha.admin.logs.reasons.too_fast`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.logs.reasons.too_fast%22)

> Submitted too quickly

```diff
+Liiga kiiresti saadetud
```

#### [`peopleinside-powcaptcha.admin.logs.refresh`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.logs.refresh%22)

> Refresh

```diff
+Värskenda
```

#### [`peopleinside-powcaptcha.admin.logs.result_fail`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.logs.result_fail%22)

> Failed

```diff
+Ebaõnnestus
```

#### [`peopleinside-powcaptcha.admin.logs.result_ok`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.logs.result_ok%22)

> Passed

```diff
+Läbitud
```

#### [`peopleinside-powcaptcha.admin.logs.title`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.logs.title%22)

> Recent CAPTCHA events

```diff
+Viimased CAPTCHA sündmused
```

#### [`peopleinside-powcaptcha.admin.settings.adaptive_label`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.settings.adaptive_label%22)

> Adaptive difficulty

```diff
+Kohanduv raskus
```

#### [`peopleinside-powcaptcha.admin.settings.behavior_checks_label`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.settings.behavior_checks_label%22)

> Behaviour checks

```diff
+Käitumise kontrollimine
```

#### [`peopleinside-powcaptcha.admin.settings.level_label`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.settings.level_label%22)

> Difficulty level

```diff
+Raskustase
```

#### [`peopleinside-powcaptcha.admin.settings.log_ip_help`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.settings.log_ip_help%22)

> WARNING: an IP address is personal data under the GDPR. By enabling this option you, as data controller, are responsible for having a valid legal basis (e.g. legitimate interest in security), for describing the processing in your privacy policy, for limiting retention and for handling data-subject requests. Non-compliant use may constitute a GDPR violation and lead to penalties. IPs are kept only while the entry is among the most recent events retained (see 'Log entries to keep') and not older than the configured number of days, or until the log is cleared. Disabled by default: if you do not need it, leave it off. This is not legal advice; if in doubt, consult a professional.

```diff
+HOIATUS: IP-aadress on isikuandmete kaitse üldmääruse (GDPR) kohaselt isikuandmed. Selle valiku lubamisega vastutad sina kui vastutav töötleja selle eest, et olemas oleks kehtiv õiguslik alus (nt õigustatud huvi turvalisuse tagamiseks), et andmetöötlus oleks kirjeldatud sinu privaatsuspoliitikas, et andmete säilitamine oleks piiratud ning et andmesubjektide taotlusi menetletaks nõuetekohaselt. Nõuetele mittevastav kasutamine võib kujutada endast GDPR-i rikkumist ja tuua kaasa trahvid. IP-aadresse säilitatakse ainult seni, kuni kirje kuulub viimaste alleshoitavate sündmuste hulka (vt „Säilitatavad logikirjed“) ja ei ole vanem kui määratud päevade arv, või kuni logi tühjendamiseni. Vaikimisi välja lülitatud: kui sa seda ei vaja, jäta see väljalülitatuks. See ei ole õiguslik nõuanne; kahtluse korral pea nõu spetsialistiga.
```

#### [`peopleinside-powcaptcha.admin.settings.privacy_align_center`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.settings.privacy_align_center%22)

> Center

```diff
+Keskel
```

#### [`peopleinside-powcaptcha.admin.settings.privacy_align_label`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.settings.privacy_align_label%22)

> Privacy link alignment

```diff
+Privaatsuslingi joondus
```

#### [`peopleinside-powcaptcha.admin.settings.privacy_align_left`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.settings.privacy_align_left%22)

> Left

```diff
+Vasakul
```

#### [`peopleinside-powcaptcha.admin.settings.privacy_align_right`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.settings.privacy_align_right%22)

> Right

```diff
+Paremal
```

#### [`peopleinside-powcaptcha.admin.settings.privacy_url_label`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.settings.privacy_url_label%22)

> Privacy policy link (optional)

```diff
+Privaatsuspoliitika link (valikuline)
```

#### [`peopleinside-powcaptcha.admin.widget.cell_blocked`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.widget.cell_blocked%22)

> Blocked

```diff
+Blokeeritud
```

#### [`peopleinside-powcaptcha.admin.widget.cell_passed`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.widget.cell_passed%22)

> Passed

```diff
+Läbitud
```

#### [`peopleinside-powcaptcha.admin.widget.load_error`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.widget.load_error%22)

> Could not load the statistics.

```diff
+Statistika laadimine ebaõnnestus.
```

#### [`peopleinside-powcaptcha.admin.widget.open_logs`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.widget.open_logs%22)

> Open the log

```diff
+Ava logi
```

#### [`peopleinside-powcaptcha.admin.widget.refresh`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.widget.refresh%22)

> Refresh

```diff
+Värskenda
```

#### [`peopleinside-powcaptcha.admin.widget.title`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.widget.title%22)

> PoW CAPTCHA

```diff
+PoW CAPTCHA
```

#### [`peopleinside-powcaptcha.admin.widget.today`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.widget.today%22)

> Today

```diff
+Täna
```

#### [`peopleinside-powcaptcha.admin.widget.week`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.admin.widget.week%22)

> Last 7 days

```diff
+Viimsed 7 päeva
```

#### [`peopleinside-powcaptcha.forum.error`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.forum.error%22)

> Security check failed. Please try again.

```diff
+Turvakontroll ebaõnnestus. Palun proovi uuesti.
```

#### [`peopleinside-powcaptcha.forum.privacy.policy`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.forum.privacy.policy%22)

> Read the privacy policy

```diff
+Loe privaatsuspoliitikat
```

#### [`peopleinside-powcaptcha.forum.privacy.toggle`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.forum.privacy.toggle%22)

> Privacy

```diff
+Privaatsus
```

#### [`peopleinside-powcaptcha.forum.rate_limited`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.forum.rate_limited%22)

> Too many attempts. Please try again in {seconds} seconds.

```diff
+Liiga palju katseid. Proovi uuesti {seconds} sekundi pärast.
```

#### [`peopleinside-powcaptcha.forum.retry`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.forum.retry%22)

> Retry

```diff
+Proovi uuesti
```

#### [`peopleinside-powcaptcha.forum.verified`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.forum.verified%22)

> Security check passed

```diff
+Turvakontroll on läbitud
```

#### [`peopleinside-powcaptcha.validation.pow_captcha`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.validation.pow_captcha%22)

> The security check could not be verified. Please try again.

```diff
+Turvakontrolli kinnitamine ebaõnnestus. Palun proovi uuesti.
```

#### [`peopleinside-powcaptcha.validation.rate_limited`](https://weblate.rob006.net/translate/flarum2/peopleinside-fla-powcaptcha/et/?q=context%3A%3D%22peopleinside-powcaptcha.validation.rate_limited%22)

> Too many attempts from your network. Please try again later.

```diff
+Liiga palju katseid sinu võrgust. Palun proovi uuesti.
```


### `pianotell-flamoji` (missing)

#### [`pianotell-flamoji.admin.custom_emojis_section.edit_emoji.category_label`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.custom_emojis_section.edit_emoji.category_label%22)

> Category

```diff
+Kategooria
```

#### [`pianotell-flamoji.admin.custom_emojis_section.edit_emoji.category_placeholder`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.custom_emojis_section.edit_emoji.category_placeholder%22)

> e.g. Memes

```diff
+nt. Meemid
```

#### [`pianotell-flamoji.admin.custom_emojis_section.edit_emoji.delete_emoji_button`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.custom_emojis_section.edit_emoji.delete_emoji_button%22)

> Delete emoji

```diff
+Kustuta emoji
```

#### [`pianotell-flamoji.admin.custom_emojis_section.edit_emoji.emoji_title_label`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.custom_emojis_section.edit_emoji.emoji_title_label%22)

> Emoji Title

```diff
+Emoji nimi
```

#### [`pianotell-flamoji.admin.custom_emojis_section.edit_emoji.modal_title`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.custom_emojis_section.edit_emoji.modal_title%22)

> Add Emoji

```diff
+Lisa Emoji
```

#### [`pianotell-flamoji.admin.custom_emojis_section.edit_emoji.saved_message`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.custom_emojis_section.edit_emoji.saved_message%22)

> =&gt; core.admin.settings.saved\_message

```diff
+=> core.admin.settings.saved_message
```

#### [`pianotell-flamoji.admin.custom_emojis_section.edit_emoji.submit_button`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.custom_emojis_section.edit_emoji.submit_button%22)

> =&gt; core.ref.save\_changes

```diff
+=> core.ref.save_changes
```

#### [`pianotell-flamoji.admin.custom_emojis_section.edit_emoji.text_to_replace_label`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.custom_emojis_section.edit_emoji.text_to_replace_label%22)

> Shortcode

```diff
+Lühikood
```

#### [`pianotell-flamoji.admin.custom_emojis_section.emoji_list.load_more_button`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.custom_emojis_section.emoji_list.load_more_button%22)

> =&gt; core.forum.post\_stream.load\_more\_button

```diff
+=> core.forum.post_stream.load_more_button
```

#### [`pianotell-flamoji.admin.custom_emojis_section.emoji_list.rename_cancel_button`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.custom_emojis_section.emoji_list.rename_cancel_button%22)

> Cancel

```diff
+Loobu
```

#### [`pianotell-flamoji.admin.custom_emojis_section.emoji_list.rename_save_button`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.custom_emojis_section.emoji_list.rename_save_button%22)

> Save

```diff
+Salvesta
```

#### [`pianotell-flamoji.admin.custom_emojis_section.emoji_list.uncategorized`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.custom_emojis_section.emoji_list.uncategorized%22)

> Uncategorized

```diff
+Liigitamata
```

#### [`pianotell-flamoji.admin.custom_emojis_section.export_json_button`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.custom_emojis_section.export_json_button%22)

> Export JSON

```diff
+Ekspordi JSON
```

#### [`pianotell-flamoji.admin.custom_emojis_section.heading_title`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.custom_emojis_section.heading_title%22)

> Custom Emojis

```diff
+Kohandatud emotikonid
```

#### [`pianotell-flamoji.admin.custom_emojis_section.import_json_button`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.custom_emojis_section.import_json_button%22)

> Import JSON

```diff
+Impordi JSON
```

#### [`pianotell-flamoji.admin.custom_emojis_section.upload_json_button`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.custom_emojis_section.upload_json_button%22)

> Upload JSON

```diff
+Laadi üles JSON
```

#### [`pianotell-flamoji.admin.settings.auto_hide_label`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.settings.auto_hide_label%22)

> Auto hide

```diff
+Peida automaatselt
```

#### [`pianotell-flamoji.admin.settings.category_settings_heading`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.settings.category_settings_heading%22)

> Category Settings

```diff
+Kategooria seaded
```

#### [`pianotell-flamoji.admin.settings.emoji_categories.activity`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.settings.emoji_categories.activity%22)

> =&gt; pianotell-flamoji.ref.emoji\_categories.activity

```diff
+=> pianotell-flamoji.ref.emoji_categories.activity
```

#### [`pianotell-flamoji.admin.settings.emoji_categories.flags`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.settings.emoji_categories.flags%22)

> =&gt; pianotell-flamoji.ref.emoji\_categories.flags

```diff
+=> pianotell-flamoji.ref.emoji_categories.flags
```

#### [`pianotell-flamoji.admin.settings.emoji_categories.foods`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.settings.emoji_categories.foods%22)

> =&gt; pianotell-flamoji.ref.emoji\_categories.foods

```diff
+=> pianotell-flamoji.ref.emoji_categories.foods
```

#### [`pianotell-flamoji.admin.settings.emoji_categories.nature`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.settings.emoji_categories.nature%22)

> =&gt; pianotell-flamoji.ref.emoji\_categories.nature

```diff
+=> pianotell-flamoji.ref.emoji_categories.nature
```

#### [`pianotell-flamoji.admin.settings.emoji_categories.objects`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.settings.emoji_categories.objects%22)

> =&gt; pianotell-flamoji.ref.emoji\_categories.objects

```diff
+=> pianotell-flamoji.ref.emoji_categories.objects
```

#### [`pianotell-flamoji.admin.settings.emoji_categories.people`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.settings.emoji_categories.people%22)

> =&gt; pianotell-flamoji.ref.emoji\_categories.people

```diff
+=> pianotell-flamoji.ref.emoji_categories.people
```

#### [`pianotell-flamoji.admin.settings.emoji_categories.places`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.settings.emoji_categories.places%22)

> =&gt; pianotell-flamoji.ref.emoji\_categories.places

```diff
+=> pianotell-flamoji.ref.emoji_categories.places
```

#### [`pianotell-flamoji.admin.settings.emoji_categories.symbols`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.settings.emoji_categories.symbols%22)

> =&gt; pianotell-flamoji.ref.emoji\_categories.symbols

```diff
+=> pianotell-flamoji.ref.emoji_categories.symbols
```

#### [`pianotell-flamoji.admin.settings.emoji_settings_heading`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.settings.emoji_settings_heading%22)

> Emoji Settings

```diff
+Emoji seaded
```

#### [`pianotell-flamoji.admin.settings.general_ui_settings_heading`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.settings.general_ui_settings_heading%22)

> General UI Settings

```diff
+Üldised kasutajaliidese seaded
```

#### [`pianotell-flamoji.admin.settings.picker_set_auto`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.settings.picker_set_auto%22)

> Auto

```diff
+Automaatne
```

#### [`pianotell-flamoji.admin.settings.picker_set_twemoji`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.settings.picker_set_twemoji%22)

> Twemoji

```diff
+Twemoji
```

#### [`pianotell-flamoji.admin.settings.show_preview_label`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.settings.show_preview_label%22)

> Show preview section

```diff
+Näita eelvaate osa
```

#### [`pianotell-flamoji.admin.settings.specify_categories_label`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.admin.settings.specify_categories_label%22)

> Specify categories

```diff
+Määra kategooriad
```

#### [`pianotell-flamoji.forum.composer.emoji_tooltip`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.forum.composer.emoji_tooltip%22)

> Insert emoji

```diff
+Sisesta emoji
```

#### [`pianotell-flamoji.forum.composer.picker_load_retry`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.forum.composer.picker_load_retry%22)

> Retry

```diff
+Proovi uuesti
```

#### [`pianotell-flamoji.forum.composer.picker_loading`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.forum.composer.picker_loading%22)

> Loading emojis…

```diff
+Emojide laadimine…
```

#### [`pianotell-flamoji.forum.emoji-mart.add_custom`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.forum.emoji-mart.add_custom%22)

> Add custom emoji

```diff
+Lisa kohandatud emoji
```

#### [`pianotell-flamoji.forum.emoji-mart.categories.activity`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.forum.emoji-mart.categories.activity%22)

> =&gt; pianotell-flamoji.ref.emoji\_categories.activity

```diff
+=> pianotell-flamoji.ref.emoji_categories.activity
```

#### [`pianotell-flamoji.forum.emoji-mart.categories.custom`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.forum.emoji-mart.categories.custom%22)

> =&gt; pianotell-flamoji.ref.emoji\_categories.custom

```diff
+=> pianotell-flamoji.ref.emoji_categories.custom
```

#### [`pianotell-flamoji.forum.emoji-mart.categories.flags`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.forum.emoji-mart.categories.flags%22)

> =&gt; pianotell-flamoji.ref.emoji\_categories.flags

```diff
+=> pianotell-flamoji.ref.emoji_categories.flags
```

#### [`pianotell-flamoji.forum.emoji-mart.categories.foods`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.forum.emoji-mart.categories.foods%22)

> =&gt; pianotell-flamoji.ref.emoji\_categories.foods

```diff
+=> pianotell-flamoji.ref.emoji_categories.foods
```

#### [`pianotell-flamoji.forum.emoji-mart.categories.frequent`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.forum.emoji-mart.categories.frequent%22)

> =&gt; pianotell-flamoji.ref.emoji\_categories.frequent

```diff
+=> pianotell-flamoji.ref.emoji_categories.frequent
```

#### [`pianotell-flamoji.forum.emoji-mart.categories.nature`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.forum.emoji-mart.categories.nature%22)

> =&gt; pianotell-flamoji.ref.emoji\_categories.nature

```diff
+=> pianotell-flamoji.ref.emoji_categories.nature
```

#### [`pianotell-flamoji.forum.emoji-mart.categories.objects`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.forum.emoji-mart.categories.objects%22)

> =&gt; pianotell-flamoji.ref.emoji\_categories.objects

```diff
+=> pianotell-flamoji.ref.emoji_categories.objects
```

#### [`pianotell-flamoji.forum.emoji-mart.categories.people`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.forum.emoji-mart.categories.people%22)

> =&gt; pianotell-flamoji.ref.emoji\_categories.people

```diff
+=> pianotell-flamoji.ref.emoji_categories.people
```

#### [`pianotell-flamoji.forum.emoji-mart.categories.places`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.forum.emoji-mart.categories.places%22)

> =&gt; pianotell-flamoji.ref.emoji\_categories.places

```diff
+=> pianotell-flamoji.ref.emoji_categories.places
```

#### [`pianotell-flamoji.forum.emoji-mart.categories.symbols`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.forum.emoji-mart.categories.symbols%22)

> =&gt; pianotell-flamoji.ref.emoji\_categories.symbols

```diff
+=> pianotell-flamoji.ref.emoji_categories.symbols
```

#### [`pianotell-flamoji.forum.emoji-mart.category_search`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.forum.emoji-mart.category_search%22)

> Search Results

```diff
+Otsingutulemused
```

#### [`pianotell-flamoji.forum.emoji-mart.no_emojis_found_title`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.forum.emoji-mart.no_emojis_found_title%22)

> Oh no!

```diff
+Ei ei!
```

#### [`pianotell-flamoji.forum.emoji-mart.pick`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.forum.emoji-mart.pick%22)

> Pick an emoji

```diff
+Vali emoji
```

#### [`pianotell-flamoji.forum.emoji-mart.search_placeholder`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.forum.emoji-mart.search_placeholder%22)

> Search

```diff
+Otsi
```

#### [`pianotell-flamoji.forum.emoji-mart.skin_tone_dark`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.forum.emoji-mart.skin_tone_dark%22)

> Dark

```diff
+Tume
```

#### [`pianotell-flamoji.forum.emoji-mart.skin_tone_default`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.forum.emoji-mart.skin_tone_default%22)

> Default

```diff
+Vaikimisi
```

#### [`pianotell-flamoji.forum.emoji-mart.skin_tone_light`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.forum.emoji-mart.skin_tone_light%22)

> Light

```diff
+Hele
```

#### [`pianotell-flamoji.ref.emoji_categories.activity`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.ref.emoji_categories.activity%22)

> Activities

```diff
+Tegevused
```

#### [`pianotell-flamoji.ref.emoji_categories.custom`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.ref.emoji_categories.custom%22)

> Custom

```diff
+Kohandatud
```

#### [`pianotell-flamoji.ref.emoji_categories.flags`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.ref.emoji_categories.flags%22)

> Flags

```diff
+Lipud
```

#### [`pianotell-flamoji.ref.emoji_categories.foods`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.ref.emoji_categories.foods%22)

> Food &amp; Drink

```diff
+Toit ja jook
```

#### [`pianotell-flamoji.ref.emoji_categories.frequent`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.ref.emoji_categories.frequent%22)

> Frequently Used

```diff
+Sageli kasutatud
```

#### [`pianotell-flamoji.ref.emoji_categories.nature`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.ref.emoji_categories.nature%22)

> Animals &amp; Nature

```diff
+Loomad ja loodus
```

#### [`pianotell-flamoji.ref.emoji_categories.objects`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.ref.emoji_categories.objects%22)

> Objects

```diff
+Objektid
```

#### [`pianotell-flamoji.ref.emoji_categories.people`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.ref.emoji_categories.people%22)

> Smileys &amp; People

```diff
+Emotsioonid ja inimesed
```

#### [`pianotell-flamoji.ref.emoji_categories.places`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.ref.emoji_categories.places%22)

> Travel &amp; Places

```diff
+Reisimine ja kohad
```

#### [`pianotell-flamoji.ref.emoji_categories.symbols`](https://weblate.rob006.net/translate/flarum2/pianotell-flamoji/et/?q=context%3A%3D%22pianotell-flamoji.ref.emoji_categories.symbols%22)

> Symbols

```diff
+Sümbolid
```


### `prm-forum-activity` (missing)

#### [`prm-forum-activity.admin.permissions.feature_label`](https://weblate.rob006.net/translate/flarum2/prm-forum-activity/et/?q=context%3A%3D%22prm-forum-activity.admin.permissions.feature_label%22)

> Feature discussions

```diff
+Tõsta vestlus esile
```

#### [`prm-forum-activity.admin.settings.default_tab_label`](https://weblate.rob006.net/translate/flarum2/prm-forum-activity/et/?q=context%3A%3D%22prm-forum-activity.admin.settings.default_tab_label%22)

> Default activity tab

```diff
+Vaikimisi tegevuste kaart
```

#### [`prm-forum-activity.admin.settings.default_tab_newest`](https://weblate.rob006.net/translate/flarum2/prm-forum-activity/et/?q=context%3A%3D%22prm-forum-activity.admin.settings.default_tab_newest%22)

> New topics

```diff
+Uued teemad
```


### `prm-messages` (missing)

#### [`prm-messages.admin.settings.public_chat_help`](https://weblate.rob006.net/translate/flarum2/prm-messages/et/?q=context%3A%3D%22prm-messages.admin.settings.public_chat_help%22)

> When enabled, members can talk in a shared chat room. When off, the page and menu are hidden.

```diff
+Kui see on sisse lülitatud, siis saavad kasutajad vestelda jadatud kiirvestluses. Kui see on välja lülitatud, siis lehekülg ja menüü on peidetud.
```

#### [`prm-messages.forum.chat.disabled`](https://weblate.rob006.net/translate/flarum2/prm-messages/et/?q=context%3A%3D%22prm-messages.forum.chat.disabled%22)

> Public chat is turned off.

```diff
+Avalik kiirvestlus on välja lülitatud.
```

#### [`prm-messages.forum.chat.login`](https://weblate.rob006.net/translate/flarum2/prm-messages/et/?q=context%3A%3D%22prm-messages.forum.chat.login%22)

> Log in to write in chat.

```diff
+Logi sisse, et kirjutada kiirvestlusesse.
```


### `prm-moderation` (missing)

#### [`prm-moderation.admin.permissions.ticket_label`](https://weblate.rob006.net/translate/flarum2/prm-moderation/et/?q=context%3A%3D%22prm-moderation.admin.permissions.ticket_label%22)

> Open support tickets

```diff
+Ava kasutajatoe pöördumised
```


### `prm-rank-banner` (missing)

#### [`prm-rank-banner.admin.color_label`](https://weblate.rob006.net/translate/flarum2/prm-rank-banner/et/?q=context%3A%3D%22prm-rank-banner.admin.color_label%22)

> Color

```diff
+Värv
```

#### [`prm-rank-banner.admin.guest_note`](https://weblate.rob006.net/translate/flarum2/prm-rank-banner/et/?q=context%3A%3D%22prm-rank-banner.admin.guest_note%22)

> The Guest group is never shown as a banner.

```diff
+Külaliste gruppi ei näidata kunagi bännerina.
```

#### [`prm-rank-banner.admin.help`](https://weblate.rob006.net/translate/flarum2/prm-rank-banner/et/?q=context%3A%3D%22prm-rank-banner.admin.help%22)

> Manage each group’s rank banner here. The default style uses icon + color + name, or upload a custom horizontal image like XenForo.

```diff
+Halda iga grupi tiitli bännerit. Vaikimisi stiil kasutab ikooni + värvi + nimi või üleslaetud kohandatud horisontaalset pilti nagu XenForo.
```

#### [`prm-rank-banner.admin.icon_help`](https://weblate.rob006.net/translate/flarum2/prm-rank-banner/et/?q=context%3A%3D%22prm-rank-banner.admin.icon_help%22)

> Font Awesome class, e.g. fas fa-star

```diff
+Font Awesome klass, nt. fas fa-star
```

#### [`prm-rank-banner.admin.icon_label`](https://weblate.rob006.net/translate/flarum2/prm-rank-banner/et/?q=context%3A%3D%22prm-rank-banner.admin.icon_label%22)

> Icon

```diff
+Ikoon
```

#### [`prm-rank-banner.admin.image_help`](https://weblate.rob006.net/translate/flarum2/prm-rank-banner/et/?q=context%3A%3D%22prm-rank-banner.admin.image_help%22)

> PNG, JPG, GIF or WEBP. Max 1 MB. Transparent PNG recommended.

```diff
+PNG, JPG, GIF või WEBP. Maks. 1 MB. Soovitatud on läbipaistev PNG.
```

#### [`prm-rank-banner.admin.image_label`](https://weblate.rob006.net/translate/flarum2/prm-rank-banner/et/?q=context%3A%3D%22prm-rank-banner.admin.image_label%22)

> Horizontal banner image

```diff
+Horisontaalne bänneri pilt
```

#### [`prm-rank-banner.admin.label_help`](https://weblate.rob006.net/translate/flarum2/prm-rank-banner/et/?q=context%3A%3D%22prm-rank-banner.admin.label_help%22)

> Leave empty to use the rank name.

```diff
+Jäta tühjaks, et kasutada tiitli nime.
```

#### [`prm-rank-banner.admin.label_label`](https://weblate.rob006.net/translate/flarum2/prm-rank-banner/et/?q=context%3A%3D%22prm-rank-banner.admin.label_label%22)

> Banner text

```diff
+Bänneri tekst
```

#### [`prm-rank-banner.admin.name_label`](https://weblate.rob006.net/translate/flarum2/prm-rank-banner/et/?q=context%3A%3D%22prm-rank-banner.admin.name_label%22)

> Rank name

```diff
+Tiitli nimi
```

#### [`prm-rank-banner.admin.preview_label`](https://weblate.rob006.net/translate/flarum2/prm-rank-banner/et/?q=context%3A%3D%22prm-rank-banner.admin.preview_label%22)

> Preview

```diff
+Eelvaade
```

#### [`prm-rank-banner.admin.remove_image_button`](https://weblate.rob006.net/translate/flarum2/prm-rank-banner/et/?q=context%3A%3D%22prm-rank-banner.admin.remove_image_button%22)

> Remove image

```diff
+Eemalda pilt
```

#### [`prm-rank-banner.admin.save_button`](https://weblate.rob006.net/translate/flarum2/prm-rank-banner/et/?q=context%3A%3D%22prm-rank-banner.admin.save_button%22)

> Save

```diff
+Salvesta
```

#### [`prm-rank-banner.admin.saved`](https://weblate.rob006.net/translate/flarum2/prm-rank-banner/et/?q=context%3A%3D%22prm-rank-banner.admin.saved%22)

> Saved

```diff
+Salvestatud
```

#### [`prm-rank-banner.admin.show_label`](https://weblate.rob006.net/translate/flarum2/prm-rank-banner/et/?q=context%3A%3D%22prm-rank-banner.admin.show_label%22)

> Show on forum

```diff
+Näita foorumis
```

#### [`prm-rank-banner.admin.style_default`](https://weblate.rob006.net/translate/flarum2/prm-rank-banner/et/?q=context%3A%3D%22prm-rank-banner.admin.style_default%22)

> Default (icon + text)

```diff
+Vaikeväärtus (ikoon + tekst)
```

#### [`prm-rank-banner.admin.style_image`](https://weblate.rob006.net/translate/flarum2/prm-rank-banner/et/?q=context%3A%3D%22prm-rank-banner.admin.style_image%22)

> Custom image

```diff
+Kohandatud pilt
```

#### [`prm-rank-banner.admin.style_label`](https://weblate.rob006.net/translate/flarum2/prm-rank-banner/et/?q=context%3A%3D%22prm-rank-banner.admin.style_label%22)

> Banner style

```diff
+Bänneri stiil
```

#### [`prm-rank-banner.admin.title`](https://weblate.rob006.net/translate/flarum2/prm-rank-banner/et/?q=context%3A%3D%22prm-rank-banner.admin.title%22)

> Ranks

```diff
+Tiitlid
```

#### [`prm-rank-banner.admin.upload_button`](https://weblate.rob006.net/translate/flarum2/prm-rank-banner/et/?q=context%3A%3D%22prm-rank-banner.admin.upload_button%22)

> Upload image

```diff
+Laadi pilt üles
```

#### [`prm-rank-banner.forum.rank_banner_label`](https://weblate.rob006.net/translate/flarum2/prm-rank-banner/et/?q=context%3A%3D%22prm-rank-banner.forum.rank_banner_label%22)

> {name} rank

```diff
+{name} tiitel
```


### `prm-trade-feedback` (missing)

#### [`prm-trade-feedback.admin.permissions.give_label`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.admin.permissions.give_label%22)

> Leave trade feedback

```diff
+Kauplemise tagasiside jätmine
```

#### [`prm-trade-feedback.admin.permissions.moderate_label`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.admin.permissions.moderate_label%22)

> Moderate trade feedback

```diff
+Kauplemise tagasiside modereerimine
```

#### [`prm-trade-feedback.admin.settings.notice_help`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.admin.settings.notice_help%22)

> Shown under the leave-feedback form.

```diff
+Näita tagasiside jätmise vormi all.
```

#### [`prm-trade-feedback.admin.settings.notice_label`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.admin.settings.notice_label%22)

> Form notice

```diff
+Vormi märkus
```

#### [`prm-trade-feedback.forum.actions.confirm_delete`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.actions.confirm_delete%22)

> Delete this trade feedback?

```diff
+Kas kustutada see kauplemise tagasiside?
```

#### [`prm-trade-feedback.forum.actions.delete`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.actions.delete%22)

> Delete

```diff
+Kustuta
```

#### [`prm-trade-feedback.forum.actions.edit`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.actions.edit%22)

> Edit

```diff
+Muuda
```

#### [`prm-trade-feedback.forum.filters.all`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.filters.all%22)

> All

```diff
+Kõik
```

#### [`prm-trade-feedback.forum.filters.given`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.filters.given%22)

> Given

```diff
+Antud
```

#### [`prm-trade-feedback.forum.filters.negative`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.filters.negative%22)

> Negative

```diff
+Negatiivne
```

#### [`prm-trade-feedback.forum.filters.neutral`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.filters.neutral%22)

> Neutral

```diff
+Neutraalne
```

#### [`prm-trade-feedback.forum.filters.positive`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.filters.positive%22)

> Positive

```diff
+Positiivne
```

#### [`prm-trade-feedback.forum.filters.received`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.filters.received%22)

> Received

```diff
+Saadud
```

#### [`prm-trade-feedback.forum.form.cancel`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.form.cancel%22)

> Cancel

```diff
+Loobu
```

#### [`prm-trade-feedback.forum.form.comment`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.form.comment%22)

> Comment

```diff
+Kommentaar
```

#### [`prm-trade-feedback.forum.form.rating`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.form.rating%22)

> Overall experience

```diff
+Üleüldine kogemus
```

#### [`prm-trade-feedback.forum.form.rating_negative`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.form.rating_negative%22)

> Negative (-1)

```diff
+Negatiivne (-1)
```

#### [`prm-trade-feedback.forum.form.rating_neutral`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.form.rating_neutral%22)

> Neutral (0)

```diff
+Neutraalne (0)
```

#### [`prm-trade-feedback.forum.form.rating_positive`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.form.rating_positive%22)

> Positive (+1)

```diff
+Positiivne (+1)
```

#### [`prm-trade-feedback.forum.form.role`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.form.role%22)

> You are

```diff
+Oled
```

#### [`prm-trade-feedback.forum.form.role_buyer`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.form.role_buyer%22)

> Buyer

```diff
+Ostja
```

#### [`prm-trade-feedback.forum.form.role_placeholder`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.form.role_placeholder%22)

> (Select)

```diff
+(Vali)
```

#### [`prm-trade-feedback.forum.form.role_seller`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.form.role_seller%22)

> Seller

```diff
+Müüja
```

#### [`prm-trade-feedback.forum.form.role_trade`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.form.role_trade%22)

> Trade

```diff
+Vahetus
```

#### [`prm-trade-feedback.forum.form.short_comment`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.form.short_comment%22)

> Short comment

```diff
+Lühike kommentaar
```

#### [`prm-trade-feedback.forum.form.short_help`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.form.short_help%22)

> Note: 80 characters max. Do not use HTML.

```diff
+Märkus: maks. 80 märki. Ära kasuta HTML-i.
```

#### [`prm-trade-feedback.forum.form.submit`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.form.submit%22)

> Submit

```diff
+Saada
```

#### [`prm-trade-feedback.forum.form.thread_help`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.form.thread_help%22)

> Example: http://localhost:8088/d/1

```diff
+Näiteks: http://localhost:8088/d/1
```

#### [`prm-trade-feedback.forum.form.thread_url`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.form.thread_url%22)

> Thread URL

```diff
+Vestluse URL
```

#### [`prm-trade-feedback.forum.leave_button`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.leave_button%22)

> Leave feedback

```diff
+Jäta tagasiside
```

#### [`prm-trade-feedback.forum.leave_title`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.leave_title%22)

> Leave feedback for {username}

```diff
+Jäta tagasiside kasutajale {username}
```

#### [`prm-trade-feedback.forum.nav`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.nav%22)

> Trade

```diff
+Kauplemine
```

#### [`prm-trade-feedback.forum.notifications.notify_received_label`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.notifications.notify_received_label%22)

> Someone leaves me trade feedback

```diff
+Keegi jätab mulle kauplemise tagasiside
```

#### [`prm-trade-feedback.forum.notifications.received`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.notifications.received%22)

> {username} left you trade feedback

```diff
+{username} jättis sulle kauplemise tagasiside
```

#### [`prm-trade-feedback.forum.stats.given_negative`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.stats.given_negative%22)

> Negative feedback given

```diff
+Anti negatiivne tagasiside
```

#### [`prm-trade-feedback.forum.stats.given_neutral`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.stats.given_neutral%22)

> Neutral feedback given

```diff
+Anti neutraalne tagasiside
```

#### [`prm-trade-feedback.forum.stats.given_positive`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.stats.given_positive%22)

> Positive feedback given

```diff
+Anti positiivne tagasiside
```

#### [`prm-trade-feedback.forum.stats.last_1y`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.stats.last_1y%22)

> Last 1 year

```diff
+Viimane aasta
```

#### [`prm-trade-feedback.forum.stats.last_30d`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.stats.last_30d%22)

> Last 30 days

```diff
+Viimased 30 päeva
```

#### [`prm-trade-feedback.forum.stats.last_6m`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.stats.last_6m%22)

> Last 6 months

```diff
+Viimased 6 kuud
```

#### [`prm-trade-feedback.forum.stats.negative`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.stats.negative%22)

> Negative

```diff
+Negatiivne
```

#### [`prm-trade-feedback.forum.stats.neutral`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.stats.neutral%22)

> Neutral

```diff
+Neutraalne
```

#### [`prm-trade-feedback.forum.stats.percent`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.stats.percent%22)

> Trade percentage

```diff
+Kauplemise protsent
```

#### [`prm-trade-feedback.forum.stats.positive`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.stats.positive%22)

> Positive

```diff
+Positiivne
```

#### [`prm-trade-feedback.forum.stats.total_positive`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.stats.total_positive%22)

> Total positive feedback

```diff
+Positiivne tagasiside kokku
```

#### [`prm-trade-feedback.forum.stats.trade`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.stats.trade%22)

> Trade

```diff
+Kauplemine
```

#### [`prm-trade-feedback.forum.table.date`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.table.date%22)

> Date

```diff
+Kuupäev
```

#### [`prm-trade-feedback.forum.table.empty`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.table.empty%22)

> No trade feedback yet.

```diff
+Kauplemise tagasisidet pole veel.
```

#### [`prm-trade-feedback.forum.table.options`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.table.options%22)

> Options

```diff
+Valikud
```

#### [`prm-trade-feedback.forum.table.receiver`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.table.receiver%22)

> Receiver

```diff
+Saaja
```

#### [`prm-trade-feedback.forum.table.sender`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.table.sender%22)

> Sender

```diff
+Saatja
```

#### [`prm-trade-feedback.forum.user_controls`](https://weblate.rob006.net/translate/flarum2/prm-trade-feedback/et/?q=context%3A%3D%22prm-trade-feedback.forum.user_controls%22)

> Leave feedback

```diff
+Jäta tagasisidet
```


### `quasimo-carousel-grids` (missing)

#### [`carousel-grids.admin.add_item`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.add_item%22)

> Add Item

```diff
+Lisa kirje
```

#### [`carousel-grids.admin.background_image`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.background_image%22)

> Background Image URL

```diff
+Taustapildi URL
```

#### [`carousel-grids.admin.columns_label`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.columns_label%22)

> Columns per row (desktop)

```diff
+Veerge rea kohta (töölaud)
```

#### [`carousel-grids.admin.delete_confirmation`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.delete_confirmation%22)

> Are you sure you want to delete this item?

```diff
+Oled sa kindel, et soovid selle kirje kustutada?
```

#### [`carousel-grids.admin.description`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.description%22)

> Description

```diff
+Kirjeldus
```

#### [`carousel-grids.admin.edit_item`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.edit_item%22)

> Edit Item

```diff
+Muuda kirjet
```

#### [`carousel-grids.admin.image_position`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.image_position%22)

> Logo Position

```diff
+Logo asukoht
```

#### [`carousel-grids.admin.items_label`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.items_label%22)

> Manage Grid Items

```diff
+Halda kirjeid
```

#### [`carousel-grids.admin.link`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.link%22)

> Link URL (optional)

```diff
+Lingi URL (valikuline)
```

#### [`carousel-grids.admin.logo`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.logo%22)

> Logo URL (optional)

```diff
+Logo URL (valikuline)
```

#### [`carousel-grids.admin.manage_items`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.manage_items%22)

> Manage Items

```diff
+Halda kirjeid
```

#### [`carousel-grids.admin.position_after_hero`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.position_after_hero%22)

> After Hero Section

```diff
+Päise all
```

#### [`carousel-grids.admin.position_before_footer`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.position_before_footer%22)

> Before Footer

```diff
+Jaluse kohal
```

#### [`carousel-grids.admin.position_label`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.position_label%22)

> Display Position

```diff
+Näitamise asukoht
```

#### [`carousel-grids.admin.position_left`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.position_left%22)

> Left

```diff
+Vasakul
```

#### [`carousel-grids.admin.position_top`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.position_top%22)

> Top

```diff
+Üleval
```

#### [`carousel-grids.admin.save_button`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.save_button%22)

> Save

```diff
+Salvesta
```

#### [`carousel-grids.admin.save_settings`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.save_settings%22)

> Save Settings

```diff
+Salvesta seaded
```

#### [`carousel-grids.admin.saved_message`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.saved_message%22)

> Settings saved successfully

```diff
+Seaded on salvestatud
```

#### [`carousel-grids.admin.scope_all`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.scope_all%22)

> All Pages

```diff
+Kõik lehel
```

#### [`carousel-grids.admin.scope_homepage`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.scope_homepage%22)

> Homepage Only

```diff
+Ainult avalehel
```

#### [`carousel-grids.admin.scope_label`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.scope_label%22)

> Display Scope

```diff
+Näita ulatust
```

#### [`carousel-grids.admin.title`](https://weblate.rob006.net/translate/flarum2/quasimo-carousel-grids/et/?q=context%3A%3D%22carousel-grids.admin.title%22)

> Title

```diff
+Pealkiri
```


### `quasimo-tag-sidebar` (missing)

#### [`quasimo-tag-sidebar.forum.cancel_button`](https://weblate.rob006.net/translate/flarum2/quasimo-tag-sidebar/et/?q=context%3A%3D%22quasimo-tag-sidebar.forum.cancel_button%22)

> Cancel

```diff
+Loobu
```

#### [`quasimo-tag-sidebar.forum.edit_button`](https://weblate.rob006.net/translate/flarum2/quasimo-tag-sidebar/et/?q=context%3A%3D%22quasimo-tag-sidebar.forum.edit_button%22)

> Edit Sidebar

```diff
+Muuda külgriba
```

#### [`quasimo-tag-sidebar.forum.modal_title`](https://weblate.rob006.net/translate/flarum2/quasimo-tag-sidebar/et/?q=context%3A%3D%22quasimo-tag-sidebar.forum.modal_title%22)

> Edit Sidebar: {tag}

```diff
+Muuda külgriba: {tag}
```

#### [`quasimo-tag-sidebar.forum.save_button`](https://weblate.rob006.net/translate/flarum2/quasimo-tag-sidebar/et/?q=context%3A%3D%22quasimo-tag-sidebar.forum.save_button%22)

> Save

```diff
+Salvesta
```

#### [`quasimo-tag-sidebar.forum.sidebar_label_html`](https://weblate.rob006.net/translate/flarum2/quasimo-tag-sidebar/et/?q=context%3A%3D%22quasimo-tag-sidebar.forum.sidebar_label_html%22)

> Sidebar Content (HTML)

```diff
+Külgriba sisu (HTML)
```


### `ralkage-account-lockout` (missing)

#### [`ralkage-account-lockout.admin.settings.max_attempts_label`](https://weblate.rob006.net/translate/flarum2/ralkage-account-lockout/et/?q=context%3A%3D%22ralkage-account-lockout.admin.settings.max_attempts_label%22)

> Maximum Failed Login Attempts

```diff
+Maksimaalne ebaõnnestunud sisselogimiste arv
```

#### [`ralkage-account-lockout.admin.users.lock_status_column`](https://weblate.rob006.net/translate/flarum2/ralkage-account-lockout/et/?q=context%3A%3D%22ralkage-account-lockout.admin.users.lock_status_column%22)

> Lock Status

```diff
+Lukustamist staatus
```

#### [`ralkage-account-lockout.admin.users.unlock_button`](https://weblate.rob006.net/translate/flarum2/ralkage-account-lockout/et/?q=context%3A%3D%22ralkage-account-lockout.admin.users.unlock_button%22)

> Unlock

```diff
+Eemalda lukustus
```

#### [`ralkage-account-lockout.api.error.locked_manual`](https://weblate.rob006.net/translate/flarum2/ralkage-account-lockout/et/?q=context%3A%3D%22ralkage-account-lockout.api.error.locked_manual%22)

> Account is locked. Contact an administrator.

```diff
+Konto on lukustatud. Võta ühendust administraatoriga.
```

#### [`ralkage-account-lockout.forum.unlock_modal.title`](https://weblate.rob006.net/translate/flarum2/ralkage-account-lockout/et/?q=context%3A%3D%22ralkage-account-lockout.forum.unlock_modal.title%22)

> Unlock {username}

```diff
+Eemalda kasutaja {username} lukustus
```

#### [`ralkage-account-lockout.forum.user_badge.locked_tooltip`](https://weblate.rob006.net/translate/flarum2/ralkage-account-lockout/et/?q=context%3A%3D%22ralkage-account-lockout.forum.user_badge.locked_tooltip%22)

> Account Locked

```diff
+Konto on lukustatud
```

#### [`ralkage-account-lockout.forum.user_controls.unlock_button`](https://weblate.rob006.net/translate/flarum2/ralkage-account-lockout/et/?q=context%3A%3D%22ralkage-account-lockout.forum.user_controls.unlock_button%22)

> Unlock

```diff
+Eemalda lukustus
```


### `ralkage-ad-management` (missing)

#### [`ralkage-ad-management.admin.ads.alt_text`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.alt_text%22)

> Alt Text

```diff
+Alt tekst
```

#### [`ralkage-ad-management.admin.ads.approve`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.approve%22)

> Approve

```diff
+Kiida heaks
```

#### [`ralkage-ad-management.admin.ads.approve_image`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.approve_image%22)

> Approve Image Change

```diff
+Kiida pildi muutmine heaks
```

#### [`ralkage-ad-management.admin.ads.content`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.content%22)

> HTML/JS Content

```diff
+HTML/JS sisu
```

#### [`ralkage-ad-management.admin.ads.create`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.create%22)

> Create Ad

```diff
+Loo reklaam
```

#### [`ralkage-ad-management.admin.ads.edit`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.edit%22)

> Edit Ad

```diff
+Muuda reklaami
```

#### [`ralkage-ad-management.admin.ads.end_date`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.end_date%22)

> End Date

```diff
+Lõpu kuupäev
```

#### [`ralkage-ad-management.admin.ads.filter.active`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.filter.active%22)

> Active

```diff
+Aktiivne
```

#### [`ralkage-ad-management.admin.ads.filter.all`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.filter.all%22)

> All

```diff
+Kõik
```

#### [`ralkage-ad-management.admin.ads.filter.inactive`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.filter.inactive%22)

> Inactive

```diff
+Mitteaktiivne
```

#### [`ralkage-ad-management.admin.ads.filter.pending_review`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.filter.pending_review%22)

> Pending Review

```diff
+Ootab ülevaatamist
```

#### [`ralkage-ad-management.admin.ads.filter.rejected`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.filter.rejected%22)

> Rejected

```diff
+Tagasi lükatud
```

#### [`ralkage-ad-management.admin.ads.group_visibility`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.group_visibility%22)

> Group Visibility

```diff
+Grupi nähtavus
```

#### [`ralkage-ad-management.admin.ads.height`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.height%22)

> Height (px)

```diff
+Kõrgus (pikslites)
```

#### [`ralkage-ad-management.admin.ads.image_url`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.image_url%22)

> Image URL

```diff
+Pildi URL
```

#### [`ralkage-ad-management.admin.ads.is_active`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.is_active%22)

> Active

```diff
+Aktiivne
```

#### [`ralkage-ad-management.admin.ads.link_url`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.link_url%22)

> Link URL

```diff
+Lingi URL
```

#### [`ralkage-ad-management.admin.ads.max_clicks`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.max_clicks%22)

> Max Clicks

```diff
+Maks. klikke
```

#### [`ralkage-ad-management.admin.ads.max_impressions`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.max_impressions%22)

> Max Impressions

```diff
+Maks. vaatamisi
```

#### [`ralkage-ad-management.admin.ads.name`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.name%22)

> Ad Name

```diff
+Reklaami nimi
```

#### [`ralkage-ad-management.admin.ads.owner`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.owner%22)

> Ad Owner

```diff
+Reklaami omanik
```

#### [`ralkage-ad-management.admin.ads.pending_image_badge`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.pending_image_badge%22)

> Image Pending

```diff
+Pilt on ootel
```

#### [`ralkage-ad-management.admin.ads.priority`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.priority%22)

> Priority

```diff
+Tähtsus
```

#### [`ralkage-ad-management.admin.ads.reject`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.reject%22)

> Reject

```diff
+Lükka tagasi
```

#### [`ralkage-ad-management.admin.ads.reject_image`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.reject_image%22)

> Reject Image Change

```diff
+Lükka pildi muutmine tagasi
```

#### [`ralkage-ad-management.admin.ads.select_zone`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.select_zone%22)

> Select a zone...

```diff
+Vali piirkond...
```

#### [`ralkage-ad-management.admin.ads.start_date`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.start_date%22)

> Start Date

```diff
+Alguse kuupäev
```

#### [`ralkage-ad-management.admin.ads.stats.clicks`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.stats.clicks%22)

> Clicks

```diff
+Klikke
```

#### [`ralkage-ad-management.admin.ads.stats.impressions`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.stats.impressions%22)

> Impressions

```diff
+Vaatamisi
```

#### [`ralkage-ad-management.admin.ads.status`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.status%22)

> Status

```diff
+Staatus
```

#### [`ralkage-ad-management.admin.ads.statuses.active`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.statuses.active%22)

> Active

```diff
+Aktiivne
```

#### [`ralkage-ad-management.admin.ads.statuses.inactive`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.statuses.inactive%22)

> Inactive

```diff
+Mitteaktiivne
```

#### [`ralkage-ad-management.admin.ads.statuses.pending_review`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.statuses.pending_review%22)

> Pending Review

```diff
+Ootab ülevaatamist
```

#### [`ralkage-ad-management.admin.ads.statuses.rejected`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.statuses.rejected%22)

> Rejected

```diff
+Tagasi lükatud
```

#### [`ralkage-ad-management.admin.ads.title`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.title%22)

> Advertisements

```diff
+Reklaamid
```

#### [`ralkage-ad-management.admin.ads.type`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.type%22)

> Ad Type

```diff
+Reklaami liik
```

#### [`ralkage-ad-management.admin.ads.types.adsense`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.types.adsense%22)

> Google AdSense

```diff
+Google AdSense
```

#### [`ralkage-ad-management.admin.ads.types.html`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.types.html%22)

> HTML

```diff
+HTML
```

#### [`ralkage-ad-management.admin.ads.types.image`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.types.image%22)

> Image

```diff
+Pilt
```

#### [`ralkage-ad-management.admin.ads.width`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.width%22)

> Width (px)

```diff
+Laius (pikslites)
```

#### [`ralkage-ad-management.admin.ads.zone`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.ads.zone%22)

> Zone

```diff
+Piirkond
```

#### [`ralkage-ad-management.admin.analytics.clicks_by_day`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.analytics.clicks_by_day%22)

> Clicks by Day

```diff
+Klikke päevas
```

#### [`ralkage-ad-management.admin.analytics.clicks_header`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.analytics.clicks_header%22)

> Clicks

```diff
+Klikke
```

#### [`ralkage-ad-management.admin.analytics.date`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.analytics.date%22)

> Date

```diff
+Kuupäev
```

#### [`ralkage-ad-management.admin.analytics.period`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.analytics.period%22)

> Period

```diff
+Periood
```

#### [`ralkage-ad-management.admin.analytics.period_clicks`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.analytics.period_clicks%22)

> Clicks (Period)

```diff
+Klikke (perioodil)
```

#### [`ralkage-ad-management.admin.analytics.periods.30d`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.analytics.periods.30d%22)

> Last 30 Days

```diff
+Viimased 30 päeva
```

#### [`ralkage-ad-management.admin.analytics.periods.7d`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.analytics.periods.7d%22)

> Last 7 Days

```diff
+Viimased 7 päeva
```

#### [`ralkage-ad-management.admin.analytics.periods.90d`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.analytics.periods.90d%22)

> Last 90 Days

```diff
+Viiamsed 90 päeva
```

#### [`ralkage-ad-management.admin.analytics.select_ad`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.analytics.select_ad%22)

> Select an advertisement...

```diff
+Vali reklaam...
```

#### [`ralkage-ad-management.admin.cancel`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.cancel%22)

> Cancel

```diff
+Loobu
```

#### [`ralkage-ad-management.admin.nav.title`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.nav.title%22)

> Ad Management

```diff
+Reklaamide haldamine
```

#### [`ralkage-ad-management.admin.permissions.submit_ad`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.permissions.submit_ad%22)

> Submit Advertisements

```diff
+Lisa reklaame
```

#### [`ralkage-ad-management.admin.save`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.save%22)

> Save

```diff
+Salvesta
```

#### [`ralkage-ad-management.admin.settings.compression_method`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.settings.compression_method%22)

> Compression Method

```diff
+Pakkimismeetod
```

#### [`ralkage-ad-management.admin.settings.expiration_body_template`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.settings.expiration_body_template%22)

> Body Template

```diff
+Sisu mall
```

#### [`ralkage-ad-management.admin.settings.expiration_reminder_days`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.settings.expiration_reminder_days%22)

> Expiration Reminder (Days)

```diff
+Aegumise meeldetuletus (päevades)
```

#### [`ralkage-ad-management.admin.settings.expiration_subject_template`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.settings.expiration_subject_template%22)

> Subject Template

```diff
+Teema mall
```

#### [`ralkage-ad-management.admin.settings.expiration_templates_title`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.settings.expiration_templates_title%22)

> Expiration Email Templates

```diff
+Aegumise e-posti mallid
```

#### [`ralkage-ad-management.admin.settings.image_settings_title`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.settings.image_settings_title%22)

> Image Settings

```diff
+Pildi seaded
```

#### [`ralkage-ad-management.admin.settings.notifications_title`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.settings.notifications_title%22)

> Email Notifications

```diff
+E-posti teavitused
```

#### [`ralkage-ad-management.admin.settings.performance_body_template`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.settings.performance_body_template%22)

> Body Template

```diff
+Sisu mall
```

#### [`ralkage-ad-management.admin.settings.track_clicks`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.settings.track_clicks%22)

> Track Clicks

```diff
+Jälgi klikke
```

#### [`ralkage-ad-management.admin.settings.track_impressions`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.settings.track_impressions%22)

> Track Impressions

```diff
+Jälgi vaatamisi
```

#### [`ralkage-ad-management.admin.tabs.ads`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.tabs.ads%22)

> Advertisements

```diff
+Reklaamid
```

#### [`ralkage-ad-management.admin.tabs.settings`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.tabs.settings%22)

> Settings

```diff
+Seaded
```

#### [`ralkage-ad-management.admin.zones.ads_count`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.zones.ads_count%22)

> Ads

```diff
+Reklaamid
```

#### [`ralkage-ad-management.admin.zones.create`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.zones.create%22)

> Create Zone

```diff
+Loo piirkond
```

#### [`ralkage-ad-management.admin.zones.default_badge`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.zones.default_badge%22)

> Default

```diff
+Vaikimisi
```

#### [`ralkage-ad-management.admin.zones.description`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.zones.description%22)

> Description

```diff
+Kirjeldus
```

#### [`ralkage-ad-management.admin.zones.dimensions`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.zones.dimensions%22)

> Dimensions

```diff
+Mõõdud
```

#### [`ralkage-ad-management.admin.zones.display_mode`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.zones.display_mode%22)

> Display Mode

```diff
+Näitamise režiim
```

#### [`ralkage-ad-management.admin.zones.display_modes.rotate`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.zones.display_modes.rotate%22)

> Rotate

```diff
+Pööra
```

#### [`ralkage-ad-management.admin.zones.edit`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.zones.edit%22)

> Edit Zone

```diff
+Muuda piirkonda
```

#### [`ralkage-ad-management.admin.zones.is_active`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.zones.is_active%22)

> Active

```diff
+Aktiivne
```

#### [`ralkage-ad-management.admin.zones.label`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.zones.label%22)

> Display Label

```diff
+Näidatav silt
```

#### [`ralkage-ad-management.admin.zones.max_height`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.zones.max_height%22)

> Max Height (px)

```diff
+Maks. kõrgus (pikslit)
```

#### [`ralkage-ad-management.admin.zones.max_width`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.zones.max_width%22)

> Max Width (px)

```diff
+Maks. laius (pikslites)
```

#### [`ralkage-ad-management.admin.zones.name`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.zones.name%22)

> Zone Name

```diff
+Piirkonna nimi
```

#### [`ralkage-ad-management.admin.zones.position`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.zones.position%22)

> Position

```diff
+Asukoht
```

#### [`ralkage-ad-management.admin.zones.positions.above_footer`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.zones.positions.above_footer%22)

> Above Footer

```diff
+Jaluse kohal
```

#### [`ralkage-ad-management.admin.zones.positions.below_header`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.zones.positions.below_header%22)

> Below Header

```diff
+Päise all
```

#### [`ralkage-ad-management.admin.zones.positions.between_posts`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.zones.positions.between_posts%22)

> Between Posts

```diff
+Postituste vahel
```

#### [`ralkage-ad-management.admin.zones.positions.custom`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.zones.positions.custom%22)

> Custom

```diff
+Kohandatud
```

#### [`ralkage-ad-management.admin.zones.positions.footer`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.zones.positions.footer%22)

> Footer

```diff
+Jalus
```

#### [`ralkage-ad-management.admin.zones.positions.header`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.zones.positions.header%22)

> Header

```diff
+Päis
```

#### [`ralkage-ad-management.admin.zones.positions.sidebar`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.zones.positions.sidebar%22)

> Sidebar

```diff
+Külgriba
```

#### [`ralkage-ad-management.admin.zones.sort_order`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.admin.zones.sort_order%22)

> Sort Order

```diff
+Sorteerimise järjekord
```

#### [`ralkage-ad-management.forum.ad.sponsored`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.forum.ad.sponsored%22)

> Sponsored

```diff
+Sponsoreeritud
```

#### [`ralkage-ad-management.forum.ads.alt_text`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.forum.ads.alt_text%22)

> Alt Text

```diff
+Alt tekst
```

#### [`ralkage-ad-management.forum.ads.image_url`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.forum.ads.image_url%22)

> Image URL

```diff
+Pildi URL
```

#### [`ralkage-ad-management.forum.ads.link_url`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.forum.ads.link_url%22)

> Link URL

```diff
+Lingi URL
```

#### [`ralkage-ad-management.forum.ads.name`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.forum.ads.name%22)

> Ad Name

```diff
+Reklaami nimi
```

#### [`ralkage-ad-management.forum.ads.select_zone`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.forum.ads.select_zone%22)

> Select a zone...

```diff
+Vali piirkond...
```

#### [`ralkage-ad-management.forum.ads.zone`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.forum.ads.zone%22)

> Zone

```diff
+Piirkond
```

#### [`ralkage-ad-management.forum.nav.my_ads`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.forum.nav.my_ads%22)

> My Ads

```diff
+Minu reklaamid
```

#### [`ralkage-ad-management.forum.page.cancel`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.forum.page.cancel%22)

> Cancel

```diff
+Loobu
```

#### [`ralkage-ad-management.forum.page.edit_image`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.forum.page.edit_image%22)

> Change Image

```diff
+Muuda pilti
```

#### [`ralkage-ad-management.forum.page.stats`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.forum.page.stats%22)

> Stats

```diff
+Statistika
```

#### [`ralkage-ad-management.forum.page.status.active`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.forum.page.status.active%22)

> Active

```diff
+Aktiivne
```

#### [`ralkage-ad-management.forum.page.status.expired`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.forum.page.status.expired%22)

> Expired

```diff
+Aegunud
```

#### [`ralkage-ad-management.forum.page.status.inactive`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.forum.page.status.inactive%22)

> Inactive

```diff
+Mitteaktiivne
```

#### [`ralkage-ad-management.forum.page.status.pending`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.forum.page.status.pending%22)

> Pending Review

```diff
+Ootab ülevaatamist
```

#### [`ralkage-ad-management.forum.page.status.rejected`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.forum.page.status.rejected%22)

> Rejected

```diff
+Tagasi lükatud
```

#### [`ralkage-ad-management.forum.page.status.scheduled`](https://weblate.rob006.net/translate/flarum2/ralkage-ad-management/et/?q=context%3A%3D%22ralkage-ad-management.forum.page.status.scheduled%22)

> Scheduled

```diff
+Ajastatud
```


### `ralkage-cap-captcha` (missing)

#### [`ralkage-cap-captcha.admin.settings.api_endpoint_help`](https://weblate.rob006.net/translate/flarum2/ralkage-cap-captcha/et/?q=context%3A%3D%22ralkage-cap-captcha.admin.settings.api_endpoint_help%22)

> Your Cap Standalone instance URL with site key, e.g. https://cap.example.com/your-site-key/

```diff
+Cap-i aadress koos saidivõtmega, nt. https://cap.example.com/your-site-key/
```

#### [`ralkage-cap-captcha.admin.settings.api_endpoint_label`](https://weblate.rob006.net/translate/flarum2/ralkage-cap-captcha/et/?q=context%3A%3D%22ralkage-cap-captcha.admin.settings.api_endpoint_label%22)

> Cap API Endpoint

```diff
+Cap API lõpppunktid
```

#### [`ralkage-cap-captcha.admin.settings.protect_login_help`](https://weblate.rob006.net/translate/flarum2/ralkage-cap-captcha/et/?q=context%3A%3D%22ralkage-cap-captcha.admin.settings.protect_login_help%22)

> Show Cap widget on the login form.

```diff
+Näita sisselogimisvormil Cap vidinat.
```

#### [`ralkage-cap-captcha.admin.settings.protect_login_label`](https://weblate.rob006.net/translate/flarum2/ralkage-cap-captcha/et/?q=context%3A%3D%22ralkage-cap-captcha.admin.settings.protect_login_label%22)

> Require CAPTCHA on login

```diff
+Nõua sisselogimisel CAPTCHA kasutamist
```

#### [`ralkage-cap-captcha.admin.settings.protect_registration_help`](https://weblate.rob006.net/translate/flarum2/ralkage-cap-captcha/et/?q=context%3A%3D%22ralkage-cap-captcha.admin.settings.protect_registration_help%22)

> Show Cap widget on the sign-up form.

```diff
+Näita Capi vidinat registreerimisvormil.
```

#### [`ralkage-cap-captcha.admin.settings.protect_registration_label`](https://weblate.rob006.net/translate/flarum2/ralkage-cap-captcha/et/?q=context%3A%3D%22ralkage-cap-captcha.admin.settings.protect_registration_label%22)

> Require CAPTCHA on registration

```diff
+Nõua liitumisel CAPTCHA kasutamist
```

#### [`ralkage-cap-captcha.admin.settings.secret_key_help`](https://weblate.rob006.net/translate/flarum2/ralkage-cap-captcha/et/?q=context%3A%3D%22ralkage-cap-captcha.admin.settings.secret_key_help%22)

> Your site key's secret from the Cap dashboard.

```diff
+Sinu saidi salajane võti Cap töölaualt.
```

#### [`ralkage-cap-captcha.admin.settings.secret_key_label`](https://weblate.rob006.net/translate/flarum2/ralkage-cap-captcha/et/?q=context%3A%3D%22ralkage-cap-captcha.admin.settings.secret_key_label%22)

> Cap Secret Key

```diff
+Cap salajane võti
```

#### [`ralkage-cap-captcha.api.invalid_captcha`](https://weblate.rob006.net/translate/flarum2/ralkage-cap-captcha/et/?q=context%3A%3D%22ralkage-cap-captcha.api.invalid_captcha%22)

> CAPTCHA verification failed. Please complete the challenge and try again.

```diff
+CAPTCHA kinnitamine ebaõnnestus. Palun lahenda ülesanne ja proovi uuesti.
```

#### [`ralkage-cap-captcha.forum.captcha_required`](https://weblate.rob006.net/translate/flarum2/ralkage-cap-captcha/et/?q=context%3A%3D%22ralkage-cap-captcha.forum.captcha_required%22)

> Please verify you're human by completing the CAPTCHA challenge.

```diff
+Palun kinnita, et oled inimene, lahendades CAPTCHA ülesande.
```


### `ralkage-civility-filter` (missing)

#### [`ralkage-civility-filter.admin.log.action`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.log.action%22)

> Action

```diff
+Tegevus
```

#### [`ralkage-civility-filter.admin.log.actions_col`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.log.actions_col%22)

> Actions

```diff
+Tegevused
```

#### [`ralkage-civility-filter.admin.log.all_actions`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.log.all_actions%22)

> All Actions

```diff
+Kõik tegevused
```

#### [`ralkage-civility-filter.admin.log.allowed`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.log.allowed%22)

> Allowed

```diff
+Lubatud
```

#### [`ralkage-civility-filter.admin.log.approve`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.log.approve%22)

> Approve

```diff
+Kiida heaks
```

#### [`ralkage-civility-filter.admin.log.approved`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.log.approved%22)

> Approved

```diff
+Heaks kiidetud
```

#### [`ralkage-civility-filter.admin.log.blocked`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.log.blocked%22)

> Blocked

```diff
+BLokeeritud
```

#### [`ralkage-civility-filter.admin.log.categories`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.log.categories%22)

> Categories

```diff
+Kategooriad
```

#### [`ralkage-civility-filter.admin.log.clear`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.log.clear%22)

> Clear Log

```diff
+Tühjenda logi
```

#### [`ralkage-civility-filter.admin.log.date`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.log.date%22)

> Date

```diff
+Kuupäev
```

#### [`ralkage-civility-filter.admin.log.delete`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.log.delete%22)

> Delete

```diff
+Kustuta
```

#### [`ralkage-civility-filter.admin.log.deleted`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.log.deleted%22)

> Deleted

```diff
+Kustutatud
```

#### [`ralkage-civility-filter.admin.log.discussion`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.log.discussion%22)

> Discussion

```diff
+Vestlus
```

#### [`ralkage-civility-filter.admin.log.excerpt`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.log.excerpt%22)

> Message Excerpt

```diff
+Väljavõte sõnumist
```

#### [`ralkage-civility-filter.admin.log.export`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.log.export%22)

> Export CSV

```diff
+Ekspordi CSV
```

#### [`ralkage-civility-filter.admin.log.filter_action`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.log.filter_action%22)

> Filter by action

```diff
+Filtreeri tegevuste järgi
```

#### [`ralkage-civility-filter.admin.log.moderated`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.log.moderated%22)

> Moderated

```diff
+Modereeritud
```

#### [`ralkage-civility-filter.admin.log.score`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.log.score%22)

> Score

```diff
+Skoor
```

#### [`ralkage-civility-filter.admin.log.username`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.log.username%22)

> Username

```diff
+Kasutajanimi
```

#### [`ralkage-civility-filter.admin.log.warned`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.log.warned%22)

> Warned

```diff
+Hoiatatud
```

#### [`ralkage-civility-filter.admin.nav.stats`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.nav.stats%22)

> Statistics

```diff
+Statistika
```

#### [`ralkage-civility-filter.admin.settings.api_key_label`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.settings.api_key_label%22)

> Anthropic API Key

```diff
+Anthropic API võti
```

#### [`ralkage-civility-filter.admin.settings.block_threshold_label`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.settings.block_threshold_label%22)

> Block Threshold (0-100)

```diff
+Blokeerimise lävi (0-100)
```

#### [`ralkage-civility-filter.admin.settings.monitored_tags_label`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.settings.monitored_tags_label%22)

> Monitored Tags

```diff
+Jälgitud sildid
```

#### [`ralkage-civility-filter.admin.settings.openai_api_key_label`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.settings.openai_api_key_label%22)

> OpenAI API Key

```diff
+OpenAI API võti
```

#### [`ralkage-civility-filter.admin.settings.openrouter_api_key_label`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.settings.openrouter_api_key_label%22)

> OpenRouter API Key

```diff
+OpenRouter API võti
```

#### [`ralkage-civility-filter.admin.settings.warn_threshold_label`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.settings.warn_threshold_label%22)

> Warn Threshold (0-100)

```diff
+Hoiatamise lävi (0-100)
```

#### [`ralkage-civility-filter.admin.stats.average_score`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.stats.average_score%22)

> Average Score

```diff
+Keskmine skoor
```

#### [`ralkage-civility-filter.admin.stats.avg_score`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.stats.avg_score%22)

> Avg Score

```diff
+Keskm. skoor
```

#### [`ralkage-civility-filter.admin.stats.date`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.stats.date%22)

> Date

```diff
+Kuupäev
```

#### [`ralkage-civility-filter.admin.stats.total`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.stats.total%22)

> Total

```diff
+Kokku
```

#### [`ralkage-civility-filter.admin.stats.total_checks`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.stats.total_checks%22)

> Total Checks

```diff
+Kontrolle kokku
```

#### [`ralkage-civility-filter.admin.stats.user`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.stats.user%22)

> User

```diff
+Kasutaja
```

#### [`ralkage-civility-filter.admin.stats.violations`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.stats.violations%22)

> Violations

```diff
+Rikkumised
```

#### [`ralkage-civility-filter.admin.test.message_label`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.test.message_label%22)

> Message to analyze

```diff
+Sõnum mida analüüsida
```

#### [`ralkage-civility-filter.admin.test.message_placeholder`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.test.message_placeholder%22)

> Enter a test message to analyze...

```diff
+Sisesta testisõnum, mida analüüsida...
```

#### [`ralkage-civility-filter.admin.test.result_action`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.test.result_action%22)

> Action

```diff
+Tegevus
```

#### [`ralkage-civility-filter.admin.test.result_categories`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.test.result_categories%22)

> Categories

```diff
+Kategooriad
```

#### [`ralkage-civility-filter.admin.test.result_reason`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.test.result_reason%22)

> Reason

```diff
+Põhjus
```

#### [`ralkage-civility-filter.admin.test.submit`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.test.submit%22)

> Analyze

```diff
+Analüüsi
```

#### [`ralkage-civility-filter.admin.test.title`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.admin.test.title%22)

> Test Analyzer

```diff
+Testi analüüsija
```

#### [`ralkage-civility-filter.forum.user_profile.average_score`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.forum.user_profile.average_score%22)

> Average Score

```diff
+Keskmine skoor
```

#### [`ralkage-civility-filter.forum.user_profile.total_checks`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.forum.user_profile.total_checks%22)

> Total Checks

```diff
+Kontrolle kokku
```

#### [`ralkage-civility-filter.forum.user_profile.violations`](https://weblate.rob006.net/translate/flarum2/ralkage-civility-filter/et/?q=context%3A%3D%22ralkage-civility-filter.forum.user_profile.violations%22)

> Violations

```diff
+Rikkumised
```


### `ralkage-linked-accounts` (missing)

#### [`ralkage-linked-accounts.admin.logs.action`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.admin.logs.action%22)

> Action

```diff
+Tegevus
```

#### [`ralkage-linked-accounts.admin.logs.child`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.admin.logs.child%22)

> Linked Account

```diff
+Seotud konto
```

#### [`ralkage-linked-accounts.admin.logs.clear`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.admin.logs.clear%22)

> Clear All Logs

```diff
+Tühjenda kõik logid
```

#### [`ralkage-linked-accounts.admin.logs.clear_confirm`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.admin.logs.clear_confirm%22)

> Are you sure you want to clear all linked account logs? This cannot be undone.

```diff
+Oled sa kindel, et soovid eemaldada kõigi seotud kontode logid? Seda ei saa tühistada.
```

#### [`ralkage-linked-accounts.admin.logs.date`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.admin.logs.date%22)

> Date

```diff
+Kuupäev
```

#### [`ralkage-linked-accounts.admin.logs.empty`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.admin.logs.empty%22)

> No activity logged yet.

```diff
+Mingeid tegevusi pole veel logitud.
```

#### [`ralkage-linked-accounts.admin.logs.ip`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.admin.logs.ip%22)

> IP Address

```diff
+IP aadress
```

#### [`ralkage-linked-accounts.admin.logs.load_more`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.admin.logs.load_more%22)

> Load More

```diff
+Laadi rohkem
```

#### [`ralkage-linked-accounts.admin.logs.parent`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.admin.logs.parent%22)

> Parent Account

```diff
+Peamine konto
```

#### [`ralkage-linked-accounts.admin.logs.title`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.admin.logs.title%22)

> Linked Account Activity Log

```diff
+Lingitud kontode tegevuste logi
```

#### [`ralkage-linked-accounts.admin.permissions.create`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.admin.permissions.create%22)

> Create new linked accounts

```diff
+Uute seotud kontode loomine
```

#### [`ralkage-linked-accounts.admin.permissions.use`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.admin.permissions.use%22)

> Use linked accounts

```diff
+Kasuta seotud kontosid
```

#### [`ralkage-linked-accounts.admin.permissions.view_any`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.admin.permissions.view_any%22)

> View any user's linked accounts

```diff
+Kõigi kasutajate seotud kontode vaatamine
```

#### [`ralkage-linked-accounts.admin.settings.log_retention_days`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.admin.settings.log_retention_days%22)

> Log Retention (Days)

```diff
+Logi säilitamine (päevades)
```

#### [`ralkage-linked-accounts.admin.settings.log_retention_days_help`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.admin.settings.log_retention_days_help%22)

> Number of days to keep activity logs. Set to 0 to keep forever.

```diff
+Mitu päeva hoida tegevuste logid alles. Sisesta 0, et säilitada igaveseks.
```

#### [`ralkage-linked-accounts.admin.settings.max_accounts`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.admin.settings.max_accounts%22)

> Maximum Linked Accounts

```diff
+Seotud kontosid maksimaalselt
```

#### [`ralkage-linked-accounts.admin.settings.max_accounts_help`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.admin.settings.max_accounts_help%22)

> Maximum number of accounts a user can link. Set to 0 for unlimited.

```diff
+Maksimaalne kontode arv, mida kasutaja saab seostada. Piiramatu jaoks sisesta 0.
```

#### [`ralkage-linked-accounts.admin.tabs.logs`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.admin.tabs.logs%22)

> Activity Log

```diff
+Tegevuste logi
```

#### [`ralkage-linked-accounts.admin.tabs.settings`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.admin.tabs.settings%22)

> Settings

```diff
+Seaded
```

#### [`ralkage-linked-accounts.forum.composer.post_as`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.composer.post_as%22)

> Post as:

```diff
+Postita kui:
```

#### [`ralkage-linked-accounts.forum.nav.linked_accounts`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.nav.linked_accounts%22)

> Linked Accounts

```diff
+Seotud konto
```

#### [`ralkage-linked-accounts.forum.page.child_info`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.child_info%22)

> This is a linked account. To manage linked accounts, create new ones, or link existing accounts, switch back to the parent account.

```diff
+See on seotud konto. Seotud kontode haldamiseks, uute kontode loomiseks või olemasolevate kontode sidumiseks lülita tagasi peamisele kontole.
```

#### [`ralkage-linked-accounts.forum.page.create_description`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.create_description%22)

> Create a brand new account that will be linked to your current account.

```diff
+Loo täitsa uus konto, mis seostatakse sinu praeguse kontoga.
```

#### [`ralkage-linked-accounts.forum.page.create_new`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.create_new%22)

> Create New Account

```diff
+Loo uus konto
```

#### [`ralkage-linked-accounts.forum.page.create_submit`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.create_submit%22)

> Create Account

```diff
+Loo konto
```

#### [`ralkage-linked-accounts.forum.page.create_success`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.create_success%22)

> New linked account created successfully!

```diff
+Uus seotud konto on loodud!
```

#### [`ralkage-linked-accounts.forum.page.create_title`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.create_title%22)

> Create a New Linked Account

```diff
+Loo uus seotud konto
```

#### [`ralkage-linked-accounts.forum.page.current`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.current%22)

> Current

```diff
+Praegune
```

#### [`ralkage-linked-accounts.forum.page.email`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.email%22)

> Email

```diff
+E-post
```

#### [`ralkage-linked-accounts.forum.page.email_placeholder`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.email_placeholder%22)

> Enter email for the new account

```diff
+Sisesta uue konto e-posti aadress
```

#### [`ralkage-linked-accounts.forum.page.identification`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.identification%22)

> Username or Email

```diff
+Kasutajanimi või e-post
```

#### [`ralkage-linked-accounts.forum.page.identification_placeholder`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.identification_placeholder%22)

> Enter the username or email of the existing account

```diff
+Sisesta olemasoleva konto kasutajanimi või e-posti aadress
```

#### [`ralkage-linked-accounts.forum.page.link_description`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.link_description%22)

> Link an account that already exists. You'll need to provide the account's password to verify ownership.

```diff
+Seosta konto juba olemasoleva kontoga. Pead sisestama konto parooli kinnitamaks, et tegu on sinu kontoga.
```

#### [`ralkage-linked-accounts.forum.page.link_existing`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.link_existing%22)

> Link Existing Account

```diff
+Seosta olemasolev konto
```

#### [`ralkage-linked-accounts.forum.page.link_password_placeholder`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.link_password_placeholder%22)

> Enter the account's password to verify

```diff
+Sisesta kinnitamiseks konto parool
```

#### [`ralkage-linked-accounts.forum.page.link_submit`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.link_submit%22)

> Link Account

```diff
+Seosta konto
```

#### [`ralkage-linked-accounts.forum.page.link_success`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.link_success%22)

> Account linked successfully!

```diff
+Konto on seotud!
```

#### [`ralkage-linked-accounts.forum.page.link_title`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.link_title%22)

> Link an Existing Account

```diff
+Ühenda olemasolev konto
```

#### [`ralkage-linked-accounts.forum.page.linked_on`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.linked_on%22)

> Linked {date}

```diff
+Seotud {date}
```

#### [`ralkage-linked-accounts.forum.page.max_reached`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.max_reached%22)

> You have reached the maximum of {max} linked accounts.

```diff
+Sul on maksimaalne arv ühendusi {max} juba olemas.
```

#### [`ralkage-linked-accounts.forum.page.no_accounts`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.no_accounts%22)

> You haven't linked any accounts yet. Create a new account or link an existing one to get started.

```diff
+Sul pole veel ühte seotud kontot. Alustamiseks loo uus konto või seo olemasolevaga.
```

#### [`ralkage-linked-accounts.forum.page.password`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.password%22)

> Password

```diff
+Parool
```

#### [`ralkage-linked-accounts.forum.page.password_placeholder`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.password_placeholder%22)

> Enter password for the new account (optional)

```diff
+Sisesta uue konto parool (valikuline)
```

#### [`ralkage-linked-accounts.forum.page.revert`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.revert%22)

> Revert to Parent

```diff
+Tagasi peamisele
```

#### [`ralkage-linked-accounts.forum.page.switch`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.switch%22)

> Switch

```diff
+Lülita
```

#### [`ralkage-linked-accounts.forum.page.switch_to_parent`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.switch_to_parent%22)

> Switch to Parent Account

```diff
+Lülita peamisele kontole
```

#### [`ralkage-linked-accounts.forum.page.switched_notice`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.switched_notice%22)

> You are currently using a linked account. Your parent account is {name}.

```diff
+Kasutad praegu seotud kontot. Sinu peamine konto on {name}.
```

#### [`ralkage-linked-accounts.forum.page.title`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.title%22)

> Linked Accounts

```diff
+Seotud kontod
```

#### [`ralkage-linked-accounts.forum.page.unlink`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.unlink%22)

> Unlink

```diff
+Eemalda seos
```

#### [`ralkage-linked-accounts.forum.page.unlink_confirm`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.unlink_confirm%22)

> Are you sure you want to unlink this account? The account will still exist but will no longer be linked.

```diff
+Oled sa kindel, et soovid selle konto sidumise eemaldada? Konto jääb ikka alles, aga need kontod pole omavahel enam seotud.
```

#### [`ralkage-linked-accounts.forum.page.unlink_success`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.unlink_success%22)

> Account unlinked successfully.

```diff
+Konto seos on eemaldatud.
```

#### [`ralkage-linked-accounts.forum.page.username`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.username%22)

> Username

```diff
+Kasutajanimi
```

#### [`ralkage-linked-accounts.forum.page.username_placeholder`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.page.username_placeholder%22)

> Enter username for the new account

```diff
+Sisesta uue konto kasutajanimi
```

#### [`ralkage-linked-accounts.forum.revert_to`](https://weblate.rob006.net/translate/flarum2/ralkage-linked-accounts/et/?q=context%3A%3D%22ralkage-linked-accounts.forum.revert_to%22)

> Revert to {name}

```diff
+Tagasi kontole {name}
```


### `ralkage-profile-messages` (missing)

#### [`ralkage-profile-messages.admin.permissions.delete_own_label`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.admin.permissions.delete_own_label%22)

> Delete own profile messages

```diff
+Oma profiilisõnumite kustutamine
```

#### [`ralkage-profile-messages.admin.permissions.edit_any_label`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.admin.permissions.edit_any_label%22)

> Edit any profile message

```diff
+Kõigi profiilisõnumite muutmine
```

#### [`ralkage-profile-messages.admin.permissions.post_label`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.admin.permissions.post_label%22)

> Post profile messages

```diff
+Postita profiili sõnumeid
```

#### [`ralkage-profile-messages.forum.composer.edit_heading`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.composer.edit_heading%22)

> Edit Message

```diff
+Muuda sõnumit
```

#### [`ralkage-profile-messages.forum.composer.posted_message`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.composer.posted_message%22)

> Your message has been posted.

```diff
+Sinu sõnum on postitatud.
```

#### [`ralkage-profile-messages.forum.composer.preview_heading`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.composer.preview_heading%22)

> Preview

```diff
+Eelvaade
```

#### [`ralkage-profile-messages.forum.composer.save_button`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.composer.save_button%22)

> Save Changes

```diff
+Salvesta muudatused
```

#### [`ralkage-profile-messages.forum.composer.saved_message`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.composer.saved_message%22)

> Your message has been updated.

```diff
+Sinu sõnumit on uuendatud.
```

#### [`ralkage-profile-messages.forum.composer.submit_button`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.composer.submit_button%22)

> Post Message

```diff
+Postita sõnum
```

#### [`ralkage-profile-messages.forum.composer.validation_empty`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.composer.validation_empty%22)

> Message cannot be empty.

```diff
+Sõnum ei saa olla tühi.
```

#### [`ralkage-profile-messages.forum.composer.validation_too_long`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.composer.validation_too_long%22)

> Message cannot exceed 2000 characters.

```diff
+Sõnum ei saa olla pikem kui 2000 märki.
```

#### [`ralkage-profile-messages.forum.message.delete_button`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.message.delete_button%22)

> Delete

```diff
+Kustuta
```

#### [`ralkage-profile-messages.forum.message.edit_button`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.message.edit_button%22)

> Edit

```diff
+Muuda
```

#### [`ralkage-profile-messages.forum.message.hide_replies`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.message.hide_replies%22)

> Hide replies

```diff
+Peida vastused
```

#### [`ralkage-profile-messages.forum.message.permalink_button`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.message.permalink_button%22)

> Permalink

```diff
+Püsilink
```

#### [`ralkage-profile-messages.forum.message.permalink_copied`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.message.permalink_copied%22)

> Link copied to clipboard.

```diff
+Link kopeeriti lõpikelauale.
```

#### [`ralkage-profile-messages.forum.message.reply_button`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.message.reply_button%22)

> Reply

```diff
+Vasta
```

#### [`ralkage-profile-messages.forum.message.reply_placeholder`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.message.reply_placeholder%22)

> Write a reply...

```diff
+Kirjuta vastus...
```

#### [`ralkage-profile-messages.forum.message.reply_submit`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.message.reply_submit%22)

> Reply

```diff
+Vasta
```

#### [`ralkage-profile-messages.forum.report.reason_harassment`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.report.reason_harassment%22)

> Harassment

```diff
+Kiusamine
```

#### [`ralkage-profile-messages.forum.report.reason_inappropriate`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.report.reason_inappropriate%22)

> Inappropriate content

```diff
+Sobimatu sisu
```

#### [`ralkage-profile-messages.forum.report.reason_other`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.report.reason_other%22)

> Other

```diff
+Muu
```

#### [`ralkage-profile-messages.forum.report.reason_spam`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.report.reason_spam%22)

> Spam

```diff
+Rämpspostitus
```

#### [`ralkage-profile-messages.forum.settings.notify_new_profile_message_label`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.settings.notify_new_profile_message_label%22)

> Someone posts on my profile

```diff
+Keegi postitab minu profiilile
```

#### [`ralkage-profile-messages.forum.settings.profile_heading`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.settings.profile_heading%22)

> Profile

```diff
+Profiil
```

#### [`ralkage-profile-messages.forum.user.messages_link`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.user.messages_link%22)

> Profile Messages

```diff
+Profiilisõnumid
```

#### [`ralkage-profile-messages.forum.user.messages_load_more_button`](https://weblate.rob006.net/translate/flarum2/ralkage-profile-messages/et/?q=context%3A%3D%22ralkage-profile-messages.forum.user.messages_load_more_button%22)

> Load More

```diff
+Laadi lisa
```


### `resofire-blog-cards` (missing)

#### [`resofire_blog_cards.admin.recalculate_button`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.admin.recalculate_button%22)

> Recalculate Participants

```diff
+Arvuta osalejad ümber
```

#### [`resofire_blog_cards.admin.recalculate_error`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.admin.recalculate_error%22)

> An error occurred. Please try again or use the CLI command.

```diff
+Tekkis tõrge. Palun proovi uuesti või kasuta käsurea käsku.
```

#### [`resofire_blog_cards.admin.recalculate_help`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.admin.recalculate_help%22)

> Recalculates participant avatars for all discussions. Run this after first installing the extension on an existing forum, or any time you suspect the preview data is out of sync.

```diff
+Arvutab kõigis vestlustes osalejate avatarid. Käivita see pärast esmast lisaprogrammi paigaldamist olemasolevas foorumis või ükskõik millal, kui sa kahtlustad, et sinu eelvaate andmed pole sünkroonis.
```

#### [`resofire_blog_cards.admin.recalculate_modal_close`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.admin.recalculate_modal_close%22)

> Close

```diff
+Sulge
```

#### [`resofire_blog_cards.admin.recalculate_modal_complete`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.admin.recalculate_modal_complete%22)

> Complete! {total} discussions recalculated.

```diff
+Valmis! {total} vestlust arvutati uuesti.
```

#### [`resofire_blog_cards.admin.recalculate_modal_progress`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.admin.recalculate_modal_progress%22)

> {processed} of {total} discussions

```diff
+{processed} kokku {total} vestlust
```

#### [`resofire_blog_cards.admin.recalculate_modal_title`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.admin.recalculate_modal_title%22)

> Recalculating Participants

```diff
+Osalejate uuesti arvutamine
```

#### [`resofire_blog_cards.admin.recalculate_modal_warning`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.admin.recalculate_modal_warning%22)

> Do not close this window or navigate away until the process is complete.

```diff
+Ära sulge seda akent või liigu mujale enne, kui tegevus on lõpetatud.
```

#### [`resofire_blog_cards.admin.recalculate_success`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.admin.recalculate_success%22)

> Done. Recalculated {count} discussions in {duration}s.

```diff
+Valmis. {count} vestlust arvutati uuesti üle {duration} sekundiga.
```

#### [`resofire_blog_cards.admin.recalculating_button`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.admin.recalculating_button%22)

> Recalculating…

```diff
+Uuesti arvutamine…
```

#### [`resofire_blog_cards.admin.settings.fullWidth_help`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.admin.settings.fullWidth_help%22)

> If enabled, each card will span the full width instead of two per row.

```diff
+Kui see on sisse lülitatud, siis iga kaarti näidatakse täislaiuses selle asemel, et näidata kahte rea kohta.
```

#### [`resofire_blog_cards.admin.settings.fullWidth_label`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.admin.settings.fullWidth_label%22)

> Full Width Cards

```diff
+Täis laiuses kaardid
```

#### [`resofire_blog_cards.admin.settings.onIndexPage_help`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.admin.settings.onIndexPage_help%22)

> If enabled, the discussion list page will display cards.

```diff
+Kui see on sisse lülitatud, siis vestluste nimekirjas näidatakse kaarte.
```

#### [`resofire_blog_cards.admin.settings.onIndexPage_label`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.admin.settings.onIndexPage_label%22)

> Use on Discussion List

```diff
+Kasuta vestluste nimekirjas
```

#### [`resofire_blog_cards.admin.settings.showParticipants_help`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.admin.settings.showParticipants_help%22)

> If enabled, each card will display a strip of participant avatars at the bottom.

```diff
+Kui see on sisse lülitatus, siis iga kaart näitab all riba vestluses osalejate avataridest.
```

#### [`resofire_blog_cards.admin.settings.showParticipants_label`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.admin.settings.showParticipants_label%22)

> Show Participant Avatars

```diff
+Näita osalejate avatare
```

#### [`resofire_blog_cards.admin.settings.tagIds_help`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.admin.settings.tagIds_help%22)

> Select tags to show cards on. If none are selected, cards appear on all tag pages.

```diff
+Vali sildid, millel kaarte näidata. Kui midagi pole valitud, siis näidatakse kaarte kõigil siltide lehekülgedel.
```

#### [`resofire_blog_cards.admin.settings.tagIds_label`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.admin.settings.tagIds_label%22)

> Restrict to Tags

```diff
+Piira siltidele
```

#### [`resofire_blog_cards.admin.tools_heading`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.admin.tools_heading%22)

> Tools

```diff
+Tööriistad
```

#### [`resofire_blog_cards.forum.load_more`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.forum.load_more%22)

> Load more

```diff
+Laadi rohkem
```

#### [`resofire_blog_cards.forum.modal_title`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.forum.modal_title%22)

> {count} Participants

```diff
+{count} osalejad
```

#### [`resofire_blog_cards.forum.more_participants`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.forum.more_participants%22)

> {count}+

```diff
+{count}+
```

#### [`resofire_blog_cards.forum.replies`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.forum.replies%22)

> Replies: {count}

```diff
+Vastuseid: {count}
```

#### [`resofire_blog_cards.forum.show_all_participants`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.forum.show_all_participants%22)

> Show all participants

```diff
+Näita kõiki osalejaid
```

#### [`resofire_blog_cards.forum.unreadReplies`](https://weblate.rob006.net/translate/flarum2/resofire-blog-cards/et/?q=context%3A%3D%22resofire_blog_cards.forum.unreadReplies%22)

> Unread replies: {count}

```diff
+Lugemata vastused: {count}
```


### `resofire-digest-mail` (missing)

#### [`resofire-digest-mail.admin.test_send.frequency_label`](https://weblate.rob006.net/translate/flarum2/resofire-digest-mail/et/?q=context%3A%3D%22resofire-digest-mail.admin.test_send.frequency_label%22)

> Frequency

```diff
+Sagedus
```

#### [`resofire-digest-mail.admin.test_send.sending_button`](https://weblate.rob006.net/translate/flarum2/resofire-digest-mail/et/?q=context%3A%3D%22resofire-digest-mail.admin.test_send.sending_button%22)

> Sending…

```diff
+Saatmine…
```

#### [`resofire-digest-mail.admin.test_send.theme_dark`](https://weblate.rob006.net/translate/flarum2/resofire-digest-mail/et/?q=context%3A%3D%22resofire-digest-mail.admin.test_send.theme_dark%22)

> Dark

```diff
+Tume
```

#### [`resofire-digest-mail.admin.test_send.theme_light`](https://weblate.rob006.net/translate/flarum2/resofire-digest-mail/et/?q=context%3A%3D%22resofire-digest-mail.admin.test_send.theme_light%22)

> Light

```diff
+Hele
```

#### [`resofire-digest-mail.forum.settings.frequency_daily`](https://weblate.rob006.net/translate/flarum2/resofire-digest-mail/et/?q=context%3A%3D%22resofire-digest-mail.forum.settings.frequency_daily%22)

> Daily

```diff
+Igapäevane
```

#### [`resofire-digest-mail.forum.settings.saved`](https://weblate.rob006.net/translate/flarum2/resofire-digest-mail/et/?q=context%3A%3D%22resofire-digest-mail.forum.settings.saved%22)

> Saved

```diff
+Salvestatud
```


### `tapao-auto-ai-moderation` (missing)

#### [`tapao-moderationai.admin.log.approve`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/et/?q=context%3A%3D%22tapao-moderationai.admin.log.approve%22)

> Approve

```diff
+Kiida heaks
```

#### [`tapao-moderationai.admin.log.decision_approved`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/et/?q=context%3A%3D%22tapao-moderationai.admin.log.decision_approved%22)

> ✓ Approved

```diff
+✓ Heaks kiidetud
```

#### [`tapao-moderationai.admin.log.decision_rejected`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/et/?q=context%3A%3D%22tapao-moderationai.admin.log.decision_rejected%22)

> ✗ Rejected (restored)

```diff
+✗ Tagasi lükatud (taastatud)
```

#### [`tapao-moderationai.admin.log.escalate`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/et/?q=context%3A%3D%22tapao-moderationai.admin.log.escalate%22)

> Escalate

```diff
+Kiirenda
```

#### [`tapao-moderationai.admin.log.pending`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/et/?q=context%3A%3D%22tapao-moderationai.admin.log.pending%22)

> Pending Review

```diff
+Ootab ülevaatamist
```

#### [`tapao-moderationai.admin.log.reject`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/et/?q=context%3A%3D%22tapao-moderationai.admin.log.reject%22)

> Reject (Restore Content)

```diff
+Lükka tagasi (taasta sisu)
```

#### [`tapao-moderationai.admin.log.title`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/et/?q=context%3A%3D%22tapao-moderationai.admin.log.title%22)

> Moderation Log

```diff
+Modereerimise logi
```

#### [`tapao-moderationai.admin.settings.api_key_label`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/et/?q=context%3A%3D%22tapao-moderationai.admin.settings.api_key_label%22)

> OpenAI API Key

```diff
+OpenAI API võti
```

#### [`tapao-moderationai.admin.settings.api_key_placeholder`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/et/?q=context%3A%3D%22tapao-moderationai.admin.settings.api_key_placeholder%22)

> sk-...

```diff
+sk-...
```

#### [`tapao-moderationai.admin.settings.connection_fail`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/et/?q=context%3A%3D%22tapao-moderationai.admin.settings.connection_fail%22)

> ✗ API connection failed — check API key

```diff
+✗ API ühendus ebaõnnestus — kontrolli API võtit
```

#### [`tapao-moderationai.admin.settings.connection_ok`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/et/?q=context%3A%3D%22tapao-moderationai.admin.settings.connection_ok%22)

> ✓ API connection successful

```diff
+✓ API ühendus on loodud
```

#### [`tapao-moderationai.admin.settings.mode_label`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/et/?q=context%3A%3D%22tapao-moderationai.admin.settings.mode_label%22)

> Moderation Mode

```diff
+Modereerimise režiim
```

#### [`tapao-moderationai.admin.settings.model_label`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/et/?q=context%3A%3D%22tapao-moderationai.admin.settings.model_label%22)

> Moderation Model

```diff
+Modereerimise mudel
```

#### [`tapao-moderationai.admin.settings.scan_images_label`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/et/?q=context%3A%3D%22tapao-moderationai.admin.settings.scan_images_label%22)

> Moderate Images (omni-moderation-latest required)

```diff
+Modereeri pilte (nõutud on omni-moderation-latest)
```

#### [`tapao-moderationai.admin.settings.test_connection`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/et/?q=context%3A%3D%22tapao-moderationai.admin.settings.test_connection%22)

> Test API Connection

```diff
+Kontrolli API ühendust
```

#### [`tapao-moderationai.admin.settings.title`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/et/?q=context%3A%3D%22tapao-moderationai.admin.settings.title%22)

> ModerationAI Settings

```diff
+ModerationAI seaded
```

#### [`tapao-moderationai.admin.settings.webhook_url_label`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/et/?q=context%3A%3D%22tapao-moderationai.admin.settings.webhook_url_label%22)

> Webhook URL (optional)

```diff
+Webhooki URL (valikuline)
```

#### [`tapao-moderationai.forum.post_under_review`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/et/?q=context%3A%3D%22tapao-moderationai.forum.post_under_review%22)

> Your post is being reviewed by our moderation system and will appear shortly.

```diff
+Sinu postitus vaadatakse meie modereerimissüsteemi poolt üle ja see ilmub varsti.
```

#### [`tapao-moderationai.forum.upload_rejected`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/et/?q=context%3A%3D%22tapao-moderationai.forum.upload_rejected%22)

> This file was rejected by the content moderation system.

```diff
+See fail lükati sisu modereerimise süsteemi poolt tagasi.
```


### `tapao-line-notification` (missing)

#### [`tapao-line-notification.admin.settings.line_heading`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.admin.settings.line_heading%22)

> LINE Notification

```diff
+LINE teavitused
```

#### [`tapao-line-notification.admin.settings.line_login_channel_id_label`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.admin.settings.line_login_channel_id_label%22)

> LINE Login Channel ID

```diff
+LINE sisselogimise kanali ID
```

#### [`tapao-line-notification.admin.settings.line_login_channel_secret_label`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.admin.settings.line_login_channel_secret_label%22)

> LINE Login Channel Secret

```diff
+LINE sisselogimise kanali salasõna
```

#### [`tapao-line-notification.forum.settings.line_connect_button`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.forum.settings.line_connect_button%22)

> Connect LINE

```diff
+Ühenda LINE
```

#### [`tapao-line-notification.forum.settings.line_connected_as`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.forum.settings.line_connected_as%22)

> Connected as {name}

```diff
+Ühendatud kui {name}
```

#### [`tapao-line-notification.forum.settings.line_disconnect_button`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.forum.settings.line_disconnect_button%22)

> Disconnect LINE

```diff
+Katkesta LINE ühendus
```

#### [`tapao-line-notification.forum.settings.line_disconnect_confirm`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.forum.settings.line_disconnect_confirm%22)

> Are you sure you want to disconnect your LINE account?

```diff
+Oled sa kindel, et soovid oma LINE konto ühenduse katkestada?
```

#### [`tapao-line-notification.forum.settings.line_error`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.forum.settings.line_error%22)

> Failed to connect LINE: {error}

```diff
+LINE-ga ühendumine ebaõnnestus: {error}
```

#### [`tapao-line-notification.forum.settings.line_section_heading`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.forum.settings.line_section_heading%22)

> LINE Notification

```diff
+LINE teavitused
```

#### [`tapao-line-notification.lib.line_message.connection_success_alt_text`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.lib.line_message.connection_success_alt_text%22)

> ✅ LINE account connected to {forum}

```diff
+✅ LINE konto ühendatud foorumiga {forum}
```

#### [`tapao-line-notification.lib.line_message.connection_success_feature_like`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.lib.line_message.connection_success_feature_like%22)

> ❤️ Likes your post

```diff
+❤️ Meeldis sinu postitus
```

#### [`tapao-line-notification.lib.line_message.connection_success_feature_mention`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.lib.line_message.connection_success_feature_mention%22)

> 💬 Mentions your post

```diff
+💬 Mainis sinu postitust
```

#### [`tapao-line-notification.lib.line_message.connection_success_feature_new_post`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.lib.line_message.connection_success_feature_new_post%22)

> 🔔 Posts in a discussion you follow

```diff
+🔔 Postitused vestluses, mida sa jälgid
```

#### [`tapao-line-notification.lib.line_message.connection_success_feature_user_mention`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.lib.line_message.connection_success_feature_user_mention%22)

> 📣 Mentions you

```diff
+📣 Mainis sind
```

#### [`tapao-line-notification.lib.line_message.connection_success_greeting`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.lib.line_message.connection_success_greeting%22)

> Hello!

```diff
+Tere!
```

#### [`tapao-line-notification.lib.line_message.connection_success_greeting_name`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.lib.line_message.connection_success_greeting_name%22)

> Hello {name}!

```diff
+Tere {name}!
```

#### [`tapao-line-notification.lib.line_message.connection_success_header`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.lib.line_message.connection_success_header%22)

> ✅ Connection Successful

```diff
+✅ Ühendatud
```

#### [`tapao-line-notification.lib.line_message.connection_success_open_forum`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.lib.line_message.connection_success_open_forum%22)

> Open {forum}

```diff
+Ava {forum}
```

#### [`tapao-line-notification.lib.line_message.connection_success_settings_hint`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.lib.line_message.connection_success_settings_hint%22)

> You can manage your notification preferences in the forum Settings page.

```diff
+Võid hallata oma teavituste eelistusi oma foorumi seadete lehel.
```

#### [`tapao-line-notification.lib.line_message.fallback_title`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.lib.line_message.fallback_title%22)

> New Notification

```diff
+Uus teavitus
```

#### [`tapao-line-notification.lib.line_message.notification_default`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.lib.line_message.notification_default%22)

> 🔔 New notification from {forum}

```diff
+🔔 Uus teavitus foorumist {forum}
```

#### [`tapao-line-notification.lib.line_message.notification_newPost`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.lib.line_message.notification_newPost%22)

> 🔔 New post in a discussion you follow

```diff
+🔔 Uus postitus vestluses, mida sa jälgid
```

#### [`tapao-line-notification.lib.line_message.notification_postLiked`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.lib.line_message.notification_postLiked%22)

> ❤️ Someone liked your post

```diff
+❤️ Kellelegi meeldis sinu postitus
```

#### [`tapao-line-notification.lib.line_message.notification_postMentioned`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.lib.line_message.notification_postMentioned%22)

> 💬 Someone mentioned your post

```diff
+💬 Keegi mainis sinu postitust
```

#### [`tapao-line-notification.lib.line_message.notification_privateDiscussion`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.lib.line_message.notification_privateDiscussion%22)

> ✉️ You received a private message

```diff
+✉️ Said uue privaatsõnumi
```

#### [`tapao-line-notification.lib.line_message.notification_userMentioned`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.lib.line_message.notification_userMentioned%22)

> 📣 Someone mentioned you

```diff
+📣 Keegi mainis sind
```

#### [`tapao-line-notification.lib.line_message.view_post_button`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.lib.line_message.view_post_button%22)

> View Post

```diff
+Vaata postitust
```

#### [`tapao-line-notification.lib.notification.line_driver_label`](https://weblate.rob006.net/translate/flarum2/tapao-line-notification/et/?q=context%3A%3D%22tapao-line-notification.lib.notification.line_driver_label%22)

> LINE

```diff
+LINE
```


### `vlssu-cravatar` (missing)

#### [`vlssu-flarum-cravatar.forum.settings.use-cravatar`](https://weblate.rob006.net/translate/flarum2/vlssu-cravatar/et/?q=context%3A%3D%22vlssu-flarum-cravatar.forum.settings.use-cravatar%22)

> Use Cravatar avatar

```diff
+Kasuta Cravatari avatari
```

#### [`vlssu-flarum-cravatar.forum.settings.use-uploaded`](https://weblate.rob006.net/translate/flarum2/vlssu-cravatar/et/?q=context%3A%3D%22vlssu-flarum-cravatar.forum.settings.use-uploaded%22)

> Use uploaded avatar

```diff
+Kasuta üles laaditud avatari
```


### `yippy-auth-ldap` (missing)

#### [`yippy-auth-ldap.admin.settings.display_detailed_error`](https://weblate.rob006.net/translate/flarum2/yippy-auth-ldap/et/?q=context%3A%3D%22yippy-auth-ldap.admin.settings.display_detailed_error%22)

> Display detailed LDAP errors for failed login attempts

```diff
+Näita üksikasjalikke LDAP veateateid ebaõnnestunud sisselogimiskatsete kohta
```

#### [`yippy-auth-ldap.admin.settings.domains.data.admin_password_help`](https://weblate.rob006.net/translate/flarum2/yippy-auth-ldap/et/?q=context%3A%3D%22yippy-auth-ldap.admin.settings.domains.data.admin_password_help%22)

> Leave empty for anonymous binding

```diff
+Jäta tühjaks kui soovid kasutada anonüümseid sidumisi
```

#### [`yippy-auth-ldap.admin.settings.domains.data.is_enabled`](https://weblate.rob006.net/translate/flarum2/yippy-auth-ldap/et/?q=context%3A%3D%22yippy-auth-ldap.admin.settings.domains.data.is_enabled%22)

> Enable LDAP Server

```diff
+Lülita LDAP server sisse
```

#### [`yippy-auth-ldap.admin.settings.domains.data.permission_groups`](https://weblate.rob006.net/translate/flarum2/yippy-auth-ldap/et/?q=context%3A%3D%22yippy-auth-ldap.admin.settings.domains.data.permission_groups%22)

> Assign specific Permissions

```diff
+Määra konkreetsed õigused
```

#### [`yippy-auth-ldap.admin.settings.domains.data.permission_groups_help`](https://weblate.rob006.net/translate/flarum2/yippy-auth-ldap/et/?q=context%3A%3D%22yippy-auth-ldap.admin.settings.domains.data.permission_groups_help%22)

> This is applied upon registration

```diff
+Seda rakendatakse liitumisel
```

#### [`yippy-auth-ldap.admin.settings.domains.is_enabled.disabled`](https://weblate.rob006.net/translate/flarum2/yippy-auth-ldap/et/?q=context%3A%3D%22yippy-auth-ldap.admin.settings.domains.is_enabled.disabled%22)

> Disabled

```diff
+Välja lülitatud
```

#### [`yippy-auth-ldap.admin.settings.domains.is_enabled.enabled`](https://weblate.rob006.net/translate/flarum2/yippy-auth-ldap/et/?q=context%3A%3D%22yippy-auth-ldap.admin.settings.domains.is_enabled.enabled%22)

> Enable

```diff
+Lülita sisse
```

<!-- {% endraw %} -->
