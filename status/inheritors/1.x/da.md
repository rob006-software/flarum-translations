# Danish inherited translations differences

Translations for Danish (`da`) are inherited from Flarum 1.x, but they can be adjusted
independently after inheritance. This page lists all strings which have the same source string on both
sides, but do not match between them: **2** are translated differently and **347** are
translated only in `da`. Altogether they cover **10** components.

<!-- {% raw %} -->


## Contents

| Component | Different translations | Missing translations |
| --- | --- | --- |
| `core` | [1](#core) | [54](#core-missing) |
| `flarum-bbcode` | 0 | [1](#flarum-bbcode-missing) |
| `flarum-flags` | 0 | [5](#flarum-flags-missing) |
| `flarum-likes` | 0 | [1](#flarum-likes-missing) |
| `flarum-mentions` | 0 | [11](#flarum-mentions-missing) |
| `flarum-suspend` | [1](#flarum-suspend) | [1](#flarum-suspend-missing) |
| `flarum-tags` | 0 | [8](#flarum-tags-missing) |
| `fof-byobu` | 0 | [60](#fof-byobu-missing) |
| `fof-polls` | 0 | [144](#fof-polls-missing) |
| `fof-upload` | 0 | [62](#fof-upload-missing) |


## Different translations

Each entry contains the English source string, followed by a diff between the translation from Flarum 1.x (`-` line) and the translation from `da` (`+` line). Changed words are additionally marked as <del>removed</del> and <ins>added</ins> below the diff.


### `core`

#### [`core.admin.permissions.edit_posts_label`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.admin.permissions.edit_posts_label%22)

> Edit posts

```diff
-Slet indlæg
+Redigér indlæg
```

<del>Slet</del><ins>Redigér</ins> indlæg


### `flarum-suspend`

#### [`flarum-suspend.email.unsuspended.subject`](https://weblate.rob006.net/translate/flarum2/flarum-suspend/da/?q=context%3A%3D%22flarum-suspend.email.unsuspended.subject%22)

> Your account has been unsuspended

```diff
-Din konto er blevet suspenderet
+Din suspendering er ophævet
```

Din <del>konto</del><ins>suspendering</ins> er<del> blevet</del> <del>suspenderet</del><ins>ophævet</ins>


## Missing translations

These strings are translated only in `da`, so there is nothing to inherit from Flarum 1.x - they could be used to fill the gaps there. Each entry contains the English source string, followed by the translation available only in `da`.


### `core` (missing)

#### [`core.api.invalid_filter_type.must_be_numeric_message`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.api.invalid_filter_type.must_be_numeric_message%22)

> The {filter} filter must be numeric.

```diff
+Filteret {filter} skal være et tal.
```

#### [`core.api.invalid_filter_type.must_not_be_array_message`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.api.invalid_filter_type.must_not_be_array_message%22)

> The {filter} filter must not be an array.

```diff
+Filteret {filter} må ikke være en liste.
```

#### [`core.api.invalid_filter_type.must_not_be_multidimensional_array_message`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.api.invalid_filter_type.must_not_be_multidimensional_array_message%22)

> The {filter} filter must not be a multidimensional array.

```diff
+Filteret {filter} må ikke være en liste af lister.
```

#### [`core.email.abandoned_extensions.subject`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.email.abandoned_extensions.subject%22)

> Action required: abandoned extension(s) detected

```diff
+Handling påkrævet: forladte udvidelser fundet
```

#### [`core.forum.header.session_dropdown_accessible_label`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.header.session_dropdown_accessible_label%22)

> Toggle session options dropdown menu

```diff
+Vis eller skjul brugermenuen
```

#### [`core.forum.security.browser_on_operating_system`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.browser_on_operating_system%22)

> {browser} on {os}

```diff
+{browser} på {os}
```

#### [`core.forum.security.cannot_terminate_current_session`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.cannot_terminate_current_session%22)

> Cannot terminate the current active session. Log out instead.

```diff
+Den aktive session kan ikke afsluttes her. Log ud i stedet.
```

#### [`core.forum.security.created`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.created%22)

> Created

```diff
+Oprettet
```

#### [`core.forum.security.current_active_session`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.current_active_session%22)

> Current Active Session

```diff
+Denne session
```

#### [`core.forum.security.developer_tokens_heading`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.developer_tokens_heading%22)

> Developer Tokens

```diff
+Udviklernøgler
```

#### [`core.forum.security.empty_text`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.empty_text%22)

> It looks like there is nothing to see here.

```diff
+Det ser ud til, at der ikke er noget at se her.
```

#### [`core.forum.security.global_logout.heading`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.global_logout.heading%22)

> Global Logout

```diff
+Log ud overalt
```

#### [`core.forum.security.global_logout.help_text`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.global_logout.help_text%22)

> Clears current cookie session, terminates all sessions, revokes developer tokens, and invalidates any email confirmation or password reset emails.

```diff
+Rydder den nuværende session, afslutter alle sessioner, tilbagekalder udviklernøgler og gør alle links i e-mails om bekræftelse og ny adgangskode ugyldige.
```

#### [`core.forum.security.global_logout.log_out_button`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.global_logout.log_out_button%22)

> =&gt; core.ref.log\_out

```diff
+=> core.ref.log_out
```

#### [`core.forum.security.hide_access_token`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.hide_access_token%22)

> Hide Token

```diff
+Skjul nøgle
```

#### [`core.forum.security.last_activity`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.last_activity%22)

> Last activity

```diff
+Seneste aktivitet
```

#### [`core.forum.security.never`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.never%22)

> =&gt; core.ref.never

```diff
+=> core.ref.never
```

#### [`core.forum.security.new_access_token_button`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.new_access_token_button%22)

> =&gt; core.ref.new\_token

```diff
+=> core.ref.new_token
```

#### [`core.forum.security.new_access_token_modal.submit_button`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.new_access_token_modal.submit_button%22)

> Create Token

```diff
+Opret nøgle
```

#### [`core.forum.security.new_access_token_modal.title`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.new_access_token_modal.title%22)

> =&gt; core.ref.new\_token

```diff
+=> core.ref.new_token
```

#### [`core.forum.security.new_access_token_modal.title_placeholder`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.new_access_token_modal.title_placeholder%22)

> Title

```diff
+Titel
```

#### [`core.forum.security.revoke_access_token`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.revoke_access_token%22)

> Revoke

```diff
+Tilbagekald
```

#### [`core.forum.security.revoke_access_token_confirmation`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.revoke_access_token_confirmation%22)

> =&gt; core.ref.generic\_confirmation\_message

```diff
+=> core.ref.generic_confirmation_message
```

#### [`core.forum.security.session_terminated`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.session_terminated%22)

> {count, plural, one {Session terminated} other {# Sessions terminated}}.

```diff
+{count, plural, one {Sessionen er afsluttet} other {# sessioner er afsluttet}}.
```

#### [`core.forum.security.session_termination_failed`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.session_termination_failed%22)

> An error occurred while terminating your sessions.

```diff
+Der opstod en fejl, da dine sessioner skulle afsluttes.
```

#### [`core.forum.security.sessions_heading`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.sessions_heading%22)

> Active Sessions

```diff
+Aktive sessioner
```

#### [`core.forum.security.show_access_token`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.show_access_token%22)

> View Token

```diff
+Vis nøgle
```

#### [`core.forum.security.terminate_all_other_sessions`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.terminate_all_other_sessions%22)

> Terminate all other sessions

```diff
+Afslut alle andre sessioner
```

#### [`core.forum.security.terminate_all_other_sessions_confirmation`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.terminate_all_other_sessions_confirmation%22)

> =&gt; core.ref.generic\_confirmation\_message

```diff
+=> core.ref.generic_confirmation_message
```

#### [`core.forum.security.terminate_session`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.terminate_session%22)

> Terminate

```diff
+Afslut
```

#### [`core.forum.security.title`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.title%22)

> =&gt; core.ref.security

```diff
+=> core.ref.security
```

#### [`core.forum.security.token_revoked`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.security.token_revoked%22)

> Token revoked.

```diff
+Nøglen er tilbagekaldt.
```

#### [`core.forum.user.security_link`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.user.security_link%22)

> =&gt; core.ref.security

```diff
+=> core.ref.security
```

#### [`core.forum.user_controls.toggle_dropdown_accessible_label`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.forum.user_controls.toggle_dropdown_accessible_label%22)

> Toggle user controls dropdown menu

```diff
+Vis eller skjul menuen for brugeren
```

#### [`core.lib.connection_restored_message`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.lib.connection_restored_message%22)

> Your connection has been restored.

```diff
+Forbindelsen er genoprettet.
```

#### [`core.lib.datetime_formats.humanTimeShort`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.lib.datetime_formats.humanTimeShort%22)

> D MMM

```diff
+D. MMM
```

#### [`core.lib.debug_button`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.lib.debug_button%22)

> Debug

```diff
+Fejlsøg
```

#### [`core.lib.dropdown.toggle_dropdown_accessible_label`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.lib.dropdown.toggle_dropdown_accessible_label%22)

> Toggle dropdown menu

```diff
+Vis eller skjul menuen
```

#### [`core.lib.error.circular_dependencies_message`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.lib.error.circular_dependencies_message%22)

> Circular dependencies detected: {extensions}. Aborting. Please disable one of the extensions and try again.

```diff
+Udvidelserne afhænger af hinanden i ring: {extensions}. Afbryder. Slå en af udvidelserne fra, og prøv igen.
```

#### [`core.lib.error.generic_cross_origin_message`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.lib.error.generic_cross_origin_message%22)

> Oops! Something went wrong during a cross-origin request. Please reload the page and try again.

```diff
+Ups! Noget gik galt i en forespørgsel til et andet domæne. Genindlæs siden, og prøv igen.
```

#### [`core.lib.error.missing_dependencies_message`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.lib.error.missing_dependencies_message%22)

> Cannot enable {extension} until the following dependencies are enabled: {extensions}

```diff
+{extension} kan ikke slås til, før disse udvidelser er slået til: {extensions}
```

#### [`core.lib.error.network_message`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.lib.error.network_message%22)

> Something seems to be wrong with your connection. Please check your network and try again.

```diff
+Der ser ud til at være problemer med forbindelsen. Tjek dit netværk, og prøv igen.
```

#### [`core.lib.error.offline_message`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.lib.error.offline_message%22)

> You appear to be offline. Please check your connection and try again.

```diff
+Du ser ud til at være offline. Tjek din forbindelse, og prøv igen.
```

#### [`core.ref.custom_footer_text`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.ref.custom_footer_text%22)

> Add HTML to be displayed at the very bottom of the page.

```diff
+Tilføj HTML, der vises allernederst på siden.
```

#### [`core.ref.custom_footer_title`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.ref.custom_footer_title%22)

> Edit Custom Footer

```diff
+Redigér sidefod
```

#### [`core.ref.custom_header_text`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.ref.custom_header_text%22)

> Add HTML to be displayed at the very top of the page, above Flarum's own header.

```diff
+Tilføj HTML, der vises allerøverst på siden, over Flarums egen topbjælke.
```

#### [`core.ref.custom_header_title`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.ref.custom_header_title%22)

> Edit Custom Header

```diff
+Redigér sidehoved
```

#### [`core.ref.generic_confirmation_message`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.ref.generic_confirmation_message%22)

> Are you sure you want to proceed? This action cannot be undone.

```diff
+Er du sikker på, at du vil fortsætte? Det kan ikke fortrydes.
```

#### [`core.ref.never`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.ref.never%22)

> Never

```diff
+Aldrig
```

#### [`core.ref.new_token`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.ref.new_token%22)

> New Token

```diff
+Ny nøgle
```

#### [`core.ref.search_users`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.ref.search_users%22)

> Search users

```diff
+Søg efter brugere
```

#### [`core.ref.security`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.ref.security%22)

> Security

```diff
+Sikkerhed
```

#### [`core.views.confirm_email.submit_button`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.views.confirm_email.submit_button%22)

> =&gt; core.ref.confirm\_email

```diff
+=> core.ref.confirm_email
```

#### [`core.views.error.method_not_allowed`](https://weblate.rob006.net/translate/flarum2/core/da/?q=context%3A%3D%22core.views.error.method_not_allowed%22)

> This page does not support that request method.

```diff
+Siden understøtter ikke den slags forespørgsel.
```


### `flarum-bbcode` (missing)

#### [`flarum-bbcode.forum.quote.wrote`](https://weblate.rob006.net/translate/flarum2/flarum-bbcode/da/?q=context%3A%3D%22flarum-bbcode.forum.quote.wrote%22)

> wrote

```diff
+skrev
```


### `flarum-flags` (missing)

#### [`flarum-flags.forum.flag_post.dismiss_button`](https://weblate.rob006.net/translate/flarum2/flarum-flags/da/?q=context%3A%3D%22flarum-flags.forum.flag_post.dismiss_button%22)

> =&gt; core.ref.okay

```diff
+=> core.ref.okay
```

#### [`flarum-flags.forum.flag_post.submit_button`](https://weblate.rob006.net/translate/flarum2/flarum-flags/da/?q=context%3A%3D%22flarum-flags.forum.flag_post.submit_button%22)

> =&gt; flarum-flags.ref.flag\_post

```diff
+=> flarum-flags.ref.flag_post
```

#### [`flarum-flags.forum.flag_post.title`](https://weblate.rob006.net/translate/flarum2/flarum-flags/da/?q=context%3A%3D%22flarum-flags.forum.flag_post.title%22)

> =&gt; flarum-flags.ref.flag\_post

```diff
+=> flarum-flags.ref.flag_post
```

#### [`flarum-flags.forum.flagged_posts.title`](https://weblate.rob006.net/translate/flarum2/flarum-flags/da/?q=context%3A%3D%22flarum-flags.forum.flagged_posts.title%22)

> =&gt; flarum-flags.ref.flagged\_posts

```diff
+=> flarum-flags.ref.flagged_posts
```

#### [`flarum-flags.forum.flagged_posts.tooltip`](https://weblate.rob006.net/translate/flarum2/flarum-flags/da/?q=context%3A%3D%22flarum-flags.forum.flagged_posts.tooltip%22)

> =&gt; flarum-flags.ref.flagged\_posts

```diff
+=> flarum-flags.ref.flagged_posts
```


### `flarum-likes` (missing)

#### [`flarum-likes.forum.post_likes.load_more_button`](https://weblate.rob006.net/translate/flarum2/flarum-likes/da/?q=context%3A%3D%22flarum-likes.forum.post_likes.load_more_button%22)

> =&gt; core.ref.load\_more

```diff
+=> core.ref.load_more
```


### `flarum-mentions` (missing)

#### [`flarum-mentions.email.group_mentioned.subject`](https://weblate.rob006.net/translate/flarum2/flarum-mentions/da/?q=context%3A%3D%22flarum-mentions.email.group_mentioned.subject%22)

> {mentioner\_display\_name} mentioned a group you're a member of in {title}

```diff
+{mentioner_display_name} nævnte en af dine grupper i {title}
```

#### [`flarum-mentions.forum.group_mention.deleted_text`](https://weblate.rob006.net/translate/flarum2/flarum-mentions/da/?q=context%3A%3D%22flarum-mentions.forum.group_mention.deleted_text%22)

> \[unknown group\]

```diff
+[ukendt gruppe]
```

#### [`flarum-mentions.forum.mentioned_by.load_more_button`](https://weblate.rob006.net/translate/flarum2/flarum-mentions/da/?q=context%3A%3D%22flarum-mentions.forum.mentioned_by.load_more_button%22)

> =&gt; core.ref.load\_more

```diff
+=> core.ref.load_more
```

#### [`flarum-mentions.forum.mentioned_by.title`](https://weblate.rob006.net/translate/flarum2/flarum-mentions/da/?q=context%3A%3D%22flarum-mentions.forum.mentioned_by.title%22)

> Replies to this post

```diff
+Svar på indlægget
```

#### [`flarum-mentions.forum.notifications.group_mentioned_text`](https://weblate.rob006.net/translate/flarum2/flarum-mentions/da/?q=context%3A%3D%22flarum-mentions.forum.notifications.group_mentioned_text%22)

> {username} mentioned a group you're a member of

```diff
+{username} nævnte en gruppe, du er medlem af
```

#### [`flarum-mentions.forum.notifications.others_text`](https://weblate.rob006.net/translate/flarum2/flarum-mentions/da/?q=context%3A%3D%22flarum-mentions.forum.notifications.others_text%22)

> =&gt; core.ref.some\_others

```diff
+=> core.ref.some_others
```

#### [`flarum-mentions.forum.post.mentioned_by_more_text`](https://weblate.rob006.net/translate/flarum2/flarum-mentions/da/?q=context%3A%3D%22flarum-mentions.forum.post.mentioned_by_more_text%22)

> {count} more replies.

```diff
+{count} svar mere.
```

#### [`flarum-mentions.forum.post.others_text`](https://weblate.rob006.net/translate/flarum2/flarum-mentions/da/?q=context%3A%3D%22flarum-mentions.forum.post.others_text%22)

> =&gt; core.ref.some\_others

```diff
+=> core.ref.some_others
```

#### [`flarum-mentions.forum.post.reply_link`](https://weblate.rob006.net/translate/flarum2/flarum-mentions/da/?q=context%3A%3D%22flarum-mentions.forum.post.reply_link%22)

> =&gt; core.ref.reply

```diff
+=> core.ref.reply
```

#### [`flarum-mentions.forum.post.you_text`](https://weblate.rob006.net/translate/flarum2/flarum-mentions/da/?q=context%3A%3D%22flarum-mentions.forum.post.you_text%22)

> =&gt; core.ref.you

```diff
+=> core.ref.you
```

#### [`flarum-mentions.forum.settings.notify_group_mentioned_label`](https://weblate.rob006.net/translate/flarum2/flarum-mentions/da/?q=context%3A%3D%22flarum-mentions.forum.settings.notify_group_mentioned_label%22)

> Someone mentions a group I'm a member of in a post

```diff
+Nogen nævner en gruppe, jeg er medlem af, i et indlæg
```


### `flarum-suspend` (missing)

#### [`flarum-suspend.forum.suspend_user.submit_button`](https://weblate.rob006.net/translate/flarum2/flarum-suspend/da/?q=context%3A%3D%22flarum-suspend.forum.suspend_user.submit_button%22)

> =&gt; core.ref.save\_changes

```diff
+=> core.ref.save_changes
```


### `flarum-tags` (missing)

#### [`flarum-tags.lib.tag_selection_modal.bypass_requirements`](https://weblate.rob006.net/translate/flarum2/flarum-tags/da/?q=context%3A%3D%22flarum-tags.lib.tag_selection_modal.bypass_requirements%22)

> Bypass tag requirements

```diff
+Se bort fra kravene til mærkater
```

#### [`flarum-tags.lib.tag_selection_modal.choose_primary_placeholder`](https://weblate.rob006.net/translate/flarum2/flarum-tags/da/?q=context%3A%3D%22flarum-tags.lib.tag_selection_modal.choose_primary_placeholder%22)

> {count, plural, one {Choose a primary tag} other {Choose # primary tags}}

```diff
+{count, plural, one {Vælg et primært mærkat} other {Vælg # primære mærkater}}
```

#### [`flarum-tags.lib.tag_selection_modal.choose_secondary_placeholder`](https://weblate.rob006.net/translate/flarum2/flarum-tags/da/?q=context%3A%3D%22flarum-tags.lib.tag_selection_modal.choose_secondary_placeholder%22)

> =&gt; flarum-tags.ref.choose\_tags\_placeholder

```diff
+=> flarum-tags.ref.choose_tags_placeholder
```

#### [`flarum-tags.lib.tag_selection_modal.choose_tags_placeholder`](https://weblate.rob006.net/translate/flarum2/flarum-tags/da/?q=context%3A%3D%22flarum-tags.lib.tag_selection_modal.choose_tags_placeholder%22)

> =&gt; flarum-tags.ref.choose\_tags\_placeholder

```diff
+=> flarum-tags.ref.choose_tags_placeholder
```

#### [`flarum-tags.lib.tag_selection_modal.submit_button`](https://weblate.rob006.net/translate/flarum2/flarum-tags/da/?q=context%3A%3D%22flarum-tags.lib.tag_selection_modal.submit_button%22)

> =&gt; core.ref.okay

```diff
+=> core.ref.okay
```

#### [`flarum-tags.lib.tag_selection_modal.title`](https://weblate.rob006.net/translate/flarum2/flarum-tags/da/?q=context%3A%3D%22flarum-tags.lib.tag_selection_modal.title%22)

> =&gt; flarum-tags.ref.choose\_tags

```diff
+=> flarum-tags.ref.choose_tags
```

#### [`flarum-tags.ref.choose_tags`](https://weblate.rob006.net/translate/flarum2/flarum-tags/da/?q=context%3A%3D%22flarum-tags.ref.choose_tags%22)

> Choose Tags

```diff
+Vælg mærkater
```

#### [`flarum-tags.ref.choose_tags_placeholder`](https://weblate.rob006.net/translate/flarum2/flarum-tags/da/?q=context%3A%3D%22flarum-tags.ref.choose_tags_placeholder%22)

> {count, plural, one {Choose 1 more tag} other {Choose # more tags}}

```diff
+{count, plural, one {Vælg 1 mærkat mere} other {Vælg # mærkater mere}}
```


### `fof-byobu` (missing)

#### [`fof-byobu.admin.permission.add_more_than_two_user_recipients`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.admin.permission.add_more_than_two_user_recipients%22)

> Add more than 2 user recipients to private discussion

```diff
+Tilføj mere end 2 brugere som modtagere af en privat diskussion
```

#### [`fof-byobu.admin.permission.create_private_discussions_with_blocking_users`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.admin.permission.create_private_discussions_with_blocking_users%22)

> Create private discussions with users that block it

```diff
+Start private diskussioner med brugere, der har blokeret dem
```

#### [`fof-byobu.admin.permission.create_private_discussions_with_groups`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.admin.permission.create_private_discussions_with_groups%22)

> Create private discussions with groups

```diff
+Start private diskussioner med grupper
```

#### [`fof-byobu.admin.permission.create_private_discussions_with_users`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.admin.permission.create_private_discussions_with_users%22)

> Create private discussions with users

```diff
+Start private diskussioner med brugere
```

#### [`fof-byobu.admin.permission.edit_group_recipients`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.admin.permission.edit_group_recipients%22)

> Edit groups partaking in private discussions

```diff
+Redigér hvilke grupper der deltager i private diskussioner
```

#### [`fof-byobu.admin.permission.edit_user_recipients`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.admin.permission.edit_user_recipients%22)

> Edit users partaking in private discussions

```diff
+Redigér hvilke brugere der deltager i private diskussioner
```

#### [`fof-byobu.admin.permission.make_private_into_public`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.admin.permission.make_private_into_public%22)

> Transform a private discussion into a public discussion

```diff
+Gør en privat diskussion offentlig
```

#### [`fof-byobu.admin.permission.view_private_discussions-when-flagged`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.admin.permission.view_private_discussions-when-flagged%22)

> View private discussions of other users if flagged

```diff
+Se andre brugeres private diskussioner, når de er rapporteret
```

#### [`fof-byobu.admin.settings.badge-icon`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.admin.settings.badge-icon%22)

> Byobu Discussion Badge

```diff
+Ikon for private diskussioner
```

#### [`fof-byobu.admin.settings.delete_on_last_recipient_left`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.admin.settings.delete_on_last_recipient_left%22)

> Delete PDs when the last user leaves

```diff
+Slet private diskussioner, når den sidste bruger forlader dem
```

#### [`fof-byobu.admin.settings.delete_on_last_recipient_left_help`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.admin.settings.delete_on_last_recipient_left_help%22)

> If enabled, PDs will be permanently deleted from the database when the last user leaves. Otherwise, the PD will be soft-deleted/hidden.

```diff
+Er det slået til, slettes diskussionen permanent fra databasen, når den sidste bruger forlader den. Ellers bliver den skjult.
```

#### [`fof-byobu.admin.settings.enable-make-public-option`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.admin.settings.enable-make-public-option%22)

> Enable the "make public" ability

```diff
+Gør det muligt at gøre private diskussioner offentlige
```

#### [`fof-byobu.admin.settings.enable-make-public-option-help`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.admin.settings.enable-make-public-option-help%22)

> Adds the ability for those with permission to remove all recipients, assign a new tag and make the discussion publically visible (accoring to the visibility settings of the chosen tag).

```diff
+Lader dem med tilladelse fjerne alle modtagere, vælge et nyt mærkat og gøre diskussionen synlig efter det valgte mærkats synlighed.
```

#### [`fof-byobu.admin.settings.hide_from_all_discussions_page`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.admin.settings.hide_from_all_discussions_page%22)

> Hide PDs from "All Discussions" page

```diff
+Skjul private diskussioner på siden "Alle diskussioner"
```

#### [`fof-byobu.admin.settings.hide_from_all_discussions_page_help`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.admin.settings.hide_from_all_discussions_page_help%22)

> Private discussions will only be accessible from the "Private Discussions" page or the user profile

```diff
+Private diskussioner kan så kun findes via siden "Private diskussioner" eller brugerprofilen.
```

#### [`fof-byobu.admin.settings.post-event-icon`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.admin.settings.post-event-icon%22)

> Byobu Post Events

```diff
+Ikon for hændelser i private diskussioner
```

#### [`fof-byobu.email.subject.private_discussion_added`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.email.subject.private_discussion_added%22)

> \[Private Discussion\] {display\_name} added you to a private discussion

```diff
+[Privat diskussion] {display_name} har tilføjet dig til en privat diskussion
```

#### [`fof-byobu.email.subject.private_discussion_created`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.email.subject.private_discussion_created%22)

> \[Private Discussion\] {display\_name} started a new private discussion with you

```diff
+[Privat diskussion] {display_name} har startet en privat diskussion med dig
```

#### [`fof-byobu.email.subject.private_discussion_replied`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.email.subject.private_discussion_replied%22)

> \[Private Discussion\] {display\_name} posted in a private discussion

```diff
+[Privat diskussion] {display_name} har skrevet i en privat diskussion
```

#### [`fof-byobu.email.subject.recipient_removed`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.email.subject.recipient_removed%22)

> \[Private Discussion\] {display\_name} left the discussion

```diff
+[Privat diskussion] {display_name} har forladt diskussionen
```

#### [`fof-byobu.forum.badges.is_private.tooltip`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.badges.is_private.tooltip%22)

> Private discussion

```diff
+Privat diskussion
```

#### [`fof-byobu.forum.buttons.add_recipients`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.buttons.add_recipients%22)

> Recipients

```diff
+Modtagere
```

#### [`fof-byobu.forum.buttons.cancel`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.buttons.cancel%22)

> Cancel

```diff
+Annullér
```

#### [`fof-byobu.forum.buttons.edit_recipients`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.buttons.edit_recipients%22)

> Edit Recipients

```diff
+Redigér modtagere
```

#### [`fof-byobu.forum.buttons.make_public`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.buttons.make_public%22)

> Make this discussion public

```diff
+Gør diskussionen offentlig
```

#### [`fof-byobu.forum.buttons.remove_from_discussion`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.buttons.remove_from_discussion%22)

> Leave this private discussion

```diff
+Forlad den private diskussion
```

#### [`fof-byobu.forum.buttons.send_pd`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.buttons.send_pd%22)

> Send {username} a message

```diff
+Send {username} en besked
```

#### [`fof-byobu.forum.buttons.submit`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.buttons.submit%22)

> OK

```diff
+OK
```

#### [`fof-byobu.forum.composer_private_discussion.submit_button`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.composer_private_discussion.submit_button%22)

> Post Private Discussion

```diff
+Opret privat diskussion
```

#### [`fof-byobu.forum.composer_private_discussion.title_placeholder`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.composer_private_discussion.title_placeholder%22)

> Private Discussion Title

```diff
+Diskussionens overskrift
```

#### [`fof-byobu.forum.confirm.make_public`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.confirm.make_public%22)

> Are you sure you want to remove the recipients and make this discussion visible to anyone who can view the assigned tag?

```diff
+Er du sikker på, at du vil fjerne modtagerne og gøre diskussionen synlig for alle, der kan se det valgte mærkat?
```

#### [`fof-byobu.forum.hero.title`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.hero.title%22)

> =&gt; fof-byobu.forum.nav.nav\_item

```diff
+=> fof-byobu.forum.nav.nav_item
```

#### [`fof-byobu.forum.labels.recipients`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.labels.recipients%22)

> {count, plural, one {{count} Recipient} other {{count} Recipients}}

```diff
+{count, plural, one {# modtager} other {# modtagere}}
```

#### [`fof-byobu.forum.modal.help.add_recipients`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.modal.help.add_recipients%22)

> This discussion will only be visible to the users you choose here. At least 1 recipient (other than yourself) is required.

```diff
+Kun de brugere, du vælger her, kan se diskussionen. Der skal være mindst én modtager ud over dig selv.
```

#### [`fof-byobu.forum.modal.help.click_user_to_remove_tooltip`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.modal.help.click_user_to_remove_tooltip%22)

> Click to remove

```diff
+Klik for at fjerne
```

#### [`fof-byobu.forum.modal.help.selected_users`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.modal.help.selected_users%22)

> Click a user's name to remove them.

```diff
+Klik på en brugers navn for at fjerne vedkommende.
```

#### [`fof-byobu.forum.modal.help.update_recipients`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.modal.help.update_recipients%22)

> This discussion will only be visible to the users you choose here.

```diff
+Kun de brugere, du vælger her, kan se diskussionen.
```

#### [`fof-byobu.forum.modal.labels.search_field`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.modal.labels.search_field%22)

> Search for user

```diff
+Søg efter bruger
```

#### [`fof-byobu.forum.modal.labels.selected_users`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.modal.labels.selected_users%22)

> Selected users

```diff
+Valgte brugere
```

#### [`fof-byobu.forum.modal.titles.add_recipients`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.modal.titles.add_recipients%22)

> Add recipients to your discussion

```diff
+Tilføj modtagere til din diskussion
```

#### [`fof-byobu.forum.modal.titles.update_recipients`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.modal.titles.update_recipients%22)

> Update recipients of {title}

```diff
+Redigér modtagerne af {title}
```

#### [`fof-byobu.forum.nav.nav_item`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.nav.nav_item%22)

> Private Discussions

```diff
+Private diskussioner
```

#### [`fof-byobu.forum.nav.start_button`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.nav.start_button%22)

> Discuss Privately

```diff
+Start en privat diskussion
```

#### [`fof-byobu.forum.notifications.pd_added_label`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.notifications.pd_added_label%22)

> Someone adds me to an existing private discussion

```diff
+Nogen tilføjer mig til en eksisterende privat diskussion
```

#### [`fof-byobu.forum.notifications.pd_added_text`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.notifications.pd_added_text%22)

> {username} added you to a private discussion

```diff
+{username} tilføjede dig til en privat diskussion
```

#### [`fof-byobu.forum.notifications.pd_label`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.notifications.pd_label%22)

> Someone includes me in a new private discussion

```diff
+Nogen starter en ny privat diskussion med mig
```

#### [`fof-byobu.forum.notifications.pd_reply_label`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.notifications.pd_reply_label%22)

> Someone posts in a private discussion I'm a recipient of

```diff
+Nogen skriver i en privat diskussion, jeg deltager i
```

#### [`fof-byobu.forum.notifications.pd_reply_text`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.notifications.pd_reply_text%22)

> {username} posted in a private discussion you're a part of

```diff
+{username} skrev i en privat diskussion, du deltager i
```

#### [`fof-byobu.forum.notifications.pd_text`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.notifications.pd_text%22)

> {username} started a new private discussion with you

```diff
+{username} startede en ny privat diskussion med dig
```

#### [`fof-byobu.forum.notifications.pd_user_left_label`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.notifications.pd_user_left_label%22)

> A recipient user leaves a private discussion I'm a part of

```diff
+En modtager forlader en privat diskussion, jeg deltager i
```

#### [`fof-byobu.forum.notifications.pd_user_left_text`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.notifications.pd_user_left_text%22)

> {username} left the private discussion

```diff
+{username} forlod den private diskussion
```

#### [`fof-byobu.forum.post.recipients_modified.added`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.post.recipients_modified.added%22)

> {username} added recipients {added}.

```diff
+{username} tilføjede modtagerne {added}.
```

#### [`fof-byobu.forum.post.recipients_modified.added_and_removed`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.post.recipients_modified.added_and_removed%22)

> {username} added recipients {added} and removed {removed}.

```diff
+{username} tilføjede modtagerne {added} og fjernede {removed}.
```

#### [`fof-byobu.forum.post.recipients_modified.made_public`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.post.recipients_modified.made_public%22)

> {username} removed all recipients and made the discussion public

```diff
+{username} fjernede alle modtagere og gjorde diskussionen offentlig.
```

#### [`fof-byobu.forum.post.recipients_modified.removed`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.post.recipients_modified.removed%22)

> {username} removed recipients {removed}.

```diff
+{username} fjernede modtagerne {removed}.
```

#### [`fof-byobu.forum.post.recipients_modified.removed_self`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.post.recipients_modified.removed_self%22)

> {username} left the private discussion.

```diff
+{username} forlod den private diskussion.
```

#### [`fof-byobu.forum.search.headings.groups`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.search.headings.groups%22)

> Permission Groups

```diff
+Grupper
```

#### [`fof-byobu.forum.user.byobu_link`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.user.byobu_link%22)

> Private Discussions

```diff
+Private diskussioner
```

#### [`fof-byobu.forum.user.dropdown_label`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.user.dropdown_label%22)

> Private Discussions

```diff
+Private diskussioner
```

#### [`fof-byobu.forum.user.settings.block_pd`](https://weblate.rob006.net/translate/flarum2/fof-byobu/da/?q=context%3A%3D%22fof-byobu.forum.user.settings.block_pd%22)

> Block private discussions

```diff
+Bloker private diskussioner
```


### `fof-polls` (missing)

#### [`fof-polls.admin.permissions.change_vote`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.admin.permissions.change_vote%22)

> Change vote

```diff
+Ændr egen stemme
```

#### [`fof-polls.admin.permissions.moderate`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.admin.permissions.moderate%22)

> Edit &amp; remove polls

```diff
+Redigér og fjern afstemninger
```

#### [`fof-polls.admin.permissions.moderate_group`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.admin.permissions.moderate_group%22)

> Edit &amp; remove poll groups

```diff
+Redigér og fjern afstemningsgrupper
```

#### [`fof-polls.admin.permissions.self_edit`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.admin.permissions.self_edit%22)

> Edit created polls (requires post edit permission)

```diff
+Redigér egne afstemninger (kræver tilladelse til at redigere indlæg)
```

#### [`fof-polls.admin.permissions.self_post_edit`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.admin.permissions.self_post_edit%22)

> Edit \*all\* polls on own posts (requires post edit permission)

```diff
+Redigér *alle* afstemninger i egne indlæg (kræver tilladelse til at redigere indlæg)
```

#### [`fof-polls.admin.permissions.start`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.admin.permissions.start%22)

> Start a poll

```diff
+Start en afstemning
```

#### [`fof-polls.admin.permissions.start_global`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.admin.permissions.start_global%22)

> Start a global poll

```diff
+Start en fælles afstemning
```

#### [`fof-polls.admin.permissions.start_group`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.admin.permissions.start_group%22)

> Create poll groups

```diff
+Opret afstemningsgrupper
```

#### [`fof-polls.admin.permissions.upload_images`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.admin.permissions.upload_images%22)

> Allow users to upload images for polls

```diff
+Upload billeder til afstemninger
```

#### [`fof-polls.admin.permissions.view_group`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.admin.permissions.view_group%22)

> View poll groups

```diff
+Se afstemningsgrupper
```

#### [`fof-polls.admin.permissions.view_results_without_voting`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.admin.permissions.view_results_without_voting%22)

> View results without voting

```diff
+Se resultater uden at stemme
```

#### [`fof-polls.admin.permissions.vote`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.admin.permissions.vote%22)

> Vote on polls

```diff
+Stem i afstemninger
```

#### [`fof-polls.forum.answers`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.answers%22)

> Answers

```diff
+Svar
```

#### [`fof-polls.forum.compose.add_title`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.compose.add_title%22)

> Add a Poll

```diff
+Tilføj en afstemning
```

#### [`fof-polls.forum.compose.continue_editing`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.compose.continue_editing%22)

> Continue Editing

```diff
+Fortsæt redigering
```

#### [`fof-polls.forum.compose.draft_saved`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.compose.draft_saved%22)

> Draft saved

```diff
+Kladden er gemt
```

#### [`fof-polls.forum.compose.edit_title`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.compose.edit_title%22)

> Edit Poll

```diff
+Redigér afstemning
```

#### [`fof-polls.forum.compose.polls_manager`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.compose.polls_manager%22)

> Polls Manager

```diff
+Afstemninger
```

#### [`fof-polls.forum.compose.polls_preview`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.compose.polls_preview%22)

> View Poll

```diff
+Se afstemning
```

#### [`fof-polls.forum.compose.publish`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.compose.publish%22)

> Publish

```diff
+Udgiv
```

#### [`fof-polls.forum.compose.save_as_draft`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.compose.save_as_draft%22)

> Save as draft

```diff
+Gem som kladde
```

#### [`fof-polls.forum.compose.schedule`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.compose.schedule%22)

> Schedule

```diff
+Planlæg
```

#### [`fof-polls.forum.compose.schedule_datetime_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.compose.schedule_datetime_label%22)

> Publish at

```diff
+Udgiv
```

#### [`fof-polls.forum.compose.schedule_publication`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.compose.schedule_publication%22)

> Schedule publication

```diff
+Planlæg udgivelse
```

#### [`fof-polls.forum.compose.schedule_publication_edit`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.compose.schedule_publication_edit%22)

> Edit scheduled publication

```diff
+Redigér planlagt udgivelse
```

#### [`fof-polls.forum.compose.schedule_submit`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.compose.schedule_submit%22)

> Schedule

```diff
+Planlæg
```

#### [`fof-polls.forum.compose.submit`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.compose.submit%22)

> Submit

```diff
+Gem
```

#### [`fof-polls.forum.compose.success`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.compose.success%22)

> Poll saved successfully.

```diff
+Afstemningen er gemt.
```

#### [`fof-polls.forum.compose.update_draft`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.compose.update_draft%22)

> Update draft

```diff
+Opdatér kladde
```

#### [`fof-polls.forum.composer_discussion.add_poll`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.composer_discussion.add_poll%22)

> =&gt; fof-polls.forum.moderation.add

```diff
+=> fof-polls.forum.moderation.add
```

#### [`fof-polls.forum.composer_discussion.edit_poll`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.composer_discussion.edit_poll%22)

> =&gt; fof-polls.forum.moderation.edit

```diff
+=> fof-polls.forum.moderation.edit
```

#### [`fof-polls.forum.composer_discussion.no_permission_alert`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.composer_discussion.no_permission_alert%22)

> You do not have permission to start a poll.

```diff
+Du har ikke tilladelse til at starte en afstemning.
```

#### [`fof-polls.forum.days_remaining`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.days_remaining%22)

> Poll ends {time}.

```diff
+Afstemningen slutter {time}.
```

#### [`fof-polls.forum.max_votes_allowed`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.max_votes_allowed%22)

> Poll allows voting for {max, plural, one {# option} other {# options}}.

```diff
+{max, plural, one {Du kan stemme på # svar.} other {Du kan stemme på op til # svar.}}
```

#### [`fof-polls.forum.modal.add_option_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.add_option_label%22)

> Add an Option

```diff
+Tilføj et svar
```

#### [`fof-polls.forum.modal.add_title`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.add_title%22)

> Add a Poll

```diff
+Tilføj en afstemning
```

#### [`fof-polls.forum.modal.allow_change_vote_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.allow_change_vote_label%22)

> Allow users to change their vote

```diff
+Tillad at ændre sin stemme
```

#### [`fof-polls.forum.modal.allow_multiple_votes_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.allow_multiple_votes_label%22)

> Allow people to vote for multiple options

```diff
+Tillad at stemme på flere svar
```

#### [`fof-polls.forum.modal.date_placeholder`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.date_placeholder%22)

> Poll end date (Optional)

```diff
+Slutdato (valgfri)
```

#### [`fof-polls.forum.modal.delete`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.delete%22)

> =&gt; core.ref.delete

```diff
+=> core.ref.delete
```

#### [`fof-polls.forum.modal.edit_title`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.edit_title%22)

> Edit Poll

```diff
+Redigér afstemning
```

#### [`fof-polls.forum.modal.empty_answers`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.empty_answers%22)

> {count, plural, one {# answer is empty — please fill it in or remove it.} other {# answers are empty — please fill them in or remove them.}}

```diff
+{count, plural, one {# svar er tomt: udfyld det, eller fjern det.} other {# svar er tomme: udfyld dem, eller fjern dem.}}
```

#### [`fof-polls.forum.modal.error`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.error%22)

> =&gt; core.lib.error.generic\_message

```diff
+=> core.lib.error.generic_message
```

#### [`fof-polls.forum.modal.hide_votes_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.hide_votes_label%22)

> Hide votes until poll ends

```diff
+Skjul stemmerne, til afstemningen slutter
```

#### [`fof-polls.forum.modal.hide_votes_label_help`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.hide_votes_label_help%22)

> The user who started the poll will always be able to see the votes.

```diff
+Den, der har startet afstemningen, kan altid se stemmerne.
```

#### [`fof-polls.forum.modal.image_option_placeholder`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.image_option_placeholder%22)

> Image URL (optional)

```diff
+Billedadresse (valgfri)
```

#### [`fof-polls.forum.modal.include_question`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.include_question%22)

> You must include a question

```diff
+Afstemningen skal have et spørgsmål
```

#### [`fof-polls.forum.modal.max`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.max%22)

> You can have a maximum of {max} answers

```diff
+Der kan højst være {max} svar
```

#### [`fof-polls.forum.modal.max_votes_help`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.max_votes_help%22)

> Set to 0 to allow users to vote for all options.

```diff
+Sæt til 0 for at tillade stemmer på alle svar.
```

#### [`fof-polls.forum.modal.max_votes_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.max_votes_label%22)

> Max votes per user

```diff
+Maksimalt antal stemmer pr. bruger
```

#### [`fof-polls.forum.modal.min`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.min%22)

> You must include a minimum of 2 answers

```diff
+Der skal være mindst 2 svar
```

#### [`fof-polls.forum.modal.no_voters`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.no_voters%22)

> No Votes

```diff
+Ingen stemmer
```

#### [`fof-polls.forum.modal.option_placeholder`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.option_placeholder%22)

> Answer

```diff
+Svar
```

#### [`fof-polls.forum.modal.options_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.options_label%22)

> Answers

```diff
+Svar
```

#### [`fof-polls.forum.modal.poll_image.alt_help_text`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.poll_image.alt_help_text%22)

> This text is required when an image is set, it will be displayed if the image fails to load.

```diff
+Skal udfyldes, når der er et billede. Teksten vises, hvis billedet ikke kan indlæses.
```

#### [`fof-polls.forum.modal.poll_image.alt_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.poll_image.alt_label%22)

> Image Alt Text

```diff
+Alternativ tekst til billedet
```

#### [`fof-polls.forum.modal.poll_image.help`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.poll_image.help%22)

> Upload an image to be displayed alongside the poll (optional).

```diff
+Upload et billede, der vises sammen med afstemningen (valgfrit).
```

#### [`fof-polls.forum.modal.poll_image.label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.poll_image.label%22)

> Poll Image

```diff
+Billede til afstemningen
```

#### [`fof-polls.forum.modal.poll_option_image.help`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.poll_option_image.help%22)

> Upload an image to be displayed alongside the poll answer (optional).

```diff
+Upload et billede, der vises sammen med svaret (valgfrit).
```

#### [`fof-polls.forum.modal.poll_option_image.label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.poll_option_image.label%22)

> Poll Answer Image

```diff
+Billede til svaret
```

#### [`fof-polls.forum.modal.public_poll_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.public_poll_label%22)

> Allow people to see who voted

```diff
+Vis hvem der har stemt
```

#### [`fof-polls.forum.modal.question_placeholder`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.question_placeholder%22)

> Question

```diff
+Spørgsmål
```

#### [`fof-polls.forum.modal.submit`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.submit%22)

> Submit

```diff
+Gem
```

#### [`fof-polls.forum.modal.subtitle_placeholder`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.subtitle_placeholder%22)

> Subtitle/Description (optional)

```diff
+Undertitel eller beskrivelse (valgfri)
```

#### [`fof-polls.forum.modal.tooltip.options.add-button`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.modal.tooltip.options.add-button%22)

> Add Answer

```diff
+Tilføj svar
```

#### [`fof-polls.forum.moderation.add`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.moderation.add%22)

> Add Poll

```diff
+Tilføj afstemning
```

#### [`fof-polls.forum.moderation.delete`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.moderation.delete%22)

> Remove Poll

```diff
+Fjern afstemning
```

#### [`fof-polls.forum.moderation.delete_confirm`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.moderation.delete_confirm%22)

> Are you sure you want to delete this poll?

```diff
+Er du sikker på, at du vil slette afstemningen?
```

#### [`fof-polls.forum.moderation.edit`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.moderation.edit%22)

> Edit Poll

```diff
+Redigér afstemning
```

#### [`fof-polls.forum.no_permission`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.no_permission%22)

> You don't have permission to vote

```diff
+Du har ikke tilladelse til at stemme
```

#### [`fof-polls.forum.page.nav`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.page.nav%22)

> Polls

```diff
+Afstemninger
```

#### [`fof-polls.forum.page.nav-all`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.page.nav-all%22)

> All Global Polls

```diff
+Alle fælles afstemninger
```

#### [`fof-polls.forum.page.nav-groups`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.page.nav-groups%22)

> Poll Groups

```diff
+Afstemningsgrupper
```

#### [`fof-polls.forum.poll.cannot_change_vote`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll.cannot_change_vote%22)

> You cannot change your vote after voting.

```diff
+Du kan ikke ændre din stemme, når du har stemt.
```

#### [`fof-polls.forum.poll.cannot_start_poll_button`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll.cannot_start_poll_button%22)

> Cannot Start Poll

```diff
+Kan ikke starte en afstemning
```

#### [`fof-polls.forum.poll.draft_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll.draft_label%22)

> Draft

```diff
+Kladde
```

#### [`fof-polls.forum.poll.scheduled_error_tooltip`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll.scheduled_error_tooltip%22)

> This scheduled publication failed. Open the poll to see why.

```diff
+Den planlagte udgivelse mislykkedes. Åbn afstemningen for at se hvorfor.
```

#### [`fof-polls.forum.poll.scheduled_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll.scheduled_label%22)

> Scheduled for {date}

```diff
+Planlagt til {date}
```

#### [`fof-polls.forum.poll.start_poll_button`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll.start_poll_button%22)

> Start Global Poll

```diff
+Start en fælles afstemning
```

#### [`fof-polls.forum.poll.submit_button`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll.submit_button%22)

> Vote

```diff
+Stem
```

#### [`fof-polls.forum.poll.total_votes`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll.total_votes%22)

> {count, plural, one {# vote was given} other {# votes were given}}

```diff
+{count, plural, one {Der er afgivet # stemme} other {Der er afgivet # stemmer}}
```

#### [`fof-polls.forum.poll_controls.cancel_schedule_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_controls.cancel_schedule_label%22)

> Cancel scheduled publication

```diff
+Annullér planlagt udgivelse
```

#### [`fof-polls.forum.poll_controls.cancel_schedule_success`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_controls.cancel_schedule_success%22)

> Scheduled publication cancelled.

```diff
+Den planlagte udgivelse er annulleret.
```

#### [`fof-polls.forum.poll_controls.delete_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_controls.delete_confirmation%22)

> Are you sure you want to delete this poll?

```diff
+Er du sikker på, at du vil slette afstemningen?
```

#### [`fof-polls.forum.poll_controls.delete_error_message`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_controls.delete_error_message%22)

> There went something wrong while deleting the poll.

```diff
+Noget gik galt, da afstemningen skulle slettes.
```

#### [`fof-polls.forum.poll_controls.delete_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_controls.delete_label%22)

> =&gt; core.ref.delete

```diff
+=> core.ref.delete
```

#### [`fof-polls.forum.poll_controls.delete_success_message`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_controls.delete_success_message%22)

> Poll deleted successfully.

```diff
+Afstemningen er slettet.
```

#### [`fof-polls.forum.poll_controls.edit_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_controls.edit_label%22)

> =&gt; core.ref.edit

```diff
+=> core.ref.edit
```

#### [`fof-polls.forum.poll_controls.edit_schedule_publish_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_controls.edit_schedule_publish_label%22)

> Edit scheduled publication

```diff
+Redigér planlagt udgivelse
```

#### [`fof-polls.forum.poll_controls.publish_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_controls.publish_label%22)

> Publish now

```diff
+Udgiv nu
```

#### [`fof-polls.forum.poll_controls.publish_success`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_controls.publish_success%22)

> Poll published.

```diff
+Afstemningen er udgivet.
```

#### [`fof-polls.forum.poll_controls.schedule_publish_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_controls.schedule_publish_label%22)

> Schedule publication

```diff
+Planlæg udgivelse
```

#### [`fof-polls.forum.poll_controls.unpublish_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_controls.unpublish_confirmation%22)

> Move this poll back to draft? It will disappear from the showcase.

```diff
+Gør afstemningen til kladde igen? Den forsvinder fra oversigten.
```

#### [`fof-polls.forum.poll_controls.unpublish_error_has_votes`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_controls.unpublish_error_has_votes%22)

> Cannot unpublish — the poll already has votes. Delete it instead.

```diff
+Afstemningen kan ikke gøres til kladde, fordi der allerede er stemt. Slet den i stedet.
```

#### [`fof-polls.forum.poll_controls.unpublish_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_controls.unpublish_label%22)

> Move back to draft

```diff
+Gør til kladde igen
```

#### [`fof-polls.forum.poll_controls.unpublish_success`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_controls.unpublish_success%22)

> Poll moved to draft.

```diff
+Afstemningen er gjort til kladde igen.
```

#### [`fof-polls.forum.poll_controls.view_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_controls.view_label%22)

> =&gt; core.ref.view

```diff
+=> core.ref.view
```

#### [`fof-polls.forum.poll_ended`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_ended%22)

> This poll has ended.

```diff
+Afstemningen er slut.
```

#### [`fof-polls.forum.poll_form.delete`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_form.delete%22)

> Delete Poll

```diff
+Slet afstemning
```

#### [`fof-polls.forum.poll_form.error`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_form.error%22)

> There was an error saving the poll, please contact any administrator.

```diff
+Afstemningen kunne ikke gemmes. Kontakt en administrator.
```

#### [`fof-polls.forum.poll_groups.composer.add_title`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_groups.composer.add_title%22)

> Add Poll Group

```diff
+Tilføj afstemningsgruppe
```

#### [`fof-polls.forum.poll_groups.composer.delete`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_groups.composer.delete%22)

> Delete Poll Group

```diff
+Slet afstemningsgruppe
```

#### [`fof-polls.forum.poll_groups.composer.edit_title`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_groups.composer.edit_title%22)

> Edit Poll Group

```diff
+Redigér afstemningsgruppe
```

#### [`fof-polls.forum.poll_groups.composer.groups_manager`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_groups.composer.groups_manager%22)

> Poll Groups Manager

```diff
+Afstemningsgrupper
```

#### [`fof-polls.forum.poll_groups.composer.save_changes`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_groups.composer.save_changes%22)

> =&gt; core.ref.save\_changes

```diff
+=> core.ref.save_changes
```

#### [`fof-polls.forum.poll_groups.composer.success`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_groups.composer.success%22)

> Poll group saved successfully.

```diff
+Afstemningsgruppen er gemt.
```

#### [`fof-polls.forum.poll_groups.composer.view_group`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_groups.composer.view_group%22)

> View Poll Group

```diff
+Se afstemningsgruppe
```

#### [`fof-polls.forum.poll_groups.controls.add_poll_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_groups.controls.add_poll_label%22)

> Add Poll

```diff
+Tilføj afstemning
```

#### [`fof-polls.forum.poll_groups.controls.delete_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_groups.controls.delete_confirmation%22)

> Are you sure you want to delete this poll group?

```diff
+Er du sikker på, at du vil slette afstemningsgruppen?
```

#### [`fof-polls.forum.poll_groups.controls.delete_error_message`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_groups.controls.delete_error_message%22)

> There went something wrong while deleting the poll group.

```diff
+Noget gik galt, da afstemningsgruppen skulle slettes.
```

#### [`fof-polls.forum.poll_groups.controls.delete_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_groups.controls.delete_label%22)

> =&gt; core.ref.delete

```diff
+=> core.ref.delete
```

#### [`fof-polls.forum.poll_groups.controls.delete_success_message`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_groups.controls.delete_success_message%22)

> Poll group deleted successfully.

```diff
+Afstemningsgruppen er slettet.
```

#### [`fof-polls.forum.poll_groups.controls.edit_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_groups.controls.edit_label%22)

> =&gt; core.ref.edit

```diff
+=> core.ref.edit
```

#### [`fof-polls.forum.poll_groups.controls.view_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_groups.controls.view_label%22)

> View Poll Group

```diff
+Se afstemningsgruppe
```

#### [`fof-polls.forum.poll_groups.list_page.add_poll_button`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_groups.list_page.add_poll_button%22)

> Add Poll to Group

```diff
+Tilføj afstemning til gruppen
```

#### [`fof-polls.forum.poll_groups.list_page.cannot_start_poll_group_button`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_groups.list_page.cannot_start_poll_group_button%22)

> Cannot Start a Poll Group

```diff
+Kan ikke starte en afstemningsgruppe
```

#### [`fof-polls.forum.poll_groups.list_page.empty_text`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_groups.list_page.empty_text%22)

> It looks as though there are no poll groups here.

```diff
+Det ser ud til, at der ikke er nogen afstemningsgrupper her.
```

#### [`fof-polls.forum.poll_groups.list_page.load_more_button`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_groups.list_page.load_more_button%22)

> =&gt; core.ref.load\_more

```diff
+=> core.ref.load_more
```

#### [`fof-polls.forum.poll_groups.list_page.no_polls`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_groups.list_page.no_polls%22)

> There are no polls in this group.

```diff
+Der er ingen afstemninger i gruppen.
```

#### [`fof-polls.forum.poll_groups.list_page.start_poll_group_button`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_groups.list_page.start_poll_group_button%22)

> Start a Poll Group

```diff
+Start en afstemningsgruppe
```

#### [`fof-polls.forum.poll_groups.list_page.title`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_groups.list_page.title%22)

> Poll Groups

```diff
+Afstemningsgrupper
```

#### [`fof-polls.forum.poll_never_ends`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.poll_never_ends%22)

> Poll never ends

```diff
+Afstemningen slutter ikke
```

#### [`fof-polls.forum.polls_count`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.polls_count%22)

> {count, plural, one { {count} vote} other {{count} votes}}

```diff
+{count, plural, one {# stemme} other {# stemmer}}
```

#### [`fof-polls.forum.polls_list.empty_text`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.polls_list.empty_text%22)

> It looks as though there are no community wide polls here.

```diff
+Det ser ud til, at der ikke er nogen fælles afstemninger her.
```

#### [`fof-polls.forum.polls_list.load_more_button`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.polls_list.load_more_button%22)

> =&gt; core.ref.load\_more

```diff
+=> core.ref.load_more
```

#### [`fof-polls.forum.polls_list.sort_dropdown.least_voted`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.polls_list.sort_dropdown.least_voted%22)

> Least Voted

```diff
+Færrest stemmer
```

#### [`fof-polls.forum.polls_list.sort_dropdown.most_voted`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.polls_list.sort_dropdown.most_voted%22)

> Most Voted

```diff
+Flest stemmer
```

#### [`fof-polls.forum.polls_list.sort_dropdown.newest`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.polls_list.sort_dropdown.newest%22)

> Newest

```diff
+Nyeste
```

#### [`fof-polls.forum.polls_list.sort_dropdown.oldest`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.polls_list.sort_dropdown.oldest%22)

> Oldest

```diff
+Ældste
```

#### [`fof-polls.forum.polls_list.sort_dropdown.sort_dropdown.default`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.polls_list.sort_dropdown.sort_dropdown.default%22)

> =&gt; fof-polls.forum.polls\_list.sort\_dropdown.newest

```diff
+=> fof-polls.forum.polls_list.sort_dropdown.newest
```

#### [`fof-polls.forum.polls_list.status_filter.all`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.polls_list.status_filter.all%22)

> All

```diff
+Alle
```

#### [`fof-polls.forum.polls_list.status_filter.draft`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.polls_list.status_filter.draft%22)

> Drafts

```diff
+Kladder
```

#### [`fof-polls.forum.polls_list.status_filter.published`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.polls_list.status_filter.published%22)

> Published

```diff
+Udgivet
```

#### [`fof-polls.forum.polls_page.title`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.polls_page.title%22)

> Polls

```diff
+Afstemninger
```

#### [`fof-polls.forum.public_poll`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.public_poll%22)

> View voters

```diff
+Se hvem der har stemt
```

#### [`fof-polls.forum.showcase.active-polls`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.showcase.active-polls%22)

> Active Polls

```diff
+Aktive afstemninger
```

#### [`fof-polls.forum.showcase.ended-polls`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.showcase.ended-polls%22)

> Concluded Polls

```diff
+Afsluttede afstemninger
```

#### [`fof-polls.forum.showcase.no-active-polls`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.showcase.no-active-polls%22)

> There are no active polls at the moment.

```diff
+Der er ingen aktive afstemninger lige nu.
```

#### [`fof-polls.forum.showcase.no-recent-polls`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.showcase.no-recent-polls%22)

> There are no recently ended polls at the moment.

```diff
+Der er ingen nyligt afsluttede afstemninger.
```

#### [`fof-polls.forum.tooltip.badge`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.tooltip.badge%22)

> Poll

```diff
+Afstemning
```

#### [`fof-polls.forum.tooltip.votes`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.tooltip.votes%22)

> {count, plural, one {# vote} other {# votes}}

```diff
+{count, plural, one {# stemme} other {# stemmer}}
```

#### [`fof-polls.forum.upload_image.remove_button`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.upload_image.remove_button%22)

> Delete Image

```diff
+Slet billede
```

#### [`fof-polls.forum.upload_image.upload_button`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.upload_image.upload_button%22)

> Upload Image

```diff
+Upload billede
```

#### [`fof-polls.forum.votes_modal.title`](https://weblate.rob006.net/translate/flarum2/fof-polls/da/?q=context%3A%3D%22fof-polls.forum.votes_modal.title%22)

> Voters

```diff
+Hvem har stemt
```


### `fof-upload` (missing)

#### [`fof-upload.admin.permissions.access_shared_label`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.admin.permissions.access_shared_label%22)

> Access shared files in Media Manager

```diff
+Brug delte filer i mediebiblioteket
```

#### [`fof-upload.admin.permissions.download_label`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.admin.permissions.download_label%22)

> Download files

```diff
+Hent filer
```

#### [`fof-upload.admin.permissions.view_user_uploads_label`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.admin.permissions.view_user_uploads_label%22)

> View user uploads

```diff
+Se brugernes filer
```

#### [`fof-upload.api.upload_errors.cannot_write_to_disk`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.api.upload_errors.cannot_write_to_disk%22)

> Cannot write to disk.

```diff
+Filen kunne ikke gemmes på serveren.
```

#### [`fof-upload.api.upload_errors.could_not_detect_mime`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.api.upload_errors.could_not_detect_mime%22)

> Could not detect the MIME type of this file, please try again.

```diff
+Filtypen kunne ikke genkendes. Prøv igen.
```

#### [`fof-upload.api.upload_errors.forbidden_type`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.api.upload_errors.forbidden_type%22)

> Uploading files of this type is not allowed.

```diff
+Filer af denne type må ikke uploades.
```

#### [`fof-upload.api.upload_errors.max_upload_file_size_form`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.api.upload_errors.max_upload_file_size_form%22)

> Upload max filesize limit reached from form.

```diff
+Filen er større end formularens grænse.
```

#### [`fof-upload.api.upload_errors.max_upload_file_size_ini`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.api.upload_errors.max_upload_file_size_ini%22)

> Upload max filesize limit reached from php.ini.

```diff
+Filen er større end serverens grænse.
```

#### [`fof-upload.api.upload_errors.no_file_uploaded`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.api.upload_errors.no_file_uploaded%22)

> No file uploaded.

```diff
+Der blev ikke uploadet nogen fil.
```

#### [`fof-upload.api.upload_errors.no_files_made_it_to_upload`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.api.upload_errors.no_files_made_it_to_upload%22)

> Please upload files no larger than {max} kb.

```diff
+Upload filer på højst {max} kB.
```

#### [`fof-upload.api.upload_errors.no_upload_tmp_folder`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.api.upload_errors.no_upload_tmp_folder%22)

> No tmp folder for uploading files.

```diff
+Serveren mangler en midlertidig mappe til uploads.
```

#### [`fof-upload.api.upload_errors.partial_upload`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.api.upload_errors.partial_upload%22)

> Partial upload.

```diff
+Filen blev kun delvist uploadet.
```

#### [`fof-upload.api.upload_errors.unsupported_type`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.api.upload_errors.unsupported_type%22)

> Upload adapter does not support the provided mime type: {mime}.

```diff
+Filtypen {mime} understøttes ikke af lageret.
```

#### [`fof-upload.api.upload_errors.upload_blocked_by_php_extension`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.api.upload_errors.upload_blocked_by_php_extension%22)

> A php extension blocked the upload.

```diff
+En PHP-udvidelse blokerede uploadet.
```

#### [`fof-upload.forum.buttons.attach`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.forum.buttons.attach%22)

> Attach

```diff
+Vedhæft
```

#### [`fof-upload.forum.buttons.cancel`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.forum.buttons.cancel%22)

> Cancel

```diff
+Annullér
```

#### [`fof-upload.forum.buttons.media`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.forum.buttons.media%22)

> My media

```diff
+Mine filer
```

#### [`fof-upload.forum.buttons.shared_media`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.forum.buttons.shared_media%22)

> Shared media

```diff
+Delte filer
```

#### [`fof-upload.forum.buttons.upload`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.forum.buttons.upload%22)

> Upload

```diff
+Upload
```

#### [`fof-upload.forum.buttons.upload_shared`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.forum.buttons.upload_shared%22)

> Shared

```diff
+Delte
```

#### [`fof-upload.forum.buttons.user_uploads`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.forum.buttons.user_uploads%22)

> User uploads

```diff
+Brugernes filer
```

#### [`fof-upload.forum.media_manager`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.forum.media_manager%22)

> Media manager

```diff
+Mediebibliotek
```

#### [`fof-upload.forum.states.error`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.forum.states.error%22)

> Error

```diff
+Fejl
```

#### [`fof-upload.forum.states.loading`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.forum.states.loading%22)

> Uploading

```diff
+Uploader
```

#### [`fof-upload.forum.text_preview.collapse`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.forum.text_preview.collapse%22)

> Collapse preview

```diff
+Vis mindre
```

#### [`fof-upload.forum.text_preview.error`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.forum.text_preview.error%22)

> Error previewing file. It may have been deleted, or the provided file ID is invalid.
>

```diff
+Filen kan ikke vises. Den kan være slettet, eller henvisningen til den er ugyldig.
+
```

#### [`fof-upload.forum.text_preview.expand`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.forum.text_preview.expand%22)

> Expand preview

```diff
+Vis hele filen
```

#### [`fof-upload.forum.text_preview.no_snippet`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.forum.text_preview.no_snippet%22)

> &lt;no preview snippet available&gt;

```diff
+(ingen forhåndsvisning)
```

#### [`fof-upload.forum.text_preview.no_snippet_preview`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.forum.text_preview.no_snippet_preview%22)

> &lt;preview will appear here after posting&gt;

```diff
+(forhåndsvisningen vises her, når indlægget er sendt)
```

#### [`fof-upload.forum.validation.max_size`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.forum.validation.max_size%22)

> Uploads over {max} kb are not accepted.

```diff
+Filer over {max} kB kan ikke uploades.
```

#### [`fof-upload.lib.file_list.confirm_selection_btn`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.confirm_selection_btn%22)

> {fileCount, plural, =0 {None selected} one {Select file} other {Select files}}

```diff
+{fileCount, plural, =0 {Ingen valgt} one {Vælg fil} other {Vælg filer}}
```

#### [`fof-upload.lib.file_list.delete_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.delete_confirmation%22)

> Are you sure you want to delete "{fileName}"?

```diff
+Er du sikker på, at du vil slette "{fileName}"?
```

#### [`fof-upload.lib.file_list.delete_file_a11y_label`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.delete_file_a11y_label%22)

> Delete file "{fileName}"

```diff
+Slet filen "{fileName}"
```

#### [`fof-upload.lib.file_list.empty`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.empty%22)

> There are no files to show.

```diff
+Der er ingen filer at vise.
```

#### [`fof-upload.lib.file_list.hide_file.btn_a11y_label_hide`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.hide_file.btn_a11y_label_hide%22)

> Hide "{fileName}" from media manager

```diff
+Skjul "{fileName}" i mediebiblioteket
```

#### [`fof-upload.lib.file_list.hide_file.btn_a11y_label_show`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.hide_file.btn_a11y_label_show%22)

> Show "{fileName}" in media manager

```diff
+Vis "{fileName}" i mediebiblioteket
```

#### [`fof-upload.lib.file_list.hide_file.hide_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.hide_file.hide_confirmation%22)

> Are you sure you want to hide "{fileName}"? Hiding a file will only remove it from your media manager and will not affect existing posts.

```diff
+Er du sikker på, at du vil skjule "{fileName}"? Filen forsvinder kun fra dit mediebibliotek, ikke fra indlæg, der bruger den.
```

#### [`fof-upload.lib.file_list.hide_file.hide_fail`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.hide_file.hide_fail%22)

> Couldn't hide file "{fileName}"

```diff
+Filen "{fileName}" kunne ikke skjules
```

#### [`fof-upload.lib.file_list.hide_file.hide_success`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.hide_file.hide_success%22)

> File hidden

```diff
+Filen er skjult
```

#### [`fof-upload.lib.file_list.hide_file.loading`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.hide_file.loading%22)

> Hiding file...

```diff
+Skjuler filen ...
```

#### [`fof-upload.lib.file_list.hide_file.show_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.hide_file.show_confirmation%22)

> Are you sure you want to show "{fileName}"? Showing a file will make it visible in your media manager.

```diff
+Er du sikker på, at du vil vise "{fileName}"? Filen bliver synlig i dit mediebibliotek.
```

#### [`fof-upload.lib.file_list.hide_file.show_fail`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.hide_file.show_fail%22)

> Couldn't show file "{fileName}"

```diff
+Filen "{fileName}" kunne ikke vises
```

#### [`fof-upload.lib.file_list.hide_file.show_success`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.hide_file.show_success%22)

> File shown

```diff
+Filen vises
```

#### [`fof-upload.lib.file_list.hide_shared_file.btn_a11y_label_hide`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.hide_shared_file.btn_a11y_label_hide%22)

> Make "{fileName}" private (no public URL)

```diff
+Gør "{fileName}" privat (uden offentlig adresse)
```

#### [`fof-upload.lib.file_list.hide_shared_file.btn_a11y_label_show`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.hide_shared_file.btn_a11y_label_show%22)

> Make "{fileName}" public (with public URL)

```diff
+Gør "{fileName}" offentlig (med offentlig adresse)
```

#### [`fof-upload.lib.file_list.hide_shared_file.hide_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.hide_shared_file.hide_confirmation%22)

> Are you sure you want to make "{fileName}" private? Making a file private will remove its public URL, but it will not affect existing posts. It will also no longer be visible in the media manager to unauthorized users.

```diff
+Er du sikker på, at du vil gøre "{fileName}" privat? Filen mister sin offentlige adresse, men indlæg, der bruger den, berøres ikke. Brugere uden adgang kan heller ikke længere se den i mediebiblioteket.
```

#### [`fof-upload.lib.file_list.hide_shared_file.hide_fail`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.hide_shared_file.hide_fail%22)

> Couldn't make file "{fileName}" private

```diff
+Filen "{fileName}" kunne ikke gøres privat
```

#### [`fof-upload.lib.file_list.hide_shared_file.hide_success`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.hide_shared_file.hide_success%22)

> File made private

```diff
+Filen er gjort privat
```

#### [`fof-upload.lib.file_list.hide_shared_file.loading`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.hide_shared_file.loading%22)

> Making file private...

```diff
+Gør filen privat ...
```

#### [`fof-upload.lib.file_list.hide_shared_file.show_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.hide_shared_file.show_confirmation%22)

> Are you sure you want to make "{fileName}" public? Making a file public will make it accessible to anyone with a public URL and anyone can share it using the media manager.

```diff
+Er du sikker på, at du vil gøre "{fileName}" offentlig? Alle med adressen kan så se den, og alle kan dele den via mediebiblioteket.
```

#### [`fof-upload.lib.file_list.hide_shared_file.show_fail`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.hide_shared_file.show_fail%22)

> Couldn't make file "{fileName}" public

```diff
+Filen "{fileName}" kunne ikke gøres offentlig
```

#### [`fof-upload.lib.file_list.hide_shared_file.show_success`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.hide_shared_file.show_success%22)

> File made public

```diff
+Filen er gjort offentlig
```

#### [`fof-upload.lib.file_list.load_more_files_btn`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.load_more_files_btn%22)

> Load more files

```diff
+Hent flere filer
```

#### [`fof-upload.lib.file_list.loading`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.loading%22)

> Loading files...

```diff
+Henter filer ...
```

#### [`fof-upload.lib.file_list.modal_empty_desktop`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.modal_empty_desktop%22)

> Your file list is empty. Click the button or drag a file here to upload.

```diff
+Du har ingen filer endnu. Klik på knappen, eller træk en fil hertil for at uploade.
```

#### [`fof-upload.lib.file_list.modal_empty_phone`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.modal_empty_phone%22)

> Your file list is empty. Tap the button above to upload a file.

```diff
+Du har ingen filer endnu. Tryk på knappen ovenfor for at uploade en fil.
```

#### [`fof-upload.lib.file_list.release_to_upload`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.release_to_upload%22)

> Release to upload

```diff
+Slip for at uploade
```

#### [`fof-upload.lib.file_list.select_file_a11y_label`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.file_list.select_file_a11y_label%22)

> Select file "{fileName}"

```diff
+Vælg filen "{fileName}"
```

#### [`fof-upload.lib.upload-shared-file-modal.dropzone`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.upload-shared-file-modal.dropzone%22)

> Drag and drop files here or click to browse

```diff
+Træk filer hertil, eller klik for at vælge
```

#### [`fof-upload.lib.upload-shared-file-modal.hide-from-media-gallery`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.upload-shared-file-modal.hide-from-media-gallery%22)

> Hide from user's media gallery

```diff
+Skjul i brugernes mediebibliotek
```

#### [`fof-upload.lib.upload-shared-file-modal.title`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.upload-shared-file-modal.title%22)

> New shared file

```diff
+Ny delt fil
```

#### [`fof-upload.lib.upload-shared-file-modal.upload`](https://weblate.rob006.net/translate/flarum2/fof-upload/da/?q=context%3A%3D%22fof-upload.lib.upload-shared-file-modal.upload%22)

> Upload

```diff
+Upload
```

<!-- {% endraw %} -->
