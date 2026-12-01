# SyFramework

A PHP web framework built from bricks. Each brick adds exactly one concept — and **nothing above a brick is required to use that brick**.

## The composition chain

```text
sy/template → sy/component → sy/webcomponent → sy/html → sy/bootstrap → sy/project
```

Every arrow is a Composer `require`: a package is built on the one on its left and needs none of the ones on its right. So the chain never has to be taken whole — requiring `sy/html` installs the three links on its left plus the service bricks they use, and nothing above it.

| Level | Package | What it adds | Reach for it when you want |
|---|---|---|---|
| 1 | [`sy/template`](https://github.com/syframework/template) | text with `{SLOT}` variables and `BEGIN`/`END` blocks | a template engine, nothing else |
| 2 | [`sy/component`](https://github.com/syframework/component) | slots and blocks that hold other components, `added`/`mount`/`mounted` hooks, translators | to nest components |
| 3 | [`sy/webcomponent`](https://github.com/syframework/webcomponent) | CSS and JS aggregated upward into the ancestors | components that ship their own assets |
| 3′ | [`google-analytics`](https://github.com/syframework/google-analytics), [`google-tag-manager`](https://github.com/syframework/google-tag-manager), [`pwaupdate`](https://github.com/syframework/pwaupdate), [`cookieconsent`](https://github.com/syframework/cookieconsent), [`photoswipe`](https://github.com/syframework/photoswipe) | a widget that ends the chain: `head` scripts, a service worker, a consent popup, a gallery | to drop one finished feature into a page |
| 4 | [`sy/html`](https://github.com/syframework/html) | `Element`, `Form`, `Table`, `Navigation`, `Panel`, and `Page` | ready-made HTML building blocks, no CSS imposed |
| 5 | [`sy/bootstrap`](https://github.com/syframework/bootstrap) | application core: routing, pages, services, users, API — plus a Bootstrap 5 UI kit | to build a real website |
| 5′ | [`bootstrap-article`](https://github.com/syframework/bootstrap-article), [`bootstrap-cms`](https://github.com/syframework/bootstrap-cms), [`bootstrap-link`](https://github.com/syframework/bootstrap-link), [`bootstrap-location`](https://github.com/syframework/bootstrap-location), [`bootstrap-message`](https://github.com/syframework/bootstrap-message) | partial applications: routes, tables, permissions and UI for a blog, a CMS, social links, geolocation, messaging | a whole feature, not a primitive |
| 5″ | [`bootstrap-wysiwyg`](https://github.com/syframework/bootstrap-wysiwyg) | the shared CKEditor 4 engine, its PHP component and the `/editor` backend | one editor for several plugins |
| 6 | [`sy/project`](https://github.com/syframework/project) | the project skeleton: `Project\` namespace, boot constants, containers, asset build, SQL baseline | to start a new site in one command |

Rows marked `′` are where the chain is *used*, not extended: a widget adds no abstraction, and a plugin is a partial application rather than a brick — it sits above `sy/bootstrap` without adding a primitive.

The lower a brick, the less it decides for you: `sy/component` has no opinion on markup, `sy/html` picks a vocabulary but no style, `sy/bootstrap` picks Bootstrap 5 and its UI kit, `sy/project` picks the layout.

## Supporting bricks

These render nothing. You call them, and each one plugs into one level of the chain instead of sitting below it:

| Concern | Packages | Attached at |
|---|---|---|
| Infrastructure | [`container`](https://github.com/syframework/container) (PSR-11), [`event`](https://github.com/syframework/event) (PSR-14), [`cache`](https://github.com/syframework/cache) (PSR-16) | `sy/bootstrap` |
| Persistence | [`db`](https://github.com/syframework/db) (PDO gate, transactions, query log), [`mysql`](https://github.com/syframework/mysql) (CRUD, `Select`, `Where`, cache) | `db` under `mysql`, `mysql` under `sy/bootstrap` |
| Web plumbing | [`http`](https://github.com/syframework/http) (superglobals, redirects), [`translate`](https://github.com/syframework/translate) (PHP arrays, Gettext, language detection) | `sy/component` |
| Diagnostics | [`stopwatch`](https://github.com/syframework/stopwatch) (named timers), [`debug`](https://github.com/syframework/debug) (file, web, tag and query loggers) | `stopwatch` under `debug`, `debug` under `sy/component` |
| Mail | [`mail`](https://github.com/syframework/mail) (`Sy\Mail` over PHPMailer, plus `Sy\Mail\Template\Html`, a level-3 webcomponent, for the body) | `sy/bootstrap` |
| Developer tools | [`genini`](https://github.com/syframework/genini) (INI generation), [`flyway`](https://github.com/syframework/flyway) (migrations), [`coding-standard`](https://github.com/syframework/coding-standard) (PHPCS ruleset) | `sy/project` |

## Quick start

```bash
composer create-project sy/project my-app
cd my-app
composer sy plan     # dry run: prints what the installer would do
composer sy install  # INI files, plugin files, asset build, migrations
```

## Just one brick

```bash
composer require sy/template
```

```php
use Sy\Template\Template;

$t = new Template();
$t->setFile(__DIR__ . '/hello.tpl');   // "Hello {NAME}!"
$t->setVar('NAME', 'World');
echo $t->getRender();                 // "Hello World!"
```

Then add `sy/component` when you need nested components, `sy/html` when you need HTML elements, and stop wherever you like — `composer why sy/template` will always show a chain you chose.

## Documentation

- [bootstrap wiki](https://github.com/syframework/bootstrap/wiki) — components, forms, URL converters, editor, installer
- [component wiki](https://github.com/syframework/component/wiki) — component lifecycle
- each repository keeps its own README with its API and its release history

## Status

30 packages, MIT licensed, semver-tagged with independent release cycles. `sy/bootstrap` 3.x and `sy/project` 8.x require PHP 8.1; the three lowest-level UI bricks (`template`, `component`, `webcomponent`) still run on PHP 5.6, so they drop into older applications. PSR-11, PSR-14 and PSR-16 are implemented where they apply. Test coverage is uneven across the family and improves release by release.
