_EDIT: As of a recent update, some of this information is out of date. The nested session no longer sends `<C-\\><C-N>` to escape terminal-insert mode, though the information regarding the new tab setting still applies. Hopefully this doesn't cause issues with most terminal-toggling plugins, but I will need to toy around with this to confirm when I get some free time._

If you would like to be able to open files from inside of the terminal provided by [FTerm.nvim](https://github.com/numToStr/FTerm.nvim) (or perhaps your other terminal-toggling plugins), you can do that too!

In your config, you will probably want to include a keymap to automatically toggle the terminal off whenever the server receives the command to open a new file. With nvim-unception, the nested Neovim session tells the server session to execute `<C-\><C-N>` (see `:help CTRL-\_CTRL-N`) in order to exit terminal-insert mode, so we'll need to hook into that. Basically, `<C-\><C-N>` needs to toggle the terminal off, or you might get some odd behavior.

To do this with FTerm.nvim, you would add something along the lines of this to your config:
```
vim.keymap.set('t', '<C-\\><C-N>', '<C-\\><C-N><CMD>lua require("FTerm").toggle()<CR>')
```
The idea will be the same for whatever terminal-toggling plugin that you decide to use.

Note that by adding this keymap, any time you press `<C-\><C-N>` in the built-in terminal emulator, your plugin terminal emulator will get toggled, which is probably not desirable. Therefore, if your terminal-toggling plugin of choice provides a function that can be run specifically to toggle the terminal _off_ rather than toggle it _on_ or _off_, it will be preferable to map to that instead.

In your config for nvim-unception, you will need to set the requested file buffers to be opened in new tabs rather than in the window that has focus. See the following snippet for [Packer.nvim](https://github.com/wbthomason/packer.nvim):
```
use
{
    "samjwill/nvim-unception",
    config = function()
        vim.g.unception_open_buffer_in_new_tab = true
    end
}
```

Voila! Neovim sessions launched from the floating terminal now cause the requested file to be opened in a new tab instead!