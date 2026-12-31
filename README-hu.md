# Magyar nyelvi csomag a [Flarum](https://flarum.org/) fórumhoz

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/hungarian?color=success&label=stable)](https://packagist.org/packages/flarum-lang/hungarian)
[![License](https://img.shields.io/packagist/l/flarum-lang/hungarian)](https://packagist.org/packages/flarum-lang/hungarian)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/hungarian)](https://packagist.org/packages/flarum-lang/hungarian/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/hungarian)](https://packagist.org/packages/flarum-lang/hungarian/stats)

Magyar fordítások a Flarumhoz és a népszerű bővítményekhez ([teljes lista](#fordítások-állapota)). Flarum <!-- flarum-version-start -->`2.0.0`<!-- flarum-version-stop --> vagy újabb verzió szükséges.

[Read in English](https://github.com/flarum-lang/hungarian/blob/3.x/README.md)

<!-- flarum-lines-start -->

Ön a **Flarum 2.x** nyelvi csomagját látja. A fórum által használt verziót az adminisztrációs felület vezérlőpultján ellenőrizheti.

A fóruma Flarum 1.x verziót használ? [Ugrás a Flarum 1.x nyelvi csomagjához](https://github.com/flarum-lang/hungarian/tree/master).

<!-- flarum-lines-stop -->


## Fordítás

**[Fordítás magyarra a Weblate-en](https://weblate.rob006.net/languages/hu/flarum2/)**

A fordítások a Weblate-en készülnek, nem szükséges hozzájuk programozási vagy Git-ismeret. Pull requestet is nyithat itt: [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/flarum2) (`flarum2` ág, `translations/hu/` könyvtár). Ne szerkessze az ebben a tárolóban lévő fordítási fájlokat: ezek automatikusan jönnek létre, és a módosításai felülíródnának.


## Karbantartók

<!-- maintainers-start -->

A nyelvi csomag karbantartói: [@meskobalazs](https://github.com/meskobalazs), [@Rebootcodesoft](https://github.com/Rebootcodesoft). Az új verziók egy karbantartó jóváhagyása után jelennek meg, vagy ha senki sem válaszol, körülbelül egy hét múlva automatikusan.

<!-- maintainers-stop -->


## Telepítés

[Composer](https://getcomposer.org/) használatával, a fórum könyvtárában:

<!-- install-command-start -->

```console
composer require "flarum-lang/hungarian:*"
```

<!-- install-command-stop -->

[Extension Manager](https://github.com/flarum/extension-manager) használatával: keresse meg a(z) `flarum-lang/hungarian` csomagot az adminisztrációs felületen, és telepítse.

Ezután engedélyezze a nyelvi csomagot az adminisztrációs felületen. Az *Alapok* (*Basics*) oldalon alapértelmezett nyelvként is beállíthatja.


## Frissítés

```console
composer update flarum-lang/hungarian
php flarum cache:clear
```

Az Extension Manager magától törli a gyorsítótárat.


## Instabil verzió

Az instabil verzió a legújabb, még nem ellenőrzött és ki nem adott fordításokat tartalmazza. Telepítse a Composerrel:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/hungarian:2.x-dev|3.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

A stabil verziókhoz való visszatéréshez futtassa a(z) [Telepítés](#telepítés) szakaszban lévő parancsot, és törölje a gyorsítótárat.


## Hibák és javaslatok

Jelentse őket a [GitHubon](https://github.com/flarum-lang/hungarian/issues) vagy a [fórumon](https://discuss.flarum.org/d/8931).


## Fordítások állapota

### Flarum mag

| Összetevő | Állapot |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/core/hu/) |
| Validation | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/validation/hu/) |

### Hivatalos bővítmények

<!-- flarum-extensions-list-start -->

| Bővítmény | Állapot |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-akismet/hu/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-approval/hu/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-bbcode/hu/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-emoji/hu/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-extension-manager/hu/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-flags/hu/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-gdpr/hu/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-likes/hu/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-lock/hu/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-markdown/hu/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-mentions/hu/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-nicknames/hu/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-pusher/hu/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-statistics/hu/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-sticky/hu/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-subscriptions/hu/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-suspend/hu/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-tags/hu/) |

<!-- flarum-extensions-list-stop -->

### A Friends of Flarum bővítményei

<!-- fof-extensions-list-start -->

| Bővítmény | Állapot |
| --- | --- |
| [`fof/amazon-affiliation`](https://github.com/FriendsOfFlarum/amazon-affiliation) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-amazon-affiliation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-amazon-affiliation/hu/) |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-analytics/hu/) |
| [`fof/anti-spam`](https://github.com/FriendsOfFlarum/anti-spam) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-anti-spam/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-anti-spam/hu/) |
| [`fof/badges`](https://github.com/FriendsOfFlarum/badges) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-badges/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-badges/hu/) |
| [`fof/ban-ips`](https://github.com/FriendsOfFlarum/ban-ips) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-ban-ips/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ban-ips/hu/) |
| [`fof/best-answer`](https://github.com/FriendsOfFlarum/best-answer) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-best-answer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-best-answer/hu/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-blog/hu/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-byobu/hu/) |
| [`fof/categories`](https://github.com/FriendsOfFlarum/categories) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-categories/hu/) |
| [`fof/clockwork`](https://github.com/FriendsOfFlarum/clockwork) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-clockwork/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-clockwork/hu/) |
| [`fof/cookie-consent`](https://github.com/FriendsOfFlarum/cookie-consent) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-cookie-consent/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-cookie-consent/hu/) |
| [`fof/default-group`](https://github.com/FriendsOfFlarum/default-group) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-default-group/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-default-group/hu/) |
| [`fof/default-user-preferences`](https://github.com/FriendsOfFlarum/default-user-preferences) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-default-user-preferences/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-default-user-preferences/hu/) |
| [`fof/discussion-language`](https://github.com/FriendsOfFlarum/discussion-language) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-discussion-language/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-language/hu/) |
| [`fof/discussion-templates`](https://github.com/FriendsOfFlarum/discussion-templates) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-discussion-templates/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-templates/hu/) |
| [`fof/discussion-thumbnail`](https://github.com/FriendsOfFlarum/discussion-thumbnail) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-discussion-thumbnail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-thumbnail/hu/) |
| [`fof/discussion-views`](https://github.com/FriendsOfFlarum/discussion-views) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-views/hu/) |
| [`fof/disposable-emails`](https://github.com/FriendsOfFlarum/disposable-emails) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-disposable-emails/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-disposable-emails/hu/) |
| [`fof/doorman`](https://github.com/FriendsOfFlarum/doorman) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-doorman/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-doorman/hu/) |
| [`fof/drafts`](https://github.com/FriendsOfFlarum/drafts) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-drafts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-drafts/hu/) |
| [`fof/filter`](https://github.com/FriendsOfFlarum/filter) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-filter/hu/) |
| [`fof/follow-tags`](https://github.com/FriendsOfFlarum/follow-tags) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-follow-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-follow-tags/hu/) |
| [`fof/formatting`](https://github.com/FriendsOfFlarum/formatting) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-formatting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-formatting/hu/) |
| [`fof/forum-statistics-widget`](https://github.com/FriendsOfFlarum/forum-statistics-widget) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-forum-statistics-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-statistics-widget/hu/) |
| [`fof/forum-stats-widget`](https://github.com/FriendsOfFlarum/forum-stats-widget) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-forum-stats-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-stats-widget/hu/) |
| [`fof/frontpage`](https://github.com/FriendsOfFlarum/frontpage) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-frontpage/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-frontpage/hu/) |
| [`fof/gamification`](https://github.com/FriendsOfFlarum/gamification) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-gamification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-gamification/hu/) |
| [`fof/geoip`](https://github.com/FriendsOfFlarum/geoip) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-geoip/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-geoip/hu/) |
| [`fof/github-sponsors`](https://github.com/FriendsOfFlarum/github-sponsors) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-github-sponsors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-github-sponsors/hu/) |
| [`fof/horizon`](https://github.com/FriendsOfFlarum/horizon) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-horizon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-horizon/hu/) |
| [`fof/html-errors`](https://github.com/FriendsOfFlarum/html-errors) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-html-errors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-html-errors/hu/) |
| [`fof/ignore-users`](https://github.com/FriendsOfFlarum/ignore-users) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-ignore-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ignore-users/hu/) |
| [`fof/impersonate`](https://github.com/FriendsOfFlarum/impersonate) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-impersonate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-impersonate/hu/) |
| [`fof/linguist`](https://github.com/FriendsOfFlarum/linguist) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-linguist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-linguist/hu/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-links/hu/) |
| [`fof/mason`](https://github.com/FriendsOfFlarum/mason) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-mason/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-mason/hu/) |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-masquerade/hu/) |
| [`fof/merge-discussions`](https://github.com/FriendsOfFlarum/merge-discussions) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-merge-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-merge-discussions/hu/) |
| [`fof/moderator-notes`](https://github.com/FriendsOfFlarum/moderator-notes) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-moderator-notes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-notes/hu/) |
| [`fof/moderator-warnings`](https://github.com/FriendsOfFlarum/moderator-warnings) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-moderator-warnings/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-warnings/hu/) |
| [`fof/move-posts`](https://github.com/FriendsOfFlarum/move-posts) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-move-posts/hu/) |
| [`fof/oauth`](https://github.com/FriendsOfFlarum/oauth) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-oauth/hu/) |
| [`fof/open-collective`](https://github.com/FriendsOfFlarum/open-collective) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-open-collective/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-open-collective/hu/) |
| [`fof/pages`](https://github.com/FriendsOfFlarum/pages) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pages/hu/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-polls/hu/) |
| [`fof/profile-image-crop`](https://github.com/FriendsOfFlarum/profile-image-crop) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-profile-image-crop/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-profile-image-crop/hu/) |
| [`fof/pwned-passwords`](https://github.com/FriendsOfFlarum/pwned-passwords) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-pwned-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pwned-passwords/hu/) |
| [`fof/reactions`](https://github.com/FriendsOfFlarum/reactions) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-reactions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-reactions/hu/) |
| [`fof/recaptcha`](https://github.com/FriendsOfFlarum/recaptcha) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-recaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-recaptcha/hu/) |
| [`fof/rich-text`](https://github.com/FriendsOfFlarum/rich-text) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-rich-text/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-rich-text/hu/) |
| [`fof/secure-https`](https://github.com/FriendsOfFlarum/secure-https) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-secure-https/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-secure-https/hu/) |
| [`fof/sentry`](https://github.com/FriendsOfFlarum/sentry) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-sentry/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-sentry/hu/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-share-social/hu/) |
| [`fof/sitemap`](https://github.com/FriendsOfFlarum/sitemap) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-sitemap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-sitemap/hu/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-socialprofile/hu/) |
| [`fof/split`](https://github.com/FriendsOfFlarum/split) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-split/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-split/hu/) |
| [`fof/subscribed`](https://github.com/FriendsOfFlarum/subscribed) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-subscribed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-subscribed/hu/) |
| [`fof/synopsis`](https://github.com/FriendsOfFlarum/synopsis) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-synopsis/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-synopsis/hu/) |
| [`fof/terms`](https://github.com/FriendsOfFlarum/terms) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-terms/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-terms/hu/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-upload/hu/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-bio/hu/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-directory/hu/) |
| [`fof/usercard-stats`](https://github.com/FriendsOfFlarum/usercard-stats) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-usercard-stats/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-usercard-stats/hu/) |
| [`fof/username-request`](https://github.com/FriendsOfFlarum/username-request) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-username-request/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-username-request/hu/) |
| [`fof/webhooks`](https://github.com/FriendsOfFlarum/webhooks) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/fof-webhooks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-webhooks/hu/) |

<!-- fof-extensions-list-stop -->

### Közösségi bővítmények

<!-- various-extensions-list-start -->

| Bővítmény | Állapot |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-lscache/hu/) |
| [`acpl/mobile-tab`](https://github.com/android-com-pl/mobile-tab) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/acpl-mobile-tab/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-mobile-tab/hu/) |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-my-tags/hu/) |
| [`antoinefr/flarum-ext-money`](https://github.com/AntoineFr/flarum-ext-money) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/antoinefr-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/antoinefr-money/hu/) |
| [`clarkwinkelmann/flarum-ext-likes-received`](https://github.com/clarkwinkelmann/flarum-ext-likes-received) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/clarkwinkelmann-likes-received/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-likes-received/hu/) |
| [`clarkwinkelmann/flarum-ext-popular-discussion-badge`](https://github.com/clarkwinkelmann/flarum-ext-popular-discussion-badge) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/clarkwinkelmann-popular-discussion-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-popular-discussion-badge/hu/) |
| [`clarkwinkelmann/flarum-ext-prominent-post-numbers`](https://github.com/clarkwinkelmann/flarum-ext-prominent-post-numbers) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/clarkwinkelmann-prominent-post-numbers/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-prominent-post-numbers/hu/) |
| [`clarkwinkelmann/flarum-ext-selective-mediaembed`](https://github.com/clarkwinkelmann/flarum-ext-selective-mediaembed) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/clarkwinkelmann-selective-mediaembed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-selective-mediaembed/hu/) |
| [`clarkwinkelmann/flarum-ext-who-read`](https://github.com/clarkwinkelmann/flarum-ext-who-read) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/clarkwinkelmann-who-read/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-who-read/hu/) |
| [`datitisev/flarum-post-galleries`](https://github.com/dsevillamartin/flarum-post-galleries) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/datitisev-post-galleries/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datitisev-post-galleries/hu/) |
| [`datlechin/flarum-bbcode-hide-content`](https://github.com/datlechin/flarum-bbcode-hide-content) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/datlechin-bbcode-hide-content/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-bbcode-hide-content/hu/) |
| [`datlechin/flarum-birthdays`](https://github.com/datlechin/flarum-birthdays) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/datlechin-birthdays/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-birthdays/hu/) |
| [`datlechin/flarum-copy-links`](https://github.com/datlechin/flarum-copy-links) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/datlechin-copy-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-copy-links/hu/) |
| [`datlechin/flarum-discussion-overview`](https://github.com/datlechin/flarum-discussion-overview) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/datlechin-discussion-overview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-discussion-overview/hu/) |
| [`datlechin/flarum-link-preview`](https://github.com/datlechin/flarum-link-preview) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/datlechin-link-preview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-link-preview/hu/) |
| [`datlechin/flarum-more-discussions`](https://github.com/datlechin/flarum-more-discussions) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/datlechin-more-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-more-discussions/hu/) |
| [`datlechin/flarum-oauth-envato`](https://github.com/datlechin/flarum-oauth-envato) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/datlechin-oauth-envato/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-oauth-envato/hu/) |
| [`datlechin/flarum-oauth-spotify`](https://github.com/datlechin/flarum-oauth-spotify) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/datlechin-oauth-spotify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-oauth-spotify/hu/) |
| [`datlechin/flarum-posted-on`](https://github.com/datlechin/flarum-posted-on) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/datlechin-posted-on/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-posted-on/hu/) |
| [`datlechin/flarum-scroll-buttons`](https://github.com/datlechin/flarum-scroll-buttons) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/datlechin-scroll-buttons/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-scroll-buttons/hu/) |
| [`datlechin/flarum-signup-button`](https://github.com/datlechin/flarum-signup-button) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/datlechin-signup-button/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-signup-button/hu/) |
| [`datlechin/flarum-silent-edit`](https://github.com/datlechin/flarum-silent-edit) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/datlechin-silent-edit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-silent-edit/hu/) |
| [`datlechin/flarum-tag-passwords`](https://github.com/datlechin/flarum-tag-passwords) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/datlechin-tag-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-tag-passwords/hu/) |
| [`datlechin/flarum-title-length`](https://github.com/datlechin/flarum-title-length) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/datlechin-title-length/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-title-length/hu/) |
| [`ekumanov/flarum-ext-forum-widgets`](https://github.com/ekumanov/flarum-ext-forum-stats-widget) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/ekumanov-forum-widgets/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ekumanov-forum-widgets/hu/) |
| [`ernestdefoe/calendar`](https://github.com/ernestdefoe/calendar) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/ernestdefoe-calendar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-calendar/hu/) |
| [`flectar/flarum-turnstile`](https://github.com/flectar/flarum-ext-turnstile) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/flectar-turnstile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flectar-turnstile/hu/) |
| [`forumaker/magicbb`](https://github.com/forumaker/magicbb) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/forumaker-magicbb/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-magicbb/hu/) |
| [`glowingblue/author-filter`](https://github.com/glowingblue/flarum-ext-author-filter) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/glowingblue-author-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/glowingblue-author-filter/hu/) |
| [`glowingblue/password-strength`](https://github.com/glowingblue/flarum-ext-password-strength) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/glowingblue-password-strength/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/glowingblue-password-strength/hu/) |
| [`huseyinfiliz/awards`](https://github.com/huseyinfiliz/awards) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/huseyinfiliz-awards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-awards/hu/) |
| [`huseyinfiliz/custom-profile-page`](https://github.com/huseyinfiliz/custom-profile-page) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/huseyinfiliz-custom-profile-page/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-custom-profile-page/hu/) |
| [`huseyinfiliz/flarum-diff`](https://github.com/huseyinfiliz/flarum-diff) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/huseyinfiliz-diff/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-diff/hu/) |
| [`huseyinfiliz/leaderboard`](https://github.com/huseyinfiliz/leaderboard) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/huseyinfiliz-leaderboard/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-leaderboard/hu/) |
| [`huseyinfiliz/modern-footer`](https://github.com/huseyinfiliz/modern-footer) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/huseyinfiliz-modern-footer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-modern-footer/hu/) |
| [`huseyinfiliz/notificationhub`](https://github.com/huseyinfiliz/notificationhub) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/huseyinfiliz-notificationhub/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-notificationhub/hu/) |
| [`huseyinfiliz/simple-dark-mode`](https://github.com/huseyinfiliz/simple-dark-mode) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/huseyinfiliz-simple-dark-mode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-simple-dark-mode/hu/) |
| [`huseyinfiliz/sort-changer`](https://github.com/huseyinfiliz/sort-changer) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/huseyinfiliz-sort-changer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-sort-changer/hu/) |
| [`huseyinfiliz/stickiest`](https://github.com/huseyinfiliz/stickiest) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/huseyinfiliz-stickiest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-stickiest/hu/) |
| [`huseyinfiliz/sticky-title`](https://github.com/huseyinfiliz/sticky-title) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/huseyinfiliz-sticky-title/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-sticky-title/hu/) |
| [`ianm/boring-avatars`](https://github.com/imorland/flarum-ext-boring-avatars) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/ianm-boring-avatars/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-boring-avatars/hu/) |
| [`ianm/follow-users`](https://github.com/imorland/follow-users) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/ianm-follow-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-follow-users/hu/) |
| [`ianm/gravatar`](https://github.com/imorland/gravatar) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/ianm-gravatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-gravatar/hu/) |
| [`ianm/html-head`](https://github.com/imorland/html-head) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/ianm-html-head/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-html-head/hu/) |
| [`ianm/log-viewer`](https://github.com/imorland/flarum-ext-log-viewer) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/ianm-log-viewer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-log-viewer/hu/) |
| [`ianm/oauth-amazon`](https://github.com/imorland/flarum-ext-oauth-amazon) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/ianm-oauth-amazon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-amazon/hu/) |
| [`ianm/oauth-reddit`](https://github.com/imorland/flarum-ext-oauth-reddit) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/ianm-oauth-reddit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-reddit/hu/) |
| [`ianm/oauth-twitch`](https://github.com/imorland/flarum-ext-oauth-twitch) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/ianm-oauth-twitch/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-twitch/hu/) |
| [`ianm/online-guests`](https://github.com/imorland/flarum-ext-online-guests-widget) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/ianm-online-guests/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-online-guests/hu/) |
| [`ianm/syndication`](https://github.com/imorland/syndication) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/ianm-syndication/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-syndication/hu/) |
| [`ianm/twofactor`](https://github.com/imorland/flarum-ext-twofactor) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/ianm-twofactor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-twofactor/hu/) |
| [`jslirola/flarum-ext-login2seeplus`](https://github.com/jslirola/flarum-ext-login2seeplus) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/jslirola-login2seeplus/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/jslirola-login2seeplus/hu/) |
| [`justoverclock/flarum-ext-welcomebox`](https://github.com/justoverclockl/flarum-ext-welcomebox) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/justoverclock-welcomebox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/justoverclock-welcomebox/hu/) |
| [`kbexit/auto-verify`](https://linkrobins.com/KBExit/flarum-auto-verify.git) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/kbexit-auto-verify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-auto-verify/hu/) |
| [`michaelbelgium/flarum-discussion-views`](https://github.com/MichaelBelgium/flarum-discussion-views) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/michaelbelgium-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-discussion-views/hu/) |
| [`michaelbelgium/flarum-profile-views`](https://github.com/MichaelBelgium/flarum-profile-views) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/michaelbelgium-profile-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-profile-views/hu/) |
| [`migratetoflarum/fake-data`](https://github.com/migratetoflarum/fake-data) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/migratetoflarum-fake-data/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/migratetoflarum-fake-data/hu/) |
| [`ralkage/flarum-ext-word-counter`](https://github.com/Ralkage/flarum-ext-word-counter) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/ralkage-word-counter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-word-counter/hu/) |
| [`ralkage/flarum-hcaptcha`](https://github.com/Ralkage/flarum-hcaptcha) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/ralkage-hcaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-hcaptcha/hu/) |
| [`ramon/canela`](https://github.com/ram0ng1/canela) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/ramon-canela/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-canela/hu/) |
| [`resofire/menu-control`](https://github.com/ResofireV2/menu-control) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/resofire-menu-control/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/resofire-menu-control/hu/) |
| [`rob006/flarum-ext-last-post-avatar`](https://github.com/rob006-software/flarum-ext-last-post-avatar) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/rob006-last-post-avatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/rob006-last-post-avatar/hu/) |
| [`shebaoting/flarum-repost`](https://github.com/shebaoting/flarum-repost) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/shebaoting-repost/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-repost/hu/) |
| [`sycho/flarum-advanced-extension-categories`](https://github.com/SychO9/flarum-advanced-extension-categories) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/sycho-advanced-extension-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-advanced-extension-categories/hu/) |
| [`sycho/flarum-github-milestone`](https://github.com/SychO9/flarum-github-milestone) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/sycho-github-milestone/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-github-milestone/hu/) |
| [`sycho/flarum-move-posts`](https://github.com/SychO9/flarum-move-posts) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/sycho-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-move-posts/hu/) |
| [`sycho/flarum-private-facade`](https://github.com/SychO9/flarum-private-facade) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/sycho-private-facade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-private-facade/hu/) |
| [`sycho/flarum-profile-cover`](https://github.com/SychO9/flarum-profile-cover) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/sycho-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-profile-cover/hu/) |
| [`tpokorra/flarum-ext-post-notification`](https://github.com/tpokorra/flarum-ext-post-notification) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/tpokorra-post-notification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tpokorra-post-notification/hu/) |

<!-- various-extensions-list-stop -->

### Prémium bővítmények

<!-- premium-extensions-list-start -->

| Bővítmény | Állapot |
| --- | --- |
| [`justoverclock/related-discussions`](https://flarum.org/extension/justoverclock/related-discussions) | [![Fordítás állapota](https://weblate.rob006.net/widgets/flarum2/hu/justoverclock-related-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/justoverclock-related-discussions/hu/) |

<!-- premium-extensions-list-stop -->


## Köszönetnyilvánítás

Ez a nyelvi csomag a [Flarum fordítói közösség](https://github.com/rob006-software/flarum-translations) része.

A dátumok fordításai a [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/hu.js) projektből származnak.
