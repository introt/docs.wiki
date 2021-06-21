## Encountered problems and their solutions in a PIF-format (Problem, Issue, Fix)

### P: Website width is borked on mobile and related CSS problems

I: https://github.com/bitprophet/alabaster/issues/139

F: Use [this alabaster fork](https://github.com/introt/alabaster/tree/patch-1). Overriding with `_static/alabaster.css` isn't recommended, but apparently the content quality assurance doesn't cover the website's source!

### P: CSS won't load on GitHub Pages!

I: https://github.com/sphinx-doc/sphinx/issues/2202

F: https://github.com/introt/docs/commit/b4c9e017d938508b07b8699cf6932c22b7ab7dd2