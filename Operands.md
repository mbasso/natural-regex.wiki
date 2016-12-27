Here you can find the list of the operands. Please note that for the complex ones, called `Helpers`, we have a separate list defined [here](https://github.com/mbasso/natural-regex/wiki/Helpers)

- [numbers](#number)
- [characters](#characters)
- [words](#words)
- [start](#start)
- [end](#end)
- [space](#space)
- [non space](#nonspace)
- [alphanumeric](#alphanumeric)
- [non alphanumeric](#nonalphanumeric)
- [digit](#digit)
- [non digit](#nondigit)
- [any character](#anycharacter)
- [from {char/number} to {char/number}](#range)
- [tab](#tab)
- [vertical tab](#verticaltab)
- [null](#null)
- [return](#return)
- [newline, line feed](#linefeed)
- [form feed](#formfeed)
- [backspace](#backspace)
- [hex](#hex)
- [unicode](#unicode)
- [ctrl+](#ctrl)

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
|`_`          |`underscore`           |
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

### <a name="words">words</a>
In natural regex a word always represents an operand, this means that you can do something like this:

```js
const foo = NaturalRegex.from('foo');
foo.test('foo'); // true
foo.test('bar'); // false
```

A word can contain any character except "," and ".", if you want to use them, you can do something like this:

```js
const fooAndBar = NaturalRegex.from('foo, comma, space and then bar');
fooAndBar.test('foo, bar'); // true
```

If you want to match literally a word like "comma" that is a language keyword, or a word like "operand", that ends with the language keyword "and", you can escape it with double quotes:

```js
const comma = NaturalRegex.from('starts with "comma"');
comma.test('comma'); // true
comma.test(','); // false

const operand = NaturalRegex.from('operand'); // parsing error
const operand = NaturalRegex.from('"operand"'); // it works
```

### <a name="start">start</a>
Matches beginning of input. Without writing this, a regular expression can match a portion of text that is not necessary located at the beginning of the string.

```js
const oo = NaturalRegex.from('oo');
const startsWithOo = NaturalRegex.from('start, oo');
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

### <a name="space">space</a>
Matches an alphanumeric character, including space, tab, form feed, line feed.

```js
const space = NaturalRegex.from('space');
space.test(' '); // true
space.test('_'); // false
```

### <a name="nonspace">non space</a>
Matches any non space character.

```js
const nonSpace = NaturalRegex.from('non space');
nonSpace.test(' '); // false
nonSpace.test('_'); // true
```

### <a name="alphanumeric">alphanumeric</a>
Matches an alphanumeric character (lowercase and uppercaseletter from A to Z, numbers from 0 to 9 and underscore).

```js
const alphanumeric = NaturalRegex.from('alphanumeric');
alphanumeric.test('9'); // true
alphanumeric.test('_'); // true
alphanumeric.test('a'); // true
alphanumeric.test('&'); // false
```

### <a name="nonalphanumeric">non alphanumeric</a>
Matches any non alphanumeric character (anything except lowercase and uppercaseletter from A to Z, numbers from 0 to 9 and underscore).

```js
const nonAlphanumeric = NaturalRegex.from('non alphanumeric');
nonAlphanumeric.test('9'); // false
nonAlphanumeric.test('_'); // false
nonAlphanumeric.test('a'); // false
nonAlphanumeric.test('&'); // true
```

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
const nonDigit = NaturalRegex.from('non digit');
nonDigit.test('7'); // false
nonDigit.test('a'); // true
```

### <a name="anycharacter">any character</a>
Matches any character.

```js
const anycharacter = NaturalRegex.from('any character');
anycharacter.test('7'); // true
anycharacter.test('a'); // true
anycharacter.test('%'); // true
```

### <a name="range">from {char/number} to {char/number}</a>
Matches any character or number in the given range (case sensitive).

```js
// lowercase
const aToD = NaturalRegex.from('from a to d');
aToD.test('a'); // true
aToD.test('e'); // false, out of range
aToD.test('A'); // false, uppercase
// uppercase
const aToD = NaturalRegex.from('from A to Z');
// numbers
const zeroToFour = NaturalRegex.from('from 0 to 4');
aToD.test('0'); // true
aToD.test('5'); // false, out of range
```

### <a name="tab">tab</a>
Matches a tab (U+0009).

### <a name="verticaltab">vertical tab</a>
Matches a vertical tab (U+000B).

### <a name="null">null</a>
Matches a null character (U+0000).

### <a name="return">return</a>
Matches a carriage return (U+000D).

### <a name="linefeed">newline, line feed</a>
Matches a line feed (U+000D).

### <a name="formfeed">form feed</a>
Matches a form feed (U+000C).

### <a name="backspace">backspace</a>
Matches a backspace (U+0008).

### <a name="hex">hex</a>
Use hex with 2 or 4 hexadecimal digits to match the character with that code.

```js
// 61 is the hexademical representation of character 'a'
const a = NaturalRegex.from('hex 61');
a.test('a'); // true
a.test('b'); // false
```

### <a name="unicode">unicode</a>
Use unicode with 4 or 5 hexadecimal digits to match the character with that code.
This can be used only if sticky flag (y) is active. 

```js
// 0061 is the hexademical representation of character 'a'
const a = NaturalRegex.from('unicode 0061');
a.test('a'); // true
a.test('b'); // false
```

### <a name="ctrl">ctrl+</a>
Use ctrl+ with a letter from A to Z (uppercase) to match CTRL+letter.

```js
// this is the representation of CTRL+C
const ctrlC = NaturalRegex.from('ctrl+C');
```
