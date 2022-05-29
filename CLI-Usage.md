## Arguments

### Source file

Use `-s`, `--source` to supply the source file path:

```
basketry --source src/petstore.json
```

Or pipe contents in via `stdio`:

```
cat src/petstore.json | basketry
```

Note that if a source parameter is provided _and_ data is piped in via `stdin`, the content from `stdin` will be parsed, but any violations will still point to the file located at the source path. This can be useful to validate dirty versions of a file prior to the file being saved and thus accessible by reading from the file system.

`stdin` cannot be used with multiple configs. You can, however, still pass a child config as an argument:

```
cat src/petstore/service.json | basketry --config src/petstore/basketry.config.json
```

### Parser

Use `-p`, `--parser` to specify the parser to use:

```
basketry --parser @basketry/swagger-2
```

See the "How does it work?" section below for info on what values can be used as a parser string.

### Generators

Use `-g`, `--generators` to specify one or more generator to use:

```
basketry --generators @basketry/typescript
```

```
basketry --generators @basketry/typescript @basketry/typescript-validators
```

See the "How does it work?" section below for info on what values can be used as a generator string.

### Output directory

Use `-o`, `--output` to specify the path to the output folder. Writes to the current working directory if omitted and config is not found.

```
basketry --output src
```

All generated files will be written to the specified `output` directory. Some generators may write files to a subdirectory within the main output directory. (Note that if multiple generators write a file with the same file name, only one of the files will remain.)

### Config file

Use `-c`, `--config` to specify Path to the config file. (Defaults to `basketry.conifg.json` in the root of your project.)

```
basketry --config some-other-name.json
```

All generated files will be written to the specified `output` directory. Some generators may write files to a subdirectory within the main output directory. (Note that if multiple generators write a file with the same file name, only one of the files will remain.)

### Watch mode

Use `-w`, `--watch` to run in watch mode. In watch mode, the source must be specified either via `--source` or a config file (you can't pipe to `stdio`). Running in watch mode will immediately generate output file and then update the output file on each subsequent change to the source SDL file.

```
basketry --source src/petstore.json --watch
```

You can also run Basketry in watch mode by passing the `-w` option to an npm script: `npm run basketry -- -w`. While in watch mode, Basketry will re-run all rules and generators whenever the source file is updated.

### Validate only

Use `-v`, `--validate` to only run the parser and rules but skip file generation:

```
basketry --validate
```

### JSON output

Normally, the CLI will output human-readable progress, results, and pretty-printed errors. Use `-j`, `--json` to output JSON-formatted output to `stdout`:

```
basketry --json
```

The schema of the output is defined by the `CliOutput` type:

```ts
type CliOutput = {
  violations: Violation[];
  errors: BasketryError[];
  files: Record<string, FileStatus>;
  perf?: PerfEvent[];
}
```

Note that `--json` cannot be used with `--watch`.

### Performance

Use `--perf` to output performance metrics. You can use this tool to identify underperforming components within your pipeline. The CLI output will display the timing for all Parsers, Rules, and Generators:

<img width="506" alt="Screen Shot 2022-05-29 at 10 30 43 AM" src="https://user-images.githubusercontent.com/4925067/170883701-04696a38-1a91-4cf6-bc21-01d79a9c76f3.png">

The timing displayed represents the "wall-clock time" for _running_ the given component. This time does not include the time for the Node process to load the given module. The non-JSON CLI output only displays execution time. The JSON-formatted output contains much more detailed performance data.

When running in "JSON mode" (eg. `--json`) the output also contain a `perf` property that will contain a dump of all [`PerformanceEntry`](https://nodejs.org/api/perf_hooks.html#class-performanceentry) events observed during execution.