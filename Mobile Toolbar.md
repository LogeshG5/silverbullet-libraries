---
name: "Library/LogeshG5/Mobile Toolbar"
tags: meta/library
pageDecoration.prefix: "🧰 "
---

# Mobile Toolbar

```space-lua
-- ============================================================
-- Utility helpers
-- ============================================================

function mbtb_normalize_sel(raw)
    if not raw then return nil end
    local f = math.min(raw.from, raw.to)
    local t = math.max(raw.from, raw.to)
    if f == t then return nil end
    return { from = f, to = t }
end

function mbtb_split_lines(text)
    local lines = {}
    local remaining = text
    while true do
        local nl = remaining:find("\n")
        if nl then
            table.insert(lines, remaining:sub(1, nl - 1))
            remaining = remaining:sub(nl + 1)
        else
            table.insert(lines, remaining)
            break
        end
    end
    return lines
end

function mbtb_get_line_range(full, sel)
    if not sel or sel.from >= sel.to then return nil, nil, nil end
    local doc_len = #full
    local from_lua = sel.from + 1

    local line_from_lua = from_lua
    while line_from_lua > 1 do
        local prev = full:sub(line_from_lua - 1, line_from_lua - 1)
        if prev == "\n" then break end
        line_from_lua = line_from_lua - 1
    end

    local line_to_lua = sel.to
    if line_to_lua > 0 and line_to_lua <= doc_len then
        if full:sub(line_to_lua, line_to_lua) == "\n" then
            line_to_lua = line_to_lua - 1
        end
    end

    while line_to_lua < doc_len do
        local next_char = full:sub(line_to_lua + 1, line_to_lua + 1)
        if next_char == "\n" then break end
        line_to_lua = line_to_lua + 1
    end

    local line_from_cm = line_from_lua - 1
    local line_to_cm   = line_to_lua
    if line_from_cm > line_to_cm then return nil, nil, nil end
    return line_from_cm, line_to_cm, full:sub(line_from_lua, line_to_lua)
end

function mbtb_get_len(text)
    if utf8 and utf8.len then
        local ok, len = pcall(utf8.len, text)
        if ok and len then return len end
    end
    return #text
end

function mbtb_get_current_line_range(full)
    local ok_sel, raw_sel = pcall(editor.getSelection)
    if not ok_sel or not raw_sel then return nil, nil, nil end

    local cursor = raw_sel.from or 0
    local doc_len = #full

    -- Convert to Lua index
    local start_lua = cursor + 1

    -- Walk backward → start of line
    while start_lua > 1 do
        if full:sub(start_lua - 1, start_lua - 1) == "\n" then break end
        start_lua = start_lua - 1
    end

    -- Walk forward → end of line
    local end_lua = cursor
    while end_lua < doc_len do
        if full:sub(end_lua + 1, end_lua + 1) == "\n" then break end
        end_lua = end_lua + 1
    end

    local from_cm = start_lua - 1
    local to_cm   = end_lua

    if from_cm > to_cm then return nil, nil, nil end

    return from_cm, to_cm, full:sub(start_lua, end_lua)
end

command.define {
    name = "Text: Toggle Task Item",
    run = function()
        local ok_txt, full = pcall(editor.getText)
        if not ok_txt then return end

        local ok_sel, raw_sel = pcall(editor.getSelection)
        local sel = mbtb_normalize_sel(raw_sel)

        local lf, lt, block

        if sel then
            lf, lt, block = mbtb_get_line_range(full, sel)
        else
            lf, lt, block = mbtb_get_current_line_range(full)
            -- line is empty, so just insert
            if lf == lt then editor.insertAtCursor("- [ ] ") return end
        end

        if not lf then return end

        local lines = mbtb_split_lines(block)

        local all_are_tasks = true
        for _, l in ipairs(lines) do
            if l ~= "" then
                local is_task = l:match("^%- %[.%] ")
                if not is_task then
                    all_are_tasks = false
                    break
                end
            end
        end

        local nl = {}
        for _, l in ipairs(lines) do
            local s = l
            if all_are_tasks then
                s = (l:gsub("^%- %[.%] ", ""))
            else
                if l ~= "" then
                    s = (l:gsub("^%- %[.%] ", ""))
                    s = (s:gsub("^%- ", ""))
                    s = (s:gsub("^%d+%. ", ""))
                    s = "- [ ] " .. s
                end
            end
            table.insert(nl, s)
        end

        local new_block = table.concat(nl, "\n")
        editor.replaceRange(lf, lt, new_block)
        if sel then
          -- Retain selection only if text was already selected
          editor.setSelection(lf, lf + mbtb_get_len(new_block))
        end
    end
}

command.define {
    name = "Text: Toggle Bullet List",
    run = function()
        local ok_txt, full = pcall(editor.getText)
        if not ok_txt then return end

        local ok_sel, raw_sel = pcall(editor.getSelection)
        local sel = mbtb_normalize_sel(raw_sel)

        local lf, lt, block

        if sel then
            lf, lt, block = mbtb_get_line_range(full, sel)
        else
            lf, lt, block = mbtb_get_current_line_range(full)
            -- line is empty, so just insert
            if lf == lt then editor.insertAtCursor("- ") return end
        end

        if not lf then return end

        local lines = mbtb_split_lines(block)

        -- Check if all lines are already bullet points
        local all_are_bullets = true
        for _, l in ipairs(lines) do
            if l ~= "" then
                -- Match a hyphen followed by a space
                local is_bullet = l:match("^%- ")
                if not is_bullet then
                    all_are_bullets = false
                    break
                end
            end
        end

        local nl = {}
        for _, l in ipairs(lines) do
            local s = l
            if all_are_bullets then
                s = (l:gsub("^%- ", ""))
            else
                if l ~= "" then
                    s = (l:gsub("^%- ", ""))
                    s = "- " .. s
                end
            end
            table.insert(nl, s)
        end

        local new_block = table.concat(nl, "\n")
        editor.replaceRange(lf, lt, new_block)

        if sel then
          -- Retain selection logic
          editor.setSelection(lf, lf + mbtb_get_len(new_block))
        end
    end
}

-- function to toggle a specific header level
local function toggleHead(level)
  local line = editor.getCurrentLine()

  local text = line.text
  local currentLevel = string.match(text, "^(#+)%s*")
  currentLevel = currentLevel and #currentLevel or 0

  local textC = line.textWithCursor
  local posC = string.find(textC, "|^|", 1, true)

  local lineHead
  if posC > currentLevel + 1 then
    local bodyTextC = string.gsub(textC, "^#+%s*", "")
    if currentLevel == level then
      lineHead = bodyTextC
    else
      lineHead = string.rep("#", level) .. " " .. bodyTextC
    end
  else
    local bodyText = string.gsub(text, "^#+%s*", "")
    if currentLevel == level then
      lineHead = "|^|" .. bodyText
    else
      lineHead = string.rep("#", level) .. " |^|" .. bodyText
    end
  end
  editor.replaceRange(line.from, line.to, lineHead, true)
end

-- register commands Ctrl-1 → Ctrl-6
for lvl = 1, 6 do
  command.define {
    name = "Header: Toggle Level " .. lvl,
    key = "Ctrl-" .. lvl,
    run = function()
      toggleHead(lvl)
    end
  }
end
```

