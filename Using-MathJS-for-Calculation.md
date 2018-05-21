[Here is the example.](https://codepen.io/peterma/pen/wjNjPb)

```js
let val = 1.009
let factor = 1000

let result = val * factor;
$("#withoutMathJs").text(result);

// 'number' is the default value for the number property
math.config({number: 'BigNumber'});

result = math.eval(`${val} * ${factor}`);
$("#result").text(result);
```