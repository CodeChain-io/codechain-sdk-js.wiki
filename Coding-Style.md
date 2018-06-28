# Table of contents

 1. [TypeScript Styles](#typescript-styles)
 2. [Filenames](#filenames)
 3. [Module import/export)(#module-importexport)
 4. [Tools](#tools)


# TypeScript Styles

 * Refer to `tsconfig.json` and `tslint.json`

# Filename

 * Use snake_case for non-class component file (e.g. `src/utils.ts`)
 * Use the class name for class component file (e.g. `src/primitives/Block.ts`)

# Module export

 * Use `export` only. Do not use `export default`

# Tools

## VS Code Plugins
 * EditorConfig for VS Code
 * TSLint

## TypeScript Formatter

 * install tsfmt: `yarn global add typescript-formatter tslint`
 * run: `tsfmt -r` on the root directory