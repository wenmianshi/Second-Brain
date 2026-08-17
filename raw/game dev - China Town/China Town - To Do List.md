# China Town — To-Do List

**Goal:** Build a small Unity game in which the player completes a Chinese vocabulary matching challenge, earns a score, and can resume their progress later. This first version becomes the base for NPC quests, stories, and explorable areas.

## 0. Define the first playable version

- [ ] Write a one-page game brief: player, learning goal, core loop, art mood, and what makes *China Town* enjoyable.
- [ ] Choose the first learner level and lesson topic (recommended: A1, greetings or food).
- [ ] Define “done” for version 0.1:
  - [ ] Start screen
  - [ ] One English–Chinese word-matching game with 10–15 words
  - [ ] Score and completion screen
  - [ ] Local saved progress
- [ ] List what is intentionally **not** in version 0.1: NPCs, open-world island, chapters, audio, multiple games, online accounts.
- [ ] Sketch the screens on paper or in a simple note: Start → Game → Results → Start.

## 1. Set up your development workspace

- [ ] Install Unity Hub and the current Unity **LTS** editor.
- [ ] Install JetBrains Rider and enable its Unity support.
- [ ] Create a GitHub account or confirm access to the one you will use.
- [ ] Create a private GitHub repository named `china-town`.
- [ ] Create a new Unity **2D** project named `ChinaTown`.
- [ ] Add a suitable Unity `.gitignore`, make the first commit, and push it to GitHub.
- [ ] Create an Obsidian note for decisions, bugs, and what you learn each session.
- [ ] Optional: create a simple Notion/Trello board with Backlog, This Week, In Progress, Testing, and Done.

## 2. Learn the Unity essentials (with tiny exercises)

- [ ] Learn the Unity editor: Scene, Game, Hierarchy, Inspector, Project, and Console windows.
- [ ] Create a scene with a button and change text when the button is clicked.
- [ ] Learn GameObjects, Components, Prefabs, and scenes.
- [ ] Learn basic C#: variables, methods, lists, `if` statements, loops, classes, and properties.
- [ ] Write a small `ScoreManager` script that adds points and updates a text label.
- [ ] Learn Unity UI (Canvas, panels, buttons, TextMeshPro, layouts).
- [ ] Learn how to find and fix Console errors; keep the Console clear before every commit.
- [ ] Learn basic Git: status, add, commit, push, pull, branches, and restoring one changed file.

## 3. Build the mini prototype

### Project structure

- [ ] Create folders: `Scenes`, `Scripts`, `Prefabs`, `Data`, `Art`, `Audio`, and `UI`.
- [ ] Create scenes: `StartMenu`, `MatchingGame`, and `Results`.
- [ ] Add a simple visual style: readable fonts, two or three colors, and a temporary logo/title.

### Vocabulary data

- [ ] Select 10–15 Chinese words for the first lesson.
- [ ] For every word, prepare: English, Chinese characters, pinyin, level, and optional example sentence.
- [ ] Store the words in a simple local format (recommended for the prototype: a Unity ScriptableObject or JSON file).
- [ ] Make a script that loads the vocabulary list and chooses a round of questions.

### Matching game

- [ ] Build a game screen showing one English word and several Chinese answer buttons.
- [ ] Randomize answer positions and prevent duplicate choices.
- [ ] Detect correct and incorrect answers.
- [ ] Give clear feedback: correct/incorrect color, short message, and the correct answer after a mistake.
- [ ] Add a score rule (for example, +10 correct, 0 incorrect).
- [ ] Track question number, score, correct answers, and mistakes.
- [ ] Move to the results screen after the final question.

### Saving progress

- [ ] Decide what to save: completed lesson, best score, total score, and words answered incorrectly.
- [ ] Implement local saving with Unity `PlayerPrefs` for the first prototype.
- [ ] Load the saved progress when the game starts.
- [ ] Add a temporary “Reset progress” button for testing.

## 4. Test and publish the first playable build

- [ ] Play through the whole game without using the Unity editor.
- [ ] Test incorrect answers, repeated clicks, empty/missing vocabulary data, and restarting the game.
- [ ] Ask 2–3 people to play it without instructions and note where they hesitate.
- [ ] Fix the highest-impact issues from their feedback.
- [ ] Build a Windows version and test it on a clean folder.
- [ ] Tag the GitHub release as `v0.1-prototype`.
- [ ] Write a short retrospective: what worked, what was hard, and the three next improvements.

## 5. Grow toward the China Town game

### Learning-system expansion

- [ ] Add A1, A2, B1, and B2 difficulty categories.
- [ ] Add a mistake-review screen and a simple spaced-review rule.
- [ ] Add a second mini-game only after the matching game is reliable.
- [ ] Add recorded or generated pronunciation audio, with play/replay controls.
- [ ] Create a content template so new vocabulary lessons can be added without code changes.

### World, story, and NPCs

- [ ] Define the island map and the first small area to explore.
- [ ] Design the first NPC: personality, dialogue, learning task, reward, and story beat.
- [ ] Build one complete quest loop: talk to NPC → complete language task → receive reward → unlock dialogue or an area.
- [ ] Add a simple chapter/unlock system.
- [ ] Prototype player movement and interaction in one small 2D area.
- [ ] Add a reward inventory or collection screen.

## Weekly rhythm

- [ ] Choose 3 focused Unity sessions per week (60–90 minutes each).
- [ ] Start each session by choosing one small task from this list.
- [ ] End each session by testing the game, making a Git commit, and writing one learning note.
- [ ] Every week, play the current build and reprioritize the next 3 tasks.

## First 7 tasks to do now

- [ ] Install Unity Hub, the Unity LTS editor, and Rider.
- [ ] Create the `ChinaTown` Unity 2D project.
- [ ] Create the private GitHub repository and make the first commit.
- [ ] Make a Start Menu scene with a Play button.
- [ ] Make a Matching Game scene with one English word and three Chinese buttons.
- [ ] Add five vocabulary words directly in code to prove the game loop works.
- [ ] Add score and a Results screen.
