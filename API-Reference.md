# dastoor API Reference

## Builder

Builder is what you use to create or access commands. *dastoor* provides you with a single instance of it's builder:

```
var cli = require('dastoor').builder;
```

### .node(*path*, *controller*)

This method creates (if not exists) or configures (if already configured before) a command and returns it.

- **path (string):** this is a `.` separate string that specifies the chain of access to a command. -- e.g `foo.bar.test` represents a command that would be hit like `foo bar test` in the terminal.

- **controller (function):** this is the function that would be invoked when this command is reached in terminal. -- see *controller* section below.

### .node(*path*, *config*)

**config (object)** is an object that contains various different configuration parameters about the command:

```
{
  terminal: true,
  help: {},
  controller: function(){}
}
```

- **terminal (bool):** specifies whether this is a terminal command or not -- a terminal command is a command that does not contain any sub-commands. This tells the runner that any trailing parameters that appear after this command must not be treated as sub-commands and only be passed in as arguments.

- **help (object):** command help configuration -- see *help* section below.

- **help (object):** command controller -- see *controller* section below.

## Command

### .help(*help*)

// TODO:

### .controller(*controller*)

Any trailing argument will be passed to this function as input argument.
// TODO:

### .configure()

// TODO:

## Runner

### .run()

// TODO: