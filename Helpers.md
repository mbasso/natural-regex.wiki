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
  - [ipv4](#ipv4)
  - [ipv6](#ipv6)
  - [ip address](#ipaddress)
  - [mac address](#macaddress)
  - [url](#url)
  - [hostname](#hostname)
  - [email](#email)
  - [locale](#locale)
  - [latitude](#latitude)
  - [longitude](#longitude)
  - [bic](#bic)
  - [iban](#iban)
  - [uuid](#uuid)
  - [guid](#guid)
  - [slug](#slug)
  - [hex](#hex)
  - [color name](#colorname)
  - [Zip/postal code](#zippostalcode)
    - [us zip/postal code](#uszipcode)
    - [canadian zip/postal code](#canadianpostalcode)
    - [uk zip/postal code](#ukpostalcode)
    - [brazilian zip/postal code](#brazilianpostalcode)
  - [brainfuck code](#brainfuckcode)
  - [morse code](#morsecode)
  - [youtube channel](#youtubechannel)
  - [youtube video](#youtubevideo)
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

### <a name="ipv4">ipv4</a>

Matches an [ipv4](#ipv4) address.

```js
const ipAddress = NaturalRegex.from('ipv4');
ipAddress.test('255.255.255.255'); // true
ipAddress.test('256.256.256.256'); // false
```

### <a name="ipv6">ipv6</a>

Matches an [ipv6](#ipv6) address.

```js
const ipAddress = NaturalRegex.from('ipv6');
ipAddress.test('2001:db8:85a3:8d3:1319:8a2e:370:7348'); // true
ipAddress.test('2001:db8:85a3::8a2e:370:7334'); // true
ipAddress.test('2001:db8:85a3::8a2g:370:7334'); // false, contains a "g"
```

### <a name="ipaddress">ip address</a>

Matches an [ipv4](#ipv4) or and [ipv6](#ipv6).

```js
const ipAddress = NaturalRegex.from('ip address');
ipAddress.test('255.255.255.255'); // true
ipAddress.test('2001:db8:85a3:8d3:1319:8a2e:370:7348'); // true
```

### <a name="macaddress">mac address</a>

Matches a mac address with uppercase, lowercase letters and : or - as separator.

```js
const macAddress = NaturalRegex.from('macaddress');
macAddress.test('3D:F2:C9:A6:B3:4F'); // true
macAddress.test('3D-F2-C9-A6-B3-4F'); // true
macAddress.test('3Z-F2-C9-A6-X3-4F'); // false
macAddress.test('3D.F2.C9.A6.B3.4F'); // false
```

### <a name="url">url</a>

Matches a url. http, https or nothing. Other protocols are not supported at the moment.

```js
const hex = NaturalRegex.from('url');
url.test('http://foo.bar/lorem'); // true
url.test('https://foo.bar/lorem.exp'); // true
url.test('foo.bar/lorem'); // true
url.test('http://foo/lorem'); // false
```

### <a name="hostname">hostname</a>

Matches an hostname.

```js
const hostname = NaturalRegex.from('hostname');
hostname.test('example.org'); // true
hostname.test('www.foo.bar'); // true
hostname.test('foo.'); // false
```

### <a name="email">email</a>

Matches an email.

```js
const hex = NaturalRegex.from('email');
email.test('foo@bar.com'); // true
email.test('foo@bar..loremipsum'); // false
```

### <a name="locale">locale</a>

Matches a locale composed by two lowercase letters and eventually a minus with two uppercase letters.

```js
const locale = NaturalRegex.from('start, locale, end');
locale.test('en-US'); // true
locale.test('en'); // true
locale.test('en-us'); // false
```

### <a name="latitude">latitude</a>

Matches a latitude.

```js
const latitude = NaturalRegex.from('start, latitude, end');
latitude.test('+90.0'); // true
latitude.test('-90.000'); // true
latitude.test('45'); // true
latitude.test('-90'); // true
latitude.test('+90'); // true
latitude.test('47.1231231'); // true
latitude.test('-90.'); // false
latitude.test('-91'); // false
latitude.test('+90.1'); // false
latitude.test('045'); // false
```

### <a name="longitude">longitude</a>

Matches a longitude.

```js
const longitude = NaturalRegex.from('start, longitude, end');
longitude.test('-127.554334'); // true
longitude.test('180'); // true
longitude.test('-180'); // true
longitude.test('-180.0000'); // true
longitude.test('+180'); // true
longitude.test('179.99999999'); // true
longitude.test('-190.'); // false
longitude.test('200.111'); // false
longitude.test('.123456'); // false
longitude.test('180.'); // false
```

### <a name="bic">bic</a>

Matches a bank identifier code.

```js
const bic = NaturalRegex.from('bic');
bic.test('DABAIE2D'); // true
bic.test('AAAAAAAAAAA'); // true
bic.test('DABAIED'); // false
```

### <a name="iban">iban</a>

Matches an iban.

```js
const iban = NaturalRegex.from('iban');
iban.test('GB29RBOS60161331926819'); // true
iban.test('TR330006100519786457841326'); // true
iban.test('R330006100519786457841326'); // false
```

### <a name="uuid">uuid</a>

Matches a uuid, brackets and Guid.Empty are not valid, see [guid](#guid) instead.

```js
const uuid = NaturalRegex.from('uuid');
uuid.test('53fa9fa7-7b71-41c1-bb5b-306f4bf25aa4'); // true
uuid.test('53FA9FA7-7B71-41C1-BB5B-306F4BF25AA4'); // true
uuid.test('00000000-0000-0000-0000-000000000000'); // false
uuid.test('53fa9fa7-7b71-61c1-bb5b-306f4bf25aa4'); // false, version char is invalid in "61c1"
```

### <a name="guid">guid</a>

Matches a uuid, or Guid.Empty (all zeros). Brackets are not valid.

```js
const guid = NaturalRegex.from('guid');
guid.test('53fa9fa7-7b71-41c1-bb5b-306f4bf25aa4'); // true
guid.test('53FA9FA7-7B71-41C1-BB5B-306F4BF25AA4'); // true
guid.test('00000000-0000-0000-0000-000000000000'); // true
guid.test('53fa9fa7-7b71-61c1-bb5b-306f4bf25aa4'); // false, version char is invalid in "61c1"
```

### <a name="slug">slug</a>

Matches a slug (lowercase letters, numbers and -).

```js
const slug = NaturalRegex.from('slug');
slug.test('foo-bar-lorem'); // true
slug.test('foo_bar_lorem'); // false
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

### <a name="colorname">color name</a>

Matches a color name defined in the list below.

```js
const colorName = NaturalRegex.from('color name');
colorName.test('white'); // true
colorName.test('blue'); // true
colorName.test('foo'); // false
```

Here is the list of the color names:

|Color |
|------|
|aliceblue|
|antiquewhite|
|aqua|
|aquamarine|
|azure|
|beige|
|bisque|
|black|
|blanchedalmond|
|blue|
|blueviolet|
|brown|
|burlywood|
|cadetblue|
|chartreuse|
|chocolate|
|coral|
|cornflowerblue|
|cornsilk|
|crimson|
|cyan|
|darkblue|
|darkcyan|
|darkgoldenrod|
|darkgray|
|darkgreen|
|darkgrey|
|darkkhaki|
|darkmagenta|
|darkolivegreen|
|darkorange|
|darkorchid|
|darkred|
|darksalmon|
|darkseagreen|
|darkslateblue|
|darkslategray|
|darkslategrey|
|darkturquoise|
|darkviolet|
|deeppink|
|deepskyblue|
|dimgray|
|dimgrey|
|dodgerblue|
|firebrick|
|floralwhite|
|forestgreen|
|fuchsia|
|gainsboro|
|ghostwhite|
|gold|
|goldenrod|
|gray|
|green|
|greenyellow|
|grey|
|honeydew|
|hotpink|
|indianred|
|indigo|
|ivory|
|khaki|
|lavender|
|lavenderblush|
|lawngreen|
|lemonchiffon|
|lightblue|
|lightcoral|
|lightcyan|
|lightgoldenrodyellow|
|lightgray|
|lightgreen|
|lightgrey|
|lightpink|
|lightsalmon|
|lightseagreen|
|lightskyblue|
|lightslategray|
|lightslategrey|
|lightsteelblue|
|lightyellow|
|lime|
|limegreen|
|linen|
|magenta|
|maroon|
|mediumaquamarine|
|mediumblue|
|mediumorchid|
|mediumpurple|
|mediumseagreen|
|mediumslateblue|
|mediumspringgreen|
|mediumturquoise|
|mediumvioletred|
|midnightblue|
|mintcream|
|mistyrose|
|moccasin|
|navajowhite|
|navy|
|oldlace|
|olive|
|olivedrab|
|orange|
|orangered|
|orchid|
|palegoldenrod|
|palegreen|
|paleturquoise|
|palevioletred|
|papayawhip|
|peachpuff|
|peru|
|pink|
|plum|
|powderblue|
|purple|
|rebeccapurple|
|red|
|rosybrown|
|royalblue|
|saddlebrown|
|salmon|
|sandybrown|
|seagreen|
|seashell|
|sienna|
|silver|
|skyblue|
|slateblue|
|slategray|
|slategrey|
|snow|
|springgreen|
|steelblue|
|tan|
|teal|
|thistle|
|tomato|
|turquoise|
|violet|
|wheat|
|white|
|whitesmoke|
|yellow|
|yellowgreen|

### <a name="zippostalcode">Zip/postal code</a>

### <a name="uszipcode">us zip code</a>

Matches a United States ZIP code.

```js
const code = NaturalRegex.from('us zip code');
code.test('54365-2005'); // true
code.test('54365'); // true
code.test('54365-43'); // false
code.test('5436-2005'); // false
```

### <a name="canadianpostalcode">canadian postal code</a>

Matches a canadian postal code.

```js
const code = NaturalRegex.from('canadian postal code');
code.test('J8A0Y3'); // true
code.test('J8A023'); // false
code.test('JVA0Y3'); // false
```

### <a name="ukpostalcode">uk postal code</a>

Matches a uk postal code.

```js
const code = NaturalRegex.from('uk postal code');
code.test('CW3 9SS'); // true
code.test('SE5 0EG'); // true
code.test('SE50EG'); // true
code.test('WC2H 7LT'); // true
code.test('aWC2H 7LT'); // false
code.test('WC2H 7LTa'); // false
code.test('WC2H'); // false
```

### <a name="brazilianpostalcode">brazilian postal code</a>

Matches a brazilian postal code.

```js
const code = NaturalRegex.from('brazilian postal code');
code.test('00000-000'); // true
code.test('00000-00'); // false
code.test('0000-000'); // false
```

### <a name="brainfuckcode">brainfuck code</a>

Matches a [brainfuck](https://it.wikipedia.org/wiki/Brainfuck) code.

```js
const code = NaturalRegex.from('brainfuck code');
code.test(',>,,>++++++++[<------<------>>-]'); // true
code.test(',>,,>++++++!!$<------<------>>-]'); // false
```

### <a name="morsecode">morse code</a>

Matches a [morse](https://en.wikipedia.org/wiki/Morse_code) code.

```js
const code = NaturalRegex.from('morse code');
code.test('..-. --- ---'); // true
code.test('..-. !-- ---'); // false
```

### <a name="youtubechannel">youtube channel</a>

Matches a youtube channel url.

```js
const url = NaturalRegex.from('youtube channel');
url.test('https://www.youtube.com/channel/UCY41lZvsCbPNKVfuTA2HsnA'); // true
url.test('http://www.youtube.com/channel/UY41lZvsCbPNKVfuTA2HsnA'); // false
```

### <a name="youtubevideo">youtube video</a>

Matches a youtube video url.

```js
const url = NaturalRegex.from('youtube video');
url.test('https://youtu.be/TZeCUEZKoyk'); // true
url.test('http://youtu.be/TeCUEZKoyk'); // false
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
