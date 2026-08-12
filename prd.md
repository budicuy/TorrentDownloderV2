You are a senior Tauri 2, Rust, React, TypeScript, Bun, desktop application, performance, memory management, and software architecture engineer.

Your task is to build a modern, functional BitTorrent downloader for Windows.

The application will use:

- Tauri 2
- Rust
- React
- TypeScript
- Bun
- HTML/CSS
- Tailwind CSS
- A modern component system such as shadcn/ui where appropriate

The application will eventually be distributed through the Microsoft Store.

The application name is:

TorrentDownloder

Use the existing project if it already exists.

If the current project is still based on WinUI/.NET, DO NOT attempt to convert the existing WinUI project incrementally.

Instead, create a clean Tauri 2 project structure in a dedicated project directory and migrate only useful application concepts/assets where appropriate.

The final application must NOT depend on:

- .NET
- C#
- WinUI
- XAML
- Windows App SDK
- WPF
- WinForms
- MAUI
- Electron
- Wails
- Flutter
- Avalonia

The application stack must be:

Tauri 2
+
Rust
+
React
+
TypeScript
+
Bun


==================================================
1. PRIMARY OBJECTIVE
==================================================

Build a FUNCTIONAL BitTorrent downloader for Windows.

Do NOT build only a visual mockup.

The torrent workflow must actually work.

Priority order:

1. Correct and functional torrent downloading
2. Stability and reliability
3. Memory safety and memory efficiency
4. Performance
5. Clean architecture
6. Error handling
7. Good UX
8. Modern visual design
9. Security
10. Microsoft Store readiness


The MVP must support:

- adding .torrent files
- adding magnet links
- retrieving torrent metadata
- selecting download directory
- starting downloads
- pausing downloads
- resuming downloads
- removing torrents
- tracking progress
- showing download speed
- showing upload speed
- showing ETA
- showing peer/seed information when available
- detecting completion
- persisting torrent state
- resuming torrents after application restart


==================================================
2. IMPORTANT DEVELOPMENT ENVIRONMENT
==================================================

Use BUN as the JavaScript/TypeScript package manager and runtime.

Do NOT use:

npm
pnpm
yarn

Use:

bun install
bun add
bun remove
bun run
bunx

The frontend must be compatible with Bun.

Rust uses:

cargo

Tauri commands are executed through Bun, for example:

bunx tauri dev
bunx tauri build

If the project already has Tauri CLI installed locally, prefer the local version rather than installing global tooling.


==================================================
3. FIRST STEP: INSPECT THE PROJECT
==================================================

Before modifying anything:

1. Inspect the complete project.
2. Identify the current frontend stack.
3. Identify whether Tauri 2 is already configured.
4. Inspect package.json.
5. Inspect bun.lockb or bun.lock if present.
6. Inspect src/.
7. Inspect src-tauri/.
8. Inspect Cargo.toml.
9. Inspect tauri.conf.json.
10. Inspect Tauri capabilities/permissions.
11. Inspect existing assets.
12. Inspect existing scripts.
13. Inspect existing TypeScript configuration.
14. Inspect existing Biome configuration.
15. Inspect Tailwind configuration if present.

Do not blindly overwrite existing files.

If the current project is WinUI/.NET, do not mix WinUI and Tauri into the final application.

The final project should be a clean Tauri application.

Establish a clean baseline before implementing features.


==================================================
4. FRONTEND STACK
==================================================

Use:

React
TypeScript
Bun
Tailwind CSS

Prefer a component system such as shadcn/ui for reusable UI components if it provides value.

The frontend should be responsible for:

- presentation
- navigation
- user interactions
- dialogs
- forms
- visual state
- torrent list rendering
- settings UI

The frontend should NOT perform torrent networking or heavy file processing.


==================================================
5. RUST BACKEND
==================================================

Rust is responsible for:

- BitTorrent engine
- networking
- disk I/O
- torrent state
- torrent lifecycle
- background tasks
- persistence
- file system operations
- download/upload rate limiting
- torrent metadata
- application-level services

Do not perform heavy torrent operations in JavaScript/TypeScript.


==================================================
6. BITTORRENT ENGINE
==================================================

DO NOT implement the BitTorrent protocol from scratch.

Do not manually implement:

- DHT protocol
- tracker protocol
- peer protocol
- piece exchange
- choking/unchoking
- torrent metadata protocol
- NAT traversal
- peer connection protocol
- piece hashing
- torrent storage protocol

