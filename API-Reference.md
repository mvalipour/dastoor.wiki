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
  controller: ...
}
```

- **terminal (bool):** [optional] specifies whether this is a terminal command or not -- a terminal command is a command that does not contain any sub-commands. This tells the runner that any trailing parameters that appear after this command must not be treated as sub-commands and only be passed in as arguments.

- **help (object):** [optional] command help configuration -- see *help* section below.

- **controller (function):** [optional for non-terminal commands] command controller -- see *controller* section below.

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

### .controller(*controller*)

This method is used to set the command controller.

Controller is the main function of the command that is invoked when the command is reached in terminal by the user.

Any trailing argument in terminal will be parsed by [minimist](https://github.com/substack/minimist) and passed to this function as the first input argument.


### .configure()

// TODO:

## Runner

### .run()

// TODO: