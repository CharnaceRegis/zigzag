# Working on ZigZag

ZigZag is for everyone who embroiders, from beginners to professionals. It
should be easy enough for someone's first design, and powerful enough for any
professional workflow.

This file covers what the code won't tell you: how we decide things, and what
trips people up. For setup, see [Development](docs/development.md). For sending
a change, see [Contributing](CONTRIBUTING.md).

## How we decide

- **Easy to start, no ceiling.** Good defaults should give a beginner a design
  that sews well without touching a setting. A professional should be able to
  control everything behind those defaults. Don't trade one for the other.
- **Add power without adding clutter.** We want a few tools that combine well,
  not a special tool for every job. Before adding a tool, panel or setting, look
  for an existing one you could extend. Simple means easy to find and
  understand, not missing what a professional needs.
- **Make it general.** If one machine, font or design needs something, build
  the setting that any of them could use.
- **Work the way people expect.** Drawing and editing follow Illustrator.
  Sewing follows established embroidery software such as Wilcom and Hatch.
  Illustrator's tools keep their names (Type, Pathfinder), but an embroidery
  word can win when it's what an embroiderer would look for: Import, not Place.
- **Look at how it's done first.** For an Illustrator-style feature, read
  [VectorCraft](https://github.com/storytold/vectorcraft)'s version before
  designing your own. When you port something, add it to
  [vendor/UPSTREAM.md](vendor/UPSTREAM.md) in the same change.
- **AI assists, the person decides.** Everything works without an agent. When
  you add something people can do to a design, let agents do it too.

## The interface

The design is what people came to look at. Keep everything around it quiet.

- Don't put explanatory sentences under controls. Use a clear label, and a
  hover tip if it needs one. A control has one tip at most, and it doesn't
  explain defaults or how to reset.
- Show the main choice first. Detailed settings go in the panel's advanced rows
  or a menu, where a professional can find them and a beginner can ignore them.
  The toolbar is for things people reach for constantly.
- Show secondary controls when they're useful, such as on hover or selection.
  For a slider with a default, use `theme::slider_home` instead of adding a
  reset button.
- Say each thing once. In a list, put what the rows share in one header.
- Keep a value next to the control that changes it.
- Keep things still. Panels shouldn't change height, jump or flicker as the
  selection changes, and nothing should move without a reason.
- Reuse the colors, controls and spacing in `src/studio/theme.rs` and the icons
  in `src/editor/icon.rs`. A new icon needs the same stroke and visual size as
  its neighbors.
- In the menus, Object is for the shape and where it sits, and Stitch is for how
  it's sewn. Menu items have no icons.
- Look at your change in light and dark, in the compact layout, and in a narrow
  panel. Icon rows stay on one line, and long names end in an ellipsis.

## Stitches

What matters is how it sews, not only how it looks on screen.

- **Existing designs keep sewing the same.** A new option starts at whatever
  matches today's stitches. If the point of the change is to alter them, say so.
- **Write rules about shapes, not about one example.** Base a fix on a known
  technique, and check it on shapes you didn't tune it for. If you need a second
  rule to repair the first, rethink the first.
- **Favor clean stitching slightly over fewer trims.** Never save a trim by
  leaving thread in plain sight.
- **Try the shapes that break things:** bars under 2 mm wide, rings and shapes
  with holes, tight curves, lines that cross themselves, large fills, and
  several objects with **Group threads** on.
- **Test the shape, not its bounding box.** Two boxes can touch when the shapes
  don't, and a square that fits a round hoop's box can miss the hoop.
- **For satin lettering,** run `tools/census/try.sh` before and after, then look
  at the letters that changed. The numbers miss things you can see.
- **Don't lose people's work.** A command that replaces, joins or splits objects
  keeps their names, outlines, stops, sewing order and settings, or refuses and
  says why. If a setting can't be read or used, sew the object the ordinary way
  and report it in Issues.
- **Check that it lasts:** after undo, after saving and reopening, inside a group
  with its own settings, and pasted into another design.
- Say what you only previewed and what you sewed on a real machine.

## Speed

- Keep planning, decoding, files and the network off the UI thread.
- Work out lists when their contents change, not every frame. In long lists,
  draw only what's on screen.
- Designs can have thousands of objects and tens of thousands of stitches. Don't
  compare each one with all the others. Look up what's nearby in a grid.
- Time it in a `--release` build on a large design, such as
  `examples/bench-grid.svg`, and give the before and after.
- A dependency adds to everyone's download. Say why it's worth it.

## Rust

Each of these comes from a bug we've had, or one caught in review.

- **Nothing someone opens, pastes or types should crash the app.** Return an
  error instead of using `unwrap()` or an unchecked index on it. Check that
  numbers are finite and a sensible size: a coordinate of `1e20` once took the
  app down. Unwrapping is fine in tests.
- **Save people's files with `zigzag::safe_write::write`.** `std::fs::write`
  empties the old file first, so a crash or a full disk loses both. If a save
  fails, tell the person. Don't drop the error with `let _ =`.
- **The same design always gives the same stitches.** Work out a cached value only
  from what's in its key, so it can't depend on what was planned before. To
  check, plan a design on its own and again after a different one.
- **It runs on Mac, Windows and Linux.** Build paths with `Path::join`, in tests
  too, and use a font from `fonts/` in tests, since installed fonts differ. Say
  which systems you tried.
- **Know who has the keyboard.** In egui, `egui_wants_keyboard_input()` is true
  when any control has focus, even a button. To ask whether someone is typing in
  a field, use `text_edit_focused()`.

## Code and tests

- **Don't run `cargo fmt` on the repository.** It isn't kept in rustfmt's
  layout, so that rewrites files you didn't touch. Match the code around yours.
- Plain `cargo test` skips the editor. Use `cargo test --features gui <name>`
  while you work, and the whole `cargo test --features gui` before you finish.
- Build with `--profile trial` to try something in the app.
- A bug fix comes with a test that fails without it. Test the default settings
  too, not only the values that show off the change.
- Canvas tools live in `src/editor/tools/`, without a window. Read the top of
  `src/editor/mod.rs` before changing one.
- In a big file, put tests in their own `tests.rs`, as
  `src/studio/convert_review/` does. Give a new panel section its own function
  instead of growing a long one.
- Move code in its own pull request, with nothing else changed.

Some things have to change together:

| When you change | Also update |
|---|---|
| Anything people will notice | A line in [CHANGELOG.md](CHANGELOG.md), and [docs/studio.md](docs/studio.md) or the README if they describe it |
| Text in the window | Wrap it in `tr()`, run `ZIGZAG_UPDATE_PO=1 cargo test --features gui --bin zigzag-studio language::`, then translate the new strings in every `po/*.po`. Keep labels short. See [po/README.md](po/README.md). |
| A tool or stitch type | `src/studio/glossary.rs`, then `UPDATE_GLOSSARY=1 cargo test --features gui glossary` |
| An agent tool or an object setting | `src/studio/guide.rs` and [docs/agents.md](docs/agents.md) |
| A setting saved in the SVG | The list at the top of `src/params.rs` |
| A machine | `src/machine/profiles.json`, with hoops as width × height, the source of the numbers, and `tested` only if you sewed on it |
| A dependency | `packaging/licenses/generate.sh` |

## Privacy and sample files

- This repository is public. Keep out keys, signing identities, personal paths,
  and designs you don't have permission to share.
- A design doesn't leave someone's computer unless they ask for it. If you add a
  new kind of content, check what happens to it in shares and cloud uploads.
- Use `examples/mosaic.svg` for screenshots, demos and docs.
  `examples/badge.svg` is only for tests. Don't bring back older sample artwork
  from the history.

## If you're an agent

- Only push, open a pull request or post a comment when the person you're
  working for asks for that specific thing.
- Leave out changes the task didn't need, including fixes you noticed on the
  way. Mention those instead.
- Write commit titles as plain sentences about what changed for someone using
  ZigZag, like "Keep long setting labels inside the panel in wider fonts".
  Don't list yourself as an author or co-author.