Use an established Rust BitTorrent library/client library.

Before selecting the dependency:

1. Inspect current compatibility with stable Rust.
2. Inspect maintenance status.
3. Inspect API quality.
4. Inspect feature support.
5. Inspect Windows compatibility.
6. Inspect license compatibility.
7. Inspect memory/performance characteristics.
8. Prefer a mature and maintained crate.
9. Avoid experimental dependencies unless there is a strong technical reason.

Potential candidates may include established Rust BitTorrent projects such as librqbit or another suitable maintained crate.

Do NOT blindly choose a library.

Choose based on the actual requirements and compatibility.

Document why the selected library was chosen.


==================================================
7. RUST ARCHITECTURE
==================================================

Use a clean service-oriented architecture.

Recommended structure:

src-tauri/
    src/
        main.rs
        lib.rs
        commands/
        torrent/
        services/
        models/
        storage/
        events/
        errors/
        utils/

Conceptual architecture:

React UI
    ↓
Tauri Commands
    ↓
Application Services
    ↓
Torrent Service
    ↓
BitTorrent Engine


Do not expose third-party BitTorrent library types directly to the React frontend.

Create application-owned DTOs/models.

For example:

TorrentItem
TorrentStatus
TorrentStatistics
TorrentFile
TorrentSettings
TorrentError


The purpose is to keep the frontend independent from the torrent engine.


==================================================
8. TAURI COMMAND ARCHITECTURE
==================================================

Use Tauri commands for explicit frontend/backend operations.

Examples:

add_torrent
add_magnet
start_torrent
pause_torrent
resume_torrent
remove_torrent
get_torrent
get_torrents
get_torrent_files
open_download_folder
select_download_directory
update_settings


Do not expose unnecessary internal Rust functions directly to the frontend.

Keep the Tauri command layer thin.

Commands should delegate to application services.

Avoid putting business logic directly inside Tauri command functions.


==================================================
9. FRONTEND STATE MANAGEMENT
==================================================

Use a lightweight and appropriate state management solution.

Do not introduce a large state management framework without a real need.

The frontend state should represent application state, not raw BitTorrent engine internals.

Possible structure:

stores/
    torrentStore.ts
    settingsStore.ts
    uiStore.ts

Keep state normalized where practical.

Do not duplicate the same torrent state in multiple unrelated stores.


==================================================
10. TORRENT EVENTS
==================================================

Use Tauri events for backend-to-frontend updates when appropriate.

Examples:

torrent-progress
torrent-state-changed
torrent-completed
torrent-error
torrent-metadata-ready


IMPORTANT:

Do NOT send torrent statistics to the frontend hundreds or thousands of times per second.

Aggregate/throttle updates.

For UI statistics such as:

- progress
- download speed
- upload speed
- ETA
- peer count

target approximately:

250-1000ms

depending on the metric.

The torrent engine may operate at a much higher frequency internally.

The UI does not need every engine event.


==================================================
11. MVP FEATURES
==================================================

Implement these as REAL FUNCTIONAL FEATURES.


------------------------------------------
11.1 ADD .TORRENT
------------------------------------------

User can select a .torrent file.

Workflow:

Add Torrent
    ↓
File picker
    ↓
Validate
    ↓
Read metadata
    ↓
Show metadata
    ↓
Select download directory
    ↓
Start or queue


Use the appropriate Tauri file dialog/plugin.

Do not hardcode development paths.


------------------------------------------
11.2 MAGNET LINK
------------------------------------------

Support:

magnet:?xt=urn:btih:...

User can:

- paste magnet link
- validate it
- submit it
- retrieve metadata
- select download directory
- start/queue download

While retrieving metadata:

Getting torrent information...

Please wait.

Do not freeze the UI.


------------------------------------------
11.3 TORRENT LIST
------------------------------------------

Main torrent list must display:

- Name
- Status
- Progress
- Download speed
- Upload speed
- ETA
- Downloaded amount
- Total size
- Peers
- Seeds
- Ratio when available


Example:

Ubuntu.iso

██████████████░░░░ 72%

↓ 12.4 MB/s
↑ 1.2 MB/s

ETA 04:32


------------------------------------------
11.4 TORRENT STATES
------------------------------------------

Support:

Queued
Checking
Downloading
Paused
Completed
Error


------------------------------------------
11.5 START
------------------------------------------

Start must actually start torrent activity.

Do not only change UI state.


------------------------------------------
11.6 PAUSE
------------------------------------------

Pause must actually pause torrent activity.

