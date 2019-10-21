## Redux State

```js
{
  "userReducer": [
    {
      "id": 1,
      "coins" : 100
    }
  ]
}
```

---

## Backend Game "State"
#### This data is sent from game instance to each user to be used for canvas drawing

```js
  {
    pipes: {
      pos: [100, 200],
      width: 51,
      height: 400
    },
    items: {
      pos: [350, 100],
      type: 'banana'
    },
    playerInfoObject: {
      id: 1234567890,
      pos: [523, 299],
      sprite: 'mario'
    }
  }
```