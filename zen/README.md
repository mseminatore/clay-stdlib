# stdlib/zen

The Zen of Clay: a few sayings about how Clay is meant to be written.

## Usage

```clay
import("stdlib/zen")
```

Importing the brick prints the sayings. As in Python's `import this`, the text
is stored in ROT13 in `src/main.clay` and decoded when it is used.

`import("stdlib")` does not import this brick, so it prints nothing.

## API

### `Zen text`

The heading, a blank line, then the sayings, one per line (what the import prints).

### `Zen title`

The heading, `"The Zen of Clay"`.

### `Zen lines`

The sayings, as an Array of Strings.

### `Zen random`

One saying, chosen at random. Good for a tip of the day.

### `Zen rot13(s)`

`s` with each ASCII letter rotated 13 places. Applying it twice gives `s` back.
