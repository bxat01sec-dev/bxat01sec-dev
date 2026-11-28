<div align="center">

<a href="https://github.com/bxat01sec-dev/bxat01sec-dev">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bxat01sec-dev/bxat01sec-dev/main/dark.svg">
    <img alt="bxat01sec-dev: backup node, written in Rust" src="https://raw.githubusercontent.com/bxat01sec-dev/bxat01sec-dev/main/light.svg">
  </picture>
</a>

</div>

> ### This is the backup account of [Bxat01](https://github.com/Bxat01).
> Same owner. If the main account ever has a problem, this is where everything continues.
> Some projects live here and nowhere else.

---

### `Cargo.toml`

```toml
[package]
name        = "bxat01sec-dev"
description = "the backup node. same owner, linked to Bxat01"
edition     = "2021"
publish     = false

[dependencies]
bxat01 = { git = "https://github.com/Bxat01" }   # the main account
```

---

### `mod workspace`

```rust
pub mod workspace {
    pub mod projects {}  // projects that exist only on this account
    pub mod mirror {}    // copies of work from the main account
    // README.md         // you are here
}
```

---

### `enum Account`

```rust
enum Account {
    Main,      // Bxat01          → side projects & tools
    Backup,    // bxat01sec-dev   → exclusive projects + fallback
}

fn which(looking_for: &str, main_reachable: bool) -> Account {
    match (looking_for, main_reachable) {
        ("side projects and tools", true) => Account::Main,
        ("projects not found elsewhere", _) => Account::Backup, // you're in the right place
        (_, false) => Account::Backup,                          // main unreachable? this is the fallback
        _ => Account::Main,
    }
}
```

---

### `cargo test`

```rust
#[test] fn same_owner()          { assert_eq!(bxat01sec_dev.owner, bxat01.owner); }
#[test] fn linked()              { assert!(bxat01sec_dev.is_linked_to(&bxat01)); }
#[test] fn is_backup()           { assert!(bxat01sec_dev.is_backup()); }
#[test] fn has_own_projects()    { assert!(!bxat01sec_dev.projects().is_empty()); }
#[test] fn fallback_if_main_down() { assert!(resolve(MainDown) == bxat01sec_dev); }
```

```console
running 5 tests
test same_owner ............ ok
test linked ................ ok
test is_backup ............. ok
test has_own_projects ...... ok
test fallback_if_main_down . ok

test result: ok. 5 passed; 0 failed; 0 ignored
```

---

### `const CONTACT`

```rust
const MAIN_ACCOUNT: &str = "https://github.com/Bxat01";
const WEBSITE:      &str = "https://ryderxa.onrender.com";
const YOUTUBE:      &str = "@Ryder-XA";
```

<div align="center">

```rust
std::process::exit(0); // session closed
```

</div>
