---
name: "Library/LogeshG5/Bulk Task Updater"
tags: meta/library
pageDecoration.prefix: " "
---

> **note** Note
> Do not run these command in this page as it will update the code

```space-lua
command.define {  
  name = "Task: Mark All Undone",  
  run = function()  
    local selection = editor.getSelection()  
    if selection and selection.text and selection.text ~= "" then  
      -- Apply to selection only  
      local newText, count = string.gsub(selection.text, "%[([xX])%]", "[ ]")  
      if count > 0 then  
        editor.replaceRange(selection.from, selection.to, newText)  
        editor.flashNotification("Marked " .. count .. " tasks as undone in selection")  
      end  
    else  
      -- Fallback to full page when no selection  
      local text = editor.getText()  
      local newText, count = string.gsub(text, "%[([xX])%]", "[ ]")  
      editor.setText(newText, false)  
      editor.flashNotification("Marked " .. count .. " tasks as undone")  
    end  
  end  
}
```

```space-lua
command.define {  
  name = "Task: Toggle All Tasks",  
  run = function()  
    local function toggleTasks(text)
      local count = 0
      local newText = string.gsub(text, "%[(%s?[xX]?)%]", function(mark)
        count = count + 1
        if mark:lower() == "x" then
          return "[ ]"
        else
          return "[x]"
        end
      end)
      return newText, count
    end

    local selection = editor.getSelection()  

    if selection and selection.text and selection.text ~= "" then  
      -- Apply to selection only  
      local newText, count = toggleTasks(selection.text)
      if count > 0 then  
        editor.replaceRange(selection.from, selection.to, newText)  
        editor.flashNotification("Toggled " .. count .. " tasks in selection")  
      end  
    else  
      -- Fallback to full page when no selection  
      local text = editor.getText()  
      local newText, count = toggleTasks(text)
      editor.setText(newText, false)  
      editor.flashNotification("Toggled " .. count .. " tasks")  
    end  
  end  
}
```

