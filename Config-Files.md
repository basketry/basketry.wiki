## Single-project Configuration

Config files allow you to run the CLI without any arguments. Certain features such as passing options to rules and generators are only available via a config file.

Example config file:

```json
{
  "source": "swagger.json",
  "parser": "@basketry/swagger-2",
  "rules": [
    "@basketry/rules/lib/string-id",
    {
      "rule": "@basketry/rules/lib/description",
      "options": { "severity": "warning" }
    }
  ],
  "generators": ["@basketry/typescript"],
  "output": "src/petstore",
  "options": {
    "typescript": {
      "includeVersion": false
    }
  }
}
```

### File name

Config files must be named `basketry.config.json`.

### Source

The `source` property is a string that indicates the location of the source SDL. This path may be a relative or absolute but must refer to a file on the local file system (eg. HTTP URIs are not allowed). Relative paths are relative to the config file.

### Parser

The `parser` property is a string that indicates the CommonJS module from which to load the Parser. Simply put, CommonJS modules are anything that can be "require" in Node.

### Rules

The `rules` property is an array of either:

* Strings that indicate the CommonJS modules from which to load Rules, or
* Rule objects that specify the rule module and an options object

The `rules` array may contain a mix of both strings and Rule objects.

Example:
```json
{
  "rules": [
    "@basketry/rules/lib/string-id",
    {
      "rule": "@basketry/rules/lib/description",
      "options": { "severity": "warning" }
    }
  ]
}
```

In this example, the `string-id` rule is not provided any options; therefore, it is simplest to only include the module name. The `description` rule accepts a `severity` option. In order to supply that option via the config, we must add the rule using the object syntax.

### Generators

The `generators` property is an array of either:

* Strings that indicate the CommonJS modules from which to load Generators, or
* Rule objects that specify the Generator module and an options object

The `generators` array may contain a mix of both strings and Generator objects.

Example:
```json
{
  "generators": [
    "@basketry/typescript",
    {
      "rule": "@basketry/typescript-validators",
      "options": { "skipEmpty": true }
    }
  ]
}
```

In this example, the `typescript` generator is not provided any options; therefore, it is simplest to only include the module name. The `typescript-validators` generator accepts a `skipEmpty` option. In order to supply that option via the config, we must add the rule using the object syntax.

If multiple generators need the same option, they can be supplied via a common `options` property in the config file. In the event that the same option is applied in a Generator object _and_ in the common options, then the generator-specific option will override the common object.

### Output

The `output` property is a string that indicates the root folder where all generated files will be written. Note that some generators may write files in sub-folders, but all files and sub-folders will exist within the `output` folder.

This path may be a relative or absolute but must refer to a file on the local file system (eg. HTTP URIs are not allowed). Relative paths are relative to the config file.