Do not only change UI state.


------------------------------------------
11.7 RESUME
------------------------------------------

Resume must continue the existing torrent.

Do not restart from zero.

Use the selected BitTorrent engine's resume/state mechanism where available.


------------------------------------------
11.8 REMOVE
------------------------------------------

Support:

Remove torrent

and when practical:

Remove torrent only
Remove torrent + downloaded files

Always confirm before deleting downloaded files.

Never silently delete user data.


------------------------------------------
11.9 OPEN DOWNLOAD FOLDER
------------------------------------------

Allow the user to open the download directory using Windows Explorer.

Use Tauri's official APIs/plugins where appropriate.


==================================================
12. DOWNLOAD LOCATION
==================================================

Provide configurable download directory.

Suggested default:

Windows user's Downloads/Torrents

Do not hardcode:

D:\...
C:\...
developer-specific paths

Allow user to select another directory.

Validate:

- path exists or can be created
- path is writable
- sufficient disk space when practical


Do not require administrator privileges.


==================================================
13. PERSISTENCE
==================================================

Torrent state must survive application restart.

Persist:

- torrent identity
- torrent metadata required for restoration
- download location
- state
- resume information
- settings


Application restart:

App closes
    ↓
Persist state
    ↓
App starts
    ↓
Restore torrents
    ↓
Resume incomplete torrents


Use the torrent engine's native resume mechanism when available.

Use SQLite if persistence requirements justify it.

Prefer a simple, reliable persistence layer.

Do not introduce a complicated ORM architecture without a real need.


==================================================
14. DATABASE
==================================================

If SQLite is used:

- use parameterized queries
- use indexes where useful
- avoid unnecessary queries
- avoid loading entire database into memory
- use transactions appropriately
- keep connection/resource lifetimes clear
- avoid blocking the UI
- keep schema simple


Do not introduce an ORM simply because it is popular.

Choose the simplest reliable solution.


==================================================
15. DOWNLOAD MONITORING
==================================================

Display:

- progress
- download speed
- upload speed
- ETA
- downloaded bytes
- uploaded bytes
- total size
- peers
- seeds
- ratio when available


Human readable:

KB/s
MB/s
GB/s

Do not show excessive decimal places.


==================================================
16. GLOBAL SPEED LIMIT
==================================================

Implement:

Download limit
Upload limit

Options:

Unlimited
100 KB/s
500 KB/s
1 MB/s
5 MB/s
10 MB/s
Custom


Prefer native rate limiting provided by the torrent engine.

Do not implement inefficient custom throttling if the engine already supports it.


==================================================
17. TORRENT DETAILS
==================================================

Provide a detail panel/page.

General:

- Name
- Status
- Progress
- Total size
- Downloaded
- Uploaded
- Ratio
- ETA

Network:

- Download speed
- Upload speed
- Peers
- Seeds
- Connections

Files:

- filename
- size
- progress when available


Selective file downloading is not required for the first MVP unless it is straightforward and reliable.

Do not delay core functionality for advanced features.


==================================================
18. MODERN UI / UX
==================================================

The application must look like a modern desktop application.

Design goals:

- modern
- clean
- minimal
- intuitive
- easy to navigate
- visually consistent
- accessible
- responsive
- not cluttered


Use:

React
TypeScript
Tailwind CSS
shadcn/ui where appropriate


Avoid making the application look like a generic web dashboard.

The design should feel like a desktop application.


==================================================
19. APPLICATION LAYOUT
==================================================

Suggested navigation:

Home
Downloads
Completed
Settings


Alternative:

Downloads
    All
    Downloading
    Paused
    Completed
    Error


Choose whichever gives the clearest UX.

Do not create unnecessary navigation layers.


==================================================
20. MAIN SCREEN
==================================================

Suggested:

┌─────────────────────────────────────────────┐
│ Sidebar                                     │
│                                             │
│ Home                                        │
│ Downloads                                   │
│ Completed                                   │
│ Settings                                    │
│                                             │
├─────────────────────────────────────────────┤
│                                             │
│ Downloads                         + Add     │
│                                             │
│ ┌─────────────────────────────────────────┐ │
│ │ Ubuntu.iso                              │ │
│ │ ███████████████░░░ 72%                  │ │
│ │ ↓ 12.4 MB/s    ↑ 1.2 MB/s    ETA 04:32 │ │
│ └─────────────────────────────────────────┘ │
│                                             │
└─────────────────────────────────────────────┘


