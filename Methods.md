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

## add[time property]
---
**Description:** Adds a cron expression to an already created one

if have already instantiated Saturnus and you want to modify an specific time property, for example minutes, yo can do:

`addMinutes('3-6')`

it will add to your cron expression '3-6'

another example a bit more clear:

```js
let exp = '* 12-20 * * *';
let instance = new Parser(exp);
instance.addHours('2-10');
console.log(instance.getExpression()); //---> '* 12-20,2-10 * * *'
```
And there are this methods as time properties, i.e. there are the **addSeconds, addWeekday, addYear** methods and so on.

They all do the same, just that they modify a different part of the cron expression.