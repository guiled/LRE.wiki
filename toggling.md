Icons have a method to make them getting from one value to the next just by clicking on it.

It's called "toggling".

## Description ##

```ts
icon.toggling(togglingData: object, defaultValue: string = undefined, save: boolean = false)
```

## Examples ##
```js
const togglingData = {
  visible: 'eye',
  hidden: 'eye-slashed',
};
const icon = sheet.initIcon('theIconId');
icon.toggling(togglingData);
```
This code make the icon clickable and every click will make the icon going from eye icon to slashed eye icon.

```js
icon.on('update', function (cmp) {
  log(cmp.value());
});
```

This code will put on log the value of the icon at each click. The values here are `visible` and `hidden`.
So `icon.value()` will give you the keys of the togglingData object.

