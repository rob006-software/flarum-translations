# Spanish (formal) inherited translations differences

Translations for Spanish (formal) (`es@formal`) are inherited from Flarum 1.x, but they can be adjusted
independently after inheritance. This page lists all strings which have the same source string on both
sides, but do not match between them: **10** are translated differently and **8** are
translated only in `es@formal`. Altogether they cover **3** components.

<!-- {% raw %} -->


## Contents

| Component | Different translations | Missing translations |
| --- | --- | --- |
| `flectar-turnstile` | [7](#flectar-turnstile) | 0 |
| `fof-amazon-affiliation` | 0 | [8](#fof-amazon-affiliation-missing) |
| `fof-polls` | [3](#fof-polls) | 0 |


## Different translations

Each entry contains the English source string, followed by a diff between the translation from Flarum 1.x (`-` line) and the translation from `es@formal` (`+` line). Changed words are additionally marked as <del>removed</del> and <ins>added</ins> below the diff.


### `flectar-turnstile`

#### [`flectar-turnstile.admin.settings.help_text`](https://weblate.rob006.net/translate/flarum2/flectar-turnstile/es@formal/?q=context%3A%3D%22flectar-turnstile.admin.settings.help_text%22)

> Generate Turnstile keys on your Cloudflare account &lt;a&gt;here&lt;/a&gt;.

```diff
-Genere las claves de Turnstile en su cuenta de Cloudflare <a>aquí</a>.
+Genera las claves de Turnstile en tu cuenta de Cloudflare <a>aquí</a>.
```

<del>Genere</del><ins>Genera</ins> las claves de Turnstile en <del>su</del><ins>tu</ins> cuenta de Cloudflare &lt;a&gt;aquí&lt;/a&gt;.

#### [`flectar-turnstile.forum.error`](https://weblate.rob006.net/translate/flarum2/flectar-turnstile/es@formal/?q=context%3A%3D%22flectar-turnstile.forum.error%22)

> An error occurred while verifying you are human. Please try again.

```diff
-Ocurrió un error al verificar si es un usuario humano. Por favor, inténtelo de nuevo.
+Ocurrió un error al verificar si eres humano. Por favor, inténtalo de nuevo.
```

Ocurrió un error al verificar si <del>es un usuario</del><ins>eres</ins> humano. Por favor, <del>inténtelo</del><ins>inténtalo</ins> de nuevo.

#### [`flectar-turnstile.forum.not_loaded_error`](https://weblate.rob006.net/translate/flarum2/flectar-turnstile/es@formal/?q=context%3A%3D%22flectar-turnstile.forum.not_loaded_error%22)

> Failed to load Cloudflare Turnstile. Please refresh the page, and check your adblocker.

```diff
-Error al cargar Cloudflare Turnstile. Por favor, recargue la página y verifique su bloqueador de anuncios.
+Error al cargar Cloudflare Turnstile. Por favor, recarga la página y revisa tu bloqueador de anuncios.
```

Error al cargar Cloudflare Turnstile. Por favor, <del>recargue</del><ins>recarga</ins> la página y <del>verifique</del><ins>revisa</ins> <del>su</del><ins>tu</ins> bloqueador de anuncios.

#### [`flectar-turnstile.forum.validation_error`](https://weblate.rob006.net/translate/flarum2/flectar-turnstile/es@formal/?q=context%3A%3D%22flectar-turnstile.forum.validation_error%22)

> Please complete the Turnstile challenge.

```diff
-Por favor, complete el desafío de Turnstile.
+Por favor, completa el desafío de Turnstile.
```

Por favor, <del>complete</del><ins>completa</ins> el desafío de Turnstile.

#### [`validation.custom.turnstile.required`](https://weblate.rob006.net/translate/flarum2/flectar-turnstile/es@formal/?q=context%3A%3D%22validation.custom.turnstile.required%22)

> Please complete the Turnstile challenge.

```diff
-Por favor, complete el desafío de Turnstile.
+Por favor, completa el desafío de Turnstile.
```

Por favor, <del>complete</del><ins>completa</ins> el desafío de Turnstile.

#### [`validation.custom.turnstileToken.required`](https://weblate.rob006.net/translate/flarum2/flectar-turnstile/es@formal/?q=context%3A%3D%22validation.custom.turnstileToken.required%22)

> Please complete the Turnstile challenge.

```diff
-Por favor, complete el desafío de Turnstile.
+Por favor, completa el desafío de Turnstile.
```

Por favor, <del>complete</del><ins>completa</ins> el desafío de Turnstile.

#### [`validation.turnstile`](https://weblate.rob006.net/translate/flarum2/flectar-turnstile/es@formal/?q=context%3A%3D%22validation.turnstile%22)

> We couldn't verify if you're a robot or not. Please refresh the page and try again.

```diff
-No pudimos verificar si es un bot o no. Por favor, recargue la página e inténtelo de nuevo.
+No pudimos verificar si eres un bot o no. Por favor, recarga la página e inténtalo de nuevo.
```

No pudimos verificar si <del>es</del><ins>eres</ins> un bot o no. Por favor, <del>recargue</del><ins>recarga</ins> la página e <del>inténtelo</del><ins>inténtalo</ins> de nuevo.


### `fof-polls`

#### [`fof-polls.forum.days_remaining`](https://weblate.rob006.net/translate/flarum2/fof-polls/es@formal/?q=context%3A%3D%22fof-polls.forum.days_remaining%22)

> Poll ends {time}.

```diff
-La encuesta termina en {time}.
+La encuesta termina {time}.
```

La encuesta termina <del>en </del>{time}.

#### [`fof-polls.forum.max_votes_allowed`](https://weblate.rob006.net/translate/flarum2/fof-polls/es@formal/?q=context%3A%3D%22fof-polls.forum.max_votes_allowed%22)

> Poll allows voting for {max, plural, one {# option} other {# options}}.

```diff
-La encuesta permite votar por {max, plural, one {# option} other {# options}}.
+La encuesta permite votar por {max, plural, one {# opción} other {# opciones}}.
```

La encuesta permite votar por {max, plural, one {# <del>option}</del><ins>opción}</ins> other {# <del>options}}.</del><ins>opciones}}.</ins>

#### [`fof-polls.forum.polls_count`](https://weblate.rob006.net/translate/flarum2/fof-polls/es@formal/?q=context%3A%3D%22fof-polls.forum.polls_count%22)

> {count, plural, one { {count} vote} other {{count} votes}}

```diff
-{count, plural, one { {count} vote} other {{count} votes}}
+{count, plural, one {# voto} other {# votos}}
```

{count, plural, one <del>{ {count}</del><ins>{#</ins> <del>vote}</del><ins>voto}</ins> other <del>{{count}</del><ins>{#</ins> <del>votes}}</del><ins>votos}}</ins>


## Missing translations

These strings are translated only in `es@formal`, so there is nothing to inherit from Flarum 1.x - they could be used to fill the gaps there. Each entry contains the English source string, followed by the translation available only in `es@formal`.


### `fof-amazon-affiliation` (missing)

#### [`fof-amazon-affiliation.admin.settings.field.keep-existing-tag`](https://weblate.rob006.net/translate/flarum2/fof-amazon-affiliation/es@formal/?q=context%3A%3D%22fof-amazon-affiliation.admin.settings.field.keep-existing-tag%22)

> Keep Amazon Affiliate Tags from original links instead of replacing

```diff
+Conservar las etiquetas de afiliado de Amazon de los enlaces originales en lugar de reemplazarlas
```

#### [`fof-amazon-affiliation.admin.settings.field.keep-existing-tag-help`](https://weblate.rob006.net/translate/flarum2/fof-amazon-affiliation/es@formal/?q=context%3A%3D%22fof-amazon-affiliation.admin.settings.field.keep-existing-tag-help%22)

> By default any existing tag in the original url is replaced by the tag you define below.

```diff
+De forma predeterminada, cualquier etiqueta existente en la URL original se reemplaza por la etiqueta que defina a continuación.
```

#### [`fof-amazon-affiliation.admin.settings.field.remove-tag-if-unhandled`](https://weblate.rob006.net/translate/flarum2/fof-amazon-affiliation/es@formal/?q=context%3A%3D%22fof-amazon-affiliation.admin.settings.field.remove-tag-if-unhandled%22)

> Remove Amazon Affiliate Tags on Amazon links that aren't covered

```diff
+Eliminar las etiquetas de afiliado de Amazon en los enlaces de Amazon que no estén cubiertos
```

#### [`fof-amazon-affiliation.admin.settings.field.remove-tag-if-unhandled-help`](https://weblate.rob006.net/translate/flarum2/fof-amazon-affiliation/es@formal/?q=context%3A%3D%22fof-amazon-affiliation.admin.settings.field.remove-tag-if-unhandled-help%22)

> By default links that aren't covered are left as-it, including their tag if any.

```diff
+De forma predeterminada, los enlaces que no estén cubiertos se dejan tal como están, incluida su etiqueta, si tienen alguna.
```

#### [`fof-amazon-affiliation.admin.settings.field.tag`](https://weblate.rob006.net/translate/flarum2/fof-amazon-affiliation/es@formal/?q=context%3A%3D%22fof-amazon-affiliation.admin.settings.field.tag%22)

> {name} (amazon.{domain})

```diff
+{name} (amazon.{domain})
```

#### [`fof-amazon-affiliation.admin.settings.field.tag-placeholder`](https://weblate.rob006.net/translate/flarum2/fof-amazon-affiliation/es@formal/?q=context%3A%3D%22fof-amazon-affiliation.admin.settings.field.tag-placeholder%22)

> Leave empty to not cover those links

```diff
+Déjelo en blanco para no cubrir esos enlaces
```

#### [`fof-amazon-affiliation.admin.settings.title.modal`](https://weblate.rob006.net/translate/flarum2/fof-amazon-affiliation/es@formal/?q=context%3A%3D%22fof-amazon-affiliation.admin.settings.title.modal%22)

> Amazon Affiliation Settings

```diff
+Ajustes de afiliación de Amazon
```

#### [`fof-amazon-affiliation.admin.settings.title.tags`](https://weblate.rob006.net/translate/flarum2/fof-amazon-affiliation/es@formal/?q=context%3A%3D%22fof-amazon-affiliation.admin.settings.title.tags%22)

> Affiliate Tags

```diff
+Etiquetas de afiliado
```

<!-- {% endraw %} -->
