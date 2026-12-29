# Dutch inherited translations differences

Translations for Dutch (`nl`) are inherited from Flarum 1.x, but they can be adjusted
independently after inheritance. This page lists all strings which have the same source string on both
sides, but do not match between them: **0** are translated differently and **210** are
translated only in `nl`. Altogether they cover **8** components.

<!-- {% raw %} -->


## Contents

| Component | Missing translations |
| --- | --- |
| `core` | [3](#core-missing) |
| `fof-discussion-views` | [6](#fof-discussion-views-missing) |
| `fof-follow-tags` | [17](#fof-follow-tags-missing) |
| `fof-impersonate` | [8](#fof-impersonate-missing) |
| `fof-polls` | [27](#fof-polls-missing) |
| `fof-reactions` | [38](#fof-reactions-missing) |
| `huseyinfiliz-diff` | [64](#huseyinfiliz-diff-missing) |
| `ianm-follow-users` | [47](#ianm-follow-users-missing) |


## Missing translations

These strings are translated only in `nl`, so there is nothing to inherit from Flarum 1.x - they could be used to fill the gaps there. Each entry contains the English source string, followed by the translation available only in `nl`.


### `core` (missing)

#### [`core.lib.connection_restored_message`](https://weblate.rob006.net/translate/flarum2/core/nl/?q=context%3A%3D%22core.lib.connection_restored_message%22)

> Your connection has been restored.

```diff
+Je connectie is hersteld.
```

#### [`core.lib.error.network_message`](https://weblate.rob006.net/translate/flarum2/core/nl/?q=context%3A%3D%22core.lib.error.network_message%22)

> Something seems to be wrong with your connection. Please check your network and try again.

```diff
+Er lijkt iets fout te zijn met je internetconnectie. Controleer je netwerk en probeer het opnieuw.
```

#### [`core.lib.error.offline_message`](https://weblate.rob006.net/translate/flarum2/core/nl/?q=context%3A%3D%22core.lib.error.offline_message%22)

> You appear to be offline. Please check your connection and try again.

```diff
+Je lijkt offline. Controleer je internetconnectie en probeer het opnieuw.
```


### `fof-discussion-views` (missing)

#### [`fof-discussion-views.admin.permissions.reset_views_label`](https://weblate.rob006.net/translate/flarum2/fof-discussion-views/nl/?q=context%3A%3D%22fof-discussion-views.admin.permissions.reset_views_label%22)

> Set discussion views

```diff
+Aantal weergaven instellen
```

#### [`fof-discussion-views.admin.settings.ignore_crawlers`](https://weblate.rob006.net/translate/flarum2/fof-discussion-views/nl/?q=context%3A%3D%22fof-discussion-views.admin.settings.ignore_crawlers%22)

> Ignore crawler visits

```diff
+Bezoeken van zoekmachines en bots niet meetellen
```

#### [`fof-discussion-views.forum.discussion_controls.resetviews_button`](https://weblate.rob006.net/translate/flarum2/fof-discussion-views/nl/?q=context%3A%3D%22fof-discussion-views.forum.discussion_controls.resetviews_button%22)

> Set view count

```diff
+Aantal weergaven instellen
```

#### [`fof-discussion-views.forum.modal_resetviews.label`](https://weblate.rob006.net/translate/flarum2/fof-discussion-views/nl/?q=context%3A%3D%22fof-discussion-views.forum.modal_resetviews.label%22)

> Set to view count

```diff
+Aantal weergaven
```

#### [`fof-discussion-views.forum.modal_resetviews.submit`](https://weblate.rob006.net/translate/flarum2/fof-discussion-views/nl/?q=context%3A%3D%22fof-discussion-views.forum.modal_resetviews.submit%22)

> Submit

```diff
+Opslaan
```

#### [`fof-discussion-views.forum.modal_resetviews.title`](https://weblate.rob006.net/translate/flarum2/fof-discussion-views/nl/?q=context%3A%3D%22fof-discussion-views.forum.modal_resetviews.title%22)

> Reset discussion view count

```diff
+Aantal weergaven instellen
```


### `fof-follow-tags` (missing)

#### [`fof-follow-tags.admin.basics.following_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/nl/?q=context%3A%3D%22fof-follow-tags.admin.basics.following_label%22)

> =&gt; flarum-subscriptions.forum.index.following\_link

```diff
+=> flarum-subscriptions.forum.index.following_link
```

#### [`fof-follow-tags.admin.settings.all_discussions_on_following_page_for_guests_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/nl/?q=context%3A%3D%22fof-follow-tags.admin.settings.all_discussions_on_following_page_for_guests_label%22)

> Show all discussions on the Following page for guests

```diff
+Toon gasten alle discussies op de pagina Volgend
```

#### [`fof-follow-tags.admin.settings.prompt_button_on_following_page_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/nl/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_button_on_following_page_label%22)

> Show a "Choose tags to follow" button on the Following page

```diff
+Toon een knop "Kies tags om te volgen" op de pagina Volgend
```

#### [`fof-follow-tags.admin.settings.prompt_new_users_help`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/nl/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_new_users_help%22)

> Users who have not confirmed their choice yet will be shown a modal asking them to follow tags. The modal will keep coming back on each visit until they press "Continue to forum".
>

```diff
+Gebruikers die hun keuze nog niet hebben bevestigd, krijgen een venster te zien waarin ze tags kunnen volgen. Het venster komt bij elk bezoek terug tot ze op "Verder naar het forum" drukken.
+
```

#### [`fof-follow-tags.admin.settings.prompt_new_users_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/nl/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_new_users_label%22)

> Prompt new users to choose tags to follow

```diff
+Nieuwe gebruikers vragen welke tags ze willen volgen
```

#### [`fof-follow-tags.admin.settings.prompt_tag_ids_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/nl/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_tag_ids_label%22)

> Tags to offer

```diff
+Aan te bieden tags
```

#### [`fof-follow-tags.admin.settings.prompt_tag_strategy_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/nl/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_tag_strategy_label%22)

> Tags to offer in the prompt

```diff
+Tags die in het venster worden aangeboden
```

#### [`fof-follow-tags.admin.settings.prompt_tag_strategy_options.all`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/nl/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_tag_strategy_options.all%22)

> All tags

```diff
+Alle tags
```

#### [`fof-follow-tags.admin.settings.prompt_tag_strategy_options.list`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/nl/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_tag_strategy_options.list%22)

> Tags selected below

```diff
+Hieronder geselecteerde tags
```

#### [`fof-follow-tags.admin.settings.prompt_tag_strategy_options.primary`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/nl/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_tag_strategy_options.primary%22)

> First-level primary tags

```diff
+Primaire tags van het eerste niveau
```

#### [`fof-follow-tags.admin.settings.prompt_tag_strategy_options.primaryAndChildren`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/nl/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_tag_strategy_options.primaryAndChildren%22)

> All primary tags of any level

```diff
+Alle primaire tags van elk niveau
```

#### [`fof-follow-tags.admin.settings.prompt_tag_strategy_options.primaryAndSecondary`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/nl/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_tag_strategy_options.primaryAndSecondary%22)

> First-level primary tags and secondary tags

```diff
+Primaire tags van het eerste niveau en secundaire tags
```

#### [`fof-follow-tags.admin.settings.prompt_tag_strategy_options.secondary`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/nl/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_tag_strategy_options.secondary%22)

> Only secondary tags

```diff
+Alleen secundaire tags
```

#### [`fof-follow-tags.forum.prompt.choose_button`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/nl/?q=context%3A%3D%22fof-follow-tags.forum.prompt.choose_button%22)

> Choose tags to follow

```diff
+Kies tags om te volgen
```

#### [`fof-follow-tags.forum.prompt.continue_button`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/nl/?q=context%3A%3D%22fof-follow-tags.forum.prompt.continue_button%22)

> Continue to forum

```diff
+Verder naar het forum
```

#### [`fof-follow-tags.forum.prompt.later_button`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/nl/?q=context%3A%3D%22fof-follow-tags.forum.prompt.later_button%22)

> Remind me later

```diff
+Herinner me later
```

#### [`fof-follow-tags.forum.prompt.modal_title`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/nl/?q=context%3A%3D%22fof-follow-tags.forum.prompt.modal_title%22)

> Choose tags to follow

```diff
+Kies tags om te volgen
```


### `fof-impersonate` (missing)

#### [`fof-impersonate.admin.permissions.login`](https://weblate.rob006.net/translate/flarum2/fof-impersonate/nl/?q=context%3A%3D%22fof-impersonate.admin.permissions.login%22)

> Login as other users

```diff
+Inloggen als andere gebruikers
```

#### [`fof-impersonate.admin.settings.require_reason`](https://weblate.rob006.net/translate/flarum2/fof-impersonate/nl/?q=context%3A%3D%22fof-impersonate.admin.settings.require_reason%22)

> Require a reason to be entered before proceeding to impersonate another user.

```diff
+Een reden verplicht stellen voordat je als een andere gebruiker inlogt.
```

#### [`fof-impersonate.admin.settings.title`](https://weblate.rob006.net/translate/flarum2/fof-impersonate/nl/?q=context%3A%3D%22fof-impersonate.admin.settings.title%22)

> FoF Impersonate

```diff
+FoF Impersonate
```

#### [`fof-impersonate.lib.modal.impersonate_username`](https://weblate.rob006.net/translate/flarum2/fof-impersonate/nl/?q=context%3A%3D%22fof-impersonate.lib.modal.impersonate_username%22)

> Login as {username}

```diff
+Inloggen als {username}
```

#### [`fof-impersonate.lib.modal.placeholder_optional`](https://weblate.rob006.net/translate/flarum2/fof-impersonate/nl/?q=context%3A%3D%22fof-impersonate.lib.modal.placeholder_optional%22)

> (Optional) Provide your reason for switching to this user

```diff
+(Optioneel) Geef de reden waarom je naar deze gebruiker overschakelt
```

#### [`fof-impersonate.lib.modal.placeholder_required`](https://weblate.rob006.net/translate/flarum2/fof-impersonate/nl/?q=context%3A%3D%22fof-impersonate.lib.modal.placeholder_required%22)

> You must provide your reason for switching to this user before proceeding

```diff
+Je moet een reden opgeven om naar deze gebruiker over te schakelen voordat je doorgaat
```

#### [`fof-impersonate.lib.modal.title`](https://weblate.rob006.net/translate/flarum2/fof-impersonate/nl/?q=context%3A%3D%22fof-impersonate.lib.modal.title%22)

> Login as another user

```diff
+Inloggen als een andere gebruiker
```

#### [`fof-impersonate.lib.user_controls.impersonate_button`](https://weblate.rob006.net/translate/flarum2/fof-impersonate/nl/?q=context%3A%3D%22fof-impersonate.lib.user_controls.impersonate_button%22)

> Login as user

```diff
+Inloggen als gebruiker
```


### `fof-polls` (missing)

#### [`fof-polls.forum.compose.draft_saved`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.compose.draft_saved%22)

> Draft saved

```diff
+Concept opgeslagen
```

#### [`fof-polls.forum.compose.publish`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.compose.publish%22)

> Publish

```diff
+Publiceren
```

#### [`fof-polls.forum.compose.save_as_draft`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.compose.save_as_draft%22)

> Save as draft

```diff
+Opslaan als concept
```

#### [`fof-polls.forum.compose.schedule`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.compose.schedule%22)

> Schedule

```diff
+Plannen
```

#### [`fof-polls.forum.compose.schedule_datetime_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.compose.schedule_datetime_label%22)

> Publish at

```diff
+Publiceren op
```

#### [`fof-polls.forum.compose.schedule_publication`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.compose.schedule_publication%22)

> Schedule publication

```diff
+Publicatie plannen
```

#### [`fof-polls.forum.compose.schedule_publication_edit`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.compose.schedule_publication_edit%22)

> Edit scheduled publication

```diff
+Geplande publicatie bewerken
```

#### [`fof-polls.forum.compose.schedule_submit`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.compose.schedule_submit%22)

> Schedule

```diff
+Plannen
```

#### [`fof-polls.forum.compose.submit`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.compose.submit%22)

> Submit

```diff
+Versturen
```

#### [`fof-polls.forum.compose.update_draft`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.compose.update_draft%22)

> Update draft

```diff
+Concept bijwerken
```

#### [`fof-polls.forum.modal.empty_answers`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.modal.empty_answers%22)

> {count, plural, one {# answer is empty — please fill it in or remove it.} other {# answers are empty — please fill them in or remove them.}}

```diff
+{count, plural, one {# antwoord is leeg, vul het in of verwijder het.} other {# antwoorden zijn leeg, vul ze in of verwijder ze.}}
```

#### [`fof-polls.forum.poll.draft_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.poll.draft_label%22)

> Draft

```diff
+Concept
```

#### [`fof-polls.forum.poll.scheduled_error_tooltip`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.poll.scheduled_error_tooltip%22)

> This scheduled publication failed. Open the poll to see why.

```diff
+Deze geplande publicatie is mislukt. Open de peiling om te zien waarom.
```

#### [`fof-polls.forum.poll.scheduled_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.poll.scheduled_label%22)

> Scheduled for {date}

```diff
+Gepland voor {date}
```

#### [`fof-polls.forum.poll_controls.cancel_schedule_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.poll_controls.cancel_schedule_label%22)

> Cancel scheduled publication

```diff
+Geplande publicatie annuleren
```

#### [`fof-polls.forum.poll_controls.cancel_schedule_success`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.poll_controls.cancel_schedule_success%22)

> Scheduled publication cancelled.

```diff
+Geplande publicatie geannuleerd.
```

#### [`fof-polls.forum.poll_controls.edit_schedule_publish_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.poll_controls.edit_schedule_publish_label%22)

> Edit scheduled publication

```diff
+Geplande publicatie bewerken
```

#### [`fof-polls.forum.poll_controls.publish_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.poll_controls.publish_label%22)

> Publish now

```diff
+Nu publiceren
```

#### [`fof-polls.forum.poll_controls.publish_success`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.poll_controls.publish_success%22)

> Poll published.

```diff
+Peiling gepubliceerd.
```

#### [`fof-polls.forum.poll_controls.schedule_publish_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.poll_controls.schedule_publish_label%22)

> Schedule publication

```diff
+Publicatie plannen
```

#### [`fof-polls.forum.poll_controls.unpublish_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.poll_controls.unpublish_confirmation%22)

> Move this poll back to draft? It will disappear from the showcase.

```diff
+Deze peiling terugzetten naar concept? Hij verdwijnt dan uit de etalage.
```

#### [`fof-polls.forum.poll_controls.unpublish_error_has_votes`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.poll_controls.unpublish_error_has_votes%22)

> Cannot unpublish — the poll already has votes. Delete it instead.

```diff
+Terugzetten kan niet, er zijn al stemmen uitgebracht. Verwijder de peiling in plaats daarvan.
```

#### [`fof-polls.forum.poll_controls.unpublish_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.poll_controls.unpublish_label%22)

> Move back to draft

```diff
+Terugzetten naar concept
```

#### [`fof-polls.forum.poll_controls.unpublish_success`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.poll_controls.unpublish_success%22)

> Poll moved to draft.

```diff
+Peiling teruggezet naar concept.
```

#### [`fof-polls.forum.polls_list.status_filter.all`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.polls_list.status_filter.all%22)

> All

```diff
+Alle
```

#### [`fof-polls.forum.polls_list.status_filter.draft`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.polls_list.status_filter.draft%22)

> Drafts

```diff
+Concepten
```

#### [`fof-polls.forum.polls_list.status_filter.published`](https://weblate.rob006.net/translate/flarum2/fof-polls/nl/?q=context%3A%3D%22fof-polls.forum.polls_list.status_filter.published%22)

> Published

```diff
+Gepubliceerd
```


### `fof-reactions` (missing)

#### [`fof-reactions.admin.page.cdn.default-url`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.cdn.default-url%22)

> Default: {url}

```diff
+Standaard: {url}
```

#### [`fof-reactions.admin.page.cdn.label`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.cdn.label%22)

> URL

```diff
+URL
```

#### [`fof-reactions.admin.page.cdn.title`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.cdn.title%22)

> CDN

```diff
+CDN
```

#### [`fof-reactions.admin.page.convert.button`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.convert.button%22)

> Convert old reactions

```diff
+Oude emoji's omzetten
```

#### [`fof-reactions.admin.page.convert.converted`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.convert.converted%22)

> Successfully converted all {number} likes

```diff
+Alle {number} likes zijn omgezet
```

#### [`fof-reactions.admin.page.convert.converting`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.convert.converting%22)

> Your reactions are now converting. Refresh your site after a few minutes to see the process finished. (Conversion time might take a while depending on your total number of reactions)

```diff
+Je emoji's worden nu omgezet. Ververs de site na een paar minuten om te zien of het klaar is. De duur hangt af van het aantal emoji's.
```

#### [`fof-reactions.admin.page.convert.help`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.convert.help%22)

> If you just updated your extension, your reactions will have to be converted. If you just installed this extension, you can saftely ignore this message.

```diff
+Als je de extensie net hebt bijgewerkt, moeten je emoji's worden omgezet. Als je de extensie net hebt geïnstalleerd, kun je dit bericht negeren.
```

#### [`fof-reactions.admin.page.reactions.Helptext`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.reactions.Helptext%22)

> Input the name (identifier) of the emoji or font-awesome icon and select which type you would like.

```diff
+Vul de naam (identifier) van de emoji of het Font Awesome-icoon in en kies het type.
```

#### [`fof-reactions.admin.page.reactions.delete_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.reactions.delete_confirmation%22)

> Are you sure you want to delete this reaction? This action cannot be undone.

```diff
+Weet je zeker dat je deze emoji wilt verwijderen? Dit kan niet ongedaan worden gemaakt.
```

#### [`fof-reactions.admin.page.reactions.help.display`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.reactions.help.display%22)

> Display

```diff
+Weergave
```

#### [`fof-reactions.admin.page.reactions.help.identifier`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.reactions.help.identifier%22)

> Identifier

```diff
+Identifier
```

#### [`fof-reactions.admin.page.reactions.reactions`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.reactions.reactions%22)

> Current Reactions

```diff
+Huidige emoji's
```

#### [`fof-reactions.admin.page.settings.allow-anonymous`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.settings.allow-anonymous%22)

> Allow anonymous(guest) reactions

```diff
+Anonieme emoji's van gasten toestaan
```

#### [`fof-reactions.admin.page.settings.allow-anonymous-help`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.settings.allow-anonymous-help%22)

> If enabled, guests and anonymous users will be able to react to posts. Note that anonymous reactions will not be linked to a user profile and will be aggregated in the reactions list.

```diff
+Als dit aan staat, kunnen gasten en anonieme gebruikers emoji's op berichten geven. Anonieme emoji's zijn niet gekoppeld aan een profiel en worden samengevoegd in de emojilijst.
```

#### [`fof-reactions.admin.page.settings.integrations.gamification.downvoteHelptext`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.settings.integrations.gamification.downvoteHelptext%22)

> Enter the identifier of the reaction you would like to automatically convert into an downvote

```diff
+Vul de identifier in van de emoji die automatisch een downvote moet worden
```

#### [`fof-reactions.admin.page.settings.integrations.gamification.downvoteLabel`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.settings.integrations.gamification.downvoteLabel%22)

> Convert reactions to downvotes

```diff
+Emoji's omzetten naar downvotes
```

#### [`fof-reactions.admin.page.settings.integrations.gamification.legend`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.settings.integrations.gamification.legend%22)

> Gamification

```diff
+Gamification
```

#### [`fof-reactions.admin.page.settings.integrations.gamification.upvoteHelptext`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.settings.integrations.gamification.upvoteHelptext%22)

> Enter the identifier of the reaction you would like to automatically convert into an upvote

```diff
+Vul de identifier in van de emoji die automatisch een upvote moet worden
```

#### [`fof-reactions.admin.page.settings.integrations.gamification.upvoteLabel`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.settings.integrations.gamification.upvoteLabel%22)

> Convert reactions to upvotes

```diff
+Emoji's omzetten naar upvotes
```

#### [`fof-reactions.admin.page.settings.integrations.legend`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.settings.integrations.legend%22)

> Integrations

```diff
+Integraties
```

#### [`fof-reactions.admin.page.settings.integrations.likes.Helptext`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.settings.integrations.likes.Helptext%22)

> Enter the identifier of the reaction you would like to automatically convert into a like

```diff
+Vul de identifier in van de emoji die automatisch een like moet worden
```

#### [`fof-reactions.admin.page.settings.integrations.likes.Label`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.settings.integrations.likes.Label%22)

> Convert reactions to likes

```diff
+Emoji's omzetten naar likes
```

#### [`fof-reactions.admin.page.settings.integrations.likes.legend`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.settings.integrations.likes.legend%22)

> Likes

```diff
+Likes
```

#### [`fof-reactions.admin.page.settings.integrations.warning`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.settings.integrations.warning%22)

> The same reaction &lt;strong&gt;cannot&lt;/strong&gt; be converted to a like &lt;strong&gt;and&lt;/strong&gt; an upvote

```diff
+Dezelfde emoji <strong>kan niet</strong> tegelijk een like <strong>en</strong> een upvote zijn
```

#### [`fof-reactions.admin.page.settings.react_own_posts_label`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.page.settings.react_own_posts_label%22)

> Users may react to their own posts,

```diff
+Gebruikers mogen emoji's geven op hun eigen berichten
```

#### [`fof-reactions.admin.permissions.delete_post_reactions_label`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.permissions.delete_post_reactions_label%22)

> Delete reactions on posts

```diff
+Emoji's van berichten verwijderen
```

#### [`fof-reactions.admin.permissions.react_posts_label`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.permissions.react_posts_label%22)

> React to posts

```diff
+Emoji's geven op berichten
```

#### [`fof-reactions.admin.permissions.see_reactions_label`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.admin.permissions.see_reactions_label%22)

> See who reacted on posts

```diff
+Zien wie welke emoji's op berichten heeft gegeven
```

#### [`fof-reactions.forum.disabled-reaction`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.forum.disabled-reaction%22)

> You can't use this reaction right now, please refresh the page

```diff
+Je kunt deze emoji nu niet gebruiken, ververs de pagina
```

#### [`fof-reactions.forum.mod_item`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.forum.mod_item%22)

> View Reactions

```diff
+Emoji's bekijken
```

#### [`fof-reactions.forum.modal.anonymous_count`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.forum.modal.anonymous_count%22)

> {count, plural, one {# anonymous user} other {# anonymous users}}

```diff
+{count, plural, one {# anonieme gebruiker} other {# anonieme gebruikers}}
```

#### [`fof-reactions.forum.modal.no_reactions`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.forum.modal.no_reactions%22)

> No reactions yet

```diff
+Nog geen emoji's
```

#### [`fof-reactions.forum.modal.title`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.forum.modal.title%22)

> Reactions

```diff
+Emoji's
```

#### [`fof-reactions.forum.notification`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.forum.notification%22)

> {username} reacted with {reaction} to your post

```diff
+{username} heeft met {reaction} op je bericht gereageerd
```

#### [`fof-reactions.forum.react_button_label`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.forum.react_button_label%22)

> React

```diff
+Emoji toevoegen
```

#### [`fof-reactions.forum.reacting-own-post`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.forum.reacting-own-post%22)

> You cannot react to your own post

```diff
+Je kunt niet op je eigen bericht reageren met een emoji
```

#### [`fof-reactions.forum.settings.notify_post_reacted_label`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.forum.settings.notify_post_reacted_label%22)

> Someone reacts to one of my posts

```diff
+Iemand reageert met een emoji op een van mijn berichten
```

#### [`fof-reactions.forum.warning`](https://weblate.rob006.net/translate/flarum2/fof-reactions/nl/?q=context%3A%3D%22fof-reactions.forum.warning%22)

> Your reaction was converted

```diff
+Je emoji is omgezet
```


### `huseyinfiliz-diff` (missing)

#### [`huseyinfiliz-diff.admin.permissions.deleteEditHistory`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.permissions.deleteEditHistory%22)

> Delete others edit history

```diff
+Bewerkingsgeschiedenis van anderen verwijderen
```

#### [`huseyinfiliz-diff.admin.permissions.rollbackEditHistory`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.permissions.rollbackEditHistory%22)

> Rollback others edit history

```diff
+Bewerkingsgeschiedenis van anderen terugzetten
```

#### [`huseyinfiliz-diff.admin.permissions.selfDeleteEditHistory`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.permissions.selfDeleteEditHistory%22)

> Delete own edit history

```diff
+Eigen bewerkingsgeschiedenis verwijderen
```

#### [`huseyinfiliz-diff.admin.permissions.selfRollbackEditHistory`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.permissions.selfRollbackEditHistory%22)

> Rollback own edit history

```diff
+Eigen bewerkingsgeschiedenis terugzetten
```

#### [`huseyinfiliz-diff.admin.permissions.viewEditHistory`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.permissions.viewEditHistory%22)

> View edit history

```diff
+Bewerkingsgeschiedenis bekijken
```

#### [`huseyinfiliz-diff.admin.settings.archiveInfo`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.archiveInfo%22)

> Keep in mind that you can disable both options and run &lt;code&gt;php flarum diff:archive&lt;/code&gt; command to archive old revisions manually.

```diff
+Je kunt ook beide opties uitzetten en oude versies handmatig archiveren met <code>php flarum diff:archive</code>.
```

#### [`huseyinfiliz-diff.admin.settings.archiveOlds`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.archiveOlds%22)

> Archive old revisions

```diff
+Oude versies archiveren
```

#### [`huseyinfiliz-diff.admin.settings.archiveOldsInfo`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.archiveOldsInfo%22)

> If &lt;strong&gt;x ≥ A&lt;/strong&gt;, first &lt;strong&gt;y=mx+b&lt;/strong&gt; revisions for the post will be stored as merged &amp; compressed. The &lt;strong&gt;x&lt;/strong&gt; refers to post's revision count. Float values of &lt;strong&gt;y&lt;/strong&gt; will be rounded to the next lowest integer value.

```diff
+Als <strong>x ≥ A</strong>, worden de eerste <strong>y=mx+b</strong> versies van het bericht samengevoegd en gecomprimeerd opgeslagen. <strong>x</strong> is het aantal versies van het bericht. Decimale waarden van <strong>y</strong> worden naar beneden afgerond.
```

#### [`huseyinfiliz-diff.admin.settings.charLevel`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.charLevel%22)

> Char-level

```diff
+Per teken
```

#### [`huseyinfiliz-diff.admin.settings.dbOptimisation`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.dbOptimisation%22)

> Database Optimisation

```diff
+Database-optimalisatie
```

#### [`huseyinfiliz-diff.admin.settings.detailLevel`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.detailLevel%22)

> Detail Level

```diff
+Detailniveau
```

#### [`huseyinfiliz-diff.admin.settings.lineLevel`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.lineLevel%22)

> Line-level

```diff
+Per regel
```

#### [`huseyinfiliz-diff.admin.settings.mainPostOnly`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.mainPostOnly%22)

> Store main post's revisions only

```diff
+Bewaar alleen versies van het openingsbericht
```

#### [`huseyinfiliz-diff.admin.settings.mergeThreshold`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.mergeThreshold%22)

> Merge Threshold for the Combined Renderer

```diff
+Samenvoegdrempel voor de gecombineerde weergave
```

#### [`huseyinfiliz-diff.admin.settings.mergeThresholdHelp`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.mergeThresholdHelp%22)

> This determines whether a replace-type block should be merged or not depending on the content changed ratio, which values between 0 and 1.

```diff
+Bepaalt of een vervangen blok wordt samengevoegd, afhankelijk van het aandeel gewijzigde inhoud (een waarde tussen 0 en 1).
```

#### [`huseyinfiliz-diff.admin.settings.neighborLines`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.neighborLines%22)

> Neighbor Lines

```diff
+Omliggende regels
```

#### [`huseyinfiliz-diff.admin.settings.neighborLinesHelp`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.neighborLinesHelp%22)

> Specify the neighbor line count that you want to show.

```diff
+Het aantal regels rond een wijziging dat getoond wordt.
```

#### [`huseyinfiliz-diff.admin.settings.noneLevel`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.noneLevel%22)

> None-level

```diff
+Geen
```

#### [`huseyinfiliz-diff.admin.settings.onlyUnsigned`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.onlyUnsigned%22)

> Only &lt;strong&gt;unsigned integers&lt;/strong&gt; are allowed!

```diff
+Alleen <strong>positieve gehele getallen</strong> zijn toegestaan!
```

#### [`huseyinfiliz-diff.admin.settings.separateBlock`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.separateBlock%22)

> Show a separator between different diff hunks in HTML renderers

```diff
+Toon een scheiding tussen verschillende blokken in de HTML-weergaven
```

#### [`huseyinfiliz-diff.admin.settings.textFormatting`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.textFormatting%22)

> Enable text formatting for previews

```diff
+Opmaak tonen in voorbeelden
```

#### [`huseyinfiliz-diff.admin.settings.title`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.title%22)

> Diff Settings

```diff
+Diff-instellingen
```

#### [`huseyinfiliz-diff.admin.settings.useCrons`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.useCrons%22)

> Use crons to archive old revisions

```diff
+Oude versies archiveren met een cronjob
```

#### [`huseyinfiliz-diff.admin.settings.useCronsHelp`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.useCronsHelp%22)

> You must add Cron entry to your server to make this option work. It'll work weekly on sundays at 02:00 AM. If you disable this option and enable above, all of the post's revisions will be scanned for archiving when the related post is revised.

```diff
+Hiervoor moet je een cronjob op je server toevoegen. Die draait wekelijks op zondag om 02:00. Als je deze optie uitzet en de optie hierboven aan, worden alle versies van een bericht op archivering gecontroleerd zodra het bericht bewerkt wordt.
```

#### [`huseyinfiliz-diff.admin.settings.usePoint`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.usePoint%22)

> Use &lt;strong&gt;point&lt;/strong&gt; as decimal seperator for float values.

```diff
+Gebruik een <strong>punt</strong> als decimaalteken.
```

#### [`huseyinfiliz-diff.admin.settings.wordLevel`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.wordLevel%22)

> Word-level

```diff
+Per woord
```

#### [`huseyinfiliz-diff.forum.confirmDelete`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.confirmDelete%22)

> Are you sure you want to delete this edit's contents from the history?

```diff
+Weet je zeker dat je de inhoud van deze bewerking uit de geschiedenis wilt verwijderen?
```

#### [`huseyinfiliz-diff.forum.confirmRollback`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.confirmRollback%22)

> Are you sure you want to change your current post?

```diff
+Weet je zeker dat je je huidige bericht wilt wijzigen?
```

#### [`huseyinfiliz-diff.forum.createdInfo`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.createdInfo%22)

> {username} created {ago}

```diff
+{username} plaatste dit {ago}
```

#### [`huseyinfiliz-diff.forum.deleteButton`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.deleteButton%22)

> =&gt; core.forum.post\_controls.delete\_button

```diff
+=> core.forum.post_controls.delete_button
```

#### [`huseyinfiliz-diff.forum.deleteErrorMessage`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.deleteErrorMessage%22)

> Deletion of edit's contents failed.

```diff
+Verwijderen van de inhoud van de bewerking is mislukt.
```

#### [`huseyinfiliz-diff.forum.deleteSuccessMessage`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.deleteSuccessMessage%22)

> Edit's contents were deleted.

```diff
+De inhoud van de bewerking is verwijderd.
```

#### [`huseyinfiliz-diff.forum.deletedInfo`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.deletedInfo%22)

> {username} deleted this content {ago}

```diff
+{username} heeft deze inhoud {ago} verwijderd
```

#### [`huseyinfiliz-diff.forum.deletedText`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.deletedText%22)

> (deleted)

```diff
+(verwijderd)
```

#### [`huseyinfiliz-diff.forum.differences.currentContent`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.differences.currentContent%22)

> =&gt; huseyinfiliz-diff.ref.currentContent

```diff
+=> huseyinfiliz-diff.ref.currentContent
```

#### [`huseyinfiliz-diff.forum.differences.originalContent`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.differences.originalContent%22)

> =&gt; huseyinfiliz-diff.ref.originalContent

```diff
+=> huseyinfiliz-diff.ref.originalContent
```

#### [`huseyinfiliz-diff.forum.differences.revisionWithNumber`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.differences.revisionWithNumber%22)

> =&gt; huseyinfiliz-diff.ref.revisionWithNumber

```diff
+=> huseyinfiliz-diff.ref.revisionWithNumber
```

#### [`huseyinfiliz-diff.forum.differences.sentence`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.differences.sentence%22)

> You're viewing differences between {old} and {new}

```diff
+Je bekijkt de verschillen tussen {old} en {new}
```

#### [`huseyinfiliz-diff.forum.editedInfo`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.editedInfo%22)

> =&gt; core.forum.post.edited\_tooltip

```diff
+=> core.forum.post.edited_tooltip
```

#### [`huseyinfiliz-diff.forum.editedText`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.editedText%22)

> =&gt; core.forum.post.edited\_text

```diff
+=> core.forum.post.edited_text
```

#### [`huseyinfiliz-diff.forum.emptyText`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.emptyText%22)

> No Revisions

```diff
+Geen eerdere versies
```

#### [`huseyinfiliz-diff.forum.noDiff`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.noDiff%22)

> No differences found between these two contents.

```diff
+Geen verschillen gevonden tussen deze twee versies.
```

#### [`huseyinfiliz-diff.forum.optionsButton`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.optionsButton%22)

> Options

```diff
+Opties
```

#### [`huseyinfiliz-diff.forum.previewMode.currentContent`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.previewMode.currentContent%22)

> =&gt; huseyinfiliz-diff.ref.currentContent

```diff
+=> huseyinfiliz-diff.ref.currentContent
```

#### [`huseyinfiliz-diff.forum.previewMode.originalContent`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.previewMode.originalContent%22)

> =&gt; huseyinfiliz-diff.ref.originalContent

```diff
+=> huseyinfiliz-diff.ref.originalContent
```

#### [`huseyinfiliz-diff.forum.previewMode.revisionWithNumber`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.previewMode.revisionWithNumber%22)

> =&gt; huseyinfiliz-diff.ref.revisionWithNumber

```diff
+=> huseyinfiliz-diff.ref.revisionWithNumber
```

#### [`huseyinfiliz-diff.forum.previewMode.sentence`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.previewMode.sentence%22)

> You're previewing {content}

```diff
+Je bekijkt een voorbeeld van {content}
```

#### [`huseyinfiliz-diff.forum.revertChangesButton`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.revertChangesButton%22)

> Revert Changes

```diff
+Wijzigingen terugdraaien
```

#### [`huseyinfiliz-diff.forum.revisionInfo`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.revisionInfo%22)

> Edited {revisionCount, plural, one {{revisionCount} time} other {{revisionCount} times}}, newest at the top

```diff
+{revisionCount, plural, one {{revisionCount} keer} other {{revisionCount} keer}} bewerkt, nieuwste bovenaan
```

#### [`huseyinfiliz-diff.forum.revisions`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.revisions%22)

> {revisionCount, plural, one {{revisionCount} revision} other {{revisionCount} revisions}}

```diff
+{revisionCount, plural, one {{revisionCount} versie} other {{revisionCount} versies}}
```

#### [`huseyinfiliz-diff.forum.rollbackButton`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.rollbackButton%22)

> Rollback to Revision {number}

```diff
+Terugzetten naar versie {number}
```

#### [`huseyinfiliz-diff.forum.rollbackErrorMessage`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.rollbackErrorMessage%22)

> Reverting of changes failed.

```diff
+Terugdraaien van de wijzigingen is mislukt.
```

#### [`huseyinfiliz-diff.forum.rollbackSuccessMessage`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.rollbackSuccessMessage%22)

> Your changes were reverted.

```diff
+Je wijzigingen zijn teruggedraaid.
```

#### [`huseyinfiliz-diff.forum.rollbackToOriginalButton`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.rollbackToOriginalButton%22)

> Rollback to Original

```diff
+Terugzetten naar originele versie
```

#### [`huseyinfiliz-diff.forum.tooltips.combined`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.tooltips.combined%22)

> Combined

```diff
+Gecombineerd
```

#### [`huseyinfiliz-diff.forum.tooltips.inline`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.tooltips.inline%22)

> Line by Line

```diff
+Regel voor regel
```

#### [`huseyinfiliz-diff.forum.tooltips.mostRecent`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.tooltips.mostRecent%22)

> most recent

```diff
+meest recent
```

#### [`huseyinfiliz-diff.forum.tooltips.originalContent`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.tooltips.originalContent%22)

> =&gt; huseyinfiliz-diff.ref.originalContent

```diff
+=> huseyinfiliz-diff.ref.originalContent
```

#### [`huseyinfiliz-diff.forum.tooltips.preview`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.tooltips.preview%22)

> =&gt; core.forum.composer.preview\_tooltip

```diff
+=> core.forum.composer.preview_tooltip
```

#### [`huseyinfiliz-diff.forum.tooltips.revisionWithNumber`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.tooltips.revisionWithNumber%22)

> =&gt; huseyinfiliz-diff.ref.revisionWithNumber

```diff
+=> huseyinfiliz-diff.ref.revisionWithNumber
```

#### [`huseyinfiliz-diff.forum.tooltips.sideBySide`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.forum.tooltips.sideBySide%22)

> Side by Side

```diff
+Naast elkaar
```

#### [`huseyinfiliz-diff.ref.currentContent`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.ref.currentContent%22)

> current content

```diff
+huidige versie
```

#### [`huseyinfiliz-diff.ref.originalContent`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.ref.originalContent%22)

> original content

```diff
+originele versie
```

#### [`huseyinfiliz-diff.ref.revisionWithNumber`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/nl/?q=context%3A%3D%22huseyinfiliz-diff.ref.revisionWithNumber%22)

> revision {number}

```diff
+versie {number}
```


### `ianm-follow-users` (missing)

#### [`flarum-gdpr.lib.data.followuser.anonymize_description`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22flarum-gdpr.lib.data.followuser.anonymize_description%22)

> =&gt; flarum-gdpr.lib.data.followuser.delete\_description

```diff
+=> flarum-gdpr.lib.data.followuser.delete_description
```

#### [`flarum-gdpr.lib.data.followuser.delete_description`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22flarum-gdpr.lib.data.followuser.delete_description%22)

> Deletes all data related to following users.

```diff
+Verwijdert alle gegevens over het volgen van leden.
```

#### [`flarum-gdpr.lib.data.followuser.export_description`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22flarum-gdpr.lib.data.followuser.export_description%22)

> Exports details of users followed and users following.

```diff
+Exporteert welke leden je volgt en wie jou volgen.
```

#### [`ianm-follow-users.admin.permissions.be_followed_label`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.admin.permissions.be_followed_label%22)

> Allow users to follow

```diff
+Mogen gevolgd worden
```

#### [`ianm-follow-users.admin.settings.button-on-profile-label`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.admin.settings.button-on-profile-label%22)

> Show the Follow button directly on the user profile header

```diff
+Toon de volgknop direct bovenaan het profiel
```

#### [`ianm-follow-users.admin.settings.stats-on-profile-label`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.admin.settings.stats-on-profile-label%22)

> Show follower and following counts on user profiles

```diff
+Toon het aantal volgers en gevolgde leden op profielen
```

#### [`ianm-follow-users.forum.badge.label.follow`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.badge.label.follow%22)

> Following discussions

```diff
+Je volgt de discussies
```

#### [`ianm-follow-users.forum.badge.label.lurk`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.badge.label.lurk%22)

> Following all

```diff
+Je volgt alles
```

#### [`ianm-follow-users.forum.filter.following`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.filter.following%22)

> Followed users

```diff
+Gevolgde leden
```

#### [`ianm-follow-users.forum.followed`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.followed%22)

> Followed

```diff
+Gevolgd
```

#### [`ianm-follow-users.forum.followers`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.followers%22)

> {count, plural, one {Follower} other {Followers}}

```diff
+{count, plural, one {volger} other {volgers}}
```

#### [`ianm-follow-users.forum.followers_link`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.followers_link%22)

> Followers

```diff
+Volgers
```

#### [`ianm-follow-users.forum.index.follow_tag_button`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.index.follow_tag_button%22)

> =&gt; ianm-follow-users.lib.follow

```diff
+=> ianm-follow-users.lib.follow
```

#### [`ianm-follow-users.forum.index.unfollow_tag_button`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.index.unfollow_tag_button%22)

> =&gt; ianm-follow-users.lib.change\_follow\_type

```diff
+=> ianm-follow-users.lib.change_follow_type
```

#### [`ianm-follow-users.forum.modals.select_follow_level.cancel_btn`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.modals.select_follow_level.cancel_btn%22)

> Cancel

```diff
+Annuleren
```

#### [`ianm-follow-users.forum.modals.select_follow_level.description`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.modals.select_follow_level.description%22)

> Choose how you'd like to follow &lt;em&gt;{username}&lt;/em&gt;.

```diff
+Kies hoe je <em>{username}</em> wilt volgen.
```

#### [`ianm-follow-users.forum.modals.select_follow_level.follow_levels_heading`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.modals.select_follow_level.follow_levels_heading%22)

> Follow levels

```diff
+Mogelijkheden
```

#### [`ianm-follow-users.forum.modals.select_follow_level.follow_select_label`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.modals.select_follow_level.follow_select_label%22)

> Follow type

```diff
+Manier van volgen
```

#### [`ianm-follow-users.forum.modals.select_follow_level.no_user_attr_provided_err`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.modals.select_follow_level.no_user_attr_provided_err%22)

> Uh oh, something went wrong while opening this modal.

```diff
+Er ging iets mis bij het openen van dit venster.
```

#### [`ianm-follow-users.forum.modals.select_follow_level.no_user_attr_provided_err_debug`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.modals.select_follow_level.no_user_attr_provided_err_debug%22)

> No \`user\` attribute was passed to the SelectFollowUserLevel modal when created. Modal cannot be rendered.

```diff
+Er is geen user-attribuut meegegeven aan de SelectFollowUserLevel-modal. Het venster kan niet worden getoond.
```

#### [`ianm-follow-users.forum.modals.select_follow_level.save_btn`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.modals.select_follow_level.save_btn%22)

> Save

```diff
+Opslaan
```

#### [`ianm-follow-users.forum.modals.select_follow_level.title`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.modals.select_follow_level.title%22)

> Select follow level for {username}

```diff
+Volgvoorkeuren voor {username}
```

#### [`ianm-follow-users.forum.notifications.new_discussion_text`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.notifications.new_discussion_text%22)

> {username} started

```diff
+{username} heeft een discussie geplaatst
```

#### [`ianm-follow-users.forum.notifications.new_follower_text`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.notifications.new_follower_text%22)

> {username} followed you

```diff
+{username} volgt je nu
```

#### [`ianm-follow-users.forum.notifications.new_post_text`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.notifications.new_post_text%22)

> {username} posted in a discussion

```diff
+{username} heeft gereageerd in een discussie
```

#### [`ianm-follow-users.forum.notifications.new_unfollower_text`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.notifications.new_unfollower_text%22)

> {username} stopped following you

```diff
+{username} volgt je niet meer
```

#### [`ianm-follow-users.forum.profile_link`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.profile_link%22)

> =&gt; ianm-follow-users.lib.following\_link

```diff
+=> ianm-follow-users.lib.following_link
```

#### [`ianm-follow-users.forum.profile_page.no_followers`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.profile_page.no_followers%22)

> It looks like you have no followers yet.

```diff
+Het lijkt erop dat je nog geen volgers hebt.
```

#### [`ianm-follow-users.forum.profile_page.no_following`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.profile_page.no_following%22)

> It looks like you're not following anyone.

```diff
+Het lijkt erop dat je nog niemand volgt.
```

#### [`ianm-follow-users.forum.settings.block_follow`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.settings.block_follow%22)

> Prevent users from following me

```diff
+Voorkom dat anderen mij volgen
```

#### [`ianm-follow-users.forum.settings.notify_new_discussion_label`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.settings.notify_new_discussion_label%22)

> Someone I'm following starts a discussion

```diff
+Iemand die ik volg plaatst een discussie
```

#### [`ianm-follow-users.forum.settings.notify_new_follower_label`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.settings.notify_new_follower_label%22)

> Someone follows me

```diff
+Iemand gaat mij volgen
```

#### [`ianm-follow-users.forum.settings.notify_new_post_label`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.settings.notify_new_post_label%22)

> Someone I'm following posts in an existing discussion

```diff
+Iemand die ik volg reageert in een bestaande discussie
```

#### [`ianm-follow-users.forum.settings.notify_new_unfollower_label`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.settings.notify_new_unfollower_label%22)

> Someone stops following me

```diff
+Iemand volgt mij niet meer
```

#### [`ianm-follow-users.forum.user_controls.change_button`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.user_controls.change_button%22)

> =&gt; ianm-follow-users.lib.change\_follow\_type

```diff
+=> ianm-follow-users.lib.change_follow_type
```

#### [`ianm-follow-users.forum.user_controls.follow_button`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.user_controls.follow_button%22)

> =&gt; ianm-follow-users.lib.follow

```diff
+=> ianm-follow-users.lib.follow
```

#### [`ianm-follow-users.forum.user_controls.unfollow_button`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.forum.user_controls.unfollow_button%22)

> =&gt; ianm-follow-users.lib.unfollow

```diff
+=> ianm-follow-users.lib.unfollow
```

#### [`ianm-follow-users.lib.change_follow_type`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.lib.change_follow_type%22)

> Change follow type

```diff
+Volgen aanpassen
```

#### [`ianm-follow-users.lib.follow`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.lib.follow%22)

> Follow

```diff
+Volgen
```

#### [`ianm-follow-users.lib.follow_levels.follow.description`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.lib.follow_levels.follow.description%22)

> Receive notifications when &lt;em&gt;{username}&lt;/em&gt; starts new a new discussion.
>

```diff
+Ontvang een melding als <em>{username}</em> een nieuwe discussie plaatst.
+
```

#### [`ianm-follow-users.lib.follow_levels.follow.name`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.lib.follow_levels.follow.name%22)

> Follow discussions

```diff
+Discussies volgen
```

#### [`ianm-follow-users.lib.follow_levels.lurk.description`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.lib.follow_levels.lurk.description%22)

> Receive notifications when &lt;em&gt;{username}&lt;/em&gt; starts a new discussion or posts within any discussion.
>

```diff
+Ontvang een melding als <em>{username}</em> een discussie plaatst of in een discussie reageert.
+
```

#### [`ianm-follow-users.lib.follow_levels.lurk.name`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.lib.follow_levels.lurk.name%22)

> Follow all

```diff
+Alles volgen
```

#### [`ianm-follow-users.lib.follow_levels.unfollow.description`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.lib.follow_levels.unfollow.description%22)

> Don't receive any notifications for &lt;em&gt;{username}&lt;/em&gt;'s activity.
>

```diff
+Ontvang geen meldingen voor <em>{username}</em>'s activiteiten.
+
```

#### [`ianm-follow-users.lib.follow_levels.unfollow.name`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.lib.follow_levels.unfollow.name%22)

> Don't follow

```diff
+Niet volgen
```

#### [`ianm-follow-users.lib.following_link`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.lib.following_link%22)

> Followed Users

```diff
+Gevolgde leden
```

#### [`ianm-follow-users.lib.unfollow`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/nl/?q=context%3A%3D%22ianm-follow-users.lib.unfollow%22)

> Unfollow

```diff
+Ontvolgen
```

<!-- {% endraw %} -->