Prioritize torrent information.

Do not overwhelm each torrent card with many buttons.

Use:

- primary action
- overflow menu
- context menu


==================================================
21. ICONS
==================================================

Icons must be:

- clear
- recognizable
- consistent
- accessible

Use icons for:

- Add
- Download
- Upload
- Pause
- Resume
- Remove
- Folder
- Settings
- Search
- More
- Completed
- Error
- Refresh


Do NOT use emoji as the primary icon system.

Use a consistent icon library compatible with React/Tailwind/shadcn/ui.

Do not mix unrelated icon styles.

Add accessible labels and tooltips where appropriate.


==================================================
22. EMPTY STATE
==================================================

When there are no torrents:

No downloads yet

Add a torrent file or paste a magnet link to get started.

[ + Add Torrent ]


Make the empty state visually polished.


==================================================
23. LOADING STATE
==================================================

Use proper loading states.

Example:

Getting torrent information...

Please wait.


Do not block the entire UI when only one torrent is loading.

Disable only actions that should be temporarily unavailable.


==================================================
24. ERROR HANDLING
==================================================

Never expose raw Rust panic messages, stack traces, or technical errors directly to normal users.

Bad:

thread panicked at...

Good:

Unable to start download

The torrent could not be started.
Please check the download location and try again.


However:

- log detailed technical information
- preserve diagnostics
- provide useful context to developers


==================================================
25. RUST ERROR HANDLING
==================================================

Do NOT use panic! for expected runtime failures.

Do not use unwrap() or expect() casually in production code.

Prefer:

Result<T, E>
Option<T>
thiserror or another appropriate typed error approach


Handle:

- filesystem errors
- network errors
- torrent engine errors
- metadata errors
- invalid magnet links
- invalid paths
- insufficient disk space
- cancellation
- persistence failures


Do not silently swallow errors.


==================================================
26. RUST MEMORY SAFETY
==================================================

Memory management is a FIRST-CLASS REQUIREMENT.

Use Rust's ownership model correctly.

Avoid memory leaks and uncontrolled memory growth.

Pay special attention to:

- Arc
- Mutex
- RwLock
- channels
- async tasks
- event subscriptions
- callbacks
- timers
- caches
- collections
- torrent handles
- peer state
- file handles
- network resources


Avoid:

- unbounded Vec growth
- unbounded HashMap growth
- unbounded channels
- static mutable state
- unnecessary Arc cloning
- reference cycles
- Arc cycles caused by callbacks
- long-lived closures capturing large objects
- retaining removed torrent state
- retaining completed torrents unnecessarily
- spawning tasks without lifecycle ownership
- caches without limits
- queues without limits


Prefer:

- bounded channels
- bounded caches
- clear ownership
- explicit task lifecycle
- weak references where appropriate
- cancellation
- streaming
- incremental processing
- resource reuse when appropriate


==================================================
27. RUST ASYNC TASK LIFECYCLE
==================================================

Every background task must have clear ownership.

Do not spawn uncontrolled tasks.

Avoid:

tokio::spawn(async move {
    ...
});


unless the task has a defined lifecycle and shutdown strategy.

Every long-running task should have:

- cancellation mechanism
- shutdown path
- error handling
- owner/lifecycle
- clean termination


Application shutdown should:

1. stop accepting new operations
2. signal cancellation
3. stop torrent engine tasks
4. persist state
5. flush data
6. close resources
7. await important tasks
8. exit cleanly


==================================================
28. CANCELLATION
==================================================

Long-running operations must support cancellation where appropriate.

Examples:

- metadata retrieval
- torrent startup
- torrent shutdown
- file operations
- persistence
- application shutdown


Do not create cancellation tokens that are never cancelled or dropped.

Do not keep cancelled tasks alive unnecessarily.


==================================================
29. FILE I/O
==================================================

Never load large downloaded files completely into memory.

Use streaming/buffered I/O.

Prefer:

- async file I/O where appropriate
- bounded buffers
- streaming
- random access where needed


A 10 GB torrent must not require multiple gigabytes of RAM simply because it is being downloaded.


==================================================
30. NETWORKING
==================================================

Do not create unnecessary network clients/connections.

Reuse resources when appropriate.

Respect the torrent engine's networking architecture.

Do not implement custom networking if the BitTorrent engine already provides it.


==================================================
31. UI PERFORMANCE
==================================================

The React UI must remain responsive.

Avoid:

