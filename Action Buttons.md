
```space-lua
-- priority: 1
-- boot: true
config.set("actionButtons", {
  {
    icon = "home",
    description = "Go to the index page",
    command = "Navigate: Journal Index",
    priority = 3,
    dropdown = false,
  },
  {
    icon = "folder-tree",
    description = "Tree View",
    command = "Navigate: Tree",
    priority = 2.9,
  },
  {
    icon = "search",
    description = "Search",
    command = "Space: Search",
    priority = 2.8,
  },
  {
    icon = "book",
    description = "Open page",
    command = "Navigate: Page Picker",
    priority = 2,
    dropdown = false,
  },
  {
    icon = "terminal",
    description = "Run command",
    command = "Open Command Palette",
    priority = 1,
  },
  {
    icon = "chevron-left",
    description = "Go back",
    standalone = true,
    priority = 0,
    run = function()
      editor.goHistory(-1)
    end,
  },
  {
    icon = "profile",
    description = "Account",
    accountManaged = true,
    priority = -2,
  },
})
```