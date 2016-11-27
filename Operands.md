- [start](#start)
- [end](#end)
- [numbers](#number)
- [characters](#characters)
- [tab](#tab)
- [vertical tab](#verticaltab)
- [alphanumeric](#alphanumeric)
  - [non letter](#nonletter)
- [space](#space)
  - [white space](#whitespace)
- [null](#null)
- [newline, return](#newline)
- [line feed](#linefeed)
- [form feed](#formfeed)
- [digit](#digit)
- [non digit](#nondigit)
- [backspace](#backspace)
- [any character](#anycharacter)
- [hex](#hex)
- [ctrl+](#ctrl)

### <a name="start">start</a>
Matches beginning of input. Without writing this, a regular expression can match a portion of text that is not necessary located at the beginning of the string.

```js
const oo = NaturalRegex.from('"oo"');
const startsWithOo = NaturalRegex.from('start, "oo"');
oo.test('foo'); // true, matches oo in foo
startsWithOo.test('foo'); // false, oo not at the beginning of the string
```

### <a name="end">end</a>
Matches end of input. Without writing this, the string can contains other character after the match.

```js
const oo = NaturalRegex.from('oo');
const endsWithOo = NaturalRegex.from('oo, end');
oo.test('foo bar'); // true, matches oo in foo
endsWithOo.test('foo bar'); // false, oo not at the end of the string
```

### <a name="number">number</a>
In natural regex a number always represents an operand, this means that you can do something like this:

```js
const number = NaturalRegex.from('49');
number.test('49'); // true
number.test('50'); // false
```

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
|`*`          |`asterisk`, `star`     |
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

### <a name="tab">tab</a>
Matches a tab (U+0009).

### <a name="verticaltab">vertical tab</a>
Matches a vertical tab (U+000B).

### <a name="alphanumeric">alphanumeric</a>
Matches an alphanumeric character (lowercase and uppercaseletter from A to Z, numbers from 0 to 9 and underscore).

```js
const a = NaturalRegex.from('alphanumeric');
a.test('9'); // true
a.test('_'); // true
a.test('a'); // true
a.test('&'); // false
```

### <a name="space">space</a>
Matches an alphanumeric character, including space, tab, form feed, line feed.

```js
const a = NaturalRegex.from('space');
a.test(' '); // true
a.test('_'); // false
```

### <a name="null">null</a>
Matches a null character (U+0000).

### <a name="newline">newline, return</a>
Matches a carriage return (U+000D).

### <a name="linefeed">line feed</a>
Matches a line feed (U+000D).

### <a name="formfeed">form feed</a>
Matches a form feed (U+000C).

### <a name="digit">digit</a>
Matches a single digit character (number from 0 to 9).

```js
const digit = NaturalRegex.from('digit');
digit.test('7'); // true
digit.test('a'); // false
```

### <a name="nondigit">non digit</a>
Matches any non digit character (anything except numbers from 0 to 9).

```js
const digit = NaturalRegex.from('non digit');
digit.test('7'); // false
digit.test('a'); // true
```

### <a name="backspace">backspace</a>
Matches a backspace (U+0008).

### <a name="anycharacter">any character</a>
Matches any character.

```js
const anycharacter = NaturalRegex.from('any character');
anycharacter.test('7'); // true
anycharacter.test('a'); // true
anycharacter.test('%'); // true
```

### <a name="hex">hex</a>
Use hex with a 2 or 4 hexademical digits to match the character with that code.

```js
// 61 is the hexademical representation of character 'a'
const a = NaturalRegex.from('hex 61');
a.test('a'); // true
a.test('b'); // false
```

### <a name="ctrl">ctrl+</a>
Use ctrl+ with a letter from A to Z (uppercase) to match CTRL+letter.

```js
// this is the representation of CTRL+C
const ctrlC = NaturalRegex.from('ctrl+C');
```
