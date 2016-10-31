natural-regex is a parser based on [jison](http://zaa.ch/jison/) that consists in only one class with 3 properties that wraps the generated parser from [language.jison](https://github.com/mbasso/natural-regex/blob/master/src/language.jison) file. Basically, when we run the following

```js
npm run build
```

a new file named `language.js` appears in the `src` folder. This is our parser.
In `index.js` we imports this file and get the `parser` attribute.
In this way we can expose the 3 static properties:

```js
import { parser } from './language'; // language.js, parser from jison

NaturalRegex.parser // represents the original parser with no modifications
NaturalRegex.parse(code: string) // use NaturalRegex.parser to parse the given string
NaturalRegex.from(code: string) // returns a new RegExp using NaturalRegex.parse
```