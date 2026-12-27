# CODEBASE.md: seedr-relay Semantic Digest

> **Notice**: AI-optimized semantic index. Do not write narrative prose. Keep token density high.

## 1. System Topology & Data Flow
```text
Entrypoint ──> CLI/Parser ──> Domain Logic ──> Infra/IO
```

## 2. Global Constraints & Architecture Patterns
- **Primary Language**: Rust 2021 edition
- **Architectural Paradigm**: Role-based (domain/, infra/, api/cli/, tui/)
- **Hard Constraints**: <400 lines/file, <60 lines/fn, zero production unwrap(), 0 warnings.
- **Target Distribution**: Linux x86_64 standalone binary

## 3. Module & Interface Skeleton

### `src/cleaner.rs` (Role: general, Lines: 225)
- **Responsibility**: Core general logic in src/cleaner.rs
- **Imports**: use anyhow :: { Context , Result } , use chrono :: Local , use regex :: Regex , use std :: fmt :: Write as _ , use std :: fs , use std :: path :: { Path , PathBuf } 
- **Types & Enums**:
  ```rust
  pub struct RenameRecord
  pub struct SanitizationResult
  ```
- **Public Functions & Signatures**:
  ```rust
  fn clean_title (raw : & str) -> String
  fn clean_filename (filename : & str) -> String
  fn sanitize_folder (folder_path : & Path , original_folder_name : & str , magnet : & str ,) -> Result < SanitizationResult >
  ```

### `src/commands.rs` (Role: general, Lines: 368)
- **Responsibility**: Core general logic in src/commands.rs
- **Imports**: use crate :: config :: { load_config , save_config } , use crate :: daemon , use crate :: db :: { QueueDb , QueueItem , QueueStatus } , use crate :: fmt :: { format_duration_between , format_duration_to_now , format_human_time , visible_len } , use crate :: worker , use anyhow :: { Context , Result } , use colored :: Colorize , use std :: path :: { Path , PathBuf } 
- **Public Functions & Signatures**:
  ```rust
  fn validate_magnet (input : & str) -> Result < () >
  fn handle_add (magnets : & [String] , output : Option < & Path >) -> Result < () >
  async fn handle_run (watch : bool , daemon : bool , output : Option < PathBuf >) -> Result < () >
  async fn handle_attach () -> Result < () >
  async fn handle_stop () -> Result < () >
  fn handle_retry (id : Option < i64 >) -> Result < () >
  fn handle_next (id : i64) -> Result < () >
  fn handle_list (limit : usize) -> Result < () >
  fn handle_remove (id : i64) -> Result < () >
  fn handle_clean () -> Result < () >
  fn handle_config (save_path : Option < PathBuf > , notify : Option < bool > , show : bool) -> Result < () >
  ```

### `src/config.rs` (Role: general, Lines: 101)
- **Responsibility**: Core general logic in src/config.rs
- **Imports**: use anyhow :: { Context , Result } , use serde :: { Deserialize , Serialize } , use std :: fs , use std :: path :: PathBuf 
- **Types & Enums**:
  ```rust
  pub struct Config
  ```
- **Public Functions & Signatures**:
  ```rust
  fn config_dir () -> PathBuf
  fn config_path () -> PathBuf
  fn default_save_path () -> PathBuf
  fn load_config () -> Result < Config >
  fn save_config (config : & Config) -> Result < () >
  ```

### `src/daemon.rs` (Role: general, Lines: 374)
- **Responsibility**: Core general logic in src/daemon.rs
- **Imports**: use crate :: db :: data_dir , use anyhow :: { Context , Result } , use colored :: Colorize , use serde :: { Deserialize , Serialize } , use std :: fs :: { self , File , OpenOptions } , use std :: io :: { BufRead , BufReader , Seek , SeekFrom , Write } , use std :: path :: PathBuf , use std :: process :: { Command , Stdio } , use std :: time :: Duration , use tokio :: time :: sleep 
- **Types & Enums**:
  ```rust
  pub struct ActiveProgress
  ```
- **Public Functions & Signatures**:
  ```rust
  fn active_path () -> PathBuf
  fn save_active_progress (progress : & ActiveProgress)
  fn load_active_progress () -> Option < ActiveProgress >
  fn clear_active_progress ()
  fn pid_path () -> PathBuf
  fn log_path () -> PathBuf
  fn spawn_daemon (output : Option < & std :: path :: Path >) -> Result < () >
  async fn attach_daemon () -> Result < () >
  async fn stop_daemon () -> Result < () >
  ```

### `src/db.rs` (Role: general, Lines: 370)
- **Responsibility**: Core general logic in src/db.rs
- **Imports**: use anyhow :: { Context , Result } , use chrono :: Utc , use rusqlite :: { params , Connection } , use std :: fmt , use std :: fs , use std :: path :: { Path , PathBuf } 
- **Types & Enums**:
  ```rust
  pub enum QueueStatus
  pub struct QueueItem
  pub struct QueueDb
  ```
