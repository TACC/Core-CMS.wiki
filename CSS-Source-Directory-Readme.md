## How to Use

- Author styles as modules in `./_imports/`.
- Import modules into entry point files here at `./`.
- Confirm built stylesheets are compiled to `../build/`.

## Rules

1. Users __must__ import styles from `./_imports/`.
1. Files __must__ be [named appropriately](#naming-format).
1. Files __must__ be [documented appropriately](#documentation-format).

## Naming Format

| Format | Description |
| :- | :- |
| `site(.*).css` | only for an entire website
| `template.*.css` | only for certain templates
| `page.*.css` | only for certain pages
| `app.*.css` | only for certain apps a.k.a. plugins

## Documentation Format

```css
/* DO NOT ADD STYLES HERE; ONLY IMPORT OTHER STYLESHEETS */

/* Organize via ITCSS */
/* SEE: https://confluence.tacc.utexas.edu/x/IAA9Cw */

/* SETTINGS */
/* … */

...

/* COMPONENTS */
/* … */

...
```
