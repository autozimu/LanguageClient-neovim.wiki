[ccls](https://github.com/MaskRay/ccls) is a C/C++/ObjC language server supporting cross references, hierarchies, completion and semantic highlighting.

See [Getting-started](https://github.com/MaskRay/ccls/wiki/Getting-started) for build instructions.

Then put these lines to your vimrc:
```vim
let g:LanguageClient_serverCommands = {
      \ 'c': ['/path/to/ccls/Release/ccls'],
      \ 'cpp': ['/path/to/ccls/Release/ccls'],
      \ 'objc': ['/path/to/ccls/Release/ccls'],
      \ }
```

You are all set! Many LSP standard operations textDocument/definition textDocument/references textDocument/hover should work out of the box. You may want to customize some behavior, see:

* [wiki/Initialization-options](https://github.com/MaskRay/ccls/wiki/Initialization-options)
* [wiki/LanguageClient-neovim](https://github.com/MaskRay/ccls/wiki/LanguageClient-neovim). It includes a section introduction [custom cross references](https://github.com/MaskRay/ccls/wiki/LanguageClient-neovim#custom-cross-references).