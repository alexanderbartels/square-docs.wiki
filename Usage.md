## Install

```sh
npm i -g @square-docs/cli
```

```sh
square-docs --help
```


## Usage

`square-docs` can generate a documentation website or a pdf file out of a set of markdown files. Given you have a directory called `docs` with the following files: 

```
ll -ls docs

...
```

Generate a 
* website using `square-docs website --input docs --output dist`
* pdf document using `square-docs pdf --input docs --output document.pdf`

## Configuration

Everything can be configured using a `.square-docs.config.js` file. 

```js
module.exports = {
   input: 'docs',
   output: 'dist',
   type: 'website', // or 'pdf' // or ['website', 'pdf'] to generate a website and a pdf file

   languages: ['de', 'en'],

   // more to come ...
   theme: { /* ... */ },
   plugins: [ /* ... */ ],
};
```


## Write your Docs using Ulysses

Our goal is to support a workflow as documented here: https://help.ulysses.app/integrations/create-beautiful-presentations-deckset

TODO: write docs.