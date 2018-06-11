Like `vuex-dry` provides array-specific features, it does for object as well.

```js
Module.build({
  state() {
    return {
      user: {
        profile: {
          bio: "default bio message"
        },
        address: {
          street1: undefined,
          street2: undefined,
          city: undefined
        }
      }
    };
  }
});
```

All the properties have to be declared at the first place, so that `vuex-dry` can check if what you're trying to do is valid or not.

The things added for object are the following.

## getters

This is also a method-style access.

### user$get

```js
const bio = store.getters["myModule/user$get"]("profile.bio");
console.log(bio); // "default bio message"
```

## mutations

### user$set

```js
store.commit("myModule/user$set", {
  key: "address.city",
  value: "Singapore"
});
```
