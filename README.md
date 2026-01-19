# Oz's Workshop

```
                        ___
                       /\  \
      ___             /::\  \
     /\__\           /:/\:\__\
    /:/__/          /:/ /:/  /
   /::\  \         /:/_/:/  /
   \/\:\  \        \:\/:/  /
      \:\__\        \::/__/
       \/__/         ~~

   THE WIZARD'S WORKSHOP
   ----------------------
   "Pay no attention to the
    man behind the curtain"
```

> *Through the emerald gates, you'll find enchanted tools for Claude Code.*

A curated collection of Claude Code plugins, crafted with care by **Oz** — the coding wizard.

## Available Spells

| Plugin | Description | Category |
|--------|-------------|----------|
| **[memento](https://github.com/oezguercelebi/memento-plugin)** | Context simulator and token optimizer. Know your limits. | Productivity |

*More enchantments coming soon...*

## Installation

### Add the Workshop

```bash
claude /plugin marketplace add oezguercelebi/ozs-workshop
```

### Install a Plugin

```bash
claude /plugin install memento@ozs-workshop
```

Or browse available plugins:
```bash
claude /plugin
# Navigate to: Discover > ozs-workshop
```

## The Wizard's Philosophy

Every plugin in this workshop follows three principles:

1. **Transparency** — Know exactly what's happening
2. **Efficiency** — Do more with less
3. **Elegance** — Simple solutions to complex problems

## Submitting Your Own Spell

Got a plugin worthy of the workshop? Open a PR or [reach out](https://www.linkedin.com/in/oezguercelebi/).

Requirements:
- Clean, documented code
- Solves a real problem
- Follows Claude Code plugin conventions

## Structure

```
ozs-workshop/
├── .claude-plugin/
│   └── marketplace.json    # The spell registry
├── plugins/                # Local plugins (if any)
└── README.md               # You are here
```

---

*"I am Oz, the Great and Powerful!"*

— Or just a developer who likes clean context windows.

[![License: MIT](https://img.shields.io/badge/License-MIT-emerald.svg)](LICENSE)
