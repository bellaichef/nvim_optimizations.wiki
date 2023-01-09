Welcome to the nvim_optimizations wiki!

### Key bindings :

#### You'll find all bindings in these 2 files : 
* /nvim/lua/core/keympas.lua
* /nvim/lua/core/plugin_config/telescope.lua

You can of course edit them as you like.

By default, these are the keymaps I configured : 

##### General :
* [ctrl]+n : Toggle file explorer
* [space]h : ':nohlsearch<CR>' -- Disable text highlight after a search
* [space]dm : ':set mouse=<CR>' -- Disable mouse in NeoVim
* [space]em : ':set mouse=a<CR> -- Enable Mouse in NeoVim (default)

##### Telescope : 
* [space][space] : Lists open buffers in current neovim instance.
* [space]sf : Search files from working directory.
* [space]so : Lists previously open files.
* [space]sb : Live fuzzy search inside of the currently open buffer.
* [space]st : Lists tags in current directory with tag location file preview (users are required to run ctags -R to generate tags or update when introducing new changes)
* [space]sd : Searches for the string under your cursor in your current working directory
* [space]sg : Search for a string in your current working directory and get results live as you type, respects .gitignore. (Requires [ripgrep](https://github.com/BurntSushi/ripgrep))
* [space]? : Lists available help tags and opens a new window with the relevant help info.

