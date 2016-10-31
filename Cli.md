As we said in the previous section natural-regex is also available as a [command line tool](https://github.com/mbasso/natural-regex-cli) from [npm](https://www.npmjs.com/package/natural-regex). Using this, you can easily try your regex without running your app, so, it is an interesting tool for this reason. There are also performance reasons that we have explained [here](https://github.com/mbasso/natural-regex/wiki/Getting-Started).

To install the cli, you can simply run the following:

```bash
npm install -g natural-regex-cli
```

Now, the cli is available in your pc and from the terminal you can run:

```bash
natural-regex --parse "starts with \"Lorem\", then space and then \"foo\" or \"bar\""
^(Lorem)\s(foo|bar) // this is the string that represents the regex
```

Here is the table of the parameters:

// TODO