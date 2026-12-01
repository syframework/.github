# SyFramework

A PHP web framework built from bricks. Each brick adds exactly one concept — and **nothing above a brick is required to use that brick**.

```text
sy/template → sy/component → sy/webcomponent → sy/html → sy/bootstrap → sy/project
```

| | Package | What it adds | Reach for it when you want |
|---|---|---|---|
| 1 | [`sy/template`](https://github.com/syframework/template) | text with `{SLOT}` variables and `BEGIN`/`END` blocks | a template engine, nothing else |
| 2 | [`sy/component`](https://github.com/syframework/component) | slots and blocks that hold other components, `added`/`mount`/`mounted` hooks, translators | to nest components |
| 3 | [`sy/webcomponent`](https://github.com/syframework/webcomponent) | CSS and JS aggregated upward into the ancestors | components that ship their own assets |
| 4 | [`sy/html`](https://github.com/syframework/html) | `Element`, `Form`, `Table`, `Navigation`, `Panel`, and `Page` | ready-made HTML building blocks, no CSS imposed |
| 5 | [`sy/bootstrap`](https://github.com/syframework/bootstrap) | application core: routing, pages, services, users, API — plus a Bootstrap 5 UI kit | to build a real website |
| 6 | [`sy/project`](https://github.com/syframework/project) | the project skeleton: `Project\` namespace, boot constants, containers, asset build, SQL baseline | to start a new site in one command |

Two side branches, where the chain is used rather than extended:

- **Terminal widgets** hang off level 3: [`google-analytics`](https://github.com/syframework/google-analytics), [`google-tag-manager`](https://github.com/syframework/google-tag-manager), [`pwaupdate`](https://github.com/syframework/pwaupdate), [`cookieconsent`](https://github.com/syframework/cookieconsent), [`photoswipe`](https://github.com/syframework/photoswipe). Drop them in a page and they are done.
- **Plugins** are not bricks, they are partial applications: [`bootstrap-article`](https://github.com/syframework/bootstrap-article) brings a blog (routes, tables, permissions, editor), [`bootstrap-cms`](https://github.com/syframework/bootstrap-cms) brings pages, and `bootstrap-link`, `bootstrap-location`, `bootstrap-message` bring one feature each.

**Supporting bricks** render nothing and are used *by* the chain, not below it: `container` (PSR-11), `event` (PSR-14), `cache` (PSR-16), `db` and `mysql` (persistence), `http` and `translate` (web plumbing), `stopwatch` and `debug` (diagnostics), `mail`, and the developer tools `genini`, `flyway` and `coding-standard`.

The lower a brick, the less it decides for you: `sy/component` has no opinion on markup, `sy/html` picks a vocabulary but no style, `sy/bootstrap` picks Bootstrap 5 and its UI kit, `sy/project` picks the layout.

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
