
# Unit 4 Project - Stack'em

Submitted by: **Yarelly Bustos**

**Stack'em** is a SwiftUI memory game where users flip cards to find matching pairs. The game tracks revealed cards, hides matched pairs, and lets users reset the board to play again with a freshly shuffled layout. The app also includes a custom app icon for a more polished feel.

Time spent: 10 hours spent in total

## Required Features

The following **required** functionality is completed:

- [x] App loads with a grid of cards initially placed face-down.
- [x] Tapping a facedown card flips it to reveal the front.
- [x] Tapping a second, non-matching card flips both cards back down.
- [x] When two matching cards are found, they disappear from the grid (or stay revealed as matched).
- [x] Game logic tracks revealed/matched cards to determine when the game is complete.
- [x] User can reset the game using a button.
- [x] Reset button shuffles the cards and clears any game-related state.
- [x] App includes a custom icon.

The following **optional** features are implemented:

- [x] User can select the number of pairs to play with (for example, 2 or 4 pairs) via a Picker.
- [x] App allows scrolling to see additional pairs that are out of view using a ScrollView.
- [x] Animations or transitions are used when flipping cards or removing matches.

The following **additional** features are implemented:

- [x] Custom card designs - emojis
- [x] Created a custom icon for the app

## Video Walkthrough

<div>
`

https://github.com/user-attachments/assets/52187ead-de93-4732-b22b-003e4bd9fb57


</div>

## Notes

- Figuring out the flip logic was one of the main challenges, especially limiting the game so only one or two cards could be flipped at once.

- I also worked through the matching logic, including how to detect pairs and hide or remove cards after a match.

- Another issue was keeping the SwiftUI interface in sync with the underlying game state whenever the board was reset or shuffled.

- On the design side, I spent time creating a custom app icon and refining the UI styling so the final app looked more complete.


## License

    Copyright  2026  Yarelly Bustos

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

        http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.
