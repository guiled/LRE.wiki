Icons have a method to make them getting from one value to the next just by clicking on it.

It's called "toggling"

```js
const togglingData = {
  visible: 'eye',
  hidden: 'eye-slashed',
};
const icon = sheet.initIcon('theIconId');
icon.toggling(togglingData);
```
This code make the icon clickable and every click will make the icon going from eye icon to slashed eye icon.

