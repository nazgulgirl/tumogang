# INFOTALE — Documentation

INFOTALE is an informatics learning project with two related but independently opened browser applications: a learning website and a standalone educational battle game. Both are built as HTML files with their styles and application scripts included in the page.

**Project files**

- `index.html` — the main INFOTALE learning website.
- `INFOTALE_ The Game.html` — the standalone Byte Fin game.

To run either application, open its HTML file in a modern browser. No Node.js installation, package manager, or build step is required. The main website's code-execution feature may need an internet connection to load its browser runtime from a CDN; browser speech features also depend on the voices available on the device.

Suggested project layout (keep the screenshot folder next to this README):

```text
project/
├── index.html
├── INFOTALE_ The Game.html
├── README.md
└── screenshots/
```

---

## 1. Main Website — `index.html`

The main website is the full INFOTALE learning platform. It is designed for informatics learners in **Grades 3–11** and combines lessons, quizzes, coding practice, progress tracking, and light role-playing rewards. The interface is available in **English, Russian, and Kazakh**. Its layout adapts to desktop and mobile screens.

### Home, navigation, and finding a topic

The home screen brings together a student's learning activity and suggested next steps.

- **Grade selector:** choose the school grade whose topics and progress should be shown.
- **Topic navigation:** browse the predefined informatics topics grouped by grade and school term.
- **Topic search:** search by a concept or description rather than needing to know the exact topic title. The search index includes related terms and phrases.
- **Learning path:** highlights a topic that is due for review, a topic that needs more practice, or a topic that has not yet been attempted.
- **Quick links:** move from the home screen to lessons, quizzes, or coding practice.
- **Recent activity:** review recent practice sessions and results.

![Main website dashboard](screenshots/website-dashboard.png)

### Lessons and study materials

Each topic can provide two lesson formats:

1. **Audio presentation:** a sequence of narrated slides. Learners can start or stop playback, move between slides, view the slide counter and progress, choose an available voice, adjust narration speed, and read the on-screen captions. Some topics include animated diagrams and visual explanations.
2. **Written lesson:** a reading format with explanations, key concepts, examples, and practice or reflection prompts.

Lesson pages also provide a route to a topic quiz. A learner can mark a lesson as completed and then check their understanding with questions.

![Lesson topic catalogue](screenshots/website-lessons.png)

![Audio presentation lesson](screenshots/website-audio-presentation.png)

![Written lesson](screenshots/website-written-lesson.png)

### Quizzes and assessment

The quiz area turns each selected topic into a short multiple-choice practice session.

- A session selects **up to 12 questions**, drawing from easy, medium, and hard question groups (up to four from each group when enough questions are available).
- Questions and answer choices are shuffled so that a repeat attempt can look different.
- The learner selects an answer and confirms it. The interface marks the answer, gives immediate feedback, and displays an explanation when one is available.
- A configurable timer can be disabled, set to 15, 60, or 120 seconds, or use an adaptive time range based on question difficulty.
- A calm-mode option is available for a less time-pressured practice experience.
- A completed session displays the result and records the attempt for progress tracking.
- A sign-in is required to start the full quiz flow and save account progress.

![Quiz question](screenshots/website-quiz.png)

### Mistake review and adaptive practice

Incorrect answers are collected in a dedicated review area. Learners can return to these questions later and start a retry session made up of previously missed questions.

The learning dashboard also uses practice history to suggest what to do next. It can prioritize topics that are due for spaced review, topics where repeated attempts show a low success rate, and topics that have not yet been practised. A grade diagnostic can sample questions across the selected grade's topics to give a broader check of understanding.

### Progress and learning statistics

The home screen provides several views of learning activity:

- completed test count;
- answer accuracy and total questions answered;
- best recorded result;
- progress for the selected grade;
- a grade-by-grade progress chart;
- recent quiz sessions; and
- a peer-comparison view.

These views are intended to help learners see both overall progress and areas that may need more attention.

### Coding practice

The **Code Trainer** provides programming tasks with a selectable grade, language, difficulty, category or algorithm path, and individual task.

- **Languages:** Python tasks are available from Grade 6; JavaScript and SQL practice are available in the higher-grade task set. Exact availability depends on the selected grade and task.
- **Task areas:** fundamentals and conditions, loops, number algorithms, arrays, strings, searching, sorting, data structures and graphs, and SQL/data tasks.
- **Learning support:** task descriptions, terminology glossaries, examples, starter code, and instructions help explain what a solution should do.
- **Editor:** learners can edit the starter program directly in the browser.
- **Run and check:** run code to see output or check it against the task's tests. Many function-based tasks show a set of test cases and whether each one passed.
- **Other controls:** stop execution, reset the editor to its starter code, or reveal the solution when giving up.
- **Records and rewards:** task records, drafts, points, personal bests, and applicable Codin rewards are tracked in the learner's browser profile.

The code runner uses a browser sandbox and loads its runtime from a CDN. An internet connection may therefore be needed for code execution even though the main website itself is a single HTML file.

![Code Trainer](screenshots/website-code-trainer.png)

### Character, shop, and Codins

The learning platform includes a pixel-art character that learners can personalize.

