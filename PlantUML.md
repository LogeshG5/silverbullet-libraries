---
name: "Library/LogeshG5/PlantUML"
tags: meta/library
---

# PlantUML

Render PlantUML diagrams directly inside SilverBullet using the TeaVM-compiled PlantUML browser engine. No Java installation or remote rendering server is required.

## Installation

1.  Run **Library: Install**.
2.  Install this library from your space.
3.  PlantUML is loaded from jsDelivr by default.
4.  Run **PlantUML: Download bundles for offline use** To keep the renderer in your space.

## Usage

Create a fenced code block using `plantuml`:

```plantuml
@startuml
Alice -> Bob: Hello
Bob --> Alice: Hi!
@enduml
```

## Configuration

```space-lua
config.set("plantuml", {
  version = "1.2026.10",
  cdnBase = "https://cdn.jsdelivr.net/npm/@plantuml/core@1.2026.10",
  plantumlPath = "Library/LogeshG5/PlantUML/plantuml.js",
  vizPath = "Library/LogeshG5/PlantUML/viz-global.js",
})
```

## Implementation

```space-lua
plantuml = plantuml or {}

local PLANTUML_DEFAULTS = {
  version = "1.2026.10",
  cdnBase = "https://cdn.jsdelivr.net/npm/@plantuml/core@1.2026.10",
  plantumlPath = "Library/LogeshG5/PlantUML/plantuml.js",
  vizPath = "Library/LogeshG5/PlantUML/viz-global.js",
}

local function plantumlConfig()
  local cfg = config.get("plantuml", {})
  local version = cfg.version or PLANTUML_DEFAULTS.version
  return {
    cdnBase = cfg.cdnBase or
      ("https://cdn.jsdelivr.net/npm/@plantuml/core@" .. version),
    plantumlPath = cfg.plantumlPath or PLANTUML_DEFAULTS.plantumlPath,
    vizPath = cfg.vizPath or PLANTUML_DEFAULTS.vizPath,
  }
end

local function loadVizScript(url)
  local document = js.window.document
  local existing = document.querySelector(
    'script[data-plantuml-viz="true"]'
  )
  if existing and existing.dataset.loaded == "true" then
    return true
  end

  if existing then
    return js.new(js.window.Promise, function(resolve, reject)
      existing.addEventListener("load", function()
        resolve(true)
      end, { once = true })
      existing.addEventListener("error", function()
        reject("Failed to load PlantUML Viz.js")
      end, { once = true })
    end)
  end

  return js.new(js.window.Promise, function(resolve, reject)
    local script = document.createElement("script")
    script.src = url
    script.dataset.plantumlViz = "true"
    script.onload = function()
      script.dataset.loaded = "true"
      resolve(true)
    end
    script.onerror = function()
      script.remove()
      reject("Failed to load PlantUML Viz.js from " .. url)
    end
    document.head.appendChild(script)
  end)
end

function getSpaceFilePath(path)
  local base = js.window.document.baseURI:gsub("/+$", "") .. "/"
  local rel = path:gsub("^/+", "")
  return base .. ".fs/" .. rel
end

function plantuml.load()
  if plantuml._module then
    return plantuml._module
  end

  local cfg = plantumlConfig()
  local localModule = space.fileExists(cfg.plantumlPath)
  local module
  if localModule then
    module = js.importFromSpace(cfg.plantumlPath)
  else
    module = js.import(cfg.cdnBase .. "/plantuml.js")
  end

  local vizUrl
  if space.fileExists(cfg.vizPath) then
    -- SilverBullet's filesystem serves space files through /.fs.
    vizUrl = getSpaceFilePath(cfg.vizPath)
  else
    vizUrl = cfg.cdnBase .. "/viz-global.js"
  end

  loadVizScript(vizUrl)
  plantuml._module = module
  return module
end

function plantuml.diagram(source, opts)
  if type(source) ~= "string" then
    error("plantuml.diagram: source must be a string")
  end

  local module = plantuml.load()
  local div = js.window.document.createElement("div")
  div.className = "sb-plantuml"

  local output = js.window.document.createElement("div")
  output.className = "sb-plantuml-output"
  div.appendChild(output)

  local errorBox = js.window.document.createElement("pre")
  errorBox.className = "sb-plantuml-error"

  local lines = {}
  for line in string.gmatch(source .. "\n", "(.-)\n") do
    lines[#lines + 1] = line
  end

  local themeScheme = (theme.getActive().scheme == "dark") and true or false
  local renderOpts = opts or {dark = themeScheme}

  local ok, err = pcall(function()
    module.renderToString(
      lines,
      function(svg)
        output.innerHTML = svg
      end,
      function(error)
        errorBox.textContent = tostring(error)
        div.appendChild(errorBox)
      end,
      renderOpts
    )
  end)

  if not ok then
    errorBox.textContent = tostring(err)
    div.appendChild(errorBox)
  end

  return widget.new {
    html = div,
    display = "block",
    markdown = "```plantuml\n" .. source .. "\n```",
  }
end

-- Download both TeaVM browser bundles for offline use.
command.define {
  name = "PlantUML: Download bundles for offline use",
  run = function()
    local cfg = plantumlConfig()
    local files = {
      {
        url = cfg.cdnBase .. "/plantuml.js",
        path = cfg.plantumlPath,
      },
      {
        url = cfg.cdnBase .. "/viz-global.js",
        path = cfg.vizPath,
      },
    }

    editor.flashNotification("Downloading PlantUML bundles…")

    for _, file in ipairs(files) do
      local res = net.proxyFetch(file.url, {
        responseEncoding = "text/plain",
      })

      if not (res and res.ok) then
        editor.flashNotification(
          "PlantUML download failed: " .. file.url ..
          " (HTTP " .. tostring(res and res.status) .. ")",
          "error"
        )
        return
      end

      space.writeFile(
        file.path,
        js.new(js.window.TextEncoder).encode(res.body)
      )
    end

    plantuml._module = nil

    editor.flashNotification(
      "PlantUML bundles installed. Reload to use the local copies.",
      "info",
      {
        actions = {
          {
            name = "Reload",
            run = function()
              editor.reloadUI()
            end,
          },
        },
      }
    )
  end,
}

codeWidget.define {
  language = "plantuml",
  render = function(body)
    return plantuml.diagram(body)
  end,
}
```

## Styling

```space-style
.sb-plantuml {
  width: 100%;
  overflow: auto;
  background: var(--root-background-color);
  color: var(--root-color);
  border-radius: 6px;
}

.sb-plantuml-output {
  display: flex;
  justify-content: center;
  min-width: max-content;
}

.sb-plantuml-output svg {
  max-width: 100%;
  height: auto;
}

.sb-plantuml-error {
  color: var(--error-color);
  white-space: pre-wrap;
  overflow-wrap: anywhere;
}
```
