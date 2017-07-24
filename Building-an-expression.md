# Quickstart

If you want to have all the moments:

```js
let chronos = new Saturnus();
chronos.parse()
  .every().second()
  .every().minute()
  .every().hour()
  .every().day()
  .every().weekday()
  .every().month()
  .every().year()
  .exec();
//This would parse you '* * * * * * *'
```

You can also use cron expressions and edit them on the fly.

```js
let chronos = new Saturnus('2 2 2 2 2');
chronos.reset()
  .every().seconds()
  .every().hours()
  .every().day()
  .every().weekdays()
  .every().months()
  .every().years()
  .exec();
//And this one will result in the parsed object of '* 2 * * * * *'
```
_**Remeber**_

It's of monumental importance that **you specify at least the five base properties**: _minutes, hours, days, weekdays and months_.

**But to form an expresion, there are three steps:**

# Step 1: Initializing

### parse(resetProperty: boolean = false)
---
**Description:** Starts the parsing chain. If you don't specify some property, it will stay the same as before the parsing. (Null if not initialized or the previously selected part of the crontab). `reset` is an alias for `parse(true)` made for readability purposes. _Method of a `Saturnus` object_

**Input:**
* resetProperty
  - A boolean to know if the parsing will add to the existing parsed expression or replace the current elements.

**Output:**
* Instantiator
  - Object made to chain the parsing methods

**Examples:**
```js
let chronos = new Saturnus('* * * * *');
chronos.parse(true) //Replacing when needed
  .at(1).minute()
  .at(1).hour()
  .at(1).day()
  .at(1).weekday()
  .at(1).month()
  .exec();
//chronos will be a representation of '1 1 1 1 1'  
```
```js
let chronos = new Saturnus('* * * * 2');
chronos.parse() //Appending when needed
  .at(1).minute()
  .at(1).day()
  .at(1).weekday()
  .at(1).month()
  .exec();
//chronos will be a representation of '* * * * 2,1'  
```

# Step 2: Forming a chained expression
There are three types of methods:

* Frequency setters: when?
* Step setters: at which interval of repetition?
* Type setters: re we talking about days, months, ...?

To correctly build a valid parsing expression, you should chain them in the order described above (just remember that step setters are optional). And of course, you can repeat this as needed (regularly once per part of the cron expression).

## Frequency setters
### every()
---
**Description:** Always: '*'. _Method of an `Instantiator` object_

**Output:**
* Instantiator
  - Object made to chain the parsing methods

**Examples:**
```js
let chronos = new Saturnus();
chronos.parse()
  .every().minute()
  .at(1).hour()
  .at(1).day()
  .at(1).weekday()
  .between(1,3).month()
  .exec();
//chronos will be a representation of '* 1 1 1 1-3'  
```
### at(value: String || Integer)
---
**Description:** At an exact time. _Method of an `Instantiator` object_

**Input:**
* value
  - Value of the exact moment you need (or want, I don't judge).

**Output:**
* Instantiator
  - Object made to chain the parsing methods

**Examples:**
```js
let chronos = new Saturnus();
chronos.parse()
  .every().minute()
  .at(1).hour()
  .at(1).day()
  .at(1).weekday()
  .between(1,3).month()
  .exec();
//chronos will be a representation of '* 1 1 1 1-3'  
```
### between(start: String || Integer, end: String || Integer)
---
**Description:** Between two exact values: 'a-b'. _Method of an `Instantiator` object_

**Input:**
* start
  - Value of the exact moment you need the starting point
* stop
  - Value of the exact moment you need the ending point. I guess.

**Output:**
* Instantiator
  - Object made to chain the parsing methods

**Examples:**
```js
let chronos = new Saturnus();
chronos.parse()
  .every().minute()
  .at(1).hour()
  .at(1).day()
  .at(1).weekday()
  .between(1,3).month()
  .exec();
//chronos will be a representation of '* 1 1 1 1-3'  
```

## Step setters

### step(step: String)
---
**Description:** At a step: 'a/n'. _Method of an `Instantiator` object_

**Input:**
* step
  - Value of the step

**Output:**
* Instantiator
  - Object made to chain the parsing methods

**Examples:**
```js
let chronos = new Saturnus();
chronos.parse()
  .every().minute()
  .at(1).hour()
  .at(1).day()
  .at(1).weekday()
  .between(1,12).step(2).month()
  .exec();
//chronos will be a representation of '* 1 1 1 1-12/2'
//It can be rewritten as '* 1 1 1 1,3,5,7,9,11'. Please don't
```

## Type setters

### seconds(), months(), hours()...
---
**Description:** Methods used to select which part of the expression is being edited. **Available in plural and singular** (for readibility purposes). Available parts of the expression are `seconds, minutes, hours, days, weekdays, months, years`. _Method of an `Instantiator` object_

**Output:**
* Instantiator
  - Object made to chain the parsing methods

**Examples:**
```js
let chronos = new Saturnus();
chronos.parse()
  .every().minute()
  .at(1).hour()
  .at(1).day()
  .at(1).weekday()
  .between(1,12).step(2).month()
  .exec();
//chronos will be a representation of '* 1 1 1 1-12/2'
```

# Step 3: Executing
### exec()
---
**Description:** Makes the changes into the original instance of Saturnus. _Method of an `Instantiator` object_

**Examples:**
```js
let chronos = new Saturnus('* * * * *');
chronos.parse(true) //Replacing when needed
  .at(1).minute()
  .at(1).hour()
  .at(1).day()
  .at(1).weekday()
  .at(1).month()
  .exec();
//chronos will be a representation of '1 1 1 1 1'  
```