_Obs: If you are using Anki 2.1.21 or older, there is [only one shortcut that you can edit](https://github.com/Yutsuten/anki-lifedrain/blob/v2.1.0/lifedrain/main.py#L79)._
_The description bellow only applies for Anki 2.1.22+._

There is _still_ no UI for this, but still very easy.

Open the Addons dialog, select Life Drain, and press the button View Files.
You'll have to edit the following lines on the `main.py`:

```python
def setup_shortcuts(lifedrain):
    """Configures the shortcuts provided by the add-on."""

    # Global shortcuts
    mw.applyShortcuts([tuple(['Ctrl+l', lifedrain.global_settings])])  # <-- Here!

    # State shortcuts
    def state_shortcuts(state, shortcuts):
        if state == 'review':
            shortcuts.append(tuple(['p', lifedrain.toggle_drain]))   # <-- Here!
            shortcuts.append(tuple(['l', lifedrain.deck_settings]))  # <-- Here!
        elif state == 'overview':
            shortcuts.append(tuple(['l', lifedrain.deck_settings]))  # <-- Here!

    gui_hooks.state_shortcuts_will_change.append(state_shortcuts)
```

### Changing a shortcut key

If you just want to change the shortcut key, change the letter inside the single quotes.
The shortcuts are on the lines I marked with `Here!`.

### Removing a shortcut key

If you don't want the shortcut at all,
you can comment it out by putting an `#` at the beginning of the line.

Just be careful that if you comment out all lines of a function or a `if` block,
you may get a syntax error.
Add `pass` to the end of the function or `if` block,
or comment out the hook to the function itself so is not called at all.

```python
def state_shortcuts(state, shortcuts):
    if state == 'review':
        # shortcuts.append(tuple(['p', lifedrain.toggle_drain]))
        # shortcuts.append(tuple(['l', lifedrain.deck_settings]))
        pass
    elif state == 'overview':
        # shortcuts.append(tuple(['l', lifedrain.deck_settings]))
        pass

# OR

# gui_hooks.state_shortcuts_will_change.append(state_shortcuts)
```

And don't break indentation!
Keep the same number of spaces on the left as the original code or you *will* get a syntax error.

### After editing...

Save the file, restart Anki and you should be done!
