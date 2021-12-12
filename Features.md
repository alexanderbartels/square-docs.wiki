## Scaffolding Your Square Docs Project 

With NPM:

```sh
$ npm init square-docs@latest
```

With Yarn:

```sh
$ yarn create square-docs
```

Then follow the prompts!

**TODO:** Support templates

## i18n

### Configure Locales

`square-docs` supports i18n for web and pdf outputs. Simply add the used languages to your configuration:

```js
// .square-docs.config.js
module.exports = {
   // ...

   i18n: {
      locales: ['de', 'en'],
      defaultLocale: 'de'
   }
};
```

The locales can also be configured to use the country and language code:

```js
// .square-docs.config.js
module.exports = {
   // ...

   i18n: {
      locales: ['de-de', 'gb-en'],
      defaultLocale: 'de-de'
   }
};
```

### Content

The locale must be added to the file name. It follows the following schema: `file-name.[locale].md`

Example for an index file in german and english:

```
index.de.md // <- german variant 
index.en.md // <- english variant
```

