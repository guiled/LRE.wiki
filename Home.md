# Let's Role Enhanced !

## What is LRE ?
LRE (for Let's role enhanced) is a utility to facilitate use of some features of Let's role that are a bit tricky. LRE adds some more features to enhance let's role scripting experience.

## Usage
The simplest LRE usage is as following
```js
init = lre(function (sheet) {
};
```
sheet parameter is an object extending Let's Role sheet component. Every component retrieved with sheet.get() is an LRE component, every component retrieved with lreComponent.find() is an LRE component.

## Automatic number

LRE allows you to convert automaticaly component values and table data to number when they are numeric by setting `LRE_AUTONUM = true` in your system init.

### Problem description

The following code used on Let's Role script raises a difficulty :
```js
const bonusStrength = 1;
log('Base strength = ' + sheet.get('strength').value());
log('Total strength = ' + (sheet.get('strength').value() + bonusStrength));
/* log output example
  Base strength = 12
  Total strength = 121
*/
```
The `bonus` should be mathematicaly added to the `strength` component value but we can see that it is concatenated.

One common way to prevent this problem is to add `parseInt()` function every where it is needed. The previous code is fixed as followed

```js
const bonusStrength = 1;
log('Base strength = ' + sheet.get('strength').value());
log('Total strength = ' + (parseInt(sheet.get('strength').value()) + bonusStrength));
/* log output example
  Base strength = 12
  Total strength = 13
*/
```

This simple solution makes the code a little harder to read and some exhaustive systems have dozens of `parseInt` in their script. Moreover you can lose time coding and debugging your system because you forgot to add `parseInt`.

An example of parseInt forest in D&D4 system :

<img src="images/dd4_parseInt.png" width="400" />

We can notice the same problem with table data. The following code shows that table data are always strings. (notice the double-quotes around the numbers that mean `val` is a string)
```js
Tables.get('test').each(log);
/*
Log output :
Object { id: "1", val: "42" }
Object { id: "2", val: "2.3" }
Object { id: "3", val: "23E2D" }
*/
```

### LRE solution = LRE_AUTONUM

LRE offers a flag that allows you to have automaticaly a `number value` when it is a numeric value (a string containing a number) in the component. This works for integer and decimal numbers. So you don't need to use `parseInt` or `parseFloat` anymore.
`LRE_AUTONUM` is `false` by default and can be changed anywhere in your system code
```js
const init = lre(function (sheet) {
  LRE_AUTONUM = true;
  const bonusStrength = 1;
  log('Base strength = ' + sheet.get('strength').value());
  log('Total strength = ' + (sheet.get('strength').value() + bonusStrength));
  /* log output example
    Base strength = 12
    Total strength = 13
  */
};
```

The flag allows to automaticaly convert to number the table data as well. The following code from a previous example shows how the data is converted to number when possible. (notice that double-quotes are no more around `val` because they are real numbers and not string anymore ; this happens only when possible as you can see for the third data that keeps being a string)

```js
LRE_AUTONUM = true;
Tables.get('test').each(log);
/*
Log output :
Object { id: 1, val: 42 }
Object { id: 2, val: 2.3 }
Object { id: 3, val: "23E2D" }
*/
```

## Sheet
Sheet is an LRE extension of Sheet basic component with some more features :
* raw() : get the original Sheet component
* get(id) : return an LRE component 
* initChoice(id) : return an LRE Choice
* initMultichoice(id) : return an LRE Multichoice
* data(name[, value[, isPersistent]) : set or get a [[data|Data]] attached to the component.
* hasData(name) : test if a component has a [[data|Data]] attached (volatile or persistent)
* deleteData(name) : remove a [[data|Data]] attached to the component (volatile or persistent)
* setData(object) : this existing method has been modified in order to bypass the limitation of 20 sets. This method is now asynchronous (data arre saved few ms after setData() call.

## Component
Component is an LRE extension of basic Component with some more features :
* raw() : get the original component
* realId() : get the id of an element for direct access through sheet.get(id). Useful for component inside repeaters (generate an id like repeaterId.entryId.componentId)
* sheet() : return the sheet extended with LRE of the component
* parent() : return the parent extended with LRE of the component
* data(name[, value[, isPersistent]) : set or get a [[data|Data]] attached to the component.
* hasData(name) : test if a component has a [[data|Data]] attached (volatile or persistent)
* deleteData(name) : remove a [[data|Data]] attached to the component (volatile or persistent)
* toggle() : display/hide the component
* on(eventName, function) : it is possible to have more than one function attached to an event. Automatically enable events of eventName
* on(eventName, subComponent, function) : it is possible to have more than one function attached to an delegated event. Automatically enable events of eventName.
* off(eventName[, function]) : detach all event handler or a specific one only
* off(eventName, subComponent[, function]) : detach all event handler or a specific one only delegated to a subComponent
* disableEvent(eventName) : disable events without removing previously defined event handlers
* enableEvent(eventName) : enable events with the previously defined event handlers
* value([mixed]) : this method has been changed and is now async (you can notice the changes after a very short delay). Moreover it may be lighter in usage with Let's Role servers.

## Choice
Choice is an LRE extension of Choice basic component with some more features :
* populate(function) : fill the Choice with the data return by the function passed as argument, which must return a valid array of objects for setChoices
* populate(tableName, labelField) : populate the Choice with data from table called 'tableName' using the column named 'labelField' as a label
* repopulate() : set back the choices set with previous populate() method.
* getChoices() : returns all available Choices (). (Choice.populate needs to be called)
* label() : get the label of the chosen choice
* row() : get the row content from the Table of the chosen choice. (Choice.populate needs to be called with the tableName
 
## [[Multichoice|Multichoices]]
Multichoice is an LRE extension of Choice LRE component with some more features :
* maxChoiceNb(int) : define a max number of selected choice. If 0, no limit.
* clear(), unselectAll(), selectNone() : select no choice
* selectAll() : select all choices. (Multichoice.populate needs to be called)
* invert() : invert the selection of choice (if the number of new choices is greater than maxChoiceNb, then invert is cancelled ). (Multichoice.populate needs to be called)
### Events
* limit : when user try to chose more that allowed choice number (see maxChoiceNb)

## [[Repeater|Repeaters]]
Repeater is an LRE extension of Repeater basic component with some more features. It must be initiated with `sheet.initRepeater(id)`
* each(function) : browse every entries and run the function passed as argument. The function has three arguments : entry LRE component, entryData, entryId
* each(componentName, function) : like each(function) but the function receive the component inside each entry instead of the entry itself
### Events
* init : callback parameters (repeater, entry, entryId, data). This event is triggered when you click on "Add…" button ( On 2022.02.14 there is a bug in Let's Role Beta that doesn't allow to detect easily this event : user MUST click somewhere on the repeater after a change inside the Editable View for the new entry to be initiated).
* delete : callback parameters (repeater, entryId, oldData). This event is triggered when an entry is deleted
* edit : callback parameters (repeater, entry, entryId, data). This event is triggered when you click on "Edit" button
* save : callback parameters (repeater, entry, entryId, newData, oldData). This event is triggered when you click on "Done".
* change : callback parameters (repeater, entry, entryId, newData, oldData). This event is like "save" event but is triggered only for changed entries.

## Various functions
* isObject(any):boolean
* strlen(String):int  : because of [SB-62](https://tracker.lets-role.dev/youtrack/issue/SB-62) String.length always returns 0, strlen compute it. Don't use it too much as it a quite slow.
* isNaN(any):boolean : this basic javascript function is not defined in Let's Role, it returns true if the parameter is not a number
* firstInit : this function can be declared like init and will be ran only once in whole life of a sheet. It takes one argument : an LRE Sheet. It must return a boolean to indicate that this firstInit must be done again the next time (`return false`) or must not be done again (`return true`)

```js
firstInit = function (sheet) {
  // do something like data intialisation
  return true; // true means that the init is done and must not be done again
};
```