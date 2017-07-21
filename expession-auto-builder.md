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
but before we start it'd important to mention that **you have to specify all the time properties** like __seconds, minutes, years,__ and so on.
