# ZIDDD

**Learn. Practice. Repeat.**

Ziddd is a mobile coding companion for students and developers preparing for technical interviews. It connects daily LeetCode practice with short DSA lessons, coding exercises, reminders and revision.

The aim is simple. When you have 30 minutes to study, you should be able to open Ziddd, choose a useful problem and leave with a clear idea of what to review next.

**Android · React Native · Expo · TypeScript · In development**

[Get started](#get-started) · [Design gallery](#design-gallery) · [Feature guide](#feature-guide) · [Progress and streaks](#progress-and-streaks) · [Run locally](#run-locally) · [Troubleshooting](#troubleshooting) · [Screen index](#screen-index)

## Why Ziddd exists

Choosing a problem, finding a useful explanation and remembering a mistake are three different parts of learning to code. A student might solve a problem on a laptop, keep a note on a phone and forget to revisit it before an interview.

Ziddd brings those steps into a daily routine. Pick a problem, try it independently, ask for a hint if needed, record the mistake and revisit it later. The same routine works for a five-minute break between classes or a longer mock interview.

## Project status

This guide covers the Android development builds and the 48-screen product design. Screen names can vary across builds. The table distinguishes the parts demonstrated in the app from the intended behavior of the redesign. Check the feature status against the version installed on your phone.

| Status | What it covers |
|---|---|
| **Shown in development builds** | Today, coding profile statistics, problem filters, sharing, focus controls, a study planner, DSA lessons, quizzes, the coding editor, tutor handoff, interview preparation and profile settings |
| **Depends on services or permissions** | Live profile refresh, individual accepted submissions, remote code execution, contest data, external assistants and notification delivery |
| **Design targets to verify in your build** | Complete NeetCode 150 mapping, priority queue behavior, automatic daily accent rotation, streak reconciliation, spaced review intervals and full mock scoring |
| **Future work** | Native distraction blocking, persistent alarms, dependable closed-app progress checks and on-device language models |

## Design gallery

Each panel shows six proposed screens. The names, dates, results and progress figures are sample data. The installed app may look different. Expand a section to view its designs, or use the [screen index](#screen-index) to find a screen by number.

<details open>
<summary><strong>01–06 · Start and Today</strong></summary>

![Ziddd design previews for screens 01–06 · Start and Today](docs/ziddd/01.webp)

</details>

<details>
<summary><strong>07–12 · Practice and problem flow</strong></summary>

![Ziddd design previews for screens 07–12 · Practice and problem flow](docs/ziddd/02.webp)

</details>

<details>
<summary><strong>13–18 · Learn and algorithm visualizers</strong></summary>

![Ziddd design previews for screens 13–18 · Learn and algorithm visualizers](docs/ziddd/03.webp)

</details>

<details>
<summary><strong>19–24 · Coding Playground and Mentor</strong></summary>

![Ziddd design previews for screens 19–24 · Coding Playground and Mentor](docs/ziddd/04.webp)

</details>

<details>
<summary><strong>25–30 · Revision and micro practice</strong></summary>

![Ziddd design previews for screens 25–30 · Revision and micro practice](docs/ziddd/05.webp)

</details>

<details>
<summary><strong>31–36 · Interviews and contests</strong></summary>

![Ziddd design previews for screens 31–36 · Interviews and contests](docs/ziddd/06.webp)

</details>

<details>
<summary><strong>37–42 · Ziddi Mode, planning and focus</strong></summary>

![Ziddd design previews for screens 37–42 · Ziddi Mode, planning and focus](docs/ziddd/07.webp)

</details>

<details>
<summary><strong>43–48 · Profile, analytics and settings</strong></summary>

![Ziddd design previews for screens 43–48 · Profile, analytics and settings](docs/ziddd/08.webp)

</details>

## Get started

### First launch

1. Tap **Get started**. Choose **Internship prep**, **DSA**, **Interview readiness** or a combination.
2. Choose a level and a daily target. One problem a day is a practical starting point.
3. Select a programming language, preferred explanation language, daily study time and topics. You can change these later in **Profile → Settings**.
4. Optionally enter a LeetCode username or public profile link. Review the returned profile and last update time. If you skip this step, you can still use local study tools.
5. Open **Today**. Pick the recommended problem or open **Practice** to choose your own.
6. For reminders, open the bell or **Profile → Study Reminders**. Select your times, allow notifications and send a one-minute test.

### Find a feature

| If you want to… | Open |
|---|---|
| Start today's problem | **Today → Solve Now** or **Open on LeetCode** |
| Pick a topic or difficulty | **Practice → Problems → Filters** |
| Choose the next few problems yourself | **Practice → My Queue** or **Practice Queue** |
| Work through interview problems | **Practice → NeetCode 150** |
| Write and test a program | **Practice → Coding Playground** |
| Understand an algorithm visually | **Learn → Algorithm Visualizer** |
| Get help without seeing the full answer | **Problem Detail → Get a hint** |
| Revisit a mistake | **Learn → Revision → Mistakes** or **Practice → Review** |
| Find a timed assessment or contest | **Interview → Mock Coding** or **Contests** |
| Schedule a study block | **Today → Planner → Add Task** |
| Set an evening reminder | **Today → Bell → Ziddi Mode** |
| Change the app's appearance | **Profile → Settings → Appearance** |
| Back up your work | **Profile → Data & Accessibility → Export** |

### Try a 30-minute session

| Time | Action | What you should leave with |
|---|---|---|
| 0–3 min | Choose an Arrays question in **Practice**. Read the examples and restate the task. | A clear input and expected output |
| 3–18 min | Start **Focus**. Write a first attempt in the editor or open the linked problem on your laptop. | A solution you can explain |
| 18–23 min | Test duplicates, empty input where permitted and one unusual case. Ask for a single hint if stuck. | A working example or a specific error |
| 23–27 min | Record what failed in **Mistake Book**. | A note in your own words |
| 27–30 min | Mark the problem for review and select tomorrow's topic. | A concrete next session |

## Feature guide

### 1. Today and daily goals

**Today** brings together the current coding streak, problems solved, daily target, recommendation, due reviews and recent activity. Tap a day or open the daily schedule to inspect its tasks. Use **Add** to create a task, habit or study block.

The recommended problem card shows the title, difficulty and topic. **Solve Now** opens the problem. **Change** requests another suggestion. **Get a hint** keeps the current problem in context. After completing the goal, use **Next problem** for extra practice or **Review tomorrow** to revisit the approach.

Keep these numbers separate. Someone with **96 solved overall** and **1/3 today** has completed one of today's three problems. Their lifetime total tells you nothing about the remaining two.

### 2. Practice, filters and priority queue

Open **Practice** and search by problem number, title or topic. Use **Filters** to narrow the list by difficulty, topic, availability or completion status. Use a bookmark to save a problem without adding it to today's target.

**To create a personal practice plan**

1. Open a problem and select **Add to Queue** or its priority flag.
2. Open **Practice Queue**, move the most important question to the top and set a date if needed.
3. Choose **Begin Practice**. Reorder or remove entries when your plan changes.

The intended recommendation order is your highest-priority eligible question, then an eligible NeetCode 150 problem, then another matching LeetCode problem. With no personal queue, the app can pick from eligible questions. A strict collection filter should stay within that collection.

**Already solved a recommendation?** Check the connected account and refresh or import individual solved IDs. A profile total cannot reveal which specific questions you solved. If history is partial, previously solved problems may appear again. Use local completion tracking where available.

**Daily Challenge** means the official platform problem for that challenge window. **Your pick** is a personal recommendation. Solving a different Easy problem may meet a personal practice goal while leaving the official challenge open.

### 3. NeetCode 150 and problem sharing

The planned **NeetCode 150** view organizes high-priority interview questions into 18 topics. Open a topic to see its questions, progress and bookmarks. Enable **NeetCode 150 Only** to restrict recommendations to this collection where supported.

| Topic | Problems | Topic | Problems |
|---|---:|---|---:|
| Arrays & Hashing | 9 | Heap / Priority Queue | 7 |
| Two Pointers | 5 | Graphs | 13 |
| Sliding Window | 6 | Advanced Graphs | 6 |
| Binary Search | 7 | 1-D Dynamic Programming | 12 |
| Linked List | 11 | 2-D Dynamic Programming | 11 |
| Stack | 6 | Greedy | 8 |
| Trees | 15 | Intervals | 6 |
| Tries | 3 | Bit Manipulation | 7 |
| Backtracking | 10 | Math & Geometry | 8 |

The totals above describe the target collection. Only matching problem IDs should contribute to your progress. For example, completing the same problem on two platforms should count once toward the 150.

On a mapped problem, choose **Open on LeetCode** or **Solve on NeetCode**. If LeetCode requires Premium, check whether the alternate platform offers an accessible version. Access is determined by each provider.

For example, compare [Meeting Rooms on LeetCode](https://leetcode.com/problems/meeting-rooms/) with [Meeting Rooms on NeetCode](https://neetcode.io/problems/meeting-schedule/question).

To share a problem, tap **Share**, review the title and links, select WhatsApp or another app, choose a recipient and send. Use **Copy link** if the destination app is unavailable. Opening or sharing a question does not complete it.

### 4. Learn DSA and visualize algorithms

Open **Learn → DSA Roadmap**. Expand a topic, read the concept, follow the example, check complexity and try an exercise. **Continue Learning** returns to your recent lesson.

| Curriculum stage | Topics in the 24-topic roadmap |
|---|---|
| Foundations | Programming fundamentals, time and space complexity, arrays, strings, hashing |
| Searching and patterns | Sorting, searching, two pointers, sliding window |
| Data structures | Linked lists, stacks, queues, trees, binary search trees, heaps, tries |
| Problem-solving techniques | Recursion, backtracking, graphs, greedy algorithms, dynamic programming |
| Advanced practice | Bit manipulation, disjoint set, advanced algorithms |

**Algorithm Visualizer** lets you inspect how an algorithm changes its data. Choose an algorithm, edit the example input and use **Play**, **Pause**, **Previous**, **Next**, **Speed** or **Reset** where available.

- **Binary search.** Enter the sorted values `2, 4, 7, 9, 11, 15, 20` and target `11`. Follow the low, middle and high pointers. The expected zero-based index is `4`.
- **Breadth-first search.** Start at node `0` on edges `0–1, 0–2, 1–3`. Watch the queue change as each node is visited. With neighbors processed in ascending order, the traversal is `0, 1, 2, 3`.
- **Sorting.** Enter a short list and pause just before a comparison. Predict the next swap, then press **Next**.

Use **Quick Exercises** for short practice. Identify an algorithm, predict output, find a bug, estimate complexity, recognize a pattern or recall a flashcard. Read the explanation after answering and save confusing items for review.

### 5. Coding Playground

The playground combines a mobile editor, saved drafts, custom input and test cases. The design covers Python, Java, C, C++, JavaScript and TypeScript. The available language menu and executable runtimes depend on the installed build and runner.

1. Open **Practice → Coding Playground**.
2. Select a language and choose **Create Program**, or reopen a recent draft.
3. Enter the program. Use the editor controls to undo, redo, copy, save or share.
4. Open **Custom Input** for standard input. Enter only the values the program expects.
5. Tap **Run** if an execution service is configured. Inspect **Output**, **Test Cases** and any compiler or runtime messages.
6. Compare actual and expected output. Save a failing example to **Mistake Book**.

**Try this Python example**

```python
numbers = list(map(int, input().split()))
print(sum(numbers))
```

| Custom input | Expected output |
|---|---|
| `2 7 11 15` | `35` |
| `-3 0 3` | `0` |

The examples show expected results. Entering an expected output does not run the program. A passing sample test also does not prove a LeetCode submission was accepted. Submit on the official platform for that result.

If you see **Runner Status** or **No sandboxed runner is configured**, save the draft and use an external coding environment. A remote runner may receive your code and test input. Remove credentials and private data before running or sharing.

### 6. Mentor, ChatGPT and Gemini

Open a problem and tap **Get a hint**. Start with the smallest prompt that helps you move forward.

| Option | Use it when |
|---|---|
| Understand Problem | You need the input, output or constraints explained |
| Hints | You want one observation at a time |
| Dry Run | You want to trace an example by hand |
| Code Review | You want to examine your approach or a failing case |
| Complexity | You want to understand the time and memory cost |

The built-in mentor uses guided, rule-based assistance. Its coverage varies by problem. To ask an external assistant, select **ChatGPT** or **Gemini**, choose the teaching and coding languages, then review the prompt. Include code or notes only if you want to share them. Tap **Copy & Open** and paste the text into the external chat if needed.

Example request for a learner who wants to avoid spoilers:

> Explain the input and output in Hinglish using one small example. Ask me which information I should remember while scanning the array. Give one hint and wait for my attempt.

Follow the rules of any active contest or assessment. Save solution assistance for permitted practice or post-contest review.

### 7. Revision and Mistake Book

**Revision** helps you practise recalling an approach before looking at the answer.

1. Open **Learn → Revision → Due Today**.
2. Choose a topic. Recall the approach, one edge case and the complexity.
3. Tap **Reveal Note**, compare your reasoning and rate your recall.
4. Check the next review date. The suggested starting intervals are **Again** later today, **Hard** tomorrow, **Good** in three days and **Easy** in seven days. Your build may adjust these intervals.

**Mistake Book** stores a specific lesson from each failed attempt. Open **Add Mistake**, enter the title and category, describe the original approach, add a failing input and record the corrected idea. Include a code snippet if it helps.

| Example entry | Note |
|---|---|
| Problem | Two Sum |
| Category | Missed edge case |
| Failing input | `nums = [3, 3]`, `target = 6` |
| What went wrong | I reused the current index. |
| What to remember | Look for the complement before storing the current index. |
| Review question | Why does the order of lookup and insertion matter? |

### 8. Interview preparation and contests

Open **Interview → Your Prep Plan**. Choose a target role, interview date and daily availability. Review the proposed weeks, open a subject and schedule a practice block. Revisit the plan as your available time changes.

| Tool | How to use it |
|---|---|
| Subject Prep | Select SQL, DBMS, operating systems, networks, OOP or system design. Switch between lessons, mock questions and notes. |
| Mock Coding | Choose a duration, work through the numbered questions, test your attempts and submit the mock. Review missed questions afterward. |
| Mock Interview | Practise explaining a project, discussing design decisions or answering behavioral questions where available. |
| Readiness Check | Inspect topic coverage, independent solves, revision and assessments. Use the weakest area to plan your next session. |
| Review & Analysis | Open an attempt, compare time spent and results, then add missed topics to a retry plan. |

Mock durations in the design are 20, 30, 45, 60 and 90 minutes. **Readiness is a preparation indicator.** It cannot predict a hiring decision.

For weekly and biweekly events, open **Contests** from Interview or Practice. Check the date and local time, then use **Register** to finish registration on the official site. Add the event to your planner and choose reminders, such as one day, one hour or ten minutes before the start. If a schedule is unavailable, check the [LeetCode contest calendar](https://leetcode.com/contest/) and add the event manually.

Opening a registration link is separate from registering. After the contest ends, revisit the questions you missed and record what slowed you down.

### 9. Planner, Ziddi Mode and Focus

These tools serve different purposes. **Planner** decides when to study, **Ziddi Mode** provides reminders and **Focus** tracks a study session.

#### Planner and habits

Open **Today → Planner**. Add a task, study block or recurring habit. Choose a date, duration and optional reminder. Use **Checklist** for daily tasks, **Timeline** for the order of the day, **Timetable** for recurring classes and **Calendar** for a particular date.

A completed planner task records your checklist progress. It does not verify a coding submission.

#### Set an evening reminder

1. Open the **bell** on Today or go to **Profile → Study Reminders**.
2. Enable **Ziddi Mode** or **Evening reminders**. Select the available times, goal and rest days.
3. Grant notification permission and save. Use **Send a test reminder in 1 minute** to check your phone.
4. Tap a reminder to open the problem, refresh progress or plan the next session.

| Example time | Suggested action |
|---|---|
| 10:00 PM | Open today's question |
| 10:30 PM | Start a short focused attempt |
| 11:00 PM | Choose a shorter eligible problem if the goal permits |
| 11:30 PM | Finish the current task or plan a morning session |

**Morning recovery** lets you reschedule a missed task where available. Check the original challenge deadline first. A morning session can help you keep practising, but it cannot guarantee credit for an expired challenge.

**If you solve on a laptop**, reopen Ziddd on your phone and let it refresh. A previously scheduled local alert may still arrive while the app is closed. In Android Expo Go, local notifications are available, but remote push and background execution have restrictions. The intended behavior is to cancel remaining reminders for a goal once completion is confirmed. See [Expo Notifications](https://docs.expo.dev/versions/latest/sdk/notifications/) and [Expo TaskManager](https://docs.expo.dev/versions/latest/sdk/task-manager/).

#### Start a focus session

Choose **Today → Focus**, select a duration and link a problem or task. Tap **Start Focus Session**. Pause or resume as needed, then stop and review your recorded time. A completed timer measures study time, not whether a problem was solved. Device-wide app blocking and an unbreakable phone lock are outside the current Expo Go experience.

### 10. Profile, analytics and settings

- **Connected accounts** — Review the saved account name, last successful update and available statistics. If totals look wrong, verify the account before importing data.
- **Progress Analytics** — Choose a date range. Explore activity, problems by difficulty, focus time, topic progress and recall accuracy where data exists.
- **Achievements** — Inspect your level, XP, badges and streak milestones. Check the criteria for the next milestone.
- **Resource Hub** — Open a learning resource in your browser. Return to Ziddd to save a note or schedule practice.
- **Appearance** — Choose Light, Dark or System. Where Daily Accent is enabled, colors rotate by local weekday. Choose Fixed to keep a favorite color.
- **Accessibility** — Adjust text size, reduced motion and haptic feedback. Choose a content language supported by your build. The mentor's explanation language can be selected separately.

| Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|---|---|---|---|---|---|---|
| Mint | Blue | Lavender | Aqua | Rose | Apricot | Gold |

## Progress and streaks

These are the intended counting rules. They help explain why two counters can show different values.

| Metric | What counts |
|---|---|
| Daily coding goal | Distinct qualifying problems completed in the selected day or goal window |
| Ziddd coding streak | Consecutive local dates with at least one qualifying solve |
| Provider total | The lifetime count returned for the connected account |
| Official Daily Challenge | The specific problem completed within the provider's challenge window |
| NeetCode 150 progress | Unique completed problems that match entries in the collection |
| Revision | Recall sessions and ratings recorded for previously studied problems |
| Focus | Time recorded in study sessions |

For example, your first solve on Monday starts a one-day streak, even if your target is three problems. Two more solves that day complete the target. A qualifying solve on Tuesday extends the streak to two days. Refreshing the same acceptance should never add another day.

**Verified**, **self-reported** and **pending** have different meanings. A verified solve has matching provider evidence. A self-reported solve is a local record. Pending means Ziddd does not yet have enough information. A missing submission in a partial history is insufficient evidence that a problem was never solved.

## Data, privacy and backups

Ziddd is designed to keep drafts, notes, preferences, personal practice records and schedules on the device. Available offline content depends on what the build includes or has already saved.

| Activity | Connectivity and data |
|---|---|
| Read saved notes and edit drafts | Local storage can support offline use |
| Refresh profile or contest details | Requires a network connection and provider access |
| Run a program remotely | Sends source code and test input to a configured execution service |
| Use an external tutor | Review what you copy or share before sending it to another service |
| Share a question | Review the outgoing message, links and recipient |

**Before clearing app data, reinstalling or changing devices**, open **Profile → Backup & Data Control** or **Data & Accessibility**. Choose **Export JSON**, save the file somewhere private and verify that it contains the records you need. Use **Import JSON** with a compatible backup. Review any merge or replacement warning and make a fresh backup first.

Treat backups as private. They may include code drafts, usernames, personal notes and schedules. A connected coding profile is not a backup of your local work. This guide describes product behavior and is not a substitute for a release-specific privacy policy.

## Run locally

This section is for developers with the **Ziddd source repository**. The README and design boards alone cannot launch the application. The commands below describe the npm-based Expo Go development workflow. Check the actual repository for pinned versions, lockfiles and available scripts.

### Requirements

- Node.js compatible with the project's Expo SDK and the package manager used by the repository.
- An Android phone with a compatible Expo Go version, or a configured Android emulator.
- Access to the source folder containing `package.json`.
- Network access for dependency installation and any enabled external integrations.

### Start the development server

From the project root, use the matching package manager. For an npm project with a current `package-lock.json`, run the following commands.

```bash
npm ci
npx expo start --go
```

For an npm project without a lockfile, use `npm install` instead of `npm ci`. If the repository uses Yarn or pnpm, use its corresponding install command and keep a single lockfile.

Connect the phone and computer to the same network, open Expo Go and scan the QR code. If the server has stale cached code, restart it with the cache cleared.

```bash
npx expo start --go --clear
```

### Stack and responsibilities

| Technology | Role in the project design |
|---|---|
| React Native and Expo | Android application and development workflow |
| TypeScript | Application logic, typed data and component contracts |
| Expo Router | Tabs, detail screens and navigation |
| SQLite | Persistent local records and study history |
| Zustand | Shared application state |
| Reanimated and Worklets | Animated tabs, progress indicators and transitions |
| Expo Notifications | Supported local reminders |
| External integrations | Coding statistics, problem links, contest schedules and isolated execution where configured |

Use provider access approved for your deployment. Keep private service credentials on the server. Do not place secrets in the mobile bundle, public Expo variables, logs or Git. Verify the runner configuration before enabling **Run**. No private endpoint, API key or environment variable name is assumed here.

### Development checks

```bash
npm run
npx expo install --check
npx expo-doctor@latest
npx expo export --platform android
```

The first command lists the scripts defined by the project. Run the available type-check, lint and test scripts. Android export checks JavaScript bundling. An installable Android release needs its own build and signing process. Test real navigation, notifications and service calls on a device before publishing.

See the [Expo CLI reference](https://docs.expo.dev/more/expo-cli/) for command options.

## Troubleshooting

| Symptom | What to check |
|---|---|
| Back does nothing or reports `GO_BACK` | Reproduce from a tab, a detail page and a cold notification launch. Check navigation history before popping. For a detail page entered directly, provide a valid parent destination. |
| A red screen mentions `motionDuration` | Inspect the tab bar's animated styles. Compute the duration before entering a worklet, or ensure the helper and its dependencies are safe on the UI runtime. See [Worklets troubleshooting](https://docs.swmansion.com/react-native-worklets/docs/guides/troubleshooting/). |
| A remote push warning appears in Expo Go | Test local reminders separately. The warning alone does not establish whether a local alert was delivered. |
| Notification channel creation fails | Check Android permission and channel settings, the installed Expo package versions and the channel configuration. Test a minimal valid channel, then check actual delivery on the phone. |
| Profile is saved but statistics are missing | Check the account, connectivity, provider access and last successful sync. Import supported history if needed. |
| The goal reads 1/1 but the streak reads zero | Compare the qualifying event, active account and local date. Check whether the dashboard and streak use the same completion record. |
| An accepted problem is recommended again | Check the individual problem ID or slug against the imported history. Confirm whether you opened Revision or a new recommendation. |
| Run stays on Running | Save the draft. Check service availability, language support and request timeout. Developers should ensure every request reaches success, error, cancellation or timeout. |
| An edit or setting disappears after restart | Check whether the save completed, which profile is active and whether local storage was cleared. Export a backup before attempting repairs. |

## Screen index

The design organizes 48 screen states into eight groups. Some states can share one component or appear as a sheet inside another screen. Numbers refer to design order.

| Area | Screens |
|---|---|
| Start and Today | **01** Welcome · **02** Goals · **03** Preferences · **04** Connect LeetCode · **05** Today Dashboard · **06** Today Detail |
| Practice | **07** Practice Hub · **08** Problem Detail · **09** NeetCode 150 · **10** Category List · **11** Practice Queue · **12** Completion & Import |
| Learn | **13** Learn Hub · **14** Roadmap · **15** Lesson · **16** Visualizer Library · **17** Binary Search · **18** Graph BFS |
| Playground and Mentor | **19** Playground Home · **20** Editor · **21** Run & Test Cases · **22** Mentor Hub · **23** Progressive Tutor · **24** External AI Tutor |
| Revision | **25** Revision Dashboard · **26** Review Session · **27** Mistake Book · **28** Add Mistake · **29** Quick Exercises · **30** Quiz |
| Interview | **31** Interview Hub · **32** Personalized Plan · **33** Subject Prep · **34** Timed Mock · **35** Contest Hub · **36** Performance Review |
| Discipline | **37** Planner · **38** Calendar & Habits · **39** Ziddi Mode · **40** Reminder Actions · **41** Focus Setup · **42** Active Focus |
| Profile | **43** Profile · **44** Progress Analytics · **45** Achievements · **46** Resources · **47** Settings · **48** Data & Accessibility |

## Learning resources

| Goal | Resources |
|---|---|
| Practise problems | [LeetCode](https://leetcode.com/) · [NeetCode 150](https://neetcode.io/practice/practice/neetcode150) · [HackerRank](https://www.hackerrank.com/) |
| Learn algorithms | [Take U Forward](https://takeuforward.org/) · [VisuAlgo](https://visualgo.net/en) · [CP-Algorithms](https://cp-algorithms.com/) |
| Prepare for interviews | [InterviewBit](https://www.interviewbit.com/) · [GeeksforGeeks](https://www.geeksforgeeks.org/) · [roadmap.sh](https://roadmap.sh/) |
| Try competitive programming | [Codeforces](https://codeforces.com/) · [CodeChef](https://www.codechef.com/) |

Ziddd is an independent project. Third-party names, content, account access and subscription requirements belong to the respective providers. Linking a resource does not imply an endorsement or partnership.

## Report an issue

Include the app build, device model, Android version, steps to reproduce, expected result and actual result. For a reminder issue, include the local time, time zone and whether the app was open. For a coding issue, include a small non-sensitive example and the selected language. Redact usernames, credentials and private code from logs and screenshots.

---

**Project by Ayush Ranjan** · [Back to top](#ziddd)
