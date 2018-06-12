As you know, the following is simple enough to cover all basic needs.

```js
Module.build({
  state() {
    return {
      name: undefined
    }
  }
});
```

However you, of course, can add your own getters, mutations, and actions.

```js
Module.build({
  state() {
    return {
      name: undefined
    }
  },
  getters: {
    upperCaseName: state => (state.name || "").toUpperCase()
  },
  mutations: {
    makeItDouble (state) {
      state.name = `${state.name}${state.name}`;
    }
  },
  actions: {
    async randomName({ commit }) {
      const name = await nameService.getRandomName();
      commit("name$assign", name);
      return name;
    }
  }
});
```

Nothing special. Same as usual, right?

You can also put nested modules.

```js
Module.build({
  state() {
    return {
      name: undefined
    }
  },
  modules: {
    a: Module.build({...})
  }
});
```