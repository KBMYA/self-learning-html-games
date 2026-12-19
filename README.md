# Learning games

Browser games for first-year computing topics: number systems, logic gates, Boolean algebra and Python fundamentals. I made them for my students in Programming for AI (AAC6104) at Multimedia University, Malaysia, as self-study material alongside the lectures and tutorials.

**Play them here:** https://kbmya.github.io/self-learning-html-games/

![The landing page with the four sets of games](docs/screenshots/index.png)

## The games

| File | Topic | Games inside |
|---|---|---|
| [`number-systems.html`](number-systems.html) | **Bit by Bit**: binary, octal, decimal and hexadecimal | Light it up (switch on the bulbs that add up to a number), Convert it (five levels, from binary to any base to any base), Match up (pair the same value written in different bases) |
| [`logic-gates.html`](logic-gates.html) | **Gate by Gate**: AND, OR, NOT, NAND, NOR, XOR and XNOR | Try each gate (switches, symbol, expression and truth table), Predict the output, Name that gate (from its symbol, truth table or expression), Circuit puzzles (eight circuits of one to three gates) |
| [`boolean-algebra.html`](boolean-algebra.html) | **Term by Term**: Boolean expressions and the laws of Boolean algebra | Truth table maker, Work it out, Fill the truth table, Circuits and expressions, Simplify it (name the law, then simplify step by step) |
| [`python-chapter-2.html`](python-chapter-2.html) | **Line by Line**: Python programming fundamentals | Predict the output (69 short programs), Bug hunt (37 programs with one bug each), plus a table of common Python errors |

| Bit by Bit | Gate by Gate |
|---|---|
| ![Bit by Bit](docs/screenshots/number-systems.png) | ![Gate by Gate](docs/screenshots/logic-gates.png) |
| **Term by Term** | **Line by Line** |
| ![Term by Term](docs/screenshots/boolean-algebra.png) | ![Line by Line](docs/screenshots/python-chapter-2.png) |

## How they are designed

- When a student gets an answer wrong, the game shows the working: the conversion steps, the working columns of a truth table, the circuit traced gate by gate, or each simplification step with the law used.
- Numbers, gate inputs, circuits and Boolean expressions are generated at random, so every round is different. The Python questions come from a fixed bank, shuffled each round. Each program's answer was checked by running it in Python 3.
- Students can choose how NOT is written (a bar over the letter, or A′), to match their notes.
- Each set is a single HTML file with no libraries and no installation. The font is embedded, so the games also work offline.
- They are built for phones as well as computers, can be played with the keyboard, carry labels for screen readers, and respect the "reduce motion" setting.
- Scores are kept only in the player's own browser (`localStorage`). Nothing is sent anywhere, and there are no accounts, cookies or analytics.

## Using them

To play, open the link above, or download any `.html` file and open it in a web browser.

To use them in your own course, link to the page of the game you need, or upload the single `.html` file to your learning management system (for example, as a file resource in Moodle).

## Licence

The games are released under the [MIT Licence](LICENSE). Each HTML file embeds a subset of the Fira Sans font (copyright The Mozilla Foundation and Telefonica S.A.), which is licensed under the [SIL Open Font License 1.1](OFL.txt).

## Author

Nurul Amirah Mashudi, Faculty of Artificial Intelligence and Engineering, Multimedia University, Cyberjaya, Malaysia.
