# Pong

#### Video Demo: <URL HERE>

#### Description:

Pong is my final project for CS50 2026, built using Scratch. It is a single-player twist on the classic Pong game, where the player controls a paddle with the mouse to keep a bouncing ball in play and score points by hitting it.

The game works as follows: the **Paddle** stays fixed near the bottom of the screen and follows the horizontal position of the mouse cursor, so the player moves it left and right just by moving the mouse. The **Ball** starts near the center of the screen, pointed at a 45-degree angle, and moves continuously, bouncing off the edges of the stage automatically. Whenever the ball touches the paddle, the player's **score** increases by 1, the ball's direction is reflected so it bounces back upward, and it moves ahead a bit before continuing. If the player misses the ball and it reaches the **Line** sprite near the bottom of the screen, the entire project stops — ending the game.

I chose to build a Pong-style game because it's a great project for practicing core programming concepts such as variables, loops, conditionals, and collision detection, while still being simple enough to complete within the scope of this course. Even though Scratch is a block-based language, building this game helped me understand real programming logic that applies to text-based languages as well, such as C, which I also learned in CS50.

### How the project works:

- **Sprites:** The project has three sprites — the **Ball**, the **Paddle**, and the **Line** (which marks the bottom boundary the player must not let the ball reach).
- **Variables:** A single variable, `score`, tracks how many times the player successfully hits the ball with the paddle.
- **Ball movement:** When the green flag is clicked, the ball is placed near the center of the stage, faces a 45-degree direction, and moves forward continuously inside a forever loop, bouncing whenever it reaches the edge of the stage.
- **Paddle movement:** The paddle sits at a fixed height near the bottom of the screen and continuously updates its horizontal position to match the mouse's x-position, giving the player direct, precise control.
- **Scoring and bounce logic:** A separate script checks whether the ball is touching the paddle. When it is, the score increases by 1, and the ball's direction is recalculated (180 minus its current direction) so it reflects back into play, then it advances forward before a short pause.
- **Game over:** The Line sprite continuously checks whether it is touching the ball. As soon as it is — meaning the player missed the ball with the paddle — the project stops completely, ending the game.

### Design choices:

While planning this project, I considered adding a second player or a score limit with a dedicated "Game Over" screen, but I decided to keep the first version focused on getting the core mechanics working well: smooth ball movement, accurate mouse-based paddle control, and reliable collision detection between the ball, paddle, and the losing boundary. This taught me a lot about debugging logic errors, since even small mistakes in Scratch (like a condition only being checked once instead of continuously) can cause a game to behave unpredictably.

### How to play:

1. Click the green flag to start the game.
2. Move your mouse left and right to control the paddle.
3. Keep hitting the ball with the paddle to increase your score.
4. If the ball gets past your paddle and reaches the bottom line, the game ends.

### Link to project:

You can play the game here: [Insert your Scratch project link here]