- **Character page:** preview the avatar and equip its base/body, headwear, outfit, and accessory.
- **Shop:** browse item categories, see item prices, purchase available items, and equip owned items.
- **Codins (COD):** virtual coins earned through learning activity. The demo starts a newly registered account with a 100-COD welcome balance. A completed learning session can award 10 COD for each newly correct question; a question is rewarded only once. Coding tasks can also grant rewards based on performance.
- **Virtual currency only:** Codins are not money, and the shop does not make real-money purchases.

![Character customization](screenshots/website-character.png)

![Codin shop](screenshots/website-shop.png)

### Achievements

The achievement area contains **30 achievement milestones**. They recognize activity such as completing quizzes, answering questions correctly, studying topics, and reaching coding-practice milestones. Unlocked achievements are visually distinguished from those that are still in progress; some milestones grant virtual rewards.

![Achievements](screenshots/website-achievements.png)

### Help and administration

- **Help/support:** learners can send an anonymous report or suggestion. Available categories include website bugs, question errors, suggestions, and other issues. The form does not attach the learner's name, username, or email.
- **Admin panel:** an administrator can add learning topics, provide Russian and optional English titles and lesson text, add quiz questions with answer choices and a correct answer, and review anonymous messages in the inbox. Messages can be marked as read.

### Accounts, storage, privacy, and limitations

This version is a **local browser demo/prototype**, not a connected multi-user service. Registration and login are provided so that the interface can associate progress with a learner, but accounts, quiz results, Codins, and support messages are stored in the current browser. They are not automatically synchronized to a remote server or across devices. Email ownership is not verified. Use a separate demo password rather than a real or reused password, and do not enter sensitive personal information.

The app also includes display and comfort options such as pixel styling, monochrome/high-contrast presentation, reduced-motion support, and sound controls. Some narrated-lesson capabilities depend on the speech voices installed in the browser or operating system.

---

## 2. The Game — `INFOTALE_ The Game.html`

**INFOTALE: The Game** is a separate, self-contained educational mini-RPG. It follows **Byte Fin**, a dolphin with legs and a sword, as the character travels through different environments and fights black-star enemies. Players answer informatics questions to earn their turns in battle.

### Main menu and setup

The opening screen introduces the story and Byte Fin. Before starting, the player can select **All grades** or an individual grade from **3 to 11**. The game interface offers English, Russian, and Kazakh language choices.

![Game main menu](screenshots/game-menu.png)

### Informatics question system

The game contains a question bank of **88 multiple-choice questions** for Grades 3–11. Topics include computer devices and files, safe passwords and online safety, algorithms and flowcharts, Scratch, the Internet and networks, spreadsheets, binary numbers, Python, HTML, SQL, arrays, searching and sorting, data structures, recursion, algorithm complexity, and encryption.

At each step:

1. The game displays a question for the selected grade (or the combined pool when All grades is selected).
2. The player chooses one of four answers.
3. Both the question order and answer order are shuffled.
4. A correct answer gives Byte Fin a turn to choose a battle action. A wrong answer causes the enemy to attack automatically.

The HUD shows Byte Fin's health, sword damage, score, enemy health, and question/encounter progress.

![Game question screen](screenshots/game-question.png)

### Turn-based combat: Attack, Heal, and Upgrade

After a correct answer, the player chooses one of three actions:

- **Attack:** Byte Fin strikes the enemy with the sword. The initial damage is 25 and can be increased with upgrades.
- **Heal:** restores up to 25 HP, without exceeding the 100-HP maximum. The enemy does not get a counterattack during the healing action.
- **Upgrade:** increases sword damage by 10. The enemy can retaliate after an upgrade unless it has already been defeated.

If the player answers incorrectly, the enemy takes its turn instead. The player must balance attacking, healing, and improving damage to survive increasingly difficult encounters.

![Available combat actions](screenshots/game-actions.png)

### Battles, health, and enemy progression

A new run starts with **100 HP**, **25 sword damage**, and **0 score**. The first enemy has 80 HP. Enemy health and retaliation damage increase as the encounter count grows, so later fights become more challenging.

Defeating an enemy adds score and advances Byte Fin to the next encounter. The game cycles through stronger star variants, including Void Star, Red Star, Eye Star, Triple-Eye Star, and Star King. Health bars, combat text, and short visual effects communicate attacks, damage, healing, upgrades, and defeats.

![Byte Fin battling a star enemy](screenshots/game-battle.png)

### Animated travel and changing environments

After an enemy is defeated, Byte Fin moves onward before the next encounter begins. The travel screen animates the walking character, moving road markings, and a scrolling skyline. The environment is selected from a set of city, landscape, and dungeon scenes, including Neon Astana, Byte City, Pixel Almaty, Midnight District, Whispering Forest, Great Steppe, and Underground Dungeon.

![Byte Fin travelling through a city](screenshots/game-travel.png)

### Sound, animation, and result screen

The game uses browser-generated sound effects for events such as starting, answering correctly or incorrectly, attacking, healing, upgrading, taking damage, defeating an enemy, travelling, and quitting. Character effects animate attacks, hits, healing, upgrades, defeat, and movement between encounters.

The run ends when Byte Fin's HP reaches zero or the player chooses **Quit**. The result screen reports the outcome and run score and offers **Play Again** or **Main Menu**.

### Game flow and current behavior

The standalone game does not use the website's account or Codin system, and its run statistics are not saved to the website profile. The question deck is shuffled and reused when it runs out. **As currently implemented, the game does not automatically finish after every unique question has been answered**; a run continues through encounters until Byte Fin is defeated or the player quits.
