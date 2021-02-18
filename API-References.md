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
bot.parseUrl('/include: https://raw.githubusercontent.com/yeuai/botscript/master/examples/hello.bot');
// await bot.init() to ensure the one ready.
bot.init().then(async () => {
  const reply = await bot.handleAsync('hello');
  console.log(reply.speechResponse); // Hello, human!
});
```

