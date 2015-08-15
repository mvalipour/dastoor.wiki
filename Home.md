# dastoor wiki

## Table of content

- [Process description](https://github.com/mvalipour/dastoor/wiki#process-description)
- [API Reference](https://github.com/mvalipour/dastoor/wiki/API-Reference)

## Process description

### Command help

A command help can be printed out in terminal by either of `-h` or `--help` switches

```
my-cli foo --help
my-cli foo bar -h
```

If the command node is not terminal, calling it without any parameter will also print help:

```
my-cli
```

Help output, in most complete form, looks like this:

```
>   description of command

    aliases:
      my-cli foo
      my-cli foo-alias

    options:
      -h, --help           show this help
      -b, --bar            bar option description

    usage:
      custom usage description
      my-cli foo sub1          sub1 command description
      my-cli foo sub2          sub2 command description
      my-cli foo sub3          sub3 command description
```

Where `description`, `usage`, `options` and `alias` come from command help configuration.