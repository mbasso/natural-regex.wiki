Here you can find the list of the operators.

- [.](#point)
- [or](#or)
- [starts with](#startswith)
- [followed by](#followedby)
- [not followed by](#notfollowedby)
- [in charset: ... , ... and ... ;](#incharset)
- [not in charset: ... , ... and ... ;](#notincharset)
- [group ... end group](#group)
- [optional more times](#optionalmoretimes)
- [required one or more times](#requiredoneormoretimes)
- [optional one time](#optionalonetime)
- [times](#times)
- [(smallest)](#smallest)
- [minimum length](#minimumlength)
- [length](#length)
- [from ... to ...](#fromto)
- [length from ... to ...](#lengthfromto)
- [for ... times](#fortimes)

- [Separators](#separators)

### <a name="or">or</a>
`e or e` matches only one between the first and the second `e`. For example, if we want to match only one between `foo` and `bar` we can write:

```js
  const fooOrBar = NaturalRegex.from('"foo" or "bar"');
  fooOrBar.test('foo'); // true
  fooOrBar.test('bar'); // true
  fooOrBar.test('foobar'); // false
  fooOrBar.test('foofoo'); // false
```

### <a name="startswith">starts with</a>
`starts with e` indicates that a string must start with the given expression. Reminding to [start](https://github.com/mbasso/natural-regex/wiki/Operands#start) operands, these 2 are equal:

```js
  NaturalRegex.from('start, "foo"');
  NaturalRegex.from('starts with "foo"');
```

### <a name="separators">Separators</a>
A separator is a special character that can be used to chain 2 expressions or to maintain a natural notation.
For example, reminding that a string is an expression, we can match "foobar" or "foolorem" in 2 ways:

```js
  NaturalRegex.from('"foobar" or "foolorem"');
  // or
  NaturalRegex.from('"foo" and then "bar" or "lorem"');
```

Here is the list of the available separators

|Separator    |Usage        |
|-------------|-------------|
|`,`          |`e , e`      |
|`and`        |`e and e`    |
|`then`       |`e then e`   |
|`, then`     |`e , then e` |
|`, and`      |`e , and e`  |