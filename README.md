<!--
 Copyright (c) 2026 Joseph Hale
 
 This Source Code Form is subject to the terms of the Mozilla Public
 License, v. 2.0. If a copy of the MPL was not distributed with this
 file, You can obtain one at http://mozilla.org/MPL/2.0/.
-->

<div align="center">

# waybar-rtk-gain

A Waybar module showing how much further [RTK](https://github.com/rtk-ai/rtk) stretches
your LLM quota this week.

<!-- BADGES -->
[![](https://badgen.net/github/license/thehale/waybar-rtk-gain)](https://github.com/thehale/waybar-rtk-gain/blob/master/LICENSE)
[![](https://badgen.net/badge/icon/Sponsor/pink?icon=github&label)](https://github.com/sponsors/thehale)
[![Joseph Hale's software engineering blog](https://jhale.dev/badges/website.svg)](https://jhale.dev)
[![](https://jhale.dev/badges/follow.svg)](https://www.linkedin.com/comm/mynetwork/discovery-see-all?usecase=PEOPLE_FOLLOWS&followMember=thehale)

```
RTK 2.3×

  ┌────────────────────────────────────┐
  │ Quota going 2.3× further this week │
  │                                    │
  │  original    4.8M tokens  ▆▇█▂▁▆▂  │
  │  with RTK    2.1M tokens  ▄▄▃▂▁▅▁  │
  │  ────────────────                  │
  │  saved       2.7M tokens  (55.9%)  │
  │                                    │
  │  across 711 commands               │
  └────────────────────────────────────┘
```

</div>

`original` counts how many input tokens your commands would without RTK. `with RTK` shows how many survive to reach your LLMs.


## Quickstart

> [!NOTE]
>
> Needs [`rtk`](https://github.com/rtk-ai/rtk),
> [`waybar`](https://github.com/Alexays/Waybar/) 0.15+,
> [`jq`](https://jqlang.github.io/jq/),
> [`awk`](https://www.gnu.org/software/gawk/), and
> [`numfmt`](https://www.gnu.org/software/coreutils/).
> No Nerd Font required.

Copy the three files into place:

```bash
install -Dm755 waybar-rtk-gain ~/.local/bin/waybar-rtk-gain
install -Dm644 module.jsonc ~/.config/waybar/rtk-gain.jsonc
install -Dm644 style.css ~/.config/waybar/rtk-gain.css
```

Then add three lines to your own Waybar config, since Waybar can't merge them
in for you. In `config.jsonc`:

```jsonc
"include": ["/home/YOU/.config/waybar/rtk-gain.jsonc"],
"modules-right": ["custom/rtk-gain", ...]
```

In `style.css`:

```css
@import "rtk-gain.css";
```

Restart Waybar and you're done:

```bash
omarchy restart waybar   # or: pkill waybar && waybar &
```

> [!TIP]
>
> Not on Omarchy? The click actions open `rtk gain` in an Omarchy floating
> terminal. Swap them for your own terminal in `rtk-gain.jsonc`, or delete them.

## Troubleshooting

Run `waybar-rtk-gain` yourself — it should print a line of JSON. Empty output
means `rtk` isn't installed; the module hides itself rather than showing an
error.

If that works but the bar stays blank, Waybar probably can't find the script.
Its PATH is the session's, not your shell's:

```bash
cat /proc/$(pgrep -x waybar)/environ |  # Waybar's env, NUL-separated
  tr '\0' '\n' |                        # one variable per line
  grep ^PATH=                           # keep just PATH
```

The `include` path must be absolute. Waybar reads it directly, so `~` and
environment variables don't expand.

## Uninstall

Remove the three lines you added to Waybar's `config.jsonc` and `style.css`, then:

```bash
rm ~/.local/bin/waybar-rtk-gain ~/.config/waybar/rtk-gain.{jsonc,css}
```

## License
Copyright (c) 2026 Joseph Hale, All Rights Reserved

Provided under the terms of the [Mozilla Public License, version 2.0](./LICENSE)

<details>

<summary><b>What does the MPL-2.0 license allow/require?</b></summary>

### TL;DR

You can use files from this project in both open source and proprietary
applications, provided you include the above attribution. However, if
you modify any code in this project, or copy blocks of it into your own
code, you must publicly share the resulting files (note, not your whole
program) under the MPL-2.0. The best way to do this is via a Pull
Request back into this project.

If you have any other questions, you may also find Mozilla's [official
FAQ](https://www.mozilla.org/en-US/MPL/2.0/FAQ/) for the MPL-2.0 license
insightful.

If you dislike this license, you can contact me about negotiating a paid
contract with different terms.

**Disclaimer:** This TL;DR is just a summary. All legal questions
regarding usage of this project must be handled according to the
official terms specified in the `LICENSE` file.

### Why the MPL-2.0 license?

I believe that an open-source software license should ensure that code
can be used everywhere.

Strict copyleft licenses, like the GPL family of licenses, fail to
fulfill that vision because they only permit code to be used in other
GPL-licensed projects. Permissive licenses, like the MIT and Apache
licenses, allow code to be used everywhere but fail to prevent
proprietary or GPL-licensed projects from limiting access to any
improvements they make.

In contrast, the MPL-2.0 license allows code to be used in any software
project, while ensuring that any improvements remain available for
everyone.

</details>

