# Saturnus
Welcome to the docs.

### Index
1. [Installation](#installation)
1. [Introduction](#introduction)
3. [Quickstart](#quickstart)
4. [Configuration](#configuration)

# Saturnus
`Saturnus` is a cron parser for ES6, using [Moment.js](https://momentjs.com/) to parse into manageable dates.

## Installation
```bash
npm install saturnus
```

## Introduction
You must know about [cron](https://www.wikiwand.com/en/Cron) and its expressions, well... sometimes it can be a pain parsing them by yourself. Specially if you only want to validate an ISO string. That's when `Saturnus` comes into play.

This library is under heavy development, because (guess what?) us, "the creators", are using it for many projects so... we might as well share part of our efforts with the Node community. ;)

## Quickstart

```js
const saturnus = require('saturnus');

//If you're a Promise geek
saturnus('* * * * *')
  .then((chronos) => {
    //Now we can use a parsed expression
  })
  .catch((err) => {
    //Saturnus can throw errors, so be aware.
  });

//Or a callback fanatic
saturnus('* * * * * ', (chronos) => {
  //Yay we have parsed it
});
```

Saturnus uses [Bluebird.js](http://bluebirdjs.com/docs/getting-started.html) for promises and conversion to callbacks. Any method you have available in a Bluebird promise can be used when parsing an expression.

Also, when returning a date, we use [Moment.js](momentjs.com), so it can be easier to manipulate.

And knowing that, just a glimpse at the methods and you're ready to go.

#### Instanciate Saturnus
It doesn't matter whether you know crontab expressions or not, anyway Saturnus will make the job!
* If you know about crontab expressions you can instantiate Saturnus as [above](#quickstart)
* On the other hand if have no idea of what a crontab expression is:

```js
let inst = Saturnus();
```
and will manage time as you'd like with the easy methods we've made for you see [expession auto-builder](expession-auto-builder)

## Configuration

When creating a parsed expression, you can use various options to change its behaviour. The defaults are shown below:

```js
let options = {
  throw: true, //Throws error in real time (bad for callbacks)
  startDate: Date.now(), //When to start validating
  endDate: '3000-12-31T23:59', //When to stop recognizing dates
  locale: 'en', //Locale for prettify
};
saturnus('* * * * *', options, cb)
//Or for promises
saturnus('* * * * *', options)
```

If you use `throw:false`, be aware that the attibute `isValid` will be set to `false`.

```js
let options = {
  throw: false,
};
saturnus('*', options, (chronos) => {
  chronos.isValid() //false
});
```
