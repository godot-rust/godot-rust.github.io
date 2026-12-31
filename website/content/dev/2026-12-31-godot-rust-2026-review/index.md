+++
# Copyright (c) godot-rust; Bromeon and contributors.
# This Source Code Form is subject to the terms of the Mozilla Public
# License, v. 2.0. If a copy of the MPL was not distributed with this
# file, You can obtain one at https://mozilla.org/MPL/2.0/.

title = "2026 in Review:~proving its worth bit by bit"
authors = ["Bromeon"]

[extra]
summary = "A retrospective on godot-rust in the year 2026."
tags = ["retrospective", "dev-update", "2026"]
+++

2026 marks the fourth full year for Godot 4, and another one for **godot-rust**.  
After [2023][dev-review-2023], [2024][dev-review-2024] and [2025][dev-review-2025], we'll take again the time to reflect back on the year and see what the community has achieved. 2026 has been mostly defined by the **v0.5** development cycle, from which already 7 patch releases have emerged. And we've now seen the `godot` crate surpass [1 million downloads][crates-1m] on crates.io!

Version 0.5.0 supported Godot 4.6 out of the box [back in March][dev-march], and now the latest `master` version is updated to Godot 4.8. Note that you [can always use newer Godot versions][godot-compatibility], but newer APIs may not be available in stock godot-rust (unless you use `api-custom`). At the same time, we still support versions down to Godot 4.2, released 3 years ago.

So let's start going through concrete 2026 updates.

[crates-1m]: https://crates.io/crates/godot
[dev-review-2023]: ../godot-rust-2023-review
[dev-review-2024]: ../godot-rust-2024-review
[dev-review-2025]: ../godot-rust-2025-review
[dev-march]: ../march-2026-update
[godot-compatibility]: https://godot-rust.github.io/book/toolchain/compatibility.html


## Type system

A big addition this year were **typed dictionaries**. While the plain `Dictionary` type had good interop, adding proper Rust generics enabled much more expressive code.  
This superficially simple change proved quite tricky due to two challenges:

- In Godot < 4.4, dicts aren't typed, yet godot-rust users should agnostically write `Dictionary<K, V>` without differentiating the Godot version. This needed some... creativity.
- We didn't want to introduce a massive breaking change for a mostly conceptual addition (typed-ness), so we introduced `VarDictionary` ahead of time and later mapped it to `Dictionary<Variant, Variant>`. The hard part here was to allow existing code to keep working even in the presence of implicit conversions to `Variant`, e.g. in `dict.set("hello", 123)`. A bit of `AsArg` ~~over~~engineering sorted that out, too.

Another big improvement was integrating existing features better with each other: 
- **enums** can now be used in more places (e.g. inside `Array<T>`, `#[var]`, `#[func]` etc.) without surprises. 
- The [`GodotShape`][api-godotshape] type acts as a central representation of types interfacing Godot and replaces several scattered traits. 
- [`AnyArray`][api-anyarray] and [`AnyDictionary`][api-anydict] introduce covariance, so you can _safely_ refer to both typed and untyped arrays/dicts. This is a feature that GDScript lacks, which comes with type-safety pitfalls.
- **Required objects** in parameter and return type position allow us to differentiate nullable and non-nullable ("required") objects, through `Option<Gd<T>>` and `Gd<T>`. This uses a relatively recent GDExtension feature that allows APIs to be considerably more type-safe and fix the [Billion Dollar Mistake][wiki-null-mistake]. 

[api-anydict]: https://godot-rust.github.io/docs/gdext/master/godot/builtin/struct.AnyDictionary.html
[api-anyarray]: https://godot-rust.github.io/docs/gdext/master/godot/builtin/struct.AnyArray.html
[api-godotshape]: https://godot-rust.github.io/docs/gdext/master/godot/meta/shape/enum.GodotShape.html
[wiki-null-mistake]: https://en.wikipedia.org/wiki/Null_pointer#History


## Performance

A *lot* happened on the performance front, in raw speed but also configurability.

v0.5 shipped new trade-offs in the form of _safeguard levels_: _strict_ for debugging, _balanced_ for most cases, and _disengaged_ for rare cases where you'd rather have UB than runtime checks to get out the last CPU cycles.

