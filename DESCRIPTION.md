Lyrics as a syntax-highlighted code editor.

## What it changes

- **Lyrics.** JetBrains Mono, lowercase. Each word takes a syntax colour by its place in the line: the first word as a keyword, the last as a function call. Words switch on as they're sung, like keystrokes. The sung line gets an editor-style highlight box.
- **Translations and background vocals.** Italic grey, like comments.
- **Sidebar.** A file explorer: lowercase entries, the current page marked with an accent bar.
- **Player bar.** An editor status bar in the accent colour.
- **Album art.** 8px corners with a hairline border.

## Customising

Edit the variables at the top of the theme: `--syn-accent` for the accent, and `--syn-keyword`, `--syn-string`, `--syn-number` and `--syn-func` for the word colours.

## Limits

The lyrics renderer draws on a canvas and skips `::before`/`::after`, so the theme can't add dots between words or `();` at line ends.

## With Better Lyrics Shaders

The album art gradient shows through as ambient light behind the editor, darker on the lyrics side so the code stays readable. For the intended look, download this theme's shader config from its store page and import it in the Shaders popup. It slows the motion down and keeps the colours soft.
