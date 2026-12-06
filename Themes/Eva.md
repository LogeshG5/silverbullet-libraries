---
name: Library/LogeshG5/Themes/Eva
tags: meta/library
description: SilverBullet Eva and Eva Dark theme
files:
- Eva/Light.md
- Eva/Dark.md
---

## CSS Variables Mapping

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

### Scrollbar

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
#sb-main .cm-editor .sb-checkbox {
    display: inline-block;
    text-align: center;
    <!-- width: 3ch; -->
    text-indent: 0;
    line-height: 1
}
.sb-checkbox {
    cursor: text !important;
}
#sb-main .cm-editor input[type="checkbox"] {
    appearance: none;
    -webkit-appearance: none;
    display: inline-block;
    box-sizing: border-box;
    vertical-align: 0em !important;

    /* Actual clickable area */
    width: 2.4em;
    <!-- height: 2.4em; -->

    margin: -0.6em;
    padding: 0;

    border: 0;
    border-radius: 3px;
    background: transparent;

    cursor: pointer;
    position: relative;
}

#sb-main .cm-editor input[type=checkbox]::before {
    content: "";
    position: absolute;

    width: 1.2em;
    height: 1.2em;

    left: 50%;
    top: 50%;
    transform: translate(-50%, -50%);

    box-sizing: border-box;
    border: 2px solid var(--base04);
    border-radius: 3px;
    background: transparent;

    transition: background-color 0.15s ease, border-color 0.15s ease;
}
#sb-main .cm-editor input[type=checkbox]:checked::before {
    background: var(--base03);
    border-color: var(--base03);

}
#sb-main .cm-editor input[type=checkbox]:checked::after {
    content: "";
    position: absolute;
    left: 43%;
    top: 14%;
    width: .35em;
    height: .67em;
    border: solid var(--base01);
    border-width: 0 2px 2px 0;
    transform: rotate(45deg);
      border-radius: 5%;
}
```

### Fix Underscore in Page Picker

```space-styled
.sb-nav-input:focus-visible {
  outline: none;
  box-shadow: none;
}
```

### Fix Search Highlight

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
