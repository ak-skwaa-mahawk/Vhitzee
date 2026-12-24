# Vhitzee

**Vhitzee** is an open-source, tactical attack-and-defend card game for **2 to 4 players** published by **Two Mile Solutions LLC**. Combining the hand-building pressure of *Durak* with the trump mechanics of *Spades*, players manage their hand size carefully to be the first to shed all their cards.

- **Canonical Rules & Web Edition:** https://twomilesolutions.com
- **Repository:** https://github.com/ak-skwaa-mahawk/vhitzee
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0) — see [LICENSE](LICENSE)

## Setup & The Deal

1. **The Cut:** Shuffle a standard 52-card deck. The player sitting across from the dealer cuts the deck.
2. **Determining Trump:** The dealer flips the top card of the remaining deck face up. That card's suit is the **Trump suit** for the entire game.
3. **The Deal:** Deal **5 cards** to each player. Place the remaining deck in the center as the draw pile.
4. **The Golden Rule:** Every player must **always maintain a minimum of 5 cards** in their hand while cards remain in the draw pile. If you drop below 5 cards after a play, immediately draw back up to 5.

## Gameplay & Turn Flow

Play moves **counterclockwise**, starting with the dealer making the first throw (attack).

### Attacking (Throwing)
On your turn, attack the next player counterclockwise using one of three formations:
1. **Single:** Any single card.
2. **Pair + Discard:** A pair of matching ranks (e.g., two 7s) plus **1 random discard** card (3 cards total).
3. **Five-Card Strike:** Exactly **two pairs plus 1 random discard** (5 cards total). May *only* be thrown if the defender currently holds at least **5 cards**.

### Defending (Killing)
The targeted defender has three options:
- **Kill Everything:** Match and beat every card thrown. All played cards go to the discard pile, and the defender immediately takes the next turn to attack.
- **Partial Defense:** Beat some cards and pick up the remaining ones.
- **Take It All:** Defend nothing and pick up the entire throw into your hand.

> **Hand Size Note:** There is **no maximum hand size**. If you pick up cards, your hand grows (e.g., 8+ cards). Do not draw from the deck until your hand drops below 5 cards.

### The Defender's Consequence
- **Successful Defense (Kill Everything):** Cards are cleared, and **you immediately become the attacker**.
- **Unsuccessful Defense (Partial or Full Pickup):** If you pick up *any* card from the throw, **you immediately lose your turn**. Play skips past you counterclockwise to the next player.

## Combat Mechanics (How to "Kill" a Card)

To beat a thrown card, play a card from your hand that meets one of the following:
- **Same Suit:** Exact same suit, higher rank.
- **Trump Card:** Any card of the Trump suit beats any non-trump card, regardless of rank.
- **Trump vs. Trump:** A Trump card can *only* be beaten by a **higher-ranked Trump card**.

## Endgame & Winning

Once the draw deck is empty, players stop refilling to 5 cards. The game ends in one of two ways:
1. **Shedding the Hand:** A player attacks with the last cards in their hand (leaving 0 cards) and wins immediately.
2. **The Final Stand:** A player uses their final cards for a last-ditch Trump attack. If the defender successfully **kills every single card in that final throw**, the defender wins on the spot.

## License & Attribution

This ruleset is licensed under **CC BY 4.0** (https://creativecommons.org/licenses/by/4.0/). Forks, digital adaptations, and house-rule variants are welcome—credit **Two Mile Solutions LLC** and link back to https://twomilesolutions.com.
