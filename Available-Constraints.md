All the fields that could be validated via Form Sentinel are devided into 2 groups: *single* fields and *multiple* fields.
1. *Single* fields are the fields with type of:
    * `text`
    * `password`
    * `hidden`
    * `email`
    * `number`
    * `search`
    * `tel`
    * `url`
1. *Multiple* fields are the fields with type of:
    * `checkbox`
    * `radio`

Such a division is due to the naming convention of HTML `input` elements. In particular you can give the same `name` attribute to several `input`'s with type of `checkbox` or `radio`:
```html
<form>
    <input type="checkbox" name="check" value="1">
    <input type="checkbox" name="check" value="2">
    <!-- OK -->
</form>
```
but you can't do this with, for exmple, two fields with type of `text`:
```html
<form>
    <input type="text" name="text-field">
    <input type="text" name="text-field">
    <!-- BAD -->
</form>
```

The other reason is that you probably won't want to check the value of the picked by user `radio` button's value to exactly match the specified length (cause you specifying them manually when writing your HTML). Nevertheless, you may want to make sure that user didn't change the value of `radio` button in his browser before form submission.

So in this case we need to separate available validation constraints for *single* fieldes from *multiple* ones.

## Available validations for *single* fields
Available validation for *single* fields are:
* [presence](#presence-validation)
* [absence](#absence-validation)
* [length](#length-validation)
* [numericality](#)
* [confirms](#)
* [format](#)

(Click on the validation constraint name to get additional information about it)

## Available validations for *multiple* fields
There is only one available validation right now, but, frankly speaking, it covers all that you might need to check, I hope:
* [check](#)

(Click on the validation constraint name to get additional information about it)

## *Single* validations described
### [`presence` validation](#presence-validation)
_Makes sure that certain field is not empty._

_Possible values:_
1. `boolean`  
    If type of value is `boolean` and the value is `true` then validation will be failed if this field is empty.
1. `array`
    `presence` validation can also handle an `array` value. In this case the first element must be `true` (of type `boolean`) and the second is ["trim object"](#trim-object).

_Examples:_
```javascript
presence: true
```
```javascript
presence: [true, {trim: true}]
```

### [`absence` validation](#absence-validation)
_Opposite to `presence` validation. Makes sure that certain field **is** empty._

_Possible values:_
1. `boolean`  
    If type of value is `boolean` and the value is `true` then validation will be failed if this field *is not* empty.
1. `array`
    `absence` validation can also handle an `array` value. In this case the first element must be `true` (of type `boolean`) and the second is ["trim object"](#trim-object).

_Examples:_
```javascript
absence: true
```
```javascript
absence: [true, {trim: true}]
```

### [`length` validation](#length-validation)
_Makes sure that the value of the field is long/short enough_

_Possible values:_
1. `object`  
    This object may contain *only* one of three following properties. Other will be ignored.
    * is  
      If the `length` property is an object with `is` property of type `number` and defined above others then validation will be failed if the length of the field's value doesn't exactly match the given in `is` property length.
    * in
      If the `length` property is an object with `in` property of type `array` and defined above others then validation will be failed if the length of the field's value is not between `in[0]` and `in[1]`.
    * minimum or maximum (or both)
      If the `length` property is an object with `minimum` or `maximum` property of type `number` (or both of then) and defined above others then validation will be failed if the length of the field's value is less than `minimum` value or more than `maximum`.

Each of this objects may also optionally contain a trim property like the one in the ["trim object"](#trim-object).

_Examples:_
```javascript
length: {is: 3, trim: true}
```
```javascript
length: {in: [3, 5]}
```
```javascript
length: {maximum: 5}
```
```javascript
length: {minimum: 3, maximum: 5, trim: true}
```

## *Multiple* validations described