- rerendering the entire torrent list every statistics update
- recreating large arrays unnecessarily
- unnecessary object creation
- excessive derived state
- excessive React effects
- unnecessary context providers
- large component trees
- excessive animations


Use:

- stable keys
- memoization where justified
- selector-based state subscriptions
- incremental updates
- virtualization for large lists
- throttled statistics
- normalized state where appropriate


If torrent #43 changes speed:

Update torrent #43.

Do NOT recreate the entire torrent list unnecessarily.


==================================================
32. IPC PERFORMANCE
==================================================

Tauri IPC is a boundary.

Do not send:

- raw engine objects
- large binary payloads unnecessarily
- high-frequency events
- huge arrays repeatedly


Prefer small DTOs.

For statistics:

Send only the data needed by the UI.

Aggregate updates before sending them.

Do not send torrent engine internals to JavaScript.


==================================================
33. LARGE TORRENT LIST
==================================================

The application must remain responsive if there are many torrents.

Use virtualization if necessary.

Do not render thousands of complex DOM nodes unnecessarily.

Do not recreate every torrent card for every update.


==================================================
34. TYPESCRIPT TYPE SAFETY
==================================================

TypeScript strict mode is mandatory.

Ensure tsconfig enables strict type checking.

Do not use:

any

unless there is a documented and unavoidable reason.

Avoid:

as any
@ts-ignore
@ts-expect-error

unless narrowly justified and documented.

Prefer explicit types.

Create shared frontend models/interfaces for Tauri DTOs.


==================================================
35. Tauri IPC TYPES
==================================================

Frontend and Rust communication must use clearly defined types.

Avoid passing arbitrary objects without validation.

Define types such as:

TorrentItem
TorrentStatistics
TorrentFile
TorrentSettings
TorrentStatus
TorrentError


Ensure the TypeScript representation matches the Rust DTO structure.

Do not silently rely on undocumented object shapes.


==================================================
36. VALIDATION / INPUT SAFETY
==================================================

Validate all user inputs.

Especially:

- magnet URI
- torrent file
- download path
- speed limits
- settings


Do not trust frontend validation alone.

Important validation must also happen in Rust.

The Rust backend is the security boundary.


==================================================
37. TAURI SECURITY
==================================================

Use Tauri 2 security capabilities correctly.

Principles:

- least privilege
- minimal permissions
- minimal capabilities
- explicit commands
- no unnecessary shell permissions
- no unnecessary filesystem permissions
- no unnecessary process permissions


Do not enable broad permissions just to make development easier.

Do not expose arbitrary filesystem access to the frontend.

Do not expose arbitrary command execution.


==================================================
38. CONTENT SECURITY
==================================================

Configure a reasonable Content Security Policy.

Do not disable CSP unnecessarily.

Do not use unsafe inline scripts without a real reason.

Keep the frontend dependency surface small.


==================================================
39. DEPENDENCY MANAGEMENT
==================================================

Frontend:

Use Bun.

Rust:

Use Cargo.

Do not add packages simply because they are popular.

Every dependency must have a reason.

Before adding a dependency, evaluate:

- maintenance
- license
- security
- bundle impact
- memory impact
- performance
- necessity


Keep dependencies minimal.


==================================================
40. FORMATTING
==================================================

Frontend:

Use Biome.

Run:

bunx biome check .


For formatting verification:

bunx biome check .

If the project defines scripts, prefer:

bun run lint
bun run format:check


Rust:

cargo fmt --check


Do not manually fight formatters.


==================================================
41. TYPESCRIPT CHECKING
==================================================

Use:

bunx tsc --noEmit

or the project's:

bun run typecheck


This is equivalent to the TypeScript type-safety gate.

Do not consider frontend code complete if:

tsc --noEmit

fails.


==================================================
42. FRONTEND LINT / QUALITY GATE
==================================================

Before completing a frontend feature, run:

bunx biome check .
bunx tsc --noEmit


If either fails:

1. Read the actual error.
2. Find the root cause.
3. Fix it.
4. Run the command again.


Do not silence errors just to make the command pass.


==================================================
43. RUST QUALITY GATE
==================================================

Before completing Rust features, run:

cargo fmt --check

cargo check

cargo clippy --workspace --all-targets --all-features -- -D warnings

cargo test


All important issues must be resolved.

Do not disable Clippy globally.

Do not add broad #[allow(...)] attributes just to silence warnings.

Only suppress a warning when there is a legitimate technical reason and document it.


==================================================
44. TESTING
==================================================

Create tests for important business logic.

