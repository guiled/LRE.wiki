LRE implements a way for components to holds all type of data, and to keep it between loads.
It is available for LRE sheets and LRE components with the method `data`

# Prototype

`LREObject.data(name, value, persist)`

# Operating description

There is two kind of data storage : volatile and persistent

## Volatile data
This data are saved for each component, but are always blank at the game start (sheet initialisation). They are useful for saving script state of components (like boolean `editing`, `saved`, etc)

### Usage
```js
cmp.data('saving', true);    // create or overwrite the 'saving' data to 'true'
log(cmp.data('saving'));     // log "true"
cmp.deleteData('saving');    // remove this data
```

## Persistence data
This data are saved for each component and stored to be reusable event after a new game start