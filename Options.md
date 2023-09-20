# Configuring options
When setting up Dodo-Bot, you can configure options before starting the bot by going into `handler` folder then `config.json` file. Here are the options:
```js
{
    "prefix": "! for example",
    "disableErrors": true/false
}
```

## Options:
* **prefix**: Default prefix to use. Default is `n!` if untouched.
* **disableErrors**: Disables aoi.js errors from appearing. Not recommended as these are usually used for bug researching purposes. By default it's set to `false` if untouched.
  * Make sure to disable it in case something wasn't working within the bot. You may need to restart and test again if you got any errors, then report it under [issues](https://github.com/DodoGames7/Dodo-Bot/issues/new/choose).
