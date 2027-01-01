# German (formal) inherited translations differences

Translations for German (formal) (`de@formal`) are inherited from Flarum 1.x, but they can be adjusted
independently after inheritance. This page lists all strings which have the same source string on both
sides, but do not match between them: **13** are translated differently and **66** are
translated only in `de@formal`. Altogether they cover **10** components.

<!-- {% raw %} -->


## Contents

| Component | Different translations | Missing translations |
| --- | --- | --- |
| `datlechin-passkey` | 0 | [10](#datlechin-passkey-missing) |
| `flarum-extension-manager` | [1](#flarum-extension-manager) | 0 |
| `fof-drafts` | [2](#fof-drafts) | 0 |
| `fof-upload` | [2](#fof-upload) | 0 |
| `fof-username-request` | 0 | [5](#fof-username-request-missing) |
| `forumfortress-flarum` | [2](#forumfortress-flarum) | [10](#forumfortress-flarum-missing) |
| `huseyinfiliz-bump` | 0 | [5](#huseyinfiliz-bump-missing) |
| `huseyinfiliz-pickem` | [4](#huseyinfiliz-pickem) | [36](#huseyinfiliz-pickem-missing) |
| `ianm-follow-users` | [1](#ianm-follow-users) | 0 |
| `ianm-syndication` | [1](#ianm-syndication) | 0 |


## Different translations

Each entry contains the English source string, followed by a diff between the translation from Flarum 1.x (`-` line) and the translation from `de@formal` (`+` line). Changed words are additionally marked as <del>removed</del> and <ins>added</ins> below the diff.


### `flarum-extension-manager`

#### [`flarum-extension-manager.admin.updater.check_for_updates`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/de@formal/?q=context%3A%3D%22flarum-extension-manager.admin.updater.check_for_updates%22)

> Check for updates

```diff
-Nach Updates suchen
+Nach Aktualisierungen suchen
```

Nach <del>Updates</del><ins>Aktualisierungen</ins> suchen


### `fof-drafts`

#### [`fof-drafts.forum.dropdown.schedule_button`](https://weblate.rob006.net/translate/flarum2/fof-drafts/de@formal/?q=context%3A%3D%22fof-drafts.forum.dropdown.schedule_button%22)

> =&gt; fof-drafts.ref.schedule\_draft

```diff
-Entwurf planen
+=> fof-drafts.ref.schedule_draft
```

#### [`fof-drafts.forum.schedule_draft_modal.title`](https://weblate.rob006.net/translate/flarum2/fof-drafts/de@formal/?q=context%3A%3D%22fof-drafts.forum.schedule_draft_modal.title%22)

> =&gt; fof-drafts.ref.schedule\_draft

```diff
-Entwurf planen
+=> fof-drafts.ref.schedule_draft
```


### `fof-upload`

#### [`fof-upload.lib.file_list.hide_shared_file.btn_a11y_label_hide`](https://weblate.rob006.net/translate/flarum2/fof-upload/de@formal/?q=context%3A%3D%22fof-upload.lib.file_list.hide_shared_file.btn_a11y_label_hide%22)

> Make "{fileName}" private (no public URL)

```diff
-Mach „{fileName}“ privat (keine öffentliche URL)
+„{fileName}“ privat stellen (keine öffentliche URL)
```

<del>Mach </del>„{fileName}“ privat<ins> stellen</ins> (keine öffentliche URL)

#### [`fof-upload.lib.file_list.hide_shared_file.btn_a11y_label_show`](https://weblate.rob006.net/translate/flarum2/fof-upload/de@formal/?q=context%3A%3D%22fof-upload.lib.file_list.hide_shared_file.btn_a11y_label_show%22)

> Make "{fileName}" public (with public URL)

```diff
-Mach „{fileName}“ öffentlich (mit öffentlicher URL)
+„{fileName}“ öffentlich stellen (mit öffentlicher URL)
```

<del>Mach </del>„{fileName}“ öffentlich<ins> stellen</ins> (mit öffentlicher URL)


### `forumfortress-flarum`

#### [`forumfortress-flarum.admin.dashboard.portal_login`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de@formal/?q=context%3A%3D%22forumfortress-flarum.admin.dashboard.portal_login%22)

> Open Forum Fortress portal ↗

```diff
-Forum Fortress öffnen
+Forum Fortress Portal öffnen ↗
```

Forum Fortress <ins>Portal </ins>öffnen<ins> ↗</ins>

#### [`forumfortress-flarum.admin.dashboard.register_success`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de@formal/?q=context%3A%3D%22forumfortress-flarum.admin.dashboard.register_success%22)

> Registration request processed. Refresh account status to confirm registration.

```diff
-Seitenregistrierung abgeschlossen.
+Die Registrierungsanfrage wurde bearbeitet. Aktualisiere den Kontostatus, um die Registrierung zu bestätigen.
```


### `huseyinfiliz-pickem`

#### [`huseyinfiliz-pickem.lib.common.pick`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.common.pick%22)

> Pick

```diff
-Auswahl
+Tipp
```

#### [`huseyinfiliz-pickem.lib.common.vs`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.common.vs%22)

> vs

```diff
-gegen
+gg
```

#### [`huseyinfiliz-pickem.lib.nav.my_picks`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.nav.my_picks%22)

> My Picks

```diff
-Meine Auswahl
+Meine Tipps
```

Meine <del>Auswahl</del><ins>Tipps</ins>

#### [`huseyinfiliz-pickem.lib.status.finished`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.status.finished%22)

> Finished

```diff
-Abgeschlossen
+Beendet
```


### `ianm-follow-users`

#### [`ianm-follow-users.admin.settings.stats-on-profile-label`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/de@formal/?q=context%3A%3D%22ianm-follow-users.admin.settings.stats-on-profile-label%22)

> Show follower and following counts on user profiles

```diff
-Zahlen für Follower und Gefolgte Benutzer auf Nutzerprofilen anzeigen
+Zahlen für Follower und Gefolgte Benutzer auf Benutzerprofilen anzeigen
```

Zahlen für Follower und Gefolgte Benutzer auf <del>Nutzerprofilen</del><ins>Benutzerprofilen</ins> anzeigen


### `ianm-syndication`

#### [`ianm-syndication.admin.settings.forum-link-format.help`](https://weblate.rob006.net/translate/flarum2/ianm-syndication/de@formal/?q=context%3A%3D%22ianm-syndication.admin.settings.forum-link-format.help%22)

> The format (Atom or RSS) of the feeds advertised to browsers and feed readers, and of the feed icons when they are shown.

```diff
-Wähle aus, welches Format (Atom oder RSS) für die im Forum angezeigten Links verwendet werden soll.
+Das Format (Atom oder RSS) der Feeds, die in Browsern und Feed-Readern angezeigt werden, sowie der Feed-Symbole, wenn diese eingeblendet werden.
```

<del>Wähle aus, welches</del><ins>Das</ins> Format (Atom oder RSS) <del>für</del><ins>der Feeds,</ins> die <del>im</del><ins>in</ins> <del>Forum</del><ins>Browsern</ins> <del>angezeigten</del><ins>und</ins> <del>Links</del><ins>Feed-Readern</ins> <del>verwendet</del><ins>angezeigt</ins> <del>werden</del><ins>werden,</ins> <del>soll.</del><ins>sowie der Feed-Symbole, wenn diese eingeblendet werden.</ins>


## Missing translations

These strings are translated only in `de@formal`, so there is nothing to inherit from Flarum 1.x - they could be used to fill the gaps there. Each entry contains the English source string, followed by the translation available only in `de@formal`.


### `datlechin-passkey` (missing)

#### [`datlechin-passkey.email.password_changed.body`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/de@formal/?q=context%3A%3D%22datlechin-passkey.email.password_changed.body%22)

> Hi {username},
>
> The password for your account on {forum} was changed. Changing it does not remove passkeys: {count, plural, one {# passkey} other {# passkeys}} can still sign in.
>
> If you changed it because someone else had access, revoke any passkey you don't recognise:
> {url}
>
> {forum}
>

```diff
+Hallo {username},
+
+Das Passwort für dein Konto bei {forum} wurde geändert. Durch die Änderung werden die Passkeys nicht gelöscht: {count, plural, one {# passkey} other {# Passkeys}} können sich weiterhin anmelden.
+
+Falls du das Passwort geändert hast, weil jemand anderes Zugriff hatte, widerrufe alle Passkeys, die du nicht kennst:
+{url}
+
+{forum}
+
```

#### [`datlechin-passkey.email.password_changed.subject`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/de@formal/?q=context%3A%3D%22datlechin-passkey.email.password_changed.subject%22)

> Review the passkeys on your {forum} account

```diff
+Passkeys auf deinem Konto bei {forum} überprüfen
```

#### [`datlechin-passkey.email.registered.body`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/de@formal/?q=context%3A%3D%22datlechin-passkey.email.registered.body%22)

> Hi {username},
>
> The passkey "{device}" was just added to your account on {forum}. It can be used to sign in without your password.
>
> If this wasn't you, revoke it and log out of all sessions on your security page, then reset your password:
> {url}
>
> {forum}
>

```diff
+Hallo {username},
+
+Der Passkey „{device}“ wurde soeben zu deinem Konto bei {forum} hinzugefügt. Damit kannst du dich ohne Passwort anmelden.
+
+Falls du dies nicht selbst veranlasst hast, widerrufe den Passkey und melde dich auf deiner Sicherheitsseite von allen Sitzungen ab. Setze anschließend dein Passwort zurück:
+{url}
+
+{forum}
+
```

#### [`datlechin-passkey.email.registered.subject`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/de@formal/?q=context%3A%3D%22datlechin-passkey.email.registered.subject%22)

> A passkey was added to your {forum} account

```diff
+Ein Passkey wurde deinem Konto bei {forum} hinzugefügt
```

#### [`datlechin-passkey.forum.settings.add_modal.confirm_no_password_text`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/de@formal/?q=context%3A%3D%22datlechin-passkey.forum.settings.add_modal.confirm_no_password_text%22)

> No password? Log out, log back in, then add the passkey.

```diff
+Kein Passwort? Melde dich ab, melde dich erneut an und füge dann den Passkey hinzu.
```

#### [`datlechin-passkey.forum.settings.add_modal.confirm_passkey_button`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/de@formal/?q=context%3A%3D%22datlechin-passkey.forum.settings.add_modal.confirm_passkey_button%22)

> Use an existing passkey

```diff
+Vorhandenen Passkey verwenden
```

#### [`datlechin-passkey.forum.settings.add_modal.confirm_password_button`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/de@formal/?q=context%3A%3D%22datlechin-passkey.forum.settings.add_modal.confirm_password_button%22)

> Confirm

```diff
+Bestätigen
```

#### [`datlechin-passkey.forum.settings.add_modal.confirm_password_placeholder`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/de@formal/?q=context%3A%3D%22datlechin-passkey.forum.settings.add_modal.confirm_password_placeholder%22)

> Current password

```diff
+Aktuelles Passwort
```

#### [`datlechin-passkey.forum.settings.add_modal.confirm_text`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/de@formal/?q=context%3A%3D%22datlechin-passkey.forum.settings.add_modal.confirm_text%22)

> You logged in a while ago. Confirm it's you before adding a passkey.

```diff
+Du hast dich vor zu langer Zeit angemeldet. Bitte bestätige, dass du es wirklich bist, bevor du ein Passwort hinzufügst.
```

#### [`datlechin-passkey.forum.settings.add_modal.incorrect_password_message`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/de@formal/?q=context%3A%3D%22datlechin-passkey.forum.settings.add_modal.incorrect_password_message%22)

> The password you entered is incorrect.

```diff
+Das eingegebene Passwort ist falsch.
```


### `fof-username-request` (missing)

#### [`flarum-gdpr.lib.data.usernamerequests.anonymize_description`](https://weblate.rob006.net/translate/flarum2/fof-username-request/de@formal/?q=context%3A%3D%22flarum-gdpr.lib.data.usernamerequests.anonymize_description%22)

> Your username and nickname requests are deleted, including those already decided.

```diff
+Deine Anträge auf Benutzernamen und Spitznamen wurden gelöscht, einschließlich derjenigen, über die bereits entschieden wurde.
```

#### [`flarum-gdpr.lib.data.usernamerequests.delete_description`](https://weblate.rob006.net/translate/flarum2/fof-username-request/de@formal/?q=context%3A%3D%22flarum-gdpr.lib.data.usernamerequests.delete_description%22)

> =&gt; flarum-gdpr.lib.data.usernamerequests.anonymize\_description

```diff
+=> flarum-gdpr.lib.data.usernamerequests.anonymize_description
```

#### [`flarum-gdpr.lib.data.usernamerequests.export_description`](https://weblate.rob006.net/translate/flarum2/fof-username-request/de@formal/?q=context%3A%3D%22flarum-gdpr.lib.data.usernamerequests.export_description%22)

> Your username and nickname change requests, with the decision and its reason.

```diff
+Deine Anträge auf Änderung des Benutzernamens und des Spitznamens sowie die Entscheidung und deren Begründung.
```

#### [`fof-username-request.api.account_anonymized`](https://weblate.rob006.net/translate/flarum2/fof-username-request/de@formal/?q=context%3A%3D%22fof-username-request.api.account_anonymized%22)

> This account has been anonymized, so its name can't be changed.

```diff
+Dieses Konto wurde anonymisiert, daher kann sein Name nicht geändert werden.
```

#### [`fof-username-request.forum.pending_requests.outdated_message`](https://weblate.rob006.net/translate/flarum2/fof-username-request/de@formal/?q=context%3A%3D%22fof-username-request.forum.pending_requests.outdated_message%22)

> This request was changed, withdrawn or already decided, so your decision wasn't saved. The list has been updated.

```diff
+Dieser Antrag wurde geändert, zurückgezogen oder bereits entschieden, sodass deine Entscheidung nicht gespeichert wurde. Die Liste wurde aktualisiert.
```


### `forumfortress-flarum` (missing)

#### [`forumfortress-flarum.admin.dashboard.disabled`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de@formal/?q=context%3A%3D%22forumfortress-flarum.admin.dashboard.disabled%22)

> Disabled

```diff
+Deaktiviert
```

#### [`forumfortress-flarum.admin.dashboard.limited`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de@formal/?q=context%3A%3D%22forumfortress-flarum.admin.dashboard.limited%22)

> Limited

```diff
+Eingeschränkt
```

#### [`forumfortress-flarum.admin.dashboard.setup_required`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de@formal/?q=context%3A%3D%22forumfortress-flarum.admin.dashboard.setup_required%22)

> Setup required

```diff
+Einrichtung erforderlich
```

#### [`forumfortress-flarum.admin.settings.add_detected_proxy`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de@formal/?q=context%3A%3D%22forumfortress-flarum.admin.settings.add_detected_proxy%22)

> Add detected proxy

```diff
+Erkannten Proxy hinzufügen
```

#### [`forumfortress-flarum.admin.settings.advanced_proxy_settings`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de@formal/?q=context%3A%3D%22forumfortress-flarum.admin.settings.advanced_proxy_settings%22)

> Advanced reverse proxy settings

```diff
+Erweiterte Einstellungen für Reverse-Proxy
```

#### [`forumfortress-flarum.admin.settings.forwarded_ip_header_help`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de@formal/?q=context%3A%3D%22forumfortress-flarum.admin.settings.forwarded_ip_header_help%22)

> With trusted proxies configured, select the header your proxy sets. Automatic detection tries X-Forwarded-For, Forwarded, X-Real-IP, CF-Connecting-IP and True-Client-IP in that order. Configure the proxy to replace incoming values or append the verified peer for list headers.

```diff
+Nachdem du vertrauenswürdige Proxys konfiguriert hast, wählst du den Header aus, den dein Proxy setzt. Bei der automatischen Erkennung werden nacheinander die Header „X-Forwarded-For“, „Forwarded“, „X-Real-IP“, „CF-Connecting-IP“ und „True-Client-IP“ geprüft. Konfiguriere den Proxy so, dass eingehende Werte ersetzt oder bei Listen-Headern der verifizierte Peer angehängt wird.
```

#### [`forumfortress-flarum.admin.settings.forwarded_ip_header_label`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de@formal/?q=context%3A%3D%22forumfortress-flarum.admin.settings.forwarded_ip_header_label%22)

> Forwarded client IP header

```diff
+IP-Header des weitergeleiteten Clients
```

#### [`forumfortress-flarum.admin.settings.proxy_hint`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de@formal/?q=context%3A%3D%22forumfortress-flarum.admin.settings.proxy_hint%22)

> This connection came from {address} with {header}. Add this address if it belongs to a proxy you control.

```diff
+Diese Verbindung stammt von {address} mit {header}. Füge diese Adresse hinzu, wenn sie zu einem Proxy gehört, den du verwaltest.
```

#### [`forumfortress-flarum.admin.settings.trusted_proxies_help`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de@formal/?q=context%3A%3D%22forumfortress-flarum.admin.settings.trusted_proxies_help%22)

> Enter the IP addresses or CIDR ranges of your trusted proxies, separated by commas. With the default header selection and this field blank, Forum Fortress checks supported headers when the connection comes from a local or reserved address.

```diff
+Gib die IP-Adressen oder CIDR-Bereiche deiner vertrauenswürdigen Proxys durch Kommas getrennt ein. Bei der Standardauswahl für Header und einem leeren Feld überprüft Forum Fortress die unterstützten Header, wenn die Verbindung von einer lokalen oder reservierten Adresse stammt.
```

#### [`forumfortress-flarum.admin.settings.trusted_proxies_label`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de@formal/?q=context%3A%3D%22forumfortress-flarum.admin.settings.trusted_proxies_label%22)

> Trusted reverse proxies

```diff
+Vertrauenswürdige Reverse-Proxys
```


### `huseyinfiliz-bump` (missing)

#### [`huseyinfiliz-bump.admin.absorber_tags_label`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/de@formal/?q=context%3A%3D%22huseyinfiliz-bump.admin.absorber_tags_label%22)

> Apply to Tags

```diff
+Auf Tags anwenden
```

#### [`huseyinfiliz-bump.admin.manual_cooldown_help`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/de@formal/?q=context%3A%3D%22huseyinfiliz-bump.admin.manual_cooldown_help%22)

> Time users must wait between bumps on the same discussion. Set to -1 to disable bumps, 0 for no cooldown, or a positive number for hours. For example, 24 means users can bump once per day.

```diff
+Zeit, die Nutzer zwischen einzelnen „Bumps“ in derselben Diskussion warten müssen. Setze den Wert auf -1, um „Bumps“ zu deaktivieren, auf 0 für keine Wartezeit oder auf eine positive Zahl für die Anzahl der Stunden. Beispielsweise bedeutet 24, dass Nutzer einmal pro Tag einen „Bump“ einsetzen können.
```

#### [`huseyinfiliz-bump.admin.manual_cooldown_label`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/de@formal/?q=context%3A%3D%22huseyinfiliz-bump.admin.manual_cooldown_label%22)

> Cooldown Period (Hours)

```diff
+Abklingdauer (Stunden)
```

#### [`huseyinfiliz-bump.admin.settings.section_bypass`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/de@formal/?q=context%3A%3D%22huseyinfiliz-bump.admin.settings.section_bypass%22)

> Bypass &amp; Moderation Settings

```diff
+Umgehung & Moderationseinstellungen
```

#### [`huseyinfiliz-bump.admin.tabs.group_overrides`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-bump/de@formal/?q=context%3A%3D%22huseyinfiliz-bump.admin.tabs.group_overrides%22)

> Group Overrides

```diff
+Gruppen-Ausnahmen
```


### `huseyinfiliz-pickem` (missing)

#### [`huseyinfiliz-pickem.admin.permissions.make_picks`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.admin.permissions.make_picks%22)

> Make picks

```diff
+Tipps abgeben
```

#### [`huseyinfiliz-pickem.admin.permissions.manage`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.admin.permissions.manage%22)

> Manage pick'em system

```diff
+Tippsystem verwalten
```

#### [`huseyinfiliz-pickem.admin.permissions.view_page`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.admin.permissions.view_page%22)

> View Pick'em page

```diff
+Pick'em-Seite anzeigen
```

#### [`huseyinfiliz-pickem.admin.settings.recalc_btn`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.admin.settings.recalc_btn%22)

> Recalculate Scores

```diff
+Punkte neu berechnen
```

#### [`huseyinfiliz-pickem.admin.settings.recalc_confirm`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.admin.settings.recalc_confirm%22)

> Are you sure? This process runs in the background.

```diff
+Bist du dir sicher? Dieser Vorgang wird im Hintergrund ausgeführt.
```

#### [`huseyinfiliz-pickem.admin.settings.recalc_help`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.admin.settings.recalc_help%22)

> Recalculates all scores based on match results. Runs in background.

```diff
+Berechnet alle Punktestände auf Grundlage der Spielergebnisse neu. Wird im Hintergrund ausgeführt.
```

#### [`huseyinfiliz-pickem.admin.settings.recalc_queued`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.admin.settings.recalc_queued%22)

> Recalculation queued.

```diff
+Neuberechnung in die Warteschlange eingereiht.
```

#### [`huseyinfiliz-pickem.admin.settings.reverse_display_help`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.admin.settings.reverse_display_help%22)

> If enabled, Away team will be shown on the left (or top) and Home team on the right (or bottom). Matches US sports format (Away @ Home).

```diff
+Wenn aktiviert, wird die Auswärtsmannschaft links (bzw. oben) und die Heimmannschaft rechts (bzw. unten) angezeigt. Entspricht dem US-amerikanischen Sportformat (Auswärtsmannschaft @ Heimmannschaft).
```

#### [`huseyinfiliz-pickem.admin.settings.reverse_display_label`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.admin.settings.reverse_display_label%22)

> Reverse Home/Away Display

```diff
+Heim/Auswärts Reihenfolge umkehren
```

#### [`huseyinfiliz-pickem.forum.notification`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.forum.notification%22)

> Result: {home} {hScore} - {aScore} {away}

```diff
+Ergebnis: {home} {hScore} - {aScore} {away}
```

#### [`huseyinfiliz-pickem.forum.picks.your_pick`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.forum.picks.your_pick%22)

> Your Pick

```diff
+Dein Tipp
```

#### [`huseyinfiliz-pickem.lib.filters.newest`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.filters.newest%22)

> Newest First

```diff
+Neueste zuerst
```

#### [`huseyinfiliz-pickem.lib.filters.oldest`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.filters.oldest%22)

> Oldest First

```diff
+Älteste zuerst
```

#### [`huseyinfiliz-pickem.lib.filters.reset`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.filters.reset%22)

> Reset Filters

```diff
+Filter zurücksetzen
```

#### [`huseyinfiliz-pickem.lib.filters.sort`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.filters.sort%22)

> Sort

```diff
+Sortieren
```

#### [`huseyinfiliz-pickem.lib.form.allow_draw`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.form.allow_draw%22)

> Allow Draw

```diff
+Unentschieden möglich
```

#### [`huseyinfiliz-pickem.lib.form.away_score`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.form.away_score%22)

> Away Score

```diff
+Gastpunkte
```

#### [`huseyinfiliz-pickem.lib.form.home_score`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.form.home_score%22)

> Home Score

```diff
+Heimpunkte
```

#### [`huseyinfiliz-pickem.lib.form.no_week`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.form.no_week%22)

> No Week

```diff
+Keine Woche
```

#### [`huseyinfiliz-pickem.lib.form.search_team`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.form.search_team%22)

> Search Team...

```diff
+Team suchen...
```

#### [`huseyinfiliz-pickem.lib.messages.delete_confirm`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.messages.delete_confirm%22)

> Are you sure you want to delete this?

```diff
+Möchtest du das wirklich löschen?
```

#### [`huseyinfiliz-pickem.lib.messages.deleted`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.messages.deleted%22)

> Deleted successfully.

```diff
+Erfolgreich gelöscht.
```

#### [`huseyinfiliz-pickem.lib.messages.in_use`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.messages.in_use%22)

> Cannot delete because this item is in use.

```diff
+Kann nicht gelöscht werden, da dieses Element bereits verwendet wird.
```

#### [`huseyinfiliz-pickem.lib.messages.invalid_outcome`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.messages.invalid_outcome%22)

> Invalid selection.

```diff
+Ungültige Auswahl.
```

#### [`huseyinfiliz-pickem.lib.messages.login_required`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.messages.login_required%22)

> Please login to play.

```diff
+Anmelden, um mitzuspielen.
```

#### [`huseyinfiliz-pickem.lib.messages.no_data`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.messages.no_data%22)

> It looks like there is nothing here.

```diff
+Es gibt noch keine Einträge hier.
```

#### [`huseyinfiliz-pickem.lib.messages.no_matches`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.messages.no_matches%22)

> No matches found.

```diff
+Keine Treffer gefunden.
```

#### [`huseyinfiliz-pickem.lib.messages.result_saved`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.messages.result_saved%22)

> Result saved successfully.

```diff
+Ergebnis erfolgreich gespeichert.
```

#### [`huseyinfiliz-pickem.lib.messages.same_team`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.messages.same_team%22)

> Teams must be different.

```diff
+Teams müssen unterschiedlich sein.
```

#### [`huseyinfiliz-pickem.lib.messages.saved`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.messages.saved%22)

> Saved successfully.

```diff
+Erfolgreich gespeichert.
```

#### [`huseyinfiliz-pickem.lib.messages.scores_required`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.messages.scores_required%22)

> Enter both scores.

```diff
+Beide Punkte eingeben.
```

#### [`huseyinfiliz-pickem.lib.messages.slug_unique`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.messages.slug_unique%22)

> Slug is already taken.

```diff
+Slug bereits vergeben.
```

#### [`huseyinfiliz-pickem.lib.pagination.page_info`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.pagination.page_info%22)

> Page {current} of {total}

```diff
+Seite {current} von {total}
```

#### [`huseyinfiliz-pickem.lib.time.days_remaining`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.time.days_remaining%22)

> {days}d remaining

```diff
+{days} d verbleibend
```

#### [`huseyinfiliz-pickem.lib.time.hours_remaining`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.time.hours_remaining%22)

> {hours}h {minutes}m remaining

```diff
+{hours} h {minutes} m verbleibend
```

#### [`huseyinfiliz-pickem.lib.time.minutes_remaining`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-pickem/de@formal/?q=context%3A%3D%22huseyinfiliz-pickem.lib.time.minutes_remaining%22)

> {minutes}m remaining

```diff
+{minutes} m verbleibend
```

<!-- {% endraw %} -->
