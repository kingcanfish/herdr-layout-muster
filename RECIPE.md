# Muster

Herdr's `main` layout with a sidebar that shows what every agent is doing. Spaces carry a count per kind of agent, machines are one strip of tabs between the Spaces and Agents lists, agents are listed by session title, and each status has the same icon in the sidebar, the tab strip, the pane header and the search picker. Colors are Ghostty's defaults.

![Muster](preview.png)

## What you see

A row: a 268px sidebar on the left, the work area on the right. No title bar; the traffic lights sit at 12,16.

**Sidebar**, top to bottom, on the `chrome` color:

1. **Header**, 46px: the Herdr mark and name, then a search button, a Settings gear (with a dot when an update is ready) and the sidebar fold button. There is no footer.
2. **Spaces list**, in a frame of its own (1px border, radius 8, 8px side margins). Each row has an 18px colored letter tile, the space's name, and at the right an icon and count per kind of agent in it (Claude Code ×2, Codex ×1). A second, dimmed line shows the branch when it is not main/master, with `↑n` ahead in `ansi2` and `↓n` behind in `ansi1`.
3. **Machine tabs**, one strip in a frame (radius 8). Tabs are equal width. Each has an 18px tile with a monitor icon (this computer) or a server icon (a remote machine), an 8px connection dot at the tile's corner, the machine's name, and counts of its agents: `!n` needs you, `✓n` done, `⣾n` working. The counts sit beside the name, or under it (the tab grows from 26px to 40px) when they don't fit. At the end: `+` (24px) and the sort button (24px).
4. **Pinned block**, shown only when an agent is pinned: a "Pinned n" title and one row per pinned agent, each with the machine's name.
5. **Agents list**, in a frame like the Spaces list. Rows have the agent's icon, its session title, the time since its last status change and its status icon. In the grouped view rows sit under their space; in the Priority view they sit under "Needs you", "Done", "Working" and "Idle" headings with counts.

The two list frames and the open tab take the open machine's color: `#5b8def` for this computer, `#8b7cf6` for a remote machine, the theme's `dim` when it is not connected. The frame border is that color at 50% alpha, the fill at 5%.

**Work area**, top to bottom:

1. **Tab strip**, 42px: one tab per tab of the space, labeled with its name or its lead agent's title, then `+`, Files and Changes buttons at the right.
2. **Panes**, 8px padding and 8px gaps. Each pane has a 1px border, radius 10 and a 30px header that is always shown: the agent's icon, its name, the folder, and the status at the right. The focused pane's border is the `accent` color. A Files/Changes panel (368px, hidden at first) opens at the right.
3. **Status bar**, 28px: the machine, the branch, the agent count and how many need you.

**Type and color:** terminals use Maple Mono NF CN at 13px, weight 300, with ligatures; the interface uses PingFang SC. Terminal padding is 14px by 12px. The theme is `ghostty`: background `#282c34`, foreground `#ffffff`, selection `#3e4451`, Ghostty's 16 ANSI colors, and three status colors: working `#7aa6da`, done `#b9ca4a`, needs you `#d54e53`.

## How it behaves

**Statuses.** Each has its own shape, the same in every place:

| Status | Agents list | Tab strip | Pane header | Spaces rail | Picker |
|---|---|---|---|---|---|
| blocked | `Needs you` badge, or a 14px `!` tile in compact rows | `!` tile | `Needs you` badge | `!` | `!` |
| done | green circled check, bold title | green check | green `Done` badge | `✓` | green check |
| working | `⣾` spinner | `⣾` spinner | `⣾` spinner | none | `⣾` spinner |
| idle | 7px dim ring | none | none | `·` | `○` |

- The spinner cycles `⣾⣽⣻⢿⡿⣟⣯⣷` in Maple Mono NF CN, 16px, weight 700, in the working color, 90ms a frame.
- A space's agent counts take the color of the most urgent status among those agents.
- Herdr turns done into idle once the agent is looked at, so the check and bold title go away by themselves.

**Agents list.**

- Grouped by space is the default sort. Within a space: blocked, done, working, idle; within each of those, the latest status change first. Spaces keep their order.
- The sort button opens a 200×140 popup; Priority drops the grouping and shows only titles.
- Clicking a row goes to that agent.
- Agents on other machines that are blocked or done stay in the list under "Other machines", each with its machine's name. Clicking one opens that machine's tabs.
- Pinned agents from any machine stay in the pinned block. In the grouped view a pinned row adds the space name after the title, dimmed.

**Machines.**

- With only this computer known, there is no tab strip: the Agents list has its plain title and both lists show everything.
- Clicking a tab shows that machine's spaces and agents in both lists and goes to the space used last on that machine (its first one if none), so the terminals follow.
- When the active space moves to another machine, the tab follows.
- `spaces-fold.machine-prev` / `spaces-fold.machine-next` (Cmd+Shift+Left/Right) do the same for the machine before/after.
- `+` makes a space on the open machine.
- A tab's tooltip gives the machine's state and its space count.

**Spaces.**

