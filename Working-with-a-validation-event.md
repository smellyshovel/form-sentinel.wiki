In order to catch a `validation` event you can add the `validation` `event listener` to the `form`:
```javascript
form.addEventListener("validation", function(event) {
    // callback goes here
});
```

You can now find which event toggled the validation and was the validation successful or not in `event.detail` object.

## `event.detail`
The `event.detail` object contains 2 properties:
1. [`toggledBy`](#toggled-by)
1. [`validation`](#validation)

### [`toggledBy` property](#toggled-by)
This property contains a string that represents an event that toggled this validation to happen. Usually you will use it to determine whether the validation has been caused by the form submittion to submit the form manually, like this:
```javascript
form.addEventListener("validation", function(event) {
    if (event.detail.validation.passed) {
        if (event.detail.toggledBy == "submit") form.submit(); // *
    }
});
```

Condition in line (\*) is very important if you want to submit your form only if user already tried to submit it causing the validation to happen by this. But if validation has been caused by for example `keyup` event you probably don't want to submit the form in this case.

### [`validation` property](#validation)
Validation property is an object too and it has 2 main properties you will work with. This are `passed` and `failed`. This properties are always opposite one to another. You can use both of them or you can use some definite one:
```javascript
form.addEventListener("validation", function(event) {
    if (event.detail.validation.passed) {
        // callback for passed validation
    } else {
        // callback for failed validation
    }
});
```

or

```javascript
form.addEventListener("validation", function(event) {
    if (event.detail.validation.failed) {
        // callback for failed validation
    } else if (event.detail.validation.passed) {
        // callback for passed validation
    }
});
```

or just some definite (for debugging purposes for example)

```javascript
form.addEventListener("validation", function(event) {
    if (event.detail.validation.failed) {
        // callback for failed validation
    }
});
```

This are all the same.

## New properties in the `form`
After the validation happened the `form` will then have two additional properties:
1. `fieldsWithErrors`

    This property returns an `array` of all the fields that have any validation errors.

    ```javascript
    form.fieldsWithErrors;
    // an array of all the fields that have at least one error
    ```

    > *Notice*, that for [multiple](#) fields there will be only the first instance of set in array.

1. `correctedFields`

    This property returns an array of all the fields that previously had at least one error and now have no errors at all.

    ```javascript
    form.correctedFields;
    // an array of all the fields that have no errors but had them previously
    ```

    > *Notice*, that for [multiple](#) fields there will be only the first instance of set in array.

## Error messages
All the error messages for the definite field are stored in the `validationErrors` property of this field. The value of this property is always an `array`. An empty one or with `string`s.

## Examples of usage

```javascript
form.addEventListener("validation", function(event) {
    if (event.detail.validation.passed) {
        makeSmtnWithCorrectedFields(form.correctedFields);
        if (event.detail.toggledBy === "submit") form.submit();
    } else {
        makeSmtnWithCorrectedFields(form.correctedFields);
        makeSmtnWithFieldsWithErrors(this.fieldsWithErrors);
    }
});
```