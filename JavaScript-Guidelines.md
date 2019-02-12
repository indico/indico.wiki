## Code style/basic mistakes

Use [eslint](http://eslint.org/) (there are plugins for IDEs) with the provided `.eslintrc.yml` file (should be automatic).

## Globals
 * **Browser-specific** globals should be prefixed with `window.` except for namespaces like `document.`;
 * Other language globals (e.g. `setTimeout(...)` and `setInterval(...)`) should not be prefixed;

## Naming of stuff

 * Use `evt` for the DOM event parameter in handlers;
 * Use `self` instead of `this` if `self` is already defined in the current scope;
 * Use the prefix `$` for variables containing jQuery objects (example: `var $author = self.find('#author')`)