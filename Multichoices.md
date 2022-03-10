# Multichoice

## 

## Limit the number of checked values

The multichoices in LRE can be limited with various rules with the method `multichoice.maxChoiceNb()`

### Simple limit by number
`multichoice.maxChoiceNb(number)`
* `number` : the maximum number of checked values

Example : 
```js
init = lre(function (sheet) {
    const theChoice = sheet.initMultiChoice('theChoice');
    theChoice.setChoices({
        "1": 'First element',
        "2": 'Second element',
        "3": 'Third element',
        "4": 'Fourth element',
        "5": 'Fifth element',
    });
    theChoice.maxChoiceNb(3);
});
```
[[https://github.com/guiled/LRE/blob/main/docs/assets/multichoice_simple.gif|alt=Simple multichoice limitation]]

### Limit by dynamic number
`multichoice.maxChoiceNb(maxDefiner)`
* `maxDefiner` : a function that returns a number as the limit of the multichoice

Example : 
```js
init = lre(function (sheet) {
    const theChoice = sheet.initMultiChoice('theChoice');
    theChoice.setChoices({
        "1": 'First element',
        "2": 'Second element',
        "3": 'Third element',
        "4": 'Fourth element',
        "5": 'Fifth element',
    });
    theChoice.maxChoiceNb(function () {
        return sheet.get('txtMax').value();
    });
});
```

[[https://github.com/guiled/LRE/blob/main/docs/assets/multichoice_dynamic.gif|alt=Dynamic multichoice limitation]]

### Limit by calculation
`multichoice.maxChoiceNb(number, dataSelector)`
* `number` : the maximum number of checked values
* `dataSelector` : a function that returns a number that will be summed. This function receives four parameters
  * `label` : the label of the checked choice
  * `value` : the value of the checked choice
  * `data` : additionnal data of the checked choice
  * `calculation` : the result being calculated (interesting for debugging)

### Limit on many criteria
It is possible to limit the checked values with many criteria that must all passed
`multichoice.maxChoiceNb(object, dataSelector)`
* `object` : an object that contains max values or a function returning an object
* `dataSelector` : a function that returns an object that will be summed.

Exemple :
The following example will limit the multichoice to 4 selected items whose total size does not exceed 10 (like the bag size) total weight does not exceed 40 (the caracter capacity).
```js
inventoryBag.maxChoiceNb({ nb: 4, capacity: 10, weight: 40}, function (label, value, data, calculation) {
  return {
    nb: 1,  // count one object
    capacity: data.size,
    weight: data.weight,
  };
});
```