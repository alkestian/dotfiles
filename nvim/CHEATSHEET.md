# Neovim cheatsheet

Leader is `<Space>`. Can't remember a key? `<leader>?` shows keymaps for the current buffer and
`<leader>K` shows all of them (which-key).

## Warnings and code suggestions

Built-in defaults in Neovim 0.11, not set in this config.

| Keys | Action |
|---|---|
| `]d` / `[d` | Next / previous diagnostic |
| `]D` / `[D` | Last / first diagnostic |
| `<C-w>d` | Float with the full message under the cursor |
| `<leader>fd` | Telescope list of all diagnostics |
| `gra` | Code action (normal and visual). The quick-fix menu |
| `grn` | Rename symbol |
| `gO` | Document symbols |

Typical flow: `]d` to jump to a warning, `<C-w>d` to read it, `gra` to pick the fix.

## Docs and docstrings

| Keys | Action |
|---|---|
| `K` | Hover: signature plus doc comment for the symbol under the cursor (structs, funcs, methods, packages) |
| `K` `K` | Press again to jump into the float, to scroll or copy. `q` or `<C-w>c` closes it |
| `<C-s>` (insert) | Parameter help while typing a call |
| `<leader>gd` | Jump to the definition and read the source |
| `<C-b>` / `<C-f>` (insert) | Scroll the docs beside the completion menu |

Hover only shows what the language server knows, so a symbol with no doc comment shows just its
type. For stdlib or package docs outside the project, run `go doc <pkg>.<Symbol>` in a terminal.

## Go to (LSP)

| Keys | Action |
|---|---|
| `<leader>gd` | Definition |
| `<leader>gu` | Declaration |
| `<leader>gi` | Implementation |
| `<leader>gr` | References |
| `<leader>gb` | Back (`<C-o>`) |
| `<leader>gtd` / `gti` / `gtr` / `gtt` | Telescope: definitions / implementations / references / type definitions |
| `grr` / `gri` / `grt` | Built-in references / implementation / type definition |

## Find (Telescope)

| Keys | Action |
|---|---|
| `<leader>ff` | Find files |
| `<leader>fg` | Live grep |
| `<leader>fr` | Resume last search |
| `<leader>fb` | Buffers |
| `<leader>fc` | Git commits |
| `<leader>fh` | Search current buffer |
| `<leader>fd` | Diagnostics |

## Buffers (`<leader>t`)

| Keys | Action |
|---|---|
| `<leader>tn` / `tp` | Next / previous buffer |
| `<leader>t1`..`t9` | Go to buffer N |
| `<leader>tf` / `tl` | First / last buffer |
| `<leader>tb` | Last used buffer |
| `<leader>tcc` | Close current buffer |
| `<leader>tc1`..`tc9` | Close buffer N |
| `<leader>tca` | Close all buffers |

## Splits (`<leader>sp`)

| Keys | Action |
|---|---|
| `<leader>spv` / `sph` | Vertical / horizontal split |
| `<leader>spV` / `spH` | Same, but the original window shows the alternate file |
| `<leader>spc` | Close split |
| `<leader>spo` | Close other splits |
| `<leader>sp=` / `sp-` | Widen / narrow |
| `<leader>sp+` / `sp_` | Heighten / shorten |
| `<leader>sp0` | Equalize |
| `<C-h/j/k/l>` | Move between splits and tmux panes |

## Files and sessions

| Keys | Action |
|---|---|
| `<leader>e` | Toggle file explorer |
| `<leader>fe` | Reveal current file in explorer |
| `<leader>o` | Focus explorer |
| `<leader>ss` | Restore session |
| `<leader>sl` | Restore last session |
| `<leader>sd` | Don't save session on exit |

## Git diffs (Diffview)

| Keys | Action |
|---|---|
| `<leader>dvo` / `dvc` | Open / close |
| `<leader>dvh` | Branch history |
| `<leader>dvf` | History of this file |
| `<leader>dvm` | `origin/main...HEAD`, the feature branch against main |

## Editing

| Keys | Action |
|---|---|
| `jk` (insert) | Escape |
| `<leader>/` | Toggle comment (line, or selection in visual) |
| `<leader>m` | Add cursor down (vim-visual-multi) |
| `j` / `k` | Move by visual line |
| `<leader>ww` | Toggle wrap |
| `<leader>wl` | Toggle linebreak |
| `<leader>csv` | Toggle CSV view (`<Tab>`/`<S-Tab>` fields, `<Enter>`/`<S-Enter>` rows) |
| Format | Runs on save (conform) |

## Completion (insert mode)

| Keys | Action |
|---|---|
| `<C-Space>` | Open completion |
| `<CR>` | Accept (selects the first item if none chosen) |
| `<C-e>` | Dismiss |
| `<C-b>` / `<C-f>` | Scroll docs up / down |

## General

| Keys | Action |
|---|---|
| `<leader>q` | Quit all (`:qa`) |
| `<leader>so` | Re-source `init.lua` |
