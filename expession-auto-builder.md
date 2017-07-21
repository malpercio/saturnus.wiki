# Handle time without crontabs
you won't have learn what this strange things like `4-3 * 1-6/2 3,6 *` mean.

it is way much easier than that!

with these beautiful sintax we've made for you there will be no problem bro!

for example if you want to have all the moments:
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
```

never the less you can also use cron expressions

```js
let chronos = new Saturnus('2 2 2 2 2');
chronos.parse()
  .every().seconds()
  .every().minutes()
  .every().hours()
  .every().days()
  .every().weekdays()
  .every().months()
  .every().years()
  .exec();
```
if you use that it will add specifications to your cron expression

But before we start it'd important to mention that **you have to specify all the time properties** like __seconds, minutes, years,__ and so on.

* `every().minute()`

will generate a moment every single minute

* `.every().step(3).minute()`

will generate a moment every 3 minutes

* `.between(5,10).minute()`

will generate moments from minute 5 to minute 10

* `.between(4,16).step(3).months()`

will generate moments every 3 minutes from 4 through minute 16

* `at(3).minute()`

will generate only moments in minute 3