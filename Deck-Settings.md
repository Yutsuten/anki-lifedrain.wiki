_Obs: If you are using Anki 2.1.21 or older, the add-on's Deck Settings is in the **last tab of the builtin Deck Options**._
_The description bellow only applies for Anki 2.1.22+._

On the overview screen, click the Life Drain button (Default shortcut `Ctrl+L`).

![Overview](img/overview_deck_settings.png)

Then the following dialog will appear:

![Deck Settings - Basic](img/deck_settings_basic.png)

- **Enable for this deck**: Enable/disable Life Drain for this deck.
- **Maximum life**: The time in seconds for the life bar go from full to empty.
- **Answer recover**: The time in seconds that is recovered after answering a card.
- **Current life**: The current life, in seconds.
- **Full recover speed**: Amount to recover each second when clicking the "Recover" button in the deck overview screen. Negative values allowed.
  Use 0 for the default behavior: instant recovery.
  The recover will stop once life reaches 0, maximum, or when leaving deck overview screen.

![Deck Settings - Damage](img/deck_settings_damage.png)

- **Enable damage**: Enable damage when answering a card with 'Again'.
- **New cards**: The damage value to be dealt on new cards.
- **Learning cards**: The damage value to be dealt on learning cards.
- **Review cards**: The damage value to be dealt on review cards.