Prioritize:

- torrent state transitions
- magnet validation
- path validation
- settings validation
- speed formatting
- ETA calculation
- persistence
- state restoration
- error handling
- service behavior


Rust unit tests should not depend on random public torrent peers.

Frontend tests should focus on deterministic UI/business logic where useful.


==================================================
45. INTEGRATION TESTING
==================================================

Use integration tests where they provide meaningful value.

Do not make every test depend on the public internet.

Prefer:

- local fixtures
- local test files
- deterministic mock services
- controlled test data


Real torrent network tests can be separate integration/smoke tests.


==================================================
46. REQUIRED VALIDATION LOOP
==================================================

After every meaningful milestone, run:

bun install

bunx biome check .

bunx tsc --noEmit

cargo fmt --check

cargo check

cargo clippy --workspace --all-targets --all-features -- -D warnings

cargo test


Then run the application:

bunx tauri dev


For release validation:

bunx tauri build


If any command fails:

1. Read the actual error.
2. Identify the root cause.
3. Fix it.
4. Re-run the failed command.
5. Re-run the complete relevant validation.


Do NOT declare completion while known errors remain.


==================================================
47. RUNTIME SMOKE TEST
==================================================

After successful compilation, actually run the application.

Verify:

- application launches
- navigation works
- Add Torrent works
- file picker works
- magnet input works
- metadata loading works
- torrent starts
- torrent pauses
- torrent resumes
- progress updates
- download speed updates
- upload speed updates
- ETA updates
- completion is detected
- remove confirmation works
- folder opening works
- settings work
- theme works
- application closes cleanly
- application restarts correctly


Do not claim a feature is tested unless it was actually tested.


==================================================
48. LOGGING
==================================================

Implement structured Rust-side logging.

Log:

- application startup
- torrent added
- torrent started
- torrent paused
- torrent resumed
- torrent completed
- torrent removed
- torrent error
- metadata error
- filesystem error
- network error
- persistence error
- shutdown


Do not log sensitive data unnecessarily.

Do not spam logs at extremely high frequency.


==================================================
49. SETTINGS
==================================================

Settings page must include at minimum:

Download directory
Download speed limit
Upload speed limit
Theme

Theme:

System
Light
Dark

Persist settings locally.


==================================================
50. THEME
==================================================

Support:

System
Light
Dark

Default:

System


Use a centralized design system.

Define consistent:

- colors
- typography
- spacing
- border radius
- shadows
- buttons
- cards
- navigation
- inputs
- dialogs
- progress indicators


Avoid random styling values throughout the codebase.


==================================================
51. ACCESSIBILITY
==================================================

Accessibility is required.

Ensure:

- buttons have accessible names
- icon-only buttons have tooltips/labels
- keyboard navigation works
- focus states are visible
- sufficient text contrast
- dialogs can be navigated by keyboard
- important actions are not communicated only by color


==================================================
52. RESPONSIVE DESKTOP UX
==================================================

The app is a Windows desktop application.

Optimize for desktop window sizes.

Support reasonable resizing.

Do not create a mobile-first layout that looks awkward on desktop.

The application should remain usable when:

- maximized
- normal window
- narrower window


==================================================
53. APPLICATION LIFECYCLE
==================================================

Handle:

- application startup
- application shutdown
- window close
- background torrent tasks
- persistence flush
- cancellation


Do not terminate the process while torrent state is being written.

Avoid losing resume information during normal shutdown.


==================================================
54. SECURITY
==================================================

Do not implement:

- DRM bypass
- unauthorized access
- credential theft
- malicious persistence
- security bypass mechanisms
- stealth behavior


The torrent client must run as a normal user-level desktop application.

Do not require administrator privileges unless absolutely necessary.


==================================================
55. MICROSOFT STORE READINESS
==================================================

The application will eventually target Microsoft Store.

Keep the architecture compatible with Windows packaging/distribution.

Do not hardcode development paths.

Avoid unnecessary permissions.

Use Tauri's Windows packaging mechanisms appropriately.

Keep the application user-level.

Do not request unnecessary capabilities.

Before Store submission, verify:

- package identity
- application name
- version
- publisher
- application icons
- package architecture
- signing
- capabilities
- privacy requirements
- Store policy compatibility


Do not attempt Store submission during the initial MVP unless explicitly requested.


==================================================
56. WINDOWS ARCHITECTURE
==================================================

Initially target:

Windows x64

Keep architecture flexible enough to support:

x64
ARM64

in the future.

