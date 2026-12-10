# ecs-term

k9s-style read-only terminal monitor for AWS ECS. Built in Go with the charmbracelet TUI stack.

## Build & Run

Go is installed at `$HOME/go` (not system-wide). Always prefix go commands:

```bash
export PATH="$HOME/go/bin:$PATH"
go build ./...
go vet ./...
go build -o ecs-term .
```

Run (requires `~/.ecs-term.yaml` or `./ecs-term.yaml`):
```bash
aws sso login --profile <profile>   # must be done first
./ecs-term
./ecs-term --config /path/to/config.yaml
```

## Architecture

The Elm Architecture (bubbletea). One root `AppModel` owns a stack-based navigator.

```
main.go                         entry point — loads config, builds clients, starts tea.Program
internal/config/config.go       YAML config: Config{}, Context{}, Load(), FindConfigFile()
internal/domain/                pure display structs (no AWS types)
  service.go, task.go, container.go, log.go   ECSService, ECSTask, ContainerDetail, LogEvent, etc.
  describe.go                   richer detail structs: ECSServiceDetail, ECSTaskDetail, Deployment,
                                 ServiceEvent, NetworkConfig, ContainerRuntime, Attachment, Tag, ...
internal/aws/                   AWS SDK wrappers returning domain types — never leak AWS SDK types out
  client.go                     ClientSet — NewClientSet(ctx) loads SSO profile via aws-sdk-go-v2/config
  identity.go                   FetchAccountID() via STS
  ecs.go                        ListServices(), ListTasks() (with ListTasksOpts for cluster-wide vs
                                 service-scoped), DescribeTaskDefinition(), DescribeServiceFull(),
                                 DescribeTaskFull(), GetTaskDefinitionRaw() (JSON+YAML), GetTaskLogConfig()
  logs.go                       GetRecentLogs(), GetLogStreams(), BuildLogStreamName()
  exec.go                       BuildExecCommand() — builds the `aws ecs execute-command` exec.Cmd
internal/model/
  navigator.go                  View interface + Navigator (stack Push/Pop/Current/SetSizeAll)
  messages.go                   all custom tea.Msg types (centralized to avoid import cycles)
  keys.go                       GlobalKeyMap with both vim and arrow key bindings
  app.go                        AppModel — WindowSizeMsg, navigation msgs, error overlay, help overlay, status bar
internal/ui/
  styles.go                     all lipgloss.Style values and the color palette
  statusbar.go                  StatusBar — Header()/Footer(), StatusColor()/StatusColorSafeText() for status text
  error_overlay.go              dismissable centered error overlay
  help_overlay.go               dismissable centered "?" shortcut popup, driven by the current view's KeyHints()
internal/views/                 one file per view, all methods on pointer receivers
  util.go                       shared helpers: tickEvery, sortOption/sortKeyMatch/renderSortBanner,
                                 withHeaderRules (draws rules above/below a table header)
  filterbox.go                  FilterBox — shared "/"-to-search text input + highlightMatches(), used by
                                 nearly every view for both hide-non-matching (tables) and highlight-only (text) search
  context_selector.go           pick a context/cluster from config; / filter; sorted by name
  services.go                   ECS services table; health status; sortable (Shift+N/S/D/R/P/L); / filter
  tasks.go                      tasks within one service; sortable (Shift+I/A/S/C); / filter
  cluster_tasks.go              all tasks in a cluster, independent of any one service — same actions as tasks.go
  logs.go                       CloudWatch logs viewport — follow-tail, 1-8/0 lookback windows, search, wrap toggle
  container_detail.go           task definition containers — env vars, secrets, ports, health check
  container_picker.go           small centered menu to pick a container when a task has more than one
                                 (used before shell/logs actions)
  service_describe.go           service detail: deployments, events, load balancers, network, tags
  task_describe.go              task detail: network config, attachments, container runtime state, tags
  service_events.go             a service's event history; wrap toggle; / filter
  deployments.go                a service's deployment history; / filter
  task_def_raw.go                raw task definition as YAML (y) or JSON (J); / search
  shell.go                      helpers that wire up shell-into-container and logs-for-task navigation,
                                 including the exec.Cmd suspend/resume dance via tea.ExecProcess
```

## Critical Design Rules

**Pointer receivers everywhere on views.** The `model.View` interface includes `SetSize` which mutates the struct. Only `*T` satisfies the interface. All view types must have pointer receivers on ALL methods (Init, Update, View, ViewID, KeyHints, SetSize, IsCapturingInput). Breaking this causes silent state loss — the navigator stack type assertion `updated.(View)` fails and the view never updates.

**AWS types never leave `internal/aws/`.** Functions in `internal/aws/` accept AWS SDK inputs and return `internal/domain` types. Views import `domain`, never `aws-sdk-go-v2` types directly.

**All AWS I/O in `tea.Cmd` closures.** Never call AWS APIs in `Update()`. Return a `func() tea.Msg` that does the blocking call and wraps the result in a message type from `internal/model/messages.go`.

**Centralize messages.** All custom `tea.Msg` types live in `internal/model/messages.go`. This prevents import cycles between `views` and `model`.

**Auto-refresh pattern.** Each view manages its own tick in `Init()` via `tickEvery()`. On `RefreshTickMsg`, re-arm the ticker AND fire a new fetch in `tea.Batch`. When `NavigatePopMsg` fires, `AppModel` calls `navigator.Current().Init()` to restart the dead ticker.

**WindowSizeMsg propagation.** `AppModel` calls `navigator.SetSizeAll(w, contentH)` where `contentH = height - 2` (header + footer rows). This updates all views in the stack so returning to a parent after resize works correctly.

