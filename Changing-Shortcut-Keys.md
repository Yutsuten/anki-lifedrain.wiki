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
```

If you don't want the shortcut at all,
you can comment out the whole line by putting an `#` at the beginning of the line.

If you just want to change the shortcut key, change the letter inside the single quotes.

Save the file, restart Anki and you should be done!