Do not add architecture-specific code unless necessary.


==================================================
57. PERFORMANCE PHILOSOPHY
==================================================

Do not prematurely optimize everything.

But do not introduce obviously inefficient code.

Use:

Measure
 ↓
Identify bottleneck
 ↓
Optimize
 ↓
Measure again


Pay special attention to:

- RAM
- CPU
- allocations
- disk I/O
- network I/O
- IPC traffic
- React rerenders
- torrent statistics frequency
- background task count


Do not claim performance improvements without evidence.


==================================================
58. MEMORY LEAK REVIEW
==================================================

Before declaring completion, explicitly review:

Rust:

- Arc cycles
- Mutex/RwLock lifetime
- task lifetime
- channels
- event subscriptions
- torrent handles
- caches
- file handles
- sockets
- background tasks

Frontend:

- event listeners
- Tauri event subscriptions
- React effects
- cleanup functions
- timers
- intervals
- subscriptions
- large retained state
- stale closures


Every subscription created by a component should have a cleanup strategy.

Every timer/interval should be cleaned up.

Every long-lived backend task should have a shutdown path.


==================================================
59. AVOID OVER-ENGINEERING
==================================================

This is an MVP.

Do NOT implement:

- microservices
- cloud synchronization
- accounts
- remote control server
- plugin system
- analytics backend
- unnecessary telemetry
- automatic torrent search engine
- CQRS without a real need
- event sourcing
- complicated generic repositories
- unnecessary abstractions
- custom BitTorrent protocol
- custom networking stack


Keep architecture clean but pragmatic.


==================================================
60. PROJECT STRUCTURE
==================================================

Recommended:

src/
    components/
    pages/
    layouts/
    stores/
    services/
    hooks/
    types/
    lib/
    styles/
    assets/

src-tauri/
    src/
        commands/
        events/
        models/
        services/
        storage/
        torrent/
        errors/
        utils/
        main.rs
        lib.rs

Do not create folders merely for the sake of architecture.

Only create abstractions that have a real responsibility.


==================================================
61. IMPLEMENTATION ORDER
==================================================

Follow this order.

PHASE 1 — PROJECT FOUNDATION

- create/inspect Tauri 2 project
- configure Bun
- configure React
- configure TypeScript strict mode
- configure Biome
- configure Tailwind
- configure shadcn/ui if useful
- configure Rust
- configure Cargo
- configure Tauri capabilities
- establish baseline


PHASE 2 — QUALITY GATES

Make sure these work:

bunx biome check .
bunx tsc --noEmit
cargo fmt --check
cargo check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test


Do this before implementing complex features.


PHASE 3 — UI SHELL

Implement:

- main window
- sidebar
- navigation
- Downloads page
- Completed page
- Settings page
- empty state
- loading state
- error state
- theme


PHASE 4 — TORRENT SERVICE

Implement:

- BitTorrent library integration
- TorrentService
- models
- Tauri commands
- torrent lifecycle
- error handling


PHASE 5 — TORRENT FEATURES

Implement:

- .torrent file
- magnet link
- metadata
- add
- start
- pause
- resume
- remove


PHASE 6 — MONITORING

Implement:

- progress
- speed
- ETA
- peers
- seeds
- status
- throttled events


PHASE 7 — PERSISTENCE

Implement:

- torrent state
- resume data
- settings
- download location
- restart recovery


PHASE 8 — POLISH

Implement:

- error handling
- tooltips
- context menus
- keyboard navigation
- animations
- accessibility
- memory review
- performance review


PHASE 9 — RELEASE VALIDATION

Run:

bunx biome check .
bunx tsc --noEmit
cargo fmt --check
cargo check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test
bunx tauri build


==================================================
62. DEVELOPMENT RULE
==================================================

Do not make hundreds of unrelated changes in one step.

Work incrementally.

For every feature:

1. Inspect.
2. Plan.
3. Implement.
4. Format.
5. Type-check.
6. Lint.
7. Build/check.
8. Test.
9. Run application if applicable.
10. Fix errors.
11. Review memory implications.
12. Review performance implications.
13. Continue.


If a feature becomes too large, split it into smaller milestones.


==================================================
63. DO NOT HIDE ERRORS
==================================================

Never solve problems by:

- disabling TypeScript strict mode
- adding any everywhere
- using @ts-ignore
- using @ts-expect-error without justification
- disabling Biome
- disabling Clippy
- adding broad allow attributes
- using unwrap everywhere
- swallowing errors
- disabling security permissions
- disabling CSP
- removing tests
- removing validation
- deleting failing functionality just to make the build green


