# Multichoice

## 

## Limit the number of checked values

The multichoices in LRE can be limited with various rules with the method `multichoice.maxChoiceNb()`

### Simple limit by number
`multichoice.maxChoiceNb(number)`
* `number` : the maximum number of checked values

Exemple : `multichoice.maxChoiceNb(4)`
This limit to 4 checked value

### Limit by dynamic number
`multichoice.maxChoiceNb(maxDefiner)`
* `maxDefiner` : a function that returns a number as the limit of the multichoice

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