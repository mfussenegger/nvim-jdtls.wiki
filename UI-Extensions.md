If you are on Neovim >= 0.6, nvim-jdtls uses `vim.ui.select`, that means plugins providing a `vim.ui.select` implementation will automatically be utilized.

If you're on an earlier version of Neovim or don't use a plugin providing a `vim.ui.select` implementation you can customize the inputlist based picker that is used for code-actions and various other actions by overriding the `require('jdtls.ui').pick_one_async` function:


If using [nvim-fzy][1]:

```vimL
lua require('jdtls.ui').pick_one_async = require('fzy').pick_one
```


If using [telescope.nvim][2]:

```vimL
lua <<
local finders = require'telescope.finders'
local sorters = require'telescope.sorters'
local actions = require'telescope.actions'
local pickers = require'telescope.pickers'
local action_state = require'telescope.actions.state'

require('jdtls.ui').pick_one_async = function(items, prompt, label_fn, cb)
  local opts = {}
  pickers.new(opts, {
    prompt_title = prompt,
    finder    = finders.new_table {
      results = items,
      entry_maker = function(entry)
        return {
          value = entry,
          display = label_fn(entry),
          ordinal = label_fn(entry),
        }
      end,
    },
    sorter = sorters.get_generic_fuzzy_sorter(),
    attach_mappings = function(prompt_bufnr)
      actions.select_default:replace(function()
        local selection = action_state.get_selected_entry(prompt_bufnr)

        actions.close(prompt_bufnr)

        cb(selection.value)
      end)

      return true
    end,
  }):find()
end
EOF
```

If using [nvim-lsputils][3]:

```lua
local jdtls_ui = require'jdtls.ui'
function jdtls_ui.pick_one_async(items, _, _, cb)
  require'lsputil.codeAction'.code_action_handlerr(nil, items, nil, nil, cb)
end
```


[1]: https://github.com/mfussenegger/nvim-fzy
[2]: https://github.com/nvim-telescope/telescope.nvim
[3]: https://github.com/RishabhRD/nvim-lsputils
