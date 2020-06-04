There is _still_ no UI for this, but still very easy.

Open Anki, then the Addons dialog, select Life Drain, and press the button to see the files.  
You'll have to edit the following lines on the `main.py`:

```python
def setup_shortcuts(lifedrain):
    """Configures the shortcuts provided by the add-on.
    Args:
        lifedrain: A Lifedrain instance.
    """
    def review(shortcuts):
        shortcuts.append(tuple(['p', lifedrain.toggle_drain]))  # <-- Here!
        shortcuts.append(tuple(['l', lifedrain.deck_settings])) # <-- Here!

    def overview(shortcuts):
        shortcuts.append(tuple(['l', lifedrain.deck_settings])) # <-- Here!

    addHook('reviewStateShortcuts', review)
    addHook('overviewStateShortcuts', overview)
```

### Changing a shortcut key

If you just want to change the shortcut key, change the letter inside the single quotes.

### Removing a shortcut key

If you don't want the shortcut at all,
you can comment out the whole line by putting an `#` at the beginning of the line.

Just be careful that if you comment out all lines of a function,
you may get a syntax error.
Add `pass` to the end of the function,
or instead comment out the `addHook` call so the function is not called at all.

```python
def overview(shortcuts):
    # shortcuts.append(tuple(['l', lifedrain.deck_settings]))
    pass

# OR

# addHook('overviewStateShortcuts', overview)
```

### After editing...

Save the file, restart Anki and you should be done!