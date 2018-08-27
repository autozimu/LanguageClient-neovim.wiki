Add LanguageClient-neovim settings:
```vim
let g:LanguageClient_serverCommands = {
    \ 'cpp': ['/usr/local/bin/clangd']
    \ }

" Alternatively, with cquery:
"let g:LanguageClient_serverCommands = {
"    \ 'cpp': ['/usr/local/bin/cquery',
"    \ '--init={"cacheDirectory":"/tmp/cquery/"}'],
"    \ 'c': ['/usr/local/bin/cquery',
"    \ '--init={"cacheDirectory":"/tmp/cquery/"}']
"    \ }

if !has('nvim')
  packadd nvim-yarp
  packadd vim-hug-neovim-rpc
endif
packadd LanguageClient-neovim
```

Trigger completion using [vim-mucomplete](https://github.com/lifepillar/vim-mucomplete):
```vim
set complete=.,w,b,u,k
set completeopt=menuone,noselect
let g:mucomplete#enable_auto_at_startup = 1
let g:mucomplete#chains = {}
let g:mucomplete#chains.default = ['omni', 'c-n', 'path', 'tags', 'dict']
let s:cpp_cond = { t -> t =~# '\%(->\|::\|\.\)$' }
let g:mucomplete#can_complete = {}
let g:mucomplete#can_complete.cpp = { 'omni': s:cpp_cond }
packadd vim-mucomplete
```