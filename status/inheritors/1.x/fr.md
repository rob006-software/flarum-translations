# French inherited translations differences

Translations for French (`fr`) are inherited from Flarum 1.x, but they can be adjusted
independently after inheritance. This page lists all strings which have the same source string on both
sides, but do not match between them: **1** are translated differently and **5** are
translated only in `fr`. Altogether they cover **2** components.

<!-- {% raw %} -->


## Contents

| Component | Different translations | Missing translations |
| --- | --- | --- |
| `fof-username-request` | 0 | [5](#fof-username-request-missing) |
| `ianm-syndication` | [1](#ianm-syndication) | 0 |


## Different translations

Each entry contains the English source string, followed by a diff between the translation from Flarum 1.x (`-` line) and the translation from `fr` (`+` line). Changed words are additionally marked as <del>removed</del> and <ins>added</ins> below the diff.


### `ianm-syndication`

#### [`ianm-syndication.admin.settings.forum-link-format.help`](https://weblate.rob006.net/translate/flarum2/ianm-syndication/fr/?q=context%3A%3D%22ianm-syndication.admin.settings.forum-link-format.help%22)

> The format (Atom or RSS) of the feeds advertised to browsers and feed readers, and of the feed icons when they are shown.

```diff
-Sélectionnez le format (Atom ou RSS) à utiliser lorsque les liens sont affichés sur le forum.
+Le format (Atom ou RSS) des flux proposés aux navigateurs et aux lecteurs de flux, ainsi que celui des icônes de flux lorsqu’elles sont affichées.
```

<del>Sélectionnez le</del><ins>Le</ins> format (Atom ou RSS) <del>à</del><ins>des</ins> <del>utiliser</del><ins>flux</ins> <del>lorsque</del><ins>proposés</ins> <del>les</del><ins>aux</ins> <del>liens</del><ins>navigateurs</ins> <del>sont</del><ins>et</ins> <del>affichés</del><ins>aux</ins> <del>sur</del><ins>lecteurs</ins> <del>le</del><ins>de</ins> <del>forum.</del><ins>flux, ainsi que celui des icônes de flux lorsqu’elles sont affichées.</ins>


## Missing translations

These strings are translated only in `fr`, so there is nothing to inherit from Flarum 1.x - they could be used to fill the gaps there. Each entry contains the English source string, followed by the translation available only in `fr`.


### `fof-username-request` (missing)

#### [`flarum-gdpr.lib.data.usernamerequests.anonymize_description`](https://weblate.rob006.net/translate/flarum2/fof-username-request/fr/?q=context%3A%3D%22flarum-gdpr.lib.data.usernamerequests.anonymize_description%22)

> Your username and nickname requests are deleted, including those already decided.

```diff
+Vos demandes de modification de nom d'utilisateur et de pseudonyme sont supprimées, y compris celles qui avaient déjà été approuvées.
```

#### [`flarum-gdpr.lib.data.usernamerequests.delete_description`](https://weblate.rob006.net/translate/flarum2/fof-username-request/fr/?q=context%3A%3D%22flarum-gdpr.lib.data.usernamerequests.delete_description%22)

> =&gt; flarum-gdpr.lib.data.usernamerequests.anonymize\_description

```diff
+=> flarum-gdpr.lib.data.usernamerequests.anonymize_description
```

#### [`flarum-gdpr.lib.data.usernamerequests.export_description`](https://weblate.rob006.net/translate/flarum2/fof-username-request/fr/?q=context%3A%3D%22flarum-gdpr.lib.data.usernamerequests.export_description%22)

> Your username and nickname change requests, with the decision and its reason.

```diff
+Vos demandes de modification de nom d'utilisateur et de pseudonyme, avec la décision et son motif.
```

#### [`fof-username-request.api.account_anonymized`](https://weblate.rob006.net/translate/flarum2/fof-username-request/fr/?q=context%3A%3D%22fof-username-request.api.account_anonymized%22)

> This account has been anonymized, so its name can't be changed.

```diff
+Ce compte a été anonymisé, son nom ne peut donc pas être modifié.
```

#### [`fof-username-request.forum.pending_requests.outdated_message`](https://weblate.rob006.net/translate/flarum2/fof-username-request/fr/?q=context%3A%3D%22fof-username-request.forum.pending_requests.outdated_message%22)

> This request was changed, withdrawn or already decided, so your decision wasn't saved. The list has been updated.

```diff
+Cette demande a été modifiée, retirée ou a déjà fait l'objet d'une décision ; votre choix n'a donc pas été enregistré. La liste a été mise à jour.
```

<!-- {% endraw %} -->
