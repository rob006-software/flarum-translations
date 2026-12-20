# Japanese inherited translations differences

Translations for Japanese (`ja`) are inherited from Flarum 1.x, but they can be adjusted
independently after inheritance. This page lists all strings which have the same source string on both
sides, but do not match between them: **22** are translated differently and **0** are
translated only in `ja`. Altogether they cover **2** components.

<!-- {% raw %} -->


## Contents

| Component | Different translations |
| --- | --- |
| `clarkwinkelmann-who-read` | [20](#clarkwinkelmann-who-read) |
| `fof-secure-https` | [2](#fof-secure-https) |


## Different translations

Each entry contains the English source string, followed by a diff between the translation from Flarum 1.x (`-` line) and the translation from `ja` (`+` line). Changed words are additionally marked as <del>removed</del> and <ins>added</ins> below the diff.


### `clarkwinkelmann-who-read`

#### [`clarkwinkelmann-who-read.admin.permissions.see-read`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/ja/?q=context%3A%3D%22clarkwinkelmann-who-read.admin.permissions.see-read%22)

> See read status

```diff
-「読書の進捗」の閲覧を許可する
+既読ステータスを表示
```

#### [`clarkwinkelmann-who-read.admin.permissions.see-subscription`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/ja/?q=context%3A%3D%22clarkwinkelmann-who-read.admin.permissions.see-subscription%22)

> See subscription status

```diff
-サブスクリプションステータスの閲覧を許可する
+購読ステータスを表示
```

#### [`clarkwinkelmann-who-read.admin.settings.hide-when-behind`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/ja/?q=context%3A%3D%22clarkwinkelmann-who-read.admin.settings.hide-when-behind%22)

> Hide a user completely if they are behind that many posts

```diff
-読書の進捗が非常に遅いユーザーを表示しない（単位：ポスト）値が1の場合、ユーザーがスレッドに未読の投稿を1つ持っている限り、彼/彼女は読者リストに表示されません。この値をクリアすると、デフォルトに戻ります。
+指定した投稿数分遅れているユーザーを完全に非表示にする
```

#### [`clarkwinkelmann-who-read.admin.settings.max-visible`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/ja/?q=context%3A%3D%22clarkwinkelmann-who-read.admin.settings.max-visible%22)

> Maximum number of users to show before "read more"

```diff
-スレッドバナーに表示するリーダーの最大数を設定します（この数を超えた後、完全なリストを表示するには展開ボタンをクリックする必要があります）
+「もっと見る」が表示される前の最大表示人数
```

#### [`clarkwinkelmann-who-read.admin.settings.only-groups`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/ja/?q=context%3A%3D%22clarkwinkelmann-who-read.admin.settings.only-groups%22)

> Only show read status of users belonging to those groups

```diff
-グループユーザーの読書の進行状況のみを表示する
+指定したグループに属するユーザーの既読ステータスのみ表示
```

#### [`clarkwinkelmann-who-read.admin.settings.show-between-posts`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/ja/?q=context%3A%3D%22clarkwinkelmann-who-read.admin.settings.show-between-posts%22)

> Show read status between posts

```diff
-ポストストリームで読書の進捗を表示
+投稿の間に既読ステータスを表示
```

#### [`clarkwinkelmann-who-read.admin.settings.show-count-of-readers-who-stopped`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/ja/?q=context%3A%3D%22clarkwinkelmann-who-read.admin.settings.show-count-of-readers-who-stopped%22)

> Show the number of users who stopped reading instead of total read between posts

```diff
-投稿ストリームでは、未読ユーザーの数のみが表示されます。
+投稿の間に「総閲覧数」ではなく「閲覧を止めたユーザー数」を表示
```

#### [`clarkwinkelmann-who-read.admin.settings.show-in-discussion-list`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/ja/?q=context%3A%3D%22clarkwinkelmann-who-read.admin.settings.show-in-discussion-list%22)

> Show readers in discussion list

```diff
-ホームページのスレッドリストに読者を表示する
+ディスカッション一覧に閲覧者を表示
```

#### [`clarkwinkelmann-who-read.admin.settings.show-in-hero`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/ja/?q=context%3A%3D%22clarkwinkelmann-who-read.admin.settings.show-in-hero%22)

> Show readers in discussion hero

```diff
-スレッドページのバナーにリーダーを表示する
+ディスカッションのヘッダーに閲覧者を表示
```

#### [`clarkwinkelmann-who-read.admin.settings.unread-icon`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/ja/?q=context%3A%3D%22clarkwinkelmann-who-read.admin.settings.unread-icon%22)

> Icon for the unread badge

```diff
-アバターの未読バッジアイコン
+未読バッジのアイコン
```

#### [`clarkwinkelmann-who-read.forum.modal.behind`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/ja/?q=context%3A%3D%22clarkwinkelmann-who-read.forum.modal.behind%22)

> Users who did not read to the end

```diff
-未読ユーザー
+最後まで読んでいないユーザー
```

#### [`clarkwinkelmann-who-read.forum.modal.past-this-post`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/ja/?q=context%3A%3D%22clarkwinkelmann-who-read.forum.modal.past-this-post%22)

> Users who read past this post

```diff
-ここを読み終えたユーザー
+この投稿以降も読んでいるユーザー
```

#### [`clarkwinkelmann-who-read.forum.modal.title`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/ja/?q=context%3A%3D%22clarkwinkelmann-who-read.forum.modal.title%22)

> Readers

```diff
-読者
+閲覧者
```

#### [`clarkwinkelmann-who-read.forum.modal.to-the-end`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/ja/?q=context%3A%3D%22clarkwinkelmann-who-read.forum.modal.to-the-end%22)

> Users who read to the end

```diff
-すべて読んだユーザー
+最後まで読んだユーザー
```

#### [`clarkwinkelmann-who-read.forum.modal.up-to-this-post`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/ja/?q=context%3A%3D%22clarkwinkelmann-who-read.forum.modal.up-to-this-post%22)

> Users who read up to this post

```diff
-この投稿のみを読むユーザー
+この投稿まで読んだユーザー
```

#### [`clarkwinkelmann-who-read.forum.more.info`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/ja/?q=context%3A%3D%22clarkwinkelmann-who-read.forum.more.info%22)

> And {count} more

```diff
-さらに {count} 人
+他に {count} 件
```

<del>さらに</del><ins>他に</ins> {count} <del>人</del><ins>件</ins>

#### [`clarkwinkelmann-who-read.forum.more.show`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/ja/?q=context%3A%3D%22clarkwinkelmann-who-read.forum.more.show%22)

> Show {count} more

```diff
-展開（{count} 人）
+あと {count} 件表示
```

#### [`clarkwinkelmann-who-read.forum.tooltip.last-read-at`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/ja/?q=context%3A%3D%22clarkwinkelmann-who-read.forum.tooltip.last-read-at%22)

> {username} read {ago}

```diff
-{ago} に読んだ {username}
+{username} が {ago} に閲覧
```

#### [`clarkwinkelmann-who-read.forum.tooltip.last-read-at-behind`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/ja/?q=context%3A%3D%22clarkwinkelmann-who-read.forum.tooltip.last-read-at-behind%22)

> {username} last read {ago} and is behind

```diff
-{ago} に読んだ {username}
+{username} が {ago} に閲覧
```

#### [`clarkwinkelmann-who-read.forum.tooltip.last-read-at-up-to-date`](https://weblate.rob006.net/translate/flarum2/clarkwinkelmann-who-read/ja/?q=context%3A%3D%22clarkwinkelmann-who-read.forum.tooltip.last-read-at-up-to-date%22)

> {username} read the last post {ago}

```diff
-{username} は {ago} に最新の返信をチェックしました
+{username} は {ago} に最新の返信を閲覧しました
```

{username} は {ago} <del>に最新の返信をチェックしました</del><ins>に最新の返信を閲覧しました</ins>


### `fof-secure-https`

#### [`fof-secure-https.admin.settings.replace`](https://weblate.rob006.net/translate/flarum2/fof-secure-https/ja/?q=context%3A%3D%22fof-secure-https.admin.settings.replace%22)

> Proxy images through HTTPS

```diff
-HTTPS 経由のプロキシイメージ
+画像をHTTPSプロキシで表示する
```

#### [`fof-secure-https.forum.show`](https://weblate.rob006.net/translate/flarum2/fof-secure-https/ja/?q=context%3A%3D%22fof-secure-https.forum.show%22)

> Show Anyway

```diff
-まだ表示する
+無視して表示
```

<!-- {% endraw %} -->
