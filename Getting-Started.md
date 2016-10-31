You can install natural-regex using [npm](https://www.npmjs.com/package/natural-regex):

```bash
npm install --save natural-regex
```

If you aren't using npm in your project, you can include `NaturalRegex` using UMD build in the dist folder with `<script>` tag.

In this way you can parse your expressions at runtime using natural-regex parser, but sometimes you don't want to create regex dinamically, you might want to write and use them directly in your app, making it faster, avoiding an additional computation.
For this reason we have created [natural-regex-cli](https://github.com/mbasso/natural-regex), a command line tool that allows you to try you `NaturalRegex` and get the compiled output directly from there. So, you can get the output of each regex and include it directly in your js:

```js
// using natural-regex
const LoremFooOrBar = NaturalRegex.from('starts with "Lorem", then space and then "foo" or "bar"');
LoremFooOrBar.test('Lorem bar'); // this evaluates true
LoremFooOrBar.test('Lorem text'); // this evaluates false

// using natural-regex-cli
const LoremFooOrBar = new RegExp(...); // compiled output from cli as param
LoremFooOrBar.test('Lorem bar'); // this evaluates true
LoremFooOrBar.test('Lorem text'); // this evaluates false
```

Using this mechanism and keeping a file with all your `NaturalRegex`, you have the maximum performance and a documentation file, since they are self documentating. More information can be found [here](https://github.com/mbasso/natural-regex/wiki/Cli)