**Status text in table cells must use `ui.StatusColorSafeText`, never `ui.StatusColor`.** `bubbles/table`'s cell truncation isn't ANSI-aware and previously corrupted the screen by truncating mid-escape-sequence; `StatusColorSafeText` uses a fixed-length basic-ANSI code with a foreground-only reset (`\x1b[39m`) instead of lipgloss's full reset, so it doesn't get miscounted and doesn't kill a selected row's background highlight partway through the row. See the doc comment on `StatusColorSafeText` in `internal/ui/statusbar.go` before touching status rendering.

**Filtering: reuse `FilterBox`, not a bespoke text input.** `views.FilterBox` (`filterbox.go`) gives every view `/`-to-filter with the k9s two-stage Esc (first Esc clears the filter, second falls through to normal Back). In `Update()`, call `filter.HandleKey(msg)` first and only fall through to the view's own key switch if it returns `handled=false`. Table views hide non-matching rows; text/describe views instead highlight matches in place via `highlightMatches()`.

**Sorting: reuse the `sortOption`/`sortKeyMatch`/`renderSortBanner` helpers in `views/util.go`**, not bespoke sort state. Sortable views (`services.go`, `tasks.go`) declare a package-level `[]sortOption{ {key, label}, ... }`, store `sortKey string` / `sortAsc bool` on the struct, and check `sortKeyMatch` in `Update()`'s key switch: same key again flips direction, a different key resets to ascending. `ServicesView` defaults to `sortKey: "N"` (name); keep new sortable views defaulting to a sensible column rather than leaving `sortKey` as its zero value (which is a silent no-op / API order).

**Help overlay requires `IsCapturingInput() bool` on every view.** `AppModel` intercepts `?` globally to toggle `ui.HelpOverlay`, rendering the current view's `KeyHints()` — but only when `!navigator.Current().IsCapturingInput()`, so `?` still types normally into an active `FilterBox`. Implement it as `return m.filter.Active()` on any view with a `FilterBox` field, or `return false` on views without one (e.g. `container_picker.go`). Every view's `KeyHints()` should end with `"?:help"`.

## Navigation Flow

```
ContextSelector   (/ filter, sorted by name)
  → Enter → ServicesView   (also emits ContextSelectedMsg → updates status bar + fetches account ID)

ServicesView      (/ filter, Shift+N/S/D/R/P/L sort)
  → Enter → TasksView            (tasks for this service)
  → d     → ServiceDescribeView  (deployments, events, LBs, network, tags)
  → e     → ServiceEventsView
  → v     → DeploymentsView
  → t     → ClusterTasksView     (all tasks in the cluster)

TasksView / ClusterTasksView   (/ filter, Shift+I/A/S/C sort)
  → Enter / l → LogsView              (prompts ContainerPickerView first if >1 container)
  → d         → TaskDescribeView
  → c         → ContainerDetailView   (env vars, secrets, ports, health check)
  → s         → shell into a container (prompts ContainerPickerView first if >1 container)
  → y / J     → TaskDefRawView        (YAML / JSON)

LogsView
  → f       → toggle follow-tail
  → w       → toggle line wrap
  → 1-8, 0  → jump to a lookback window (1m…24h, 0 = all)
  → /       → search + highlight (client-side, over the cached buffer)

Any → Esc → NavigatePopMsg (first Esc clears an active filter; depth 1 = quit)
Any → r   → manual refresh
Any → ?   → toggle help overlay for the current view (suppressed while a filter is being typed)
Any → q   → quit
```

## Config File Format

```yaml
current_context: prod          # optional — auto-selects if only one context

contexts:
  - name: prod
    cluster: my-prod-cluster   # short name or ARN
    region: us-east-1
    aws_profile: prod-sso      # must match a profile in ~/.aws/config
    refresh_interval: 30       # seconds, default 30
```

Config search order: `./ecs-term.yaml`, then `~/.ecs-term.yaml`.

## Key Dependencies

| Import path | Purpose |
|---|---|
| `github.com/charmbracelet/bubbletea` | TUI event loop |
| `github.com/charmbracelet/lipgloss` | Styling and layout |
| `github.com/charmbracelet/bubbles` | list, table, viewport, spinner, textinput components |
| `github.com/aws/aws-sdk-go-v2/config` | `LoadDefaultConfig` + `WithSharedConfigProfile` |
| `github.com/aws/aws-sdk-go-v2/service/ecs` | ECS API |
| `github.com/aws/aws-sdk-go-v2/service/cloudwatchlogs` | CloudWatch Logs |
| `github.com/aws/aws-sdk-go-v2/service/sts` | GetCallerIdentity |
| `gopkg.in/yaml.v3` | Config parsing + raw task-definition YAML rendering |

## Adding a New View

1. Create `internal/views/newview.go` — struct with pointer receivers on all methods, including `IsCapturingInput() bool` (return `m.filter.Active()` if it embeds a `FilterBox`, else `false`)
2. Add a `ViewNewThing ViewID = iota` constant to `internal/model/navigator.go`
3. Add any new message types to `internal/model/messages.go`
4. Emit `NavigatePushMsg{View: &newView}` from the parent view's `Update`
5. If the view shows tabular status text, color it with `ui.StatusColorSafeText`, not `ui.StatusColor`
6. If the view needs `/`-filtering, embed `views.FilterBox` and follow the `filter.HandleKey` pattern used in existing views rather than rolling a new text input
7. End `KeyHints()` with `"?:help"` so the help overlay footer stays consistent
8. Handle the new message type in `AppModel.Update` if it carries an error or needs status bar update
