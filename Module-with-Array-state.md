# Module with Array state

```js
Module.build({
  state() {
    return {
      posts: []
    };
  }
});
```

Let's say we've defined a module like that. Like we saw before, it will automatically add `posts$assign`, `posts$reset` and `$resetAll`.
Since this is an array, we need a few more things.

## getters

This is a method-style access. It will run each time you call. It's not cached.
(Refer to [this](https://vuex.vuejs.org/guide/getters.html#method-style-access))

### posts$find

It finds one object with a testing function from an array.

```js
const post = store.getters["myModule/posts$find"](post => post.id == 3);
```

### posts$filter

It finds all objects with a testing function from an array.

```js
const posts = store.getters["myModule/posts$filter"](post => post.published);
```

## mutations

### posts$add

It adds an item to an array.

```js
store.commit("myModule/posts$add", post);
```

### posts$delete

It deletes an item with a testing function from an array.

```js
store.commit("myModule/posts$delete", post => post.id == 3);
```

### posts$update

It updates an item with a testing function from an array. If there's no item matching the test function, then the item is added to the array.

```js
store.commit("myModule/posts$update", {
  value: myPost,
  test: x => x.id == 2
});
```

You can also put a column name at `test` like:

```js
store.commit("myModule/posts$update", {
  value: myPost,
  test: "id"
});
```

Then it will find a post of which id is same with `myPost.id`, update it with `myPost`. So it's effectively same with:

```js
store.commit("myModule/posts$update", {
  value: myPost,
  test: post => post.id == myPost.id
});
```