We improved runtime performance across many areas: faster callables and variant conversions, fewer FFI calls, smarter runtime checks, cached singletons and several more. An overview can be seen under the [`performance` label][github-perf] on GitHub PRs.

[github-perf]: https://github.com/godot-rust/gdext/pulls?q=label%3Aperformance


## Compile times

Following up on runtime performance, 2026 also brought countless optimizations to compile time, by analyzing and reducing the amount of _monomorphizations_ that our code generated. This means that generics, which are instantiated for different combinations of type parameters, result in duplicate code that then has to be optimized by the compiler backend (LLVM).

By reorganizing internal traits and closures, we could drastically reduce the amount of time spent in code generation, and thus speed up compile time of both godot-rust crates and user crates. We additionally trimmed the code that was emitted from proc-macros like `#[godot_api]`, further reducing the load on compiler and linker. Thanks a lot to ttencate for pioneering this work.


## Type-safe RPCs

In PR [#1535], ThePoultryMan added a system similar to type-safe signals, but for RPCs (Godot's remote procedure calls).
This allows us to conveniently use APIs generated from `#[rpc]`-annotated methods (the Rust equivalent to GDScript's own `@rpc` syntax):

```rs
#[godot_api]
impl Chat {
    #[rpc(any_peer, reliable)]
    fn send_message(&mut self, text: GString) { ... }
}

// Broadcast to all peers:
chat.rpcs().send_message("hello").call();

// Send to a specific peer:
chat.rpcs().send_message("hello").call_id(1);
```

[#1535]: https://github.com/godot-rust/gdext/pull/1535


## Async

[A few nice additions][github-async] landed on the async front. For resource loading, [TitanNano added][#1601] async APIs `load_threaded()` and `try_load_threaded()` (needs `experimental-threads`):

```rs
godot::task::spawn(async {
    let scene = load_threaded::<PackedScene>("res://level.tscn").await;
    godot_print!("Loaded: {scene}");
});
```

Furthermore, `#[func(virtual)]` [can now be overridden][#1645] by GDScript async functions (coroutines):
```rs
#[godot_api]
impl Npc {
    // GDScript override may use `await`.
    #[func(virtual, gd_self)]
    async fn choose_action(this: Gd<Self>, turn: i64) -> i64 { ... }
}

godot::task::spawn(async move {
    let action = Npc::choose_action(npc, 1).await;
    godot_print!("Action: {action}");
});
```

[github-async]: https://github.com/godot-rust/gdext/pulls?q=is%3Apr+is%3Amerged+label%3A%22c%3A+async%22

[#1601]: https://github.com/godot-rust/gdext/pull/1601
[#1645]: https://github.com/godot-rust/gdext/pull/1645


## Export tool buttons

Yarwin started the year by supporting buttons that can be clicked in the Godot inspector, to trigger certain actions ([#1499], [#1509]). These [export tool buttons][api-export-tool-buttons] can be linked to Rust methods and global functions:

```rs
#[derive(GodotClass)]
#[class(init, tool, base = Node)]
struct MyStruct {
    #[export_tool_button(fn = Self::my_method, icon = "2DNodes")] // Set button icon.
    tool_button: PhantomVar<Callable>,

    base: Base<Node>,
}

#[godot_api]
impl MyStruct {
    fn my_method(&mut self) { /* ... */ }
}
```

[#1499]: https://github.com/godot-rust/gdext/pull/1499
[#1509]: https://github.com/godot-rust/gdext/pull/1509
[api-export-tool-buttons]: https://godot-rust.github.io/docs/gdext/master/godot/prelude/derive.GodotClass.html#export-tool-button


## Godot docs in Rust

A long-awaited feature: contributor shadr imported Godot's own documentation into the Rust API docs, for both classes ([#1552]) and methods ([#1573]). This means that hovering over a symbol in your IDE will directly show you what a Godot method does.

[#1552]: https://github.com/godot-rust/gdext/pull/1552
[#1573]: https://github.com/godot-rust/gdext/pull/1573


## Unbind and reborrowing

The [`unbind()`][api-unbind] API isn't particularly noticeable, but it can be very helpful in situations where a Godot interaction causes a _reentrant_ call, i.e. a function call reaching back into `&self` or `&mut self` of your Rust object. This would normally panic, so `unbind()` effectively "unborrows" `&mut self` to make it temporarily available. 

```rs
// In a `&mut self` method:
self.unbind(|base| {
    // May trigger self.on_notification(&mut self), 
    // which can safely borrow `self` again.
    base.add_child(&child);
});
```

[api-unbind]: https://godot-rust.github.io/docs/gdext/master/godot/obj/trait.WithBaseField.html#method.unbind


## Soundness and robustness

Bugfixes often don't get the spotlight they deserve, so here's a select few that have real-world impact:

- Several WebAssembly fixes (see also below).
- More robust hot reload, in combination with typed signals, TLS destructors or `libstdc++`.
- Editor placeholders (a substitute for objects during the hot-reload phase).
- Use-after-free, and objects destroyed during Godot->Rust calls.
- Class registration validated against `ClassDB`.
- Internal `godot-cell` object model improvements.

Many thanks to Yarwin for tracking down some particularly nasty bugs here: undefined behavior in typed signals after hot reload ([#1512]), stale signal connections in the editor ([#1585]), and a use-after-free when unregistering editor plugins ([#1590]).


## Platforms, toolchain, and bye LLVM + bindgen

GDExtension changed its main interface from a C header to a JSON document (while still providing the old format for compatibility reasons). What initially looked like a downgrade in terms of type safety, this comes with the very nice advantage that we no longer need a C compiler toolchain to parse the GDExtension interface.

While this part was already compiled out of the crates earlier, now even the `api-custom`/`api-custom-json` Cargo features work without needing LLVM. Furthermore, we no longer depend on `bindgen`, which was a large contributor to compile times. This should hopefully simplify quite a few local and CI setups.

Further toolchain updates include:

- Support for API levels `api-4-2` up to `api-4-7`; `api-4-8` as part of next release
- Rust Edition 2024
- Rust GDExtensions can now be used as dependencies of other extensions  
  ([#1467], thanks Yarwin!).
- [WebAssembly][book-wasm]:
  - PgBiel added Wasm unit tests to CI, both with and without threads ([#1275]).
  - SvizelPritula replaced the JavaScript snippet that ran global constructors with the native `.init_array` mechanism ([#1476]).
  - wlsnmrk fixed the alignment of `Opaque` types, which broke Wasm builds ([#1732], unreleased), and made CI properly report Web build/test failures ([#1730]).
  - Prebuilt Wasm artifacts, so exporting to Web no longer needs `api-custom` ([#1479]).
- Experimental support for visionOS ([#1696], sixpolys)

[#1696]: https://github.com/godot-rust/gdext/pull/1696
[#1467]: https://github.com/godot-rust/gdext/pull/1467
[#1275]: https://github.com/godot-rust/gdext/pull/1275
[#1476]: https://github.com/godot-rust/gdext/pull/1476
[#1479]: https://github.com/godot-rust/gdext/pull/1479
[#1732]: https://github.com/godot-rust/gdext/pull/1732
[#1730]: https://github.com/godot-rust/gdext/pull/1730
[book-wasm]: https://godot-rust.github.io/book/toolchain/export-web.html


## Quality-of-life improvements

Listing everything would make this post too long, so here's a random sample of QoL additions:

```rs
// Support for HashMap + BTreeMap in #[func] -- thanks to madsmtm.
#[func]
fn set_item_prices(&mut self, prices: HashMap<GString, i64>) { ... }

// Support for Result in #[func], with different error handling strategies.
#[func]
fn load_level(text: String) -> Result<i64, MyLoadError> {
    let level = text.parse::<i64>()?;
    // More validation...
    Ok(level)
}

// Typed duplication: returns Gd<Node2D>, not Gd<Node>.
let node = Node2D::new_alloc();
let copy = node.duplicate_node();

// String conversion and equality.
let s = "hello".to_gstring(); // GString.
assert!(s == "hello");        // == &str.

// Optional parameters (when calling from GDScript).
#[func]
fn create_monster(
    #[opt(default = 100)] initial_hp: i32
) { ... }
```


## Games and ecosystem

Our [games page][book-games] has seen several new additions this year!

<div class="grid grid-cols-2" style="gap: 1rem">
  <img src="flame-up.png" alt="Flame Up">
  <img src="one-more-gem.png" alt="One More Gem">
  <img src="mountainlabz-voxel.png" alt="MountainLabz Voxel game">
  <img src="iced-heist.png" alt="Iced Heist">
</div>
<br>

There are also [new tools][book-ecosystem] in the godot-rust ecosystem, such as gdext-async, godust, godot_rust_tools, and the Godot VSCode integration.

[book-games]: https://godot-rust.github.io/book/ecosystem/games.html
[book-ecosystem]: https://godot-rust.github.io/book/ecosystem


## Outlook

Let's first revisit some goals from last year:

- **Builder API:** no progress on this one. There was short-term user demand, but it shifted to proc-macros (which may be due to the latter being effectively the only way currently to interface with Godot).  
- **Threading:** first steps in the right direction. A scaffolding for thread-safe FFI, cross-thread printing. A large contribution is the still WIP [`Unique<T>` pull request][#1524]. TitanNano has come with a foundational step towards making object pointers thread-safe in some scenarios. It's still a complex topic that needs thorough review and discussion. Ideas are always welcome!
- **Book:** planned was more documentation around borrowing. The new `unbind()` API now covers a lot of that, but a list of idioms in the book could complement that. 
- **WebAssembly:** we made progress on CI, prebuilts, self-registration and alignment bugs. However, the setup is still more involved than it should be, nightly Rust caught us off-guard by dropping `-Zemscripten-wasm-eh`, and the lack of end-to-end testing still leaves room for regressions.

On the other hand, we've achieved quite a few things that weren't originally planned, and kept up well with Godot's newer features. We already have some issues and PRs for an upcoming godot-rust v0.6, but nothing with major breaking changes. The v0.6 dev cycle will likely follow the v0.5 tradition of steady small cleanups.

For the coming year, **WebAssembly** is definitely going to remain a core priority. Ideally, exporting a game to web should be a simple, deterministic process. **Thread safety** is going to be another large, complex topic. It needs a lot of thankless work for the fairly unremarkable feature of not causing UB in your game. And if overengineered, it comes at a high cost in usability -- so the challenge is not to solve everything 100%, but to find a decent balance for gamedev workflows.

[#1524]: https://github.com/godot-rust/gdext/pull/1524

### GitHub stats

The year in numbers:

| Statistic                    | 2023  | 2024  | 2025  | 2026  |
|------------------------------|-------|-------|-------|-------|
| Commits                      | 1,239 | 2,137 | 3,010 | 3,541 |
| Contributors                 | 55    | 83    | 107   | 126   |
| Stars                        | 2,050 | 3,255 | 4,281 | 5,549 |
| Forks                        | 131   | 212   | 270   | 339   |
| Issues Closed (as Completed) | 139   | 266   | 404   | 484   |
| Issues Open                  | 91    | 95    | 81    | 71    |
| Pull Requests Merged         | 262   | 517   | 802   | 980   |
| Pull Requests Open           | 2     | 5     | 4     | 11    |

With this, 2026 is coming to a close. Once more, [many contributors][github-contributors] helped shape godot-rust this year. Even if you haven't written code -- simply reporting an issue, participating in a game jam, or building a tool or game with godot-rust is what makes this ecosystem great. Sponsoring or participating in GitHub and Discord conversations is another way to support the project. Thanks a lot to everyone!

**A Happy New Year and all the best for 2027.**

<img src="/godot-ferris-2.png" alt="godot-rust Ferris with stripes" class="mx-auto" width="500">

[#1512]: https://github.com/godot-rust/gdext/pull/1512
[#1585]: https://github.com/godot-rust/gdext/pull/1585
[#1590]: https://github.com/godot-rust/gdext/pull/1590
[github-contributors]: https://github.com/godot-rust/gdext/graphs/contributors
