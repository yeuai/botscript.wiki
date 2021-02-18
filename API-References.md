# BotScript API References

## Creating an instance

You can create a new instance of BotScript with a simple setup.

```ts
const bot = new BotScript();
bot.parse('+ hello bot\n - Hello human!');
bot.handleAsync('Hello bot').then((reply) => {
  console.log(reply.speechResponse); // Hello human!
});
```

You may await initialization to ensure that bot is ready!

```ts
const bot = new BotScript();
bot.parse('/include: https://raw.githubusercontent.com/yeuai/botscript/master/examples/hello.bot');
// await bot.init() to ensure the one ready.
bot.init().then(async () => {
  const reply = await bot.handleAsync('hello');
  console.log(reply.speechResponse); // Hello, human!
});
```

## bot.parse(script: string)

Parse and import script documents according to BotScript Document Specification.

* More details checkout github hompage: [README.md](https://github.com/yeuai/botscript)

Example:

```ts
const bot = new BotScript();
bot.parse(`
    // declaration: plugin usage
    > addTimeNow

    // declaration: command
    @ geoip https://api.ipify.org/?format=json

    # declaration: a story with conditional command
    + what is my ip
    * true @> geoip
    - Here is your ip: $ip

    # declaration: an other story
    + what time is it
    - it is $time
`);
```




