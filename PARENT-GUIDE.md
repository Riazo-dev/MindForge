# Mind Forge: Parent Guide

A practice game for **Grades 1–6** in math, science and reading (including social studies and class novels). It's built around Alberta's new K–6 curriculum and supports several children on one tablet. It works offline once installed, has no ads and no accounts, and sends no data anywhere. Everything is stored on the tablet.

---

## 1. Installing on the Samsung tablet

The app is a **Progressive Web App (PWA)**: a website that installs like a normal app. It gets its own icon, opens full-screen and works offline. To install it on the tablet, it has to be served from a web address once.

### Option A: GitHub Pages (free and permanent, about 10 minutes)
1. Create a free account at github.com.
2. Click **New repository**, name it `mindforge`, and make it **Public**.
3. Click **uploading an existing file**, drag in **everything inside the `MindForge` folder** (index.html, manifest.json, sw.js, the icons folder and this guide), then click **Commit**.
4. Go to **Settings → Pages**. Under "Branch" choose `main` and `/ (root)`, then click **Save**. After a minute you'll get an address like `https://YOURNAME.github.io/mindforge/`.
5. On the tablet, open that address in **Chrome** or **Samsung Internet**.
   - Chrome: ⋮ menu → **Add to Home screen → Install**
   - Samsung Internet: ☰ menu → **Add page to → Home screen** (or tap the install icon in the address bar)
6. Open it once from the new icon while online. After that it works without internet.

### Option B: Netlify Drop (quickest)
Go to `app.netlify.com/drop`, drag the `MindForge` folder onto the page, and sign up for a free account so the site isn't deleted. Then do step 5 above with the address it gives you.

### Option C: a real APK file (optional)
Once the app is hosted (A or B), go to **pwabuilder.com**, paste your address, choose **Package for stores → Android**, and download the package. Copy the `.apk` to the tablet and open it. Android will ask you to allow "Install unknown apps" for your file manager. This gives you a true Android app, but the home-screen install from Option A works just as well for home use.

### Updating the app itself
When you get a new version of the app, replace the files where it's hosted (keep your `packs` folder). On the tablet, close the app completely and open it again; you may need to do this twice. Progress and installed packs are kept.

---

## 1b. Several children, several families