- **Public Functions & Signatures**:
  ```rust
  fn as_str (self) -> & 'static str
  fn parse (s : & str) -> Self
  fn open () -> Result < Self >
  fn enqueue (& self , magnet : & str , output_dir : Option < & Path >) -> Result < QueueItem >
  fn next_pending (& self) -> Result < Option < QueueItem > >
  fn update_status (& self , id : i64 , status : QueueStatus , error : Option < & str >) -> Result < () >
  fn update_name (& self , id : i64 , name : & str) -> Result < () >
  fn list_items (& self , limit : usize) -> Result < Vec < QueueItem > >
  fn mark_started (& self , id : i64) -> Result < () >
  fn promote_next (& self , id : i64) -> Result < bool >
  fn reset_in_progress (& self) -> Result < usize >
  fn retry (& self , id : Option < i64 >) -> Result < usize >
  fn remove_item (& self , id : i64) -> Result < bool >
  fn clean_completed (& self) -> Result < usize >
  fn data_dir () -> PathBuf
  ```

### `src/fmt.rs` (Role: general, Lines: 116)
- **Responsibility**: Core general logic in src/fmt.rs
- **Imports**: use chrono :: { DateTime , Utc } 
- **Public Functions & Signatures**:
  ```rust
  fn format_human_time (iso_str : & str) -> String
  fn format_duration_between (start_iso : & str , end_iso : & str) -> String
  fn format_duration_to_now (start_iso : & str) -> String
  fn visible_len (s : & str) -> usize
  ```

### `src/main.rs` (Role: general, Lines: 180)
- **Responsibility**: Core general logic in src/main.rs
- **Imports**: use anyhow :: Result , use clap :: { Parser , Subcommand } , use std :: path :: PathBuf 

### `src/notify.rs` (Role: general, Lines: 33)
- **Responsibility**: Core general logic in src/notify.rs
- **Imports**: use anyhow :: { bail , Context , Result } , use tokio :: process :: Command 
- **Public Functions & Signatures**:
  ```rust
  async fn done (title : & str , body : & str)
  async fn alert (title : & str , body : & str)
  ```

### `src/self_update/json.rs` (Role: general, Lines: 108)
- **Responsibility**: Core general logic in src/self_update/json.rs

### `src/self_update/tests.rs` (Role: general, Lines: 82)
- **Responsibility**: Core general logic in src/self_update/tests.rs
- **Imports**: use super :: * 

### `src/self_update.rs` (Role: general, Lines: 370)
- **Responsibility**: Core general logic in src/self_update.rs
- **Imports**: use std :: env , use std :: fs , use std :: io :: { self , IsTerminal , Write } , use std :: path :: { Path , PathBuf } , use std :: process :: Command , use std :: sync :: mpsc :: { self , Receiver } , use std :: thread , use std :: time :: { SystemTime , UNIX_EPOCH } , use json :: { extract_assets , extract_json_bool , extract_json_string , extract_json_u64 } 
- **Types & Enums**:
  ```rust
  pub struct UpdateState
  pub struct ReleaseInfo
  ```
- **Public Functions & Signatures**:
  ```rust
  fn current_version () -> & 'static str
  fn parse_semver (raw : & str) -> Option < (u64 , u64 , u64) >
  fn is_newer_version (current : & str , candidate : & str) -> bool
  fn update_state_path () -> PathBuf
  fn load_update_state (path : & Path) -> UpdateState
  fn save_update_state (path : & Path , state : & UpdateState) -> Result < () , String >
  fn should_check_for_update (state : & UpdateState , now : u64) -> bool
  fn parse_release_json (raw : & str , os : & str , arch : & str) -> Result < ReleaseInfo , String >
  fn fetch_latest_release () -> Result < ReleaseInfo , String >
  fn check_update_if_due () -> Option < ReleaseInfo >
  fn spawn_background_check () -> Option < Receiver < ReleaseInfo > >
  fn report_if_ready (rx : Option < Receiver < ReleaseInfo > >)
  fn install_release_to (release : & ReleaseInfo , target_exe : & Path) -> Result < () , String >
  fn run_update_cli (auto_yes : bool) -> Result < () , String >
  ```

### `src/worker.rs` (Role: general, Lines: 333)
- **Responsibility**: Core general logic in src/worker.rs
- **Imports**: use crate :: cleaner , use crate :: config :: Config , use crate :: db :: { QueueDb , QueueItem , QueueStatus } , use crate :: notify , use anyhow :: { Context , Result } , use colored :: Colorize , use seedr_dl :: seedr :: { CachingQuery , SeedrClient , SeedrFolder } , use std :: fs , use std :: path :: { Path , PathBuf } , use std :: time :: Duration , use tokio :: time :: sleep 
- **Public Functions & Signatures**:
  ```rust
  async fn process_queue (config : & Config , db : & QueueDb , watch : bool) -> Result < () >
  ```

## 4. Execution Lifecycle Trace
1. **Startup**: Entrypoint parses CLI flags & dispatches command.
2. **Execution**: Core domain logic processes inputs and evaluates rules.
3. **Persistence / I/O**: Domain logic calls infra for disk/terminal I/O.
4. **Exit**: Graceful termination with standard exit codes.

## 5. Build, Test & Lint Gates (Not Runtime Verification)
```bash
cargo build --release --target x86_64-unknown-linux-gnu
cargo test --all-targets
cargo clippy --all-targets -- -D warnings && cargo fmt --check
# Gates only; verify changed behavior by running the app/binary/UI.
```
