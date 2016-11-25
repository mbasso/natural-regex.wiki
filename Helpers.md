An helper is basically a complex operand that represents a common pattern that we might want to test frequently, for example `email`, `html tag`, `url` and so on.
Here is the complete list of our helpers with their description

- Base Helpers
  - [letter](#letter)
  - [uppercase letter](#uppercaseletter)
  - [lowercase letter](#lowercaseletter)
  - [word](#word)
  - [uppercase word](#uppercaseword)
  - [lowercase word](#lowercaseletter)
  - [number](#number)
  - [negative number](#negativenumber)
  - [positive number](#positivenumber)
  - [decimal](#decimal)
  - [negative decimal](#positidecimal)
  - [positive decimal](#positivedecimal)
- Complex Helpers
  - [html tag](#htmltag)
  - [ip address](#ipaddress)
  - [url](#url)
  - [email](#email)
  - [slug](#slug)
  - [hex](#hex)
- Date Helpers
  - ...
  
## Base Helpers

### [letter](#letter)

Matches a single a-z letter (case-insensitive).

```js
const letter = NaturalRegex.from('letter');
letter.test('9'); // false
letter.test('A'); // true
letter.test('a'); // true
```

### [uppercase letter](#uppercaseletter)

Matches a single a-z uppercase letter.

```js
const letter = NaturalRegex.from('uppercase letter');
letter.test('9'); // false
letter.test('A'); // true
letter.test('a'); // false
```

### [lowercase letter](#lowercaseletter)

Matches a single a-z lowercase letter.

```js
const letter = NaturalRegex.from('lowercase letter');
letter.test('9'); // false
letter.test('A'); // false
letter.test('a'); // true
```

### [word](#word)

Matches a word a-z word (case-insensitive).

```js
const word = NaturalRegex.from('word');
word.test('foo'); // true
word.test('Foo'); // true
word.test('FOO'); // true
word.test('foo2'); // false
```

### [uppercase word](#uppercaseword)

Matches a word a-z uppercase word.

```js
const word = NaturalRegex.from('uppercase word');
word.test('foo'); // false
word.test('Foo'); // false
word.test('FOO'); // true
word.test('foo2'); // false
```

### [lowercase word](#lowercaseword)

Matches a word a-z lowercase word.

```js
const word = NaturalRegex.from('lowercase word');
word.test('foo'); // true
word.test('Foo'); // false
word.test('FOO'); // false
word.test('foo2'); // false
```

### [number](#number)

Matches a single positive or negative integer.

```js
const number = NaturalRegex.from('number');
number.test('9'); // true
number.test('-9'); // true
number.test('-1.3'); // false
```

### [positive number](#positivenumber)

Matches a single positive integer.

```js
const number = NaturalRegex.from('positive number');
number.test('9'); // true
number.test('-9'); // false
number.test('-1.3'); // false
```

### [negative number](#negativenumber)

Matches a single negative integer.

```js
const number = NaturalRegex.from('negative number');
number.test('9'); // false
number.test('-9'); // true
number.test('-1.3'); // false
```

### [decimal](#decimal)

Matches a single positive or negative decimal with `.` as separator.

```js
const decimal = NaturalRegex.from('decimal');
decimal.test('10'); // true
decimal.test('-10'); // true
decimal.test('0.10'); // true
decimal.test('123.5'); // true
decimal.test('123,5'); // false
```

### [positive decimal](#positivedecimal)

Matches a single positive decimal with `.` as separator.

```js
const decimal = NaturalRegex.from('decimal');
decimal.test('10'); // true
decimal.test('-10'); // false
decimal.test('0.10'); // true
decimal.test('123.5'); // true
decimal.test('123,5'); // false
```

### [negative decimal](#negativedecimal)

Matches a single negative decimal with `.` as separator.

```js
const decimal = NaturalRegex.from('decimal');
decimal.test('10'); // false
decimal.test('-10'); // true
decimal.test('0.10'); // false
decimal.test('123.5'); // false
decimal.test('123,5'); // false
```

## Complex Helpers

### [html tag](#htmltag)

Matches a single html tag and all its children.

```js
const htmlTag = NaturalRegex.from('html tag');
htmlTag.test('<div>foo</div>'); // true
htmlTag.test('<img src="foo.png" />'); // true
htmlTag.test('<div><img src="foo.png" /></div>'); // true
htmlTag.test('<span foo="bar"'); // false
htmlTag.test('<div>foo</div><div>bar</div>'); // false
```

### [ip address](#ipaddress)

Matches an ip address.

```js
const ipAddress = NaturalRegex.from('ip address');
ipAddress.test('255.255.255.255'); // true
ipAddress.test('256.256.256.256'); // false
```

### [url](#url)

Matches a url. http, https or nothing. Other protocols are not supported at the moment.

```js
const hex = NaturalRegex.from('email');
url.test('http://foo.bar/lorem'); // true
url.test('https://foo.bar/lorem.exp'); // true
url.test('foo.bar/lorem'); // true
url.test('http://foo/lorem'); // false
```

### [email](#email)

Matches an email.

```js
const hex = NaturalRegex.from('email');
email.test('foo@bar.com'); // true
email.test('foo@bar'); // false
email.test('foo@bar.loremipsum'); // false
```

### [slug](#slug)

Matches a slug (lowercase letters, numbers and -).

```js
const slug = NaturalRegex.from('slug');
ipAddress.test('foo-bar-lorem'); // true
ipAddress.test('foo_bar_lorem'); // false
```

### [hex](#hex)

Matches an hex, starts with # and then has 3 or 6 values.

```js
const hex = NaturalRegex.from('hex');
hex.test('#AF32B3'); // true
hex.test('#AF3'); // true
hex.test('#1234567'); // false
hex.test('#ZZZZZZ'); // false
```

## Date Helpers