The main setting we'll want to enable is opening files in new tabs. Before getting started, we should note that many, if not most terminal toggling plugins are not made to handle navigating away from the terminal automatically on a new tab opening. As a result, what can happen is the requested file is opened in a new tab, but the terminal is still extant in the initial window that launched the command in the first place. This can cause some somewhat quirky behavior, depending on the terminal-toggling plugin you're using, but is mostly harmless.

I have a [PR](https://github.com/samjwill/nvim-unception/pull/43) that would facilitate handling this odd behavior a bit better, but I'm not sure if there's demand for it honestly, so I'm hesitant to merge it. If you want to be able to dismiss the terminal in the tab that was navigated away from, open an issue and let me know! In the meantime, feel free to use the branch instead if you want to set the new callback option to dismiss the terminal window prior to switching tabs.

With that out of the way, for a basic setup using the main branch, see the following snippet for [Packer.nvim](https://github.com/wbthomason/packer.nvim):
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