- **Several children on one tablet:** tap the child's name at the top-left of the home screen, then **Add a child** (the parent PIN is needed). Each child has their own grade, coins, rewards, robot, settings and progress. The parent PIN and content packs are shared on the tablet.
- **Other families:** send them the same web address. Every tablet keeps its own children and progress, and nothing is shared between households. If a family wants their own packs (their kids' novels), they can either add packs on their tablet (Parent zone → Content), or host their own copy of the folder (free on GitHub Pages) with their own `packs` folder.
- Nightly mission sizes start at 10 questions per subject for Grade 1, 15 for Grade 2, 25 for Grade 3, 30 for Grade 4 and 50 for Grades 5–6. You can change them in Settings.

## 2. Nightly routine

- The home screen shows **three missions** (Math, Science, Reading), each **50 questions** by default. You can change this in Parent zone → Settings.
- Completing a mission with at least **70% correct** earns a mission bonus. Finishing **all three** in one day earns a big bonus plus a streak bonus that grows each day in a row (+10 per day, up to +200).
- Expect roughly **15–20 minutes per subject** for 50 questions. Reading takes the longest.

**Tip:** "Done" means 50 answered and 70%+ correct. If he rushes, he finishes but gets no bonus, so rushing doesn't pay.

---

## 3. How the scoring works (and why)

| Event | Coins |
|---|---|
| Correct answer | +10 (default) |
| Combo: 3 / 6 / 10 correct in a row | ×1.5 / ×2 / ×3 |
| Speed bonus: math facts answered in under 5 s | +5 |
| Wrong answer | −5 (default) |
| Fixing a missed question when it comes back | +5 |
| Each mission done at 70%+ | +100 |
| All three missions in one day | +250, plus the streak bonus |

**Design choices:**
- **Penalty is half the reward.** On a 4-choice question, a random guess *loses* coins on average (¼ × 10 − ¾ × 5 = −1.25), so guessing doesn't pay. Trying still feels worth it, because one correct answer outweighs two mistakes.
- **Coins never go below zero, and XP never goes down.** Coins can go up and down, but rank (XP) only climbs. A bad night never erases the sense of progress.
- **Combos** reward focus and consistency, which is what mental math needs.
- **Math answers are typed on a keypad, not picked**, so he has to actually compute, and he can't guess.
- **Wrong answers explain themselves.** The "Got it" button stays locked for about 2.5 seconds so he reads the explanation. The same question then **comes back 3–6 questions later**, which is how memorization sticks (spaced retrieval).
- **Adaptive math:** each math skill has 3 levels (Gr 4 review → Gr 5 core → Gr 5 stretch). Six correct in a row moves it up a level; repeated misses move it down. Weak skills are served more often automatically.
- **Mental math focus:** by default 40% of math questions are facts and mental math (times tables, division facts, mental + and −, ×/÷ by 10/100/1000, doubling). You can adjust this in Settings.

---

## 4. Rewards: suggestions

A full night (150 questions at about 80%) earns around **1,800–2,500 coins**. Starting prices (all editable in Parent zone → Rewards):

| Reward | Coins | About |
|---|---|---|
| Pick tonight's dessert | 1,500 | 1 night |
| 30 min extra game time | 2,500 | 1 night |
| Skip one chore | 3,000 | 1–2 nights |
| Choose Friday dinner | 4,000 | 2 nights |
| Stay up 30 min late (weekend) | 4,000 | 2 nights |
| Movie night pick + popcorn | 6,000 | 3 nights |
| $5 toward something he wants | 7,500 | 3–4 nights |
| Outing of his choice | 20,000 | ~2 weeks |

**What tends to work for 10-year-olds:**
- **Mix small and big rewards.** Small ones keep the daily loop exciting. A big one teaches him to save (the app gives a "Big Saver" badge for holding 10,000 coins).
- **Choices and privileges beat stuff:** picking dinner, a later bedtime, choosing the family movie, a one-on-one outing with a parent.
- **Experiences:** skating, trampoline park, a climbing gym, a trip to the Royal Tyrrell Museum or TELUS Spark, a game you play together.
- **Money and saving:** a coins-to-dollars rate (for example 1,500 coins = $1) ties into the Grade 5 financial-literacy outcomes.
- **Robot gear** (in-app paint colours and hats) is a cheap coin sink that keeps the app fun without costing you anything.
- **Redemptions need your PIN.** When he redeems a reward, the coins are held and it shows up in Parent zone → Approvals. Decline it and the coins are refunded.

---

## 5. Parent zone (⚙ on the home screen)

The first time you tap the gear, you create a 4-digit PIN.

- **Approvals:** approve or decline reward requests, and add or remove coins by hand (for example, a bonus for effort).
- **Progress:** a 14-day history per subject, accuracy by skill over the last 7 days and all time, current math level, and a "Needs attention" list of weak spots.
- **Settings:** questions per night, scoring, bonus threshold, mental-math share, speed bonus, sound, and which **math topics** are included (untick anything his class hasn't covered yet). You can also set each math topic's starting level.
- **Rewards:** edit the reward list and prices.
- **Backup:** download a backup file and restore it. **Progress lives only on the tablet**, so clearing Chrome's data or uninstalling the app erases it. Make a backup now and then.

---

## 5b. Focus mode (ADHD-friendly)

Parent zone → Settings → **🎯 Focus mode**, set per child:
- **Short rounds** (10 questions by default) instead of one long block. The header shows "Round 2: 4/10".
- **Brain breaks** between rounds: a 20-second movement challenge (frog jumps, wall push-ups, balloon breaths…).
- **Mystery chest** after each round with a surprise coin amount: small most of the time, sometimes big.
- **No coin loss** for wrong answers. Missed questions still come back for practice.
- **Calm screen** turns off confetti, bouncing and flashing.
- Correct answers move on automatically, so there's less tapping and less time for the mind to wander.
- **Read aloud** (🔊 on every question and passage, or automatic) helps when reading fatigue is the barrier and not the skill being practised.

Tips: keep the nightly total smaller at first and raise it once the routine sticks. Sit nearby for the first few nights. Praise effort out loud. Use the Progress tab to compare accuracy with focus mode on and off. Treat the app as one support among others; the child's teacher and doctor are the right people for an overall plan.

## 5b-2. Multi-step word problems (daily)

Every math mission now includes **one multi-step word problem every 5 questions** (10 in a 50-question mission). They're two- and three-step problems written for each grade: budgets and change, bus and ticket planning, rates, averages, fractions of a group, elapsed time, unit conversions, discounts and ratios. The explanation after each one shows the solution **step by step**. Change how often they appear (or turn them off with 0) in Parent zone → Settings → "one multi-step word problem every … questions". They're tracked as their own skill on the Report card and count toward "Multi-step problem solving".

## 5b-3. 🏆 Challenge track (optional 4th mission)

A gold **Challenge** card sits under the three daily missions. It's optional: it doesn't count toward the "all missions" bonus or the streak, so it never turns into a chore. Default length: 10 questions (5 for Grades 2–3, off for Grade 1).

What's in it, roughly:
- **About half contest-style puzzles:** work-backwards, mystery numbers, balance puzzles, tricky patterns, logic ordering, robot code, coin puzzles, calendar puzzles, magic squares, counting shapes, handshakes, age puzzles, fraction puzzles and ones-digit puzzles. The styles are similar to the Beaver Computing Challenge and CEMC problems.
- **About a third next-grade math preview.** Grade 6 gets a Grade 7 preview: integer × and ÷, proportions, two-step equations, probability and circles.
- **The rest is deeper reading:** passages from the next grade, with inference, theme and purpose questions.

Scoring: correct answers earn ×1.5 coins (combos still apply), wrong answers never cost coins, and finishing the mission at 50%+ correct pays a 150-coin bonus (all adjustable in Settings). Because it's above grade level, **60–75% correct is a strong result**. The Report card shows Challenge as its own subject, and each puzzle type gets its own row in the skills table, so you can see which kinds of thinking click.

## 5c. Weekly report card and level tuning

**Parent zone → 📊 Report card** (it's the first tab). Use ◀ ▶ to move between weeks, and **Print / save PDF** to keep a copy or share it with a teacher. The report shows:
- **Summary:** days practised, questions answered, first-try accuracy compared with last week, strongest areas, areas to focus on, and how often he fixed a missed question when it came back.
- **Subject cards:** accuracy, ▲▼ change from last week, typical time per question, and missions completed.
- **8-week trend chart** for each subject.
- **Skills this week:** each skill rated ★ Mastered (90%+), ● Proficient (80–89%), ◐ Developing (65–79%) or ▲ Needs focus (under 65%). A skill needs 15+ answers to get a rating.
- **Reading by question type:** inference, theme, author's purpose, main idea and so on.
- **Habits and skills for enriched programs:** fact fluency, grade-level mastery, deep reading, multi-step problem solving, consistency and learning from mistakes, each against a target. These are practice indicators, not predictions or admission scores.

**Accuracy is measured on first tries.** Getting a missed question right when it comes back is tracked separately, as memory.

**Level tuning** is set to **Weekly review** by default. Levels stay fixed during play, so weeks can be compared fairly. The Report card suggests changes only when a skill has enough evidence: 30+ answers in the last 2 weeks (you can change this number in Settings), and no change to that skill in the last 2 weeks. Suggestions can be:
- move a math skill up or down a level (Review, Core, Stretch);
- practise a weak skill more often;
- show a mastered skill less often;
- build speed on facts he gets right but slowly.

Tap **Apply** or **Not now**. Every applied change goes into **Changes made**, which shows accuracy before and since, and has an **Undo** button. That's how you tell whether a change helped. A good rhythm: look at the report every Sunday, apply at most two or three changes, and let them run for two weeks.

## 6. Adding your own content (content packs)

A **content pack** is a small text file of questions. It can be a set of questions about a class novel, extra social studies, or a new science topic. You can add packs without touching any code.

### The pack format
```
TITLE: Charlotte's Web, Chapters 1-3
SUBJECT: reading          (or: science)
CATEGORY: book            (book, social or ela)
GRADE: 5            (or a range like 4-6, or any)
ORDERED: yes        (chapters unlock one at a time)

== GROUP: Chapter 1
Q: Why does Fern run outside before breakfast?
A: Her father is going to kill the runt pig.
W: She wants to feed the chickens | She is late for school | She lost her shoes
E: Fern finds out the runt will be killed and rushes to save him.

== PASSAGE: A Short Passage Title | Information text
Paragraph one of the passage.

Paragraph two (a blank line starts a new paragraph).

Q: What is the main idea?
A: the right answer
W: wrong 1 | wrong 2 | wrong 3
E: shown after a mistake
```
- `Q:` is the question, `A:` the right answer, and `W:` the wrong answers separated by `|`. `E:` (the explanation) and `T:` (a skill label such as Inference) are optional.
- `== GROUP:` is a set of questions with no passage, which suits book checks by chapter.
- `== PASSAGE:` shows the text beside its questions.
- `packs/TEMPLATE.txt` in the app folder is a full example.

### Way 1: paste it on the tablet (easiest)
Parent zone → **📦 Content** → paste the pack text → **Add pasted pack**. You can also tap **Choose file** to pick a `.txt` file. If something is missing, the app tells you which line. Adding a pack with the same title again replaces the old one.

### Way 2: put it on your website (updates arrive automatically)
1. Upload the pack file into the `packs` folder where the app is hosted, for example `packs/charlottes-web-1-3.txt`.
2. Add its file name to `packs/index.json`:
   ```
   { "packs": ["charlottes-web-1-3.txt", "rocks-and-minerals.txt"] }
   ```
3. The next time the app opens with internet, it picks up new and changed packs. It removes packs you take off the list, and works offline after that.

### Class novels and spoilers
For a book pack with `ORDERED: yes` (like the built-in **Harry Potter and the Philosopher's Stone** pack, 17 chapters, 88 questions), choose **"has read up to"** in Parent zone → Content. Only those chapters are asked about, so nothing gets spoiled. Move it forward as he reads. Each child has their own setting.

### Getting packs written
Ask Claude something like: *"Write a Mind Forge content pack for chapters 4–6 of [book], 8 questions per chapter, mixing detail, inference, vocabulary and character questions."* If the novel is less well known, include the teacher's chapter summaries or study guide so the questions match what he's actually reading. Packs ask questions about a book; they don't copy its text. The copy of the book is still what he reads.

### Controlling the mix
Parent zone → Content → **Reading mix** sets how often language arts passages, social studies and class-novel sets come up. Set any of them to 0 to switch it off. Turn off a single pack with its checkbox.

---

## 7. Grade levels

Each child's grade (Parent zone → Settings) controls:
- **Math:** skills for that grade. Grade 1 has facts to 20, counting, tens and ones, clocks, shapes, patterns and story problems. Grade 6 adds integers, fraction × whole number, area and volume, rates and percent, decimals, and expressions. Each skill still adapts within the grade (review, core, stretch).
- **Science:** the topics for that grade.
- **Reading:** passages at or near that grade. Grades 1–2 get rhyming, sounds, opposites and sentence questions instead of the Grade 3+ vocabulary work.
- **Social studies:** that grade's topics. Grade 1 covers communities and symbols, Grade 2 Canada, Grade 3 Alberta, Grade 4 New France to Confederation, Grade 5 ancient civilizations and Grade 6 democracy.

**Content depth:** Grade 5 has the most built-in content. Math never runs out in any grade. For Grades 1–4 and 6, science and reading have a starter set (about 28–34 science questions and 3 language-arts and 2–3 social-studies passages per grade), so they'll repeat sooner. Add packs to grow them.

## 8. What's covered (Grade 5 detail) (Alberta Grade 5)

**Math:** times tables to 12 (up to 15 at the top level), division facts, mental addition and subtraction, ×/÷ by 10/100/1000, doubling and halving, place value and rounding to 1,000,000, multi-digit addition and subtraction, multiplication (2-digit × 2-digit, 3-digit × 2-digit), long division with remainders, order of operations, factors, multiples, primes and divisibility, fractions (equivalent fractions, adding and subtracting like denominators, improper fractions to mixed numbers, comparing), decimals to thousandths, percent / fraction / decimal / ratio equivalence, solving for an unknown, arithmetic patterns, area and perimeter, coordinate grids, angles, triangles and symmetry, mean / mode / range, money and budgeting, multi-step word problems.

**Science:** 114 questions across the 8 Grade 5 topics: the particle model and states of matter; forces in water and air (buoyancy, lift, drag); renewable and non-renewable energy; weather, climate and farming; internal body systems; the Sun, Moon, stars and planets; design process and coding; controlled experiments, evidence, bias and ethics. Missed questions come back sooner, and seen questions sometimes return as true/false.

**Social studies reading:** 10 original passages for Alberta's Grade 5 social studies (ancient civilizations, which became required in Grades 4–6 in 2026/27): Mesopotamia, Egypt and the Nile, Hammurabi's laws, the Silk Road, Qin China, the Indus Valley, Rome's rise and fall, the Maya, the Inca, and thinking like a historian (sources, bias, informed citizenship). Each has 5 questions. The topics cover how environment shaped each civilization, trade and taxes, rulers and social classes, and legacies.

**Reading:** 16 original passages (information texts, realistic fiction, a fable, a biography, a persuasive letter, a procedural text and a poem), each with 5 comprehension questions: main idea, details, inference, vocabulary in context, sequence, cause and effect, text structure, author's purpose, character, theme, and fact vs. opinion. These are mixed with endless short questions on vocabulary, prefixes and suffixes, figurative language and idioms, grammar and homophones, and fact vs. opinion.

Science and reading content will start repeating after a few weeks. Repetition helps memorization, and content packs (section 6) keep things fresh.
