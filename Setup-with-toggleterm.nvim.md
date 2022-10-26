If you would like to be able to open files from inside of the terminal provided by [toggleterm.nvim](https://github.com/akinsho/toggleterm.nvim) (or perhaps your other terminal plugins), you can do that too!

In your config for toggleterm, you will probably want to include a keymap to automatically toggle the terminal off whenever the server receives the command to open a new file. The nested Neovim session sends `<C-N><C-\>` (see `:help CTRL-\_CTRL-N`) to the server session in order to tell the terminal to exit insert mode, so we'll hook into that.

To do this, you would add something along the lines this to your config for toggleterm:
```
vim.keymap.set('t', '<C-\\><C-N>', '<C-\\><C-N><CMD>lua require("FTerm").toggle()<CR>')
```

In your config for nvim-unception, set new terminal buffers to be opened in new tabs. See the following snippet for [Packer.nvim](https://github.com/wbthomason/packer.nvim):
```
    use
    {
        "samjwill/nvim-unception",
        config = function()
            vim.g.unception_open_buffer_in_new_tab = true
        end
    }
```

Voila! Neovim sessions launched from the toggled terminal now cause the requested file to be opened in a new tab instead!