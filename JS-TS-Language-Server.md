# JavaScript/TypeScript Language Server

This serves as a guide on how to setup a JS/TS language server for LanguageClient-neovim.

## Requirements

+ Node.js and npm
+ [vim-javascript](https://github.com/pangloss/vim-javascript) and [vim-jsx](https://github.com/mxw/vim-jsx) (for `.js` and `.jsx` syntax support)
+ [typescript-vim](https://github.com/leafgarland/typescript-vim) and [vim-tsx](https://github.com/ianks/vim-tsx) (for `.ts` and `.tsx` syntax support)

## typescript-language-server

The [typescript-language-server](https://github.com/theia-ide/typescript-language-server) is provided by [Theia](https://www.theia-ide.org/) for their IDE but can be used independently due to it's conformance with the Language Server Protocol.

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
    \ 'javascript.jsx': ['typescript-language-server', '--stdio'],
    \ 'typescript.tsx': ['typescript-language-server', '--stdio'],
    \ }
```

## References
+ [What to expect for code completion using Neovim](https://github.com/sourcegraph/javascript-typescript-langserver/issues/494#issuecomment-410197521)
+ [Completion is one character behind in neovim](https://github.com/sourcegraph/javascript-typescript-langserver/issues/432#issuecomment-368008061)
+ [Can't use TSX support in LanguageClient-neovim](https://github.com/theia-ide/typescript-language-server/issues/90)