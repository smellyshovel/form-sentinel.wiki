In order to add validation constraints to your form you have to define the `validationRules` property of your form instance.

The given value's type **must** be `object`:
```javascript
form.validationRules = {};
```

Above and beneath we assume that the `form` variable contains an instance of `HTMLFormElement` object, gotten, for example, this way: `let form = document.querySelector("#id-of-the-form")`.

> *Notice*, that you won't get any error message if your `validationRules` object is empty.

## The structure of the object

The `validationRules` object may only contain properties that are actual `names` of the fields of your `form`.

For example, if we have such HTML code,
```html
<form>
    <input type="text" name="text-field-one">
    <input type="text" name="text-field-two">
</form>
```
then the `validationRules` property may be defined as this:
```javascript
form.validationRules = {
    "text-field-one": {},
    "text-field-two": {}
};
```
It's not necessary to define properties for *each* `input` in your form though. You can also specify only those that you want to validate:
```javascript
form.validationRules = {
    "text-field-two": {}
};
```
This will work as well.

> *Notice* also, that you won't get any error messages if you specify the name of an unexisting `input` element. This constraints will just be ignored:
> ```javascript
> form.validationRules = {
>     "text-field-three": {} // the input with the name `text-field-three` doesn't exist
> };
> ```
> Won't cause any errors.

## The structure of the single property of the `validationRules` object

As you may have been noticed already, each of the properties of the `validationRules` object are `object`'s as well. Futhermore, their types **must** be `object`'s, no exceptions. Each of those contains names (of `string` type) of the validation constraints and the `messages` object optional.
```javascript
form.validationRules = {
    "text-field-two": {
        length: {is: 5},
        messages: {
            length: "must be 5 characters long"
        }
    }
};
```

Every constraint has its own possible values and are described in [Available Constraints](https://github.com/smellyshovel/form-sentinel/wiki/Available-Constraints) article.