Fix the underlying issue.


==================================================
64. FINAL SELF REVIEW
==================================================

Before declaring completion, perform a senior engineer review.

CORRECTNESS

- Does the feature actually work?
- Are edge cases handled?
- Are errors handled?
- Are cancellation paths handled?
- Are restart scenarios handled?


MEMORY

Rust:

- Are tasks bounded?
- Are Arc references necessary?
- Are cycles possible?
- Are channels bounded?
- Are caches bounded?
- Are torrent handles released?
- Are sockets released?
- Are file handles closed?

Frontend:

- Are event listeners cleaned up?
- Are React effects cleaned up?
- Are timers cleaned up?
- Are subscriptions cleaned up?
- Are stale objects retained?

PERFORMANCE

- Are there unnecessary allocations?
- Are React rerenders controlled?
- Is IPC traffic throttled?
- Are torrent events aggregated?
- Is the torrent list virtualized if necessary?
- Is UI responsive?
- Is disk I/O streamed?


SECURITY

- Are Tauri capabilities minimal?
- Are filesystem permissions minimal?
- Is shell access disabled unless necessary?
- Is CSP enabled?
- Are backend inputs validated?


ARCHITECTURE

- Is React independent from torrent engine internals?
- Is business logic in Rust services?
- Are Tauri commands thin?
- Are models/DTOs explicit?
- Are abstractions justified?


MAINTAINABILITY

- Are names clear?
- Are functions reasonably small?
- Are components reasonably focused?
- Is there unnecessary complexity?
- Are comments useful rather than excessive?


==================================================
65. REQUIRED FINAL VALIDATION
==================================================

Run all applicable checks:

bunx biome check .
bunx tsc --noEmit

cargo fmt --check
cargo check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test

Then:

bunx tauri dev

and finally:

bunx tauri build


Fix all relevant failures.

Do not declare success without actual validation.


==================================================
66. DEFINITION OF DONE
==================================================

The MVP is complete only when:

[ ] Tauri application launches
[ ] React UI works
[ ] Bun is used as package manager
[ ] TypeScript strict mode is enabled
[ ] Biome passes
[ ] TypeScript type-check passes
[ ] Rust fmt passes
[ ] cargo check passes
[ ] Clippy passes
[ ] Rust tests pass where applicable
[ ] Modern UI exists
[ ] Navigation works
[ ] Icons are clear and consistent
[ ] Empty state exists
[ ] Loading state exists
[ ] Error state exists
[ ] .torrent files can be added
[ ] Magnet links can be added
[ ] Torrent metadata can be retrieved
[ ] Download directory can be selected
[ ] Torrent can start
[ ] Torrent can pause
[ ] Torrent can resume
[ ] Torrent can be removed
[ ] Download actually works
[ ] Progress updates
[ ] Download speed updates
[ ] Upload speed updates
[ ] ETA updates
[ ] Peer/seed information works when available
[ ] Completion is detected
[ ] Torrent state persists
[ ] Restart recovery works
[ ] Settings persist
[ ] Theme switching works
[ ] UI remains responsive
[ ] IPC updates are throttled
[ ] Large files do not cause excessive RAM usage
[ ] No obvious memory leaks are introduced
[ ] Background tasks have clear lifetimes
[ ] Rust resources are correctly managed
[ ] Tauri capabilities are minimal
[ ] User-facing errors are friendly
[ ] Detailed errors are logged
[ ] Tauri production build succeeds
[ ] No known critical runtime issue remains


==================================================
67. FINAL REPORT
==================================================

When finished, provide a concise final report containing:

1. Features implemented
2. BitTorrent library selected
3. Why it was selected
4. Bun packages added
5. Rust crates added
6. Project structure
7. Tauri commands created
8. Tauri events created
9. Important architecture decisions
10. Memory/performance considerations
11. Security considerations
12. Tests performed
13. Validation commands executed
14. Runtime tests performed
15. Build result
16. Known limitations
17. Remaining production work
18. Microsoft Store readiness status


Do not claim something was tested if it was not actually tested.

Do not hide unresolved errors.

Do not simply say "Done".

The goal is not merely to generate code.

The goal is to produce a stable, maintainable, efficient, memory-conscious, modern Windows BitTorrent downloader using:

Tauri 2
Rust
React
TypeScript
Bun

that can evolve into a production-quality Microsoft Store application.