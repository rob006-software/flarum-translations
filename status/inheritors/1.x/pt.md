# Portuguese inherited translations differences

Translations for Portuguese (`pt`) are inherited from Flarum 1.x, but they can be adjusted
independently after inheritance. This page lists all strings which have the same source string on both
sides, but do not match between them: **0** are translated differently and **1558** are
translated only in `pt`. Altogether they cover **45** components.

<!-- {% raw %} -->


## Contents

| Component | Missing translations |
| --- | --- |
| `core` | [33](#core-missing) |
| `flarum-audit` | [93](#flarum-audit-missing) |
| `flarum-extension-manager` | [104](#flarum-extension-manager-missing) |
| `flarum-gdpr` | [74](#flarum-gdpr-missing) |
| `flarum-sticky` | [1](#flarum-sticky-missing) |
| `flarum-suspend` | [11](#flarum-suspend-missing) |
| `fof-anti-spam` | [53](#fof-anti-spam-missing) |
| `fof-ban-ips` | [44](#fof-ban-ips-missing) |
| `fof-byobu` | [17](#fof-byobu-missing) |
| `fof-default-group` | [1](#fof-default-group-missing) |
| `fof-default-user-preferences` | [11](#fof-default-user-preferences-missing) |
| `fof-discussion-thumbnail` | [1](#fof-discussion-thumbnail-missing) |
| `fof-disposable-emails` | [1](#fof-disposable-emails-missing) |
| `fof-first-post-approval` | [7](#fof-first-post-approval-missing) |
| `fof-follow-tags` | [34](#fof-follow-tags-missing) |
| `fof-formatting` | [7](#fof-formatting-missing) |
| `fof-horizon` | [25](#fof-horizon-missing) |
| `fof-ignore-users` | [9](#fof-ignore-users-missing) |
| `fof-links` | [15](#fof-links-missing) |
| `fof-masquerade` | [39](#fof-masquerade-missing) |
| `fof-merge-discussions` | [21](#fof-merge-discussions-missing) |
| `fof-moderator-notes` | [1](#fof-moderator-notes-missing) |
| `fof-moderator-warnings` | [4](#fof-moderator-warnings-missing) |
| `fof-move-posts` | [29](#fof-move-posts-missing) |
| `fof-oauth` | [14](#fof-oauth-missing) |
| `fof-pages` | [29](#fof-pages-missing) |
| `fof-polls` | [32](#fof-polls-missing) |
| `fof-profile-image-crop` | [3](#fof-profile-image-crop-missing) |
| `fof-pwa` | [40](#fof-pwa-missing) |
| `fof-seo` | [195](#fof-seo-missing) |
| `fof-share-social` | [20](#fof-share-social-missing) |
| `fof-signature` | [17](#fof-signature-missing) |
| `fof-sitemap` | [15](#fof-sitemap-missing) |
| `fof-split` | [1](#fof-split-missing) |
| `fof-terms` | [48](#fof-terms-missing) |
| `fof-upload` | [144](#fof-upload-missing) |
| `fof-user-bio` | [12](#fof-user-bio-missing) |
| `fof-username-request` | [67](#fof-username-request-missing) |
| `fof-webhooks` | [73](#fof-webhooks-missing) |
| `huseyinfiliz-diff` | [64](#huseyinfiliz-diff-missing) |
| `ianm-follow-users` | [47](#ianm-follow-users-missing) |
| `ianm-html-head` | [7](#ianm-html-head-missing) |
| `ianm-twofactor` | [64](#ianm-twofactor-missing) |
| `tapao-auto-ai-moderation` | [28](#tapao-auto-ai-moderation-missing) |
| `validation` | [3](#validation-missing) |


## Missing translations

These strings are translated only in `pt`, so there is nothing to inherit from Flarum 1.x - they could be used to fill the gaps there. Each entry contains the English source string, followed by the translation available only in `pt`.


### `core` (missing)

#### [`core.admin.announcements.about`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.announcements.about%22)

> Latest news and announcements pulled from the official Flarum community at discuss.flarum.org.

```diff
+Últimas notícias e anúncios extraídos da comunidade oficial do Flarum em discuss.flarum.org.
```

#### [`core.admin.announcements.comments_label`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.announcements.comments_label%22)

> {count, plural, one {# comment} other {# comments}}

```diff
+{count, plural, one {# comentário} other {# comentários}}
```

#### [`core.admin.announcements.description`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.announcements.description%22)

> Latest news and announcements from the Flarum Team.

```diff
+Notícias e anúncios recentes da equipa do Flarum.
```

#### [`core.admin.announcements.empty`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.announcements.empty%22)

> No announcements found.

```diff
+Nenhum anúncio encontrado.
```

#### [`core.admin.announcements.hide`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.announcements.hide%22)

> Hide announcements

```diff
+Ocultar anúncios
```

#### [`core.admin.announcements.load_error`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.announcements.load_error%22)

> Could not load announcements. Please try again later.

```diff
+Não foi possível carregar os anúncios. Tente novamente mais tarde.
```

#### [`core.admin.announcements.read_more`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.announcements.read_more%22)

> Read more

```diff
+Ler mais
```

#### [`core.admin.announcements.refresh`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.announcements.refresh%22)

> Refresh announcements

```diff
+Atualizar anúncios
```

#### [`core.admin.announcements.retry`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.announcements.retry%22)

> Try again

```diff
+Tentar novamente
```

#### [`core.admin.announcements.show`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.announcements.show%22)

> Show announcements

```diff
+Mostrar anúncios
```

#### [`core.admin.announcements.title`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.announcements.title%22)

> Announcements

```diff
+Anúncios
```

#### [`core.admin.announcements.view_all`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.announcements.view_all%22)

> View all on discuss.flarum.org

```diff
+Ver todos em discuss.flarum.org
```

#### [`core.admin.basics.abandoned_extensions_heading`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.basics.abandoned_extensions_heading%22)

> Abandoned Extensions

```diff
+Extensões Abandonadas
```

#### [`core.admin.basics.abandoned_extensions_notify_admins_label`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.basics.abandoned_extensions_notify_admins_label%22)

> Email admins when a newly abandoned extension is detected during the weekly check

```diff
+Notificar admins por e-mail quando uma extensão recém-abandonada for detetada na verificação semanal
```

#### [`core.admin.basics.abandoned_extensions_sync_button`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.basics.abandoned_extensions_sync_button%22)

> Check Now

```diff
+Verificar Agora
```

#### [`core.admin.basics.abandoned_extensions_sync_error`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.basics.abandoned_extensions_sync_error%22)

> Failed to fetch the abandoned extensions list. Please try again later.

```diff
+Não foi possível obter a lista de extensões abandonadas. Tente novamente mais tarde.
```

#### [`core.admin.basics.abandoned_extensions_sync_success`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.basics.abandoned_extensions_sync_success%22)

> Abandoned extensions list updated. {count} matching installed extension(s) found.

```diff
+Lista de extensões abandonadas atualizada. Extensões instaladas na lista: {count}.
```

#### [`core.admin.basics.abandoned_extensions_text`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.basics.abandoned_extensions_text%22)

> Flarum maintains a &lt;a&gt;community list of abandoned extensions&lt;/a&gt;. When an installed extension appears on the list, it will be flagged in the admin panel.

```diff
+O Flarum mantém uma <a>lista comunitária de extensões abandonadas</a>. Quando uma extensão instalada aparece na lista, é assinalada no painel de administração.
```

#### [`core.admin.dashboard.info_button`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.dashboard.info_button%22)

> System Info

```diff
+Informações do sistema
```

#### [`core.admin.dashboard.info_modal.copy_button`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.dashboard.info_modal.copy_button%22)

> Copy to Clipboard

```diff
+Copiar
```

#### [`core.admin.dashboard.info_modal.copy_error`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.dashboard.info_modal.copy_error%22)

> Failed to copy to clipboard

```diff
+Falha ao copiar
```

#### [`core.admin.dashboard.info_modal.copy_success`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.dashboard.info_modal.copy_success%22)

> System information copied to clipboard

```diff
+Informações do sistema copiadas
```

#### [`core.admin.dashboard.info_modal.title`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.dashboard.info_modal.title%22)

> System Information

```diff
+Informações do Sistema
```

#### [`core.admin.extension.abandoned_no_replacement`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.extension.abandoned_no_replacement%22)

> This extension is no longer maintained by its author and may not receive updates.

```diff
+Esta extensão já não é mantida pelo autor e pode não receber atualizações.
```

#### [`core.admin.extension.abandoned_with_replacement`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.extension.abandoned_with_replacement%22)

> This extension has been replaced by {replacement}. Consider migrating to the replacement package.

```diff
+Esta extensão foi substituída por {replacement}. Considere migrar para o pacote substituto.
```

#### [`core.admin.extension.deprecated`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.extension.deprecated%22)

> Deprecated

```diff
+Obsoleta
```

#### [`core.admin.extension.replaced`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.extension.replaced%22)

> Replaced

```diff
+Substituída
```

#### [`core.admin.nav.categories.forum-widget`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.admin.nav.categories.forum-widget%22)

> Forum Widgets

```diff
+Widgets do Fórum
```

#### [`core.email.abandoned_extensions.subject`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.email.abandoned_extensions.subject%22)

> Action required: abandoned extension(s) detected

```diff
+Ação necessária: extensão(ões) abandonada(s) detetada(s)
```

#### [`core.lib.connection_restored_message`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.lib.connection_restored_message%22)

> Your connection has been restored.

```diff
+A sua ligação foi restabelecida.
```

#### [`core.lib.error.network_message`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.lib.error.network_message%22)

> Something seems to be wrong with your connection. Please check your network and try again.

```diff
+Parece haver algo errado com a sua ligação. Verifique a sua rede e tente novamente.
```

#### [`core.lib.error.offline_message`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.lib.error.offline_message%22)

> You appear to be offline. Please check your connection and try again.

```diff
+Parece estar sem ligação à Internet. Verifique a ligação e tente novamente.
```

#### [`core.views.error.method_not_allowed`](https://weblate.rob006.net/translate/flarum2/core/pt/?q=context%3A%3D%22core.views.error.method_not_allowed%22)

> This page does not support that request method.

```diff
+Esta página não suporta esse método de requisição.
```


### `flarum-audit` (missing)

#### [`flarum-audit.admin.header.title`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.admin.header.title%22)

> Audit

```diff
+Auditoria
```

#### [`flarum-audit.admin.limitedSettings.configure`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.admin.limitedSettings.configure%22)

> Configure

```diff
+Configurar
```

#### [`flarum-audit.admin.limitedSettings.introduction`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.admin.limitedSettings.introduction%22)

> Configure what users with the limited access permissions can see

```diff
+Configure o que os utilizadores com permissões de acesso limitado podem ver
```

#### [`flarum-audit.admin.limitedSettings.requiresExtension`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.admin.limitedSettings.requiresExtension%22)

> Requires extension {extension}

```diff
+Requer a extensão {extension}
```

#### [`flarum-audit.admin.limitedSettings.title`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.admin.limitedSettings.title%22)

> Limited access settings

```diff
+Definições de acesso limitado
```

#### [`flarum-audit.admin.permissions.view`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.admin.permissions.view%22)

> View audit log

```diff
+Ver registo de auditoria
```

#### [`flarum-audit.admin.permissions.viewLimited`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.admin.permissions.viewLimited%22)

> View limited audit log

```diff
+Ver registo de auditoria limitado
```

#### [`flarum-audit.admin.settings.limitedIpAddress`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.admin.settings.limitedIpAddress%22)

> View IP Address

```diff
+Ver Endereço IP
```

#### [`flarum-audit.forum.link.actor-audit`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.forum.link.actor-audit%22)

> Audit log (user as actor)

```diff
+Registo de auditoria (utilizador como autor)
```

#### [`flarum-audit.forum.link.all-audit`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.forum.link.all-audit%22)

> Audit log

```diff
+Registo de auditoria
```

#### [`flarum-audit.forum.link.discussion-audit`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.forum.link.discussion-audit%22)

> Audit log

```diff
+Registo de auditoria
```

#### [`flarum-audit.forum.link.user-audit`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.forum.link.user-audit%22)

> Audit log (account edits)

```diff
+Registo de auditoria (edições da conta)
```

#### [`flarum-audit.forum.modal.actor-title`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.forum.modal.actor-title%22)

> Actor Audit Log

```diff
+Registo de Auditoria do Autor
```

#### [`flarum-audit.forum.modal.all-title`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.forum.modal.all-title%22)

> Audit Log

```diff
+Registo de Auditoria
```

#### [`flarum-audit.forum.modal.discussion-title`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.forum.modal.discussion-title%22)

> Discussion Audit Log

```diff
+Registo de Auditoria da Discussão
```

#### [`flarum-audit.forum.modal.user-title`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.forum.modal.user-title%22)

> User Audit Log

```diff
+Registo de Auditoria do Utilizador
```

#### [`flarum-audit.lib.browser.audit_log_cleared`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.audit_log_cleared%22)

> Cleared {deleted\_count} entries from the audit logs

```diff
+Limpou {deleted_count} entradas dos registos de auditoria
```

#### [`flarum-audit.lib.browser.cache_cleared`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.cache_cleared%22)

> Manually cleared the cache

```diff
+Limpou a cache manualmente
```

#### [`flarum-audit.lib.browser.client.access_token`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.client.access_token%22)

> Access token

```diff
+Token de acesso
```

#### [`flarum-audit.lib.browser.client.api_key`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.client.api_key%22)

> API key

```diff
+Chave de API
```

#### [`flarum-audit.lib.browser.client.cli`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.client.cli%22)

> Command line

```diff
+Linha de comandos
```

#### [`flarum-audit.lib.browser.client.session`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.client.session%22)

> Web session

```diff
+Sessão web
```

#### [`flarum-audit.lib.browser.client.unknown`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.client.unknown%22)

> Unknown client

```diff
+Cliente desconhecido
```

#### [`flarum-audit.lib.browser.controls.filterAction`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.controls.filterAction%22)

> Show logs of the same action

```diff
+Mostrar registos da mesma ação
```

#### [`flarum-audit.lib.browser.controls.filterActor`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.controls.filterActor%22)

> Show logs by this actor

```diff
+Mostrar registos deste autor
```

#### [`flarum-audit.lib.browser.controls.filterClient`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.controls.filterClient%22)

> Show logs by this client type

```diff
+Mostrar registos deste tipo de cliente
```

#### [`flarum-audit.lib.browser.controls.filterDiscussion`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.controls.filterDiscussion%22)

> Show logs affecting the same discussion

```diff
+Mostrar registos que afetam a mesma discussão
```

#### [`flarum-audit.lib.browser.controls.filterIp`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.controls.filterIp%22)

> Show logs by this IP

```diff
+Mostrar registos deste IP
```

#### [`flarum-audit.lib.browser.controls.filterUser`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.controls.filterUser%22)

> Show logs affecting the same user

```diff
+Mostrar registos que afetam o mesmo utilizador
```

#### [`flarum-audit.lib.browser.controls.hideRaw`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.controls.hideRaw%22)

> Hide raw log

```diff
+Ocultar registo bruto
```

#### [`flarum-audit.lib.browser.controls.showRaw`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.controls.showRaw%22)

> Show raw log

```diff
+Mostrar registo bruto
```

#### [`flarum-audit.lib.browser.deletedResource.discussion`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.deletedResource.discussion%22)

> Discussion #{id}

```diff
+Discussão #{id}
```

#### [`flarum-audit.lib.browser.deletedResource.group`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.deletedResource.group%22)

> Group #{id}

```diff
+Grupo #{id}
```

#### [`flarum-audit.lib.browser.deletedResource.post`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.deletedResource.post%22)

> Post #{id}

```diff
+Publicação #{id}
```

#### [`flarum-audit.lib.browser.deletedResource.tag`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.deletedResource.tag%22)

> Tag #{id}

```diff
+Etiqueta #{id}
```

#### [`flarum-audit.lib.browser.deletedResource.user`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.deletedResource.user%22)

> User #{id}

```diff
+Utilizador #{id}
```

#### [`flarum-audit.lib.browser.discussion.created`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.discussion.created%22)

> Started discussion {discussion}

```diff
+Iniciou a discussão {discussion}
```

#### [`flarum-audit.lib.browser.discussion.deleted`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.discussion.deleted%22)

> Deleted discussion {discussion}

```diff
+Eliminou a discussão {discussion}
```

#### [`flarum-audit.lib.browser.discussion.hidden`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.discussion.hidden%22)

> Hid discussion {discussion}

```diff
+Ocultou a discussão {discussion}
```

#### [`flarum-audit.lib.browser.discussion.renamed`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.discussion.renamed%22)

> Renamed discussion from {old\_title} to {new\_title}

```diff
+Renomeou a discussão de {old_title} para {new_title}
```

#### [`flarum-audit.lib.browser.discussion.restored`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.discussion.restored%22)

> Restored discussion {discussion}

```diff
+Restaurou a discussão {discussion}
```

#### [`flarum-audit.lib.browser.empty`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.empty%22)

> No results

```diff
+Sem resultados
```

#### [`flarum-audit.lib.browser.extension.disabled`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.extension.disabled%22)

> Disabled extension {package}

```diff
+Desativou a extensão {package}
```

#### [`flarum-audit.lib.browser.extension.enabled`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.extension.enabled%22)

> Enabled extension {package}

```diff
+Ativou a extensão {package}
```

#### [`flarum-audit.lib.browser.extension.uninstalled`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.extension.uninstalled%22)

> Uninstalled extension {package}

```diff
+Desinstalou a extensão {package}
```

#### [`flarum-audit.lib.browser.filterApply`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.filterApply%22)

> Apply

```diff
+Aplicar
```

#### [`flarum-audit.lib.browser.filterClear`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.filterClear%22)

> Clear filter

```diff
+Limpar filtro
```

#### [`flarum-audit.lib.browser.filterPlaceholder`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.filterPlaceholder%22)

> Filter logs

```diff
+Filtrar registos
```

#### [`flarum-audit.lib.browser.filters.action`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.filters.action%22)

> The type of action, e.g. action:post.created.

```diff
+O tipo de ação, ex.: action:post.created.
```

#### [`flarum-audit.lib.browser.filters.actor`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.filters.actor%22)

> Who performed the action. Use actor:guest for system or unauthenticated actions.

```diff
+Quem executou a ação. Utilize actor:guest para ações do sistema ou não autenticadas.
```

#### [`flarum-audit.lib.browser.filters.client`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.filters.client%22)

> How the request was made.

```diff
+Como o pedido foi feito.
```

#### [`flarum-audit.lib.browser.filters.discussion`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.filters.discussion%22)

> Actions affecting a specific discussion, by ID.

```diff
+Ações que afetam uma discussão específica, por ID.
```

#### [`flarum-audit.lib.browser.filters.ip`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.filters.ip%22)

> The IP address the action came from.

```diff
+O endereço IP de origem da ação.
```

#### [`flarum-audit.lib.browser.filters.user`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.filters.user%22)

> The user the action affected, by username.

```diff
+O utilizador afetado pela ação, por nome de utilizador.
```

#### [`flarum-audit.lib.browser.filtersHint`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.filtersHint%22)

> Filters:

```diff
+Filtros:
```

#### [`flarum-audit.lib.browser.genericResource.comment`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.genericResource.comment%22)

> Comment

```diff
+Comentário
```

#### [`flarum-audit.lib.browser.genericResource.post`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.genericResource.post%22)

> Post

```diff
+Publicação
```

#### [`flarum-audit.lib.browser.help.multiple`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.help.multiple%22)

> Combine values with commas to match any of them, e.g. action:post.created,post.deleted

```diff
+Combine valores com vírgulas para corresponder a qualquer um deles, ex.: action:post.created,post.deleted
```

#### [`flarum-audit.lib.browser.help.negate`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.help.negate%22)

> Prefix a filter with a minus to exclude matches, e.g. -client:cli

```diff
+Anteponha um sinal de menos a um filtro para omitir as correspondências, por exemplo, -client:cli
```

#### [`flarum-audit.lib.browser.help.toggle`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.help.toggle%22)

> Search help

```diff
+Ajuda da pesquisa
```

#### [`flarum-audit.lib.browser.loadMore`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.loadMore%22)

> Load more

```diff
+Carregar mais
```

#### [`flarum-audit.lib.browser.noReason`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.noReason%22)

> (no reason)

```diff
+(sem motivo)
```

#### [`flarum-audit.lib.browser.noValue`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.noValue%22)

> (no value)

```diff
+(sem valor)
```

#### [`flarum-audit.lib.browser.permissionGroup.everyone`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.permissionGroup.everyone%22)

> =&gt; core.admin.permissions\_controls.everyone\_button

```diff
+=> core.admin.permissions_controls.everyone_button
```

#### [`flarum-audit.lib.browser.permissionGroup.members`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.permissionGroup.members%22)

> =&gt; core.admin.permissions\_controls.members\_button

```diff
+=> core.admin.permissions_controls.members_button
```

#### [`flarum-audit.lib.browser.permission_changed`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.permission_changed%22)

> Edited permission {permission} from {old\_groups} to {new\_groups}

```diff
+Editou a permissão {permission} de {old_groups} para {new_groups}
```

#### [`flarum-audit.lib.browser.post.created`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.post.created%22)

> Created a {post} in {discussion}

```diff
+Criou {post} em {discussion}
```

#### [`flarum-audit.lib.browser.post.deleted`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.post.deleted%22)

> Deleted {postuser}'s {post} in {discussion}

```diff
+Eliminou {post} de {postuser} em {discussion}
```

#### [`flarum-audit.lib.browser.post.hidden`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.post.hidden%22)

> Hid {postuser}'s {post} in {discussion}

```diff
+Ocultou {post} de {postuser} em {discussion}
```

#### [`flarum-audit.lib.browser.post.restored`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.post.restored%22)

> Restored {postuser}'s {post} in {discussion}

```diff
+Restaurou {post} de {postuser} em {discussion}
```

#### [`flarum-audit.lib.browser.post.revised`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.post.revised%22)

> Revised {postuser}'s {post} in {discussion}

```diff
+Reviu {post} de {postuser} em {discussion}
```

#### [`flarum-audit.lib.browser.refresh`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.refresh%22)

> Refresh

```diff
+Atualizar
```

#### [`flarum-audit.lib.browser.setting_changed`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.setting_changed%22)

> Edited setting {key}

```diff
+Editou a definição {key}
```

#### [`flarum-audit.lib.browser.setting_changed_with_values`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.setting_changed_with_values%22)

> Edited setting {key} from {old\_value} to {new\_value}

```diff
+Editou a definição {key} de {old_value} para {new_value}
```

#### [`flarum-audit.lib.browser.user.activated`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.user.activated%22)

> Activated {username}'s account manually

```diff
+Ativou a conta de {username} manualmente
```

#### [`flarum-audit.lib.browser.user.activated_with_email`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.user.activated_with_email%22)

> Activated {username}'s account via confirmation link

```diff
+Ativou a conta de {username} através da ligação de confirmação
```

#### [`flarum-audit.lib.browser.user.avatar_changed`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.user.avatar_changed%22)

> Changed {username}'s avatar

```diff
+Alterou o avatar de {username}
```

#### [`flarum-audit.lib.browser.user.avatar_removed`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.user.avatar_removed%22)

> Removed {username}'s avatar

```diff
+Removeu o avatar de {username}
```

#### [`flarum-audit.lib.browser.user.created`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.user.created%22)

> Created {username}'s account

```diff
+Criou a conta de {username}
```

#### [`flarum-audit.lib.browser.user.deleted`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.user.deleted%22)

> Deleted {username}

```diff
+Eliminou {username}
```

#### [`flarum-audit.lib.browser.user.email_change_requested`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.user.email_change_requested%22)

> Requested to change {username}'s email to {new\_email}

```diff
+Solicitou a alteração do e-mail de {username} para {new_email}
```

#### [`flarum-audit.lib.browser.user.email_changed`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.user.email_changed%22)

> Changed {username}'s email from {old\_email} to {new\_email}

```diff
+Alterou o e-mail de {username} de {old_email} para {new_email}
```

#### [`flarum-audit.lib.browser.user.groups_changed`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.user.groups_changed%22)

> Changed {username}'s groups from {old\_groups} to {new\_groups}

```diff
+Alterou os grupos de {username} de {old_groups} para {new_groups}
```

#### [`flarum-audit.lib.browser.user.logged_in`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.user.logged_in%22)

> Logged in {username} account

```diff
+Iniciou sessão na conta de {username}
```

#### [`flarum-audit.lib.browser.user.logged_in_with_provider`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.user.logged_in_with_provider%22)

> Logged in {username} account using {provider}

```diff
+Iniciou sessão na conta de {username} utilizando {provider}
```

#### [`flarum-audit.lib.browser.user.logged_out`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.user.logged_out%22)

> Logged out {username} account

```diff
+Terminou sessão na conta de {username}
```

#### [`flarum-audit.lib.browser.user.password_change_requested`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.user.password_change_requested%22)

> Requested to change {username}'s password

```diff
+Solicitou a alteração da palavra-passe de {username}
```

#### [`flarum-audit.lib.browser.user.password_changed`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.user.password_changed%22)

> Changed {username}'s password

```diff
+Alterou a palavra-passe de {username}
```

#### [`flarum-audit.lib.browser.user.password_reset_attempted`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.user.password_reset_attempted%22)

> Requested a password reset for {username}

```diff
+Solicitou a redefinição da palavra-passe de {username}
```

#### [`flarum-audit.lib.browser.user.password_reset_attempted_unmatched`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.user.password_reset_attempted_unmatched%22)

> Requested a password reset for {email} (no matching account)

```diff
+Solicitou a redefinição da palavra-passe de {email} (nenhuma conta correspondente)
```

#### [`flarum-audit.lib.browser.user.provider_connected`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.user.provider_connected%22)

> Connected provider {provider} to {username} account

```diff
+Associou o fornecedor {provider} à conta de {username}
```

#### [`flarum-audit.lib.browser.user.username_changed`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.user.username_changed%22)

> Changed {username}'s username from {old\_username} to {new\_username}

```diff
+Alterou o nome de utilizador de {username} de {old_username} para {new_username}
```

#### [`flarum-audit.lib.browser.withoutActor`](https://weblate.rob006.net/translate/flarum2/flarum-audit/pt/?q=context%3A%3D%22flarum-audit.lib.browser.withoutActor%22)

> =&gt; core.group.guest

```diff
+=> core.group.guest
```


### `flarum-extension-manager` (missing)

#### [`flarum-extension-manager.admin.auth_config.add_modal.host_label`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.auth_config.add_modal.host_label%22)

> Host

```diff
+Host
```

#### [`flarum-extension-manager.admin.auth_config.add_modal.submit_button`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.auth_config.add_modal.submit_button%22)

> Submit

```diff
+Submeter
```

#### [`flarum-extension-manager.admin.auth_config.add_modal.token_label`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.auth_config.add_modal.token_label%22)

> Token

```diff
+Token
```

#### [`flarum-extension-manager.admin.auth_config.add_modal.type_label`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.auth_config.add_modal.type_label%22)

> Type

```diff
+Tipo
```

#### [`flarum-extension-manager.admin.auth_config.add_modal.unchanged_token_placeholder`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.auth_config.add_modal.unchanged_token_placeholder%22)

> (unchanged)

```diff
+(inalterado)
```

#### [`flarum-extension-manager.admin.auth_config.delete_confirmation`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.auth_config.delete_confirmation%22)

> Are you sure you want to delete this authentication method?

```diff
+Tem a certeza de que pretende eliminar este método de autenticação?
```

#### [`flarum-extension-manager.admin.auth_config.delete_label`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.auth_config.delete_label%22)

> Delete authentication method

```diff
+Eliminar método de autenticação
```

#### [`flarum-extension-manager.admin.auth_config.edit_label`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.auth_config.edit_label%22)

> Edit authentication method

```diff
+Editar método de autenticação
```

#### [`flarum-extension-manager.admin.auth_config.fields.host`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.auth_config.fields.host%22)

> Host

```diff
+Host
```

#### [`flarum-extension-manager.admin.auth_config.fields.token`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.auth_config.fields.token%22)

> Token

```diff
+Token
```

#### [`flarum-extension-manager.admin.auth_config.no_auth_methods_configured`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.auth_config.no_auth_methods_configured%22)

> No authentication methods configured. This is an optional advanced feature to allow installing from private repositories.

```diff
+Nenhum método de autenticação configurado. Esta é uma funcionalidade avançada opcional para permitir a instalação a partir de repositórios privados.
```

#### [`flarum-extension-manager.admin.auth_config.remove_button_label`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.auth_config.remove_button_label%22)

> Remove authentication method

```diff
+Remover método de autenticação
```

#### [`flarum-extension-manager.admin.auth_config.title`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.auth_config.title%22)

> Authentication Methods

```diff
+Métodos de Autenticação
```

#### [`flarum-extension-manager.admin.auth_config.types.bearer`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.auth_config.types.bearer%22)

> HTTP Bearer

```diff
+HTTP Bearer
```

#### [`flarum-extension-manager.admin.auth_config.types.github-oauth`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.auth_config.types.github-oauth%22)

> GitHub OAuth

```diff
+GitHub OAuth
```

#### [`flarum-extension-manager.admin.auth_config.types.gitlab-oauth`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.auth_config.types.gitlab-oauth%22)

> GitLab OAuth

```diff
+GitLab OAuth
```

#### [`flarum-extension-manager.admin.auth_config.types.gitlab-token`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.auth_config.types.gitlab-token%22)

> GitLab Token

```diff
+Token do GitLab
```

#### [`flarum-extension-manager.admin.composer.add_repository_label`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.composer.add_repository_label%22)

> Add Repository

```diff
+Adicionar Repositório
```

#### [`flarum-extension-manager.admin.composer.delete_repository_confirmation`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.composer.delete_repository_confirmation%22)

> Are you sure you want to delete this repository? All extensions installed from this repository will be removed.

```diff
+Tem a certeza de que pretende eliminar este repositório? Todas as extensões instaladas a partir deste repositório serão removidas.
```

#### [`flarum-extension-manager.admin.composer.delete_repository_label`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.composer.delete_repository_label%22)

> Delete repository

```diff
+Eliminar repositório
```

#### [`flarum-extension-manager.admin.composer.edit_repository_label`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.composer.edit_repository_label%22)

> Edit repository

```diff
+Editar repositório
```

#### [`flarum-extension-manager.admin.composer.minimum_stability.help`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.composer.minimum_stability.help%22)

> The type of packages allowed to be installed. Do not change this unless you know what you are doing.

```diff
+O tipo de pacotes cuja instalação é permitida. Não altere esta opção a menos que saiba o que está a fazer.
```

#### [`flarum-extension-manager.admin.composer.minimum_stability.label`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.composer.minimum_stability.label%22)

> Minimum Stability

```diff
+Estabilidade Mínima
```

#### [`flarum-extension-manager.admin.composer.minimum_stability.options.alpha`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.composer.minimum_stability.options.alpha%22)

> Alpha

```diff
+Alpha
```

#### [`flarum-extension-manager.admin.composer.minimum_stability.options.beta`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.composer.minimum_stability.options.beta%22)

> Beta

```diff
+Beta
```

#### [`flarum-extension-manager.admin.composer.minimum_stability.options.dev`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.composer.minimum_stability.options.dev%22)

> Dev

```diff
+Dev
```

#### [`flarum-extension-manager.admin.composer.minimum_stability.options.rc`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.composer.minimum_stability.options.rc%22)

> Release Candidate

```diff
+Release Candidate
```

#### [`flarum-extension-manager.admin.composer.minimum_stability.options.stable`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.composer.minimum_stability.options.stable%22)

> Stable (Recommended)

```diff
+Estável (Recomendado)
```

#### [`flarum-extension-manager.admin.composer.repositories.add_modal.name_label`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.composer.repositories.add_modal.name_label%22)

> Name

```diff
+Nome
```

#### [`flarum-extension-manager.admin.composer.repositories.add_modal.submit_button`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.composer.repositories.add_modal.submit_button%22)

> Submit

```diff
+Submeter
```

#### [`flarum-extension-manager.admin.composer.repositories.add_modal.type_label`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.composer.repositories.add_modal.type_label%22)

> Type

```diff
+Tipo
```

#### [`flarum-extension-manager.admin.composer.repositories.add_modal.url`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.composer.repositories.add_modal.url%22)

> URL

```diff
+URL
```

#### [`flarum-extension-manager.admin.composer.repositories.help`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.composer.repositories.help%22)

> Add additional repositories to install packages from. This is an advanced feature, do not add repositories that are not trusted, as they can be used to execute malicious code on your server.
>

```diff
+Adicione repositórios adicionais para instalar pacotes. Esta é uma funcionalidade avançada; não adicione repositórios que não sejam de confiança, pois podem ser utilizados para executar código malicioso no seu servidor.
+
```

#### [`flarum-extension-manager.admin.composer.repositories.label`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.composer.repositories.label%22)

> Repositories

```diff
+Repositórios
```

#### [`flarum-extension-manager.admin.composer.repositories.types.composer`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.composer.repositories.types.composer%22)

> composer

```diff
+composer
```

#### [`flarum-extension-manager.admin.composer.repositories.types.path`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.composer.repositories.types.path%22)

> path

```diff
+path
```

#### [`flarum-extension-manager.admin.composer.repositories.types.vcs`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.composer.repositories.types.vcs%22)

> vcs

```diff
+vcs
```

#### [`flarum-extension-manager.admin.composer.title`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.composer.title%22)

> Composer

```diff
+Composer
```

#### [`flarum-extension-manager.admin.exceptions.composer_command_failure`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.exceptions.composer_command_failure%22)

> Failed to execute. Check the composer logs in storage/logs/composer.

```diff
+Falha na execução. Verifique os registos do composer em storage/logs/composer.
```

#### [`flarum-extension-manager.admin.exceptions.extension_already_installed`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.exceptions.extension_already_installed%22)

> Extension is already installed.

```diff
+A extensão já está instalada.
```

#### [`flarum-extension-manager.admin.exceptions.extension_not_directly_dependency`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.exceptions.extension_not_directly_dependency%22)

> Extension is installed as a dependency of another extension, it cannot be directly removed.

```diff
+A extensão está instalada como dependência de outra extensão e não pode ser removida diretamente.
```

#### [`flarum-extension-manager.admin.exceptions.extension_not_installed`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.exceptions.extension_not_installed%22)

> Extension not found.

```diff
+Extensão não encontrada.
```

#### [`flarum-extension-manager.admin.exceptions.guessed_cause.extension_incompatible_with_instance`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.exceptions.guessed_cause.extension_incompatible_with_instance%22)

> The extension is most likely incompatible with your current Flarum instance.

```diff
+A extensão é muito provavelmente incompatível com a sua instância atual do Flarum.
```

#### [`flarum-extension-manager.admin.exceptions.guessed_cause.extension_not_found`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.exceptions.guessed_cause.extension_not_found%22)

> The extension was not found or does not exist.

```diff
+A extensão não foi encontrada ou não existe.
```

#### [`flarum-extension-manager.admin.exceptions.guessed_cause.extensions_incompatible_with_new_major`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.exceptions.guessed_cause.extensions_incompatible_with_new_major%22)

> Some installed extensions are not compatible with the newest major release. Please wait until the extensions are updated to be compatible by the authors, or remove them before proceeding.
>

```diff
+Algumas extensões instaladas não são compatíveis com a nova versão principal. Aguarde até que os autores atualizem as extensões para serem compatíveis ou remova-as antes de prosseguir.
+
```

#### [`flarum-extension-manager.admin.extensions.check_why_it_failed_updating`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.extensions.check_why_it_failed_updating%22)

> Show why it did not update to the latest.

```diff
+Mostrar por que motivo não foi atualizada para a versão mais recente.
```

#### [`flarum-extension-manager.admin.extensions.install`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.extensions.install%22)

> Install a new extension

```diff
+Instalar uma nova extensão
```

#### [`flarum-extension-manager.admin.extensions.proceed`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.extensions.proceed%22)

> Proceed

```diff
+Prosseguir
```

#### [`flarum-extension-manager.admin.extensions.remove`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.extensions.remove%22)

> Uninstall

```diff
+Desinstalar
```

#### [`flarum-extension-manager.admin.extensions.successful_install`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.extensions.successful_install%22)

> {extension} was installed successfully, redirecting..

```diff
+{extension} foi instalada com sucesso, a redirecionar..
```

#### [`flarum-extension-manager.admin.extensions.successful_remove`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.extensions.successful_remove%22)

> Extension removed successfully.

```diff
+Extensão removida com sucesso.
```

#### [`flarum-extension-manager.admin.extensions.successful_update`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.extensions.successful_update%22)

> {extension} was updated successfully, redirecting..

```diff
+{extension} foi atualizada com sucesso, a redirecionar..
```

#### [`flarum-extension-manager.admin.extensions.update`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.extensions.update%22)

> Update

```diff
+Atualizar
```

#### [`flarum-extension-manager.admin.extensions.update_hard_label`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.extensions.update_hard_label%22)

> Hard update

```diff
+Atualização forçada
```

#### [`flarum-extension-manager.admin.extensions.update_soft_label`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.extensions.update_soft_label%22)

> Soft update

```diff
+Atualização ligeira
```

#### [`flarum-extension-manager.admin.file_permissions`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.file_permissions%22)

> The extension manager requires read and write permissions on the following files and directories: composer.json, composer.lock, vendor, storage, storage/.composer
>

```diff
+O gestor de extensões requer permissões de leitura e escrita nos seguintes ficheiros e diretórios: composer.json, composer.lock, vendor, storage, storage/.composer
+
```

#### [`flarum-extension-manager.admin.major_updater.description`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.major_updater.description%22)

> Major Flarum updates are not backwards compatible, meaning that some of your currently installed extensions, and manually made modifications might not work with this new version. Please make sure to make a backup of your database and files before proceeding.
>

```diff
+As atualizações principais do Flarum não são retrocompatíveis, o que significa que algumas das extensões atualmente instaladas e modificações manuais podem não funcionar com esta nova versão. Certifique-se de que faz uma cópia de segurança da base de dados e dos ficheiros antes de prosseguir.
+
```

#### [`flarum-extension-manager.admin.major_updater.dry_run`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.major_updater.dry_run%22)

> Dry Run

```diff
+Simulação
```

#### [`flarum-extension-manager.admin.major_updater.dry_run_help`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.major_updater.dry_run_help%22)

> A dry run emulates the update to see if your current setup can safely update, this does not mean that your manual made custom modifications will work in the newer version.

```diff
+Uma simulação emula a atualização para verificar se a sua configuração atual pode ser atualizada com segurança; isto não significa que as suas modificações personalizadas manuais irão funcionar na nova versão.
```

#### [`flarum-extension-manager.admin.major_updater.failure.desc`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.major_updater.failure.desc%22)

> The last major update failed, some installed extensions are not compatible with the new major release.

```diff
+A última atualização principal falhou; algumas extensões instaladas não são compatíveis com a nova versão principal.
```

#### [`flarum-extension-manager.admin.major_updater.failure.why`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.major_updater.failure.why%22)

> Find out more

```diff
+Saber mais
```

#### [`flarum-extension-manager.admin.major_updater.title`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.major_updater.title%22)

> Flarum {version} Major Update Available

```diff
+Atualização Principal do Flarum {version} Disponível
```

#### [`flarum-extension-manager.admin.major_updater.update`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.major_updater.update%22)

> Update

```diff
+Atualizar
```

#### [`flarum-extension-manager.admin.sections.queue.columns.details`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.columns.details%22)

> Details

```diff
+Detalhes
```

#### [`flarum-extension-manager.admin.sections.queue.columns.elapsed_time`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.columns.elapsed_time%22)

> Completed in

```diff
+Concluída em
```

#### [`flarum-extension-manager.admin.sections.queue.columns.operation`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.columns.operation%22)

> Operation

```diff
+Operação
```

#### [`flarum-extension-manager.admin.sections.queue.columns.package`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.columns.package%22)

> Package

```diff
+Pacote
```

#### [`flarum-extension-manager.admin.sections.queue.columns.peak_memory_used`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.columns.peak_memory_used%22)

> Peak Memory Usage

```diff
+Pico de Utilização de Memória
```

#### [`flarum-extension-manager.admin.sections.queue.columns.status`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.columns.status%22)

> Status

```diff
+Estado
```

#### [`flarum-extension-manager.admin.sections.queue.none`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.none%22)

> There are no tasks yet.

```diff
+Ainda não existem tarefas.
```

#### [`flarum-extension-manager.admin.sections.queue.operations.extension_install`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.operations.extension_install%22)

> Install extension

```diff
+Instalar extensão
```

#### [`flarum-extension-manager.admin.sections.queue.operations.extension_remove`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.operations.extension_remove%22)

> Remove extension

```diff
+Remover extensão
```

#### [`flarum-extension-manager.admin.sections.queue.operations.extension_update`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.operations.extension_update%22)

> Update extension

```diff
+Atualizar extensão
```

#### [`flarum-extension-manager.admin.sections.queue.operations.update_check`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.operations.update_check%22)

> Check for updates

```diff
+Verificar atualizações
```

#### [`flarum-extension-manager.admin.sections.queue.operations.update_global`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.operations.update_global%22)

> Update all software packages

```diff
+Atualizar todos os pacotes de software
```

#### [`flarum-extension-manager.admin.sections.queue.operations.update_major`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.operations.update_major%22)

> Major update

```diff
+Atualização principal
```

#### [`flarum-extension-manager.admin.sections.queue.operations.update_minor`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.operations.update_minor%22)

> Minor update

```diff
+Atualização secundária
```

#### [`flarum-extension-manager.admin.sections.queue.operations.why_not`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.operations.why_not%22)

> Analyze why a package cannot be updated

```diff
+Analisar por que motivo um pacote não pode ser atualizado
```

#### [`flarum-extension-manager.admin.sections.queue.output_modal.cause_unknown`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.output_modal.cause_unknown%22)

> Unknown

```diff
+Desconhecida
```

#### [`flarum-extension-manager.admin.sections.queue.output_modal.command`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.output_modal.command%22)

> Composer Command

```diff
+Comando do Composer
```

#### [`flarum-extension-manager.admin.sections.queue.output_modal.guessed_cause`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.output_modal.guessed_cause%22)

> Cause

```diff
+Causa
```

#### [`flarum-extension-manager.admin.sections.queue.output_modal.output`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.output_modal.output%22)

> Output

```diff
+Resultado
```

#### [`flarum-extension-manager.admin.sections.queue.refresh`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.refresh%22)

> Refresh tasks list

```diff
+Atualizar lista de tarefas
```

#### [`flarum-extension-manager.admin.sections.queue.statuses.failure`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.statuses.failure%22)

> Failed

```diff
+Falhou
```

#### [`flarum-extension-manager.admin.sections.queue.statuses.pending`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.statuses.pending%22)

> Pending

```diff
+Pendente
```

#### [`flarum-extension-manager.admin.sections.queue.statuses.running`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.statuses.running%22)

> Running

```diff
+Em execução
```

#### [`flarum-extension-manager.admin.sections.queue.statuses.success`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.statuses.success%22)

> Success

```diff
+Sucesso
```

#### [`flarum-extension-manager.admin.sections.queue.task_just_started`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.task_just_started%22)

> Task just started

```diff
+Tarefa acabada de iniciar
```

#### [`flarum-extension-manager.admin.sections.queue.title`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.sections.queue.title%22)

> Queue

```diff
+Fila
```

#### [`flarum-extension-manager.admin.settings.access_warning`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.settings.access_warning%22)

> Please be careful to who you give access to the admin area, the extension manager could be misused by bad actors to install packages that can lead to security breaches.

```diff
+Tenha cuidado a quem concede acesso à área de administração; o gestor de extensões pode ser utilizado indevidamente por agentes maliciosos para instalar pacotes que podem originar falhas de segurança.
```

#### [`flarum-extension-manager.admin.settings.debug_mode_warning`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.settings.debug_mode_warning%22)

> You are running in debug mode, the extension manager cannot properly install and update local development packages. Please use the command line interface instead for such purposes.

```diff
+Está a executar em modo de depuração; o gestor de extensões não consegue instalar nem atualizar corretamente pacotes de desenvolvimento local. Utilize a interface de linha de comandos para esse efeito.
```

#### [`flarum-extension-manager.admin.settings.queue_jobs`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.settings.queue_jobs%22)

> Run operations in the background queue

```diff
+Executar operações na fila em segundo plano
```

#### [`flarum-extension-manager.admin.settings.task_retention_days`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.settings.task_retention_days%22)

> Task retention days

```diff
+Dias de retenção de tarefas
```

#### [`flarum-extension-manager.admin.settings.task_retention_days_help`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.settings.task_retention_days_help%22)

> The number of days to keep completed tasks in the database. Tasks older than this will be deleted. Set to 0 to keep all tasks.
>

```diff
+O número de dias para manter as tarefas concluídas na base de dados. As tarefas mais antigas do que este valor serão eliminadas. Defina 0 para manter todas as tarefas.
+
```

#### [`flarum-extension-manager.admin.settings.title`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.settings.title%22)

> =&gt; core.ref.settings

```diff
+=> core.ref.settings
```

#### [`flarum-extension-manager.admin.update_successful`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.update_successful%22)

> Flarum successfully updated.

```diff
+Flarum atualizado com sucesso.
```

#### [`flarum-extension-manager.admin.updater.check_for_updates`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.updater.check_for_updates%22)

> Check for updates

```diff
+Verificar atualizações
```

#### [`flarum-extension-manager.admin.updater.flarum`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.updater.flarum%22)

> Flarum Core

```diff
+Flarum Core
```

#### [`flarum-extension-manager.admin.updater.global_update_successful`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.updater.global_update_successful%22)

> Successfully updated all packages.

```diff
+Todos os pacotes foram atualizados com sucesso.
```

#### [`flarum-extension-manager.admin.updater.last_update_checked_at`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.updater.last_update_checked_at%22)

> Last Update Check: 

```diff
+Última Verificação de Atualizações: 
```

#### [`flarum-extension-manager.admin.updater.run_global_update`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.updater.run_global_update%22)

> Run Global Update

```diff
+Executar Atualização Global
```

#### [`flarum-extension-manager.admin.updater.updater_help`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.updater.updater_help%22)

> Runs a check for new extension and Flarum updates.

```diff
+Executa uma verificação de novas atualizações de extensões e do Flarum.
```

#### [`flarum-extension-manager.admin.updater.updater_title`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.updater.updater_title%22)

> Updates

```diff
+Atualizações
```

#### [`flarum-extension-manager.admin.why_not_modal.title`](https://weblate.rob006.net/translate/flarum2/flarum-extension-manager/pt/?q=context%3A%3D%22flarum-extension-manager.admin.why_not_modal.title%22)

> Why Won't it Update

```diff
+Por que Motivo Não Atualiza
```


### `flarum-gdpr` (missing)

#### [`flarum-gdpr.admin.gdpr_page.user_table_data.extension`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.admin.gdpr_page.user_table_data.extension%22)

> Extension

```diff
+Extensão
```

#### [`flarum-gdpr.admin.gdpr_page.user_table_data.no`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.admin.gdpr_page.user_table_data.no%22)

> No

```diff
+Não
```

#### [`flarum-gdpr.admin.gdpr_page.user_table_data.pii_tooltip`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.admin.gdpr_page.user_table_data.pii_tooltip%22)

> This column is considered personally identifiable information and will be redacted in anonymized contexts (e.g. anonymized event payloads).

```diff
+Esta coluna é considerada informação pessoal identificável e será omitida em contextos anonimizados (ex.: payloads de eventos anonimizados).
```

#### [`flarum-gdpr.admin.gdpr_page.user_table_data.redacted_on_export`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.admin.gdpr_page.user_table_data.redacted_on_export%22)

> Redacted on export

```diff
+Omitido na exportação
```

#### [`flarum-gdpr.admin.gdpr_page.user_table_data.redacted_on_export_tooltip`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.admin.gdpr_page.user_table_data.redacted_on_export_tooltip%22)

> This column's value is blanked (set to null) when generating a user data export. The column still appears in the export with a null value.

```diff
+O valor desta coluna é esvaziado (definido como nulo) ao gerar uma exportação dos dados do utilizador. A coluna ainda aparece na exportação com valor nulo.
```

#### [`flarum-gdpr.admin.gdpr_page.user_table_data.yes`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.admin.gdpr_page.user_table_data.yes%22)

> Yes

```diff
+Sim
```

#### [`flarum-gdpr.admin.settings.allow_anonymization_help`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.admin.settings.allow_anonymization_help%22)

> The default option, and recommended for most communities. Under this mode, posts/comments will be preserved as much as possible as allowed by GDPR, but any user identifiable information is removed.

```diff
+A opção predefinida, recomendada para a maioria das comunidades. Neste modo, publicações/comentários serão preservados o máximo possível conforme permitido pelo RGPD, mas qualquer informação identificável do utilizador será removida.
```

#### [`flarum-gdpr.admin.settings.allow_deletion`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.admin.settings.allow_deletion%22)

> Allow deletion for erasure requests

```diff
+Permitir eliminação para pedidos de eliminação
```

#### [`flarum-gdpr.admin.settings.allow_deletion_help`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.admin.settings.allow_deletion_help%22)

> A much stricter option. Under this mode, all posts/comments will be deleted, and the user will be removed from the database. Use with caution.

```diff
+Uma opção mais rigorosa. Neste modo, todas as publicações e comentários são eliminados e o utilizador é removido da base de dados. Utilize com cautela.
```

#### [`flarum-gdpr.admin.settings.default_anonymous_username`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.admin.settings.default_anonymous_username%22)

> Default username for anonymized users

```diff
+Nome de utilizador predefinido para contas anonimizadas
```

#### [`flarum-gdpr.admin.settings.default_anonymous_username_help`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.admin.settings.default_anonymous_username_help%22)

> When a user is anonymized, their username will be replaced with this value, plus the ID of the anonymization request, for example &lt;code&gt;Anonymous123&lt;/code&gt;.

```diff
+Quando um utilizador é anonimizado, o seu nome de utilizador é substituído por este valor seguido do ID do pedido de anonimização, por exemplo <code>Anonymous123</code>.
```

#### [`flarum-gdpr.admin.settings.default_erasure`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.admin.settings.default_erasure%22)

> Default action for erasure requests

```diff
+Ação predefinida para pedidos de eliminação
```

#### [`flarum-gdpr.admin.settings.default_erasure_help`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.admin.settings.default_erasure_help%22)

> What should the default action be for erasure requests?

```diff
+Qual deve ser a ação predefinida para os pedidos de eliminação?
```

#### [`flarum-gdpr.admin.settings.default_erasure_options.anonymization`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.admin.settings.default_erasure_options.anonymization%22)

> Anonymization

```diff
+Anonimização
```

#### [`flarum-gdpr.admin.settings.default_erasure_options.deletion`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.admin.settings.default_erasure_options.deletion%22)

> Deletion

```diff
+Eliminação
```

#### [`flarum-gdpr.admin.settings.gdpr_page.help_text`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.admin.settings.gdpr_page.help_text%22)

> Before deciding on which actions to use on your forum, it is vital to understand which data is integrated, and how it is handled for both anonymization and deletion. Vist the GDPR overview to understand how data is handled, and which optional extensions have registered their data to be handled by this extension.

```diff
+Antes de decidir que ações utilizar no seu fórum, é fundamental compreender que dados estão integrados e como são tratados, tanto na anonimização como na eliminação. Consulte a visão geral do RGPD para perceber como os dados são tratados e que extensões opcionais registaram os seus dados para serem tratados por esta extensão.
```

#### [`flarum-gdpr.admin.settings.gdpr_page.title`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.admin.settings.gdpr_page.title%22)

> Data Integration and actions

```diff
+Integração e ações de dados
```

#### [`flarum-gdpr.email.confirm_erasure.subject`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.email.confirm_erasure.subject%22)

> Confirm your account erasure request

```diff
+Confirme o seu pedido de eliminação de conta
```

#### [`flarum-gdpr.email.erasure_cancelled.subject`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.email.erasure_cancelled.subject%22)

> Account erasure request cancelled

```diff
+Pedido de eliminação de conta cancelada
```

#### [`flarum-gdpr.email.erasure_completed.anonymization.subject`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.email.erasure_completed.anonymization.subject%22)

> Account anonymization completed

```diff
+Anonimização de conta concluída
```

#### [`flarum-gdpr.email.erasure_completed.deletion.subject`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.email.erasure_completed.deletion.subject%22)

> Account deletion completed

```diff
+Eliminação de conta concluída
```

#### [`flarum-gdpr.email.export_available.subject`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.email.export_available.subject%22)

> Data export available

```diff
+Exportação de dados disponível
```

#### [`flarum-gdpr.forum.badges.anonymized_user`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.badges.anonymized_user%22)

> Anonymized User

```diff
+Utilizador Anonimizado
```

#### [`flarum-gdpr.forum.delete_user.delete_button`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.delete_user.delete_button%22)

> Erase

```diff
+Eliminar
```

#### [`flarum-gdpr.forum.delete_user.modal_delete_button`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.delete_user.modal_delete_button%22)

> Erase using default action

```diff
+Eliminar com a ação predefinida
```

#### [`flarum-gdpr.forum.delete_user.text`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.delete_user.text%22)

> Are you sure you want to erase {username}'s account?
>
> This action is irreversible.
>

```diff
+Tem a certeza de que pretende eliminar a conta de {username}?
+
+Esta ação é irreversível.
+
```

#### [`flarum-gdpr.forum.delete_user.title`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.delete_user.title%22)

> Erase {username}'s account

```diff
+Eliminar a conta de {username}
```

#### [`flarum-gdpr.forum.erasure_request_confirmed`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.erasure_request_confirmed%22)

> You have confirmed your account erasure request. Action will be taken within 30 days, as required by the GDPR.

```diff
+Confirmou o seu pedido de eliminação de conta. O pedido será processado no prazo de 30 dias, conforme exigido pelo RGPD.
```

#### [`flarum-gdpr.forum.erasure_requests.empty_text`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.erasure_requests.empty_text%22)

> No pending account erasure requests

```diff
+Nenhuma pedido de eliminação de conta pendente
```

#### [`flarum-gdpr.forum.erasure_requests.item_text`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.erasure_requests.item_text%22)

> {name} requested account erasure

```diff
+{name} pediu a eliminação da conta
```

#### [`flarum-gdpr.forum.erasure_requests.title`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.erasure_requests.title%22)

> Account Erasure Requests

```diff
+Pedidos de Eliminação de Conta
```

#### [`flarum-gdpr.forum.erasure_requests.tooltip`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.erasure_requests.tooltip%22)

> Account Erasure Requests

```diff
+Pedidos de Eliminação de Conta
```

#### [`flarum-gdpr.forum.export_file`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.export_file%22)

> Export of user data for {username} ({email}) prepared at {date} from {forumTitle} ({url})

```diff
+Exportação dos dados do utilizador {username} ({email}) preparada em {date} a partir de {forumTitle} ({url})
```

#### [`flarum-gdpr.forum.notification.export-ready`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.notification.export-ready%22)

> Your data export for {username} is now ready to download.

```diff
+Sua exportação de dados para {username} está pronta para transferência.
```

#### [`flarum-gdpr.forum.process_erasure.anonymization_button`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.process_erasure.anonymization_button%22)

> Anonymize user

```diff
+Anonimizar utilizador
```

#### [`flarum-gdpr.forum.process_erasure.comments_label`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.process_erasure.comments_label%22)

> Comments (optional)

```diff
+Comentários (opcional)
```

#### [`flarum-gdpr.forum.process_erasure.confirm`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.process_erasure.confirm%22)

> Are you sure you want to erase {name}'s account under {mode} mode?

```diff
+Tem a certeza de que pretende eliminar a conta de {name} no modo {mode}?
```

#### [`flarum-gdpr.forum.process_erasure.confirmed_at`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.process_erasure.confirmed_at%22)

> Confirmed: {date}

```diff
+Confirmada: {date}
```

#### [`flarum-gdpr.forum.process_erasure.deletion_button`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.process_erasure.deletion_button%22)

> Delete user

```diff
+Eliminar utilizador
```

#### [`flarum-gdpr.forum.process_erasure.eligible_at`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.process_erasure.eligible_at%22)

> Eligible for auto-processing: {date}

```diff
+Elegível para processamento automático: {date}
```

#### [`flarum-gdpr.forum.process_erasure.requested_at`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.process_erasure.requested_at%22)

> Requested: {date}

```diff
+Pedida: {date}
```

#### [`flarum-gdpr.forum.process_erasure.text`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.process_erasure.text%22)

> {name} has requested account erasure.

```diff
+{name} pediu a eliminação da conta.
```

#### [`flarum-gdpr.forum.process_erasure.title`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.process_erasure.title%22)

> Process erasure request

```diff
+Processar pedido de eliminação
```

#### [`flarum-gdpr.forum.request_erasure.cancel_button`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.request_erasure.cancel_button%22)

> Cancel request

```diff
+Cancelar pedido
```

#### [`flarum-gdpr.forum.request_erasure.password_label`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.request_erasure.password_label%22)

> Confirm Password

```diff
+Confirme a Senha
```

#### [`flarum-gdpr.forum.request_erasure.reason`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.request_erasure.reason%22)

> You provided the following reason: {reason}

```diff
+Indicou o seguinte motivo: {reason}
```

#### [`flarum-gdpr.forum.request_erasure.reason_label`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.request_erasure.reason_label%22)

> Reason (optional)

```diff
+Motivo (opcional)
```

#### [`flarum-gdpr.forum.request_erasure.request_button`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.request_erasure.request_button%22)

> Request erasure

```diff
+Pedir eliminação
```

#### [`flarum-gdpr.forum.request_erasure.status.awaiting_user_confirmation`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.request_erasure.status.awaiting_user_confirmation%22)

> You should have received an email to confirm your account erasure request.
>

```diff
+Deverá ter recebido um e-mail para confirmar o seu pedido de eliminação de conta.
+
```

#### [`flarum-gdpr.forum.request_erasure.status.user_confirmed`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.request_erasure.status.user_confirmed%22)

> You have confirmed your account erasure request. Action will be taken within 30 days, as required by the GDPR.
>

```diff
+Confirmou o seu pedido de eliminação de conta. O pedido será processado no prazo de 30 dias, conforme exigido pelo RGPD.
+
```

#### [`flarum-gdpr.forum.request_erasure.text`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.request_erasure.text%22)

> Once received and confirmed, an admin will review your request within 30 days, as required by the GDPR.

```diff
+Depois de recebido e confirmado, o seu pedido será analisado por um administrador no prazo de 30 dias, conforme exigido pelo RGPD.
```

#### [`flarum-gdpr.forum.request_erasure.title`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.request_erasure.title%22)

> Request account erasure

```diff
+Pedir eliminação de conta
```

#### [`flarum-gdpr.forum.settings.data.heading`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.settings.data.heading%22)

> Personal data

```diff
+Dados pessoais
```

#### [`flarum-gdpr.forum.settings.export_data_button`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.settings.export_data_button%22)

> Export Data

```diff
+Exportar Dados
```

#### [`flarum-gdpr.forum.settings.export_data_help`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.settings.export_data_help%22)

> Requesting data export will provide you with a downloadable copy of all the information associated with your account. This includes posts, comments, and profile details.

```diff
+Pedir a exportação de dados fornecerá uma cópia para transferência de todas as informações associadas à sua conta. Isto inclui publicações, comentários e detalhes do perfil.
```

#### [`flarum-gdpr.forum.settings.request_erasure_button`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.settings.request_erasure_button%22)

> Erase Account

```diff
+Eliminar Conta
```

#### [`flarum-gdpr.forum.settings.request_erasure_help`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.forum.settings.request_erasure_help%22)

> Requesting erasure will permanently delete your account and all associated data. This action is irreversible. Before proceeding, ensure you have saved any content you wish to keep.

```diff
+Pedir a eliminação removerá permanentemente a sua conta e todos os dados associados. Esta ação é irreversível. Antes de prosseguir, certifique-se de ter guardado qualquer conteúdo que deseja manter.
```

#### [`flarum-gdpr.lib.data.avatar.delete_description`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.avatar.delete_description%22)

> Deletes the user's avatar from the filesystem.

```diff
+Elimina o avatar do utilizador do sistema de ficheiros.
```

#### [`flarum-gdpr.lib.data.avatar.export_description`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.avatar.export_description%22)

> Retrieves the user's avatar from the filesystem and includes it in the export.

```diff
+Recupera o avatar do utilizador do sistema de ficheiros e o inclui na exportação.
```

#### [`flarum-gdpr.lib.data.default_user_action`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.default_user_action%22)

> No action, handled by default user table data handling.

```diff
+Sem ação; tratado pelo processamento predefinido dos dados da tabela de utilizadores.
```

#### [`flarum-gdpr.lib.data.discussions.export_description`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.discussions.export_description%22)

> Exports all discussions the user has started. Data restricted to title and creation date.

```diff
+Exporta todas as discussões iniciadas pelo utilizador. Dados restritos ao título e data de criação.
```

#### [`flarum-gdpr.lib.data.forum.export_description`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.forum.export_description%22)

> Exports the forum title, url, username, email and the current date.

```diff
+Exporta o título do fórum, Endereço URL, nome de utilizador, e-mail e a data atual.
```

#### [`flarum-gdpr.lib.data.no_action`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.no_action%22)

> No action taken.

```diff
+Nenhuma ação tomada.
```

#### [`flarum-gdpr.lib.data.posts.anonymize_description`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.posts.anonymize_description%22)

> Removes the IP address from all posts the user has made.

```diff
+Remove o endereço IP de todas as publicações feitas pelo utilizador.
```

#### [`flarum-gdpr.lib.data.posts.delete_description`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.posts.delete_description%22)

> Deletes all posts the user has made.

```diff
+Elimina todas as publicações feitas pelo utilizador.
```

#### [`flarum-gdpr.lib.data.posts.export_description`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.posts.export_description%22)

> Exports all posts the user has made. Data restricted to content, creation date, IP address and discussion ID.

```diff
+Exporta todas as publicações feitas pelo utilizador. Inclui apenas o conteúdo, a data de criação, o endereço IP e o ID da discussão.
```

#### [`flarum-gdpr.lib.data.tokens.delete_description`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.tokens.delete_description%22)

> Deletes all tokens the user has created.

```diff
+Elimina todos os tokens criados pelo utilizador.
```

#### [`flarum-gdpr.lib.data.tokens.export_description`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.tokens.export_description%22)

> Exports all tokens the user has created. Data restricted to creation date and token type.

```diff
+Exporta todos os tokens criados pelo utilizador. Dados restritos à data de criação e tipo de token.
```

#### [`flarum-gdpr.lib.data.user.anonymize_description`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.user.anonymize_description%22)

> Sets all columns on the user table to null. Non-nullable columns are set to their default values or special values. Password is changed, preferences set to default and all groups are removed.

```diff
+Define todas as colunas da tabela de utilizadores como nulas. As colunas não anuláveis recebem os respetivos valores predefinidos ou valores especiais. A palavra-passe é alterada, as preferências são repostas e todos os grupos são removidos.
```

#### [`flarum-gdpr.lib.data.user.delete_description`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.user.delete_description%22)

> Deletes the user from the database.

```diff
+Elimina o utilizador da base de dados.
```

#### [`flarum-gdpr.lib.data.user.export_description`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.user.export_description%22)

> Exports data from the user table. All columns except id, password.

```diff
+Exporta dados da tabela de utilizadores. Todas as colunas, exceto id e palavra-passe.
```

#### [`flarum-gdpr.lib.request_data.request_button`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.lib.request_data.request_button%22)

> Request archive

```diff
+Pedir ficheiro
```

#### [`flarum-gdpr.lib.request_data.text`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.lib.request_data.text%22)

> A zip archive will be prepared for you. Once it's ready, you'll receive a notification with a download link. The link will remain active for one day.
>

```diff
+Será preparado um ficheiro ZIP. Quando estiver pronto, receberá uma notificação com uma ligação para o descarregar. A ligação ficará ativa durante um dia.
+
```

#### [`flarum-gdpr.lib.request_data.title`](https://weblate.rob006.net/translate/flarum2/flarum-gdpr/pt/?q=context%3A%3D%22flarum-gdpr.lib.request_data.title%22)

> Request data for {username}

```diff
+Pedir dados de {username}
```


### `flarum-sticky` (missing)

#### [`flarum-sticky.admin.settings.pin_sticky_on_all_discussions_label`](https://weblate.rob006.net/translate/flarum2/flarum-sticky/pt/?q=context%3A%3D%22flarum-sticky.admin.settings.pin_sticky_on_all_discussions_label%22)

> Pin stickied discussions on the All Discussions page

```diff
+Manter discussões fixadas no topo da página Todas as Discussões
```


### `flarum-suspend` (missing)

#### [`flarum-suspend.email.no_reason_given`](https://weblate.rob006.net/translate/flarum2/flarum-suspend/pt/?q=context%3A%3D%22flarum-suspend.email.no_reason_given%22)

> No reason was given for this suspension.

```diff
+Nenhum motivo foi dado para esta suspensão.
```

#### [`flarum-suspend.email.suspended.subject`](https://weblate.rob006.net/translate/flarum2/flarum-suspend/pt/?q=context%3A%3D%22flarum-suspend.email.suspended.subject%22)

> Your account has been suspended

```diff
+A sua conta foi suspensa
```

#### [`flarum-suspend.email.unsuspended.subject`](https://weblate.rob006.net/translate/flarum2/flarum-suspend/pt/?q=context%3A%3D%22flarum-suspend.email.unsuspended.subject%22)

> Your account has been unsuspended

```diff
+A sua suspensão foi removida
```

#### [`flarum-suspend.forum.notifications.user_suspended_indefinite_text`](https://weblate.rob006.net/translate/flarum2/flarum-suspend/pt/?q=context%3A%3D%22flarum-suspend.forum.notifications.user_suspended_indefinite_text%22)

> You have been suspended indefinitely

```diff
+Foi suspenso indefinidamente
```

#### [`flarum-suspend.forum.suspend_user.display_message`](https://weblate.rob006.net/translate/flarum2/flarum-suspend/pt/?q=context%3A%3D%22flarum-suspend.forum.suspend_user.display_message%22)

> Display message for user

```diff
+Mensagem apresentada ao utilizador
```

#### [`flarum-suspend.forum.suspend_user.placeholder_optional`](https://weblate.rob006.net/translate/flarum2/flarum-suspend/pt/?q=context%3A%3D%22flarum-suspend.forum.suspend_user.placeholder_optional%22)

> Optional

```diff
+Opcional
```

#### [`flarum-suspend.forum.suspend_user.reason`](https://weblate.rob006.net/translate/flarum2/flarum-suspend/pt/?q=context%3A%3D%22flarum-suspend.forum.suspend_user.reason%22)

> Reason for suspension

```diff
+Motivo da suspensão
```

#### [`flarum-suspend.forum.suspension_info.dismiss_button`](https://weblate.rob006.net/translate/flarum2/flarum-suspend/pt/?q=context%3A%3D%22flarum-suspend.forum.suspension_info.dismiss_button%22)

> Dismiss

```diff
+Dispensar
```

#### [`flarum-suspend.forum.suspension_info.indefinite`](https://weblate.rob006.net/translate/flarum2/flarum-suspend/pt/?q=context%3A%3D%22flarum-suspend.forum.suspension_info.indefinite%22)

> This is an indefinite suspension

```diff
+Esta é uma suspensão indefinida
```

#### [`flarum-suspend.forum.suspension_info.limited`](https://weblate.rob006.net/translate/flarum2/flarum-suspend/pt/?q=context%3A%3D%22flarum-suspend.forum.suspension_info.limited%22)

> This suspension will be in force until {date}

```diff
+Esta suspensão estará em vigor até {date}
```

#### [`flarum-suspend.forum.suspension_info.title`](https://weblate.rob006.net/translate/flarum2/flarum-suspend/pt/?q=context%3A%3D%22flarum-suspend.forum.suspension_info.title%22)

> This account is suspended

```diff
+Esta conta está suspensa
```


### `fof-anti-spam` (missing)

#### [`flarum-audit.lib.browser.registration.blocked`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22flarum-audit.lib.browser.registration.blocked%22)

> Blocked registration for {username} ({email}) from {ip}

```diff
+Registo bloqueado para {username} ({email}) a partir de {ip}
```

#### [`flarum-audit.lib.browser.user.marked_as_spammer`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22flarum-audit.lib.browser.user.marked_as_spammer%22)

> Marked {username} as a spammer

```diff
+Marcou {username} como spammer
```

#### [`fof-anti-spam.admin.blocked_registrations.attempted-at`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.blocked_registrations.attempted-at%22)

> Attempted at

```diff
+Tentativa em
```

#### [`fof-anti-spam.admin.blocked_registrations.button`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.blocked_registrations.button%22)

> Blocked Registrations

```diff
+Registos bloqueados
```

#### [`fof-anti-spam.admin.blocked_registrations.delete_entry`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.blocked_registrations.delete_entry%22)

> Delete entry

```diff
+Eliminar registo
```

#### [`fof-anti-spam.admin.blocked_registrations.email`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.blocked_registrations.email%22)

> Email Address

```diff
+Endereço de E-mail
```

#### [`fof-anti-spam.admin.blocked_registrations.ip`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.blocked_registrations.ip%22)

> IP Address

```diff
+Endereço IP
```

#### [`fof-anti-spam.admin.blocked_registrations.login-provider`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.blocked_registrations.login-provider%22)

> Login Provider

```diff
+Fornecedor de Login
```

#### [`fof-anti-spam.admin.blocked_registrations.login-provider-data`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.blocked_registrations.login-provider-data%22)

> Login Provider Data

```diff
+Dados do Fornecedor de Login
```

#### [`fof-anti-spam.admin.blocked_registrations.no-records`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.blocked_registrations.no-records%22)

> No blocked registrations found.

```diff
+Nenhum registo bloqueado encontrado.
```

#### [`fof-anti-spam.admin.blocked_registrations.sfs-data`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.blocked_registrations.sfs-data%22)

> StopForumSpam Data

```diff
+Dados do StopForumSpam
```

#### [`fof-anti-spam.admin.blocked_registrations.title`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.blocked_registrations.title%22)

> Blocked Registrations

```diff
+Registos bloqueados
```

#### [`fof-anti-spam.admin.blocked_registrations.username`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.blocked_registrations.username%22)

> Username

```diff
+Nome de utilizador
```

#### [`fof-anti-spam.admin.permissions.spamblock_users_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.permissions.spamblock_users_label%22)

> Mark user as spammer

```diff
+Marcar utilizador como spammer
```

#### [`fof-anti-spam.admin.settings.default-actions.delete_discussions_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.default-actions.delete_discussions_label%22)

> Delete discussions

```diff
+Eliminar discussões
```

#### [`fof-anti-spam.admin.settings.default-actions.delete_posts_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.default-actions.delete_posts_label%22)

> Delete posts

```diff
+Eliminar publicações
```

#### [`fof-anti-spam.admin.settings.default-actions.delete_user_help`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.default-actions.delete_user_help%22)

> This will permanently delete the user. When disabled, the user will be suspended instead.

```diff
+Elimina permanentemente o utilizador. Quando esta opção está desativada, o utilizador é suspenso.
```

#### [`fof-anti-spam.admin.settings.default-actions.delete_user_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.default-actions.delete_user_label%22)

> Delete user

```diff
+Eliminar utilizador
```

#### [`fof-anti-spam.admin.settings.default-actions.heading`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.default-actions.heading%22)

> Default moderation actions

```diff
+Ações de moderação predefinidas
```

#### [`fof-anti-spam.admin.settings.default-actions.move_discussions_to_tags_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.default-actions.move_discussions_to_tags_label%22)

> Move discussions to tag(s)

```diff
+Mover discussões para tag(s)
```

#### [`fof-anti-spam.admin.settings.stopforumspam.api_key_instructions_text`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.stopforumspam.api_key_instructions_text%22)

> &lt;register&gt;Sign up for StopForumSpam&lt;/register&gt;. Then you will need to &lt;key&gt;obtain an API key&lt;/key&gt;.

```diff
+<register>Registe-se no StopForumSpam</register> e depois <key>obtenha uma chave da API</key>.
```

#### [`fof-anti-spam.admin.settings.stopforumspam.api_key_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.stopforumspam.api_key_label%22)

> API Key

```diff
+Chave de API
```

#### [`fof-anti-spam.admin.settings.stopforumspam.api_key_text`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.stopforumspam.api_key_text%22)

> You have the option to report spammers to StopForumSpam in order to keep the greater forum community spam free.

```diff
+Pode denunciar ao StopForumSpam quem envia spam e ajudar a proteger outros fóruns.
```

#### [`fof-anti-spam.admin.settings.stopforumspam.confidence_help`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.stopforumspam.confidence_help%22)

> The confidence score is a reasonably good indicator that the field under test would result in unwanted activity. Set your confidence level as a percentage. If the field is equal or above this figure, the registration will be blocked, regardless on the 'frequency' test above.

```diff
+O grau de confiança indica a probabilidade de o dado verificado estar associado a atividade indesejada. Defina o limiar em percentagem. Se o grau de confiança atingir ou ultrapassar esse valor, o registo é bloqueado independentemente da verificação de «frequência» acima.
```

#### [`fof-anti-spam.admin.settings.stopforumspam.confidence_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.stopforumspam.confidence_label%22)

> Confidence

```diff
+Confiança
```

#### [`fof-anti-spam.admin.settings.stopforumspam.email_hash_help`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.stopforumspam.email_hash_help%22)

> Pass a MD5 hash of the email address should you wish to not pass the email address itself. This method bypasses all blacklists, normalisation and obfuscation bypass checks.

```diff
+Envia um hash MD5 do endereço de e-mail caso não queira enviar o próprio endereço. Este método ignora todas as verificações de lista de bloqueio, normalização e contorno de ofuscação.
```

#### [`fof-anti-spam.admin.settings.stopforumspam.email_hash_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.stopforumspam.email_hash_label%22)

> Use hashed email address

```diff
+Usar hash do endereço de e-mail
```

#### [`fof-anti-spam.admin.settings.stopforumspam.email_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.stopforumspam.email_label%22)

> Email Spam Check

```diff
+Verificação de Spam por E-mail
```

#### [`fof-anti-spam.admin.settings.stopforumspam.frequency_help`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.stopforumspam.frequency_help%22)

> The number of spam reports between all enabled checks that will trip the spam filter.
> Ex: If the email has 1 hit, and the ip has 2 hits, there will be 3 hits in total. If the threshold is set to 3 or less we will prevent the registration.
>

```diff
+Número total de denúncias nas verificações ativas a partir do qual o filtro de spam bloqueia o registo.
+Por exemplo, se houver uma denúncia para o endereço de e-mail e duas para o endereço IP, o total é três. Se o limiar for três ou menos, o registo é bloqueado.
+
```

#### [`fof-anti-spam.admin.settings.stopforumspam.frequency_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.stopforumspam.frequency_label%22)

> Threshold

```diff
+Limite
```

#### [`fof-anti-spam.admin.settings.stopforumspam.introduction`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.stopforumspam.introduction%22)

> Checks new user registrations against the &lt;a&gt;StopForumSpam&lt;/a&gt; database. If either the &lt;code&gt;confidence&lt;/code&gt; or &lt;code&gt;frequency&lt;/code&gt; thresholds are reached, the user is prevented from completing their registration on your forum.
>
> SSO register via &lt;code&gt;fof/oauth&lt;/code&gt; and &lt;code&gt;fof/passport&lt;/code&gt; is also supported. Other SSO providers should work, but are untested.
>

```diff
+Consulta a base de dados do <a>StopForumSpam</a> para verificar novos registos. Quando o valor de <code>confidence</code> ou <code>frequency</code> atinge o limiar definido, o utilizador não consegue concluir o registo no fórum.
+
+Também é possível registar-se por início de sessão único (SSO) através de <code>fof/oauth</code> ou <code>fof/passport</code>. Outros fornecedores de SSO deverão funcionar, embora não tenham sido testados.
+
```

#### [`fof-anti-spam.admin.settings.stopforumspam.ip_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.stopforumspam.ip_label%22)

> IP Address Spam Check

```diff
+Verificação de Spam por Endereço IP
```

#### [`fof-anti-spam.admin.settings.stopforumspam.region_closest_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.stopforumspam.region_closest_label%22)

> Closest

```diff
+Mais próximo
```

#### [`fof-anti-spam.admin.settings.stopforumspam.region_europe_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.stopforumspam.region_europe_label%22)

> Europe

```diff
+Europa
```

#### [`fof-anti-spam.admin.settings.stopforumspam.region_us_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.stopforumspam.region_us_label%22)

> United States

```diff
+Estados Unidos
```

#### [`fof-anti-spam.admin.settings.stopforumspam.regional_endpoint_help`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.stopforumspam.regional_endpoint_help%22)

> By default we will direct the lookup to the closest regional server in order to provide the fastest response. Should you wish to restrict traffic to a specific region, such as for compliance with company or country privacy regulations, then you can force a connection to a specific region.

```diff
+Por predefinição, a consulta é encaminhada para o servidor regional mais próximo para obter uma resposta mais rápida. Pode forçar a ligação a uma região específica, por exemplo, para cumprir as regras de privacidade de uma empresa ou de um país.
```

#### [`fof-anti-spam.admin.settings.stopforumspam.regional_endpoint_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.stopforumspam.regional_endpoint_label%22)

> Geographic Access

```diff
+Acesso Geográfico
```

#### [`fof-anti-spam.admin.settings.stopforumspam.report_blocked_registrations_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.stopforumspam.report_blocked_registrations_label%22)

> Report blocked registrations

```diff
+Denunciar registos bloqueados
```

#### [`fof-anti-spam.admin.settings.stopforumspam.sfs_lookup_help`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.stopforumspam.sfs_lookup_help%22)

> If enabled, we will check the StopForumSpam database when a new user registers on your forum. If the user is found (username, IP address, email) and that data point is enabled along with the SFS confidence level reaching your defined level, they will be prevented from completing their registration.

```diff
+Quando esta opção está ativa, consultamos a base de dados do StopForumSpam sempre que alguém se regista. Se um dado com verificação ativa (nome de utilizador, endereço IP ou e-mail) for encontrado e o grau de confiança atingir o limiar definido, o utilizador não pode concluir o registo.
```

#### [`fof-anti-spam.admin.settings.stopforumspam.sfs_lookup_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.stopforumspam.sfs_lookup_label%22)

> Lookup registrations

```diff
+Verificar registos
```

#### [`fof-anti-spam.admin.settings.stopforumspam.username_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.admin.settings.stopforumspam.username_label%22)

> Username Spam Check

```diff
+Verificação de Spam por Nome de utilizador
```

#### [`fof-anti-spam.forum.message.stopforumspam.blocked`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.forum.message.stopforumspam.blocked%22)

> Details of your registration have been found in a spam prevention database, therefore your registration has been blocked.

```diff
+O seu registo foi bloqueado porque alguns dos dados introduzidos constam de uma base de dados de prevenção de spam.
```

#### [`fof-anti-spam.forum.spammer_modal.hard_delete_discussions_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.forum.spammer_modal.hard_delete_discussions_label%22)

> Delete discussions

```diff
+Eliminar discussões
```

#### [`fof-anti-spam.forum.spammer_modal.hard_delete_posts_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.forum.spammer_modal.hard_delete_posts_label%22)

> Delete posts

```diff
+Eliminar publicações
```

#### [`fof-anti-spam.forum.spammer_modal.hard_delete_user_help`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.forum.spammer_modal.hard_delete_user_help%22)

> This will permanently delete the user. When disabled, the user will be suspended instead.

```diff
+Elimina permanentemente o utilizador. Quando esta opção está desativada, o utilizador é suspenso.
```

#### [`fof-anti-spam.forum.spammer_modal.hard_delete_user_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.forum.spammer_modal.hard_delete_user_label%22)

> Delete user

```diff
+Eliminar utilizador
```

#### [`fof-anti-spam.forum.spammer_modal.intro`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.forum.spammer_modal.intro%22)

> When marking a user as a spammer, several actions will be taken, which depends on the extensions available on your forum.

```diff
+Ao sinalizar um utilizador por envio de spam, são executadas várias ações, consoante as extensões disponíveis no fórum.
```

#### [`fof-anti-spam.forum.spammer_modal.move_discussions_tag_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.forum.spammer_modal.move_discussions_tag_label%22)

> Move discussions to quarantined tag

```diff
+Mover discussões para a tag de quarentena
```

#### [`fof-anti-spam.forum.spammer_modal.process_button`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.forum.spammer_modal.process_button%22)

> Process

```diff
+Processar
```

#### [`fof-anti-spam.forum.spammer_modal.report_to_sfs_help`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.forum.spammer_modal.report_to_sfs_help%22)

> This will report the user's basic details (username, email, IP address) to StopForumSpam. This will help prevent the user from registering on other forums that use the StopForumSpam service.

```diff
+Envia ao StopForumSpam o nome de utilizador, o endereço de e-mail e o endereço IP. Isto ajuda a impedir que o utilizador se registe noutros fóruns que usam esse serviço.
```

#### [`fof-anti-spam.forum.spammer_modal.report_to_sfs_label`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.forum.spammer_modal.report_to_sfs_label%22)

> Report to StopForumSpam

```diff
+Denunciar ao StopForumSpam
```

#### [`fof-anti-spam.forum.spammer_modal.title`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.forum.spammer_modal.title%22)

> Mark {username} as a spammer

```diff
+Marcar {username} como spammer
```

#### [`fof-anti-spam.forum.user_controls.spammer_button`](https://weblate.rob006.net/translate/flarum2/fof-anti-spam/pt/?q=context%3A%3D%22fof-anti-spam.forum.user_controls.spammer_button%22)

> Spammer

```diff
+Spammer
```


### `fof-ban-ips` (missing)

#### [`flarum-gdpr.lib.data.bannedipdata.anonymize_description`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.bannedipdata.anonymize_description%22)

> Any IP addresses linked to the user are decoupled, but the IP itself will remain banned, along with the reason. Ensure no PII data is stored in the 'reason' field.

```diff
+Os endereços IP associados ao utilizador são dissociados, mas continuam bloqueados com o motivo indicado. Certifique-se de que o campo «motivo» não contém dados pessoais identificáveis.
```

#### [`flarum-gdpr.lib.data.bannedipdata.export_description`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.bannedipdata.export_description%22)

> If an IP ban record is associated with a user (i.e. the user was banned by IP), the user's IP address will be included in the export, along with the reason for the ban and the creation date.

```diff
+Se um registo de banimento de IP estiver associado a um utilizador (ou seja, o utilizador foi banido por IP), o endereço IP do utilizador será incluído na exportação, junto com o motivo do banimento e a data de criação.
```

#### [`fof-ban-ips.admin.empty_text`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.admin.empty_text%22)

> No banned IPs found.

```diff
+Nenhum IP banido encontrado.
```

#### [`fof-ban-ips.admin.modal.ban_ip_no_users`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.admin.modal.ban_ip_no_users%22)

> No one will be banned

```diff
+Ninguém será banido
```

#### [`fof-ban-ips.admin.modal.update_title`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.admin.modal.update_title%22)

> Update Banned IP

```diff
+Atualizar IP Banido
```

#### [`fof-ban-ips.admin.page.address_label`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.admin.page.address_label%22)

> =&gt; fof-ban-ips.ref.address\_label

```diff
+=> fof-ban-ips.ref.address_label
```

#### [`fof-ban-ips.admin.page.create_button`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.admin.page.create_button%22)

> =&gt; fof-ban-ips.ref.ban\_ip\_button

```diff
+=> fof-ban-ips.ref.ban_ip_button
```

#### [`fof-ban-ips.admin.page.creator_label`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.admin.page.creator_label%22)

> Creator

```diff
+Criado por
```

#### [`fof-ban-ips.admin.page.date_label`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.admin.page.date_label%22)

> Date

```diff
+Data
```

#### [`fof-ban-ips.admin.page.reason_label`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.admin.page.reason_label%22)

> =&gt; fof-ban-ips.ref.reason\_label

```diff
+=> fof-ban-ips.ref.reason_label
```

#### [`fof-ban-ips.admin.page.user_label`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.admin.page.user_label%22)

> User

```diff
+Utilizador
```

#### [`fof-ban-ips.admin.permissions.ban_ip_label`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.admin.permissions.ban_ip_label%22)

> =&gt; fof-ban-ips.ref.ban\_ip\_addresses

```diff
+=> fof-ban-ips.ref.ban_ip_addresses
```

#### [`fof-ban-ips.admin.permissions.view_banned_ip_list_label`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.admin.permissions.view_banned_ip_list_label%22)

> View banned IP address list

```diff
+Ver a lista de endereços IP banidos
```

#### [`fof-ban-ips.error.banned_ip_message`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.error.banned_ip_message%22)

> Authorization failed.

```diff
+Falha na autorização.
```

#### [`fof-ban-ips.error.no_ips_found_message`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.error.no_ips_found_message%22)

> No IP(s) found for user.

```diff
+Nenhum IP encontrado para o utilizador.
```

#### [`fof-ban-ips.forum.ban_ip_button`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.forum.ban_ip_button%22)

> =&gt; fof-ban-ips.ref.ban\_ip\_button

```diff
+=> fof-ban-ips.ref.ban_ip_button
```

#### [`fof-ban-ips.forum.modal.ban_ip_no_users`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.forum.modal.ban_ip_no_users%22)

> No one else will be banned

```diff
+Ninguém mais será banido
```

#### [`fof-ban-ips.forum.modal.ban_options_all_ip`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.forum.modal.ban_options_all_ip%22)

> Ban all IPs used by &lt;i&gt;{username}&lt;/i&gt;

```diff
+Banir todos os Endereços IP usados por <i>{username}</i>
```

#### [`fof-ban-ips.forum.modal.ban_options_only_ip`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.forum.modal.ban_options_only_ip%22)

> Only ban current IP (&lt;code&gt;{ip}&lt;/code&gt;)

```diff
+Banir apenas o IP atual (<code>{ip}</code>)
```

#### [`fof-ban-ips.forum.unban_ip_button`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.forum.unban_ip_button%22)

> =&gt; fof-ban-ips.ref.unban\_ip\_button

```diff
+=> fof-ban-ips.ref.unban_ip_button
```

#### [`fof-ban-ips.forum.user_controls.ban_button`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.forum.user_controls.ban_button%22)

> =&gt; fof-ban-ips.ref.ban\_label

```diff
+=> fof-ban-ips.ref.ban_label
```

#### [`fof-ban-ips.forum.user_controls.unban_button`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.forum.user_controls.unban_button%22)

> =&gt; fof-ban-ips.ref.unban\_label

```diff
+=> fof-ban-ips.ref.unban_label
```

#### [`fof-ban-ips.lib.modal.address_label`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.lib.modal.address_label%22)

> =&gt; fof-ban-ips.ref.address\_label

```diff
+=> fof-ban-ips.ref.address_label
```

#### [`fof-ban-ips.lib.modal.ban_button`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.lib.modal.ban_button%22)

> =&gt; fof-ban-ips.ref.ban\_label

```diff
+=> fof-ban-ips.ref.ban_label
```

#### [`fof-ban-ips.lib.modal.ban_ip_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.lib.modal.ban_ip_confirmation%22)

> Are you sure you want to block this IP address from use on the forum? This will block users with this IP address(es) from logging in and registering.

```diff
+Tem a certeza de que pretende bloquear o uso deste endereço IP no fórum? Isso impedirá que utilizadores com este(s) endereço(s) IP entrem e se registem.
```

#### [`fof-ban-ips.lib.modal.ban_ip_users`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.lib.modal.ban_ip_users%22)

> {count, plural, one {User {users} will be banned} other {Users {users} will be banned}}

```diff
+{count, plural, one {O utilizador {users} será banido} other {Os utilizadores {users} serão banidos}}
```

#### [`fof-ban-ips.lib.modal.check_button`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.lib.modal.check_button%22)

> Check

```diff
+Verificar
```

#### [`fof-ban-ips.lib.modal.reason_label`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.lib.modal.reason_label%22)

> =&gt; fof-ban-ips.ref.reason\_label

```diff
+=> fof-ban-ips.ref.reason_label
```

#### [`fof-ban-ips.lib.modal.save_button`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.lib.modal.save_button%22)

> Save

```diff
+Guardar
```

#### [`fof-ban-ips.lib.modal.title`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.lib.modal.title%22)

> =&gt; fof-ban-ips.ref.ban\_ip\_addresses

```diff
+=> fof-ban-ips.ref.ban_ip_addresses
```

#### [`fof-ban-ips.lib.modal.unban_button`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.lib.modal.unban_button%22)

> =&gt; fof-ban-ips.ref.unban\_label

```diff
+=> fof-ban-ips.ref.unban_label
```

#### [`fof-ban-ips.lib.modal.unban_ip_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.lib.modal.unban_ip_confirmation%22)

> Are you sure you want to unban this user and all other users not banned by other IPs?

```diff
+Tem a certeza de que pretende anular o banimento de este utilizador e todos os outros utilizadores não banidos por outros Endereços IP?
```

#### [`fof-ban-ips.lib.modal.unban_ip_no_users`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.lib.modal.unban_ip_no_users%22)

> No one else will be unbanned

```diff
+Ninguém mais voltará a ter acesso
```

#### [`fof-ban-ips.lib.modal.unban_ip_users`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.lib.modal.unban_ip_users%22)

> {count, plural, one {User {users} will be unbanned} other {Users {users} will be unbanned}}

```diff
+{count, plural, one {O utilizador {users} voltará a ter acesso} other {Os utilizadores {users} voltarão a ter acesso}}
```

#### [`fof-ban-ips.lib.modal.unban_options_all_ip`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.lib.modal.unban_options_all_ip%22)

> Unban all IPs used by &lt;i&gt;{username}&lt;/i&gt;

```diff
+Anular o banimento de todos os Endereços IP usados por <i>{username}</i>
```

#### [`fof-ban-ips.lib.modal.unban_options_only_ip`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.lib.modal.unban_options_only_ip%22)

> Only unban current IP (&lt;code&gt;{ip}&lt;/code&gt;)

```diff
+Anular o banimento de apenas o IP atual (<code>{ip}</code>)
```

#### [`fof-ban-ips.lib.modal.unban_title`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.lib.modal.unban_title%22)

> =&gt; fof-ban-ips.ref.unban\_ip\_addresses

```diff
+=> fof-ban-ips.ref.unban_ip_addresses
```

#### [`fof-ban-ips.lib.modal.unbanned_ips`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.lib.modal.unbanned_ips%22)

> Unbanned &lt;code&gt;{ips}&lt;/code&gt;.

```diff
+Bloqueio de endereços IP anulado: <code>{ips}</code>.
```

#### [`fof-ban-ips.ref.address_label`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.ref.address_label%22)

> IP Address

```diff
+Endereço IP
```

#### [`fof-ban-ips.ref.ban_ip_addresses`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.ref.ban_ip_addresses%22)

> Ban IP(s)

```diff
+Banir IP(s)
```

#### [`fof-ban-ips.ref.ban_ip_button`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.ref.ban_ip_button%22)

> Ban IP

```diff
+Banir IP
```

#### [`fof-ban-ips.ref.reason_label`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.ref.reason_label%22)

> Reason

```diff
+Motivo
```

#### [`fof-ban-ips.ref.unban_ip_addresses`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.ref.unban_ip_addresses%22)

> Unban IP(s)

```diff
+Anular o banimento de IP(s)
```

#### [`fof-ban-ips.ref.unban_ip_button`](https://weblate.rob006.net/translate/flarum2/fof-ban-ips/pt/?q=context%3A%3D%22fof-ban-ips.ref.unban_ip_button%22)

> Unban IP

```diff
+Anular o banimento de IP
```


### `fof-byobu` (missing)

#### [`fof-byobu.admin.permission.edit_group_recipients`](https://weblate.rob006.net/translate/flarum2/fof-byobu/pt/?q=context%3A%3D%22fof-byobu.admin.permission.edit_group_recipients%22)

> Edit groups partaking in private discussions

```diff
+Editar os grupos participantes de discussões privadas
```

#### [`fof-byobu.admin.permission.edit_user_recipients`](https://weblate.rob006.net/translate/flarum2/fof-byobu/pt/?q=context%3A%3D%22fof-byobu.admin.permission.edit_user_recipients%22)

> Edit users partaking in private discussions

```diff
+Editar os utilizadores participantes de discussões privadas
```

#### [`fof-byobu.admin.permission.make_private_into_public`](https://weblate.rob006.net/translate/flarum2/fof-byobu/pt/?q=context%3A%3D%22fof-byobu.admin.permission.make_private_into_public%22)

> Transform a private discussion into a public discussion

```diff
+Transformar uma discussão privada em discussão pública
```

#### [`fof-byobu.admin.permission.view_private_discussions-when-flagged`](https://weblate.rob006.net/translate/flarum2/fof-byobu/pt/?q=context%3A%3D%22fof-byobu.admin.permission.view_private_discussions-when-flagged%22)

> View private discussions of other users if flagged

```diff
+Ver discussões privadas de outros utilizadores quando sinalizadas
```

#### [`fof-byobu.admin.settings.badge-icon`](https://weblate.rob006.net/translate/flarum2/fof-byobu/pt/?q=context%3A%3D%22fof-byobu.admin.settings.badge-icon%22)

> Byobu Discussion Badge

```diff
+Emblema de Discussão do Byobu
```

#### [`fof-byobu.admin.settings.delete_on_last_recipient_left`](https://weblate.rob006.net/translate/flarum2/fof-byobu/pt/?q=context%3A%3D%22fof-byobu.admin.settings.delete_on_last_recipient_left%22)

> Delete PDs when the last user leaves

```diff
+Eliminar DPs quando o último utilizador sair
```

#### [`fof-byobu.admin.settings.delete_on_last_recipient_left_help`](https://weblate.rob006.net/translate/flarum2/fof-byobu/pt/?q=context%3A%3D%22fof-byobu.admin.settings.delete_on_last_recipient_left_help%22)

> If enabled, PDs will be permanently deleted from the database when the last user leaves. Otherwise, the PD will be soft-deleted/hidden.

```diff
+Se ativado, as discussões privadas (DPs) serão eliminadas permanentemente da base de dados quando o último utilizador sair. Caso contrário, a DP será apenas ocultada (soft delete).
```

#### [`fof-byobu.admin.settings.enable-make-public-option`](https://weblate.rob006.net/translate/flarum2/fof-byobu/pt/?q=context%3A%3D%22fof-byobu.admin.settings.enable-make-public-option%22)

> Enable the "make public" ability

```diff
+Ativar a opção "tornar pública"
```

#### [`fof-byobu.admin.settings.enable-make-public-option-help`](https://weblate.rob006.net/translate/flarum2/fof-byobu/pt/?q=context%3A%3D%22fof-byobu.admin.settings.enable-make-public-option-help%22)

> Adds the ability for those with permission to remove all recipients, assign a new tag and make the discussion publically visible (accoring to the visibility settings of the chosen tag).

```diff
+Permite que quem tem permissão remova todos os destinatários, atribua uma nova etiqueta e torne a discussão visível publicamente (de acordo com as definições de visibilidade da etiqueta escolhida).
```

#### [`fof-byobu.admin.settings.hide_from_all_discussions_page`](https://weblate.rob006.net/translate/flarum2/fof-byobu/pt/?q=context%3A%3D%22fof-byobu.admin.settings.hide_from_all_discussions_page%22)

> Hide PDs from "All Discussions" page

```diff
+Ocultar DPs da página "Todas as Discussões"
```

#### [`fof-byobu.admin.settings.hide_from_all_discussions_page_help`](https://weblate.rob006.net/translate/flarum2/fof-byobu/pt/?q=context%3A%3D%22fof-byobu.admin.settings.hide_from_all_discussions_page_help%22)

> Private discussions will only be accessible from the "Private Discussions" page or the user profile

```diff
+As discussões privadas só poderão ser consultadas pela página "Discussões Privadas" ou pelo perfil do utilizador
```

#### [`fof-byobu.admin.settings.post-event-icon`](https://weblate.rob006.net/translate/flarum2/fof-byobu/pt/?q=context%3A%3D%22fof-byobu.admin.settings.post-event-icon%22)

> Byobu Post Events

```diff
+Eventos de Publicação do Byobu
```

#### [`fof-byobu.email.subject.private_discussion_added`](https://weblate.rob006.net/translate/flarum2/fof-byobu/pt/?q=context%3A%3D%22fof-byobu.email.subject.private_discussion_added%22)

> \[Private Discussion\] {display\_name} added you to a private discussion

```diff
+[Discussão Privada] {display_name} adicionou-o a uma discussão privada
```

#### [`fof-byobu.email.subject.private_discussion_created`](https://weblate.rob006.net/translate/flarum2/fof-byobu/pt/?q=context%3A%3D%22fof-byobu.email.subject.private_discussion_created%22)

> \[Private Discussion\] {display\_name} started a new private discussion with you

```diff
+[Discussão Privada] {display_name} iniciou uma nova discussão privada consigo
```

#### [`fof-byobu.email.subject.private_discussion_replied`](https://weblate.rob006.net/translate/flarum2/fof-byobu/pt/?q=context%3A%3D%22fof-byobu.email.subject.private_discussion_replied%22)

> \[Private Discussion\] {display\_name} posted in a private discussion

```diff
+[Discussão Privada] {display_name} publicou numa discussão privada
```

#### [`fof-byobu.email.subject.recipient_removed`](https://weblate.rob006.net/translate/flarum2/fof-byobu/pt/?q=context%3A%3D%22fof-byobu.email.subject.recipient_removed%22)

> \[Private Discussion\] {display\_name} left the discussion

```diff
+[Discussão Privada] {display_name} saiu da discussão
```

#### [`fof-byobu.forum.hero.title`](https://weblate.rob006.net/translate/flarum2/fof-byobu/pt/?q=context%3A%3D%22fof-byobu.forum.hero.title%22)

> =&gt; fof-byobu.forum.nav.nav\_item

```diff
+=> fof-byobu.forum.nav.nav_item
```


### `fof-default-group` (missing)

#### [`fof-default-group.admin.settings.info`](https://weblate.rob006.net/translate/flarum2/fof-default-group/pt/?q=context%3A%3D%22fof-default-group.admin.settings.info%22)

> Below you can select the group to assign a user when their account is activated.

```diff
+Selecione abaixo o grupo a ser atribuído ao utilizador quando a conta dele for ativada.
```


### `fof-default-user-preferences` (missing)

#### [`fof-default-user-preferences.admin.settings.discloseOnline`](https://weblate.rob006.net/translate/flarum2/fof-default-user-preferences/pt/?q=context%3A%3D%22fof-default-user-preferences.admin.settings.discloseOnline%22)

> Disclose Online

```diff
+Revelar Status Online
```

#### [`fof-default-user-preferences.admin.settings.discloseOnline-help`](https://weblate.rob006.net/translate/flarum2/fof-default-user-preferences/pt/?q=context%3A%3D%22fof-default-user-preferences.admin.settings.discloseOnline-help%22)

> When enabled, new users will allow others to see when they are online. Admins and other users with permission will still be able to see online status regardless of this setting.

```diff
+Quando ativado, os novos utilizadores permitirão que outros vejam quando estão online. Administradores e outros utilizadores com permissão ainda poderão ver o status online, independentemente desta definição.
```

#### [`fof-default-user-preferences.admin.settings.followAfterReply`](https://weblate.rob006.net/translate/flarum2/fof-default-user-preferences/pt/?q=context%3A%3D%22fof-default-user-preferences.admin.settings.followAfterReply%22)

> Follow after reply

```diff
+Seguir após responder
```

#### [`fof-default-user-preferences.admin.settings.followAfterReply-help`](https://weblate.rob006.net/translate/flarum2/fof-default-user-preferences/pt/?q=context%3A%3D%22fof-default-user-preferences.admin.settings.followAfterReply-help%22)

> When enabled, new users will automatically follow discussions they reply to or comment on.

```diff
+Quando ativado, os novos utilizadores seguirão automaticamente as discussões em que responderem ou comentarem.
```

#### [`fof-default-user-preferences.admin.settings.groupMentioned`](https://weblate.rob006.net/translate/flarum2/fof-default-user-preferences/pt/?q=context%3A%3D%22fof-default-user-preferences.admin.settings.groupMentioned%22)

> Group mentioned email

```diff
+E-mail de grupo mencionado
```

#### [`fof-default-user-preferences.admin.settings.indexProfile`](https://weblate.rob006.net/translate/flarum2/fof-default-user-preferences/pt/?q=context%3A%3D%22fof-default-user-preferences.admin.settings.indexProfile%22)

> Index Profile

```diff
+Indexar Perfil
```

#### [`fof-default-user-preferences.admin.settings.indexProfile-help`](https://weblate.rob006.net/translate/flarum2/fof-default-user-preferences/pt/?q=context%3A%3D%22fof-default-user-preferences.admin.settings.indexProfile-help%22)

> When enabled, new users will allow search engines to index their profile page, unless blocked by other site or extension settings.

```diff
+Por omissão, os novos utilizadores permitem que os motores de pesquisa indexem a sua página de perfil, desde que outras definições do fórum ou das extensões o permitam.
```

#### [`fof-default-user-preferences.admin.settings.postMentioned`](https://weblate.rob006.net/translate/flarum2/fof-default-user-preferences/pt/?q=context%3A%3D%22fof-default-user-preferences.admin.settings.postMentioned%22)

> Post mentioned email

```diff
+E-mail de publicação mencionada
```

#### [`fof-default-user-preferences.admin.settings.postMentioned-help`](https://weblate.rob006.net/translate/flarum2/fof-default-user-preferences/pt/?q=context%3A%3D%22fof-default-user-preferences.admin.settings.postMentioned-help%22)

> When enabled, new users will automatically opt into receiving an email notification when one of their posts is mentioned.

```diff
+Quando ativado, os novos utilizadores optarão automaticamente por receber uma notificação por e-mail quando uma das suas publicações for mencionada.
```

#### [`fof-default-user-preferences.admin.settings.userMentioned`](https://weblate.rob006.net/translate/flarum2/fof-default-user-preferences/pt/?q=context%3A%3D%22fof-default-user-preferences.admin.settings.userMentioned%22)

> User mentioned email

```diff
+E-mail de utilizador mencionado
```

#### [`fof-default-user-preferences.admin.settings.userMentioned-help`](https://weblate.rob006.net/translate/flarum2/fof-default-user-preferences/pt/?q=context%3A%3D%22fof-default-user-preferences.admin.settings.userMentioned-help%22)

> When enabled, new users will automatically opt into receiving an email notification when they are @mentioned.

```diff
+Quando ativado, os novos utilizadores optarão automaticamente por receber uma notificação por e-mail quando forem @mencionados.
```


### `fof-discussion-thumbnail` (missing)

#### [`fof-discussion-thumbnail.admin.settings.link_to_discussion_label`](https://weblate.rob006.net/translate/flarum2/fof-discussion-thumbnail/pt/?q=context%3A%3D%22fof-discussion-thumbnail.admin.settings.link_to_discussion_label%22)

> Make discussion thumbnails link to discussion and not user

```diff
+Fazer a miniatura da discussão levar à discussão, não ao utilizador
```


### `fof-disposable-emails` (missing)

#### [`fof-email-checker.error.disposable_email_message`](https://weblate.rob006.net/translate/flarum2/fof-disposable-emails/pt/?q=context%3A%3D%22fof-email-checker.error.disposable_email_message%22)

> You may not use a disposable email.

```diff
+Não pode usar um e-mail descartável.
```


### `fof-first-post-approval` (missing)

#### [`fof-first-post-approval.admin.permissions.bypass`](https://weblate.rob006.net/translate/flarum2/fof-first-post-approval/pt/?q=context%3A%3D%22fof-first-post-approval.admin.permissions.bypass%22)

> Post without first post approval

```diff
+Publicar sem aprovação da primeira publicação
```

#### [`fof-first-post-approval.admin.settings.discussionCount`](https://weblate.rob006.net/translate/flarum2/fof-first-post-approval/pt/?q=context%3A%3D%22fof-first-post-approval.admin.settings.discussionCount%22)

> Number of first discussions to require approval for

```diff
+Número de primeiras discussões que exigem aprovação
```

#### [`fof-first-post-approval.admin.settings.discussionCount_help`](https://weblate.rob006.net/translate/flarum2/fof-first-post-approval/pt/?q=context%3A%3D%22fof-first-post-approval.admin.settings.discussionCount_help%22)

> Set to 0 to hold new discussions for approval based on the number of posts instead.

```diff
+Defina 0 para reter novas discussões para aprovação com base no número de publicações.
```

#### [`fof-first-post-approval.admin.settings.postCount`](https://weblate.rob006.net/translate/flarum2/fof-first-post-approval/pt/?q=context%3A%3D%22fof-first-post-approval.admin.settings.postCount%22)

> Number of first posts to require approval for

```diff
+Número de publicações iniciais que exigem aprovação
```

#### [`fof-first-post-approval.admin.settings.postCount_help`](https://weblate.rob006.net/translate/flarum2/fof-first-post-approval/pt/?q=context%3A%3D%22fof-first-post-approval.admin.settings.postCount_help%22)

> Once this many posts by a user have been approved, their posts are published immediately.

```diff
+Depois de aprovar este número de publicações de um utilizador, as suas publicações passam a ser publicadas imediatamente.
```

#### [`fof-first-post-approval.admin.settings.restrictPrivateDiscussions`](https://weblate.rob006.net/translate/flarum2/fof-first-post-approval/pt/?q=context%3A%3D%22fof-first-post-approval.admin.settings.restrictPrivateDiscussions%22)

> Prevent private discussions until approved

```diff
+Impedir discussões privadas até a aprovação
```

#### [`fof-first-post-approval.admin.settings.restrictPrivateDiscussions_help`](https://weblate.rob006.net/translate/flarum2/fof-first-post-approval/pt/?q=context%3A%3D%22fof-first-post-approval.admin.settings.restrictPrivateDiscussions_help%22)

> Private discussions cannot be held for approval, so users still subject to first post approval are stopped from starting them. Turn this off to let them start private discussions freely.

```diff
+As discussões privadas não podem ser retidas para aprovação, pelo que os utilizadores ainda sujeitos à aprovação da primeira publicação são impedidos de as iniciar. Desative para permitir que iniciem discussões privadas livremente.
```


### `fof-follow-tags` (missing)

#### [`flarum-gdpr.lib.data.tagsubscription.anonymize_description`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.tagsubscription.anonymize_description%22)

> Removes the subscription of the user to the tag.

```diff
+Remove a inscrição do utilizador na etiqueta.
```

#### [`flarum-gdpr.lib.data.tagsubscription.export_description`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.tagsubscription.export_description%22)

> Exports details of the subscription level for a tag, if one exists.

```diff
+Exporta detalhes do nível de inscrição numa etiqueta, se houver.
```

#### [`fof-follow-tags.admin.basics.following_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.admin.basics.following_label%22)

> =&gt; flarum-subscriptions.forum.index.following\_link

```diff
+=> flarum-subscriptions.forum.index.following_link
```

#### [`fof-follow-tags.admin.settings.all_discussions_on_following_page_for_guests_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.admin.settings.all_discussions_on_following_page_for_guests_label%22)

> Show all discussions on the Following page for guests

```diff
+Mostrar todas as discussões na página A seguir para convidados
```

#### [`fof-follow-tags.admin.settings.following_none_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.admin.settings.following_none_label%22)

> =&gt; fof-follow-tags.ref.filtering\_options.none

```diff
+=> fof-follow-tags.ref.filtering_options.none
```

#### [`fof-follow-tags.admin.settings.following_page_default_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.admin.settings.following_page_default_label%22)

> Default Following Page Filtering

```diff
+Filtro predefinido da página A seguir
```

#### [`fof-follow-tags.admin.settings.following_tags_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.admin.settings.following_tags_label%22)

> =&gt; fof-follow-tags.ref.filtering\_options.tags

```diff
+=> fof-follow-tags.ref.filtering_options.tags
```

#### [`fof-follow-tags.admin.settings.prompt_button_on_following_page_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_button_on_following_page_label%22)

> Show a "Choose tags to follow" button on the Following page

```diff
+Mostrar um botão "Escolher etiquetas para seguir" na página A seguir
```

#### [`fof-follow-tags.admin.settings.prompt_new_users_help`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_new_users_help%22)

> Users who have not confirmed their choice yet will be shown a modal asking them to follow tags. The modal will keep coming back on each visit until they press "Continue to forum".
>

```diff
+Utilizadores que ainda não confirmaram a escolha verão um modal a pedir que sigam etiquetas. O modal voltará a aparecer em cada visita até que cliquem em "Continuar para o fórum".
+
```

#### [`fof-follow-tags.admin.settings.prompt_new_users_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_new_users_label%22)

> Prompt new users to choose tags to follow

```diff
+Pedir aos novos utilizadores que escolham etiquetas para seguir
```

#### [`fof-follow-tags.admin.settings.prompt_tag_ids_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_tag_ids_label%22)

> Tags to offer

```diff
+Etiquetas a oferecer
```

#### [`fof-follow-tags.admin.settings.prompt_tag_strategy_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_tag_strategy_label%22)

> Tags to offer in the prompt

```diff
+Etiquetas a oferecer no modal
```

#### [`fof-follow-tags.admin.settings.prompt_tag_strategy_options.all`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_tag_strategy_options.all%22)

> All tags

```diff
+Todas as etiquetas
```

#### [`fof-follow-tags.admin.settings.prompt_tag_strategy_options.list`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_tag_strategy_options.list%22)

> Tags selected below

```diff
+Etiquetas selecionadas abaixo
```

#### [`fof-follow-tags.admin.settings.prompt_tag_strategy_options.primary`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_tag_strategy_options.primary%22)

> First-level primary tags

```diff
+Etiquetas primárias de primeiro nível
```

#### [`fof-follow-tags.admin.settings.prompt_tag_strategy_options.primaryAndChildren`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_tag_strategy_options.primaryAndChildren%22)

> All primary tags of any level

```diff
+Todas as etiquetas primárias de qualquer nível
```

#### [`fof-follow-tags.admin.settings.prompt_tag_strategy_options.primaryAndSecondary`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_tag_strategy_options.primaryAndSecondary%22)

> First-level primary tags and secondary tags

```diff
+Etiquetas primárias de primeiro nível e etiquetas secundárias
```

#### [`fof-follow-tags.admin.settings.prompt_tag_strategy_options.secondary`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.admin.settings.prompt_tag_strategy_options.secondary%22)

> Only secondary tags

```diff
+Apenas etiquetas secundárias
```

#### [`fof-follow-tags.forum.badge.lurking_tag_tooltip`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.forum.badge.lurking_tag_tooltip%22)

> Lurking

```diff
+A espreitar
```

#### [`fof-follow-tags.forum.hero.title`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.forum.hero.title%22)

> =&gt; flarum-subscriptions.forum.index.following\_link

```diff
+=> flarum-subscriptions.forum.index.following_link
```

#### [`fof-follow-tags.forum.index.following.following_none_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.forum.index.following.following_none_label%22)

> =&gt; fof-follow-tags.ref.filtering\_options.none

```diff
+=> fof-follow-tags.ref.filtering_options.none
```

#### [`fof-follow-tags.forum.index.following.following_tags_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.forum.index.following.following_tags_label%22)

> =&gt; fof-follow-tags.ref.filtering\_options.tags

```diff
+=> fof-follow-tags.ref.filtering_options.tags
```

#### [`fof-follow-tags.forum.prompt.choose_button`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.forum.prompt.choose_button%22)

> Choose tags to follow

```diff
+Escolher etiquetas para seguir
```

#### [`fof-follow-tags.forum.prompt.continue_button`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.forum.prompt.continue_button%22)

> Continue to forum

```diff
+Continuar para o fórum
```

#### [`fof-follow-tags.forum.prompt.later_button`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.forum.prompt.later_button%22)

> Remind me later

```diff
+Lembrar mais tarde
```

#### [`fof-follow-tags.forum.prompt.modal_title`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.forum.prompt.modal_title%22)

> Choose tags to follow

```diff
+Escolher etiquetas para seguir
```

#### [`fof-follow-tags.forum.settings.notify_new_discussion_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.forum.settings.notify_new_discussion_label%22)

> Someone creates a discussion in a tag I'm following

```diff
+Alguém cria uma discussão numa etiqueta que estou a seguir
```

#### [`fof-follow-tags.forum.settings.notify_new_discussion_tag_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.forum.settings.notify_new_discussion_tag_label%22)

> Someone re-tags a discussion to a tag I'm following

```diff
+Alguém muda a etiqueta de uma discussão para uma etiqueta que estou a seguir
```

#### [`fof-follow-tags.forum.settings.notify_new_post_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.forum.settings.notify_new_post_label%22)

> Someone posts in a tag I'm following

```diff
+Alguém posta numa etiqueta que estou a seguir
```

#### [`fof-follow-tags.forum.sub_controls.header`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.forum.sub_controls.header%22)

> Subscription for {tagName}

```diff
+Inscrição em {tagName}
```

#### [`fof-follow-tags.forum.sub_controls.lurking_button`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.forum.sub_controls.lurking_button%22)

> =&gt; fof-follow-tags.ref.lurking

```diff
+=> fof-follow-tags.ref.lurking
```

#### [`fof-follow-tags.forum.sub_controls.submit_button`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.forum.sub_controls.submit_button%22)

> Confirm subscription

```diff
+Confirmar inscrição
```

#### [`fof-follow-tags.forum.sub_controls.subscription_label`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.forum.sub_controls.subscription_label%22)

> Select your subscription level for {tagName}

```diff
+Selecione o seu nível de inscrição em {tagName}
```

#### [`fof-follow-tags.ref.lurking`](https://weblate.rob006.net/translate/flarum2/fof-follow-tags/pt/?q=context%3A%3D%22fof-follow-tags.ref.lurking%22)

> Lurking

```diff
+A espreitar
```


### `fof-formatting` (missing)

#### [`fof-formatting.admin.plugins.Autoimage`](https://weblate.rob006.net/translate/flarum2/fof-formatting/pt/?q=context%3A%3D%22fof-formatting.admin.plugins.Autoimage%22)

> Convert image URLs into actual images

```diff
+Converter Endereços URL de imagem em imagens reais
```

#### [`fof-formatting.admin.plugins.Autovideo`](https://weblate.rob006.net/translate/flarum2/fof-formatting/pt/?q=context%3A%3D%22fof-formatting.admin.plugins.Autovideo%22)

> Convert video URLs into playable videos

```diff
+Converter Endereços URL de vídeo em vídeos reproduzíveis
```

#### [`fof-formatting.admin.plugins.FancyPants`](https://weblate.rob006.net/translate/flarum2/fof-formatting/pt/?q=context%3A%3D%22fof-formatting.admin.plugins.FancyPants%22)

> Use fancy typography

```diff
+Usar tipografia sofisticada
```

#### [`fof-formatting.admin.plugins.HTMLEntities`](https://weblate.rob006.net/translate/flarum2/fof-formatting/pt/?q=context%3A%3D%22fof-formatting.admin.plugins.HTMLEntities%22)

> Use HTML entities

```diff
+Usar entidades HTML
```

#### [`fof-formatting.admin.plugins.MediaEmbed`](https://weblate.rob006.net/translate/flarum2/fof-formatting/pt/?q=context%3A%3D%22fof-formatting.admin.plugins.MediaEmbed%22)

> Embed content from allowed sites

```diff
+Incorporar conteúdo de sítios permitidos
```

#### [`fof-formatting.admin.plugins.PipeTables`](https://weblate.rob006.net/translate/flarum2/fof-formatting/pt/?q=context%3A%3D%22fof-formatting.admin.plugins.PipeTables%22)

> ASCII-style tables

```diff
+Tabelas em estilo ASCII
```

#### [`fof-formatting.admin.plugins.TaskLists`](https://weblate.rob006.net/translate/flarum2/fof-formatting/pt/?q=context%3A%3D%22fof-formatting.admin.plugins.TaskLists%22)

> GitHub/GitLab flavored task lists

```diff
+Listas de tarefas no estilo GitHub/GitLab
```


### `fof-horizon` (missing)

#### [`fof-horizon.admin.settings.trim_completed`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.settings.trim_completed%22)

> Trim Completed Jobs

```diff
+Limpar Jobs Concluídos
```

#### [`fof-horizon.admin.settings.trim_completed_help`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.settings.trim_completed_help%22)

> This table is used to display completed jobs in the Horizon dashboard.
>

```diff
+Esta tabela é utilizada para apresentar os jobs concluídos no painel do Horizon.
+
```

#### [`fof-horizon.admin.settings.trim_failed`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.settings.trim_failed%22)

> Trim Failed Jobs

```diff
+Limpar Jobs com Falha
```

#### [`fof-horizon.admin.settings.trim_failed_help`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.settings.trim_failed_help%22)

> This table is used to display failed jobs in the Horizon dashboard.
>

```diff
+Esta tabela é utilizada para apresentar os jobs com falha no painel do Horizon.
+
```

#### [`fof-horizon.admin.settings.trim_help`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.settings.trim_help%22)

> Here you can configure for how long (in minutes) you desire Horizon to
> persist the recent and failed jobs. Typically, recent jobs are kept
> for one hour while all failed jobs are stored for an entire week.
>

```diff
+Aqui pode configurar durante quanto tempo (em minutos) pretende que o Horizon
+mantenha os jobs recentes e os jobs com falha. Normalmente, os jobs recentes são mantidos
+durante uma hora, enquanto todos os jobs com falha são guardados durante uma semana inteira.
+
```

#### [`fof-horizon.admin.settings.trim_monitored`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.settings.trim_monitored%22)

> Trim Monitored Jobs

```diff
+Limpar Jobs Monitorizados
```

#### [`fof-horizon.admin.settings.trim_monitored_help`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.settings.trim_monitored_help%22)

> This table is used to display monitored jobs in the Horizon dashboard.
>

```diff
+Esta tabela é utilizada para apresentar os jobs monitorizados no painel do Horizon.
+
```

#### [`fof-horizon.admin.settings.trim_pending`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.settings.trim_pending%22)

> Trim Pending Jobs

```diff
+Limpar Jobs Pendentes
```

#### [`fof-horizon.admin.settings.trim_pending_help`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.settings.trim_pending_help%22)

> This table is used to display pending jobs in the Horizon dashboard.
>

```diff
+Esta tabela é utilizada para apresentar os jobs pendentes no painel do Horizon.
+
```

#### [`fof-horizon.admin.settings.trim_recent`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.settings.trim_recent%22)

> Trim Recent Jobs

```diff
+Limpar Jobs Recentes
```

#### [`fof-horizon.admin.settings.trim_recent_failed`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.settings.trim_recent_failed%22)

> Trim Recent Failed Jobs

```diff
+Limpar Jobs com Falha Recentes
```

#### [`fof-horizon.admin.settings.trim_recent_failed_help`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.settings.trim_recent_failed_help%22)

> This table is used to display recent failed jobs in the Horizon dashboard.
>

```diff
+Esta tabela é utilizada para apresentar os jobs com falha recentes no painel do Horizon.
+
```

#### [`fof-horizon.admin.settings.trim_recent_help`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.settings.trim_recent_help%22)

> This table is used to display recent jobs in the Horizon dashboard.
>

```diff
+Esta tabela é utilizada para apresentar os jobs recentes no painel do Horizon.
+
```

#### [`fof-horizon.admin.settings.trim_title`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.settings.trim_title%22)

> Trim Settings

```diff
+Definições de limpeza
```

#### [`fof-horizon.admin.stats.auto_refresh`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.stats.auto_refresh%22)

> Auto Refresh

```diff
+Atualização Automática
```

#### [`fof-horizon.admin.stats.data.jobs-per-minute`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.stats.data.jobs-per-minute%22)

> Jobs Per Minute

```diff
+Jobs por Minuto
```

#### [`fof-horizon.admin.stats.error.fetch_failed`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.stats.error.fetch_failed%22)

> Unable to fetch Horizon statistics. Please check your Redis configuration.

```diff
+Não foi possível obter as estatísticas do Horizon. Verifique a sua configuração do Redis.
```

#### [`fof-horizon.admin.stats.error.setup_docs`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.stats.error.setup_docs%22)

> View Redis Setup Documentation

```diff
+Ver Documentação de Configuração do Redis
```

#### [`fof-horizon.admin.stats.error.title`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.stats.error.title%22)

> Connection Error

```diff
+Erro de Ligação
```

#### [`fof-horizon.admin.stats.full_dashboard`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.stats.full_dashboard%22)

> Horizon Dashboard

```diff
+Painel do Horizon
```

#### [`fof-horizon.admin.stats.health.critical`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.stats.health.critical%22)

> Critical

```diff
+Crítica
```

#### [`fof-horizon.admin.stats.health.excellent`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.stats.health.excellent%22)

> Excellent

```diff
+Excelente
```

#### [`fof-horizon.admin.stats.health.good`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.stats.health.good%22)

> Good

```diff
+Boa
```

#### [`fof-horizon.admin.stats.health.poor`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.stats.health.poor%22)

> Poor

```diff
+Fraca
```

#### [`fof-horizon.admin.stats.refresh`](https://weblate.rob006.net/translate/flarum2/fof-horizon/pt/?q=context%3A%3D%22fof-horizon.admin.stats.refresh%22)

> Refresh

```diff
+Atualizar
```


### `fof-ignore-users` (missing)

#### [`fof-ignore-users.admin.permissions.can_not_be_ignored_label`](https://weblate.rob006.net/translate/flarum2/fof-ignore-users/pt/?q=context%3A%3D%22fof-ignore-users.admin.permissions.can_not_be_ignored_label%22)

> Can not be ignored

```diff
+Não pode ser ignorado
```

#### [`fof-ignore-users.forum.badge.discussion_label`](https://weblate.rob006.net/translate/flarum2/fof-ignore-users/pt/?q=context%3A%3D%22fof-ignore-users.forum.badge.discussion_label%22)

> Started by an ignored user

```diff
+Iniciada por um utilizador ignorado
```

#### [`fof-ignore-users.forum.badge.user_label`](https://weblate.rob006.net/translate/flarum2/fof-ignore-users/pt/?q=context%3A%3D%22fof-ignore-users.forum.badge.user_label%22)

> Ignored user

```diff
+Utilizador ignorado
```

#### [`fof-ignore-users.forum.profile_link`](https://weblate.rob006.net/translate/flarum2/fof-ignore-users/pt/?q=context%3A%3D%22fof-ignore-users.forum.profile_link%22)

> Ignored Users

```diff
+Ignorar utilizadores
```

#### [`fof-ignore-users.forum.profile_page.no_ignored`](https://weblate.rob006.net/translate/flarum2/fof-ignore-users/pt/?q=context%3A%3D%22fof-ignore-users.forum.profile_page.no_ignored%22)

> It looks like you're not ignoring anyone.

```diff
+Parece que não está a ignorar ninguém.
```

#### [`fof-ignore-users.forum.user_controls.ignore_button`](https://weblate.rob006.net/translate/flarum2/fof-ignore-users/pt/?q=context%3A%3D%22fof-ignore-users.forum.user_controls.ignore_button%22)

> Ignore

```diff
+Ignorar
```

#### [`fof-ignore-users.forum.user_controls.ignore_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-ignore-users/pt/?q=context%3A%3D%22fof-ignore-users.forum.user_controls.ignore_confirmation%22)

> Are you sure you want to ignore this user?

```diff
+Tem a certeza de que pretende ignorar este utilizador?
```

#### [`fof-ignore-users.forum.user_controls.unignore_button`](https://weblate.rob006.net/translate/flarum2/fof-ignore-users/pt/?q=context%3A%3D%22fof-ignore-users.forum.user_controls.unignore_button%22)

> Unignore

```diff
+Deixar de ignorar
```

#### [`fof-ignore-users.forum.user_controls.unignore_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-ignore-users/pt/?q=context%3A%3D%22fof-ignore-users.forum.user_controls.unignore_confirmation%22)

> Are you sure you want to unignore this user?

```diff
+Tem a certeza de que pretende deixar de ignorar este utilizador?
```


### `fof-links` (missing)

#### [`fof-links.admin.edit_link.icon_additional_text`](https://weblate.rob006.net/translate/flarum2/fof-links/pt/?q=context%3A%3D%22fof-links.admin.edit_link.icon_additional_text%22)

> If you want to use a brand icon, the prefix is &lt;code&gt;fab fa-&lt;/code&gt; instead.

```diff
+Se quiser usar um ícone de marca, o prefixo é <code>fab fa-</code>.
```

#### [`fof-links.admin.edit_link.icon_label`](https://weblate.rob006.net/translate/flarum2/fof-links/pt/?q=context%3A%3D%22fof-links.admin.edit_link.icon_label%22)

> =&gt; core.ref.icon

```diff
+=> core.ref.icon
```

#### [`fof-links.admin.edit_link.icon_text`](https://weblate.rob006.net/translate/flarum2/fof-links/pt/?q=context%3A%3D%22fof-links.admin.edit_link.icon_text%22)

> =&gt; core.ref.icon\_text

```diff
+=> core.ref.icon_text
```

#### [`fof-links.admin.edit_link.submit_button`](https://weblate.rob006.net/translate/flarum2/fof-links/pt/?q=context%3A%3D%22fof-links.admin.edit_link.submit_button%22)

> =&gt; core.ref.save\_changes

```diff
+=> core.ref.save_changes
```

#### [`fof-links.admin.edit_link.title`](https://weblate.rob006.net/translate/flarum2/fof-links/pt/?q=context%3A%3D%22fof-links.admin.edit_link.title%22)

> =&gt; fof-links.ref.create\_link

```diff
+=> fof-links.ref.create_link
```

#### [`fof-links.admin.edit_link.title_label`](https://weblate.rob006.net/translate/flarum2/fof-links/pt/?q=context%3A%3D%22fof-links.admin.edit_link.title_label%22)

> =&gt; fof-links.ref.title

```diff
+=> fof-links.ref.title
```

#### [`fof-links.admin.edit_link.title_placeholder`](https://weblate.rob006.net/translate/flarum2/fof-links/pt/?q=context%3A%3D%22fof-links.admin.edit_link.title_placeholder%22)

> =&gt; fof-links.ref.title

```diff
+=> fof-links.ref.title
```

#### [`fof-links.admin.edit_link.url_label`](https://weblate.rob006.net/translate/flarum2/fof-links/pt/?q=context%3A%3D%22fof-links.admin.edit_link.url_label%22)

> =&gt; fof-links.ref.url

```diff
+=> fof-links.ref.url
```

#### [`fof-links.admin.links.create_button`](https://weblate.rob006.net/translate/flarum2/fof-links/pt/?q=context%3A%3D%22fof-links.admin.links.create_button%22)

> =&gt; fof-links.ref.create\_link

```diff
+=> fof-links.ref.create_link
```

#### [`fof-links.admin.links.links`](https://weblate.rob006.net/translate/flarum2/fof-links/pt/?q=context%3A%3D%22fof-links.admin.links.links%22)

> =&gt; fof-links.ref.links

```diff
+=> fof-links.ref.links
```

#### [`fof-links.admin.settings.show_icons_only_on_tablet`](https://weblate.rob006.net/translate/flarum2/fof-links/pt/?q=context%3A%3D%22fof-links.admin.settings.show_icons_only_on_tablet%22)

> Show icons only on tablet screens

```diff
+Mostrar apenas ícones em ecrãs de tablet
```

#### [`fof-links.ref.create_link`](https://weblate.rob006.net/translate/flarum2/fof-links/pt/?q=context%3A%3D%22fof-links.ref.create_link%22)

> Create Link

```diff
+Criar Ligação
```

#### [`fof-links.ref.links`](https://weblate.rob006.net/translate/flarum2/fof-links/pt/?q=context%3A%3D%22fof-links.ref.links%22)

> Links

```diff
+Ligações
```

#### [`fof-links.ref.title`](https://weblate.rob006.net/translate/flarum2/fof-links/pt/?q=context%3A%3D%22fof-links.ref.title%22)

> Title

```diff
+Título
```

#### [`fof-links.ref.url`](https://weblate.rob006.net/translate/flarum2/fof-links/pt/?q=context%3A%3D%22fof-links.ref.url%22)

> URL

```diff
+URL
```


### `fof-masquerade` (missing)

#### [`flarum-audit.lib.browser.masquerade.profile_updated`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22flarum-audit.lib.browser.masquerade.profile_updated%22)

> Updated {username}'s profile fields

```diff
+Atualizou os campos de perfil de {username}
```

#### [`flarum-gdpr.lib.data.masqueradeanswers.anonymize_description`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.masqueradeanswers.anonymize_description%22)

> =&gt; flarum-gdpr.lib.data.masqueradeanswers.delete\_description

```diff
+=> flarum-gdpr.lib.data.masqueradeanswers.delete_description
```

#### [`flarum-gdpr.lib.data.masqueradeanswers.delete_description`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.masqueradeanswers.delete_description%22)

> Removes all profile field answers from the user's account

```diff
+Remove todas as respostas de campos de perfil da conta do utilizador
```

#### [`flarum-gdpr.lib.data.masqueradeanswers.export_description`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.masqueradeanswers.export_description%22)

> Exports the user's profile field answers

```diff
+Exporta as respostas dos campos de perfil do utilizador
```

#### [`fof-masquerade.admin.buttons.add-field`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.buttons.add-field%22)

> Create field

```diff
+Criar campo
```

#### [`fof-masquerade.admin.buttons.edit-field`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.buttons.edit-field%22)

> Save changes

```diff
+Guardar alterações
```

#### [`fof-masquerade.admin.fields.description`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.fields.description%22)

> Field description

```diff
+Descrição do campo
```

#### [`fof-masquerade.admin.fields.description-help`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.fields.description-help%22)

> An optional description to explain the use/need of this field.
>

```diff
+Uma descrição opcional para explicar o uso/a necessidade deste campo.
+
```

#### [`fof-masquerade.admin.fields.force-user-to-completion`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.fields.force-user-to-completion%22)

> Force user to complete profile

```diff
+Forçar o utilizador a completar o perfil
```

#### [`fof-masquerade.admin.fields.icon`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.fields.icon%22)

> Icon

```diff
+Ícone
```

#### [`fof-masquerade.admin.fields.icon-help`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.fields.icon-help%22)

> Shows an icon in front of values entered by the user. For a reference of available icons, check the &lt;a&gt;FontAwesome website&lt;/a&gt;. Use icon names with the "fa-" prefix, like "fas fa-info".
>

```diff
+Mostra um ícone antes dos valores informados pelo utilizador. Para ver os ícones disponíveis, consulte o <a>sítio do FontAwesome</a>. Use nomes de ícones com o prefixo "fa-", como "fas fa-info".
+
```

#### [`fof-masquerade.admin.fields.name`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.fields.name%22)

> Field name

```diff
+Nome do campo
```

#### [`fof-masquerade.admin.fields.name-help`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.fields.name-help%22)

> The publicly visible (non-translatable) field label.
>

```diff
+A etiqueta do campo visível publicamente (não traduzível).
+
```

#### [`fof-masquerade.admin.fields.on_bio`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.fields.on_bio%22)

> Show answer to this field in user bio

```diff
+Mostrar a resposta deste campo na bio do utilizador
```

#### [`fof-masquerade.admin.fields.option-comma-warning`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.fields.option-comma-warning%22)

> The label of an option cannot contain any comma (",").

```diff
+A etiqueta de uma opção não pode conter vírgula (",").
```

#### [`fof-masquerade.admin.fields.option-new`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.fields.option-new%22)

> New option

```diff
+Nova opção
```

#### [`fof-masquerade.admin.fields.options`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.fields.options%22)

> Options

```diff
+Opções
```

#### [`fof-masquerade.admin.fields.required`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.fields.required%22)

> Mark field obligatory

```diff
+Marcar campo como obrigatório
```

#### [`fof-masquerade.admin.fields.title`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.fields.title%22)

> Fields

```diff
+Campos
```

#### [`fof-masquerade.admin.fields.type`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.fields.type%22)

> Type

```diff
+Tipo
```

#### [`fof-masquerade.admin.fields.validation`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.fields.validation%22)

> Validation

```diff
+Validação
```

#### [`fof-masquerade.admin.fields.validation-help`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.fields.validation-help%22)

> Check the supported &lt;a&gt;Laravel validation rules&lt;/a&gt;. Eg: "string\|min:5" or "url".
>

```diff
+Consulte as <a>regras de validação do Laravel</a> suportadas. Ex.: "string|min:5" ou "endereço URL".
+
```

#### [`fof-masquerade.admin.permissions.edit-others-profile`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.permissions.edit-others-profile%22)

> Edit the profile of other users

```diff
+Editar o perfil de outros utilizadores
```

#### [`fof-masquerade.admin.permissions.have-profile`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.permissions.have-profile%22)

> Have masquerade profile

```diff
+Ter perfil masquerade
```

#### [`fof-masquerade.admin.permissions.view-profile`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.permissions.view-profile%22)

> View masquerade profile

```diff
+Ver perfil masquerade
```

#### [`fof-masquerade.admin.types.advanced`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.types.advanced%22)

> Advanced

```diff
+Avançado
```

#### [`fof-masquerade.admin.types.boolean`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.types.boolean%22)

> Checkbox

```diff
+Caixa de seleção
```

#### [`fof-masquerade.admin.types.email`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.types.email%22)

> Email

```diff
+E-mail
```

#### [`fof-masquerade.admin.types.select`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.types.select%22)

> Dropdown

```diff
+Menu suspenso
```

#### [`fof-masquerade.admin.types.url`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.admin.types.url%22)

> URL

```diff
+URL
```

#### [`fof-masquerade.forum.alerts.profile-completed`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.forum.alerts.profile-completed%22)

> Profile completed! &lt;a&gt;Proceed to homepage&lt;/a&gt;

```diff
+Perfil completo! <a>Ir para a página inicial</a>
```

#### [`fof-masquerade.forum.alerts.profile-completion-required`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.forum.alerts.profile-completion-required%22)

> Please complete the necessary profile fields below.
>

```diff
+Preencha os campos de perfil necessários abaixo.
+
```

#### [`fof-masquerade.forum.buttons.edit-profile`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.forum.buttons.edit-profile%22)

> Edit profile

```diff
+Editar perfil
```

#### [`fof-masquerade.forum.buttons.save-profile`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.forum.buttons.save-profile%22)

> Save

```diff
+Guardar
```

#### [`fof-masquerade.forum.buttons.view-profile`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.forum.buttons.view-profile%22)

> View profile

```diff
+Ver perfil
```

#### [`fof-masquerade.forum.fields.boolean.no`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.forum.fields.boolean.no%22)

> No

```diff
+Não
```

#### [`fof-masquerade.forum.fields.boolean.yes`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.forum.fields.boolean.yes%22)

> Yes

```diff
+Sim
```

#### [`fof-masquerade.forum.fields.select.none-optional`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.forum.fields.select.none-optional%22)

> No option selected (optional)

```diff
+Nenhuma opção selecionada (opcional)
```

#### [`fof-masquerade.forum.fields.select.none-required`](https://weblate.rob006.net/translate/flarum2/fof-masquerade/pt/?q=context%3A%3D%22fof-masquerade.forum.fields.select.none-required%22)

> Please select an option (required)

```diff
+Selecione uma opção (obrigatório)
```


### `fof-merge-discussions` (missing)

#### [`fof-merge-discussions.admin.permissions.merge_discussions_label`](https://weblate.rob006.net/translate/flarum2/fof-merge-discussions/pt/?q=context%3A%3D%22fof-merge-discussions.admin.permissions.merge_discussions_label%22)

> Merge discussions

```diff
+Unir discussões
```

#### [`fof-merge-discussions.admin.settings.search_result_help`](https://weblate.rob006.net/translate/flarum2/fof-merge-discussions/pt/?q=context%3A%3D%22fof-merge-discussions.admin.settings.search_result_help%22)

> How many discussions should be returned when searching within the \`Merge Discussions\` modal.

```diff
+Quantas discussões devem ser retornadas ao pesquisar no modal `Mesclar Discussões`.
```

#### [`fof-merge-discussions.admin.settings.search_result_label`](https://weblate.rob006.net/translate/flarum2/fof-merge-discussions/pt/?q=context%3A%3D%22fof-merge-discussions.admin.settings.search_result_label%22)

> Merge Discussion Search Limit

```diff
+Limite de Pesquisa ao Unir Discussões
```

#### [`fof-merge-discussions.api.error.deleting_failed`](https://weblate.rob006.net/translate/flarum2/fof-merge-discussions/pt/?q=context%3A%3D%22fof-merge-discussions.api.error.deleting_failed%22)

> Failed to delete empty discussions.

```diff
+Falha ao eliminar as discussões vazias.
```

#### [`fof-merge-discussions.api.error.merging_failed`](https://weblate.rob006.net/translate/flarum2/fof-merge-discussions/pt/?q=context%3A%3D%22fof-merge-discussions.api.error.merging_failed%22)

> Failed to merge discussions.

```diff
+Falha ao unir as discussões.
```

#### [`fof-merge-discussions.api.error.updating_failed`](https://weblate.rob006.net/translate/flarum2/fof-merge-discussions/pt/?q=context%3A%3D%22fof-merge-discussions.api.error.updating_failed%22)

> Failed to update discussion details.

```diff
+Falha ao atualizar os detalhes da discussão.
```

#### [`fof-merge-discussions.email.merged.subject`](https://weblate.rob006.net/translate/flarum2/fof-merge-discussions/pt/?q=context%3A%3D%22fof-merge-discussions.email.merged.subject%22)

> Your discussion "{merged\_discussion\_title}" was merged

```diff
+A sua discussão "{merged_discussion_title}" foi unida
```

#### [`fof-merge-discussions.forum.discussion.merge`](https://weblate.rob006.net/translate/flarum2/fof-merge-discussions/pt/?q=context%3A%3D%22fof-merge-discussions.forum.discussion.merge%22)

> =&gt; fof-merge-discussions.ref.merge

```diff
+=> fof-merge-discussions.ref.merge
```

#### [`fof-merge-discussions.forum.modal.load_preview_button`](https://weblate.rob006.net/translate/flarum2/fof-merge-discussions/pt/?q=context%3A%3D%22fof-merge-discussions.forum.modal.load_preview_button%22)

> Preview

```diff
+Ver
```

#### [`fof-merge-discussions.forum.modal.ordering_date_help`](https://weblate.rob006.net/translate/flarum2/fof-merge-discussions/pt/?q=context%3A%3D%22fof-merge-discussions.forum.modal.ordering_date_help%22)

> Posts in the resulting discussion are reordered by their individual creation date

```diff
+As publicações da discussão resultante são reordenados pela data de criação de cada um
```

#### [`fof-merge-discussions.forum.modal.ordering_date_label`](https://weblate.rob006.net/translate/flarum2/fof-merge-discussions/pt/?q=context%3A%3D%22fof-merge-discussions.forum.modal.ordering_date_label%22)

> Merge posts by creation date

```diff
+Unir publicações por data de criação
```

#### [`fof-merge-discussions.forum.modal.ordering_heading`](https://weblate.rob006.net/translate/flarum2/fof-merge-discussions/pt/?q=context%3A%3D%22fof-merge-discussions.forum.modal.ordering_heading%22)

> Merge ordering

```diff
+Ordenação da união
```

#### [`fof-merge-discussions.forum.modal.ordering_suffix_help`](https://weblate.rob006.net/translate/flarum2/fof-merge-discussions/pt/?q=context%3A%3D%22fof-merge-discussions.forum.modal.ordering_suffix_help%22)

> Posts that are merged into the surviving discussion will be appended at the end of the discussion

```diff
+As publicações unidas são adicionadas no fim da discussão mantida
```

#### [`fof-merge-discussions.forum.modal.ordering_suffix_label`](https://weblate.rob006.net/translate/flarum2/fof-merge-discussions/pt/?q=context%3A%3D%22fof-merge-discussions.forum.modal.ordering_suffix_label%22)

> Add merged posts to the end of the discussion

```diff
+Adicionar as publicações unidas no fim da discussão
```

#### [`fof-merge-discussions.forum.modal.submit_button`](https://weblate.rob006.net/translate/flarum2/fof-merge-discussions/pt/?q=context%3A%3D%22fof-merge-discussions.forum.modal.submit_button%22)

> =&gt; fof-merge-discussions.ref.merge

```diff
+=> fof-merge-discussions.ref.merge
```

#### [`fof-merge-discussions.forum.modal.title`](https://weblate.rob006.net/translate/flarum2/fof-merge-discussions/pt/?q=context%3A%3D%22fof-merge-discussions.forum.modal.title%22)

> Merge Discussions

```diff
+Unir Discussões
```

#### [`fof-merge-discussions.forum.modal.type_from_label`](https://weblate.rob006.net/translate/flarum2/fof-merge-discussions/pt/?q=context%3A%3D%22fof-merge-discussions.forum.modal.type_from_label%22)

> Merge this discussion into another

```diff
+Unir esta discussão em outra
```

#### [`fof-merge-discussions.forum.modal.type_heading`](https://weblate.rob006.net/translate/flarum2/fof-merge-discussions/pt/?q=context%3A%3D%22fof-merge-discussions.forum.modal.type_heading%22)

> Merge type

```diff
+Tipo de união
```

#### [`fof-merge-discussions.forum.modal.type_target_label`](https://weblate.rob006.net/translate/flarum2/fof-merge-discussions/pt/?q=context%3A%3D%22fof-merge-discussions.forum.modal.type_target_label%22)

> Merge into me

```diff
+Unir nesta discussão
```

#### [`fof-merge-discussions.forum.notification.preferences.discussion_merged`](https://weblate.rob006.net/translate/flarum2/fof-merge-discussions/pt/?q=context%3A%3D%22fof-merge-discussions.forum.notification.preferences.discussion_merged%22)

> Someone merges one of my discussions with another

```diff
+Alguém junta uma das minhas discussões a outra
```

#### [`fof-merge-discussions.ref.merge`](https://weblate.rob006.net/translate/flarum2/fof-merge-discussions/pt/?q=context%3A%3D%22fof-merge-discussions.ref.merge%22)

> Merge

```diff
+Unir
```


### `fof-moderator-notes` (missing)

#### [`fof-moderator-notes.forum.moderatorNotes.filter_by_me`](https://weblate.rob006.net/translate/flarum2/fof-moderator-notes/pt/?q=context%3A%3D%22fof-moderator-notes.forum.moderatorNotes.filter_by_me%22)

> Only notes I created

```diff
+Apenas notas que criei
```


### `fof-moderator-warnings` (missing)

#### [`fof-moderator-warnings.forum.warning_list_item.linked_post`](https://weblate.rob006.net/translate/flarum2/fof-moderator-warnings/pt/?q=context%3A%3D%22fof-moderator-warnings.forum.warning_list_item.linked_post%22)

> Linked Post

```diff
+Publicação Associado
```

#### [`fof-moderator-warnings.forum.warning_modal.private_comment_heading`](https://weblate.rob006.net/translate/flarum2/fof-moderator-warnings/pt/?q=context%3A%3D%22fof-moderator-warnings.forum.warning_modal.private_comment_heading%22)

> Why is &lt;strong&gt;{username}&lt;/strong&gt; receiving these warnings? These comments will ONLY be visible to other moderators.

```diff
+Porque é que <strong>{username}</strong> está a receber estas advertências? Estes comentários ficarão visíveis APENAS para outros moderadores.
```

#### [`fof-moderator-warnings.forum.warning_modal.strikes_heading`](https://weblate.rob006.net/translate/flarum2/fof-moderator-warnings/pt/?q=context%3A%3D%22fof-moderator-warnings.forum.warning_modal.strikes_heading%22)

> How many strikes should be applied?

```diff
+Quantos advertências devem ser aplicados?
```

#### [`fof-moderator-warnings.forum.warning_modal.submit_button`](https://weblate.rob006.net/translate/flarum2/fof-moderator-warnings/pt/?q=context%3A%3D%22fof-moderator-warnings.forum.warning_modal.submit_button%22)

> Save warning

```diff
+Guardar advertência
```


### `fof-move-posts` (missing)

#### [`fof-move-posts.admin.permissions.move_posts`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.admin.permissions.move_posts%22)

> =&gt; fof-move-posts.ref.move\_posts

```diff
+=> fof-move-posts.ref.move_posts
```

#### [`fof-move-posts.admin.settings.group_sequential_posts`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.admin.settings.group_sequential_posts%22)

> Group sequential post moved event posts into one.

```diff
+Agrupar publicações consecutivas que registam a movimentação numa só.
```

#### [`fof-move-posts.admin.settings.moved_first_post_content`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.admin.settings.moved_first_post_content%22)

> Moved Discussion (First Post) Content

```diff
+Movido conteúdo da discussão (primeira publicação)
```

#### [`fof-move-posts.admin.settings.moved_first_post_content_help`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.admin.settings.moved_first_post_content_help%22)

> When you have a discussion with only one single post, moving that post will result in the initial discussion's first post to be edited to point to the new discussion. You can edit the contents of that post here.
>

```diff
+Quando uma discussão tem uma única publicação, movê-la faz com que a publicação inicial da discussão original seja alterada para apontar para a nova discussão. Pode editar aqui o conteúdo dessa publicação.
+
```

#### [`fof-move-posts.forum.alerts.posts_moved_to`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.forum.alerts.posts_moved_to%22)

> {count, plural, one {Post moved to {target\_discussion}.} other {Moved {count} posts to {target\_discussion}.}}

```diff
+{count, plural, one {Publicação movida para {target_discussion}.} other {Foram movidas # publicações para {target_discussion}.}}
```

#### [`fof-move-posts.forum.badge.first_moved_tooltip`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.forum.badge.first_moved_tooltip%22)

> Moved

```diff
+Movida
```

#### [`fof-move-posts.forum.discussion.move_posts`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.forum.discussion.move_posts%22)

> =&gt; fof-move-posts.ref.move\_posts

```diff
+=> fof-move-posts.ref.move_posts
```

#### [`fof-move-posts.forum.error.move_old_post_to_newer_discussion`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.forum.error.move_old_post_to_newer_discussion%22)

> =&gt; fof-move-posts.ref.status.old\_to\_new\_move

```diff
+=> fof-move-posts.ref.status.old_to_new_move
```

#### [`fof-move-posts.forum.error.move_posts_to_same_discussion`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.forum.error.move_posts_to_same_discussion%22)

> You cannot move posts to the same discussion.

```diff
+Não pode mover publicações para a mesma discussão.
```

#### [`fof-move-posts.forum.modal.check`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.forum.modal.check%22)

> Check Operation Type

```diff
+Verificar Tipo de Operação
```

#### [`fof-move-posts.forum.modal.confirm_move_all_to_new_discussion`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.forum.modal.confirm_move_all_to_new_discussion%22)

> You are about to move all posts from this discussion into a new one. In most cases, it makes more sense to edit the existing discussion instead, for example by changing its title, tags, or other attributes. Do you want to continue?

```diff
+Está prestes a mover todas as publicações desta discussão para uma nova. Na maioria dos casos, é preferível editar a discussão existente e alterar o título, as etiquetas ou outros atributos. Pretende continuar?
```

#### [`fof-move-posts.forum.modal.destination`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.forum.modal.destination%22)

> Destination Discussion

```diff
+Discussão de Destino
```

#### [`fof-move-posts.forum.modal.discussion_help`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.forum.modal.discussion_help%22)

> The tags of the source discussion will be used, and can be changed after creation.

```diff
+As etiquetas da discussão de origem serão usadas e podem ser alteradas após a criação.
```

#### [`fof-move-posts.forum.modal.discussion_name`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.forum.modal.discussion_name%22)

> =&gt; core.forum.composer\_discussion.title\_placeholder

```diff
+=> core.forum.composer_discussion.title_placeholder
```

#### [`fof-move-posts.forum.modal.new_discussion`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.forum.modal.new_discussion%22)

> New Discussion

```diff
+Nova Discussão
```

#### [`fof-move-posts.forum.modal.selected_posts`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.forum.modal.selected_posts%22)

> {count, plural, one {One Post Selected} other {{count} Posts Selected}}

```diff
+{count, plural, one {# publicação selecionada} other {# publicações selecionadas}}
```

#### [`fof-move-posts.forum.modal.status.complex_move`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.forum.modal.status.complex_move%22)

> Will be a complex move, posts will be pushed between posts, leading to old URL references of the target discussion's posts to change as well.

```diff
+Esta movimentação é complexa: as publicações serão inseridas entre outras publicações. As referências a endereços URL antigos das publicações na discussão de destino também mudarão.
```

#### [`fof-move-posts.forum.modal.status.old_to_new_move`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.forum.modal.status.old_to_new_move%22)

> =&gt; fof-move-posts.ref.status.old\_to\_new\_move

```diff
+=> fof-move-posts.ref.status.old_to_new_move
```

#### [`fof-move-posts.forum.modal.status.simple_move`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.forum.modal.status.simple_move%22)

> Will be a simple move, posts will all be added at the end of the discussion.

```diff
+Esta movimentação é simples: todas as publicações serão adicionadas no fim da discussão.
```

#### [`fof-move-posts.forum.modal.submit`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.forum.modal.submit%22)

> Proceed

```diff
+Prosseguir
```

#### [`fof-move-posts.forum.modal.title`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.forum.modal.title%22)

> =&gt; fof-move-posts.ref.move\_posts

```diff
+=> fof-move-posts.ref.move_posts
```

#### [`fof-move-posts.forum.notifications.post_moved_text`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.forum.notifications.post_moved_text%22)

> One or more of your posts were moved to {targetDiscussionTitle}.

```diff
+Uma ou mais das suas publicações foram movidas para {targetDiscussionTitle}.
```

#### [`fof-move-posts.forum.post.move`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.forum.post.move%22)

> Select to move

```diff
+Selecionar para mover
```

#### [`fof-move-posts.forum.post.moving`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.forum.post.moving%22)

> Moving Post

```diff
+A mover publicação
```

#### [`fof-move-posts.forum.post.unmove`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.forum.post.unmove%22)

> Unselect to move

```diff
+Desmarcar para mover
```

#### [`fof-move-posts.forum.post_stream.post_moved`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.forum.post_stream.post_moved%22)

> {count, plural, one {{username} moved a post to {target\_discussion}.} other {{username} moved {count} posts to {target\_discussion}.}}

```diff
+{count, plural, one {{username} moveu uma publicação para {target_discussion}.} other {{username} moveu # publicações para {target_discussion}.}}
```

#### [`fof-move-posts.lib.discussion.first_post.default_content`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.lib.discussion.first_post.default_content%22)

> \*This post has been moved to \*\*\[%DISCUSSION\_NAME%\](%POST\_LINK%)\*\*.\*
>

```diff
+*Esta publicação foi movido para **[%DISCUSSION_NAME%](%POST_LINK%)**.*
+
```

#### [`fof-move-posts.ref.move_posts`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.ref.move_posts%22)

> Move Posts

```diff
+Mover Publicações
```

#### [`fof-move-posts.ref.status.old_to_new_move`](https://weblate.rob006.net/translate/flarum2/fof-move-posts/pt/?q=context%3A%3D%22fof-move-posts.ref.status.old_to_new_move%22)

> Cannot move an old post to a newer discussion.

```diff
+Não é possível mover uma publicação antiga para uma discussão mais recente.
```


### `fof-oauth` (missing)

#### [`fof-oauth.admin.permissions.moderate_user_providers`](https://weblate.rob006.net/translate/flarum2/fof-oauth/pt/?q=context%3A%3D%22fof-oauth.admin.permissions.moderate_user_providers%22)

> Moderate user's linked accounts

```diff
+Moderar as contas associadas dos utilizadores
```

#### [`fof-oauth.admin.settings.advanced.heading`](https://weblate.rob006.net/translate/flarum2/fof-oauth/pt/?q=context%3A%3D%22fof-oauth.admin.settings.advanced.heading%22)

> Advanced

```diff
+Avançado
```

#### [`fof-oauth.admin.settings.advanced.log-oauth-errors-help`](https://weblate.rob006.net/translate/flarum2/fof-oauth/pt/?q=context%3A%3D%22fof-oauth.admin.settings.advanced.log-oauth-errors-help%22)

> If enabled, OAuth errors will be logged to the Flarum log. This may help with debugging OAuth issues, but may also contain sensitive information.

```diff
+Se ativado, os erros de OAuth serão escritos no registo do Flarum. Isto pode ajudar a depurar problemas de OAuth, mas também pode conter informações sensíveis.
```

#### [`fof-oauth.admin.settings.advanced.log-oauth-errors-label`](https://weblate.rob006.net/translate/flarum2/fof-oauth/pt/?q=context%3A%3D%22fof-oauth.admin.settings.advanced.log-oauth-errors-label%22)

> Log OAuth errors

```diff
+Registar erros de OAuth
```

#### [`fof-oauth.admin.settings.disable_avatars_label`](https://weblate.rob006.net/translate/flarum2/fof-oauth/pt/?q=context%3A%3D%22fof-oauth.admin.settings.disable_avatars_label%22)

> Disable avatars from provider

```diff
+Desativar avatares do fornecedor
```

#### [`fof-oauth.admin.settings.providers.google.hosted_domain_label`](https://weblate.rob006.net/translate/flarum2/fof-oauth/pt/?q=context%3A%3D%22fof-oauth.admin.settings.providers.google.hosted_domain_label%22)

> Hosted Domain (G suite/Google Apps for Business, optional)

```diff
+Domínio Hospedado (G suite/Google Apps for Business, opcional)
```

#### [`fof-oauth.admin.settings.providers.group_help`](https://weblate.rob006.net/translate/flarum2/fof-oauth/pt/?q=context%3A%3D%22fof-oauth.admin.settings.providers.group_help%22)

> Select a group to automatically assign to users who register using this provider.

```diff
+Selecione um grupo para atribuir automaticamente aos utilizadores que se registarem utilizando este fornecedor.
```

#### [`fof-oauth.admin.settings.providers.group_label`](https://weblate.rob006.net/translate/flarum2/fof-oauth/pt/?q=context%3A%3D%22fof-oauth.admin.settings.providers.group_label%22)

> Assign Group

```diff
+Atribuir Grupo
```

#### [`fof-oauth.admin.settings.providers.no_group_label`](https://weblate.rob006.net/translate/flarum2/fof-oauth/pt/?q=context%3A%3D%22fof-oauth.admin.settings.providers.no_group_label%22)

> No group assignment

```diff
+Sem atribuição de grupo
```

#### [`fof-oauth.admin.settings.update_email_from_provider_help`](https://weblate.rob006.net/translate/flarum2/fof-oauth/pt/?q=context%3A%3D%22fof-oauth.admin.settings.update_email_from_provider_help%22)

> If enabled, logging in with an OAuth provider whose verified email differs from the user's forum email sends a confirmation link to the new address, and a notice to the current one. The email changes once the link is followed. Providers that cannot confirm the address is verified, including third-party providers that have not been updated to support it, will not change the email address.

```diff
+Quando esta opção está ativa, se iniciar sessão com um fornecedor OAuth cujo e-mail verificado difira do e-mail da conta no fórum, é enviada uma ligação de confirmação para o novo endereço e um aviso para o endereço atual. O endereço é alterado após a confirmação. Os fornecedores que não conseguem verificar o endereço, incluindo os que ainda não suportam esta funcionalidade, não alteram o e-mail.
```

#### [`fof-oauth.admin.settings.update_email_from_provider_label`](https://weblate.rob006.net/translate/flarum2/fof-oauth/pt/?q=context%3A%3D%22fof-oauth.admin.settings.update_email_from_provider_label%22)

> Update email address from provider

```diff
+Atualizar o endereço de e-mail pelo fornecedor
```

#### [`fof-oauth.email.provider_email_change_notice.subject`](https://weblate.rob006.net/translate/flarum2/fof-oauth/pt/?q=context%3A%3D%22fof-oauth.email.provider_email_change_notice.subject%22)

> Email Address Change Requested

```diff
+Alteração de Endereço de E-mail Pedida
```

#### [`fof-oauth.forum.log_in.unverified_email_in_use`](https://weblate.rob006.net/translate/flarum2/fof-oauth/pt/?q=context%3A%3D%22fof-oauth.forum.log_in.unverified_email_in_use%22)

> {provider} hasn't confirmed this email address, so we can't use it to sign you in. If you already have an account, log in below, then link {provider} from your account settings.

```diff
+{provider} não confirmou este endereço de e-mail, pelo que não o podemos usar para iniciar sessão. Se já tem uma conta, inicie sessão abaixo e associe {provider} nas definições da conta.
```

#### [`fof-oauth.forum.user.settings.linked-account.identification-label`](https://weblate.rob006.net/translate/flarum2/fof-oauth/pt/?q=context%3A%3D%22fof-oauth.forum.user.settings.linked-account.identification-label%22)

> {provider} ID

```diff
+ID {provider}
```


### `fof-pages` (missing)

#### [`fof-pages.admin.badges.hidden`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.badges.hidden%22)

> Draft

```diff
+Rascunho
```

#### [`fof-pages.admin.badges.restricted`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.badges.restricted%22)

> Restricted

```diff
+Restrita
```

#### [`fof-pages.admin.edit_page.content_label`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.edit_page.content_label%22)

> =&gt; fof-pages.ref.content

```diff
+=> fof-pages.ref.content
```

#### [`fof-pages.admin.edit_page.content_placeholder`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.edit_page.content_placeholder%22)

> =&gt; fof-pages.ref.content

```diff
+=> fof-pages.ref.content
```

#### [`fof-pages.admin.edit_page.delete_page_button`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.edit_page.delete_page_button%22)

> Delete page

```diff
+Eliminar página
```

#### [`fof-pages.admin.edit_page.delete_page_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.edit_page.delete_page_confirmation%22)

> Are you sure you want to delete this page?

```diff
+Tem a certeza de que pretende eliminar esta página?
```

#### [`fof-pages.admin.edit_page.hidden_label`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.edit_page.hidden_label%22)

> Save as draft

```diff
+Guardar como rascunho
```

#### [`fof-pages.admin.edit_page.html_label`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.edit_page.html_label%22)

> Enable HTML

```diff
+Ativar HTML
```

#### [`fof-pages.admin.edit_page.restricted_label`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.edit_page.restricted_label%22)

> Restrict access (configure who can access in the Permissions tab)

```diff
+Restringir o acesso (defina quem tem acesso no separador Permissões)
```

#### [`fof-pages.admin.edit_page.set_as_home_page_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.edit_page.set_as_home_page_confirmation%22)

> Are you sure you want to set this page as your home page?

```diff
+Tem a certeza de que pretende definir esta página como página inicial?
```

#### [`fof-pages.admin.edit_page.set_as_home_page_done`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.edit_page.set_as_home_page_done%22)

> Home page updated

```diff
+Página inicial atualizada
```

#### [`fof-pages.admin.edit_page.slug_label`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.edit_page.slug_label%22)

> =&gt; fof-pages.ref.slug

```diff
+=> fof-pages.ref.slug
```

#### [`fof-pages.admin.edit_page.slug_placeholder`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.edit_page.slug_placeholder%22)

> =&gt; fof-pages.ref.slug

```diff
+=> fof-pages.ref.slug
```

#### [`fof-pages.admin.edit_page.submit_button`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.edit_page.submit_button%22)

> =&gt; core.ref.save\_changes

```diff
+=> core.ref.save_changes
```

#### [`fof-pages.admin.edit_page.title`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.edit_page.title%22)

> =&gt; fof-pages.ref.create\_page

```diff
+=> fof-pages.ref.create_page
```

#### [`fof-pages.admin.edit_page.title_label`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.edit_page.title_label%22)

> =&gt; fof-pages.ref.title

```diff
+=> fof-pages.ref.title
```

#### [`fof-pages.admin.edit_page.title_placeholder`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.edit_page.title_placeholder%22)

> =&gt; fof-pages.ref.title

```diff
+=> fof-pages.ref.title
```

#### [`fof-pages.admin.edit_page.url_label`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.edit_page.url_label%22)

> =&gt; fof-pages.ref.url

```diff
+=> fof-pages.ref.url
```

#### [`fof-pages.admin.edit_page.url_placeholder`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.edit_page.url_placeholder%22)

> =&gt; fof-pages.ref.url

```diff
+=> fof-pages.ref.url
```

#### [`fof-pages.admin.pages.create_button`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.pages.create_button%22)

> =&gt; fof-pages.ref.create\_page

```diff
+=> fof-pages.ref.create_page
```

#### [`fof-pages.admin.pages_list.empty_text`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.pages_list.empty_text%22)

> It looks like there are no pages here.

```diff
+Parece que não há páginas aqui.
```

#### [`fof-pages.admin.pages_list.title`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.pages_list.title%22)

> =&gt; fof-pages.ref.title

```diff
+=> fof-pages.ref.title
```

#### [`fof-pages.admin.permissions.restricted`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.admin.permissions.restricted%22)

> View restricted pages

```diff
+Ver páginas restritas
```

#### [`fof-pages.ref.content`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.ref.content%22)

> Content

```diff
+Conteúdo
```

#### [`fof-pages.ref.create_page`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.ref.create_page%22)

> Create page

```diff
+Criar página
```

#### [`fof-pages.ref.pages`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.ref.pages%22)

> Pages

```diff
+Páginas
```

#### [`fof-pages.ref.slug`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.ref.slug%22)

> Slug

```diff
+Slug
```

#### [`fof-pages.ref.title`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.ref.title%22)

> Title

```diff
+Título
```

#### [`fof-pages.ref.url`](https://weblate.rob006.net/translate/flarum2/fof-pages/pt/?q=context%3A%3D%22fof-pages.ref.url%22)

> URL

```diff
+URL
```


### `fof-polls` (missing)

#### [`fof-polls.forum.compose.draft_saved`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.compose.draft_saved%22)

> Draft saved

```diff
+Rascunho guardado
```

#### [`fof-polls.forum.compose.publish`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.compose.publish%22)

> Publish

```diff
+Publicar
```

#### [`fof-polls.forum.compose.save_as_draft`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.compose.save_as_draft%22)

> Save as draft

```diff
+Guardar como rascunho
```

#### [`fof-polls.forum.compose.schedule`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.compose.schedule%22)

> Schedule

```diff
+Agendar
```

#### [`fof-polls.forum.compose.schedule_datetime_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.compose.schedule_datetime_label%22)

> Publish at

```diff
+Publicar em
```

#### [`fof-polls.forum.compose.schedule_publication`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.compose.schedule_publication%22)

> Schedule publication

```diff
+Agendar publicação
```

#### [`fof-polls.forum.compose.schedule_publication_edit`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.compose.schedule_publication_edit%22)

> Edit scheduled publication

```diff
+Editar publicação agendada
```

#### [`fof-polls.forum.compose.schedule_submit`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.compose.schedule_submit%22)

> Schedule

```diff
+Agendar
```

#### [`fof-polls.forum.compose.submit`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.compose.submit%22)

> Submit

```diff
+Enviar
```

#### [`fof-polls.forum.compose.update_draft`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.compose.update_draft%22)

> Update draft

```diff
+Atualizar rascunho
```

#### [`fof-polls.forum.modal.empty_answers`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.modal.empty_answers%22)

> {count, plural, one {# answer is empty — please fill it in or remove it.} other {# answers are empty — please fill them in or remove them.}}

```diff
+{count, plural, one {# resposta está vazia — preencha-a ou remova-a.} other {# respostas estão vazias — preencha-as ou remova-as.}}
```

#### [`fof-polls.forum.poll.draft_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.poll.draft_label%22)

> Draft

```diff
+Rascunho
```

#### [`fof-polls.forum.poll.scheduled_error_tooltip`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.poll.scheduled_error_tooltip%22)

> This scheduled publication failed. Open the poll to see why.

```diff
+Esta publicação agendada falhou. Abra a sondagem para ver o motivo.
```

#### [`fof-polls.forum.poll.scheduled_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.poll.scheduled_label%22)

> Scheduled for {date}

```diff
+Agendada para {date}
```

#### [`fof-polls.forum.poll_controls.cancel_schedule_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.poll_controls.cancel_schedule_label%22)

> Cancel scheduled publication

```diff
+Cancelar publicação agendada
```

#### [`fof-polls.forum.poll_controls.cancel_schedule_success`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.poll_controls.cancel_schedule_success%22)

> Scheduled publication cancelled.

```diff
+Publicação agendada cancelada.
```

#### [`fof-polls.forum.poll_controls.edit_schedule_publish_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.poll_controls.edit_schedule_publish_label%22)

> Edit scheduled publication

```diff
+Editar publicação agendada
```

#### [`fof-polls.forum.poll_controls.publish_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.poll_controls.publish_label%22)

> Publish now

```diff
+Publicar agora
```

#### [`fof-polls.forum.poll_controls.publish_success`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.poll_controls.publish_success%22)

> Poll published.

```diff
+Sondagem publicada.
```

#### [`fof-polls.forum.poll_controls.schedule_publish_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.poll_controls.schedule_publish_label%22)

> Schedule publication

```diff
+Agendar publicação
```

#### [`fof-polls.forum.poll_controls.unpublish_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.poll_controls.unpublish_confirmation%22)

> Move this poll back to draft? It will disappear from the showcase.

```diff
+Voltar esta sondagem para rascunho? Ela sairá da vitrine.
```

#### [`fof-polls.forum.poll_controls.unpublish_error_has_votes`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.poll_controls.unpublish_error_has_votes%22)

> Cannot unpublish — the poll already has votes. Delete it instead.

```diff
+Já não é possível retirar esta sondagem de publicação porque tem votos. Elimine-a.
```

#### [`fof-polls.forum.poll_controls.unpublish_label`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.poll_controls.unpublish_label%22)

> Move back to draft

```diff
+Voltar para rascunho
```

#### [`fof-polls.forum.poll_controls.unpublish_success`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.poll_controls.unpublish_success%22)

> Poll moved to draft.

```diff
+Sondagem movida para rascunho.
```

#### [`fof-polls.forum.polls_list.sort_dropdown.least_voted`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.polls_list.sort_dropdown.least_voted%22)

> Least Voted

```diff
+Menos Votadas
```

#### [`fof-polls.forum.polls_list.sort_dropdown.most_voted`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.polls_list.sort_dropdown.most_voted%22)

> Most Voted

```diff
+Mais Votadas
```

#### [`fof-polls.forum.polls_list.sort_dropdown.newest`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.polls_list.sort_dropdown.newest%22)

> Newest

```diff
+Mais novas
```

#### [`fof-polls.forum.polls_list.sort_dropdown.oldest`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.polls_list.sort_dropdown.oldest%22)

> Oldest

```diff
+Mais antigas
```

#### [`fof-polls.forum.polls_list.sort_dropdown.sort_dropdown.default`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.polls_list.sort_dropdown.sort_dropdown.default%22)

> =&gt; fof-polls.forum.polls\_list.sort\_dropdown.newest

```diff
+=> fof-polls.forum.polls_list.sort_dropdown.newest
```

#### [`fof-polls.forum.polls_list.status_filter.all`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.polls_list.status_filter.all%22)

> All

```diff
+Todas
```

#### [`fof-polls.forum.polls_list.status_filter.draft`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.polls_list.status_filter.draft%22)

> Drafts

```diff
+Rascunhos
```

#### [`fof-polls.forum.polls_list.status_filter.published`](https://weblate.rob006.net/translate/flarum2/fof-polls/pt/?q=context%3A%3D%22fof-polls.forum.polls_list.status_filter.published%22)

> Published

```diff
+Publicadas
```


### `fof-profile-image-crop` (missing)

#### [`fof-profile-image-crop.forum.modal.error.get_image_data`](https://weblate.rob006.net/translate/flarum2/fof-profile-image-crop/pt/?q=context%3A%3D%22fof-profile-image-crop.forum.modal.error.get_image_data%22)

> Failed to crop. Make sure your browser's fingerprinting protection is disabled.

```diff
+Falha ao recortar. Verifique se a proteção contra fingerprinting do browser está desativada.
```

#### [`fof-profile-image-crop.forum.modal.submit_button`](https://weblate.rob006.net/translate/flarum2/fof-profile-image-crop/pt/?q=context%3A%3D%22fof-profile-image-crop.forum.modal.submit_button%22)

> Upload

```diff
+Enviar
```

#### [`fof-profile-image-crop.forum.modal.submit_crop_button`](https://weblate.rob006.net/translate/flarum2/fof-profile-image-crop/pt/?q=context%3A%3D%22fof-profile-image-crop.forum.modal.submit_crop_button%22)

> Crop &amp; Upload

```diff
+Recortar e Enviar
```


### `fof-pwa` (missing)

#### [`flarum-gdpr.lib.data.pushsubscriptions.delete_description`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.pushsubscriptions.delete_description%22)

> Deletes all push notification subscriptions and device tokens associated with the user.

```diff
+Elimina todas as subscrições de notificações push e identificadores de dispositivos associados ao utilizador.
```

#### [`flarum-gdpr.lib.data.pushsubscriptions.export_description`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.pushsubscriptions.export_description%22)

> Exports all push notification subscriptions and device tokens associated with the user.

```diff
+Exporta todas as subscrições de notificações push e identificadores de dispositivos associados ao utilizador.
```

#### [`fof-pwa.admin.nav.pwa_button`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.nav.pwa_button%22)

> Progressive Web App

```diff
+Progressive Web App
```

#### [`fof-pwa.admin.pwa.about.description_label`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.about.description_label%22)

> Description

```diff
+Descrição
```

#### [`fof-pwa.admin.pwa.about.description_text`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.about.description_text%22)

> You can set the description on the 'Basics' page in your admin dashboard.

```diff
+Pode definir a descrição na página 'Básico' no painel de administração.
```

#### [`fof-pwa.admin.pwa.about.heading`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.about.heading%22)

> About

```diff
+Sobre
```

#### [`fof-pwa.admin.pwa.about.long_name_label`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.about.long_name_label%22)

> Long name

```diff
+Nome longo
```

#### [`fof-pwa.admin.pwa.about.long_name_text`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.about.long_name_text%22)

> The name of the web application displayed to the user.

```diff
+O nome da aplicação web apresentado ao utilizador.
```

#### [`fof-pwa.admin.pwa.about.short_name_label`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.about.short_name_label%22)

> Short name

```diff
+Nome curto
```

#### [`fof-pwa.admin.pwa.colors.background_color_label`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.colors.background_color_label%22)

> Background color

```diff
+Cor de fundo
```

#### [`fof-pwa.admin.pwa.colors.heading`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.colors.heading%22)

> Colors

```diff
+Cores
```

#### [`fof-pwa.admin.pwa.colors.theme_color_label`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.colors.theme_color_label%22)

> Theme color

```diff
+Cor do tema
```

#### [`fof-pwa.admin.pwa.firebase_config.heading`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.firebase_config.heading%22)

> Firebase

```diff
+Firebase
```

#### [`fof-pwa.admin.pwa.firebase_config.upload_file`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.firebase_config.upload_file%22)

> Upload file

```diff
+Carregar ficheiro
```

#### [`fof-pwa.admin.pwa.heading`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.heading%22)

> Progressive Web App Configuration

```diff
+Configuração de Progressive Web App
```

#### [`fof-pwa.admin.pwa.logo_heading`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.logo_heading%22)

> Logos and Icons

```diff
+Logótipos e Ícones
```

#### [`fof-pwa.admin.pwa.maintenance.debug_text`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.maintenance.debug_text%22)

> This will log info about notifications to \`storage/logs\`. It should generally be disabled to avoid filling up logs unnecessarily.

```diff
+Isto registará informações sobre as notificações em `storage/logs`. Geralmente deve permanecer desativado para evitar preencher os ficheiros de registo desnecessariamente.
```

#### [`fof-pwa.admin.pwa.maintenance.heading`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.maintenance.heading%22)

> Maintenance

```diff
+Manutenção
```

#### [`fof-pwa.admin.pwa.maintenance.reset_vapid_confirm`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.maintenance.reset_vapid_confirm%22)

> Resetting VAPID keys will remove any subscriptions using the existing keys, so users won't receive any notifications until the next time they visit your site. This should only be done when setting up push notifications for the first time, or if push notifications aren't working at all and there's a warning about missing VAPID keys above.

```diff
+Redefinir as chaves VAPID removerá todas as subscrições associadas às chaves existentes, pelo que os utilizadores não receberão notificações até visitarem novamente o site. Isto só deve ser feito ao configurar as notificações push pela primeira vez ou se as notificações push não estiverem a funcionar e houver um aviso acima sobre chaves VAPID em falta.
```

#### [`fof-pwa.admin.pwa.maintenance.reset_vapid_success`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.maintenance.reset_vapid_success%22)

> Successfully reset VAPID keys. {count} subscriptions were reset. Reload the page to see an updated status check report.

```diff
+Chaves VAPID redefinidas com sucesso. Foram repostas {count} subscrições. Recarregue a página para ver o relatório de estado atualizado.
```

#### [`fof-pwa.admin.pwa.other.heading`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.other.heading%22)

> Other

```diff
+Outras opções
```

#### [`fof-pwa.admin.pwa.other.share_buttons_label`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.other.share_buttons_label%22)

> Enable share buttons

```diff
+Ativar botões de partilha
```

#### [`fof-pwa.admin.pwa.other.share_buttons_text`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.other.share_buttons_text%22)

> If enabled, a "Share" button will be added to discussions, posts, and users.

```diff
+Se ativado, será adicionado um botão "Partilhar" a discussões, publicações e utilizadores.
```

#### [`fof-pwa.admin.pwa.refreshed_message`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.refreshed_message%22)

> PWA config refreshed successfully.

```diff
+A configuração da PWA foi atualizada com sucesso.
```

#### [`fof-pwa.admin.pwa.status_check_heading`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.status_check_heading%22)

> Status Check

```diff
+Verificação de Estado
```

#### [`fof-pwa.admin.pwa.submit_button`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.pwa.submit_button%22)

> Save Settings

```diff
+Guardar Definições
```

#### [`fof-pwa.admin.status.no_logo`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.status.no_logo%22)

> You must upload at least one logo, with a size of at least 144x144px, for the PWA to be installable.

```diff
+Tem de carregar pelo menos um logótipo com um tamanho mínimo de 144x144px para que a PWA possa ser instalada.
```

#### [`fof-pwa.admin.status.no_name`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.admin.status.no_name%22)

> You must provide a full name for your app to work.

```diff
+Tem de fornecer um nome completo para que a sua aplicação funcione.
```

#### [`fof-pwa.forum.discussion_controls.share_button`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.forum.discussion_controls.share_button%22)

> Share

```diff
+Partilhar
```

#### [`fof-pwa.forum.post_controls.share_button`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.forum.post_controls.share_button%22)

> Share

```diff
+Partilhar
```

#### [`fof-pwa.forum.settings.push_header`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.forum.settings.push_header%22)

> Push

```diff
+Notificações Push
```

#### [`fof-pwa.forum.settings.pwa_notifications.access_default`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.forum.settings.pwa_notifications.access_default%22)

> Due to browser restrictions, you must opt in to receive push notifications on this device.

```diff
+Devido a restrições do navegador, deve autorizar expressamente para receber notificações push neste dispositivo.
```

#### [`fof-pwa.forum.settings.pwa_notifications.access_default_button`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.forum.settings.pwa_notifications.access_default_button%22)

> Opt In

```diff
+Autorizar
```

#### [`fof-pwa.forum.settings.pwa_notifications.access_denied`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.forum.settings.pwa_notifications.access_denied%22)

> You must adjust your browser settings to receive push notifications on this device.

```diff
+Tem de ajustar as definições do seu navegador para poder receber notificações push neste dispositivo.
```

#### [`fof-pwa.forum.settings.pwa_notifications.access_denied_button`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.forum.settings.pwa_notifications.access_denied_button%22)

> Learn How

```diff
+Saiba Como
```

#### [`fof-pwa.forum.settings.pwa_notifications.no_browser_support`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.forum.settings.pwa_notifications.no_browser_support%22)

> This browser does not support push notifications for progressive web apps.

```diff
+Este navegador não suporta notificações push para aplicações web progressivas (PWA).
```

#### [`fof-pwa.forum.settings.pwa_notifications.no_browser_support_button`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.forum.settings.pwa_notifications.no_browser_support_button%22)

> Learn More

```diff
+Saber Mais
```

#### [`fof-pwa.forum.user_controls.share_button`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.forum.user_controls.share_button%22)

> Share

```diff
+Partilhar
```

#### [`fof-pwa.views.offline.header`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.views.offline.header%22)

> Network connection error

```diff
+Erro de ligação à rede
```

#### [`fof-pwa.views.offline.text`](https://weblate.rob006.net/translate/flarum2/fof-pwa/pt/?q=context%3A%3D%22fof-pwa.views.offline.text%22)

> This app requires a network connection; it cannot be used offline. Please check your connection.

```diff
+Esta aplicação necessita de ligação à internet; não pode ser utilizada offline. Por favor, verifique a sua ligação.
```


### `fof-seo` (missing)

#### [`fof-seo.admin.common.close`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.common.close%22)

> Close

```diff
+Fechar
```

#### [`fof-seo.admin.common.learn_more`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.common.learn_more%22)

> Learn more

```diff
+Saiba mais
```

#### [`fof-seo.admin.common.save_changes`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.common.save_changes%22)

> Save changes

```diff
+Guardar alterações
```

#### [`fof-seo.admin.dashboard.widget.cta`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.dashboard.widget.cta%22)

> Do the health-check!

```diff
+Faça a verificação de saúde!
```

#### [`fof-seo.admin.dashboard.widget.review_prompt`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.dashboard.widget.review_prompt%22)

> It's time to review your SEO settings!

```diff
+Está na altura de rever as suas definições de SEO!
```

#### [`fof-seo.admin.header.health_check`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.header.health_check%22)

> Health check

```diff
+Verificação de saúde
```

#### [`fof-seo.admin.header.search_engines_info`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.header.search_engines_info%22)

> Search engine information

```diff
+Informações sobre motores de pesquisa
```

#### [`fof-seo.admin.header.seo_settings`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.header.seo_settings%22)

> SEO settings

```diff
+Definições de SEO
```

#### [`fof-seo.admin.header.setup_ssl`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.header.setup_ssl%22)

> Set up SSL

```diff
+Configurar SSL
```

#### [`fof-seo.admin.header.sitemap_info`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.header.sitemap_info%22)

> Sitemap information

```diff
+Informações do sitemap
```

#### [`fof-seo.admin.header.title`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.header.title%22)

> Search Engine Optimization

```diff
+Otimização para motores de pesquisa
```

#### [`fof-seo.admin.header.tools`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.header.tools%22)

> Tools

```diff
+Ferramentas
```

#### [`fof-seo.admin.modals.crawl_post.intro`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.modals.crawl_post.intro%22)

> &lt;b&gt;Read this dialog carefully.&lt;/b&gt; This function will only be executed on a page refresh on a discussion. You can always change this option later.

```diff
+<b>Leia este diálogo com atenção.</b> Esta função só será executada ao atualizar a página de uma discussão. Pode alterar esta opção mais tarde.
```

#### [`fof-seo.admin.modals.crawl_post.mode_all_title`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.modals.crawl_post.mode_all_title%22)

> Index all posts in a discussion (setting enabled)

```diff
+Indexar todas as publicações de uma discussão (definição ativada)
```

#### [`fof-seo.admin.modals.crawl_post.mode_main_help`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.modals.crawl_post.mode_main_help%22)

> Search engine will only show the main post in the search results. It won't affect loading speed when you navigate to it via forum links.

```diff
+O motor de pesquisa apresenta apenas a publicação principal nos resultados. Isto não afeta o tempo de carregamento quando acede à publicação através de ligações do fórum.
```

#### [`fof-seo.admin.modals.crawl_post.mode_main_title`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.modals.crawl_post.mode_main_title%22)

> Only index the main post (default)

```diff
+Indexar apenas a publicação principal (predefinição)
```

#### [`fof-seo.admin.modals.crawl_post.question`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.modals.crawl_post.question%22)

> Do you want to enable this feature?

```diff
+Pretende ativar esta funcionalidade?
```

#### [`fof-seo.admin.modals.crawl_post.switch_label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.modals.crawl_post.switch_label%22)

> Crawl all posts (it's slower on page refresh, but search results will be better)

```diff
+Rastrear todas as publicações (mais lento ao atualizar a página, mas os resultados de pesquisa serão melhores)
```

#### [`fof-seo.admin.modals.crawl_post.title`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.modals.crawl_post.title%22)

> Post crawl settings

```diff
+Definições de rastreamento de publicações
```

#### [`fof-seo.admin.modals.dofollow.add_placeholder`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.modals.dofollow.add_placeholder%22)

> Allow a domain

```diff
+Permitir um domínio
```

#### [`fof-seo.admin.modals.dofollow.default_note`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.modals.dofollow.default_note%22)

> The domain you use for your Flarum instance is added to the list by default.

```diff
+O domínio utilizado pela sua instância do Flarum é adicionado à lista por predefinição.
```

#### [`fof-seo.admin.modals.dofollow.duplicate_error`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.modals.dofollow.duplicate_error%22)

> This domain is already present in your do-follow list.

```diff
+Este domínio já está na sua lista do-follow.
```

#### [`fof-seo.admin.modals.dofollow.intro`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.modals.dofollow.intro%22)

> Enter the &lt;b&gt;hostnames&lt;/b&gt; of the domains you want to add to the do-follow list.

```diff
+Introduza os <b>hostnames</b> dos domínios que pretende adicionar à lista do-follow.
```

#### [`fof-seo.admin.modals.dofollow.learn_more_line`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.modals.dofollow.learn_more_line%22)

> &lt;a&gt;Learn more&lt;/a&gt; about the do-follow list.

```diff
+<a>Saiba mais</a> sobre a lista do-follow.
```

#### [`fof-seo.admin.modals.dofollow.title`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.modals.dofollow.title%22)

> Do-follow list

```diff
+Lista do-follow
```

#### [`fof-seo.admin.pages.health.checks.crawl.button`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.crawl.button%22)

> Review post settings

```diff
+Rever definições de publicações
```

#### [`fof-seo.admin.pages.health.checks.crawl.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.crawl.label%22)

> Review discussion post crawl settings

```diff
+Reveja as definições de rastreamento de publicações
```

#### [`fof-seo.admin.pages.health.checks.crawl.reason`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.crawl.reason%22)

> You will need to review this setting to pass.

```diff
+Tem de rever esta definição para que a verificação passe.
```

#### [`fof-seo.admin.pages.health.checks.description.button`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.description.button%22)

> Update description

```diff
+Atualizar descrição
```

#### [`fof-seo.admin.pages.health.checks.description.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.description.label%22)

> Checks whether your forum has a description

```diff
+Verifica se o seu fórum tem uma descrição
```

#### [`fof-seo.admin.pages.health.checks.description.reason_default`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.description.reason_default%22)

> You did not change the default forum description after installation!

```diff
+Ainda não alterou a descrição predefinida do fórum após a instalação.
```

#### [`fof-seo.admin.pages.health.checks.description.reason_missing`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.description.reason_missing%22)

> You did not set up a forum description yet!

```diff
+Ainda não definiu uma descrição para o fórum.
```

#### [`fof-seo.admin.pages.health.checks.description.reason_too_short`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.description.reason_too_short%22)

> Your forum description is lower then 20 characters. Please expand it for better search results.

```diff
+A descrição do seu fórum tem menos de 20 caracteres. Amplie-a para obter melhores resultados de pesquisa.
```

#### [`fof-seo.admin.pages.health.checks.keywords.button`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.keywords.button%22)

> Update keywords

```diff
+Atualizar palavras-chave
```

#### [`fof-seo.admin.pages.health.checks.keywords.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.keywords.label%22)

> Checks whether your forum has keywords set up

```diff
+Verifica se o seu fórum tem palavras-chave definidas
```

#### [`fof-seo.admin.pages.health.checks.keywords.reason`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.keywords.reason%22)

> You did not set up a forum keywords yet!

```diff
+Ainda não definiu palavras-chave para o fórum.
```

#### [`fof-seo.admin.pages.health.checks.meta_tags.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.meta_tags.label%22)

> Checks whether your forum has meta tags available (generated by this plugin)

```diff
+Verifica se o seu fórum tem meta tags disponíveis (geradas por este plugin)
```

#### [`fof-seo.admin.pages.health.checks.review.button`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.review.button%22)

> Ok! I reviewed them!

```diff
+OK! Já revi!
```

#### [`fof-seo.admin.pages.health.checks.review.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.review.label%22)

> Review your SEO settings every two months. Next review needed on {date}

```diff
+Reveja as suas definições de SEO a cada dois meses. Próxima revisão necessária em {date}
```

#### [`fof-seo.admin.pages.health.checks.review.reason`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.review.reason%22)

> It is time to re-review your SEO settings.

```diff
+Está na altura de rever novamente as suas definições de SEO.
```

#### [`fof-seo.admin.pages.health.checks.robots.button`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.robots.button%22)

> Read more about adding a robots.txt

```diff
+Ler mais sobre como adicionar um robots.txt
```

#### [`fof-seo.admin.pages.health.checks.robots.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.robots.label%22)

> Checks whether your forum has a robots.txt available

```diff
+Verifica se o seu fórum tem um robots.txt disponível
```

#### [`fof-seo.admin.pages.health.checks.robots.reason`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.robots.reason%22)

> Your robots.txt is provided by the FriendsOfFlarum Sitemap extension. Install and enable it to make a robots.txt available to search engines.

```diff
+A extensão FriendsOfFlarum Sitemap fornece o ficheiro robots.txt. Instale e ative a extensão para disponibilizar esse ficheiro aos motores de pesquisa.
```

#### [`fof-seo.admin.pages.health.checks.search_engines.button`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.search_engines.button%22)

> More information

```diff
+Mais informações
```

#### [`fof-seo.admin.pages.health.checks.search_engines.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.search_engines.label%22)

> Register your forum to search engines

```diff
+Registar o fórum nos motores de pesquisa
```

#### [`fof-seo.admin.pages.health.checks.search_engines.reason`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.search_engines.reason%22)

> You will need to review this to pass.

```diff
+Tem de rever esta opção para que a verificação passe.
```

#### [`fof-seo.admin.pages.health.checks.sitemap.button`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.sitemap.button%22)

> Read more about adding a sitemap

```diff
+Ler mais sobre como adicionar um sitemap
```

#### [`fof-seo.admin.pages.health.checks.sitemap.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.sitemap.label%22)

> Checks whether your forum has a sitemap available

```diff
+Verifica se o seu fórum tem um sitemap disponível
```

#### [`fof-seo.admin.pages.health.checks.sitemap.reason`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.sitemap.reason%22)

> It is highly recommended to install the FriendsOfFlarum Sitemap extension!

```diff
+É altamente recomendado instalar a extensão FriendsOfFlarum sitemap!
```

#### [`fof-seo.admin.pages.health.checks.social_media.button`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.social_media.button%22)

> Update image

```diff
+Atualizar imagem
```

#### [`fof-seo.admin.pages.health.checks.social_media.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.social_media.label%22)

> Set Up a social media image

```diff
+Configure uma imagem de redes sociais
```

#### [`fof-seo.admin.pages.health.checks.social_media.reason`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.social_media.reason%22)

> You did not set a social media image for your forum. It is recommended to set one. Your favicon will now be used as preview on social media.

```diff
+Ainda não definiu uma imagem do fórum para as redes sociais. É aconselhável definir uma. Até lá, o ícone do fórum será usado nas pré-visualizações nas redes sociais.
```

#### [`fof-seo.admin.pages.health.checks.ssl.button`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.ssl.button%22)

> How to set up SSL

```diff
+Como configurar SSL
```

#### [`fof-seo.admin.pages.health.checks.ssl.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.ssl.label%22)

> Checks whether your site has a secure connection available (SSL/TLS)

```diff
+Verifica se o seu site tem uma ligação segura disponível (SSL/TLS)
```

#### [`fof-seo.admin.pages.health.checks.ssl.reason`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.checks.ssl.reason%22)

> Your forum does not force a SSL/TLS connection (a secure connection to your website). Most search engines won't index your website or lower your ranking if you have no secure connection available.

```diff
+O fórum não redireciona obrigatoriamente para uma ligação segura SSL/TLS. Sem uma ligação segura, a maioria dos motores de pesquisa não indexa o sítio ou coloca-o mais abaixo nos resultados.
```

#### [`fof-seo.admin.pages.health.default_button`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.default_button%22)

> Update setting

```diff
+Atualizar definição
```

#### [`fof-seo.admin.pages.health.legend`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.legend%22)

> For optimal search engine results, make sure all checks are green.

```diff
+Para melhorar os resultados de pesquisa, certifique-se de que todas as verificações aparecem a verde.
```

#### [`fof-seo.admin.pages.health.status.passed`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.status.passed%22)

> All set!

```diff
+Tudo certo!
```

#### [`fof-seo.admin.pages.health.status.warning`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.status.warning%22)

> Warning!

```diff
+Aviso!
```

#### [`fof-seo.admin.pages.health.table.status`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.table.status%22)

> Status

```diff
+Status
```

#### [`fof-seo.admin.pages.health.table.technique`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.health.table.technique%22)

> Technique

```diff
+Técnica
```

#### [`fof-seo.admin.pages.search_engines.bing_heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.search_engines.bing_heading%22)

> Add your website to the Bing search results

```diff
+Bing Webmaster Tools
```

#### [`fof-seo.admin.pages.search_engines.bing_sitemap`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.search_engines.bing_sitemap%22)

> Don't forget to configure your sitemap URL. After you verified your website you're all set and Bing will now index your website.

```diff
+Submeter sitemap ao Bing
```

#### [`fof-seo.admin.pages.search_engines.bing_visit`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.search_engines.bing_visit%22)

> If you want to add your website to the Bing search results, visit the {link} and complete the given steps. Not all fields are required.

```diff
+Se pretende adicionar o seu site aos resultados de pesquisa do Bing, visite o {link} e conclua os passos indicados. Nem todos os campos são obrigatórios.
```

#### [`fof-seo.admin.pages.search_engines.confirm_button`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.search_engines.confirm_button%22)

> I have read this

```diff
+Confirmei que submeti o meu sitemap
```

#### [`fof-seo.admin.pages.search_engines.google_heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.search_engines.google_heading%22)

> Add your website to the Google search results

```diff
+Google Search Console
```

#### [`fof-seo.admin.pages.search_engines.google_sitemap`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.search_engines.google_sitemap%22)

> When you completed the registration in the Google Search Console, visit the &lt;b&gt;Sitemaps&lt;/b&gt; page. Pass your &lt;b&gt;sitemap.xml&lt;/b&gt; to Google. Make sure that Google can crawl your sitemap and will keep doing this.

```diff
+Após concluir o registo na Google Search Console, visite a página <b>Sitemaps</b>. Submeta o seu <b>sitemap.xml</b> ao Google. Certifique-se de que o Google consegue rastrear o seu sitemap e continuará a fazê-lo.
```

#### [`fof-seo.admin.pages.search_engines.google_visit`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.search_engines.google_visit%22)

> If you want to add your website to the Google search results, visit the {link}. You'll need to add your website and verify that you're the owner of the associated domain name.

```diff
+Se pretende adicionar o seu site aos resultados de pesquisa do Google, visite o {link}. Terá de adicionar o seu site e verificar que é o proprietário do nome de domínio associado.
```

#### [`fof-seo.admin.pages.search_engines.google_www`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.search_engines.google_www%22)

> When you enter your domain you need to answer the following question for yourself: Do you want to use the 'www' sub-domain in the search results? You can &lt;strong&gt;not&lt;/strong&gt; change this later. Registering your domain in the Google Search Console multiple times won't result in a better ranking.

```diff
+Ao introduzir o seu domínio, precisa de responder à seguinte questão: pretende utilizar o subdomínio 'www' nos resultados de pesquisa? <strong>Não</strong> poderá alterar isto mais tarde. Registar o seu domínio várias vezes na Google Search Console não resultará numa melhor classificação.
```

#### [`fof-seo.admin.pages.search_engines.heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.search_engines.heading%22)

> Submit your website to Search Engines

```diff
+Registar o sítio nos motores de pesquisa
```

#### [`fof-seo.admin.pages.search_engines.intro`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.search_engines.intro%22)

> It is good practice to let Search Engines know your site is exists. This page will guide you in doing this succesfully.

```diff
+É útil dar a conhecer o seu sítio aos motores de pesquisa. Esta página explica como o fazer.
```

#### [`fof-seo.admin.pages.search_engines.sitemap_tip`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.search_engines.sitemap_tip%22)

> It is recommended to have a sitemap ready before completing this guide. If you don't have a sitemap yet, &lt;a&gt;click here to read more about them&lt;/a&gt;.

```diff
+Recomenda-se ter um sitemap pronto antes de concluir este guia. Se ainda não tem um sitemap, <a>clique aqui para saber mais sobre eles</a>.
```

#### [`fof-seo.admin.pages.search_engines.yahoo_body`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.search_engines.yahoo_body%22)

> If you want to add your website to the Yahoo search results, finish your Bing search results registration. Yahoo will use that data.

```diff
+O Yahoo utiliza o índice do Bing. Ao submeter ao Bing, também estará a submeter ao Yahoo.
```

#### [`fof-seo.admin.pages.search_engines.yahoo_heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.search_engines.yahoo_heading%22)

> Add your website to the Yahoo search results

```diff
+Yahoo
```

#### [`fof-seo.admin.pages.search_engines.yandex_heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.search_engines.yandex_heading%22)

> Add your website to the Yandex search results

```diff
+Yandex Webmaster
```

#### [`fof-seo.admin.pages.search_engines.yandex_sitemap`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.search_engines.yandex_sitemap%22)

> Don't forget to configure the sitemap in the Yandex.Webmaster.

```diff
+Submeter sitemap ao Yandex
```

#### [`fof-seo.admin.pages.search_engines.yandex_visit`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.search_engines.yandex_visit%22)

> If you want to add your website to the Yandex search results, visit the {link} and follow the given steps.

```diff
+Se pretende adicionar o seu site aos resultados de pesquisa do Yandex, visite o {link} e siga os passos indicados.
```

#### [`fof-seo.admin.pages.sitemap.generated_note`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.sitemap.generated_note%22)

> The sitemap file is automatically generated and does not need any maintenance.

```diff
+O sitemap é gerado automaticamente por esta extensão.
```

#### [`fof-seo.admin.pages.sitemap.just_installed_body`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.sitemap.just_installed_body%22)

> In that case, activate it by clicking the extension in the sidebar at the left . Then this warning will disappear.

```diff
+Nesse caso, clique na extensão na barra lateral esquerda e ative-a. O aviso desaparecerá.
```

#### [`fof-seo.admin.pages.sitemap.just_installed_heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.sitemap.just_installed_heading%22)

> I just installed the extension

```diff
+Acabou de instalar a extensão?
```

#### [`fof-seo.admin.pages.sitemap.robots_body`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.sitemap.robots_body%22)

> The same extension also generates a &lt;b&gt;robots.txt&lt;/b&gt; for your forum. This file tells search engines which areas they may crawl and points them to your sitemap, so installing it takes care of both files at once — there is nothing extra to configure.

```diff
+A mesma extensão também gera um ficheiro <b>robots.txt</b> para o fórum. O ficheiro indica aos motores de pesquisa as áreas que podem rastrear e onde encontrar o mapa do sítio. A instalação da extensão trata dos dois ficheiros sem configuração adicional.
```

#### [`fof-seo.admin.pages.sitemap.robots_heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.sitemap.robots_heading%22)

> What about robots.txt?

```diff
+Ficheiro robots.txt
```

#### [`fof-seo.admin.pages.sitemap.which_extension_body`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.sitemap.which_extension_body%22)

> {link} is the suggested extension to install for Flarum. We strongly recommend you to install and activate this extension.

```diff
+{link} é a extensão sugerida para instalar no Flarum. Recomendamos vivamente que instale e ative esta extensão.
```

#### [`fof-seo.admin.pages.sitemap.which_extension_details`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.sitemap.which_extension_details%22)

> This extension will make sure crawlers will find your forum &lt;b&gt;discussions&lt;/b&gt;, &lt;b&gt;tags&lt;/b&gt; (when extension is enabled) and &lt;b&gt;Pages&lt;/b&gt; extension (when extension is installed and enabled). It will automatically make an sitemap.xml available.

```diff
+Esta extensão garante que os rastreadores encontrem as <b>discussões</b> do seu fórum, as <b>etiquetas</b> (quando a extensão está ativada) e a extensão <b>Pages</b> (quando instalada e ativada). Disponibiliza automaticamente um sitemap.xml.
```

#### [`fof-seo.admin.pages.sitemap.which_extension_heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.sitemap.which_extension_heading%22)

> What extension should I install?

```diff
+Qual extensão de sitemap devo utilizar?
```

#### [`fof-seo.admin.pages.sitemap.why_body`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.sitemap.why_body%22)

> A sitemap is a XML file with a list of all the available pages on your website. It will be used by crawlers and search engines to find pages on your website.

```diff
+Um mapa do sítio é um ficheiro XML que lista as páginas disponíveis. Os rastreadores e os motores de pesquisa utilizam-no para encontrar as páginas do seu sítio.
```

#### [`fof-seo.admin.pages.sitemap.why_heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.sitemap.why_heading%22)

> Why should you use a sitemap?

```diff
+Porquê um sitemap?
```

#### [`fof-seo.admin.pages.ssl.added_heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.ssl.added_heading%22)

> Okay, I added SSL!

```diff
+SSL configurado?
```

#### [`fof-seo.admin.pages.ssl.how_body`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.ssl.how_body%22)

> For people who are using a webhosting, the most common way is to enter the webhosting panel, go to the hosting-settings of your website and click SSL. You can follow the steps to add SSL to your website. The most webhosting companies nowadays are supporting the popular certificate issuer {link}.

```diff
+Para quem utiliza um alojamento web, o caminho mais comum é entrar no painel do alojamento, ir às definições de alojamento do seu site e clicar em SSL. Pode seguir os passos para adicionar SSL ao seu site. Hoje em dia, a maioria das empresas de alojamento suporta o popular emissor de certificados {link}.
```

#### [`fof-seo.admin.pages.ssl.how_heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.ssl.how_heading%22)

> How to add SSL to your website?

```diff
+Como configurar o SSL?
```

#### [`fof-seo.admin.pages.ssl.intro_body`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.ssl.intro_body%22)

> Safety and privacy awareness on the web is on the rise. &lt;b&gt;Almost every&lt;/b&gt; developer/website owner want their website safe to use for their visitors so they won't need to be afraid that their data will be compromised by hackers or website-impersonators.

```diff
+A consciência sobre segurança e privacidade na web está a crescer. <b>Quase todos</b> os programadores/proprietários de sites querem que o seu site seja seguro para os visitantes, para que não precisem de temer que os seus dados sejam comprometidos por hackers ou por quem se faz passar pelo site.
```

#### [`fof-seo.admin.pages.ssl.intro_heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.ssl.intro_heading%22)

> Why do I need an secure connection?

```diff
+SSL e SEO
```

#### [`fof-seo.admin.pages.ssl.no_ssl_body`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.ssl.no_ssl_body%22)

> In that case, you can uninstall this extension as search engines &lt;b&gt;won't index your forum&lt;/b&gt; or rank them far below other sites due safety reasons.

```diff
+Nesse caso, pode desinstalar esta extensão. Por razões de segurança, os motores de pesquisa <b>podem deixar de indexar o fórum</b> ou colocá-lo muito abaixo de outros sítios nos resultados.
```

#### [`fof-seo.admin.pages.ssl.no_ssl_heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.ssl.no_ssl_heading%22)

> What if I do not want to add SSL?

```diff
+E se eu não quiser adicionar SSL?
```

#### [`fof-seo.admin.pages.ssl.rankings_body`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.ssl.rankings_body%22)

> When you do not have a secure connection to your website, search engines will rank your site much lower then other sites, or even won't index it.

```diff
+Quando o sítio não usa uma ligação segura, os motores de pesquisa podem colocá-lo abaixo de outros nos resultados ou deixar de o indexar.
```

#### [`fof-seo.admin.pages.ssl.rankings_body_ssl`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.ssl.rankings_body_ssl%22)

> When you have SSL available, your website will get an higher rank and will be indexed.

```diff
+O seu site já utiliza SSL. Excelente!
```

#### [`fof-seo.admin.pages.ssl.rankings_heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.ssl.rankings_heading%22)

> Search engines {icon} secure connections

```diff
+Os motores de pesquisa {icon} ligações seguras
```

#### [`fof-seo.admin.pages.ssl.what_body`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.ssl.what_body%22)

> The most people know &lt;b&gt;https&lt;/b&gt; that's used for secure connections as SSL: &lt;i&gt;Secure Sockets Layer&lt;/i&gt;. Officially it's called TLS: &lt;i&gt;Transport Layer Security&lt;/i&gt;. This method is used to create a secure connection to your webserver what will prevent attackers or other webservers to impersonate your website and keep your visitors safe. The SSL connection will be broken if that happens and the visitors browsers will warning the user that's it's not trusted.

```diff
+A maioria das pessoas conhece o <b>https</b> utilizado em ligações seguras como SSL: <i>Secure Sockets Layer</i>. Oficialmente chama-se TLS: <i>Transport Layer Security</i>. Este método é utilizado para criar uma ligação segura ao seu servidor web, o que impede que atacantes ou outros servidores se façam passar pelo seu site e mantém os seus visitantes seguros. Se isso acontecer, a ligação SSL será quebrada e o navegador do visitante avisará que não é de confiança.
```

#### [`fof-seo.admin.pages.ssl.what_heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.pages.ssl.what_heading%22)

> What is SSL or TLS?

```diff
+O que é o SSL?
```

#### [`fof-seo.admin.permissions.category_label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.permissions.category_label%22)

> SEO

```diff
+SEO
```

#### [`fof-seo.admin.permissions.configure_seo`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.permissions.configure_seo%22)

> Allow configuring SEO

```diff
+Permitir configurar SEO
```

#### [`fof-seo.admin.settings.crawl.button`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.crawl.button%22)

> Setup post crawl settings

```diff
+Configurar rastreamento de publicações
```

#### [`fof-seo.admin.settings.crawl.heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.crawl.heading%22)

> Discussion post crawl settings

```diff
+Rastreamento de publicações
```

#### [`fof-seo.admin.settings.crawl.help`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.crawl.help%22)

> This is an important setting about crawling your discussion posts in search results.

```diff
+Define como os motores de pesquisa rastreiam as publicações das discussões para as apresentar nos resultados.
```

#### [`fof-seo.admin.settings.indexing.heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.indexing.heading%22)

> Indexing controls

```diff
+Indexação
```

#### [`fof-seo.admin.settings.indexing.profiles_help`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.indexing.profiles_help%22)

> When enabled, user profile pages emit a 'noindex' meta tag so they are kept out of search results. Links on the page are still followed, so crawlers can still reach the content they point to.

```diff
+Selecione os perfis de indexação para o seu fórum.
```

#### [`fof-seo.admin.settings.indexing.profiles_label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.indexing.profiles_label%22)

> De-index profile pages

```diff
+Perfis de indexação
```

#### [`fof-seo.admin.settings.indexing.tags_button`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.indexing.tags_button%22)

> Select tags

```diff
+Configurar etiquetas
```

#### [`fof-seo.admin.settings.indexing.tags_help`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.indexing.tags_help%22)

> Discussions in the selected tags (and those tags' own listing pages) will be kept out of search results with a 'noindex' meta tag. Links are still followed. Selecting a parent tag also covers its child tags.

```diff
+As discussões com as etiquetas selecionadas e as páginas dessas etiquetas ficam fora dos resultados de pesquisa através da metaetiqueta «noindex». Os motores de pesquisa continuam a seguir as ligações. A seleção de uma etiqueta principal também abrange as suas subetiquetas.
```

#### [`fof-seo.admin.settings.indexing.tags_none_selected`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.indexing.tags_none_selected%22)

> No tags excluded from indexing.

```diff
+Nenhuma etiqueta selecionada
```

#### [`fof-seo.admin.settings.info.maintain`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.info.maintain%22)

> Check all your settings when you first setup this extensions. Maintain them to get the best search results.

```diff
+Verifique todas as definições ao configurar esta extensão pela primeira vez. Mantenha-as atualizadas para obter os melhores resultados de pesquisa.
```

#### [`fof-seo.admin.settings.info.overview`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.info.overview%22)

> This page contains some other settings from around the admin area. However, it's good to have a good overview about these settings. Do not forget to do the SEO check.

```diff
+Esta página contém algumas outras definições de toda a área de administração. Ainda assim, é bom ter uma boa visão geral das mesmas. Não se esqueça de fazer a verificação de SEO.
```

#### [`fof-seo.admin.settings.keywords.comma_note`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.keywords.comma_note%22)

> Note: Separate keywords with a comma.

```diff
+Nota: Separe as palavras-chave com vírgula.
```

#### [`fof-seo.admin.settings.keywords.example`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.keywords.example%22)

> Example: flarum, web development, forum, apples, security

```diff
+Exemplo: flarum, desenvolvimento web, fórum, maçãs, segurança
```

#### [`fof-seo.admin.settings.keywords.heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.keywords.heading%22)

> Forum keywords

```diff
+Palavras-chave do fórum
```

#### [`fof-seo.admin.settings.keywords.help`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.keywords.help%22)

> Enter one or more keywords that describes your forum.

```diff
+Introduza uma ou mais palavras-chave que descrevam o seu fórum.
```

#### [`fof-seo.admin.settings.keywords.placeholder`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.keywords.placeholder%22)

> Add a few keywords

```diff
+Adicione algumas palavras-chave
```

#### [`fof-seo.admin.settings.new_tab.heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.new_tab.heading%22)

> Open external links in new tab

```diff
+Abrir ligações em novo separador
```

#### [`fof-seo.admin.settings.new_tab.help`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.new_tab.help%22)

> This extension will also make sure that external links (to other domains) open in a new tab. Currently it is not possible to disable this setting.

```diff
+Quando ativado, as ligações externas serão abertas num novo separador.
```

#### [`fof-seo.admin.settings.nofollow.button`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.nofollow.button%22)

> Open domain do-follow list

```diff
+Configurar lista do-follow
```

#### [`fof-seo.admin.settings.nofollow.heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.nofollow.heading%22)

> No-follow links

```diff
+Ligações nofollow
```

#### [`fof-seo.admin.settings.nofollow.help_dofollow`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.nofollow.help_dofollow%22)

> With this setting you are able to add domains to the 'do-follow' list. For example, you can add &lt;i&gt;flarum.org&lt;/i&gt; to make sure links to this website do not receive a 'nofollow' attribute.

```diff
+Com esta definição pode adicionar domínios à lista 'do-follow'. Por exemplo, pode adicionar <i>flarum.org</i> para garantir que as ligações para este site não recebam o atributo 'nofollow'.
```

#### [`fof-seo.admin.settings.social_media_image.heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.social_media_image.heading%22)

> Social media image

```diff
+Imagem para redes sociais
```

#### [`fof-seo.admin.settings.social_media_image.help_size`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.social_media_image.help_size%22)

> Expecting a square image. Recommended size is 1200x1200 pixels. Otherwise use a landscape image, recommended size is 1200x630.

```diff
+Tamanho recomendado: 1200x630 pixels.
```

#### [`fof-seo.admin.settings.social_media_image.help_usage`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.social_media_image.help_usage%22)

> This image will be used by Social Media when a user shares a page on your website (Facebook, X (formerly Twitter), Reddit).

```diff
+Esta imagem é utilizada quando o conteúdo do seu fórum é partilhado nas redes sociais.
```

#### [`fof-seo.admin.settings.twitter_card.heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.twitter_card.heading%22)

> X (formerly Twitter) card size

```diff
+Tamanho do cartão do X (antigo Twitter)
```

#### [`fof-seo.admin.settings.twitter_card.help`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.twitter_card.help%22)

> When your forum is shared on X (formerly Twitter), it will have an image (if a social media image has been set up). This can be a big card with a big image, or a small card (summary) with a smaller image.

```diff
+Quando o seu fórum é partilhado no X (antigo Twitter), terá uma imagem (se tiver sido configurada uma imagem para redes sociais). Pode ser um cartão grande com uma imagem grande, ou um cartão pequeno (resumo) com uma imagem menor.
```

#### [`fof-seo.admin.settings.twitter_card.option_large`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.twitter_card.option_large%22)

> Large card (large image)

```diff
+Cartão grande (imagem grande)
```

#### [`fof-seo.admin.settings.twitter_card.option_summary`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.twitter_card.option_summary%22)

> Summary card (smaller image)

```diff
+Cartão de resumo (imagem menor)
```

#### [`fof-seo.admin.settings.updated.button`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.updated.button%22)

> Back to overview and re-check

```diff
+Configurar data de atualização
```

#### [`fof-seo.admin.settings.updated.heading`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.updated.heading%22)

> Updated this setting?

```diff
+Data de atualização
```

#### [`fof-seo.admin.settings.updated.help`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.admin.settings.updated.help%22)

> When you think you're ready, click the button below to re-check the status of this setting.

```diff
+Quando estiver pronto, clique no botão abaixo para voltar a verificar o estado desta definição.
```

#### [`fof-seo.forum.controls.configure_seo`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.controls.configure_seo%22)

> Configure SEO

```diff
+Configurar SEO
```

#### [`fof-seo.forum.controls.reset_seo`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.controls.reset_seo%22)

> Reset SEO

```diff
+Redefinir SEO
```

#### [`fof-seo.forum.controls.update_seo`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.controls.update_seo%22)

> Update SEO

```diff
+Atualizar SEO
```

#### [`fof-seo.forum.meta_seo.auto_update.help`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.auto_update.help%22)

> When enabled, this items meta tags are automatically updated when the object changes.

```diff
+Quando ativado, as meta tags deste item são atualizadas automaticamente quando o objeto é alterado.
```

#### [`fof-seo.forum.meta_seo.auto_update.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.auto_update.label%22)

> Auto update meta tags

```diff
+Atualizar meta tags automaticamente
```

#### [`fof-seo.forum.meta_seo.auto_update.switch`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.auto_update.switch%22)

> Update object SEO on change

```diff
+Atualizar o SEO do objeto ao alterar
```

#### [`fof-seo.forum.meta_seo.close.autofill_info`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.close.autofill_info%22)

> This change will revert custom changes and fill the meta-tags with item-data.

```diff
+Esta alteração reverterá as alterações personalizadas e preencherá as meta tags com os dados do item.
```

#### [`fof-seo.forum.meta_seo.close.close`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.close.close%22)

> Close

```diff
+Fechar
```

#### [`fof-seo.forum.meta_seo.close.save`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.close.save%22)

> Save

```diff
+Guardar
```

#### [`fof-seo.forum.meta_seo.close.save_autofill`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.close.save_autofill%22)

> Save &amp; auto-fill

```diff
+Guardar e preencher automaticamente
```

#### [`fof-seo.forum.meta_seo.image.help`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.image.help%22)

> Displays an image.

```diff
+Apresenta uma imagem.
```

#### [`fof-seo.forum.meta_seo.image.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.image.label%22)

> Meta image

```diff
+Meta imagem
```

#### [`fof-seo.forum.meta_seo.image.managed_by`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.image.managed_by%22)

> Image source managed by {source}

```diff
+Origem da imagem gerida por {source}
```

#### [`fof-seo.forum.meta_seo.image.placeholder`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.image.placeholder%22)

> Enter image URL

```diff
+Introduza o URL da imagem
```

#### [`fof-seo.forum.meta_seo.image.upload`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.image.upload%22)

> Upload file

```diff
+Carregar ficheiro
```

#### [`fof-seo.forum.meta_seo.keywords.comma_note`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.keywords.comma_note%22)

> Note: Separate keywords with a comma.

```diff
+Nota: Separe as palavras-chave com vírgula.
```

#### [`fof-seo.forum.meta_seo.keywords.example`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.keywords.example%22)

> Example: flarum, web development, forum, apples, security

```diff
+Exemplo: flarum, desenvolvimento web, fórum, maçãs, segurança
```

#### [`fof-seo.forum.meta_seo.keywords.help`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.keywords.help%22)

> Enter one or more keywords that describes this item.

```diff
+Introduza uma ou mais palavras-chave que descrevam este item.
```

#### [`fof-seo.forum.meta_seo.keywords.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.keywords.label%22)

> Keywords

```diff
+Palavras-chave
```

#### [`fof-seo.forum.meta_seo.keywords.placeholder`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.keywords.placeholder%22)

> Add a few keywords

```diff
+Adicione algumas palavras-chave
```

#### [`fof-seo.forum.meta_seo.managed`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.managed%22)

> Managed

```diff
+Gerido
```

#### [`fof-seo.forum.meta_seo.meta_description.help`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.meta_description.help%22)

> Describes the item and shown in search engines.

```diff
+Descrição do item apresentada nos motores de pesquisa.
```

#### [`fof-seo.forum.meta_seo.meta_description.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.meta_description.label%22)

> Meta description

```diff
+Meta descrição
```

#### [`fof-seo.forum.meta_seo.meta_title.help`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.meta_title.help%22)

> Title in search engines.

```diff
+Título apresentado nos motores de pesquisa.
```

#### [`fof-seo.forum.meta_seo.meta_title.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.meta_title.label%22)

> Meta title

```diff
+Meta título
```

#### [`fof-seo.forum.meta_seo.meta_title.placeholder`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.meta_title.placeholder%22)

> Enter page title

```diff
+Introduza o título da página
```

#### [`fof-seo.forum.meta_seo.note_prefix`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.note_prefix%22)

> Note:

```diff
+Nota:
```

#### [`fof-seo.forum.meta_seo.og.auto_switch`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.og.auto_switch%22)

> Auto generate Open Graph tags

```diff
+Gerar tags Open Graph automaticamente
```

#### [`fof-seo.forum.meta_seo.og.description.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.og.description.label%22)

> Open Graph description

```diff
+Descrição Open Graph
```

#### [`fof-seo.forum.meta_seo.og.description.placeholder`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.og.description.placeholder%22)

> Custom Open Graph description

```diff
+Descrição Open Graph personalizada
```

#### [`fof-seo.forum.meta_seo.og.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.og.label%22)

> Open Graph tags

```diff
+Tags Open Graph
```

#### [`fof-seo.forum.meta_seo.og.title`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.og.title%22)

> Open Graph title

```diff
+Título Open Graph
```

#### [`fof-seo.forum.meta_seo.reading_time.help`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.reading_time.help%22)

> Estimated reading time in seconds.

```diff
+Tempo estimado de leitura em segundos.
```

#### [`fof-seo.forum.meta_seo.reading_time.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.reading_time.label%22)

> Estimated reading time

```diff
+Tempo estimado de leitura
```

#### [`fof-seo.forum.meta_seo.reading_time.placeholder`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.reading_time.placeholder%22)

> Reading time in seconds

```diff
+Tempo de leitura em segundos
```

#### [`fof-seo.forum.meta_seo.robots.help`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.robots.help%22)

> Robot-crawling settings for this item.

```diff
+Definições de rastreamento por robôs para este item.
```

#### [`fof-seo.forum.meta_seo.robots.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.robots.label%22)

> Robots

```diff
+Robots
```

#### [`fof-seo.forum.meta_seo.robots.switch.follow`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.robots.switch.follow%22)

> Allow following links to different pages

```diff
+Permitir seguir ligações para outras páginas
```

#### [`fof-seo.forum.meta_seo.robots.switch.indexing`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.robots.switch.indexing%22)

> Allow indexing page

```diff
+Permitir indexar a página
```

#### [`fof-seo.forum.meta_seo.robots.switch.noarchive`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.robots.switch.noarchive%22)

> Disable archiving page (noarchive)

```diff
+Desativar o arquivamento da página (noarchive)
```

#### [`fof-seo.forum.meta_seo.robots.switch.noimageindex`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.robots.switch.noimageindex%22)

> Disable indexing images on this page (noimageindex)

```diff
+Desativar a indexação de imagens nesta página (noimageindex)
```

#### [`fof-seo.forum.meta_seo.robots.switch.nosnippet`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.robots.switch.nosnippet%22)

> Disable text-snippes on page (nosnippet)

```diff
+Desativar excertos de texto na página (nosnippet)
```

#### [`fof-seo.forum.meta_seo.robots.tags.archive_not_allowed`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.robots.tags.archive_not_allowed%22)

> Archiving pages not allowed

```diff
+Arquivamento de páginas não permitido
```

#### [`fof-seo.forum.meta_seo.robots.tags.follow_allowed`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.robots.tags.follow_allowed%22)

> Allow follow links

```diff
+Permitir seguir ligações
```

#### [`fof-seo.forum.meta_seo.robots.tags.follow_not_allowed`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.robots.tags.follow_not_allowed%22)

> Link following not allowed

```diff
+Seguimento de ligações não permitido
```

#### [`fof-seo.forum.meta_seo.robots.tags.imageindex_not_allowed`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.robots.tags.imageindex_not_allowed%22)

> Image indexing not allowed

```diff
+Indexação de imagens não permitida
```

#### [`fof-seo.forum.meta_seo.robots.tags.indexing_allowed`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.robots.tags.indexing_allowed%22)

> Allow indexing page

```diff
+Permitir indexar a página
```

#### [`fof-seo.forum.meta_seo.robots.tags.indexing_not_allowed`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.robots.tags.indexing_not_allowed%22)

> Page indexing not allowed

```diff
+Indexação da página não permitida
```

#### [`fof-seo.forum.meta_seo.robots.tags.snippet_not_allowed`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.robots.tags.snippet_not_allowed%22)

> Taking text-snippets not allowed

```diff
+Excertos de texto não permitidos
```

#### [`fof-seo.forum.meta_seo.saved`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.saved%22)

> Saved!

```diff
+Guardado!
```

#### [`fof-seo.forum.meta_seo.title`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.title%22)

> SEO settings - Meta

```diff
+Definições de SEO - Meta
```

#### [`fof-seo.forum.meta_seo.twitter.auto_switch`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.twitter.auto_switch%22)

> Auto generate X (formerly Twitter) card

```diff
+Gerar automaticamente o cartão do X (antigo Twitter)
```

#### [`fof-seo.forum.meta_seo.twitter.description`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.twitter.description%22)

> X (formerly Twitter) description

```diff
+Descrição do X (antigo Twitter)
```

#### [`fof-seo.forum.meta_seo.twitter.image.help`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.twitter.image.help%22)

> Displays an image on X (formerly Twitter).

```diff
+Apresenta uma imagem no X (antigo Twitter).
```

#### [`fof-seo.forum.meta_seo.twitter.image.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.twitter.image.label%22)

> X (formerly Twitter) image

```diff
+Imagem do X (antigo Twitter)
```

#### [`fof-seo.forum.meta_seo.twitter.image.reset`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.twitter.image.reset%22)

> Reset image

```diff
+Repor imagem
```

#### [`fof-seo.forum.meta_seo.twitter.label`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.twitter.label%22)

> X (formerly Twitter) card

```diff
+Cartão do X (antigo Twitter)
```

#### [`fof-seo.forum.meta_seo.twitter.title`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.twitter.title%22)

> X (formerly Twitter) title

```diff
+Título do X (antigo Twitter)
```

#### [`fof-seo.forum.meta_seo.unsupported_object.body`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.unsupported_object.body%22)

> Please open this dialog using the objectType and objectId properties or register the object relationship instead.

```diff
+Abra este diálogo utilizando as propriedades objectType e objectId ou registe a relação do objeto.
```

#### [`fof-seo.forum.meta_seo.unsupported_object.docs_link`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.unsupported_object.docs_link%22)

> Documentation

```diff
+Documentação
```

#### [`fof-seo.forum.meta_seo.unsupported_object.title`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.meta_seo.unsupported_object.title%22)

> This object is not a supported SeoMeta object

```diff
+Este objeto não é um objeto SeoMeta compatível
```

#### [`fof-seo.forum.profile_description`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.profile_description%22)

> Profile of {username} \| {discussion\_count} discussions \| {comment\_count} posts

```diff
+Perfil de {username} | {discussion_count} discussões | {comment_count} publicações
```

#### [`fof-seo.forum.profile_title`](https://weblate.rob006.net/translate/flarum2/fof-seo/pt/?q=context%3A%3D%22fof-seo.forum.profile_title%22)

> Profile of {username}

```diff
+Perfil de {username}
```


### `fof-share-social` (missing)

#### [`fof-share-social.admin.settings.canonical-urls`](https://weblate.rob006.net/translate/flarum2/fof-share-social/pt/?q=context%3A%3D%22fof-share-social.admin.settings.canonical-urls%22)

> Use canonical URLs for sharing

```diff
+Usar Endereços URL canônicas ao partilhar
```

#### [`fof-share-social.admin.settings.default-option`](https://weblate.rob006.net/translate/flarum2/fof-share-social/pt/?q=context%3A%3D%22fof-share-social.admin.settings.default-option%22)

> Default share option

```diff
+Opção de partilha predefinida
```

#### [`fof-share-social.admin.settings.default-option-help`](https://weblate.rob006.net/translate/flarum2/fof-share-social/pt/?q=context%3A%3D%22fof-share-social.admin.settings.default-option-help%22)

> Choosing a default option will convert the modal into a dropdown button.
> If "Native Share" is selected, it will only be shown if the browser supports it, otherwise behavior reverts to original modal.
>

```diff
+Escolher uma opção predefinida transforma o modal num botão com menu suspenso.
+Se "Partilha nativa" for selecionado, ele só será apresentado se o browser for compatível; caso contrário, o comportamento volta ao modal original.
+
```

#### [`fof-share-social.admin.settings.plain-copy`](https://weblate.rob006.net/translate/flarum2/fof-share-social/pt/?q=context%3A%3D%22fof-share-social.admin.settings.plain-copy%22)

> Display plain URL copy

```diff
+Apresentar opção de copiar o endereço URL simples
```

#### [`fof-share-social.forum.discussion.share_button`](https://weblate.rob006.net/translate/flarum2/fof-share-social/pt/?q=context%3A%3D%22fof-share-social.forum.discussion.share_button%22)

> Share

```diff
+Partilhar
```

#### [`fof-share-social.forum.discussion.share_dropdown_accessible_label`](https://weblate.rob006.net/translate/flarum2/fof-share-social/pt/?q=context%3A%3D%22fof-share-social.forum.discussion.share_dropdown_accessible_label%22)

> Toggle discussion share dropdown menu

```diff
+Alternar menu suspenso de partilha da discussão
```

#### [`fof-share-social.forum.modal.copy_button`](https://weblate.rob006.net/translate/flarum2/fof-share-social/pt/?q=context%3A%3D%22fof-share-social.forum.modal.copy_button%22)

> Copy

```diff
+Copiar
```

#### [`fof-share-social.forum.modal.title`](https://weblate.rob006.net/translate/flarum2/fof-share-social/pt/?q=context%3A%3D%22fof-share-social.forum.modal.title%22)

> Share

```diff
+Partilhar
```

#### [`fof-share-social.lib.networks.facebook`](https://weblate.rob006.net/translate/flarum2/fof-share-social/pt/?q=context%3A%3D%22fof-share-social.lib.networks.facebook%22)

> Facebook

```diff
+Facebook
```

#### [`fof-share-social.lib.networks.linkedin`](https://weblate.rob006.net/translate/flarum2/fof-share-social/pt/?q=context%3A%3D%22fof-share-social.lib.networks.linkedin%22)

> LinkedIn

```diff
+LinkedIn
```

#### [`fof-share-social.lib.networks.my_mail`](https://weblate.rob006.net/translate/flarum2/fof-share-social/pt/?q=context%3A%3D%22fof-share-social.lib.networks.my_mail%22)

> My World

```diff
+My World
```

#### [`fof-share-social.lib.networks.native`](https://weblate.rob006.net/translate/flarum2/fof-share-social/pt/?q=context%3A%3D%22fof-share-social.lib.networks.native%22)

> Native Share

```diff
+Partilha nativa
```

#### [`fof-share-social.lib.networks.odnoklassniki`](https://weblate.rob006.net/translate/flarum2/fof-share-social/pt/?q=context%3A%3D%22fof-share-social.lib.networks.odnoklassniki%22)

> Odnoklassniki

```diff
+Odnoklassniki
```

#### [`fof-share-social.lib.networks.qq`](https://weblate.rob006.net/translate/flarum2/fof-share-social/pt/?q=context%3A%3D%22fof-share-social.lib.networks.qq%22)

> QQ

```diff
+QQ
```

#### [`fof-share-social.lib.networks.qzone`](https://weblate.rob006.net/translate/flarum2/fof-share-social/pt/?q=context%3A%3D%22fof-share-social.lib.networks.qzone%22)

> QZone

```diff
+QZone
```

#### [`fof-share-social.lib.networks.reddit`](https://weblate.rob006.net/translate/flarum2/fof-share-social/pt/?q=context%3A%3D%22fof-share-social.lib.networks.reddit%22)

> Reddit

```diff
+Reddit
```

#### [`fof-share-social.lib.networks.telegram`](https://weblate.rob006.net/translate/flarum2/fof-share-social/pt/?q=context%3A%3D%22fof-share-social.lib.networks.telegram%22)

> Telegram

```diff
+Telegram
```

#### [`fof-share-social.lib.networks.twitter`](https://weblate.rob006.net/translate/flarum2/fof-share-social/pt/?q=context%3A%3D%22fof-share-social.lib.networks.twitter%22)

> X (formerly Twitter)

```diff
+X (antigo Twitter)
```

#### [`fof-share-social.lib.networks.vkontakte`](https://weblate.rob006.net/translate/flarum2/fof-share-social/pt/?q=context%3A%3D%22fof-share-social.lib.networks.vkontakte%22)

> VKontakte

```diff
+VKontakte
```

#### [`fof-share-social.lib.networks.whatsapp`](https://weblate.rob006.net/translate/flarum2/fof-share-social/pt/?q=context%3A%3D%22fof-share-social.lib.networks.whatsapp%22)

> WhatsApp

```diff
+WhatsApp
```


### `fof-signature` (missing)

#### [`fof-signature.admin.permissions.allow_signature`](https://weblate.rob006.net/translate/flarum2/fof-signature/pt/?q=context%3A%3D%22fof-signature.admin.permissions.allow_signature%22)

> Can have a signature

```diff
+Pode ter uma assinatura
```

#### [`fof-signature.admin.permissions.edit_signature_others`](https://weblate.rob006.net/translate/flarum2/fof-signature/pt/?q=context%3A%3D%22fof-signature.admin.permissions.edit_signature_others%22)

> Edit other users' signatures

```diff
+Editar assinaturas de outros utilizadores
```

#### [`fof-signature.admin.settings.allow_inline_editing.description`](https://weblate.rob006.net/translate/flarum2/fof-signature/pt/?q=context%3A%3D%22fof-signature.admin.settings.allow_inline_editing.description%22)

> Inline editing of signature.

```diff
+Edição inline da assinatura.
```

#### [`fof-signature.admin.settings.allow_inline_editing.help`](https://weblate.rob006.net/translate/flarum2/fof-signature/pt/?q=context%3A%3D%22fof-signature.admin.settings.allow_inline_editing.help%22)

> When enabled, users can edit their signature while viewing a post.

```diff
+Quando ativado, os utilizadores podem editar a assinatura enquanto veem uma publicação.
```

#### [`fof-signature.admin.settings.maximum_char_limit.description`](https://weblate.rob006.net/translate/flarum2/fof-signature/pt/?q=context%3A%3D%22fof-signature.admin.settings.maximum_char_limit.description%22)

> Maximum character limit of signature.

```diff
+Limite máximo de caracteres da assinatura.
```

#### [`fof-signature.admin.settings.maximum_char_limit.help`](https://weblate.rob006.net/translate/flarum2/fof-signature/pt/?q=context%3A%3D%22fof-signature.admin.settings.maximum_char_limit.help%22)

> When the user exceeds the maximum character limit in their signature, they will be prevented from saving until the character count is accordingly.

```diff
+Quando o utilizador exceder o limite máximo de caracteres na assinatura, não conseguirá guardar até ajustar o número de caracteres.
```

#### [`fof-signature.admin.settings.maximum_image_count.description`](https://weblate.rob006.net/translate/flarum2/fof-signature/pt/?q=context%3A%3D%22fof-signature.admin.settings.maximum_image_count.description%22)

> Maximum inserted images.

```diff
+Máximo de imagens inseridas.
```

#### [`fof-signature.admin.settings.maximum_image_count.help`](https://weblate.rob006.net/translate/flarum2/fof-signature/pt/?q=context%3A%3D%22fof-signature.admin.settings.maximum_image_count.help%22)

> When the user exceeds the maximum image count in their signature, they will be prevented from saving until the image count is accordingly.

```diff
+Quando o utilizador exceder o número máximo de imagens na assinatura, não conseguirá guardar até ajustar o número de imagens.
```

#### [`fof-signature.forum.buttons.edit`](https://weblate.rob006.net/translate/flarum2/fof-signature/pt/?q=context%3A%3D%22fof-signature.forum.buttons.edit%22)

> Edit Signature

```diff
+Editar Assinatura
```

#### [`fof-signature.forum.buttons.save`](https://weblate.rob006.net/translate/flarum2/fof-signature/pt/?q=context%3A%3D%22fof-signature.forum.buttons.save%22)

> Save Signature

```diff
+Guardar Assinatura
```

#### [`fof-signature.forum.buttons.signature`](https://weblate.rob006.net/translate/flarum2/fof-signature/pt/?q=context%3A%3D%22fof-signature.forum.buttons.signature%22)

> Signature

```diff
+Assinatura
```

#### [`fof-signature.forum.editor.placeholder`](https://weblate.rob006.net/translate/flarum2/fof-signature/pt/?q=context%3A%3D%22fof-signature.forum.editor.placeholder%22)

> Edit your signature here

```diff
+Edite a sua assinatura aqui
```

#### [`fof-signature.forum.errors.max_char_limit_exceed`](https://weblate.rob006.net/translate/flarum2/fof-signature/pt/?q=context%3A%3D%22fof-signature.forum.errors.max_char_limit_exceed%22)

> Maximum character limit exceeded.

```diff
+Limite máximo de caracteres excedido.
```

#### [`fof-signature.forum.errors.max_image_count_exceed`](https://weblate.rob006.net/translate/flarum2/fof-signature/pt/?q=context%3A%3D%22fof-signature.forum.errors.max_image_count_exceed%22)

> Maximum image count exceeded.

```diff
+Número máximo de imagens excedido.
```

#### [`fof-signature.forum.errors.save_failed`](https://weblate.rob006.net/translate/flarum2/fof-signature/pt/?q=context%3A%3D%22fof-signature.forum.errors.save_failed%22)

> Something went wrong while saving your signature.

```diff
+Ocorreu um erro ao guardar a sua assinatura.
```

#### [`fof-signature.forum.profile.click`](https://weblate.rob006.net/translate/flarum2/fof-signature/pt/?q=context%3A%3D%22fof-signature.forum.profile.click%22)

> Click to write your signature

```diff
+Clique para escrever a sua assinatura
```

#### [`fof-signature.forum.settings.heading`](https://weblate.rob006.net/translate/flarum2/fof-signature/pt/?q=context%3A%3D%22fof-signature.forum.settings.heading%22)

> Signature

```diff
+Assinatura
```


### `fof-sitemap` (missing)

#### [`fof-sitemap.admin.settings.build_button`](https://weblate.rob006.net/translate/flarum2/fof-sitemap/pt/?q=context%3A%3D%22fof-sitemap.admin.settings.build_button%22)

> Rebuild Sitemaps Now

```diff
+Reconstruir Sitemaps Agora
```

#### [`fof-sitemap.admin.settings.build_button_help`](https://weblate.rob006.net/translate/flarum2/fof-sitemap/pt/?q=context%3A%3D%22fof-sitemap.admin.settings.build_button_help%22)

> Triggers an immediate rebuild of all sitemap files. The job will be dispatched to the queue if it's configured, else will run immediately.

```diff
+Dispara a reconstrução imediata de todos os ficheiros de mapa do sítio. O job será enviado à fila, se ela estiver configurada; caso contrário, será executado imediatamente.
```

#### [`fof-sitemap.admin.settings.build_error`](https://weblate.rob006.net/translate/flarum2/fof-sitemap/pt/?q=context%3A%3D%22fof-sitemap.admin.settings.build_error%22)

> Failed to queue sitemap rebuild. Please check your logs and queue configuration.

```diff
+Falha ao colocar a reconstrução do mapa do sítio na fila. Verifique os registos e a definição da fila.
```

#### [`fof-sitemap.admin.settings.build_success`](https://weblate.rob006.net/translate/flarum2/fof-sitemap/pt/?q=context%3A%3D%22fof-sitemap.admin.settings.build_success%22)

> Sitemap rebuild has been queued successfully. Check your logs to monitor progress.

```diff
+A reconstrução do mapa do sítio foi colocada na fila com sucesso. Verifique os registos para acompanhar o progresso.
```

#### [`fof-sitemap.admin.settings.exclude_tags`](https://weblate.rob006.net/translate/flarum2/fof-sitemap/pt/?q=context%3A%3D%22fof-sitemap.admin.settings.exclude_tags%22)

> Exclude all tag pages from sitemap

```diff
+Eliminar todas as páginas de etiquetas do mapa do sítio
```

#### [`fof-sitemap.admin.settings.exclude_tags_help`](https://weblate.rob006.net/translate/flarum2/fof-sitemap/pt/?q=context%3A%3D%22fof-sitemap.admin.settings.exclude_tags_help%22)

> By default any tag visible to guests will be indexed

```diff
+Por omissão, qualquer etiqueta visível para convidados será indexada
```

#### [`fof-sitemap.admin.settings.include_changefreq`](https://weblate.rob006.net/translate/flarum2/fof-sitemap/pt/?q=context%3A%3D%22fof-sitemap.admin.settings.include_changefreq%22)

> Include change frequency values in sitemap

```diff
+Incluir valores de frequência de alteração no mapa do sítio
```

#### [`fof-sitemap.admin.settings.include_priority`](https://weblate.rob006.net/translate/flarum2/fof-sitemap/pt/?q=context%3A%3D%22fof-sitemap.admin.settings.include_priority%22)

> Include priority values in sitemap

```diff
+Incluir valores de prioridade no mapa do sítio
```

#### [`fof-sitemap.admin.settings.last_build_time`](https://weblate.rob006.net/translate/flarum2/fof-sitemap/pt/?q=context%3A%3D%22fof-sitemap.admin.settings.last_build_time%22)

> Last Build Time

```diff
+Horário da Última Geração
```

#### [`fof-sitemap.admin.settings.soft_404.heading`](https://weblate.rob006.net/translate/flarum2/fof-sitemap/pt/?q=context%3A%3D%22fof-sitemap.admin.settings.soft_404.heading%22)

> Soft 404 prevention

```diff
+Prevenção de soft 404
```

#### [`fof-sitemap.admin.settings.soft_404.help`](https://weblate.rob006.net/translate/flarum2/fof-sitemap/pt/?q=context%3A%3D%22fof-sitemap.admin.settings.soft_404.help%22)

> When a model has no or little relevant content, Google and other crawlers may flag these as "soft 404" pages. To eliminate this, set a minimum number of items required for each qualifying item here.

```diff
+Quando uma página tem pouco ou nenhum conteúdo relevante, o Google e outros motores de pesquisa podem classificá-la como «soft 404». Para evitar isso, defina o número mínimo de itens que cada página tem de incluir.
```

#### [`fof-sitemap.admin.settings.soft_404.tags.discussion.minimum_item_threshold_help`](https://weblate.rob006.net/translate/flarum2/fof-sitemap/pt/?q=context%3A%3D%22fof-sitemap.admin.settings.soft_404.tags.discussion.minimum_item_threshold_help%22)

> The minimum number of discussions a tag must have for it to be included in the sitemap.

```diff
+O número mínimo de discussões que uma etiqueta deve ter para ser incluída no mapa do sítio.
```

#### [`fof-sitemap.admin.settings.soft_404.tags.discussion.minimum_item_threshold_label`](https://weblate.rob006.net/translate/flarum2/fof-sitemap/pt/?q=context%3A%3D%22fof-sitemap.admin.settings.soft_404.tags.discussion.minimum_item_threshold_label%22)

> Tag: Minimum number of discussions

```diff
+Etiqueta: Número mínimo de discussões
```

#### [`fof-sitemap.admin.settings.soft_404.user.comments.minimum_item_threshold_help`](https://weblate.rob006.net/translate/flarum2/fof-sitemap/pt/?q=context%3A%3D%22fof-sitemap.admin.settings.soft_404.user.comments.minimum_item_threshold_help%22)

> The minimum number of comments/posts a user must have for their profile to be included in the sitemap.

```diff
+O número mínimo de comentários/publicações que um utilizador deve ter para que o seu perfil seja incluído no mapa do sítio.
```

#### [`fof-sitemap.admin.settings.soft_404.user.comments.minimum_item_threshold_label`](https://weblate.rob006.net/translate/flarum2/fof-sitemap/pt/?q=context%3A%3D%22fof-sitemap.admin.settings.soft_404.user.comments.minimum_item_threshold_label%22)

> User: Minimum number of comments/posts

```diff
+Utilizador: Número mínimo de comentários/publicações
```


### `fof-split` (missing)

#### [`fof-split.forum.post.was_split_from`](https://weblate.rob006.net/translate/flarum2/fof-split/pt/?q=context%3A%3D%22fof-split.forum.post.was_split_from%22)

> {count, plural, one {{count} post was split from {target}.} other {{count} posts were split from {target}.}}

```diff
+{count, plural, one {# publicação foi separada de {target}.} other {# publicações foram separadas de {target}.}}
```


### `fof-terms` (missing)

#### [`flarum-gdpr.lib.data.userpolicydata.delete_description`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.userpolicydata.delete_description%22)

> Removes the user's acceptance of the terms

```diff
+Remove a aceitação dos termos pelo utilizador
```

#### [`flarum-gdpr.lib.data.userpolicydata.export_description`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.userpolicydata.export_description%22)

> Details about the user's acceptance of the terms

```diff
+Detalhes sobre a aceitação dos termos pelo utilizador
```

#### [`fof-terms.admin.buttons.add-policy`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.buttons.add-policy%22)

> Add Policy

```diff
+Adicionar Política
```

#### [`fof-terms.admin.buttons.delete-policy`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.buttons.delete-policy%22)

> Delete Policy

```diff
+Eliminar Política
```

#### [`fof-terms.admin.buttons.edit-policy`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.buttons.edit-policy%22)

> Edit Policy

```diff
+Editar Política
```

#### [`fof-terms.admin.buttons.new-policy`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.buttons.new-policy%22)

> New Policy

```diff
+Nova Política
```

#### [`fof-terms.admin.buttons.save-policy`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.buttons.save-policy%22)

> Save Policy

```diff
+Guardar Política
```

#### [`fof-terms.admin.buttons.set-to-now`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.buttons.set-to-now%22)

> Set to now

```diff
+Definir para agora
```

#### [`fof-terms.admin.messages.delete-policy-confirmation`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.messages.delete-policy-confirmation%22)

> This will permanently delete the policy {name} and the associated accept dates from the database. Please make sure you made a backup of those dates if you need them for legal reasons. Are you sure you want to delete this policy ?
>

```diff
+Isso eliminará permanentemente a política {name} e as datas de aceitação associadas da base de dados. Certifique-se de fazer um backup dessas datas se precisar delas por motivos legais. Tem a certeza de que pretende eliminar esta política?
+
```

#### [`fof-terms.admin.permissions.export-policies`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.permissions.export-policies%22)

> Export all users and policies data

```diff
+Exportar todos os dados de utilizadores e políticas
```

#### [`fof-terms.admin.permissions.postpone-policies-accept`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.permissions.postpone-policies-accept%22)

> Can postpone accepting the new terms

```diff
+Pode adiar a aceitação dos novos termos
```

#### [`fof-terms.admin.permissions.see-user-policies-state`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.permissions.see-user-policies-state%22)

> See the user policies state

```diff
+Ver o estado das políticas do utilizador
```

#### [`fof-terms.admin.policies.export-url`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.policies.export-url%22)

> Export URL

```diff
+Endereço URL de Exportação
```

#### [`fof-terms.admin.policies.export-url-help`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.policies.export-url-help%22)

> Any user with permission "Export all policies data" can access those URLs to download the list of users who accepted this policy. You can find more details about the available options on the &lt;a&gt;extension wiki&lt;/a&gt;.
>

```diff
+Os utilizadores com a permissão «Exportar todos os dados das políticas» podem aceder a estes endereços URL para descarregar a lista de utilizadores que aceitaram esta política. Consulte a <a>wiki da extensão</a> para saber mais sobre as opções disponíveis.
+
```

#### [`fof-terms.admin.policies.name`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.policies.name%22)

> Name

```diff
+Nome
```

#### [`fof-terms.admin.policies.name-help`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.policies.name-help%22)

> This name will be shown beside the checkbox and as the title of the update modal.

```diff
+Este nome será mostrado ao lado da caixa de seleção e como o título do modal de atualização.
```

#### [`fof-terms.admin.policies.optional`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.policies.optional%22)

> Optional Policy

```diff
+Política Opcional
```

#### [`fof-terms.admin.policies.optional-help`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.policies.optional-help%22)

> When enabled, users can use and interact with the forum without accepting this policy.

```diff
+Quando ativado, os utilizadores podem usar e interagir com o fórum sem aceitar esta política.
```

#### [`fof-terms.admin.policies.terms-updated-at`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.policies.terms-updated-at%22)

> Updated at

```diff
+Em dia em
```

#### [`fof-terms.admin.policies.terms-updated-at-help`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.policies.terms-updated-at-help%22)

> The date of the last terms update. Setting this value will require all users who accepted prior to that date to accept again. Must be in the past (otherwise users would never be able to accept after the date and get past the modal).
>

```diff
+Data da última atualização dos termos. Se definir esta data, os utilizadores que aceitaram os termos antes dela terão de voltar a aceitá-los. A data tem de ser anterior à presente. Caso contrário, os utilizadores não conseguirão aceitar os termos atualizados e fechar esta janela.
+
```

#### [`fof-terms.admin.policies.terms-updated-at-placeholder`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.policies.terms-updated-at-placeholder%22)

> YYYY-MM-DD (hh:mm:ss)

```diff
+AAAA-MM-DD (hh:mm:ss)
```

#### [`fof-terms.admin.policies.update-message`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.policies.update-message%22)

> Update Message

```diff
+Mensagem de Atualização
```

#### [`fof-terms.admin.policies.update-message-help`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.policies.update-message-help%22)

> A message to show to existing users who have not yet accepted the latest terms.

```diff
+Uma mensagem para mostrar aos utilizadores existentes que ainda não aceitaram os termos mais recentes.
```

#### [`fof-terms.admin.policies.url`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.policies.url%22)

> URL

```diff
+URL
```

#### [`fof-terms.admin.policies.url-help`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.policies.url-help%22)

> The URL to the page where you can read the terms. Will open in a new tab when clicked.

```diff
+O endereço URL da página onde é possível ler os termos. Abre num novo separador quando clicado.
```

#### [`fof-terms.admin.settings.field.date-format`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.settings.field.date-format%22)

> Date format

```diff
+Formato da data
```

#### [`fof-terms.admin.settings.field.date-format-help`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.settings.field.date-format-help%22)

> You can use any valid &lt;a&gt;Day.js&lt;/a&gt; format. Leave field empty for default.

```diff
+Pode usar qualquer formato <a>Day.js</a> válido. Deixe o campo em branco para usar o formato predefinido.
```

#### [`fof-terms.admin.settings.field.hide-updated-at`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.settings.field.hide-updated-at%22)

> Do not show the date of update of the terms when an update is available

```diff
+Não mostrar a data de atualização dos termos quando uma atualização estiver disponível
```

#### [`fof-terms.admin.settings.title`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.settings.title%22)

> Terms Settings

```diff
+Definições dos Termos
```

#### [`fof-terms.admin.titles.policies`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.admin.titles.policies%22)

> Policies

```diff
+Políticas
```

#### [`fof-terms.forum.accept-modal.accept`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.forum.accept-modal.accept%22)

> Confirm

```diff
+Confirmar
```

#### [`fof-terms.forum.accept-modal.close`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.forum.accept-modal.close%22)

> Thanks for accepting, you can now get back to the forum

```diff
+Obrigado por aceitar, agora pode voltar ao fórum
```

#### [`fof-terms.forum.accept-modal.i-accept`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.forum.accept-modal.i-accept%22)

> I accept the new &lt;a&gt;{policy}&lt;/a&gt;

```diff
+Aceite a nova versão de <a>{policy}</a>
```

#### [`fof-terms.forum.accept-modal.title`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.forum.accept-modal.title%22)

> Terms Update

```diff
+Atualização de Termos
```

#### [`fof-terms.forum.accept-modal.updated-at`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.forum.accept-modal.updated-at%22)

> The terms were updated on {date}

```diff
+Os termos foram atualizados em {date}
```

#### [`fof-terms.forum.accept-modal.updated-recently`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.forum.accept-modal.updated-recently%22)

> The terms were updated since your last visit

```diff
+Os termos foram atualizados desde a sua última visita
```

#### [`fof-terms.forum.signup.i-accept`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.forum.signup.i-accept%22)

> I accept the &lt;a&gt;{policy}&lt;/a&gt;

```diff
+Aceite <a>{policy}</a>
```

#### [`fof-terms.forum.signup.must-accept`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.forum.signup.must-accept%22)

> The {policy} must be accepted.

```diff
+É obrigatório aceitar {policy}.
```

#### [`fof-terms.forum.state-modal.accepted-at`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.forum.state-modal.accepted-at%22)

> Accepted {date}

```diff
+Aceite {date}
```

#### [`fof-terms.forum.state-modal.not-accepted`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.forum.state-modal.not-accepted%22)

> Not accepted

```diff
+Não aceite
```

#### [`fof-terms.forum.state-modal.title`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.forum.state-modal.title%22)

> Terms accept state for user {username}

```diff
+Estado de aceite dos termos do utilizador {username}
```

#### [`fof-terms.forum.update-alert.can-accept-message`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.forum.update-alert.can-accept-message%22)

> We recently updated the terms. You must accept them to continue using this website.

```diff
+Recentemente, atualizamos os termos. Tem de aceitá-los para continuar a usar este sítio.
```

#### [`fof-terms.forum.update-alert.can-accept-optional-message`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.forum.update-alert.can-accept-optional-message%22)

> We recently updated the terms. You can review them at your convenience.

```diff
+Recentemente, atualizamos os termos. Pode revê-los quando quiser.
```

#### [`fof-terms.forum.update-alert.close`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.forum.update-alert.close%22)

> Close

```diff
+Fechar
```

#### [`fof-terms.forum.update-alert.must-accept-message`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.forum.update-alert.must-accept-message%22)

> We've temporarily restricted access to your account while you check out the new terms.

```diff
+O acesso à sua conta foi temporariamente restringido enquanto revê os novos termos.
```

#### [`fof-terms.forum.update-alert.review`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.forum.update-alert.review%22)

> Click here to review and accept the new terms

```diff
+Clique aqui para analisar e aceitar os novos termos
```

#### [`fof-terms.forum.user_controls.state_button`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.forum.user_controls.state_button%22)

> Terms accept state

```diff
+Estado de aceite dos termos
```

#### [`fof-terms.forum.user_settings.optional_policies_label`](https://weblate.rob006.net/translate/flarum2/fof-terms/pt/?q=context%3A%3D%22fof-terms.forum.user_settings.optional_policies_label%22)

> Policies

```diff
+Políticas
```


### `fof-upload` (missing)

#### [`flarum-gdpr.lib.data.uploads.delete_description`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.uploads.delete_description%22)

> Deletes all files uploaded by the user.

```diff
+Elimina todos os ficheiros carregados pelo utilizador.
```

#### [`flarum-gdpr.lib.data.uploads.export_description`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.uploads.export_description%22)

> All files uploaded by the user.

```diff
+Todos os ficheiros carregados pelo utilizador.
```

#### [`fof-upload.admin.help_texts.client_extension`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.help_texts.client_extension%22)

> By default Upload will choose a safe file extension based on the MIME type.
> For some file types based around ZIP or binary data this can result in generic extensions being used instead of the expected one.
> Here you can enter a comma-separated list of file extensions that will be kept verbatim.
>

```diff
+Por predefinição, a extensão Upload escolhe uma extensão de ficheiro segura com base no tipo MIME. Alguns ficheiros ZIP ou com dados binários podem receber uma extensão genérica em vez da esperada. Introduza, separadas por vírgulas, as extensões de ficheiro que pretende manter exatamente como estão.
+
```

#### [`fof-upload.admin.help_texts.composer_buttons`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.help_texts.composer_buttons%22)

> By default both the media manager button and upload button are visible. You can also choose to display only one button.
>

```diff
+Por predefinição, são apresentados os botões do gestor de multimédia e de carregamento. Pode optar por apresentar apenas um deles.
+
```

#### [`fof-upload.admin.help_texts.disable-download-logging`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.help_texts.disable-download-logging%22)

> Disable logging every download made by users of your forum. Keeping it enabled allows you to view the number of downloads and other metrics in the nearby future.
>

```diff
+Desativa o registo de cada transferência efetuada pelos utilizadores. Se mantiver o registo ativo, poderá consultar o número de transferências e outras métricas.
+
```

#### [`fof-upload.admin.help_texts.disable-hotlink-protection`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.help_texts.disable-hotlink-protection%22)

> Hotlink protection prevents opening downloads from other sites. Current method requires a csrf token and post id.
>

```diff
+A proteção contra ligações diretas impede transferências iniciadas noutros sítios. O método atual requer um token CSRF e o ID da publicação.
+
```

#### [`fof-upload.admin.help_texts.download_templates`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.help_texts.download_templates%22)

> Download templates are how uploads are shown on your forum, eg like previews, buttons. Currently available:
>

```diff
+Os modelos de transferência definem como os uploads são mostrados no fórum, ex.: como pré-visualizações ou botões. Disponíveis atualmente:
+
```

#### [`fof-upload.admin.help_texts.resize`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.help_texts.resize%22)

> Choose whether you want to resize your images before they get uploaded. You can choose a maximum width and height, in pixels. The resizing process keeps the aspect ratio of the images.
>

```diff
+Escolha se pretende redimensionar as imagens antes de as carregar. Pode definir uma largura e uma altura máximas em píxeis. O redimensionamento mantém as proporções das imagens.
+
```

#### [`fof-upload.admin.help_texts.watermark`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.help_texts.watermark%22)

> Choose whether images will have a watermark added during upload. Watermarks are added to non-gifs based on your preferences below.
>

```diff
+Escolha se as imagens receberão uma marca de água durante o upload. As marcas de água são adicionadas a imagens que não sejam GIF, com base nas preferências abaixo.
+
```

#### [`fof-upload.admin.inspect-mime.description`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.inspect-mime.description%22)

> FoF Upload uses the &lt;a&gt;PHP Mime Detector&lt;/a&gt; library for common MIME types and PHP Fileinfo as a fallback.
> The MIME value returned by Fileinfo can be different from server to server!
>

```diff
+O FoF Upload usa a biblioteca <a>PHP Mime Detector</a> para tipos MIME comuns e o PHP Fileinfo como fallback.
+O valor MIME retornado pelo Fileinfo pode variar de servidor para servidor!
+
```

#### [`fof-upload.admin.inspect-mime.guessed-extension`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.inspect-mime.guessed-extension%22)

> Default file extension (if original is not whitelisted)

```diff
+Extensão de ficheiro predefinida (se a original não for permitida)
```

#### [`fof-upload.admin.inspect-mime.laravel-validation`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.inspect-mime.laravel-validation%22)

> Laravel File Validation

```diff
+Validação de ficheiro do Laravel
```

#### [`fof-upload.admin.inspect-mime.mime-detector`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.inspect-mime.mime-detector%22)

> Mime Detector (primary)

```diff
+Mime Detector (primário)
```

#### [`fof-upload.admin.inspect-mime.mime-fileinfo`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.inspect-mime.mime-fileinfo%22)

> PHP Fileinfo (fallback)

```diff
+PHP Fileinfo (fallback)
```

#### [`fof-upload.admin.inspect-mime.no-file-selected`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.inspect-mime.no-file-selected%22)

> No file

```diff
+Sem ficheiro
```

#### [`fof-upload.admin.inspect-mime.not-available`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.inspect-mime.not-available%22)

> No result

```diff
+Sem resultado
```

#### [`fof-upload.admin.inspect-mime.select`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.inspect-mime.select%22)

> Select a file below to inspect the values that will be used. The file will not be saved.

```diff
+Selecione um ficheiro abaixo para inspecionar os valores que serão usados. O ficheiro não será guardado.
```

#### [`fof-upload.admin.inspect-mime.title`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.inspect-mime.title%22)

> Inspect MIME

```diff
+Inspecionar MIME
```

#### [`fof-upload.admin.inspect-mime.validation-failed`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.inspect-mime.validation-failed%22)

> Failed: {error}

```diff
+Falhou: {error}
```

#### [`fof-upload.admin.inspect-mime.validation-passed`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.inspect-mime.validation-passed%22)

> Passed

```diff
+Passou
```

#### [`fof-upload.admin.labels.aws-s3.acl`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.aws-s3.acl%22)

> Access Control List (ACL)

```diff
+Lista de controlo de acesso (ACL)
```

#### [`fof-upload.admin.labels.aws-s3.bucket`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.aws-s3.bucket%22)

> Bucket

```diff
+Bucket
```

#### [`fof-upload.admin.labels.aws-s3.endpoint`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.aws-s3.endpoint%22)

> Endpoint

```diff
+Endpoint
```

#### [`fof-upload.admin.labels.aws-s3.region`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.aws-s3.region%22)

> Region

```diff
+Região
```

#### [`fof-upload.admin.labels.client_extension.title`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.client_extension.title%22)

> User-provided file extensions

```diff
+Extensões informadas pelo utilizador
```

#### [`fof-upload.admin.labels.composer_buttons.options.both`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.composer_buttons.options.both%22)

> Both

```diff
+Ambos
```

#### [`fof-upload.admin.labels.composer_buttons.options.media-btn`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.composer_buttons.options.media-btn%22)

> Media manager button only

```diff
+Só o botão do gestor de multimédia
```

#### [`fof-upload.admin.labels.composer_buttons.options.upload-btn`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.composer_buttons.options.upload-btn%22)

> Upload button only

```diff
+Só o botão de upload
```

#### [`fof-upload.admin.labels.composer_buttons.title`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.composer_buttons.title%22)

> Composer buttons

```diff
+Botões do editor
```

#### [`fof-upload.admin.labels.configured_by_environment`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.configured_by_environment%22)

> Your storage settings have been pre-configured via environment variables.

```diff
+As suas definições de armazenamento foram pré-configuradas através de variáveis de ambiente.
```

#### [`fof-upload.admin.labels.disable-download-logging.title`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.disable-download-logging.title%22)

> Disable logging downloads

```diff
+Desativar o registo de transferências
```

#### [`fof-upload.admin.labels.disable-download-logging.toggle`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.disable-download-logging.toggle%22)

> Disable

```diff
+Desativar
```

#### [`fof-upload.admin.labels.disable-hotlink-protection.title`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.disable-hotlink-protection.title%22)

> Disable hotlink protection

```diff
+Desativar proteção de hotlink
```

#### [`fof-upload.admin.labels.disable-hotlink-protection.toggle`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.disable-hotlink-protection.toggle%22)

> Disable

```diff
+Desativar
```

#### [`fof-upload.admin.labels.imgur.client_id`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.imgur.client_id%22)

> Imgur client ID

```diff
+ID de cliente do Imgur
```

#### [`fof-upload.admin.labels.imgur.title`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.imgur.title%22)

> Imgur image storage settings

```diff
+Definições do armazenamento Imgur
```

#### [`fof-upload.admin.labels.imgur.tos`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.imgur.tos%22)

> It is your responsibility to ensure your forum users adhere to Imgur's &lt;a&gt;Terms of service&lt;/a&gt;

```diff
+É sua responsabilidade garantir que os utilizadores do fórum cumpram os <a>Termos de serviço</a> do Imgur
```

#### [`fof-upload.admin.labels.inspect-mime`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.inspect-mime%22)

> Test file MIME type

```diff
+Testar MIME do ficheiro
```

#### [`fof-upload.admin.labels.local.cdn_url`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.local.cdn_url%22)

> Content Delivery URL (prefixes files)

```diff
+URL de Entrega de Conteúdo (prefixo dos ficheiros)
```

#### [`fof-upload.admin.labels.local.title`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.local.title%22)

> Local storage settings

```diff
+Definições de armazenamento local
```

#### [`fof-upload.admin.labels.qiniu.bucket`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.qiniu.bucket%22)

> Bucket

```diff
+Bucket
```

#### [`fof-upload.admin.labels.qiniu.key`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.qiniu.key%22)

> Key

```diff
+Chave
```

#### [`fof-upload.admin.labels.qiniu.secret`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.qiniu.secret%22)

> Secret

```diff
+Segredo
```

#### [`fof-upload.admin.labels.qiniu.title`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.qiniu.title%22)

> Qiniu storage settings

```diff
+Definições do armazenamento Qiniu
```

#### [`fof-upload.admin.labels.resize.max_width`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.resize.max_width%22)

> Maximum image width/height

```diff
+Largura/altura máxima da imagem
```

#### [`fof-upload.admin.labels.resize.title`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.resize.title%22)

> Image resize

```diff
+Redimensionar imagens
```

#### [`fof-upload.admin.labels.resize.toggle`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.resize.toggle%22)

> Resize images

```diff
+Redimensionar imagens
```

#### [`fof-upload.admin.labels.svg-sanitizer.allow_animate`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.svg-sanitizer.allow_animate%22)

> Allow SVG animations

```diff
+Permitir animações SVG
```

#### [`fof-upload.admin.labels.svg-sanitizer.allow_animate_help`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.svg-sanitizer.allow_animate_help%22)

> Enabling SVG animations may introduce security vulnerabilities as animated SVGs can contain malicious code. Enable this setting at your own risk and only if you trust your users.

```diff
+Ativar animações SVG pode introduzir vulnerabilidades de segurança, pois SVGs animados podem conter código malicioso. Ative esta definição por sua conta e risco e apenas se confiar nos seus utilizadores.
```

#### [`fof-upload.admin.labels.svg-sanitizer.help`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.svg-sanitizer.help%22)

> Configure how SVG files are processed and sanitized when uploaded. SVG files can contain potentially harmful scripts and should be handled carefully. Uploaded SVGs are sanitized on upload and harmful scripts and tags are removed.

```diff
+Configure como os ficheiros SVG são processados e sanitizados no upload. ficheiros SVG podem conter scripts potencialmente perigosos e devem ser tratados com cuidado. Os SVGs carregados são sanitizados no upload, e scripts e tags perigosos são removidos.
```

#### [`fof-upload.admin.labels.svg-sanitizer.title`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.svg-sanitizer.title%22)

> SVG Sanitizer

```diff
+Sanitizador de SVG
```

#### [`fof-upload.admin.labels.watermark.file`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.watermark.file%22)

> Upload your watermark image

```diff
+Carregue a sua imagem de marca de água
```

#### [`fof-upload.admin.labels.watermark.position`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.watermark.position%22)

> Watermark position

```diff
+Posição da marca de água
```

#### [`fof-upload.admin.labels.watermark.title`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.watermark.title%22)

> Watermark images

```diff
+Marca de água nas imagens
```

#### [`fof-upload.admin.labels.watermark.toggle`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.labels.watermark.toggle%22)

> Watermark images

```diff
+Aplicar marca de água
```

#### [`fof-upload.admin.nav.shared-uploads-button`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.nav.shared-uploads-button%22)

> Shared uploads

```diff
+Uploads partilhados
```

#### [`fof-upload.admin.pane.description`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.pane.description%22)

> Set up uploading services and preferences.

```diff
+Configure serviços e preferências de upload.
```

#### [`fof-upload.admin.pane.title`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.pane.title%22)

> Upload

```diff
+Upload
```

#### [`fof-upload.admin.permissions.access_shared_label`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.permissions.access_shared_label%22)

> Access shared files in Media Manager

```diff
+Aceder aos ficheiros partilhados no gestor de multimédia
```

#### [`fof-upload.admin.permissions.download_label`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.permissions.download_label%22)

> Download files

```diff
+Descarregar ficheiros
```

#### [`fof-upload.admin.permissions.view_user_uploads_label`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.permissions.view_user_uploads_label%22)

> View user uploads

```diff
+Ver uploads de utilizadores
```

#### [`fof-upload.admin.shared-uploads.description`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.shared-uploads.description%22)

> Upload files that can be used by all users of your forum.

```diff
+Envie ficheiros que podem ser usados por todos os utilizadores do fórum.
```

#### [`fof-upload.admin.shared-uploads.introduction`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.shared-uploads.introduction%22)

> Shared uploads are files that can be used by all users of your forum. They are not attached to any post, but can be inserted into posts by using the media manager.
>
> &lt;strong&gt;Warning:&lt;/strong&gt; Shared uploads are not protected by any permissions. Anyone with the URL can view them.
>

```diff
+Uploads partilhados são ficheiros que podem ser usados por todos os utilizadores do fórum. Eles não ficam anexados a nenhum publicação, mas podem ser inseridos em publicações pelo gestor de multimédia.
+
+<strong>Aviso:</strong> uploads partilhados não são protegidos por nenhuma permissão. Qualquer pessoa com o URL pode vê-los.
+
```

#### [`fof-upload.admin.shared-uploads.no-files`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.shared-uploads.no-files%22)

> No shared files have been uploaded yet.

```diff
+Nenhum ficheiro partilhado foi carregado ainda.
```

#### [`fof-upload.admin.shared-uploads.title`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.shared-uploads.title%22)

> Shared uploads

```diff
+Uploads partilhados
```

#### [`fof-upload.admin.shared-uploads.upload-new-button`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.shared-uploads.upload-new-button%22)

> Upload new file

```diff
+Carregar novo ficheiro
```

#### [`fof-upload.admin.templates.bbcode-image`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.templates.bbcode-image%22)

> BBCode image template

```diff
+Modelo de imagem em BBCode
```

#### [`fof-upload.admin.templates.bbcode-image_description`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.templates.bbcode-image_description%22)

> Shows the complete image in-line using BBCode. &lt;strong&gt;You must have flarum/bbcode installed and enabled for this to work.&lt;/strong&gt; No download functionality, no statistics are gathered and hotlink protection is ignored.
>

```diff
+Mostra a imagem completa no próprio publicação usando BBCode. <strong>É preciso ter o flarum/bbcode instalado e ativado para que isso funcione.</strong> Sem funcionalidade de transferência, nenhuma estatística é coletada e a proteção de hotlink é ignorada.
+
```

#### [`fof-upload.admin.templates.file`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.templates.file%22)

> Default file download template

```diff
+Modelo predefinido para descarregar ficheiros
```

#### [`fof-upload.admin.templates.file_description`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.templates.file_description%22)

> Shows the file name and some general information. Proxies downloads through php, allowing for statistics gathering and hotlink protection.
>

```diff
+Mostra o nome do ficheiro e algumas informações gerais. Os transferências passam pelo PHP, permitindo a coleta de estatísticas e a proteção de hotlink.
+
```

#### [`fof-upload.admin.templates.image`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.templates.image%22)

> Default image download template

```diff
+Modelo predefinido para descarregar imagens
```

#### [`fof-upload.admin.templates.image-preview`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.templates.image-preview%22)

> Complete image preview template

```diff
+Modelo de pré-visualização da imagem completa
```

#### [`fof-upload.admin.templates.image-preview_description`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.templates.image-preview_description%22)

> Shows the complete image in-line. No download functionality, no statistics are gathered and hotlink protection is ignored.
>

```diff
+Mostra a imagem completa no próprio publicação. Sem funcionalidade de transferência, nenhuma estatística é coletada e a proteção de hotlink é ignorada.
+
```

#### [`fof-upload.admin.templates.image_description`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.templates.image_description%22)

> Shows a thumbnail of the image and proxies download through php. Allowing statistics to be gathered and hotlink protection.
>

```diff
+Mostra uma miniatura da imagem, e o transferência passa pelo PHP, permitindo a coleta de estatísticas e a proteção de hotlink.
+
```

#### [`fof-upload.admin.templates.just-url`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.templates.just-url%22)

> Just URL

```diff
+Apenas URL
```

#### [`fof-upload.admin.templates.just-url_description`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.templates.just-url_description%22)

> Inserts just the URL. Rendering can be handled by other extensions with auto-link ability. No download functionality, no statistics are gathered and hotlink protection is ignored.
>

```diff
+Insere apenas o URL. A renderização pode ficar a cargo de outras extensões com link automático. Sem funcionalidade de transferência, nenhuma estatística é coletada e a proteção de hotlink é ignorada.
+
```

#### [`fof-upload.admin.templates.markdown-image`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.templates.markdown-image%22)

> Markdown image template

```diff
+Modelo de imagem em Markdown
```

#### [`fof-upload.admin.templates.markdown-image_description`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.templates.markdown-image_description%22)

> Shows the complete image in-line using Markdown. &lt;strong&gt;You must have flarum/markdown installed and enabled for this to work.&lt;/strong&gt; No download functionality, no statistics are gathered and hotlink protection is ignored.
>

```diff
+Mostra a imagem completa no próprio publicação usando Markdown. <strong>É preciso ter o flarum/markdown instalado e ativado para que isso funcione.</strong> Sem funcionalidade de transferência, nenhuma estatística é coletada e a proteção de hotlink é ignorada.
+
```

#### [`fof-upload.admin.templates.text-preview`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.templates.text-preview%22)

> Text preview

```diff
+Pré-visualização de texto
```

#### [`fof-upload.admin.templates.text-preview_description`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.templates.text-preview_description%22)

> Inserts a preview (first 5 lines) of the text file, with an option to expand to reveal the full contents of the file.
>

```diff
+Insere uma pré-visualização (primeiras 5 linhas) do ficheiro de texto, com a opção de expandir para revelar todo o conteúdo do ficheiro.
+
```

#### [`fof-upload.admin.upload_methods.aws-s3`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.upload_methods.aws-s3%22)

> S3 or Compatible

```diff
+S3 ou Compatível
```

#### [`fof-upload.admin.upload_methods.imgur`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.upload_methods.imgur%22)

> Imgur

```diff
+Imgur
```

#### [`fof-upload.admin.upload_methods.local`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.upload_methods.local%22)

> Local

```diff
+Local
```

#### [`fof-upload.admin.upload_methods.ovh-svfs`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.upload_methods.ovh-svfs%22)

> OVH SVFS

```diff
+OVH SVFS
```

#### [`fof-upload.admin.upload_methods.qiniu`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.admin.upload_methods.qiniu%22)

> QiNiu

```diff
+QiNiu
```

#### [`fof-upload.api.upload_errors.cannot_write_to_disk`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.api.upload_errors.cannot_write_to_disk%22)

> Cannot write to disk.

```diff
+Não foi possível escrever no disco.
```

#### [`fof-upload.api.upload_errors.could_not_detect_mime`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.api.upload_errors.could_not_detect_mime%22)

> Could not detect the MIME type of this file, please try again.

```diff
+Não foi possível detetar o tipo MIME deste ficheiro, tente novamente.
```

#### [`fof-upload.api.upload_errors.forbidden_type`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.api.upload_errors.forbidden_type%22)

> Uploading files of this type is not allowed.

```diff
+O envio de ficheiros deste tipo não é permitido.
```

#### [`fof-upload.api.upload_errors.max_upload_file_size_form`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.api.upload_errors.max_upload_file_size_form%22)

> Upload max filesize limit reached from form.

```diff
+Limite máximo de tamanho de ficheiro do formulário atingido.
```

#### [`fof-upload.api.upload_errors.max_upload_file_size_ini`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.api.upload_errors.max_upload_file_size_ini%22)

> Upload max filesize limit reached from php.ini.

```diff
+Limite máximo de tamanho de ficheiro do php.ini atingido.
```

#### [`fof-upload.api.upload_errors.no_file_uploaded`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.api.upload_errors.no_file_uploaded%22)

> No file uploaded.

```diff
+Nenhum ficheiro carregado.
```

#### [`fof-upload.api.upload_errors.no_files_made_it_to_upload`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.api.upload_errors.no_files_made_it_to_upload%22)

> Please upload files no larger than {max} kb.

```diff
+Envie ficheiros de no máximo {max} kb.
```

#### [`fof-upload.api.upload_errors.no_upload_tmp_folder`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.api.upload_errors.no_upload_tmp_folder%22)

> No tmp folder for uploading files.

```diff
+Sem pasta tmp para o upload de ficheiros.
```

#### [`fof-upload.api.upload_errors.partial_upload`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.api.upload_errors.partial_upload%22)

> Partial upload.

```diff
+Upload parcial.
```

#### [`fof-upload.api.upload_errors.unsupported_type`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.api.upload_errors.unsupported_type%22)

> Upload adapter does not support the provided mime type: {mime}.

```diff
+O adaptador de upload não é compatível com o tipo MIME fornecido: {mime}.
```

#### [`fof-upload.api.upload_errors.upload_blocked_by_php_extension`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.api.upload_errors.upload_blocked_by_php_extension%22)

> A php extension blocked the upload.

```diff
+Uma extensão do PHP bloqueou o upload.
```

#### [`fof-upload.forum.buttons.attach`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.forum.buttons.attach%22)

> Attach

```diff
+Anexar
```

#### [`fof-upload.forum.buttons.cancel`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.forum.buttons.cancel%22)

> Cancel

```diff
+Cancelar
```

#### [`fof-upload.forum.buttons.media`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.forum.buttons.media%22)

> My media

```diff
+Minha multimédia
```

#### [`fof-upload.forum.buttons.shared_media`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.forum.buttons.shared_media%22)

> Shared media

```diff
+Multimédia partilhada
```

#### [`fof-upload.forum.buttons.upload`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.forum.buttons.upload%22)

> Upload

```diff
+Upload
```

#### [`fof-upload.forum.buttons.upload_shared`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.forum.buttons.upload_shared%22)

> Shared

```diff
+Partilhados
```

#### [`fof-upload.forum.buttons.user_uploads`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.forum.buttons.user_uploads%22)

> User uploads

```diff
+Uploads do utilizador
```

#### [`fof-upload.forum.media_manager`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.forum.media_manager%22)

> Media manager

```diff
+Gestor de multimédia
```

#### [`fof-upload.forum.states.error`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.forum.states.error%22)

> Error

```diff
+Erro
```

#### [`fof-upload.forum.states.loading`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.forum.states.loading%22)

> Uploading

```diff
+A carregar
```

#### [`fof-upload.forum.text_preview.collapse`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.forum.text_preview.collapse%22)

> Collapse preview

```diff
+Recolher pré-visualização
```

#### [`fof-upload.forum.text_preview.error`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.forum.text_preview.error%22)

> Error previewing file. It may have been deleted, or the provided file ID is invalid.
>

```diff
+Erro ao gerar a pré-visualização do ficheiro. Ele pode ter sido eliminado ou o ID de ficheiro informado é inválido.
+
```

#### [`fof-upload.forum.text_preview.expand`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.forum.text_preview.expand%22)

> Expand preview

```diff
+Expandir pré-visualização
```

#### [`fof-upload.forum.text_preview.no_snippet`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.forum.text_preview.no_snippet%22)

> &lt;no preview snippet available&gt;

```diff
+<nenhum excerto de pré-visualização disponível>
```

#### [`fof-upload.forum.text_preview.no_snippet_preview`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.forum.text_preview.no_snippet_preview%22)

> &lt;preview will appear here after posting&gt;

```diff
+<pré-visualização aparecerá aqui após publicar>
```

#### [`fof-upload.forum.validation.max_size`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.forum.validation.max_size%22)

> Uploads over {max} kb are not accepted.

```diff
+Ficheiros com tamanho superior a {max} KB não são aceites.
```

#### [`fof-upload.lib.file_list.confirm_selection_btn`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.confirm_selection_btn%22)

> {fileCount, plural, =0 {None selected} one {Select file} other {Select files}}

```diff
+{fileCount, plural, =0 {Nenhum selecionado} one {Selecionar ficheiro} other {Selecionar ficheiros}}
```

#### [`fof-upload.lib.file_list.delete_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.delete_confirmation%22)

> Are you sure you want to delete "{fileName}"?

```diff
+Tem a certeza de que pretende eliminar "{fileName}"?
```

#### [`fof-upload.lib.file_list.delete_file_a11y_label`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.delete_file_a11y_label%22)

> Delete file "{fileName}"

```diff
+Eliminar o ficheiro «{fileName}»
```

#### [`fof-upload.lib.file_list.empty`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.empty%22)

> There are no files to show.

```diff
+Não há ficheiros para mostrar.
```

#### [`fof-upload.lib.file_list.hide_file.btn_a11y_label_hide`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.hide_file.btn_a11y_label_hide%22)

> Hide "{fileName}" from media manager

```diff
+Ocultar "{fileName}" do gestor de multimédia
```

#### [`fof-upload.lib.file_list.hide_file.btn_a11y_label_show`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.hide_file.btn_a11y_label_show%22)

> Show "{fileName}" in media manager

```diff
+Mostrar "{fileName}" no gestor de multimédia
```

#### [`fof-upload.lib.file_list.hide_file.hide_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.hide_file.hide_confirmation%22)

> Are you sure you want to hide "{fileName}"? Hiding a file will only remove it from your media manager and will not affect existing posts.

```diff
+Tem a certeza de que pretende ocultar «{fileName}»? O ficheiro deixa de aparecer no seu gestor de multimédia, sem afetar as publicações existentes.
```

#### [`fof-upload.lib.file_list.hide_file.hide_fail`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.hide_file.hide_fail%22)

> Couldn't hide file "{fileName}"

```diff
+Não foi possível ocultar o ficheiro "{fileName}"
```

#### [`fof-upload.lib.file_list.hide_file.hide_success`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.hide_file.hide_success%22)

> File hidden

```diff
+Ficheiro ocultado
```

#### [`fof-upload.lib.file_list.hide_file.loading`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.hide_file.loading%22)

> Hiding file...

```diff
+A ocultar o ficheiro...
```

#### [`fof-upload.lib.file_list.hide_file.show_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.hide_file.show_confirmation%22)

> Are you sure you want to show "{fileName}"? Showing a file will make it visible in your media manager.

```diff
+Tem a certeza de que pretende mostrar "{fileName}"? Mostrar um ficheiro o torna visível no seu gestor de multimédia.
```

#### [`fof-upload.lib.file_list.hide_file.show_fail`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.hide_file.show_fail%22)

> Couldn't show file "{fileName}"

```diff
+Não foi possível mostrar o ficheiro "{fileName}"
```

#### [`fof-upload.lib.file_list.hide_file.show_success`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.hide_file.show_success%22)

> File shown

```diff
+Ficheiro apresentado
```

#### [`fof-upload.lib.file_list.hide_shared_file.btn_a11y_label_hide`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.hide_shared_file.btn_a11y_label_hide%22)

> Make "{fileName}" private (no public URL)

```diff
+Tornar "{fileName}" privado (sem endereço URL público)
```

#### [`fof-upload.lib.file_list.hide_shared_file.btn_a11y_label_show`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.hide_shared_file.btn_a11y_label_show%22)

> Make "{fileName}" public (with public URL)

```diff
+Tornar "{fileName}" público (com endereço URL público)
```

#### [`fof-upload.lib.file_list.hide_shared_file.hide_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.hide_shared_file.hide_confirmation%22)

> Are you sure you want to make "{fileName}" private? Making a file private will remove its public URL, but it will not affect existing posts. It will also no longer be visible in the media manager to unauthorized users.

```diff
+Tem a certeza de que pretende tornar «{fileName}» privado? Isto remove o endereço URL público do ficheiro sem afetar as publicações existentes. O ficheiro também deixa de aparecer no gestor de multimédia para utilizadores sem autorização.
```

#### [`fof-upload.lib.file_list.hide_shared_file.hide_fail`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.hide_shared_file.hide_fail%22)

> Couldn't make file "{fileName}" private

```diff
+Não foi possível tornar o ficheiro "{fileName}" privado
```

#### [`fof-upload.lib.file_list.hide_shared_file.hide_success`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.hide_shared_file.hide_success%22)

> File made private

```diff
+Ficheiro tornado privado
```

#### [`fof-upload.lib.file_list.hide_shared_file.loading`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.hide_shared_file.loading%22)

> Making file private...

```diff
+A tornar o ficheiro privado...
```

#### [`fof-upload.lib.file_list.hide_shared_file.show_confirmation`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.hide_shared_file.show_confirmation%22)

> Are you sure you want to make "{fileName}" public? Making a file public will make it accessible to anyone with a public URL and anyone can share it using the media manager.

```diff
+Tem a certeza de que pretende tornar "{fileName}" público? Um ficheiro público fica acessível a qualquer pessoa com o endereço URL público e qualquer pessoa o poderá partilhar pelo gestor de multimédia.
```

#### [`fof-upload.lib.file_list.hide_shared_file.show_fail`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.hide_shared_file.show_fail%22)

> Couldn't make file "{fileName}" public

```diff
+Não foi possível tornar o ficheiro "{fileName}" público
```

#### [`fof-upload.lib.file_list.hide_shared_file.show_success`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.hide_shared_file.show_success%22)

> File made public

```diff
+Ficheiro tornado público
```

#### [`fof-upload.lib.file_list.load_more_files_btn`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.load_more_files_btn%22)

> Load more files

```diff
+Carregar mais ficheiros
```

#### [`fof-upload.lib.file_list.loading`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.loading%22)

> Loading files...

```diff
+A carregar ficheiros...
```

#### [`fof-upload.lib.file_list.modal_empty_desktop`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.modal_empty_desktop%22)

> Your file list is empty. Click the button or drag a file here to upload.

```diff
+A sua lista de ficheiros está vazia. Clique no botão ou arraste um ficheiro para cá para carregar.
```

#### [`fof-upload.lib.file_list.modal_empty_phone`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.modal_empty_phone%22)

> Your file list is empty. Tap the button above to upload a file.

```diff
+A sua lista de ficheiros está vazia. Toque no botão acima para carregar um ficheiro.
```

#### [`fof-upload.lib.file_list.release_to_upload`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.release_to_upload%22)

> Release to upload

```diff
+Largue para carregar
```

#### [`fof-upload.lib.file_list.select_file_a11y_label`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.file_list.select_file_a11y_label%22)

> Select file "{fileName}"

```diff
+Selecionar o ficheiro "{fileName}"
```

#### [`fof-upload.lib.upload-shared-file-modal.dropzone`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.upload-shared-file-modal.dropzone%22)

> Drag and drop files here or click to browse

```diff
+Arraste e largue ficheiros aqui ou clique para procurar
```

#### [`fof-upload.lib.upload-shared-file-modal.hide-from-media-gallery`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.upload-shared-file-modal.hide-from-media-gallery%22)

> Hide from user's media gallery

```diff
+Ocultar da galeria multimédia do utilizador
```

#### [`fof-upload.lib.upload-shared-file-modal.title`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.upload-shared-file-modal.title%22)

> New shared file

```diff
+Novo ficheiro partilhado
```

#### [`fof-upload.lib.upload-shared-file-modal.upload`](https://weblate.rob006.net/translate/flarum2/fof-upload/pt/?q=context%3A%3D%22fof-upload.lib.upload-shared-file-modal.upload%22)

> Upload

```diff
+Carregar
```


### `fof-user-bio` (missing)

#### [`fof-user-bio.admin.permission.editAny`](https://weblate.rob006.net/translate/flarum2/fof-user-bio/pt/?q=context%3A%3D%22fof-user-bio.admin.permission.editAny%22)

> Edit any bio

```diff
+Editar qualquer bio
```

#### [`fof-user-bio.admin.permission.view`](https://weblate.rob006.net/translate/flarum2/fof-user-bio/pt/?q=context%3A%3D%22fof-user-bio.admin.permission.view%22)

> View bio

```diff
+Ver bio
```

#### [`fof-user-bio.admin.setting.allowFormatting`](https://weblate.rob006.net/translate/flarum2/fof-user-bio/pt/?q=context%3A%3D%22fof-user-bio.admin.setting.allowFormatting%22)

> Allow formatting in bio

```diff
+Permitir formatação na bio
```

#### [`fof-user-bio.admin.setting.allowFormatting_help`](https://weblate.rob006.net/translate/flarum2/fof-user-bio/pt/?q=context%3A%3D%22fof-user-bio.admin.setting.allowFormatting_help%22)

> By design, this formatting is separate from post formatting. If the BBCode and/or Markdown extensions are enabled, they will be available to format the bio. No images or embeds are allowed. Extensions that add to the Flarum formatter must \*explicitly\* add support for the bio formatter.

```diff
+Por design, esta formatação é separada da formatação de publicações. Se as extensões BBCode e/ou Markdown estiverem ativadas, elas estarão disponíveis para formatar a bio. Imagens e embeds não são permitidos. Extensões que estendem o formatador do Flarum devem adicionar *explicitamente* suporte ao formatador da bio.
```

#### [`fof-user-bio.admin.setting.bioLimit`](https://weblate.rob006.net/translate/flarum2/fof-user-bio/pt/?q=context%3A%3D%22fof-user-bio.admin.setting.bioLimit%22)

> Bio character limit

```diff
+Limite de caracteres da bio
```

#### [`fof-user-bio.admin.setting.maxLines`](https://weblate.rob006.net/translate/flarum2/fof-user-bio/pt/?q=context%3A%3D%22fof-user-bio.admin.setting.maxLines%22)

> Max number of lines to show at a time

```diff
+Máximo de linhas apresentadas por vez
```

#### [`fof-user-bio.forum.profile.cancel_button`](https://weblate.rob006.net/translate/flarum2/fof-user-bio/pt/?q=context%3A%3D%22fof-user-bio.forum.profile.cancel_button%22)

> Cancel

```diff
+Cancelar
```

#### [`fof-user-bio.forum.profile.cancel_confirm`](https://weblate.rob006.net/translate/flarum2/fof-user-bio/pt/?q=context%3A%3D%22fof-user-bio.forum.profile.cancel_confirm%22)

> Are you sure you want to cancel editing your bio? You'll lose any changes you've made.

```diff
+Tem a certeza de que pretende cancelar a edição da sua biografia? As alterações serão perdidas.
```

#### [`fof-user-bio.forum.profile.edit_bio_label`](https://weblate.rob006.net/translate/flarum2/fof-user-bio/pt/?q=context%3A%3D%22fof-user-bio.forum.profile.edit_bio_label%22)

> Edit bio

```diff
+Editar bio
```

#### [`fof-user-bio.forum.profile.save_button`](https://weblate.rob006.net/translate/flarum2/fof-user-bio/pt/?q=context%3A%3D%22fof-user-bio.forum.profile.save_button%22)

> Save

```diff
+Guardar
```

#### [`fof-user-bio.forum.userbioPlaceholder`](https://weblate.rob006.net/translate/flarum2/fof-user-bio/pt/?q=context%3A%3D%22fof-user-bio.forum.userbioPlaceholder%22)

> Write something about yourself

```diff
+Escreva algo sobre si
```

#### [`fof-user-bio.forum.userbioPlaceholderOtherUser`](https://weblate.rob006.net/translate/flarum2/fof-user-bio/pt/?q=context%3A%3D%22fof-user-bio.forum.userbioPlaceholderOtherUser%22)

> Write a bio for {username}

```diff
+Escreva uma bio para {username}
```


### `fof-username-request` (missing)

#### [`fof-username-request.admin.permissions.moderate_requests`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.admin.permissions.moderate_requests%22)

> Approve username/nickname change requests

```diff
+Aprovar pedidos de alteração de nome de utilizador/alcunha
```

#### [`fof-username-request.admin.permissions.request_username`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.admin.permissions.request_username%22)

> Request username change

```diff
+Pedir alteração de nome de utilizador
```

#### [`fof-username-request.email.body.noReasonProvided`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.email.body.noReasonProvided%22)

> No reason provided.

```diff
+Nenhum motivo informado.
```

#### [`fof-username-request.email.subject.approved`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.email.subject.approved%22)

> {display\_name} approved your username change to {requested\_username}

```diff
+{display_name} aprovou a alteração do seu nome de utilizador para {requested_username}
```

#### [`fof-username-request.email.subject.rejected`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.email.subject.rejected%22)

> {display\_name} rejected your username change to {requested\_username}

```diff
+{display_name} rejeitou a alteração do seu nome de utilizador para {requested_username}
```

#### [`fof-username-request.forum.nickname_modals.action.approval_label`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.action.approval_label%22)

> Approve

```diff
+Aprovar
```

#### [`fof-username-request.forum.nickname_modals.action.decision_title`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.action.decision_title%22)

> Decision

```diff
+Decisão
```

#### [`fof-username-request.forum.nickname_modals.action.help_text`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.action.help_text%22)

> Please make sure that this requested nickname change follows the forum guidelines.

```diff
+Verifique se o pedido de alteração de alcunha respeita as regras do fórum.
```

#### [`fof-username-request.forum.nickname_modals.action.name`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.action.name%22)

> {name} has requested to change their nickname to "{requestedName}"

```diff
+{name} pediu a alteração do alcunha para "{requestedName}"
```

#### [`fof-username-request.forum.nickname_modals.action.reason_title`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.action.reason_title%22)

> Reason for Rejection

```diff
+Motivo da Rejeição
```

#### [`fof-username-request.forum.nickname_modals.action.rejected_label`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.action.rejected_label%22)

> Reject

```diff
+Rejeitar
```

#### [`fof-username-request.forum.nickname_modals.action.submit_button`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.action.submit_button%22)

> Submit

```diff
+Enviar
```

#### [`fof-username-request.forum.nickname_modals.action.success`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.action.success%22)

> Decision sent.

```diff
+Decisão enviada.
```

#### [`fof-username-request.forum.nickname_modals.action.title`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.action.title%22)

> =&gt; fof-username-request.ref.nickname\_change\_request

```diff
+=> fof-username-request.ref.nickname_change_request
```

#### [`fof-username-request.forum.nickname_modals.request.confirmation_message`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.request.confirmation_message%22)

> Your nickname change request has been submitted and is pending approval.

```diff
+O seu pedido de alteração de alcunha foi enviado e aguarda aprovação.
```

#### [`fof-username-request.forum.nickname_modals.request.current_request`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.request.current_request%22)

> You have already requested to change your nickname to "{name}". You can either update your request or delete it.

```diff
+Já pediu a alteração da sua alcunha para "{name}". Pode atualizar ou eliminar o pedido.
```

#### [`fof-username-request.forum.nickname_modals.request.delete_button`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.request.delete_button%22)

> Delete Request

```diff
+Eliminar Pedido
```

#### [`fof-username-request.forum.nickname_modals.request.deleted`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.request.deleted%22)

> Nickname request deleted.

```diff
+Pedido de alcunha eliminada.
```

#### [`fof-username-request.forum.nickname_modals.request.dismiss_button`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.request.dismiss_button%22)

> =&gt; core.ref.okay

```diff
+=> core.ref.okay
```

#### [`fof-username-request.forum.nickname_modals.request.submit_button`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.request.submit_button%22)

> Submit Request

```diff
+Enviar Pedido
```

#### [`fof-username-request.forum.nickname_modals.request.title`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.request.title%22)

> Request Nickname Change

```diff
+Pedir Alteração de Alcunha
```

#### [`fof-username-request.forum.nickname_modals.results.approved`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.results.approved%22)

> Your nickname change request has been approved

```diff
+O seu pedido de alteração de alcunha foi aprovado
```

#### [`fof-username-request.forum.nickname_modals.results.dismiss_button`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.results.dismiss_button%22)

> =&gt; core.ref.okay

```diff
+=> core.ref.okay
```

#### [`fof-username-request.forum.nickname_modals.results.new_name`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.results.new_name%22)

> Your nickname has been successfully changed to: {name}

```diff
+Seu alcunha foi alterado com sucesso para: {name}
```

#### [`fof-username-request.forum.nickname_modals.results.reason`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.results.reason%22)

> Reason for rejection: &lt;i&gt;"{reason}"&lt;/i&gt;.

```diff
+Motivo da rejeição: <i>"{reason}"</i>.
```

#### [`fof-username-request.forum.nickname_modals.results.rejected`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.results.rejected%22)

> Your nickname change request was rejected

```diff
+O seu pedido de alteração de alcunha foi rejeitado
```

#### [`fof-username-request.forum.nickname_modals.results.resubmit`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.results.resubmit%22)

> At this time you may resubmit a new nickname change request from your account settings if you so choose to.

```diff
+Agora pode enviar um novo pedido de alteração de alcunha nas definições da conta, se quiser.
```

#### [`fof-username-request.forum.nickname_modals.results.title`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.nickname_modals.results.title%22)

> Nickname Change Request

```diff
+Pedido de Alteração de Alcunha
```

#### [`fof-username-request.forum.pending_requests.empty_text`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.pending_requests.empty_text%22)

> No name change requests found.

```diff
+Nenhuma pedido de alteração de nome encontrada.
```

#### [`fof-username-request.forum.pending_requests.nickname_exerpt`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.pending_requests.nickname_exerpt%22)

> Requested nickname: {requestedName}

```diff
+Alcunha pedido: {requestedName}
```

#### [`fof-username-request.forum.pending_requests.nickname_item_text`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.pending_requests.nickname_item_text%22)

> {name} requested a nickname change

```diff
+{name} pediu uma alteração de alcunha
```

#### [`fof-username-request.forum.pending_requests.title`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.pending_requests.title%22)

> =&gt; fof-username-request.ref.name\_change\_requests

```diff
+=> fof-username-request.ref.name_change_requests
```

#### [`fof-username-request.forum.pending_requests.tooltip`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.pending_requests.tooltip%22)

> =&gt; fof-username-request.ref.name\_change\_requests

```diff
+=> fof-username-request.ref.name_change_requests
```

#### [`fof-username-request.forum.pending_requests.username_exerpt`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.pending_requests.username_exerpt%22)

> Requested username: {requestedName}

```diff
+Nome de utilizador pedido: {requestedName}
```

#### [`fof-username-request.forum.pending_requests.username_item_text`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.pending_requests.username_item_text%22)

> {name} requested a username change

```diff
+{name} pediu uma alteração de nome de utilizador
```

#### [`fof-username-request.forum.settings.nickname_request_button`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.settings.nickname_request_button%22)

> Change Nickname

```diff
+Alterar pseudónimo
```

#### [`fof-username-request.forum.settings.username_request_button`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.settings.username_request_button%22)

> Change Username

```diff
+Alterar Nome de Utilizador
```

#### [`fof-username-request.forum.user.name_history_link`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.user.name_history_link%22)

> Name History

```diff
+Histórico de Nomes
```

#### [`fof-username-request.forum.username_modals.action.approval_label`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.action.approval_label%22)

> Approve

```diff
+Aprovar
```

#### [`fof-username-request.forum.username_modals.action.decision_title`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.action.decision_title%22)

> Decision

```diff
+Decisão
```

#### [`fof-username-request.forum.username_modals.action.help_text`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.action.help_text%22)

> Please make sure that this requested username change follows the forum guidelines.

```diff
+Verifique se o pedido de alteração de nome de utilizador respeita as regras do fórum.
```

#### [`fof-username-request.forum.username_modals.action.name`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.action.name%22)

> {name} has requested to change their username to "{requestedName}"

```diff
+{name} pediu a alteração do nome de utilizador para "{requestedName}"
```

#### [`fof-username-request.forum.username_modals.action.reason_title`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.action.reason_title%22)

> Reason for Rejection

```diff
+Motivo da Rejeição
```

#### [`fof-username-request.forum.username_modals.action.rejected_label`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.action.rejected_label%22)

> Reject

```diff
+Rejeitar
```

#### [`fof-username-request.forum.username_modals.action.submit_button`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.action.submit_button%22)

> Submit

```diff
+Enviar
```

#### [`fof-username-request.forum.username_modals.action.success`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.action.success%22)

> Decision sent.

```diff
+Decisão enviada.
```

#### [`fof-username-request.forum.username_modals.action.title`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.action.title%22)

> =&gt; fof-username-request.ref.username\_change\_request

```diff
+=> fof-username-request.ref.username_change_request
```

#### [`fof-username-request.forum.username_modals.request.confirmation_message`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.request.confirmation_message%22)

> Your username change request has been submitted and is pending approval.

```diff
+O seu pedido de alteração de nome de utilizador foi enviado e aguarda aprovação.
```

#### [`fof-username-request.forum.username_modals.request.current_request`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.request.current_request%22)

> You have already requested to change your username to "{name}". You can either update your request or delete it.

```diff
+Já pediu a alteração do seu nome de utilizador para "{name}". Pode atualizar ou eliminar o pedido.
```

#### [`fof-username-request.forum.username_modals.request.delete_button`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.request.delete_button%22)

> Delete Request

```diff
+Eliminar Pedido
```

#### [`fof-username-request.forum.username_modals.request.deleted`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.request.deleted%22)

> Username request deleted.

```diff
+Pedido de nome de utilizador eliminada.
```

#### [`fof-username-request.forum.username_modals.request.dismiss_button`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.request.dismiss_button%22)

> =&gt; core.ref.okay

```diff
+=> core.ref.okay
```

#### [`fof-username-request.forum.username_modals.request.submit_button`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.request.submit_button%22)

> Submit Request

```diff
+Enviar Pedido
```

#### [`fof-username-request.forum.username_modals.request.title`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.request.title%22)

> Request Username Change

```diff
+Pedir Alteração de Nome de Utilizador
```

#### [`fof-username-request.forum.username_modals.results.approved`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.results.approved%22)

> Your username change request has been approved

```diff
+O seu pedido de alteração de nome de utilizador foi aprovado
```

#### [`fof-username-request.forum.username_modals.results.dismiss_button`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.results.dismiss_button%22)

> =&gt; core.ref.okay

```diff
+=> core.ref.okay
```

#### [`fof-username-request.forum.username_modals.results.new_name`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.results.new_name%22)

> Your username has been successfully changed to: {name}

```diff
+Seu nome de utilizador foi alterado com sucesso para: {name}
```

#### [`fof-username-request.forum.username_modals.results.reason`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.results.reason%22)

> Reason for rejection: &lt;i&gt;"{reason}"&lt;/i&gt;.

```diff
+Motivo da rejeição: <i>"{reason}"</i>.
```

#### [`fof-username-request.forum.username_modals.results.rejected`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.results.rejected%22)

> Your username change request was rejected

```diff
+O seu pedido de alteração de nome de utilizador foi rejeitado
```

#### [`fof-username-request.forum.username_modals.results.resubmit`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.results.resubmit%22)

> At this time you may resubmit a new username change request from your account settings if you so choose to.

```diff
+Agora pode enviar um novo pedido de alteração de nome de utilizador nas definições da conta, se quiser.
```

#### [`fof-username-request.forum.username_modals.results.title`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.forum.username_modals.results.title%22)

> Username Change Request

```diff
+Pedido de Alteração de Nome de Utilizador
```

#### [`fof-username-request.ref.name_change_request`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.ref.name_change_request%22)

> Name Change Request

```diff
+Pedido de Alteração de Nome
```

#### [`fof-username-request.ref.name_change_requests`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.ref.name_change_requests%22)

> Name Change Requests

```diff
+Pedidos de Alteração de Nome
```

#### [`fof-username-request.ref.nickname_change_request`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.ref.nickname_change_request%22)

> Nickname Change Request

```diff
+Pedido de Alteração de Alcunha
```

#### [`fof-username-request.ref.nickname_change_requests`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.ref.nickname_change_requests%22)

> Nickname Change Requests

```diff
+Pedidos de Alteração de Alcunha
```

#### [`fof-username-request.ref.username_change_request`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.ref.username_change_request%22)

> Username Change Request

```diff
+Pedido de Alteração de Nome de Utilizador
```

#### [`fof-username-request.ref.username_change_requests`](https://weblate.rob006.net/translate/flarum2/fof-username-request/pt/?q=context%3A%3D%22fof-username-request.ref.username_change_requests%22)

> Username Change Requests

```diff
+Pedidos de Alteração de Nome de Utilizador
```


### `fof-webhooks` (missing)

#### [`fof-webhooks.actions.discussion.deleted`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.actions.discussion.deleted%22)

> Deleted discussion \`{1}\`

```diff
+Eliminou a discussão `{1}`
```

#### [`fof-webhooks.actions.discussion.hidden`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.actions.discussion.hidden%22)

> Hid discussion \`{1}\`

```diff
+Ocultou a discussão `{1}`
```

#### [`fof-webhooks.actions.discussion.renamed.description`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.actions.discussion.renamed.description%22)

> New title: {1}

```diff
+Novo título: {1}
```

#### [`fof-webhooks.actions.discussion.restored`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.actions.discussion.restored%22)

> Restored discussion \`{1}\`

```diff
+Restaurou a discussão `{1}`
```

#### [`fof-webhooks.actions.discussion.started`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.actions.discussion.started%22)

> Started discussion \`{1}\`

```diff
+Iniciou a discussão `{1}`
```

#### [`fof-webhooks.actions.group.created`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.actions.group.created%22)

> Created \`{1}\` group

```diff
+Criou o grupo `{1}`
```

#### [`fof-webhooks.actions.group.deleted`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.actions.group.deleted%22)

> Deleted \`{1}\` group

```diff
+Eliminou o grupo `{1}`
```

#### [`fof-webhooks.actions.group.renamed`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.actions.group.renamed%22)

> Renamed a group to \`{1}\`

```diff
+Renomeou um grupo para `{1}`
```

#### [`fof-webhooks.actions.post.approved`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.actions.post.approved%22)

> Approved post in \`{1}\`

```diff
+Aprovou uma publicação em `{1}`
```

#### [`fof-webhooks.actions.post.deleted`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.actions.post.deleted%22)

> Deleted post in \`{1}\`

```diff
+Eliminou uma publicação em `{1}`
```

#### [`fof-webhooks.actions.post.hidden`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.actions.post.hidden%22)

> Hid post in \`{1}\`

```diff
+Ocultou uma publicação em `{1}`
```

#### [`fof-webhooks.actions.post.posted`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.actions.post.posted%22)

> New post in \`{1}\`

```diff
+Novo publicação em `{1}`
```

#### [`fof-webhooks.actions.post.restored`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.actions.post.restored%22)

> Restored post in \`{1}\`

```diff
+Restaurou uma publicação em `{1}`
```

#### [`fof-webhooks.actions.post.revised`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.actions.post.revised%22)

> Edited post in \`{1}\`

```diff
+Editou uma publicação em `{1}`
```

#### [`fof-webhooks.actions.user.deleted`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.actions.user.deleted%22)

> Deleted user \`{1}\`

```diff
+Eliminou o utilizador `{1}`
```

#### [`fof-webhooks.actions.user.registered`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.actions.user.registered%22)

> New user registered

```diff
+Novo utilizador registado
```

#### [`fof-webhooks.actions.user.renamed.description`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.actions.user.renamed.description%22)

> New username: {1}

```diff
+Novo nome de utilizador: {1}
```

#### [`fof-webhooks.actions.user.renamed.title`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.actions.user.renamed.title%22)

> Changed username of \`{1}\`

```diff
+Alterou o nome de utilizador de `{1}`
```

#### [`fof-webhooks.adapters.errors.404`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.adapters.errors.404%22)

> Webhook Not Found

```diff
+Webhook Não Encontrado
```

#### [`fof-webhooks.admin.errors.service_not_found`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.errors.service_not_found%22)

> The service "{service}" cannot be found.

```diff
+O serviço "{service}" não foi encontrado.
```

#### [`fof-webhooks.admin.errors.tag_disabled`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.errors.tag_disabled%22)

> This webhook had a tag restriction configured. The Tags extension is disabled. The restriction will not apply. Make sure this is intended.

```diff
+Este webhook estava restrito a uma etiqueta, mas a extensão Tags está desativada. A restrição não será aplicada. Confirme se é isto que pretende.
```

#### [`fof-webhooks.admin.errors.tag_invalid`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.errors.tag_invalid%22)

> This webhook is restricted to an invalid tag. The restriction will not apply. Make sure this is intended.

```diff
+Este webhook está restrito a uma etiqueta inválida. A restrição não será aplicada. Confirme se é isto que pretende.
```

#### [`fof-webhooks.admin.errors.url_invalid`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.errors.url_invalid%22)

> URL is not valid for selected service.

```diff
+O endereço URL não é válido para o serviço selecionado.
```

#### [`fof-webhooks.admin.nav.desc`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.nav.desc%22)

> Customizable outgoing webhooks for your forum.

```diff
+Webhooks de saída personalizáveis para o seu fórum.
```

#### [`fof-webhooks.admin.settings.actions.flarum.approval.postwasapproved`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.actions.flarum.approval.postwasapproved%22)

> Post Approved

```diff
+Publicação Aprovado
```

#### [`fof-webhooks.admin.settings.actions.flarum.approval.title`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.actions.flarum.approval.title%22)

> Flarum Approval

```diff
+Aprovação do Flarum
```

#### [`fof-webhooks.admin.settings.actions.flarum.discussion.deleted`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.actions.flarum.discussion.deleted%22)

> =&gt; fof-webhooks.ref.deleted

```diff
+=> fof-webhooks.ref.deleted
```

#### [`fof-webhooks.admin.settings.actions.flarum.discussion.hidden`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.actions.flarum.discussion.hidden%22)

> =&gt; fof-webhooks.ref.hidden

```diff
+=> fof-webhooks.ref.hidden
```

#### [`fof-webhooks.admin.settings.actions.flarum.discussion.renamed`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.actions.flarum.discussion.renamed%22)

> =&gt; fof-webhooks.ref.renamed

```diff
+=> fof-webhooks.ref.renamed
```

#### [`fof-webhooks.admin.settings.actions.flarum.discussion.restored`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.actions.flarum.discussion.restored%22)

> =&gt; fof-webhooks.ref.restored

```diff
+=> fof-webhooks.ref.restored
```

#### [`fof-webhooks.admin.settings.actions.flarum.discussion.started`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.actions.flarum.discussion.started%22)

> Started

```diff
+Início
```

#### [`fof-webhooks.admin.settings.actions.flarum.discussion.title`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.actions.flarum.discussion.title%22)

> Flarum Discussion

```diff
+Discussão do Flarum
```

#### [`fof-webhooks.admin.settings.actions.flarum.group.created`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.actions.flarum.group.created%22)

> Created

```diff
+Criado
```

#### [`fof-webhooks.admin.settings.actions.flarum.group.deleted`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.actions.flarum.group.deleted%22)

> =&gt; fof-webhooks.ref.deleted

```diff
+=> fof-webhooks.ref.deleted
```

#### [`fof-webhooks.admin.settings.actions.flarum.group.renamed`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.actions.flarum.group.renamed%22)

> =&gt; fof-webhooks.ref.renamed

```diff
+=> fof-webhooks.ref.renamed
```

#### [`fof-webhooks.admin.settings.actions.flarum.group.title`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.actions.flarum.group.title%22)

> Flarum Group

```diff
+Grupo do Flarum
```

#### [`fof-webhooks.admin.settings.actions.flarum.post.deleted`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.actions.flarum.post.deleted%22)

> =&gt; fof-webhooks.ref.deleted

```diff
+=> fof-webhooks.ref.deleted
```

#### [`fof-webhooks.admin.settings.actions.flarum.post.hidden`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.actions.flarum.post.hidden%22)

> =&gt; fof-webhooks.ref.hidden

```diff
+=> fof-webhooks.ref.hidden
```

#### [`fof-webhooks.admin.settings.actions.flarum.post.posted`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.actions.flarum.post.posted%22)

> Posted

```diff
+Publicação
```

#### [`fof-webhooks.admin.settings.actions.flarum.post.restored`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.actions.flarum.post.restored%22)

> =&gt; fof-webhooks.ref.restored

```diff
+=> fof-webhooks.ref.restored
```

#### [`fof-webhooks.admin.settings.actions.flarum.post.revised`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.actions.flarum.post.revised%22)

> Edited

```diff
+Editado
```

#### [`fof-webhooks.admin.settings.actions.flarum.post.title`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.actions.flarum.post.title%22)

> Flarum Post

```diff
+Publicação do Flarum
```

#### [`fof-webhooks.admin.settings.actions.flarum.user.deleted`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.actions.flarum.user.deleted%22)

> =&gt; fof-webhooks.ref.deleted

```diff
+=> fof-webhooks.ref.deleted
```

#### [`fof-webhooks.admin.settings.actions.flarum.user.registered`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.actions.flarum.user.registered%22)

> Registered

```diff
+Registo
```

#### [`fof-webhooks.admin.settings.actions.flarum.user.renamed`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.actions.flarum.user.renamed%22)

> =&gt; fof-webhooks.ref.renamed

```diff
+=> fof-webhooks.ref.renamed
```

#### [`fof-webhooks.admin.settings.actions.flarum.user.title`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.actions.flarum.user.title%22)

> Flarum User

```diff
+Utilizador do Flarum
```

#### [`fof-webhooks.admin.settings.debug_help`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.debug_help%22)

> Add extra logs to the Flarum log file to debug issues with webhooks and/or events not working corectly.

```diff
+Adiciona registos extras ao ficheiro de registo do Flarum para depurar problemas com webhooks e/ou eventos que não funcionam corretamente.
```

#### [`fof-webhooks.admin.settings.debug_label`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.debug_label%22)

> Debug

```diff
+Depurar
```

#### [`fof-webhooks.admin.settings.help.disabled`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.help.disabled%22)

> This webhook is disabled because it doesn't have any events enabled.

```diff
+Este webhook está desativado porque não tem nenhum evento ativado.
```

#### [`fof-webhooks.admin.settings.help.general`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.help.general%22)

> Here you can add, edit, and remove webhooks from your forum.

```diff
+Aqui pode adicionar, editar e remover webhooks do seu fórum.
```

#### [`fof-webhooks.admin.settings.help.tags`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.help.tags%22)

> You can restrict webhooks to specific tags. If you select any tags, the webhook will only be fired if the event is triggered on a resource that has any of the selected tags.

```diff
+Pode restringir webhooks a etiquetas específicas. Se selecionar alguma etiqueta, o webhook só será disparado se o evento ocorrer num recurso que tenha alguma das etiquetas selecionadas.
```

#### [`fof-webhooks.admin.settings.help.url`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.help.url%22)

> The webhook's endpoint to be executed

```diff
+O endpoint do webhook a ser executado
```

#### [`fof-webhooks.admin.settings.item.tag_any_label`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.item.tag_any_label%22)

> Any Tag

```diff
+Qualquer Etiqueta
```

#### [`fof-webhooks.admin.settings.modal.description`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.modal.description%22)

> Here you modify what events the webhook is fired on.

```diff
+Escolha os eventos que acionam o webhook.
```

#### [`fof-webhooks.admin.settings.modal.events_label`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.modal.events_label%22)

> Events

```diff
+Eventos
```

#### [`fof-webhooks.admin.settings.modal.extra_text_help`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.modal.extra_text_help%22)

> Extra text to include in the sent webhook.

```diff
+Texto extra a incluir no webhook enviado.
```

#### [`fof-webhooks.admin.settings.modal.extra_text_label`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.modal.extra_text_label%22)

> Extra Text

```diff
+Texto Extra
```

#### [`fof-webhooks.admin.settings.modal.group_help`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.modal.group_help%22)

> Send resources that can be seen by this group

```diff
+Enviar recursos que este grupo pode ver
```

#### [`fof-webhooks.admin.settings.modal.group_label`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.modal.group_label%22)

> Group

```diff
+Grupo
```

#### [`fof-webhooks.admin.settings.modal.include_matching_tags_label`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.modal.include_matching_tags_label%22)

> Include matching tags -- for webhooks restricted to specific tags, show which ones the event matched

```diff
+Incluir etiquetas correspondentes -- em webhooks restritos a etiquetas específicas, mostra com quais o evento correspondeu
```

#### [`fof-webhooks.admin.settings.modal.max_post_content_length_help`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.modal.max_post_content_length_help%22)

> Set a number to limit the post content in all post-related events. Change to 0 or nothing to remove limit.

```diff
+Defina um número para limitar o conteúdo da publicação em todos os eventos relacionados a publicações. Use 0 ou deixe em branco para remover o limite.
```

#### [`fof-webhooks.admin.settings.modal.max_post_content_length_label`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.modal.max_post_content_length_label%22)

> Maximum Post Content Length

```diff
+Tamanho Máximo do Conteúdo da publicação
```

#### [`fof-webhooks.admin.settings.modal.name_help`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.modal.name_help%22)

> The name of the webhook. This will be used for things like the Discord username, Slack bot name, etc.

```diff
+O nome do webhook. Será usado em coisas como o nome de utilizador no Discord, o nome do bot no Slack etc.
```

#### [`fof-webhooks.admin.settings.modal.name_label`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.modal.name_label%22)

> Name

```diff
+Nome
```

#### [`fof-webhooks.admin.settings.modal.title`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.modal.title%22)

> Webhook Settings

```diff
+Definições do Webhook
```

#### [`fof-webhooks.admin.settings.modal.use_plain_text_label`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.modal.use_plain_text_label%22)

> Reduce amount of formatting in post content

```diff
+Reduzir a formatação no conteúdo da publicação
```

#### [`fof-webhooks.admin.settings.services.discord`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.services.discord%22)

> Discord

```diff
+Discord
```

#### [`fof-webhooks.admin.settings.services.microsoft-teams`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.services.microsoft-teams%22)

> Microsoft Teams

```diff
+Microsoft Teams
```

#### [`fof-webhooks.admin.settings.services.slack`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.admin.settings.services.slack%22)

> Slack

```diff
+Slack
```

#### [`fof-webhooks.ref.deleted`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.ref.deleted%22)

> Deleted

```diff
+Apagada
```

#### [`fof-webhooks.ref.hidden`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.ref.hidden%22)

> Hidden

```diff
+Escondido
```

#### [`fof-webhooks.ref.renamed`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.ref.renamed%22)

> Renamed

```diff
+Renomeação
```

#### [`fof-webhooks.ref.restored`](https://weblate.rob006.net/translate/flarum2/fof-webhooks/pt/?q=context%3A%3D%22fof-webhooks.ref.restored%22)

> Restored

```diff
+Restauração
```


### `huseyinfiliz-diff` (missing)

#### [`huseyinfiliz-diff.admin.permissions.deleteEditHistory`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.permissions.deleteEditHistory%22)

> Delete others edit history

```diff
+Eliminar histórico de edições de outros
```

#### [`huseyinfiliz-diff.admin.permissions.rollbackEditHistory`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.permissions.rollbackEditHistory%22)

> Rollback others edit history

```diff
+Repor histórico de edições de outros
```

#### [`huseyinfiliz-diff.admin.permissions.selfDeleteEditHistory`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.permissions.selfDeleteEditHistory%22)

> Delete own edit history

```diff
+Eliminar o próprio histórico de edições
```

#### [`huseyinfiliz-diff.admin.permissions.selfRollbackEditHistory`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.permissions.selfRollbackEditHistory%22)

> Rollback own edit history

```diff
+Repor o próprio histórico de edições
```

#### [`huseyinfiliz-diff.admin.permissions.viewEditHistory`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.permissions.viewEditHistory%22)

> View edit history

```diff
+Ver histórico de edições
```

#### [`huseyinfiliz-diff.admin.settings.archiveInfo`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.archiveInfo%22)

> Keep in mind that you can disable both options and run &lt;code&gt;php flarum diff:archive&lt;/code&gt; command to archive old revisions manually.

```diff
+Tenha em conta que pode desativar ambas as opções e executar o comando <code>php flarum diff:archive</code> para arquivar revisões antigas manualmente.
```

#### [`huseyinfiliz-diff.admin.settings.archiveOlds`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.archiveOlds%22)

> Archive old revisions

```diff
+Arquivar revisões antigas
```

#### [`huseyinfiliz-diff.admin.settings.archiveOldsInfo`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.archiveOldsInfo%22)

> If &lt;strong&gt;x ≥ A&lt;/strong&gt;, first &lt;strong&gt;y=mx+b&lt;/strong&gt; revisions for the post will be stored as merged &amp; compressed. The &lt;strong&gt;x&lt;/strong&gt; refers to post's revision count. Float values of &lt;strong&gt;y&lt;/strong&gt; will be rounded to the next lowest integer value.

```diff
+Se <strong>x ≥ A</strong>, as primeiras <strong>y=mx+b</strong> revisões da publicação serão guardadas unidas e comprimidas. O <strong>x</strong> refere-se ao número de revisões da publicação. Valores decimais de <strong>y</strong> serão arredondados para o número inteiro inferior mais próximo.
```

#### [`huseyinfiliz-diff.admin.settings.charLevel`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.charLevel%22)

> Char-level

```diff
+Por carácter
```

#### [`huseyinfiliz-diff.admin.settings.dbOptimisation`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.dbOptimisation%22)

> Database Optimisation

```diff
+Otimização da Base de Dados
```

#### [`huseyinfiliz-diff.admin.settings.detailLevel`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.detailLevel%22)

> Detail Level

```diff
+Nível de Detalhe
```

#### [`huseyinfiliz-diff.admin.settings.lineLevel`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.lineLevel%22)

> Line-level

```diff
+Por linha
```

#### [`huseyinfiliz-diff.admin.settings.mainPostOnly`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.mainPostOnly%22)

> Store main post's revisions only

```diff
+Guardar apenas as revisões da publicação principal
```

#### [`huseyinfiliz-diff.admin.settings.mergeThreshold`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.mergeThreshold%22)

> Merge Threshold for the Combined Renderer

```diff
+Limiar de Junção para o Renderizador Combinado
```

#### [`huseyinfiliz-diff.admin.settings.mergeThresholdHelp`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.mergeThresholdHelp%22)

> This determines whether a replace-type block should be merged or not depending on the content changed ratio, which values between 0 and 1.

```diff
+Determina se um bloco de substituição deve ser unido ou não consoante a proporção de conteúdo alterado, com valores entre 0 e 1.
```

#### [`huseyinfiliz-diff.admin.settings.neighborLines`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.neighborLines%22)

> Neighbor Lines

```diff
+Linhas Vizinhas
```

#### [`huseyinfiliz-diff.admin.settings.neighborLinesHelp`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.neighborLinesHelp%22)

> Specify the neighbor line count that you want to show.

```diff
+Especifique a quantidade de linhas vizinhas que pretende mostrar.
```

#### [`huseyinfiliz-diff.admin.settings.noneLevel`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.noneLevel%22)

> None-level

```diff
+Sem detalhe
```

#### [`huseyinfiliz-diff.admin.settings.onlyUnsigned`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.onlyUnsigned%22)

> Only &lt;strong&gt;unsigned integers&lt;/strong&gt; are allowed!

```diff
+Apenas são permitidos <strong>números inteiros sem sinal</strong>!
```

#### [`huseyinfiliz-diff.admin.settings.separateBlock`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.separateBlock%22)

> Show a separator between different diff hunks in HTML renderers

```diff
+Mostrar um separador entre diferentes blocos de diferenças nos renderizadores HTML
```

#### [`huseyinfiliz-diff.admin.settings.textFormatting`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.textFormatting%22)

> Enable text formatting for previews

```diff
+Ativar formatação de texto nas pré-visualizações
```

#### [`huseyinfiliz-diff.admin.settings.title`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.title%22)

> Diff Settings

```diff
+Definições do Diff
```

#### [`huseyinfiliz-diff.admin.settings.useCrons`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.useCrons%22)

> Use crons to archive old revisions

```diff
+Utilizar cron para arquivar revisões antigas
```

#### [`huseyinfiliz-diff.admin.settings.useCronsHelp`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.useCronsHelp%22)

> You must add Cron entry to your server to make this option work. It'll work weekly on sundays at 02:00 AM. If you disable this option and enable above, all of the post's revisions will be scanned for archiving when the related post is revised.

```diff
+Tem de adicionar uma entrada Cron ao seu servidor para esta opção funcionar. Será executada semanalmente aos domingos às 02:00. Se desativar esta opção e ativar a anterior, todas as revisões da publicação serão analisadas para arquivamento quando a respetiva publicação for revista.
```

#### [`huseyinfiliz-diff.admin.settings.usePoint`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.usePoint%22)

> Use &lt;strong&gt;point&lt;/strong&gt; as decimal seperator for float values.

```diff
+Utilize o <strong>ponto</strong> como separador decimal para valores decimais.
```

#### [`huseyinfiliz-diff.admin.settings.wordLevel`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.admin.settings.wordLevel%22)

> Word-level

```diff
+Por palavra
```

#### [`huseyinfiliz-diff.forum.confirmDelete`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.confirmDelete%22)

> Are you sure you want to delete this edit's contents from the history?

```diff
+Tem a certeza de que pretende eliminar o conteúdo desta edição do histórico?
```

#### [`huseyinfiliz-diff.forum.confirmRollback`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.confirmRollback%22)

> Are you sure you want to change your current post?

```diff
+Tem a certeza de que pretende alterar a sua publicação atual?
```

#### [`huseyinfiliz-diff.forum.createdInfo`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.createdInfo%22)

> {username} created {ago}

```diff
+{username} criou {ago}
```

#### [`huseyinfiliz-diff.forum.deleteButton`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.deleteButton%22)

> =&gt; core.forum.post\_controls.delete\_button

```diff
+=> core.forum.post_controls.delete_button
```

#### [`huseyinfiliz-diff.forum.deleteErrorMessage`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.deleteErrorMessage%22)

> Deletion of edit's contents failed.

```diff
+Falha ao eliminar o conteúdo da edição.
```

#### [`huseyinfiliz-diff.forum.deleteSuccessMessage`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.deleteSuccessMessage%22)

> Edit's contents were deleted.

```diff
+O conteúdo da edição foi eliminado.
```

#### [`huseyinfiliz-diff.forum.deletedInfo`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.deletedInfo%22)

> {username} deleted this content {ago}

```diff
+{username} eliminou este conteúdo {ago}
```

#### [`huseyinfiliz-diff.forum.deletedText`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.deletedText%22)

> (deleted)

```diff
+(eliminada)
```

#### [`huseyinfiliz-diff.forum.differences.currentContent`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.differences.currentContent%22)

> =&gt; huseyinfiliz-diff.ref.currentContent

```diff
+=> huseyinfiliz-diff.ref.currentContent
```

#### [`huseyinfiliz-diff.forum.differences.originalContent`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.differences.originalContent%22)

> =&gt; huseyinfiliz-diff.ref.originalContent

```diff
+=> huseyinfiliz-diff.ref.originalContent
```

#### [`huseyinfiliz-diff.forum.differences.revisionWithNumber`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.differences.revisionWithNumber%22)

> =&gt; huseyinfiliz-diff.ref.revisionWithNumber

```diff
+=> huseyinfiliz-diff.ref.revisionWithNumber
```

#### [`huseyinfiliz-diff.forum.differences.sentence`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.differences.sentence%22)

> You're viewing differences between {old} and {new}

```diff
+Está a ver as diferenças entre {old} e {new}
```

#### [`huseyinfiliz-diff.forum.editedInfo`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.editedInfo%22)

> =&gt; core.forum.post.edited\_tooltip

```diff
+=> core.forum.post.edited_tooltip
```

#### [`huseyinfiliz-diff.forum.editedText`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.editedText%22)

> =&gt; core.forum.post.edited\_text

```diff
+=> core.forum.post.edited_text
```

#### [`huseyinfiliz-diff.forum.emptyText`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.emptyText%22)

> No Revisions

```diff
+Sem Revisões
```

#### [`huseyinfiliz-diff.forum.noDiff`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.noDiff%22)

> No differences found between these two contents.

```diff
+Não foram encontradas diferenças entre estes dois conteúdos.
```

#### [`huseyinfiliz-diff.forum.optionsButton`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.optionsButton%22)

> Options

```diff
+Opções
```

#### [`huseyinfiliz-diff.forum.previewMode.currentContent`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.previewMode.currentContent%22)

> =&gt; huseyinfiliz-diff.ref.currentContent

```diff
+=> huseyinfiliz-diff.ref.currentContent
```

#### [`huseyinfiliz-diff.forum.previewMode.originalContent`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.previewMode.originalContent%22)

> =&gt; huseyinfiliz-diff.ref.originalContent

```diff
+=> huseyinfiliz-diff.ref.originalContent
```

#### [`huseyinfiliz-diff.forum.previewMode.revisionWithNumber`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.previewMode.revisionWithNumber%22)

> =&gt; huseyinfiliz-diff.ref.revisionWithNumber

```diff
+=> huseyinfiliz-diff.ref.revisionWithNumber
```

#### [`huseyinfiliz-diff.forum.previewMode.sentence`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.previewMode.sentence%22)

> You're previewing {content}

```diff
+Está a pré-visualizar {content}
```

#### [`huseyinfiliz-diff.forum.revertChangesButton`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.revertChangesButton%22)

> Revert Changes

```diff
+Reverter Alterações
```

#### [`huseyinfiliz-diff.forum.revisionInfo`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.revisionInfo%22)

> Edited {revisionCount, plural, one {{revisionCount} time} other {{revisionCount} times}}, newest at the top

```diff
+Editado {revisionCount, plural, one {{revisionCount} vez} other {{revisionCount} vezes}}, mais recente no topo
```

#### [`huseyinfiliz-diff.forum.revisions`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.revisions%22)

> {revisionCount, plural, one {{revisionCount} revision} other {{revisionCount} revisions}}

```diff
+{revisionCount, plural, one {{revisionCount} revisão} other {{revisionCount} revisões}}
```

#### [`huseyinfiliz-diff.forum.rollbackButton`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.rollbackButton%22)

> Rollback to Revision {number}

```diff
+Repor para a Revisão {number}
```

#### [`huseyinfiliz-diff.forum.rollbackErrorMessage`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.rollbackErrorMessage%22)

> Reverting of changes failed.

```diff
+Falha ao reverter as alterações.
```

#### [`huseyinfiliz-diff.forum.rollbackSuccessMessage`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.rollbackSuccessMessage%22)

> Your changes were reverted.

```diff
+As suas alterações foram revertidas.
```

#### [`huseyinfiliz-diff.forum.rollbackToOriginalButton`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.rollbackToOriginalButton%22)

> Rollback to Original

```diff
+Repor para o Original
```

#### [`huseyinfiliz-diff.forum.tooltips.combined`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.tooltips.combined%22)

> Combined

```diff
+Combinado
```

#### [`huseyinfiliz-diff.forum.tooltips.inline`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.tooltips.inline%22)

> Line by Line

```diff
+Linha a Linha
```

#### [`huseyinfiliz-diff.forum.tooltips.mostRecent`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.tooltips.mostRecent%22)

> most recent

```diff
+mais recente
```

#### [`huseyinfiliz-diff.forum.tooltips.originalContent`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.tooltips.originalContent%22)

> =&gt; huseyinfiliz-diff.ref.originalContent

```diff
+=> huseyinfiliz-diff.ref.originalContent
```

#### [`huseyinfiliz-diff.forum.tooltips.preview`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.tooltips.preview%22)

> =&gt; core.forum.composer.preview\_tooltip

```diff
+=> core.forum.composer.preview_tooltip
```

#### [`huseyinfiliz-diff.forum.tooltips.revisionWithNumber`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.tooltips.revisionWithNumber%22)

> =&gt; huseyinfiliz-diff.ref.revisionWithNumber

```diff
+=> huseyinfiliz-diff.ref.revisionWithNumber
```

#### [`huseyinfiliz-diff.forum.tooltips.sideBySide`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.forum.tooltips.sideBySide%22)

> Side by Side

```diff
+Lado a Lado
```

#### [`huseyinfiliz-diff.ref.currentContent`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.ref.currentContent%22)

> current content

```diff
+conteúdo atual
```

#### [`huseyinfiliz-diff.ref.originalContent`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.ref.originalContent%22)

> original content

```diff
+conteúdo original
```

#### [`huseyinfiliz-diff.ref.revisionWithNumber`](https://weblate.rob006.net/translate/flarum2/huseyinfiliz-diff/pt/?q=context%3A%3D%22huseyinfiliz-diff.ref.revisionWithNumber%22)

> revision {number}

```diff
+revisão {number}
```


### `ianm-follow-users` (missing)

#### [`flarum-gdpr.lib.data.followuser.anonymize_description`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.followuser.anonymize_description%22)

> =&gt; flarum-gdpr.lib.data.followuser.delete\_description

```diff
+=> flarum-gdpr.lib.data.followuser.delete_description
```

#### [`flarum-gdpr.lib.data.followuser.delete_description`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.followuser.delete_description%22)

> Deletes all data related to following users.

```diff
+Elimina todos os dados relacionados com o seguimento de utilizadores.
```

#### [`flarum-gdpr.lib.data.followuser.export_description`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.followuser.export_description%22)

> Exports details of users followed and users following.

```diff
+Exporta informações sobre os utilizadores que segue e os seus seguidores.
```

#### [`ianm-follow-users.admin.permissions.be_followed_label`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.admin.permissions.be_followed_label%22)

> Allow users to follow

```diff
+Permitir que os utilizadores sigam outros utilizadores
```

#### [`ianm-follow-users.admin.settings.button-on-profile-label`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.admin.settings.button-on-profile-label%22)

> Show the Follow button directly on the user profile header

```diff
+Mostrar o botão Seguir no cabeçalho do perfil
```

#### [`ianm-follow-users.admin.settings.stats-on-profile-label`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.admin.settings.stats-on-profile-label%22)

> Show follower and following counts on user profiles

```diff
+Mostrar o número de seguidores e de utilizadores seguidos nos perfis
```

#### [`ianm-follow-users.forum.badge.label.follow`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.badge.label.follow%22)

> Following discussions

```diff
+A seguir discussões
```

#### [`ianm-follow-users.forum.badge.label.lurk`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.badge.label.lurk%22)

> Following all

```diff
+A seguir toda a atividade
```

#### [`ianm-follow-users.forum.filter.following`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.filter.following%22)

> Followed users

```diff
+Utilizadores seguidos
```

#### [`ianm-follow-users.forum.followed`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.followed%22)

> Followed

```diff
+A seguir
```

#### [`ianm-follow-users.forum.followers`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.followers%22)

> {count, plural, one {Follower} other {Followers}}

```diff
+{count, plural, one {Seguidor} other {Seguidores}}
```

#### [`ianm-follow-users.forum.followers_link`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.followers_link%22)

> Followers

```diff
+Seguidores
```

#### [`ianm-follow-users.forum.index.follow_tag_button`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.index.follow_tag_button%22)

> =&gt; ianm-follow-users.lib.follow

```diff
+=> ianm-follow-users.lib.follow
```

#### [`ianm-follow-users.forum.index.unfollow_tag_button`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.index.unfollow_tag_button%22)

> =&gt; ianm-follow-users.lib.change\_follow\_type

```diff
+=> ianm-follow-users.lib.change_follow_type
```

#### [`ianm-follow-users.forum.modals.select_follow_level.cancel_btn`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.modals.select_follow_level.cancel_btn%22)

> Cancel

```diff
+Cancelar
```

#### [`ianm-follow-users.forum.modals.select_follow_level.description`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.modals.select_follow_level.description%22)

> Choose how you'd like to follow &lt;em&gt;{username}&lt;/em&gt;.

```diff
+Escolha como pretende seguir <em>{username}</em>.
```

#### [`ianm-follow-users.forum.modals.select_follow_level.follow_levels_heading`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.modals.select_follow_level.follow_levels_heading%22)

> Follow levels

```diff
+Níveis de seguimento
```

#### [`ianm-follow-users.forum.modals.select_follow_level.follow_select_label`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.modals.select_follow_level.follow_select_label%22)

> Follow type

```diff
+Tipo de seguimento
```

#### [`ianm-follow-users.forum.modals.select_follow_level.no_user_attr_provided_err`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.modals.select_follow_level.no_user_attr_provided_err%22)

> Uh oh, something went wrong while opening this modal.

```diff
+Ocorreu um erro ao abrir esta janela.
```

#### [`ianm-follow-users.forum.modals.select_follow_level.no_user_attr_provided_err_debug`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.modals.select_follow_level.no_user_attr_provided_err_debug%22)

> No \`user\` attribute was passed to the SelectFollowUserLevel modal when created. Modal cannot be rendered.

```diff
+O atributo user não foi fornecido na criação da janela SelectFollowUserLevel. Não é possível apresentar a janela.
```

#### [`ianm-follow-users.forum.modals.select_follow_level.save_btn`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.modals.select_follow_level.save_btn%22)

> Save

```diff
+Guardar
```

#### [`ianm-follow-users.forum.modals.select_follow_level.title`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.modals.select_follow_level.title%22)

> Select follow level for {username}

```diff
+Selecionar o nível de seguimento de {username}
```

#### [`ianm-follow-users.forum.notifications.new_discussion_text`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.notifications.new_discussion_text%22)

> {username} started

```diff
+{username} começou
```

#### [`ianm-follow-users.forum.notifications.new_follower_text`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.notifications.new_follower_text%22)

> {username} followed you

```diff
+{username} começou a segui-lo
```

#### [`ianm-follow-users.forum.notifications.new_post_text`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.notifications.new_post_text%22)

> {username} posted in a discussion

```diff
+{username} publicou numa discussão
```

#### [`ianm-follow-users.forum.notifications.new_unfollower_text`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.notifications.new_unfollower_text%22)

> {username} stopped following you

```diff
+{username} deixou de o seguir
```

#### [`ianm-follow-users.forum.profile_link`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.profile_link%22)

> =&gt; ianm-follow-users.lib.following\_link

```diff
+=> ianm-follow-users.lib.following_link
```

#### [`ianm-follow-users.forum.profile_page.no_followers`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.profile_page.no_followers%22)

> It looks like you have no followers yet.

```diff
+Ainda não tem seguidores.
```

#### [`ianm-follow-users.forum.profile_page.no_following`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.profile_page.no_following%22)

> It looks like you're not following anyone.

```diff
+Ainda não segue ninguém.
```

#### [`ianm-follow-users.forum.settings.block_follow`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.settings.block_follow%22)

> Prevent users from following me

```diff
+Impedir que outros utilizadores me sigam
```

#### [`ianm-follow-users.forum.settings.notify_new_discussion_label`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.settings.notify_new_discussion_label%22)

> Someone I'm following starts a discussion

```diff
+Alguém que sigo inicia uma discussão
```

#### [`ianm-follow-users.forum.settings.notify_new_follower_label`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.settings.notify_new_follower_label%22)

> Someone follows me

```diff
+Alguém me segue
```

#### [`ianm-follow-users.forum.settings.notify_new_post_label`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.settings.notify_new_post_label%22)

> Someone I'm following posts in an existing discussion

```diff
+Alguém que sigo publica numa discussão existente
```

#### [`ianm-follow-users.forum.settings.notify_new_unfollower_label`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.settings.notify_new_unfollower_label%22)

> Someone stops following me

```diff
+Alguém deixa de me seguir
```

#### [`ianm-follow-users.forum.user_controls.change_button`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.user_controls.change_button%22)

> =&gt; ianm-follow-users.lib.change\_follow\_type

```diff
+=> ianm-follow-users.lib.change_follow_type
```

#### [`ianm-follow-users.forum.user_controls.follow_button`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.user_controls.follow_button%22)

> =&gt; ianm-follow-users.lib.follow

```diff
+=> ianm-follow-users.lib.follow
```

#### [`ianm-follow-users.forum.user_controls.unfollow_button`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.forum.user_controls.unfollow_button%22)

> =&gt; ianm-follow-users.lib.unfollow

```diff
+=> ianm-follow-users.lib.unfollow
```

#### [`ianm-follow-users.lib.change_follow_type`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.lib.change_follow_type%22)

> Change follow type

```diff
+Alterar tipo de seguimento
```

#### [`ianm-follow-users.lib.follow`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.lib.follow%22)

> Follow

```diff
+Seguir
```

#### [`ianm-follow-users.lib.follow_levels.follow.description`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.lib.follow_levels.follow.description%22)

> Receive notifications when &lt;em&gt;{username}&lt;/em&gt; starts new a new discussion.
>

```diff
+Receber notificações quando <em>{username}</em> iniciar uma nova discussão.
+
```

#### [`ianm-follow-users.lib.follow_levels.follow.name`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.lib.follow_levels.follow.name%22)

> Follow discussions

```diff
+Seguir discussões
```

#### [`ianm-follow-users.lib.follow_levels.lurk.description`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.lib.follow_levels.lurk.description%22)

> Receive notifications when &lt;em&gt;{username}&lt;/em&gt; starts a new discussion or posts within any discussion.
>

```diff
+Receber notificações quando <em>{username}</em> iniciar uma discussão ou publicar numa discussão.
+
```

#### [`ianm-follow-users.lib.follow_levels.lurk.name`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.lib.follow_levels.lurk.name%22)

> Follow all

```diff
+Seguir toda a atividade
```

#### [`ianm-follow-users.lib.follow_levels.unfollow.description`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.lib.follow_levels.unfollow.description%22)

> Don't receive any notifications for &lt;em&gt;{username}&lt;/em&gt;'s activity.
>

```diff
+Não receber notificações sobre a atividade de <em>{username}</em>.
+
```

#### [`ianm-follow-users.lib.follow_levels.unfollow.name`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.lib.follow_levels.unfollow.name%22)

> Don't follow

```diff
+Não seguir
```

#### [`ianm-follow-users.lib.following_link`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.lib.following_link%22)

> Followed Users

```diff
+Utilizadores seguidos
```

#### [`ianm-follow-users.lib.unfollow`](https://weblate.rob006.net/translate/flarum2/ianm-follow-users/pt/?q=context%3A%3D%22ianm-follow-users.lib.unfollow%22)

> Unfollow

```diff
+Deixar de seguir
```


### `ianm-html-head` (missing)

#### [`ianm-html-head.admin.create_button`](https://weblate.rob006.net/translate/flarum2/ianm-html-head/pt/?q=context%3A%3D%22ianm-html-head.admin.create_button%22)

> Create

```diff
+Criar
```

#### [`ianm-html-head.admin.modal.description_label`](https://weblate.rob006.net/translate/flarum2/ianm-html-head/pt/?q=context%3A%3D%22ianm-html-head.admin.modal.description_label%22)

> Description

```diff
+Descrição
```

#### [`ianm-html-head.admin.modal.save_button`](https://weblate.rob006.net/translate/flarum2/ianm-html-head/pt/?q=context%3A%3D%22ianm-html-head.admin.modal.save_button%22)

> Save

```diff
+Guardar
```

#### [`ianm-html-head.admin.table.active_label`](https://weblate.rob006.net/translate/flarum2/ianm-html-head/pt/?q=context%3A%3D%22ianm-html-head.admin.table.active_label%22)

> Active

```diff
+Ativo
```

#### [`ianm-html-head.admin.table.delete_button`](https://weblate.rob006.net/translate/flarum2/ianm-html-head/pt/?q=context%3A%3D%22ianm-html-head.admin.table.delete_button%22)

> Delete

```diff
+Eliminar
```

#### [`ianm-html-head.admin.table.description_label`](https://weblate.rob006.net/translate/flarum2/ianm-html-head/pt/?q=context%3A%3D%22ianm-html-head.admin.table.description_label%22)

> Description

```diff
+Descrição
```

#### [`ianm-html-head.admin.table.edit_button`](https://weblate.rob006.net/translate/flarum2/ianm-html-head/pt/?q=context%3A%3D%22ianm-html-head.admin.table.edit_button%22)

> Edit

```diff
+Editar
```


### `ianm-twofactor` (missing)

#### [`flarum-gdpr.lib.data.twofactordata.delete_description`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22flarum-gdpr.lib.data.twofactordata.delete_description%22)

> Deletes all data related to 2FA.

```diff
+Elimina todos os dados relacionados com a 2FA.
```

#### [`ianm-twofactor.admin.edit_group.2fa_help`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.admin.edit_group.2fa_help%22)

> Require members of this group to enable Two-Factor Authentication (2FA) for their account.

```diff
+Obriga os membros deste grupo a ativar a autenticação de dois fatores (2FA) nas respetivas contas.
```

#### [`ianm-twofactor.admin.edit_group.2fa_label`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.admin.edit_group.2fa_label%22)

> 2FA required

```diff
+2FA obrigatória
```

#### [`ianm-twofactor.admin.edit_group.admin_2fa_help`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.admin.edit_group.admin_2fa_help%22)

> {adminName} members must always have 2FA enabled.

```diff
+Os membros de {adminName} têm de manter a 2FA ativa.
```

#### [`ianm-twofactor.admin.permissions.manage_others_label`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.admin.permissions.manage_others_label%22)

> Manage 2FA for other users

```diff
+Gerir a 2FA de outros utilizadores
```

#### [`ianm-twofactor.admin.permissions.see_two_factor_status_label`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.admin.permissions.see_two_factor_status_label%22)

> View 2FA status of other users

```diff
+Ver o estado da 2FA de outros utilizadores
```

#### [`ianm-twofactor.admin.settings.forum_logo_qr`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.admin.settings.forum_logo_qr%22)

> Embed Forum Logo on QR Code

```diff
+Incluir o logótipo do fórum no código QR
```

#### [`ianm-twofactor.admin.settings.forum_logo_qr_help`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.admin.settings.forum_logo_qr_help%22)

> Embed the forum logo on the QR code displayed when enabling 2FA. This may help users identify the correct QR code to scan.

```diff
+Inclui o logótipo do fórum no código QR apresentado ao ativar a 2FA. Pode ajudar os utilizadores a identificar o código QR a ler.
```

#### [`ianm-twofactor.admin.settings.forum_logo_qr_width`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.admin.settings.forum_logo_qr_width%22)

> Forum Logo QR Code Width

```diff
+Largura do logótipo do fórum no código QR
```

#### [`ianm-twofactor.admin.settings.forum_logo_qr_width_help`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.admin.settings.forum_logo_qr_width_help%22)

> The width of the forum logo embedded on the QR code displayed when enabling 2FA. Max 200.

```diff
+Largura do logótipo inserido no código QR apresentado ao ativar a 2FA. Máximo de 200.
```

#### [`ianm-twofactor.admin.settings.groups.help`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.admin.settings.groups.help%22)

> Require members of these groups to enable Two-Factor Authentication (2FA) for their account. A user in a required group cannot disable 2FA.

```diff
+Obriga os membros destes grupos a ativar a autenticação de dois fatores (2FA) nas respetivas contas. Os membros de um grupo com 2FA obrigatória não a podem desativar.
```

#### [`ianm-twofactor.admin.settings.groups.title`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.admin.settings.groups.title%22)

> 2FA Required Groups

```diff
+Grupos com 2FA obrigatória
```

#### [`ianm-twofactor.admin.settings.logo_qr`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.admin.settings.logo_qr%22)

> Logo on QR Code

```diff
+Logótipo no código QR
```

#### [`ianm-twofactor.admin.settings.logo_qr_help`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.admin.settings.logo_qr_help%22)

> If logo has been uploaded, this logo will be embedded on the QR code. Leave blank to use the forum logo.

```diff
+Se carregar um logótipo, este será inserido no código QR. Deixe em branco para usar o logótipo do fórum.
```

#### [`ianm-twofactor.email.status_type.disabled`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.email.status_type.disabled%22)

> disabled

```diff
+desativada
```

#### [`ianm-twofactor.email.status_type.enabled`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.email.status_type.enabled%22)

> enabled

```diff
+ativada
```

#### [`ianm-twofactor.email.subject.status_changed`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.email.subject.status_changed%22)

> Two-Factor Authentication {type} for your account

```diff
+Autenticação de dois fatores {type} na sua conta
```

#### [`ianm-twofactor.forum.log_in.two_factor_placeholder`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.log_in.two_factor_placeholder%22)

> 2FA Token, e.g., 123456

```diff
+Código de 2FA, por exemplo, 123456
```

#### [`ianm-twofactor.forum.log_in.two_factor_required_message`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.log_in.two_factor_required_message%22)

> A valid 2FA token is required to continue.

```diff
+É necessário um código de 2FA válido para continuar.
```

#### [`ianm-twofactor.forum.security.backup_codes`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.backup_codes%22)

> Your Backup Codes

```diff
+Os seus códigos de recuperação
```

#### [`ianm-twofactor.forum.security.backup_codes_instruction`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.backup_codes_instruction%22)

> Please save these codes in a secure place. They can be used to access your account if you lose your primary authentication method. They will not be displayed again.

```diff
+Guarde estes códigos num local seguro. Pode usá-los para aceder à sua conta se perder o método de autenticação principal. Os códigos não voltarão a ser apresentados.
```

#### [`ianm-twofactor.forum.security.backup_codes_remaining`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.backup_codes_remaining%22)

> Backup Codes Remaining:

```diff
+Códigos de recuperação restantes:
```

#### [`ianm-twofactor.forum.security.cancel_button`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.cancel_button%22)

> Cancel

```diff
+Cancelar
```

#### [`ianm-twofactor.forum.security.cannot_disable`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.cannot_disable%22)

> The current configuration dictates that you cannot disable Two-Factor Authentication.

```diff
+As definições atuais impedem a desativação da autenticação de dois fatores.
```

#### [`ianm-twofactor.forum.security.cannot_disable_tooltip`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.cannot_disable_tooltip%22)

> Cannot disable 2FA

```diff
+Não é possível desativar a 2FA
```

#### [`ianm-twofactor.forum.security.change_device_button`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.change_device_button%22)

> Change Device

```diff
+Alterar dispositivo
```

#### [`ianm-twofactor.forum.security.change_device_description`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.change_device_description%22)

> Move 2FA to a new device

```diff
+Transferir a 2FA para um novo dispositivo
```

#### [`ianm-twofactor.forum.security.change_device_heading`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.change_device_heading%22)

> Change Authentication Device

```diff
+Alterar o dispositivo de autenticação
```

#### [`ianm-twofactor.forum.security.change_device_title`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.change_device_title%22)

> Change Device

```diff
+Alterar dispositivo
```

#### [`ianm-twofactor.forum.security.confirm_disable_2fa_text`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.confirm_disable_2fa_text%22)

> Are you sure you want to disable Two-Factor Authentication?

```diff
+Tem a certeza de que pretende desativar a autenticação de dois fatores?
```

#### [`ianm-twofactor.forum.security.confirm_disable_2fa_text_other_user`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.confirm_disable_2fa_text_other_user%22)

> Are you sure you want to disable Two-Factor Authentication for {username}? This will remove all backup codes and disable 2FA for their account.

```diff
+Tem a certeza de que pretende desativar a autenticação de dois fatores de {username}? Todos os códigos de recuperação serão eliminados e a 2FA será desativada nessa conta.
```

#### [`ianm-twofactor.forum.security.confirm_disable_2fa_title`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.confirm_disable_2fa_title%22)

> Confirm Disabling Two-Factor Authentication

```diff
+Confirmar a desativação da autenticação de dois fatores
```

#### [`ianm-twofactor.forum.security.continue_button`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.continue_button%22)

> Continue

```diff
+Continuar
```

#### [`ianm-twofactor.forum.security.device_changed_confirmation`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.device_changed_confirmation%22)

> Your authentication device has been successfully changed.

```diff
+O seu dispositivo de autenticação foi alterado.
```

#### [`ianm-twofactor.forum.security.disable_2fa_button`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.disable_2fa_button%22)

> Disable 2FA

```diff
+Desativar 2FA
```

#### [`ianm-twofactor.forum.security.enable_2fa_button`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.enable_2fa_button%22)

> Enable 2FA

```diff
+Ativar 2FA
```

#### [`ianm-twofactor.forum.security.enable_2fa_modal_text`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.enable_2fa_modal_text%22)

> Scan the QR code below with your authentication app, then enter the provided token to enable Two-Factor Authentication.

```diff
+Leia o código QR abaixo com a sua aplicação de autenticação e introduza o código fornecido para ativar a autenticação de dois fatores.
```

#### [`ianm-twofactor.forum.security.enter_current_token`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.enter_current_token%22)

> Enter token from current device

```diff
+Introduzir o código do dispositivo atual
```

#### [`ianm-twofactor.forum.security.enter_new_token`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.enter_new_token%22)

> Enter token from new device

```diff
+Introduzir novo código
```

#### [`ianm-twofactor.forum.security.enter_token`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.enter_token%22)

> Enter Token

```diff
+Introduzir código
```

#### [`ianm-twofactor.forum.security.loading_qr`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.loading_qr%22)

> Loading QR Code...

```diff
+A carregar o código QR...
```

#### [`ianm-twofactor.forum.security.manual_entry_instruction`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.manual_entry_instruction%22)

> Enter the provided code into your authentication app, then enter the generated token to enable Two-Factor Authentication.

```diff
+Introduza o código apresentado na sua aplicação de autenticação e, em seguida, introduza o código gerado para ativar a autenticação de dois fatores.
```

#### [`ianm-twofactor.forum.security.manual_tab`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.manual_tab%22)

> Manual Setup

```diff
+Configuração manual
```

#### [`ianm-twofactor.forum.security.new_backup_codes`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.new_backup_codes%22)

> Your New Backup Codes

```diff
+Os seus novos códigos de recuperação
```

#### [`ianm-twofactor.forum.security.ok_button`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.ok_button%22)

> Ok

```diff
+OK
```

#### [`ianm-twofactor.forum.security.qr_code_alt`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.qr_code_alt%22)

> QR Code for Two-Factor Authentication

```diff
+Código QR para autenticação de dois fatores
```

#### [`ianm-twofactor.forum.security.qr_tab`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.qr_tab%22)

> Scan QR Code

```diff
+Ler código QR
```

#### [`ianm-twofactor.forum.security.saved_backup_codes_button`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.saved_backup_codes_button%22)

> I've saved these codes

```diff
+Já guardei estes códigos
```

#### [`ianm-twofactor.forum.security.scan_new_device_qr`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.scan_new_device_qr%22)

> Scan this QR code with your new authentication device.

```diff
+Leia este código QR com o novo dispositivo de autenticação.
```

#### [`ianm-twofactor.forum.security.scan_qr_instruction`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.scan_qr_instruction%22)

> Scan the QR code above with your authentication app, then enter the provided token to enable Two-Factor Authentication.

```diff
+Leia o código QR acima com a sua aplicação de autenticação e introduza o código fornecido para ativar a autenticação de dois fatores.
```

#### [`ianm-twofactor.forum.security.two_factor_apps`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.two_factor_apps%22)

> Apps such as {google}, {authy}, {microsoft}, and more are available for free.

```diff
+Aplicações como {google}, {authy} e {microsoft} estão disponíveis gratuitamente.
```

#### [`ianm-twofactor.forum.security.two_factor_disabled`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.two_factor_disabled%22)

> 2FA is disabled on this account.

```diff
+A 2FA está desativada nesta conta.
```

#### [`ianm-twofactor.forum.security.two_factor_enabled`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.two_factor_enabled%22)

> 2FA is enabled on this account.

```diff
+A 2FA está ativa nesta conta.
```

#### [`ianm-twofactor.forum.security.two_factor_enabled_confirmation`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.two_factor_enabled_confirmation%22)

> Two-Factor Authentication has been successfully enabled for your account.

```diff
+A autenticação de dois fatores foi ativada na sua conta.
```

#### [`ianm-twofactor.forum.security.two_factor_heading`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.two_factor_heading%22)

> 2FA

```diff
+2FA
```

#### [`ianm-twofactor.forum.security.two_factor_help`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.two_factor_help%22)

> Two-Factor Authentication (2FA) provides an extra layer of security to your account. Once enabled, in addition to your password, you'll be required to enter a token from your authentication app when logging in or carrying out certain other actions. This ensures your account remains secure, even if your password is compromised, as attackers would also need a code (which changes every 30 seconds) to access your account.

```diff
+A autenticação de dois fatores (2FA) protege melhor a sua conta. Depois de a ativar, ao iniciar sessão ou efetuar determinadas ações, terá de introduzir um código da aplicação de autenticação, além da palavra-passe. Mesmo que alguém descubra a sua palavra-passe, também precisará desse código, que muda a cada 30 segundos, para aceder à sua conta.
```

#### [`ianm-twofactor.forum.security.two_factor_title`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.two_factor_title%22)

> Status:

```diff
+Estado:
```

#### [`ianm-twofactor.forum.security.verify_button`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.verify_button%22)

> Verify

```diff
+Verificar
```

#### [`ianm-twofactor.forum.security.verify_current_device_message`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.verify_current_device_message%22)

> Please enter a token from your current authentication device to verify your identity.

```diff
+Introduza um código do dispositivo de autenticação atual para confirmar a sua identidade.
```

#### [`ianm-twofactor.forum.security.verify_new_device_message`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.security.verify_new_device_message%22)

> Now enter a token from your new device to complete the change.

```diff
+Introduza agora um código do novo dispositivo para concluir a alteração.
```

#### [`ianm-twofactor.forum.user_2fa.alert_message`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.forum.user_2fa.alert_message%22)

> You must enable 2FA to continue accessing your account.

```diff
+Tem de ativar a 2FA para continuar a aceder à sua conta.
```

#### [`ianm-twofactor.views.reset_password.two_factor_token_label`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.views.reset_password.two_factor_token_label%22)

> 2FA Token

```diff
+Código de 2FA
```

#### [`ianm-twofactor.views.two_factor_token.submit_button`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.views.two_factor_token.submit_button%22)

> Submit Token

```diff
+Enviar código
```

#### [`ianm-twofactor.views.two_factor_token.title`](https://weblate.rob006.net/translate/flarum2/ianm-twofactor/pt/?q=context%3A%3D%22ianm-twofactor.views.two_factor_token.title%22)

> Two-Factor Authentication

```diff
+Autenticação de dois fatores
```


### `tapao-auto-ai-moderation` (missing)

#### [`tapao-moderationai.admin.log.approve`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.log.approve%22)

> Approve

```diff
+Aprovar
```

#### [`tapao-moderationai.admin.log.decision_approved`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.log.decision_approved%22)

> ✓ Approved

```diff
+✓ Aprovado
```

#### [`tapao-moderationai.admin.log.decision_rejected`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.log.decision_rejected%22)

> ✗ Rejected (restored)

```diff
+✗ Rejeitado (restaurado)
```

#### [`tapao-moderationai.admin.log.escalate`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.log.escalate%22)

> Escalate

```diff
+Encaminhar para revisão
```

#### [`tapao-moderationai.admin.log.pending`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.log.pending%22)

> Pending Review

```diff
+A aguardar revisão
```

#### [`tapao-moderationai.admin.log.reject`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.log.reject%22)

> Reject (Restore Content)

```diff
+Rejeitar (restaurar conteúdo)
```

#### [`tapao-moderationai.admin.log.title`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.log.title%22)

> Moderation Log

```diff
+Registo de moderação
```

#### [`tapao-moderationai.admin.settings.api_key_label`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.settings.api_key_label%22)

> OpenAI API Key

```diff
+Chave da API da OpenAI
```

#### [`tapao-moderationai.admin.settings.api_key_placeholder`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.settings.api_key_placeholder%22)

> sk-...

```diff
+sk-...
```

#### [`tapao-moderationai.admin.settings.connection_fail`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.settings.connection_fail%22)

> ✗ API connection failed — check API key

```diff
+✗ Falha na ligação à API — verifique a chave da API
```

#### [`tapao-moderationai.admin.settings.connection_ok`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.settings.connection_ok%22)

> ✓ API connection successful

```diff
+✓ Ligação à API estabelecida
```

#### [`tapao-moderationai.admin.settings.enabled_label`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.settings.enabled_label%22)

> Enable Auto-Moderation

```diff
+Ativar moderação automática
```

#### [`tapao-moderationai.admin.settings.exempt_groups_label`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.settings.exempt_groups_label%22)

> Exempt User Groups

```diff
+Grupos de utilizadores isentos
```

#### [`tapao-moderationai.admin.settings.mode_async`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.settings.mode_async%22)

> Asynchronous (review after save)

```diff
+Assíncrono (rever depois de guardar)
```

#### [`tapao-moderationai.admin.settings.mode_label`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.settings.mode_label%22)

> Moderation Mode

```diff
+Modo de moderação
```

#### [`tapao-moderationai.admin.settings.mode_sync`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.settings.mode_sync%22)

> Synchronous (block before save)

```diff
+Síncrono (bloquear antes de guardar)
```

#### [`tapao-moderationai.admin.settings.model_label`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.settings.model_label%22)

> Moderation Model

```diff
+Modelo de moderação
```

#### [`tapao-moderationai.admin.settings.scan_images_label`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.settings.scan_images_label%22)

> Moderate Images (omni-moderation-latest required)

```diff
+Moderar imagens (requer omni-moderation-latest)
```

#### [`tapao-moderationai.admin.settings.scan_private_messages_label`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.settings.scan_private_messages_label%22)

> Moderate Private Messages (fof/byobu)

```diff
+Moderar mensagens privadas (fof/byobu)
```

#### [`tapao-moderationai.admin.settings.test_connection`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.settings.test_connection%22)

> Test API Connection

```diff
+Testar ligação à API
```

#### [`tapao-moderationai.admin.settings.thresholds_heading`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.settings.thresholds_heading%22)

> Per-Category Thresholds &amp; Actions

```diff
+Limiares e ações por categoria
```

#### [`tapao-moderationai.admin.settings.title`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.settings.title%22)

> ModerationAI Settings

```diff
+Definições da ModerationAI
```

#### [`tapao-moderationai.admin.settings.trust_skip_threshold_help`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.settings.trust_skip_threshold_help%22)

> Users scoring above this are not moderated (trust system).

```diff
+Os utilizadores acima deste limiar ficam isentos de moderação (sistema de confiança).
```

#### [`tapao-moderationai.admin.settings.trust_skip_threshold_label`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.settings.trust_skip_threshold_label%22)

> Trust Score — Skip threshold (0–100)

```diff
+Pontuação de confiança — limiar de isenção (0–100)
```

#### [`tapao-moderationai.admin.settings.webhook_url_help`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.settings.webhook_url_help%22)

> POSTed JSON on every flagged item.

```diff
+Envia dados JSON por POST sempre que um item é sinalizado.
```

#### [`tapao-moderationai.admin.settings.webhook_url_label`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.admin.settings.webhook_url_label%22)

> Webhook URL (optional)

```diff
+Endereço URL do webhook (opcional)
```

#### [`tapao-moderationai.forum.post_under_review`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.forum.post_under_review%22)

> Your post is being reviewed by our moderation system and will appear shortly.

```diff
+A sua publicação está a ser revista pelo nosso sistema de moderação e aparecerá em breve.
```

#### [`tapao-moderationai.forum.upload_rejected`](https://weblate.rob006.net/translate/flarum2/tapao-auto-ai-moderation/pt/?q=context%3A%3D%22tapao-moderationai.forum.upload_rejected%22)

> This file was rejected by the content moderation system.

```diff
+Este ficheiro foi rejeitado pelo sistema de moderação de conteúdos.
```


### `validation` (missing)

#### [`validation.prohibited`](https://weblate.rob006.net/translate/flarum2/validation/pt/?q=context%3A%3D%22validation.prohibited%22)

> The :attribute field is prohibited.

```diff
+O campo :attribute é proibido.
```

#### [`validation.prohibited_if`](https://weblate.rob006.net/translate/flarum2/validation/pt/?q=context%3A%3D%22validation.prohibited_if%22)

> The :attribute field is prohibited when :other is :value.

```diff
+O campo :attribute é proibido quando :other for :value.
```

#### [`validation.prohibited_unless`](https://weblate.rob006.net/translate/flarum2/validation/pt/?q=context%3A%3D%22validation.prohibited_unless%22)

> The :attribute field is prohibited unless :other is in :values.

```diff
+O campo :attribute é proibido, a menos que :other esteja em :values.
```

<!-- {% endraw %} -->
