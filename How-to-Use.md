natural-regex exports only one class to make it works. Supposing a CommonJS environment you can import it as follows:

```js
import NaturalRegex from 'natural-regex';
```

`NaturalRegex` is now an object with the following APIs

### NaturalRegex.parser

This represents the native [jison parser](https://zaa.ch/jison/docs/#using-the-generated-parser), normally, you haven't to use it.

### NaturalRegex.parse(code: string)

Returns a string that represents the native regex corresponding to the natural-regex given as parameter.

```js
const regexString = NaturalRegex.parse('starts with "Lorem", then space and then "foo" or "bar"');
const regex = new RegExp(regexString);
```

### NaturalRegex.from(code: string)

Returns a [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp) Object corresponding to the natural-regex given as parameter.

```js
const LoremFooOrBar = NaturalRegex.from('starts with "Lorem", then space and then "foo" or "bar"');
LoremFooOrBar.test('Lorem bar'); // this evaluates true
```