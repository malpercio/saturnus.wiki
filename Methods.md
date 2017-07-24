### includes(Object: date)
---
**Description:** Verify if the expression includes certain date

**Input:**
* date
  - An ISO string, integer, Date object or Moment object

**Output:**
* boolean
  - Just a response to know if it's valid or not

**Example:**
```js
let a = chronos.includes(456678);
console.log(a); //Prints true or false
```

### isNow()
---
**Description:** Alias for `chronos.includes(Date.now())`

**Output:**
* boolean
  - Just a response to know if it's valid or not

**Example:**
```js
let a = chronos.isNow();
console.log(a); //Prints true or false
```

### *getMoments()
---
**Description:** Iteratee for returning every valid moment in order. Don't worry, it will return values as long as you want it to.

**Output:**
* [JS iterator](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Iterators_and_Generators)
  - A iterator that returns valid [moment](https://momentjs.com/) instances.

**Example:**
```js
let iterator = chronos.getMoments(),
  next = iterator.next();
while(!next.done){
  console.log(next.value); //Prints moment(ISO_STRING)
}
```

### prettify()
---
**Description:** Returns a human readable string

**Output:**
* string
  - Representation of the cron expression

**Example:**
```js
let pretty = chronos.prettify();
console.log(pretty); //At every second, every minute ...
```

## add[time property](partialExpression: string)
---
**Description:** Adds a cron expression to an already created one. Available for all time properties, i.e. _addSeconds, addWeekdays, addYears_.

**Input:**
* partialExpression
  - Representation of the new partial cron expression

**Example:**

```js
let exp = '* 12-20 * * *';
let instance = new Parser(exp);
instance.addHours('2-10');
console.log(instance.getExpression()); //---> '* 12-20,2-10 * * *'
```

## set[time property](partialExpression: string)
---
**Description:** Sets a cron expression. Available for all time properties, i.e. _setSeconds, setWeekdays, setYears_.

**Input:**
* partialExpression
  - Representation of the new partial cron expression

**Example:**

```js
let exp = '* 12-20 * * *';
let instance = new Parser(exp);
instance.setHours('2-10');
console.log(instance.getExpression()); //---> '* 2-10 * * *'
```
## remove[time property](partialExpression: string)
---
**Description:** Removes a cron expression. Available for all time properties, i.e. _removeSeconds, removeWeekdays, removeYears_.

**Input:**
* partialExpression
  - Representation of the new partial cron expression

**Example:**

```js
let exp = '* 8,12-20 * * *';
let instance = new Parser(exp);
instance.removeHours('2-10');
console.log(instance.getExpression()); //---> '* 8 * * *'
```