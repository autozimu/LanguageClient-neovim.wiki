# JavaScript/TypeScript Language Server
This serves as a guide on how to setup a javascript or a typescript language server for LanguageClient-neovim. There are two main language servers that can be used. These are: `javascript-typescript-langserver` and `typescript-language-server`, you may choose any one or have a mix of both language servers for use with LanguageClient-neovim. The language servers have support for `.js`, `.jsx`, `.ts` and `.tsx` files.

# Table of Contents
1. [Requirements](#requirements)
2. [Method 1 - javascript-typescript-langserver](#method-1---javascript-typescript-langserver)
    1. [Installation](#installation)
    2. [Client Configuration](#client-configuration)
    3. [Server Configuration](#server-configuration)
3. [Method 2 - typescript-language-server](#method-2---typescript-language-server)
    1. [Installation](#installation-1)
    2. [Client Configuration](#client-configuration-1)
    3. [Server Configuration](#server-configuration-1)
4. [JSX/TSX Support](#jsxtsx-support)
5. [References](#references)

# Requirements
+ Node.js and npm
+ [LanguageClient-neovim](https://github.com/autozimu/LanguageClient-neovim)
+ [Deoplete](https://github.com/Shougo/deoplete.nvim) (for auto-completion)
+ [vim-javascript](https://github.com/pangloss/vim-javascript) and [vim-jsx](https://github.com/mxw/vim-jsx) (for `.js` and `.jsx` syntax support)
+ [typescript-vim](https://github.com/leafgarland/typescript-vim) and [vim-tsx](https://github.com/ianks/vim-tsx) (for `.ts` and `.tsx` syntax support)

## Method 1 - javascript-typescript-langserver
The [javascript-typescript-langserver](https://github.com/sourcegraph/javascript-typescript-langserver) is provided by [SourceGraph](https://about.sourcegraph.com/). It can be used for both `.js` and `.ts` files.

### Installation
Install using npm:

```sh
npm i javascript-typescript-langserver -g
```

### Client Configuration

```vim
let g:LanguageClient_serverCommands = {
    " other server commands...
    \ 'javascript': ['javascript-typescript-stdio'],
    \ 'typescript': ['javascript-typescript-stdio'],
    \ }
```

### Server Configuration
To get the server running properly you may have to provide a `jsconfig.json` (for a JS project) or a `tsconfig.json` (for a TS project) file in your project root directory. Add root markers in your `vimrc`/`init.vim` to specify which language server to run:

```vim
let g:LanguageClient_rootMarkers = {
    " other root markers....
    \ 'javascript': ['jsconfig.json'],
    \ 'typescript': ['tsconfig.json'],
    \ }
```

This should start the `javascript-typescript-langserver` once LanguageClient-neovim is able to recognize the root markers. Make sure to add a `jsconfig.json` or a `tsconfig.json` file in the project root directory. Below are some simple examples to get started, also check the documentation on setting up a [jsconfig](https://code.visualstudio.com/docs/languages/jsconfig) or [tsconfig](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html) file.

`jsconfig.json`
```json
{
  "compilerOptions": {
    "target": "es6",
    "checkJs": true,
    "allowSyntheticDefaultImports": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules"]
}
```

`tsconfig.json`
```json
{
  "compilerOptions": {
      "module": "commonjs",
      "noImplicitAny": true,
      "removeComments": true,
      "preserveConstEnums": true,
      "sourceMap": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules"]
}
```

## Method 2 - typescript-language-server
The [typescript-language-server](https://github.com/theia-ide/typescript-language-server) is provided by [Theia](https://www.theia-ide.org/) for their IDE but can be used independently due to it's conformance with the Language Server Protocol. Like `javascript-typescript-langserver`, it can also be used with both `.js` and `.ts` files.

### Installation
Install using npm:
```sh
npm i typescript-language-server -g
```

### Client Configuration

```vim
let g:LanguageClient_serverCommands = {
    " other server commands...
    \ 'javascript': ['typescript-language-server', '--stdio'],
    \ 'typescript': ['typescript-language-server', '--stdio'],
    \ }
```
### Server Configuration
No server configuration is required and it should work out-of-box.

## JSX/TSX Support
You may have to check if the filetype is correct, provided by your syntax provider. To run language server in a `.jsx`/`.tsx` file, add the following to the server commands:

```vim
let g:LanguageClient_serverCommands = {
    " other server commands...
    \ 'javascript.jsx': ['javascript-typescript-stdio'], " or typescript-language-server --stdio
    \ 'typescript.tsx': ['javascript-typescript-stdio'], " or typescript-language-server --stdio
    \ }
```

## References
+ [What to expect for code completion using Neovim](https://github.com/sourcegraph/javascript-typescript-langserver/issues/494#issuecomment-410197521)
+ [Completion is one character behind in neovim](https://github.com/sourcegraph/javascript-typescript-langserver/issues/432#issuecomment-368008061)
+ [Can't use TSX support in LanguageClient-neovim](https://github.com/theia-ide/typescript-language-server/issues/90)