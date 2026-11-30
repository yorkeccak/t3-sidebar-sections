# Install instructions for agents

You are running inside T3 Code and have its `t3-code` tools (`t3_theme_read`, `t3_theme_set`). The whole mod is the CSS in `sidebar.css`, between the `t3-sidebar-sections:start` and `t3-sidebar-sections:end` comments.

Files:
- https://raw.githubusercontent.com/yorkeccak/t3-sidebar-sections/main/theme.json (stock T3 Code colours plus the CSS)
- https://raw.githubusercontent.com/yorkeccak/t3-sidebar-sections/main/sidebar.css (the CSS only)

Steps:

1. Call `t3_theme_read` and look at `current`.
2. If `current` is empty, `t3-code` or `sidebar-sections`: download `theme.json` and call `t3_theme_set` with `themeId: "sidebar-sections"` and `theme` set to that JSON object. Go to step 5.
3. If `current` is another built-in (`t3-chat`, `grove`, `ocean`, `ember`, `iris`): tell the user that installing switches them to the stock T3 Code colours, and do step 2 only if they agree.
4. If `current` is a published custom theme: call `t3_theme_read` with `themeId` set to it and take that theme. Download `sidebar.css`. In the theme's `css`, replace any existing `t3-sidebar-sections:start` … `t3-sidebar-sections:end` block with the new one, or append it if there isn't one. Leave everything else in the theme unchanged. Call `t3_theme_set` with the same `themeId` and the updated theme.
5. Tell the user it's installed. Clicking **Idle** expands or collapses it, and **Settings → Working section** must be on. To undo, call `t3_theme_set` with `themeId: "t3-code"`.
