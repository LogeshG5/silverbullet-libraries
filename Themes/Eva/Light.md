---
description: The EVA light look of SilverBullet.
tags: meta/theme
displayName: SilverBullet Eva Light
scheme: light
fonts:
  editor: ia-writer-mono
counterpart: "[[Library/Logeshg5/Themes/Eva/Light]]"
---

## Base 16 Variables

### EVA Dark

```space-style
/* priority: 1 */
html[data-theme="dark"] {
  /* Backgrounds */
  --base00: #181a1f; /* Darkest */
  --base01: #21252b; /* Sidebar */
  --base02: #373e47; /* Highlight / Selection */
  --base03: #676e95; /* Comment / Muted */
  --base04: #5c617d; /* Subtle */

  /* Text */
  --base05: #9da5b3; /* Main Editor */
  --base06: #b0b7c3; /* Default / Main */
  --base07: #d7dae0; /* Bright */

  /* Syntax & Accents */
  --base08: #96d0ff; /* Red / Error  changed to blue*/
  --base09: #ff9070; /* Orange / Coral */
  --base0A: #e4bf7f; /* Yellow */
  --base0B: #98c379; /* Green */
  --base0C: #56b7c3; /* Cyan */
  --base0D: #96d0ff; /* Primary Accent / subtle Blue */
  --base0E: #e275ad; /* Purple changed to pink*/
  --base0F: #cf68e1; /* Magenta */

  /* Extended UI Elements  -- Not Used*/
  --base10: #23272f; /* Dropdown */
  --base11: #282c34; /* Main Background */
  --base12: #f14c4c; /* Bright Red */
  --base13: #ff8a4c; /* Bright Orange */
  --base14: #3ec141; /* Bright Green */
  --base15: #56b7c3; /* Bright Cyan */
  --base16: #6495ee; /* Bright Blue */
  --base17: #cf68e1; /* Bright Magenta */
}
```


```space-style
/* priority: 1 */
html {

    /* ----------------------------------------------------
     Core Branding & Accents
     ---------------------------------------------------- */
  --ui-accent-color: var(--base0D); /* Primary Accent (Blue) */
  --ui-accent-text-color: var(--base0D);
  --ui-accent-contrast-color: var(--base00); /* Text on accent background */
  --highlight-color: color-mix(in srgb, var(--base0A) 40%, transparent); /* Highlight (Yellow) */
  --link-color: var(--base0D);
  --link-missing-color: var(--base09); /* Missing link (Orange) */
  --link-invalid-color: var(--base08); /* Invalid link (Red) */
  --meta-color: var(--base03);         /* Structure/Meta (Brown/Dark Red) */
  --meta-subtle-color: var(--base03);  /* Muted metadata (Comments/Gray) */
  --subtle-color: var(--base04);       /* Secondary layout text */
  --subtle-background-color: color-mix(in srgb, var(--base03) 12%, transparent);

  /* ----------------------------------------------------
     Main Layout Canvas
     ---------------------------------------------------- */
  --root-background-color: var(--base00); /* Core Canvas Background */
  --root-color: var(--base05);            /* Core Text Foreground */

  /* Top Status & Navigation Bar */
  --top-color: var(--base05);
  --top-background-color: var(--base00);
  --top-border-color: var(--base01);
  --top-sync-error-color: var(--base08);
  --top-sync-error-background-color: color-mix(in srgb, var(--base08) 15%, transparent);
  --top-saved-color: var(--base06);
  --top-unsaved-color: var(--base03);
  --top-loading-color: var(--base04);

  /* Workspace Panels & Sidebar */
  --panel-background-color: var(--base00);
  --panel-border-color: var(--base02);
  --bhs-background-color: var(--base00);
  --bhs-border-color: var(--base02);

  /* Code Blocks & Token Highlighting */
  --editor-struct-color: var(--base0E);
  --editor-code-comment-color: var(--base03);
  --editor-code-variable-color: var(--base08);
  --editor-code-typename-color: var(--base0A);
  --editor-code-string-color: var(--base0B);
  --editor-code-number-color: var(--base09);
  --editor-code-operator-color: var(--base0C);
  --editor-code-info-color: var(--subtle-color);
  --editor-code-atom-color: var(--base09);

    /* Layout Typography Constraints */
   --ui-font: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans", sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji";
   --editor-font: "Consolas", "iA-Mono", "Menlo";
   --editor-width: 1000px;
}
```

## Style Customizations

### Headings

```space-style
/* Editor colors */
#sb-editor {
  .sb-line-h1 > span {
    color: var(--base0B);
  }
  .sb-line-h2 {
    color: var(--base0A);
    font-size: 18px;
  }
  .sb-line-h3 {
    color: var(--base0E);
  }
  .sb-line-h4 {
    color: var(--base0D);
  }
  .sb-line-h5 {
    color: var(--base0C);
  }
  .sb-line-h6 {
    color: var(--base0F);
  }
}
```

### Handy Scrollbar

```space-style
/* scrollbar */
::-webkit-scrollbar {
 width: 15px;
 background: var(--base01);
}

::-webkit-scrollbar-track {
 background: transparent;
 border-radius: 15px;
}

::-webkit-scrollbar-thumb {
 background: var(--base02);
}
```

### Task

```space-style
#sb-main .cm-editor :is(.sb-checkbox, .sb-task) input[type="checkbox"] {
    vertical-align: 0.02em;
    border-radius: 20%;
    margin: 0px 0.15em 0px 0px;
    border-color: var(--base04);
}

#sb-main .cm-editor :is(.sb-checkbox, .sb-task) input[type="checkbox"]:checked {
    background: var(--base04);
    border-color: var(--base04);
}
```

### Pimped Search Highlight

```space-style
.sb-nav-primary mark, .sb-nav-description mark {
    color: var(--base0E) !important;
}
```

### No Shadow for Modals

```space-style
.sb-modal:has(>.sb-nav-root-modal) {
    box-shadow: none;
}
```
