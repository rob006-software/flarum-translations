# German inherited translations differences

Translations for German (`de`) are inherited from Flarum 1.x, but they can be adjusted
independently after inheritance. This page lists all strings which have the same source string on both
sides, but do not match between them: **9** are translated differently and **25** are
translated only in `de`. Altogether they cover **8** components.

<!-- {% raw %} -->


## Contents

| Component | Different translations | Missing translations |
| --- | --- | --- |
| `core` | [1](#core) | 0 |
| `datlechin-passkey` | 0 | [10](#datlechin-passkey-missing) |
| `fof-drafts` | [2](#fof-drafts) | 0 |
| `fof-upload` | [2](#fof-upload) | 0 |
| `fof-username-request` | 0 | [5](#fof-username-request-missing) |
| `forumfortress-flarum` | [2](#forumfortress-flarum) | [10](#forumfortress-flarum-missing) |
| `ianm-follow-users` | [1](#ianm-follow-users) | 0 |
| `ianm-syndication` | [1](#ianm-syndication) | 0 |


## Different translations

Each entry contains the English source string, followed by a diff between the translation from Flarum 1.x (`-` line) and the translation from `de` (`+` line). Changed words are additionally marked as <del>removed</del> and <ins>added</ins> below the diff.


### `core`

#### [`core.admin.basics.slug_driver_text`](https://weblate.rob006.net/translate/flarum2/core/de/?q=context%3A%3D%22core.admin.basics.slug_driver_text%22)

> Select a driver to be used for slugging this model.

```diff
-Wähle den Treiber, welcher die Foren-URLs mit einem "Slug" ausstattet.
+Wähle den Treiber, welcher die Foren-URLs mit einem „Slug“ ausstattet.
```

Wähle den Treiber, welcher die Foren-URLs mit einem <del>"Slug"</del><ins>„Slug“</ins> ausstattet.


### `fof-drafts`

#### [`fof-drafts.forum.dropdown.schedule_button`](https://weblate.rob006.net/translate/flarum2/fof-drafts/de/?q=context%3A%3D%22fof-drafts.forum.dropdown.schedule_button%22)

> =&gt; fof-drafts.ref.schedule\_draft

```diff
-Entwurf planen
+=> fof-drafts.ref.schedule_draft
```

#### [`fof-drafts.forum.schedule_draft_modal.title`](https://weblate.rob006.net/translate/flarum2/fof-drafts/de/?q=context%3A%3D%22fof-drafts.forum.schedule_draft_modal.title%22)

> =&gt; fof-drafts.ref.schedule\_draft

```diff
-Entwurf planen
+=> fof-drafts.ref.schedule_draft
```


### `fof-upload`

#### [`fof-upload.lib.file_list.hide_shared_file.btn_a11y_label_hide`](https://weblate.rob006.net/translate/flarum2/fof-upload/de/?q=context%3A%3D%22fof-upload.lib.file_list.hide_shared_file.btn_a11y_label_hide%22)

> Make "{fileName}" private (no public URL)

```diff
-Mach „{fileName}“ privat (keine öffentliche URL)
+„{fileName}“ privat stellen (keine öffentliche URL)
```

<del>Mach </del>„{fileName}“ privat<ins> stellen</ins> (keine öffentliche URL)

#### [`fof-upload.lib.file_list.hide_shared_file.btn_a11y_label_show`](https://weblate.rob006.net/translate/flarum2/fof-upload/de/?q=context%3A%3D%22fof-upload.lib.file_list.hide_shared_file.btn_a11y_label_show%22)

> Make "{fileName}" public (with public URL)

```diff
-Mach „{fileName}“ öffentlich (mit öffentlicher URL)
+„{fileName}“ öffentlich stellen (mit öffentlicher URL)
```

<del>Mach </del>„{fileName}“ öffentlich<ins> stellen</ins> (mit öffentlicher URL)


### `forumfortress-flarum`

#### [`forumfortress-flarum.admin.dashboard.portal_login`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de/?q=context%3A%3D%22forumfortress-flarum.admin.dashboard.portal_login%22)

> Open Forum Fortress portal ↗

```diff
-Forum Fortress öffnen
+Forum Fortress Portal öffnen ↗
```

Forum Fortress <ins>Portal </ins>öffnen<ins> ↗</ins>

#### [`forumfortress-flarum.admin.dashboard.register_success`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de/?q=context%3A%3D%22forumfortress-flarum.admin.dashboard.register_success%22)

> Registration request processed. Refresh account status to confirm registration.

```diff
-Seitenregistrierung abgeschlossen.
+Die Registrierungsanfrage wurde bearbeitet. Aktualisiere den Kontostatus, um die Registrierung zu bestätigen.
```


### `ianm-follow-users`

#### [`ianm-follow-users.admin.settings.stats-on-profile-label`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/de/?q=context%3A%3D%22ianm-follow-users.admin.settings.stats-on-profile-label%22)

> Show follower and following counts on user profiles

```diff
-Zahlen für Follower und Gefolgte Benutzer auf Nutzerprofilen anzeigen
+Zahlen für Follower und Gefolgte Benutzer auf Benutzerprofilen anzeigen
```

Zahlen für Follower und Gefolgte Benutzer auf <del>Nutzerprofilen</del><ins>Benutzerprofilen</ins> anzeigen


### `ianm-syndication`

#### [`ianm-syndication.admin.settings.forum-link-format.help`](https://weblate.rob006.net/translate/flarum2/ianm-syndication/de/?q=context%3A%3D%22ianm-syndication.admin.settings.forum-link-format.help%22)

> The format (Atom or RSS) of the feeds advertised to browsers and feed readers, and of the feed icons when they are shown.

```diff
-Wähle aus, welches Format (Atom oder RSS) für die im Forum angezeigten Links verwendet werden soll.
+Das Format (Atom oder RSS) der Feeds, die in Browsern und Feed-Readern angezeigt werden, sowie der Feed-Symbole, wenn diese eingeblendet werden.
```

<del>Wähle aus, welches</del><ins>Das</ins> Format (Atom oder RSS) <del>für</del><ins>der Feeds,</ins> die <del>im</del><ins>in</ins> <del>Forum</del><ins>Browsern</ins> <del>angezeigten</del><ins>und</ins> <del>Links</del><ins>Feed-Readern</ins> <del>verwendet</del><ins>angezeigt</ins> <del>werden</del><ins>werden,</ins> <del>soll.</del><ins>sowie der Feed-Symbole, wenn diese eingeblendet werden.</ins>


## Missing translations

These strings are translated only in `de`, so there is nothing to inherit from Flarum 1.x - they could be used to fill the gaps there. Each entry contains the English source string, followed by the translation available only in `de`.


### `datlechin-passkey` (missing)

#### [`datlechin-passkey.email.password_changed.body`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/de/?q=context%3A%3D%22datlechin-passkey.email.password_changed.body%22)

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

#### [`datlechin-passkey.email.password_changed.subject`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/de/?q=context%3A%3D%22datlechin-passkey.email.password_changed.subject%22)

> Review the passkeys on your {forum} account

```diff
+Passkeys auf deinem Konto bei {forum} überprüfen
```

#### [`datlechin-passkey.email.registered.body`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/de/?q=context%3A%3D%22datlechin-passkey.email.registered.body%22)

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

#### [`datlechin-passkey.email.registered.subject`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/de/?q=context%3A%3D%22datlechin-passkey.email.registered.subject%22)

> A passkey was added to your {forum} account

```diff
+Ein Passkey wurde deinem Konto bei {forum} hinzugefügt
```

#### [`datlechin-passkey.forum.settings.add_modal.confirm_no_password_text`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/de/?q=context%3A%3D%22datlechin-passkey.forum.settings.add_modal.confirm_no_password_text%22)

> No password? Log out, log back in, then add the passkey.

```diff
+Kein Passwort? Melde dich ab, melde dich erneut an und füge dann den Passkey hinzu.
```

#### [`datlechin-passkey.forum.settings.add_modal.confirm_passkey_button`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/de/?q=context%3A%3D%22datlechin-passkey.forum.settings.add_modal.confirm_passkey_button%22)

> Use an existing passkey

```diff
+Vorhandenen Passkey verwenden
```

#### [`datlechin-passkey.forum.settings.add_modal.confirm_password_button`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/de/?q=context%3A%3D%22datlechin-passkey.forum.settings.add_modal.confirm_password_button%22)

> Confirm

```diff
+Bestätigen
```

#### [`datlechin-passkey.forum.settings.add_modal.confirm_password_placeholder`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/de/?q=context%3A%3D%22datlechin-passkey.forum.settings.add_modal.confirm_password_placeholder%22)

> Current password

```diff
+Aktuelles Passwort
```

#### [`datlechin-passkey.forum.settings.add_modal.confirm_text`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/de/?q=context%3A%3D%22datlechin-passkey.forum.settings.add_modal.confirm_text%22)

> You logged in a while ago. Confirm it's you before adding a passkey.

```diff
+Du hast dich vor zu langer Zeit angemeldet. Bitte bestätige, dass du es wirklich bist, bevor du ein Passwort hinzufügst.
```

#### [`datlechin-passkey.forum.settings.add_modal.incorrect_password_message`](https://weblate.rob006.net/translate/flarum2/datlechin-passkey/de/?q=context%3A%3D%22datlechin-passkey.forum.settings.add_modal.incorrect_password_message%22)

> The password you entered is incorrect.

```diff
+Das eingegebene Passwort ist falsch.
```


### `fof-username-request` (missing)

#### [`flarum-gdpr.lib.data.usernamerequests.anonymize_description`](https://weblate.rob006.net/translate/flarum2/fof-username-request/de/?q=context%3A%3D%22flarum-gdpr.lib.data.usernamerequests.anonymize_description%22)

> Your username and nickname requests are deleted, including those already decided.

```diff
+Deine Anträge auf Benutzernamen und Spitznamen wurden gelöscht, einschließlich derjenigen, über die bereits entschieden wurde.
```

#### [`flarum-gdpr.lib.data.usernamerequests.delete_description`](https://weblate.rob006.net/translate/flarum2/fof-username-request/de/?q=context%3A%3D%22flarum-gdpr.lib.data.usernamerequests.delete_description%22)

> =&gt; flarum-gdpr.lib.data.usernamerequests.anonymize\_description

```diff
+=> flarum-gdpr.lib.data.usernamerequests.anonymize_description
```

#### [`flarum-gdpr.lib.data.usernamerequests.export_description`](https://weblate.rob006.net/translate/flarum2/fof-username-request/de/?q=context%3A%3D%22flarum-gdpr.lib.data.usernamerequests.export_description%22)

> Your username and nickname change requests, with the decision and its reason.

```diff
+Deine Anträge auf Änderung des Benutzernamens und des Spitznamens sowie die Entscheidung und deren Begründung.
```

#### [`fof-username-request.api.account_anonymized`](https://weblate.rob006.net/translate/flarum2/fof-username-request/de/?q=context%3A%3D%22fof-username-request.api.account_anonymized%22)

> This account has been anonymized, so its name can't be changed.

```diff
+Dieses Konto wurde anonymisiert, daher kann sein Name nicht geändert werden.
```

#### [`fof-username-request.forum.pending_requests.outdated_message`](https://weblate.rob006.net/translate/flarum2/fof-username-request/de/?q=context%3A%3D%22fof-username-request.forum.pending_requests.outdated_message%22)

> This request was changed, withdrawn or already decided, so your decision wasn't saved. The list has been updated.

```diff
+Dieser Antrag wurde geändert, zurückgezogen oder bereits entschieden, sodass deine Entscheidung nicht gespeichert wurde. Die Liste wurde aktualisiert.
```


### `forumfortress-flarum` (missing)

#### [`forumfortress-flarum.admin.dashboard.disabled`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de/?q=context%3A%3D%22forumfortress-flarum.admin.dashboard.disabled%22)

> Disabled

```diff
+Deaktiviert
```

#### [`forumfortress-flarum.admin.dashboard.limited`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de/?q=context%3A%3D%22forumfortress-flarum.admin.dashboard.limited%22)

> Limited

```diff
+Eingeschränkt
```

#### [`forumfortress-flarum.admin.dashboard.setup_required`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de/?q=context%3A%3D%22forumfortress-flarum.admin.dashboard.setup_required%22)

> Setup required

```diff
+Einrichtung erforderlich
```

#### [`forumfortress-flarum.admin.settings.add_detected_proxy`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de/?q=context%3A%3D%22forumfortress-flarum.admin.settings.add_detected_proxy%22)

> Add detected proxy

```diff
+Erkannten Proxy hinzufügen
```

#### [`forumfortress-flarum.admin.settings.advanced_proxy_settings`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de/?q=context%3A%3D%22forumfortress-flarum.admin.settings.advanced_proxy_settings%22)

> Advanced reverse proxy settings

```diff
+Erweiterte Einstellungen für Reverse-Proxy
```

#### [`forumfortress-flarum.admin.settings.forwarded_ip_header_help`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de/?q=context%3A%3D%22forumfortress-flarum.admin.settings.forwarded_ip_header_help%22)

> With trusted proxies configured, select the header your proxy sets. Automatic detection tries X-Forwarded-For, Forwarded, X-Real-IP, CF-Connecting-IP and True-Client-IP in that order. Configure the proxy to replace incoming values or append the verified peer for list headers.

```diff
+Nachdem du vertrauenswürdige Proxys konfiguriert hast, wählst du den Header aus, den dein Proxy setzt. Bei der automatischen Erkennung werden nacheinander die Header „X-Forwarded-For“, „Forwarded“, „X-Real-IP“, „CF-Connecting-IP“ und „True-Client-IP“ geprüft. Konfiguriere den Proxy so, dass eingehende Werte ersetzt oder bei Listen-Headern der verifizierte Peer angehängt wird.
```

#### [`forumfortress-flarum.admin.settings.forwarded_ip_header_label`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de/?q=context%3A%3D%22forumfortress-flarum.admin.settings.forwarded_ip_header_label%22)

> Forwarded client IP header

```diff
+IP-Header des weitergeleiteten Clients
```

#### [`forumfortress-flarum.admin.settings.proxy_hint`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de/?q=context%3A%3D%22forumfortress-flarum.admin.settings.proxy_hint%22)

> This connection came from {address} with {header}. Add this address if it belongs to a proxy you control.

```diff
+Diese Verbindung stammt von {address} mit {header}. Füge diese Adresse hinzu, wenn sie zu einem Proxy gehört, den du verwaltest.
```

#### [`forumfortress-flarum.admin.settings.trusted_proxies_help`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de/?q=context%3A%3D%22forumfortress-flarum.admin.settings.trusted_proxies_help%22)

> Enter the IP addresses or CIDR ranges of your trusted proxies, separated by commas. With the default header selection and this field blank, Forum Fortress checks supported headers when the connection comes from a local or reserved address.

```diff
+Gib die IP-Adressen oder CIDR-Bereiche deiner vertrauenswürdigen Proxys durch Kommas getrennt ein. Bei der Standardauswahl für Header und einem leeren Feld überprüft Forum Fortress die unterstützten Header, wenn die Verbindung von einer lokalen oder reservierten Adresse stammt.
```

#### [`forumfortress-flarum.admin.settings.trusted_proxies_label`](https://weblate.rob006.net/translate/flarum2/forumfortress-flarum/de/?q=context%3A%3D%22forumfortress-flarum.admin.settings.trusted_proxies_label%22)

> Trusted reverse proxies

```diff
+Vertrauenswürdige Reverse-Proxys
```

<!-- {% endraw %} -->
