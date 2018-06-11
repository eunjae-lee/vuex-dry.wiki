At store-side,
```js
Module.build({
  state() {
    return {
      name: undefined
    }
  },
  actions: {
    load() {
      // do some http call
    }
  }
})
```

At component-side,
```js
import { get, sync, action } from "vuex-dry";
```

## get
You can map getters.

```js
computed: {
  name: get("myModule/name")
}
```

## sync
When you want to do two-way binding, you can use `sync`. It's nothing magical, but just a simple implementation of [this page](https://vuex.vuejs.org/guide/forms.html).

```js
computed: {
  name: sync("myModule/name")
}
```

## action
You can map actions.

```js
methods: {
  load: action("myModule/load"),
  updateName: action("myModule/name$assign")
}
```

```js
this.load();
```

You can pass one parameter of payload when you need it.

```js
this.updateName("Paul");
```