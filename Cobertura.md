# The Cobertura code coverage plugin

The `cobertura` plugin contains functionality for applying constraints on a codebase's [Cobertura](http://cobertura.github.io/cobertura/) code coverage report.

The source for this plugin can be found [here](https://github.com/belvedere-trading/vigilance/blob/master/vigilance/default_suites/cobertura.py).

[Jump to configuration](#Configuration)

## Metrics

The plugin currently tracks three metrics:

1. Line coverage
2. Branch coverage
3. Code complexity

## Quality items

Two quality items are available from the Cobertura coverage report:

1. File under test
2. Package under test

## Constraints

Available constraints align with the aforementioned metrics:

1. Minimum line coverage
2. Minimum branch coverage
3. Maximum code complexity

## Configuration

Here's a sample configuration file that uses the Cobertura plugin:

```yaml
suites:
  cobertura:
    report: coverage.xml
    constraints:
      -
        type: global
        line: 80
        branch: 80
        complexity: 0
      -
        type: ignore
        paths:
          - vigilance/suite.py
      -
        type: file
        path: vigilance/constraint.py
        branch: 50
      -
        type: package
        name: vigilance
        branch: 75
```

This example contains all configuration stanzas that are readable by the plugin:

1. `global`: The global constraints for all files and packages in the codebase
    * Available constraints: `line`, `branch`, and `complexity`
2. `file`: A file (or set of files) that should be constrained with values different than the global constraints
    * `path`: A regular expression matching file paths that the stanza should be applied to
    * Available constraints: `line`, `branch`, and `complexity`
3. `package`: A package that should be constrained with values different than the global constraints
    * `name`:The name of the package that the stanza should be applied to
    * Available constraints: `line`, `branch`, and `complexity`
4. `ignore`: A set of files that should not be constrained at all
    * `paths`: A list of paths relative to the root of the source directory of files that the stanza should be applied to

All stanzas follow the standard Vigilance filtering rules.