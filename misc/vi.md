# Notes on vi commands

## Deleting a Range of Lines

To delete a specific range, use the ex command :d with a line range:

```
:[start],[end]d
```

For example, to delete lines 3 through 5:

    Press Esc to go to normal mode.
    Type :3,5d and press Enter.

You can use the following special characters in the range:

    . (dot) - The current line
    $ - The last line
    % - All lines

## Show row numbers

• Show row numbers: `:set number` or `:set nu`
• Hide numbers: `:set nonumber` or `:set nonu`
• Toggle current setting: `:set number!`
