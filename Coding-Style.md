# Table of contents

 1. [TypeScript Styles](#typescript-styles)
 2. [Namings](#namings)
    1. [File name](#file-name)
    2. [Class name](#class-name)
    3. [Variable/Method name](#variablemethod-name)
 3. [Module export](#module-export)
 4. [Tools](#tools)
    1. [VS Code Plugins](#vs-code-plugins)
    2. [TypeScript Formatter](#typescript-formatter)

# TypeScript Styles

 * Refer to `tsconfig.json` and `tslint.json`

# Namings

## File name

 * Use **snake_case** for non-class component file (e.g. `src/utils.ts`)
 * Use the class name for class component file (e.g. `src/primitives/Block.ts`)

## Class name

 Use **PascalCase**, except for SDK class

## Variable/Method name

 * Use **UPPERCASE** for variables for constant value
 * Use **camelCase** for others (e.g. signEcdsa)
 * Except JSON (e.g. getTransactionFromJSON)

# Module export

 * Use `export` only. Do not use `export default`

# Tools

## VS Code Plugins
 * EditorConfig for VS Code
 * TSLint

## TypeScript Formatter

 1. install tsfmt
    > `yarn global add typescript-formatter tslint`
 2. run tsfmt on the root directory
    > `tsfmt -r`