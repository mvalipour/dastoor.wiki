# dastoor API Reference

## Builder

Builder is what you use to create or access commands. *dastoor* provides you with a single instance of it's builder:

```javascript
var cli = require('dastoor').builder;
```

### .node(*path*, *controller*)

This method creates (if not exists) or configures (if already configured before) a command and returns it.

- **path (string):** this is a `.` separate string that specifies the chain of access to a command. -- e.g `foo.bar.test` represents a command that would be hit like `foo bar test` in the terminal.

- **controller (function):** this is the function that would be invoked when this command is reached in terminal. -- see *controller* section below.

### .node(*path*, *config*)

**config (object)** is an object that contains various different configuration parameters for the command.

```javascript
{
  terminal: ...,
  help: ...,
  controller: ...,
  alias: ...
}
```

- **terminal (bool):** [optional] specifies whether this is a terminal command or not -- a terminal command is a command that does not contain any sub-commands. This tells the runner that any trailing parameters that appear after this command must not be treated as sub-commands and only be passed in as arguments.

- **help (object):** [optional] command help configuration -- see *help* section below.

- **controller (function):** [optional for non-terminal commands] command controller -- see *controller* section below.

- **alias (string):** [optional] In case you want to use an alternative name for a command you can provide it in this option. 

for example a command `my-cli.foo` with `alias: f` can be access in terminal by either of the following:

```
my-cli foo
my-cli f
```

## Command

### .help(*help*)

This method can be used to specify the help configuration for a command.

**help (object)** is an object that contains help configuration for the command. 

```javascript
{
  description: 'some description',
  options: ...,
  usage: ...
}
```

**description (string):** [optional] a short description about this command. this is the text used to render help for this command and usage on it's parent command.

**options (array):** [optional] an array of objects describing options of this command. e.g.:

```javascript
{
   options: [{
        name: '-v, --version',
        description: 'my-cli version'
   },{
        name: '-d, --date',
        description: 'your date...'
   }]
}
```

**usage (array):** [optional] an array of strings to describe the usage of this command. -- note that *dastoor* by default outputs a basic usage for sub-commands and this is purely in case you want to give your users more advance usage tips. an example of usage options:

```javascript
{
    usage: [
        'my-cli -a -d',
        'my-cli -a --some-other-things'
    ]
}
```

> help configuration can be simply `'some description'` that is a simpler form of above syntax with just `description` option.

### .controller(*controller*)

This method is used to set the command controller.

Controller is the main function of the command that is invoked when the command is reached in terminal by the user.

Any trailing argument in terminal will be parsed by [minimist][1] and passed to this function as the input.

```
my-cli test -a --test 2
```
```javascript
cli.node('my-cli', { terminal: true })
.controller(function(args){
    console.log(args._.indexOf('test') !== -1);
    console.log(args.a === true);
    console.log(args.test === 2);
});
```

If this function returns 'h' as the return value, runner will render help of this command in the output.

### .configure(*config*)

This method can be used to configure various options on a command; identical to `config` parameter in `builder.node()` method. -- see above for details

for example:

```javascript
cli.node('my-cli')
.configure({ terminal: true });
```

## Runner

### Runner(*options*)

The constructor for *dastoor* runner.

- **options (object):** [optional] options to use during running the cli. Following is the list of options you can pass-in along-side the default values that will be used if you don't do so:

```javascript
{
    log: console.log,
    errorLog: console.log,
    helpLog: console.log,
    shortHelpKey: 'h',
    longHelpKey: 'help',
    helpKeyDescription: 'show this help'
}
```

### .run(*root*, *args*)

This method is what you call in your main file to fire-off your command-line interface.

- **root (Command):** is the root command of your cli app. -- typically this is the `builder.node('my-cli')` value.
- **args (array):** is the array of input arguments. (typically `process.argv.splice(2)`) Runner will traverse through this list and find sub-commands. once reached a terminal point, will parse the rest of the list using [minimist][1] and pass to command controller.

[1]: https://github.com/substack/minimist