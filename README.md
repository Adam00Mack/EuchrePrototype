# Euchre Prototype

A four-player partnership Euchre game I’m building in Unreal Engine 5 using Blueprints.

## Where I left off

All four seats can play through a five-trick test hand automatically with hearts set as trump. I’ve also tested a function that lists every legal card in a player’s hand. The game currently picks the first legal card for each seat. Manual card selection is the next milestone.

## What works

- **Dealing.** `BP_DeckManager` shuffles a 24-card deck, deals five cards to each player, and leaves four in the kitty.
- **Following suit.** `GetEffectiveSuit` treats the left bower as trump. With hearts as trump, a player holding the jack and ace of diamonds must play the ace when diamonds are led.
- **Card selection.** Each seat uses `FindLegalCardIndex` to play and remove the same card. The separately tested `GetLegalCardIndexes` returns all cards of the lead suit when the player can follow, or every card in hand when leading or unable to follow.
- **Trick winners and team totals.** The highest trump wins the trick. If nobody plays trump, the highest card of the lead suit wins. The winner leads next, and the game counts tricks for each team.
