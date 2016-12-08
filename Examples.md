- [Validate function arguments](#functionarguments)
- [Validate HTML 4 ids](#htmlids)
- [Validate form](#form)
- [Replace strings](#replace)

### <a name="functionarguments">Validate function arguments</a>
Supposing that we have a function that makes an element draggable and accepts two arguments:
- `element`: the element that we want to drag.
- `axis`: a string that determines which axis the draggable can move, can be one of "x", "y" or "both".

we can validate `axis` parameter as follows

```js
function makeDraggable(element, axis) {
  const isAxisValid = NaturalRegex
                                .from('start, x or y or "both", end.')
                                .test(axis);
  if (!isAxisValid) {
    throw new Error('axis parameter is not valid');
  }
}
```

### <a name="htmlids">Validate HTML 4 ids</a>
Supposing that we want to validate an id in HTML 4 (we are not using HTML 5 because is more permissive, we want to build a quite complex regex) and we have this specification

> ID and NAME tokens must begin with a letter ([A-Za-z]) and may be followed by any number of letters, digits ([0-9]), hyphens ("-"), underscores ("_"), colons (":"), and periods (".").

We can write the following

```js
const htmlId = NaturalRegex.from(`
  starts with letter,
    group
      letter or digit or - or _ or : or .
    end group
  optional more times,
  end
`);
htmlId.test('4_foo'); // false
htmlId.test('bar_foo'); // true
```

### <a name="form">Validate form</a>
Validate a text field using helpers is very simple, you can validate email and date field instantly

```js
function validateForm() {
  const form = document.forms['exampleForm'];
  const isEmailValid = NaturalRegex
                                .from('starts with email, end')
                                .test(form.email.value);
  const isDateValid = NaturalRegex
                                .from('starts with dd/MM/yyyy, end')
                                .test(form.date.value);
  if (!isEmailValid || !isDateValid) {
    throw new Error('values are not valid');
  }
}
```

### <a name="replace">Replace strings</a>

```js
NaturalRegex.replace({
  string: 'Examples with foo are awesome',
  match: '"foo"',
  replace: 'bar',
});
// 'Examples with bar are awesome'
```