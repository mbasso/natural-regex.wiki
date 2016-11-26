- [start](#start)
- [end](#end)
- [{number}](#number)
- [vertical tab](#verticaltab)
- [tab](#tab)
- [alphanumeric](#alphanumeric)
- [non letter](#nonletter)
- [space](#space)
- [white space](#whitespace)
- [null, nothing, nil](#null)
- [newline, return](#newline)
- [line feed](#linefeed)
- [form feed](#formfeed)
- [non digit](#nondigit)
- [digit](#digit)
- [backspace](#backspace)
- [any character](#anycharacter)
- [hex](#hex)
- [control character](#controlcharacter)
- [characters](#characters)

### <a name="characters">characters</a>
In natural regex a single character always represents an operand, this means that you can do something like this:

```js
const a = NaturalRegex.from('a');
a.test('a'); // true
a.test('b'); // false
```

In addition to this, there are some character that can be represented with a natural notation.
For example, you can match a comma with `comma` or with `,`.
Here is an example:

```js
const comma = NaturalRegex.from(',');
const comma = NaturalRegex.from('comma');
```

The following table has all the characters that can be represented in this way

|Character    |Natural notation       |
|-------------|-----------------------|
|`,`          |`comma`                |
|`.`          |`point`                |
|`;`          |`semicolon`            |
|`^`          |`caret`                |
|`+`          |`plus`                 |
|`-`          |`minus`                |
|`*`          |`asterisk`             |
|`?`          |`question mark`        |
|`(`          |`left round bracket`   |
|`)`          |`right round bracket`  |
|`{`          |`left curly bracket`   |
|`}`          |`right curly bracket`  |
|`[`          |`left square bracket`  |
|`]`          |`right square bracket` |
|`:`          |`colon`                |
|`!`          |`exclamation mark`     |
|`$`          |`dollar`               |
|`|`          |`pipe`                 |
|`"`          |`quotation mark`       |
|`\`          |`backslash`            |
|`/`          |`slash`                |
