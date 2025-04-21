# Let's Role Enhanced !

## What is LRE ?
LRE (for Let's role enhanced) is a utility to facilitate use of some features of Let's role that are a bit tricky. LRE adds some more features to enhance let's role scripting experience.

## LRE 7 ?
LRE 7 is a major improvement of LRE fully written in typescript and fully tested. 


## Usage
LRE is easy to insert into your project. Copy/paste the content of the latest lre.js release, and change your `init` by adding `lre( … )` around the function.

```js
init = lre.init(function (sheet) {
  // your init code
});

initRoll = lre.initRoll(function (result, callback) {
  // your initRoll code
});
```

You now have a richer `sheet` parameter that will give you rich components. See the [[Sheet documentation|Sheet]]

## LRE options
LRE has some optional behaviors that must be manually activated
- `LRE.setLogLevel()` in order to use the [[log feature provided by LRE|Logs]]
- `LRE.autoNum()` that will convert all numeric value into numbers from components, tables, etc. (say goodbye to `parseInt()`). [[See the doc here|Autonum]]
- `LRE.autoTransl()` that will translate all non numeric string value from components, tables, etc. (say goodbye to `_()` as well). [[See the doc here|Autotransl]]

## LRE features
- [[Sheet|Sheet]]
- [[Tables]] and [[Dynamic tables|DynTable]]
- [[Components]]
- [[Repeaters|Repeater]]
- [[Choices|Choice]] and [[Multichoices|MultiChoice]]
- [[Containers|Container]]
- [[Checkbox]]
- [[Toggles|Toggle]]
- [[Data providers|DataProvider]]
- [[LRE global functions|LREMisc]]
- [[Component groups|Groups]]
- [[Logs|Logs]]
- [[Events|EventAlias]]
- `strlen(string)` : because of [SB-62](https://tracker.lets-role.dev/youtrack/issue/SB-62) String.length always returns 0, strlen is a workaround. Don't use it too much as it is a quite slow.
- `isNaN()`: this basic javascript function is not defined in Let's Role, it returns true if the parameter is not a number.
- firstInit : this function can be declared like init and will be ran only once in whole life of a sheet. It takes one argument : an LRE Sheet. It must return a boolean to indicate that this firstInit must be done again the next time (`return false`) or must not be done again (`return true`)
- mt_rand(min, max) : give a random integer between min and max [inspired from php function mt_rand()](https://www.php.net/manual/fr/function.mt-rand.php)

### Breaking changes from LRE 6
If you were already using LRE 6, you must consider the following breaking changes. The good counterpart is that LRE 7 comes with less breaking changes for vanilla Let's role scripting users.
If you still want to use LRE 6.24, you can download it [here](https://raw.githubusercontent.com/guiled/LRE/a806cc2c258b08be70c841ad5957b8e562811ccb/lre.js)

Here are the LRE6 features that won't work anymore. 
- `LRE_AUTONUM = true` is now replaced by `lre.autoNum(true)`.
- `lre()` still works but prefer using `lre.init()` instead.
- `component.on()` replaces the previously defined event of the same type. Use the [[LRE aliased event notation|EventAlias]] like `component.on("update:second", …)`
- `isObject()` is replaced by `lre.isObject()`
- `numToAlpha()` and `alphaToNum()` are respectively replaced by `lre.numToAlpha()` and `lre.alphaToNum()`
