An helper is basically a complex operand that represents a common pattern that we might want to test frequently, for example `email`, `html tag`, `url` and so on.
Here is the complete list of our helpers with their description

- [Base Helpers](#basehelpers)
  - [anything](#anything)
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
  - [negative decimal](#negativedecimal)
  - [positive decimal](#positivedecimal)
- [Complex Helpers](#complexhelpers)
  - [html tag](#htmltag)
  - [ip address](#ipaddress)
  - [url](#url)
  - [email](#email)
  - [locale](#locale)
  - [slug](#slug)
  - [hex](#hex)
- [Date Helpers](#datehelpers)
  - [date](#date)
  - [dd, day](#dd)
  - [MM, month](#MM)
  - [yyyy, year](#yyyy)
  - [yy](#yy)
  - [hh, hours](#hh)
  - [mm, minutes](#mm)
  - [ss, seconds](#ss)
  - [combine date helpers](#combinedatehelpers)
  
## <a name="basehelpers">Base Helpers</a>

### <a name="anything">anything</a>

Matches anything.

```js
const anything = NaturalRegex.from('anything');
letter.test('foo bar'); // true
letter.test('foo'); // true
```

### <a name="letter">letter</a>

Matches a single a-z letter (case-insensitive).

```js
const letter = NaturalRegex.from('letter');
letter.test('9'); // false
letter.test('A'); // true
letter.test('a'); // true
```

### <a name="uppercaseletter">uppercase letter</a>

Matches a single a-z uppercase letter.

```js
const letter = NaturalRegex.from('uppercase letter');
letter.test('9'); // false
letter.test('A'); // true
letter.test('a'); // false
```

### <a name="lowercaseletter">lowercase letter</a>

Matches a single a-z lowercase letter.

```js
const letter = NaturalRegex.from('lowercase letter');
letter.test('9'); // false
letter.test('A'); // false
letter.test('a'); // true
```

### <a name="word">word</a>

Matches a word a-z word (case-insensitive).

```js
const word = NaturalRegex.from('word');
word.test('foo'); // true
word.test('Foo'); // true
word.test('FOO'); // true
word.test('foo2'); // false
```

### <a name="uppercaseword">uppercase word</a>

Matches a word a-z uppercase word.

```js
const word = NaturalRegex.from('uppercase word');
word.test('foo'); // false
word.test('Foo'); // false
word.test('FOO'); // true
word.test('foo2'); // false
```

### <a name="lowercaseword">lowercase word</a>

Matches a word a-z lowercase word.

```js
const word = NaturalRegex.from('lowercase word');
word.test('foo'); // true
word.test('Foo'); // false
word.test('FOO'); // false
word.test('foo2'); // false
```

### <a name="number">number</a>

Matches a single positive or negative integer.

```js
const number = NaturalRegex.from('number');
number.test('9'); // true
number.test('-9'); // true
number.test('-1.3'); // false
```

### <a name="positivenumber">positive number</a>

Matches a single positive integer.

```js
const number = NaturalRegex.from('positive number');
number.test('9'); // true
number.test('-9'); // false
number.test('-1.3'); // false
```

### <a name="negativenumber">negative number</a>

Matches a single negative integer.

```js
const number = NaturalRegex.from('negative number');
number.test('9'); // false
number.test('-9'); // true
number.test('-1.3'); // false
```

### <a name="decimal">decimal</a>

Matches a single positive or negative decimal with `.` as separator.

```js
const decimal = NaturalRegex.from('decimal');
decimal.test('10'); // true
decimal.test('-10'); // true
decimal.test('0.10'); // true
decimal.test('123.5'); // true
decimal.test('123,5'); // false
```

### <a name="positivedecimal">positive decimal</a>

Matches a single positive decimal with `.` as separator.

```js
const decimal = NaturalRegex.from('decimal');
decimal.test('10'); // true
decimal.test('-10'); // false
decimal.test('0.10'); // true
decimal.test('123.5'); // true
decimal.test('123,5'); // false
```

### <a name="negativedecimal">negative decimal</a>

Matches a single negative decimal with `.` as separator.

```js
const decimal = NaturalRegex.from('decimal');
decimal.test('10'); // false
decimal.test('-10'); // true
decimal.test('0.10'); // false
decimal.test('123.5'); // false
decimal.test('123,5'); // false
```

## <a name="complexhelpers">Complex Helpers</a>

### <a name="htmltag">html tag</a>

Matches a single html tag and all its children.

```js
const htmlTag = NaturalRegex.from('html tag');
htmlTag.test('<div>foo</div>'); // true
htmlTag.test('<img src="foo.png" />'); // true
htmlTag.test('<div><img src="foo.png" /></div>'); // true
htmlTag.test('<span foo="bar"'); // false
htmlTag.test('<div>foo</div><div>bar</div>'); // false
```

### <a name="ipaddress">ip address</a>

Matches an ip address.

```js
const ipAddress = NaturalRegex.from('ip address');
ipAddress.test('255.255.255.255'); // true
ipAddress.test('256.256.256.256'); // false
```

### <a name="url">url</a>

Matches a url. http, https or nothing. Other protocols are not supported at the moment.

```js
const hex = NaturalRegex.from('email');
url.test('http://foo.bar/lorem'); // true
url.test('https://foo.bar/lorem.exp'); // true
url.test('foo.bar/lorem'); // true
url.test('http://foo/lorem'); // false
```

### <a name="email">email</a>

Matches an email.

```js
const hex = NaturalRegex.from('email');
email.test('foo@bar.com'); // true
email.test('foo@bar'); // false
email.test('foo@bar.loremipsum'); // false
```

### <a name="locale">locale</a>

Matches a locale composed by two lowercase letters and eventually a minus with two uppercase letters.

```js
const locale = NaturalRegex.from('start, locale, end');
locale.test('en-US'); // true
locale.test('en'); // true
locale.test('en-us'); // false
```

### <a name="slug">slug</a>

Matches a slug (lowercase letters, numbers and -).

```js
const slug = NaturalRegex.from('slug');
ipAddress.test('foo-bar-lorem'); // true
ipAddress.test('foo_bar_lorem'); // false
```

### <a name="hex">hex</a>

Matches an hex, starts with # and then has 3 or 6 values.

```js
const hex = NaturalRegex.from('hex');
hex.test('#AF32B3'); // true
hex.test('#AF3'); // true
hex.test('#1234567'); // false
hex.test('#ZZZZZZ'); // false
```

## <a name="datehelpers">Date Helpers</a>
A date helper is a particular type of helper with additional grouping properties that you can find [here](#combinedatehelpers).

### <a name="date">date</a>

Matches a date in dd/MM/yyyy or dd-MM-yyyy format.

```js
const date = NaturalRegex.from('date');
date.test('01/12/2016'); // true
date.test('01-12-2016'); // true
date.test('01-13-2016'); // false
date.test('01.12.2016'); // false
```

### <a name="dd">dd, day</a>

Matches a day in numeric format.

```js
const day = NaturalRegex.from('MM');
// or with natural notation
// const day = NaturalRegex.from('mm');
day.test('01'); // true
day.test('12'); // true
day.test('1'); // false
day.test('13'); // false
```

### <a name="MM">MM, month</a>

Matches a month in numeric format.

```js
const month = NaturalRegex.from('MM');
// or with natural notation
// const month = NaturalRegex.from('mm');
month.test('01'); // true
month.test('12'); // true
month.test('1'); // false
month.test('13'); // false
```

### <a name="yyyy">yyyy, year</a>

Matches an year in numeric format, length 4.

```js
const year = NaturalRegex.from('yyyy');
// or with natural notation
// const year = NaturalRegex.from('year');
year.test('0000'); // true
year.test('2016'); // true
year.test('3000'); // true
year.test('96'); // false
```

### <a name="yy">yy</a>

Matches an year in numeric format, length 2.

```js
const year = NaturalRegex.from('yy');
year.test('00'); // true
year.test('16'); // true
year.test('2016'); // false
```

### <a name="hh">hh, hours</a>

Matches minutes in numeric format, from 0 to 12.

```js
const hours = NaturalRegex.from('hh');
// or with natural notation
// const hours = NaturalRegex.from('hours');
hours.test('00'); // false
hours.test('12'); // true
hours.test('13'); // false
```

### <a name="mm">mm, minutes</a>

Matches minutes in numeric format, from 00 to 59.

```js
const minutes = NaturalRegex.from('mm');
// or with natural notation
// const minutes = NaturalRegex.from('minutes');
minutes.test('00'); // true
minutes.test('05'); // true
minutes.test('59'); // true
minutes.test('0'); // false
minutes.test('62'); // false
```

### <a name="ss">ss, seconds</a>

Matches seconds in numeric format, from 00 to 59.

```js
const seconds = NaturalRegex.from('ss');
// or with natural notation
// const seconds = NaturalRegex.from('seconds');
seconds.test('00'); // true
seconds.test('05'); // true
seconds.test('59'); // true
seconds.test('0'); // false
seconds.test('62'); // false
```

### <a name="combinedatehelpers">combine date helpers</a>
In order to combine date helpers together you can use normal [operators](https://github.com/mbasso/natural-regex/wiki/Operators) or a set of special rules defined here:
- combine without additional syntax:

  ```js
  const time = NaturalRegex.from('yyyy MM dd');
  time.test('20161212'); // true
  ```
- combine with characters:

  ```js
  const date = NaturalRegex.from('yyyy/MM/dd');
  date.test('2016/12/12'); // true
  ```
