![Spool – a cheat sheet on your wrist](store/banner-720x320.png)

# Spool – a cheat sheet on your wrist

Paste any text on your phone and read it on your Pebble Time 2, without taking your
phone out. Made for sneaking notes into classes and exams.

- Up to 5 texts, up to 8000 bytes each, each with its own name
- Texts are stored on the watch: no phone needed while reading
- Scroll by screen or smoothly, 4 text sizes (hold Select)
- Remembers where you stopped in every text
- Short press of Select instantly returns to the watchface
- Optional clock and inverted colors
- Latin, Cyrillic and Norwegian letters
- No accounts, no internet, no cloud

**[Get it in the Pebble appstore](https://apps.repebble.com/spool_14817aa6769140bda8a8f80d)**

Pebble Time 2 only. Current version – 1.5.2, history – in [CHANGELOG.md](CHANGELOG.md).
Written in C with the Pebble SDK; the phone side is PebbleKit JS.

## How it works

1. The settings page on the phone has five tabs, each with a name and a text field, and
   an Appearance block. Save sends what changed: the selected text, the appearance
   settings or both. Clear removes the selected text; Clear and saving an empty text
   ask first.
   The page is in English.
   A text that is on the watch but not on this phone (after reinstalling the phone app,
   for example) shows its name from the watch; Clear works for it, and saving a new text
   there asks first.
2. The watch stores the texts in persistent storage and shows them without the phone
   nearby. The app starts with a menu of the stored texts, or with the text that was
   open when the app was left; only Back from the menu makes the next launch start
   with the menu.
3. In a text, Up and Down scroll by screens or smoothly, depending on the setting, and
   holding Select switches the text size among the enabled ones (14, 18, 20, 24).
   A short Select press closes the app and goes to the watchface; the next launch
   opens the same text. It is ignored for 700 ms after the text appears, so a double
   press in the menu does not close the app. The place where reading stopped is
   remembered for every text.
4. The appearance settings: whether the current time is shown at the top, which text
   sizes holding Select cycles through, the size of the names in the menu, inverted
   colors (white on black), and scrolling by screens or smoothly in small steps.

A name is limited to 32 bytes; without a name the first line of the text is used.
Characters that the watch font does not have (emoji, for example) are replaced with "?".

## Building and running

```sh
pebble build
pebble install --emulator emery
pebble emu-app-config --emulator emery
```

After changing fonts or `characterRegex` in `package.json` run `pebble clean` first:
font resources are not rebuilt otherwise.

## Tests

The phone side has tests that need only Node.js:

```sh
node --test tests/
```

## Project layout

- `src/c/main.c` - entry point
- `src/c/windows/menu_window.c` - the menu of stored texts
- `src/c/windows/text_window.c` - a text: scrolling, font sizes, progress, notices
- `src/c/modules/settings.c` - the appearance settings and the text sizes
- `src/c/modules/storage.c` - texts and settings in persistent storage, migration
- `src/c/modules/transfer.c` - receiving texts and settings over AppMessage, status messages
- `src/pkjs/index.js` - sending texts, the copies in localStorage
- `src/pkjs/sync.js` - which texts to send and in what order, message building
- `src/pkjs/text.js` - text normalization, names, splitting into chunks
- `src/pkjs/config_page.js` - the settings page
- `resources/` - DejaVu Sans and its license, the launcher icon
- `tests/` - tests for the phone side
- `store/` - the appstore banner, screenshots, description and release notes

## Notes

- The font resources use `"extended": true`. Without it the SDK font generator
  stops at 256 glyphs and most Cyrillic letters are missing.
- The build prints a notice that `package.json` declares no `usesPermissions`.
  That is intended: the app uses neither the network nor location.

## License

MIT, see [LICENSE](LICENSE).
