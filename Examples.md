- [Validate function arguments](#functionarguments)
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