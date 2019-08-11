## FAQ:

### Snipppet
* Why not use coc-snippets.
1. Visual replacement cant work no matter how virtualedit configured.
2. printf/fprintf performs wrong.
3. Everything works fine using original UltiSnips.
* Code completion plugins: YCM->Coc.nvim(cquery)
1. LSP mechanism looks better than YCM.
2. `.ycm_xxx.cfg` is hard to configure.
3. More important, coc.nvim with cquery not only provide code-completion function but also find-reference/goto-definition（more accurate than ctags/cscope).
4. Easy to install.