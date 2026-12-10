# Rare Answer Rocket

## How to play

The host picks a round, reads the question, and clicks "Start." The room shouts answers, and the host types one in 30 seconds. Rarer answers push the rocket higher, and 7 rare answers reach the Moon. Pick Round 1 to 5 before each round.

## From the plan

- **The rocket climbing the sky (the part you were most excited about):** The rocket rises with every point. The sky gets darker as it climbs, from sunny blue at the town to dark space at the Moon.
- **One computer, whole room is one team:** One shared score. The host types every answer.
- **One answer per prompt, like Krillion:** The first answer the game knows locks in the prompt.
- **5 rounds of 7 prompts, 30 seconds each:** The host picks Round 1 to 5 on the round screen. Each round always has the same 7 prompts, mixed across subjects, with easier ones first. Played rounds are marked.
- **Common 10, good 25, rare 50:** The game shows the group and the points after each answer.
- **The game checks every answer:** All 35 prompts have full answer lists built in. It forgives small typos, plurals, and words like "battle" or "the."
- **"Hmm, not on our list!":** Shows for unknown answers. The room can try again while time is left.
- **Nice-try answers:** Washington D.C., Roman god names, and Hercules each get a friendly message and no points. The room can try again.
- **Milestones:** The clouds (50), Top of Mount Everest (100), Where jets fly (150), Where space begins (200), The Space Station (275), The Moon (350).
- **35 school prompts:** Science, math, geography, history, civics, and reading.

## Choices I made

- **Start button.** The timer waits until the host clicks it, so there's time to read the question out loud.
- **More nice-try answers.** I added ones in the same spirit, such as a sea for "ocean," "the Sun" for planets, "World War 3" for wars, and Norse gods for Greek gods.
- **Short button words:** Launch, Start, Go!, Override, Next, Results, and Home. The timer box says "Question 1 of 7."
- **Slim prompt bar.** The prompt and results sit on the left, and the buttons on the right, so the bar takes little space.
- **Rare answers after each prompt.** The game shows 3 rare answers the room could have said, as big gold tags. On the end screen, each question shows 3 rare answers right under it, or "You got a rare one!" There is no big "Round Over" title, to save space.
- **Override button.** After a common or good answer, after "not on our list," or after time runs out, the host can click "Override." The answer counts as rare, and the rocket climbs the rest of the way. The end screen marks these with "override."
- **Typo check.** If the game guesses a typo, it says "We read that as …" so the host can see what counted.
- **Made for a laptop on a big screen.** This game is laid out for desktop, not phones. The host types with the keyboard.
- **Keyboard shortcuts.** Enter opens the round picker, starts the clock, and goes to the next prompt. Keys 1 to 5 pick a round. Esc pauses and resumes. There is no pause button on screen.
- **New questions (Dec 2026).** You swapped out 7 questions. Out: dinosaur, continent, language, type of cloud, shape with straight sides, prime number, and river. In: ocean animal, country in Europe, mythical creature, famous inventor, famous landmark, planet or moon, and famous battle or war.
- **Reptile or amphibian (Dec 2026).** This question replaced "Name a U.S. state" in Round 2.
- **Harder rare answers (Dec 2026).** Answers kids learn in class moved from rare to good, like "prism," the zodiac signs, and the Olympian gods. For bones, everyday names ("finger bone") count as good, and science names ("phalanges") count as rare.
- **Milestones in the sky.** Each milestone is a dashed line with its name and points. It turns gold once the rocket passes it.

## What I couldn't build

Nothing from the plan was left out.

## The design pass (done)

- **Pixel art world.** A full-window pixel picture with a candy-cane rocket, a launch tower, and a flickering flame.
- **Snowy holiday town.** Houses with snowy roofs, blinking lights, wreaths, decorated trees, a snowman, and falling snow.
- **The sky darkens as you climb.** Sunny blue at the town, then deep blue, then black space with twinkling stars.
- **Sights on the way up.** Clouds, Mount Everest rising out of the clouds, jets with white trails, satellites, the Space Station, and the Moon.
- **Two fonts, built into the game file.** VT323 (tall, easy-to-read letters, the same font Krillion uses) for prompts, answers, facts, and instructions. Press Start 2P (chunky arcade letters) for the title, timer, score, buttons, and pop-up words. Both are free fonts from Google Fonts.
- **Glowing scoreboard boxes** for altitude, the timer, and the score. The altitude box shows real kilometers.
- **Five text sizes only.** Small, medium, and large for VT323 reading text, plus one button size and one big-number size for Press Start 2P. They are set once at the top of the styles.
- **Big pop-up words** ("RARE! +50") with sparkles. Rare answers get the biggest burst.
- **Fireworks** after a perfect round.
