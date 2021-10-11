# JavaScript/TypeScript Language Server

This serves as a guide on how to setup a JS/TS language server for LanguageClient-neovim.

## Requirements

+ Node.js and npm
+ [typescript-language-server](https://github.com/typescript-language-server/typescript-language-server)
+ [vim-javascript](https://github.com/pangloss/vim-javascript) and [vim-jsx](https://github.com/mxw/vim-jsx) (for `.js` and `.jsx` syntax support)
+ [typescript-vim](https://github.com/leafgarland/typescript-vim) and [vim-tsx](https://github.com/ianks/vim-tsx) (for `.ts` and `.tsx` syntax support)

## [typescript-language-server](https://github.com/typescript-language-server/typescript-language-server)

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

### Language Server Configuration

You can configure [preferences](https://github.com/typescript-language-server/typescript-language-server#initializationoptions). E.g. place the following in `<workspace root>/.vim/settings.json`:

```json
{
    "typescript-language-server": {
        "preferences": {
            "disableSuggestions": true
        }
    }
}
``` 


## References
+ [What to expect for code completion using Neovim](https://github.com/sourcegraph/javascript-typescript-langserver/issues/494#issuecomment-410197521)
+ [Completion is one character behind in neovim](https://github.com/sourcegraph/javascript-typescript-langserver/issues/432#issuecomment-368008061)
+ [Can't use TSX support in LanguageClient-neovim](https://github.com/theia-ide/typescript-language-server/issues/90)