```space-style
/* -- Buttons ------------------------------------------------------------ */
.sb-mbtb-btn {
    flex-shrink: 0;
    width: 40px;
    height: 40px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 8px;
    border: none;
    background: transparent;
    color: var(--ui-accent-color);
}

.sb-mbtb-btn:active {
    background: var(--ui-accent-color);
    transform: scale(0.9);
}

.sb-mbtb-btn svg {
    width: 20px;
    height: 20px;
}

.sb-mbtb-separator {
    width: 2px;
    height: 24px;
    background-color: var(--top-border-color);
    /*margin: 0 8px;*/
    align-self: center;
    flex-shrink: 0;
}

.sb-toolbar-row {
    display: flex;
    align-items: center;
    /* ensure the row handles the layout correctly */
}

/* Move the find panel above the toolbar*/
.cm-panels.cm-panels-bottom {
    bottom: 52px !important;
}
```

```space-lua
-- priority: 1

-- 2. Menu Schema
local menus = {
    main = {
        { icon = "letter-h", sub = "headings" },
        { icon = "list-todo", cmd = "Text: Toggle Task Item" },
        { icon = "list", cmd = "Text: Toggle Bullet List" },
        { separator = true },
        { icon = "outdent", cmd = "Editor: Outdent" },
        { icon = "indent", cmd = "Editor: Indent" },
        { icon = "arrow-up", cmd = "Outline: Move Up" },
        { icon = "arrow-down", cmd = "Outline: Move Down" },
        { separator = true },
        { icon = "trash-2", cmd = "Delete Line" },
        { icon = "undo-2", cmd = "Editor: Undo" },
        { icon = "redo-2", cmd = "Editor: Redo" },
        { icon = "wand-sparkles", cmd = "Editor: Format" },
        { icon = "fold-vertical", cmd = "Outline: Toggle Fold" },
    },
    headings = {
        { icon = "arrow-left", sub = "main" },
        { icon = "heading-1", cmd = "Header: Toggle Level 1" },
        { icon = "heading-2", cmd = "Header: Toggle Level 2" },
        { icon = "heading-3", cmd = "Header: Toggle Level 3" },
    },
    selection_menu = {
        { icon = "bold", cmd = "Text: Bold" },
        { icon = "italic", cmd = "Text: Italic" },
        { icon = "quote", cmd = "Text: Quote" },
        { icon = "list-todo", cmd = "Text: Toggle Task Item" },
        { icon = "list", cmd = "Text: Toggle Bullet List" },
        { icon = "highlighter", cmd = "Text: Marker" },
        { icon = "trash-2", cmd = "Delete Line" },
    }
}

local currentMenu = "main"

-- 3. Core Rendering Function
function renderMobileToolbar(menuKey)
    currentMenu = menuKey
    local toolbar = js.window.document.getElementById("sb-mobile-toolbar")
    local sbroot = js.window.document.getElementById("sb-root")

    if not toolbar then
        toolbar = js.window.document.createElement("div")
        toolbar.id = "sb-mobile-toolbar"
        toolbar.role="toolbar"
        toolbar.className = "sb-keyboard-bar"
        toolbar.toggleAttribute('data-docked');
        sbroot.appendChild(toolbar)

        toolbar.addEventListener("click", function(e)
          editor.focus()
            local btn = e.target.closest(".sb-mbtb-btn")
            if not btn then return end

            e.preventDefault()
            e.stopPropagation()

            local action = btn.getAttribute("data-action")

            if action:sub(1,5) == "menu:" then
                renderMobileToolbar(action:sub(6))
            elseif action:sub(1,4) == "cmd:" then
                editor.invokeCommand(action:sub(5))
            end

        end)
    end

    local menuItems = menus[menuKey] or menus.main
    local html = '<div class="sb-keyboard-bar-buttons">'

    for _, item in ipairs(menuItems) do
        if item.separator then
            -- Render a visual divider instead of a button
            html = html .. '<div class="sb-mbtb-separator"></div>'
        else
        local action = item.sub and ("menu:" .. item.sub) or ("cmd:" .. item.cmd)
        local label  = item.cmd or item.sub
        html = html .. string.format(
            '<button class="sb-mbtb-btn" data-action="%s" aria-label="%s">%s</button>',
            action, label, icon.svg(item.icon)
        )
        end
    end

    html = html .. '</div>'
    toolbar.innerHTML = html
end

-- 4. Selection Logic
-- This function checks if text is selected and switches the menu
function updateToolbarState()
    local selection = editor.getSelection()
    local hasSelection = selection.from ~= selection.to

    if hasSelection and currentMenu ~= "selection_menu" then
        renderMobileToolbar("selection_menu")
    elseif not hasSelection and currentMenu == "selection_menu" then
        renderMobileToolbar("main")
    end
end

-- 5. Initialization & Event Polling
function initToolbar()
    renderMobileToolbar("main")

    -- Since SilverBullet doesn't always expose a direct 'onSelectionChange'
    -- event to Space Lua easily, we can poll or hook into the render loop.
    -- A simple interval is effective for mobile responsiveness.
    js.window.setInterval(function()
        updateToolbarState()
    end, 200)
end

function destroyToolbar()
    local toolbar = js.window.document.getElementById("sb-mobile-toolbar")
    if toolbar then toolbar.remove() end
end

-- Execute
-- Only show on mobile/small screens (optional check)
local isMobile = js.window.innerWidth < 1090 or js.window.navigator.userAgent:match("Android|iPhone|iPad")
if isMobile then
   initToolbar()
end
```