- Closing a machine's bottom space goes to the space above it on the same machine.
- `tabs-spin.close-pane` (Cmd+W) and `tabs-spin.close-space` (Cmd+Ctrl+W) switch to the next place before closing, so nothing flashes. Other ways of closing switch back just after.
- Scrollbars show only while a list scrolls.
- With the sidebar folded to the rail, spaces are tiles with the status mark from the table, machines are icons, and Settings sits above ».

**Picker.** `mod.open picker-title` (Cmd+Shift+P, Cmd+Shift+W, or the header's search button) opens a 640px popup at the top. It lists tabs under their space. An unnamed tab is labeled by its lead agent's title, and typing filters on that title too. Each row shows the status icon, the status in words and the kind of agent.

## Built from

- **`layouts/muster.json`**: a copy of Herdr's `main` layout. Root row `root` holds `sidebar` (column, 268px, min 44, max 480) and `work` (column). `sidebar` holds `brand` (46px, `workspace-chrome-title`) and `sidebar-lists` with `spaces` (`spaces-fold`, weight 1, min 90) and `agents` (`agents-title`, weight 1, min 90). `work` holds `tabs` (42px, `tabs-spin`), `work-body` (the active tab's panes with `pane-spin` as a 30px header, beside the hidden `panel` stack of the shipped `files` and `changes` mods) and `status` (28px, the shipped `workspace-status`). The shipped `sidebar-footer` block is dropped.
- **Six mods**, each a `mod.clone` of a shipped mod from Herdr 0.1.18. Every changed line is marked with a comment naming the mod.
  - `agents-title` (from `agents`): titles, sorting, the pinned block, "Other machines", and the machine tabs. Calls `agents`, `terminals`, `spaces`, `panes`, `focused`, `shared`, `setShared`, `setAgentOrder`, `openOverlay`, `run`.
  - `spaces-fold` (from `spaces`): one machine's spaces at a time, agent counts, the branch line, the machine commands. Calls `spaces`, `agents`, `machines`, `watchFolder`, `nextCommand`, `exec`, `hc`.
  - `picker-title` (from `picker`): title labels and matching. Calls `hc`.
  - `workspace-chrome-title` (from `workspace-chrome`): the header. Its `mod.json` adds an "Add machine" entry to the command palette (`mod.open {name: "machine-add"}`).
  - `tabs-spin` (from `tabs`) and `pane-spin` (from `pane`): the shared status icons and spinner, and the two close commands.
- **Shared state** between the two lists: `spaces-fold` writes the machines and the open one to `shared("machines.tabs")`; `agents-title` draws the tabs from it and asks for a machine through `shared("machines.open")`. The sort is `shared("agents.sort")`.
- **Programs it runs:** `spaces-fold` runs `git rev-parse`, `git symbolic-ref` and `git rev-list --left-right --count HEAD...@{upstream}` in each space's folder, on that space's machine, for the branch line. `spaces-fold` and `picker-title` run `hc machine ls --json`. Nothing reaches the network or reads files outside the mod folders.
- **Art:** icons come from the shipped `mods/workspace-chrome/*.svg` (`monitor.svg`, `server.svg` and the sort icons), so that mod must be present.
- **Also in the repo:** `themes/ghostty.json`, `settings.example.json` (theme, fonts, weight 300, ligatures) and `keys.example.json` (the keys named above, among others). `install.sh` copies everything into the app home, merges the keys and settings and switches to `muster`.

## Watch out

- The mods are copies as of Herdr 0.1.18 and don't pick up later changes to the shipped mods. If a newer Herdr breaks them, clone the shipped mods again and re-apply the marked edits.
- The machine tabs need both `spaces-fold` and `agents-title`: one publishes the machines, the other draws them. With only one of the two in a layout, there are no tabs.
- The spinner uses the native `.frames(SPIN, 90)`, not a redraw timer. A timer-driven spinner would redraw the whole list every frame.
- The spinner and counts name Maple Mono NF CN. Without that font the braille characters come from a fallback font and sit a little off-center.
- The layout sets `"theme": "ghostty"`, which overrides a theme picked earlier in Herdr's theme picker.
- `keys.example.json` holds one person's full bindings, for macOS. Merge only the keys you want, and ask before replacing one already in use: the mod-specific ones are `mod.open:picker-title`, `spaces-fold.machine-prev`, `spaces-fold.machine-next`, `tabs-spin.close-pane` and `tabs-spin.close-space`.
- Cmd+W must be bound to `tabs-spin.close-pane`, not `pane.close`, for the no-flash close.
- "Other machines" lists only blocked and done agents. Working and idle agents on other machines show only as counts on their tab.

## Done when

- `herdr-app check` passes for each of the six mods, and `herdr-app status` shows `"layout": "muster"` with no errors.
- A space with two Claude Code agents and one Codex agent shows two icons with the counts 2 and 1 after its name.
- A space on a branch two commits ahead of its upstream shows the branch and `↑2` on a second line.
- With a blocked, a done and a working agent in one space, the tab strip shows `!`, a green check and a turning braille spinner, and the Agents list orders them blocked, done, working.
- After a second machine is added, the strip of tabs appears between the two lists; clicking the remote tab turns both frames purple and lists only that machine's spaces and agents.
- An unnamed tab running an agent is found in the picker by typing a word from the agent's title.
