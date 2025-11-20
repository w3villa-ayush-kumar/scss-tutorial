# SCSS Tutorial — Quick Reference

A compact and complete reference of all SCSS topics covered in this tutorial.

## 1. Basics

- Variables (`$var`, `!default`, `!global`)
- Nesting (selectors + nested properties)
- Partials (`_file.scss`)
- Lists & Maps
- Comments: `//`, `/* */`, `/*! */`, `///`

## 2. Values

- Numbers, strings, colors
- Lists (space-separated, comma-separated, bracketed)
- Maps (key-value pairs)
- Booleans (`true`, `false`) and `null`
- Function references (via `get-function()`)

## 3. Operators

- Math: `+ - * / %`
- Comparison: `== != < <= > >=`
- Boolean: `and or not`
- String concatenation: `+ - /`
- Normal operator precedence + parentheses
- Legacy single equals (`=`) inside arguments

## 4. Mixins & @include

- Basic mixins
- Arguments (positional, keyword, optional default values)
- Variadic arguments (`...`)
- Arbitrary keyword args via `meta.keywords()`
- Passing lists/maps into mixins using `...`
- Content blocks (`@content`)
- Passing arguments to content blocks
- Indented mixin syntax: `=` / `+`

## 5. Functions (@function)

- Compute values & return using `@return`
- Optional and keyword arguments
- Variadic args (`...`)
- Variadic keyword args
- Passing argument lists to other functions
- Plain CSS functions are emitted untouched
- Avoid state changes (use mixins for side-effects)

## 6. @use (Modern Sass Modules)

- Loads modules once
- Namespaced access: `module.member`
- Custom namespaces (`as m`)
- Wildcard namespace (`as *`)
- Configure modules with `with (...)`
- Works with: load paths, partials, index files, pkg imports

## 7. @forward

- Re-exports module members
- Members not available inside unless also `@use`d
- Prefix exported members: `as prefix-*`
- Visibility control: `show` / `hide`
- Supports configuration (`with` + `!default`)
- Common pattern:
  - `@forward 'variables';`
  - `@forward 'mixins';`
  - `@forward 'functions';`

## 8. @import (Deprecated)

- Pollutes global namespace
- Naming conflicts
- Re-runs files multiple times → slow
- No private members
- Replaced by `@use` + `@forward`

## 9. @extend

- Selector inheritance
- Intelligent selector unification
- Works across nested selector contexts
- Placeholder selectors (`%placeholder`)
- Private placeholders (`%_placeholder`)
- Scoped in module system
- Optional extensions via `!optional`
- Restrictions:
  - Cannot extend compound selectors
  - Cannot extend across media queries

## 10. Error / Warn / Debug

- `@error msg` — stops compilation
- `@warn msg` — warns without stopping
- `@debug expr` — prints expression value

## 11. @at-root

- Moves nested content to root
- Forms:
  - `@at-root <selector> { ... }`
  - `@at-root { ... }`
  - Queries: `(with: rule)`, `(without: media)`, `(without: all)`
- Used for advanced selector generation

## 12. Flow Control

- `@if` — conditional logic
- `@each` — loop through lists/maps
- `@for` — numeric loops
- `@while` — loop until condition fails

## Summary

This reference covers:

- Core SCSS syntax
- Modern module workflow (`@use`, `@forward`)
- Mixins, functions, extends, error handling
- Advanced selector manipulation
- Flow control + organization best practices
