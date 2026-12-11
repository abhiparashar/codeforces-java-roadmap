# Codeforces Roadmap: Newbie → Expert (Java, 24 months)

Goal: reach **Expert (rating 1600+)** by about month 14–16, then use the remaining time to get **stable at 1700–1900**.

Time needed: about **10–12 hours a week** (1.5 hours on weekdays, plus a contest on the weekend).

Aiming for a quant or SWE role at an HFT firm? Run the companion track in parallel: **[hft-quant-prep](https://github.com/abhiparashar/hft-quant-prep)**, a 12-month mental math + probability plan.

---

## 0. How to use this guide

- Work through the phases **in order**. Don't skip ahead because a topic sounds cool.
- Each phase has: **what to learn → where to learn it → problems to solve → exit test**.
- Tick `[ ]` → `[x]` when you solve a problem. Keep this file as your progress log.
- Only move to the next phase when you pass the **exit test**, not just when the calendar says so.

### Codeforces ranks (so you know where you are)

| Rating | Rank | Color |
|---|---|---|
| below 1200 | Newbie | Gray |
| 1200–1399 | Pupil | Green |
| 1400–1599 | Specialist | Cyan |
| **1600–1899** | **Expert** | **Blue** |
| 1900–2099 | Candidate Master | Purple |

### Words you will see everywhere

| Word | Meaning |
|---|---|
| Div 1 / 2 / 3 / 4 | Contest levels. Div 4 is easiest, Div 3 is easy, Div 2 is medium. Start with Div 4 and Div 3. |
| Problem A, B, C… | Problems inside a contest, easiest first |
| Rating of a problem (800, 1200…) | How hard the problem is. 800 is the easiest. |
| Editorial | The official solution explanation, posted after the contest |
| Upsolving | Solving the contest problems you could not solve, after the contest ends |
| Virtual contest | Replaying an old contest as if it were live, with a timer |
| TLE / WA / RE / MLE | Time Limit Exceeded / Wrong Answer / Runtime Error / Memory Limit Exceeded |
| Big-O | A way to estimate how slow your code gets as the input grows |
| Hack | Another user finds an input that breaks your solution |

---

## 1. The daily and weekly routine

| Day | What to do | Time |
|---|---|---|
| Mon–Thu | 2–3 problems from your current phase | 1.5 h/day |
| Fri | Learn one new topic (read and take notes) and solve 1 easy problem on it | 1.5 h |
| Sat/Sun | 1 **live contest** (Div 4, Div 3, or Div 2) | 2–2.5 h |
| Sat/Sun | **Upsolve**: solve the 1–2 problems you missed in the contest | 1–2 h |

No live contest that week? Do a **virtual contest** instead (Contests page → an old Div 3 → "Virtual participation").

---

## 2. How to work on one problem (do this every time)

1. Read the problem **twice**. Write down the input limits (for example `n ≤ 2·10^5`).
2. Work through the sample tests **by hand** on paper.
3. Use the limits to choose the algorithm speed (see the Big-O table below).
4. Think for **30–45 minutes** before you look at any hint.
5. Stuck? Read only the **tags** first (the hint labels on the problem page). Try again for 15 minutes.
6. Still stuck? Read the editorial. Then **close it and write the code yourself** from memory.
7. Write **one line** in your notebook: "Trick learned: …".
8. Revisit failed problems 1 week later and solve them again without help.

### Big-O cheat sheet (Java does roughly 10^8 simple steps per second)

| If n is at most… | Your algorithm can be… | Example |
|---|---|---|
| 10–12 | O(n!) | try all orders |
| 20 | O(2^n) | try all subsets (bitmask) |
| 500 | O(n^3) | 3 nested loops |
| 5,000 | O(n^2) | 2 nested loops |
| 2·10^5 | O(n log n) | sorting, binary search, TreeMap |
| 10^6–10^7 | O(n) | one loop, prefix sums |
| 10^18 | O(log n) or O(1) | math formula, binary search |

---

## 3. Java setup (do this in week 1)

### 3.1 Your contest template

Save this somewhere and copy it at the start of every problem.
Codeforces needs the class name `Main`, or any public class, as long as there is **no `package` line**.

```java
import java.io.*;
import java.util.*;

public class Main {

    // Reads input fast. Scanner is too slow for big inputs.
    static BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
    // Splits one line into words (tokens).
    static StringTokenizer st;

    // Returns the next word from input, reading new lines when needed.
    static String next() throws IOException {
        // Keep reading lines until we have a word to give back.
        while (st == null || !st.hasMoreTokens()) {
            // Read one full line and split it into words.
            st = new StringTokenizer(br.readLine());
        }
        // Give back the next word.
        return st.nextToken();
    }

    // Reads the next word and turns it into an int.
    static int nextInt() throws IOException {
        return Integer.parseInt(next());
    }

    // Reads the next word and turns it into a long (for big numbers).
    static long nextLong() throws IOException {
        return Long.parseLong(next());
    }

    public static void main(String[] args) throws IOException {
        // Collects all output and prints it at once (fast).
        PrintWriter out = new PrintWriter(new BufferedWriter(new OutputStreamWriter(System.out)));

        // Number of test cases.
        int t = nextInt();
        // Solve each test case one by one.
        for (int tc = 0; tc < t; tc++) {
            // Size of the array.
            int n = nextInt();
            // Use long for sums so they do not overflow.
            long sum = 0;
            // Read n numbers and add them up.
            for (int i = 0; i < n; i++) {
                sum += nextLong();
            }
            // Store the answer for this test case.
            out.println(sum);
        }

        // VERY important: without flush, nothing gets printed.
        out.flush();
    }
}
```

Tested locally:

```
$ printf '2\n3\n1 2 3\n2\n1000000000 1000000000\n' | java Main
6
2000000000
```

The second answer is larger than the biggest `int` (about 2.1·10^9 is the limit, and 2·10^9 is just under it). One more number and an `int` would overflow, which is why the sum is a `long`.

### 3.2 Java traps that cost people rating

| Trap | What goes wrong | Fix |
|---|---|---|
| Using `Scanner` / `System.out.println` in loops | TLE on big inputs | Use the template above (BufferedReader + PrintWriter) |
| Forgetting `out.flush()` | Nothing is printed, so WA | Always flush at the end |
| `Arrays.sort(int[])` | Can be hacked to run in O(n²), causing TLE | Sort an `ArrayList<Integer>` with `Collections.sort`, or a `Long[]`/`Integer[]` array |
| `int` overflow | `a * b` with a, b up to 10^9 gives garbage | Use `long`. Write `(long) a * b` |
| Comparing `Integer` with `==` | `==` fails for values above 127 | Use `.equals()` or convert to `int` first |
| Deep recursion (DFS on 2·10^5 nodes) | `StackOverflowError` | Run main in a `new Thread(null, runnable, "", 1 << 26)`, or write the DFS with a loop and a stack |
| `String +=` in a loop | O(n²), causing TLE | Use `StringBuilder` |
| No multiset in Java | Duplicates get lost in a `TreeSet` | Use `TreeMap<Integer, Integer>` (value → count) |

Safe sort example (tested):

```java
// Copy the numbers into a list.
ArrayList<Integer> list = new ArrayList<>();
for (int i = 0; i < arr.length; i++) {
    list.add(arr[i]);
}
// Sort the list (this sort cannot be slowed down by hack tests).
Collections.sort(list);
// Copy the sorted numbers back into the array.
for (int i = 0; i < arr.length; i++) {
    arr[i] = list.get(i);
}
```

### 3.3 Java collections you must know by month 6

| Need | Java class | Key methods |
|---|---|---|
| Growable array | `ArrayList` | `add`, `get`, `set`, `size` |
| Count things / lookup | `HashMap` | `put`, `get`, `getOrDefault`, `containsKey` |
| Sorted keys, nearest value | `TreeMap` / `TreeSet` | `floorKey`, `ceilingKey`, `first`, `last`, `pollFirst` |
| Always get smallest/largest fast | `PriorityQueue` | `add`, `poll`, `peek` (use `Collections.reverseOrder()` for the largest) |
| Queue / stack (BFS, monotonic stack) | `ArrayDeque` | `addLast`, `pollFirst`, `push`, `pop` |

---

## Phase 0: Setup (Week 1–2)

- [ ] Make a Codeforces account and a CSES account (https://cses.fi/problemset).
- [ ] Set up the template from section 3.1 and test it on your machine.
- [ ] Read the "Codeforces FAQ" and learn how to submit.
- [ ] Solve CSES **Weird Algorithm** (your first submit).
- [ ] Register for the next **Div 4** or **Div 3** contest.

### Watch (Phase 0)
- 🎥 Priyansh Agarwal: *Competitive Programming Roadmap | 0 to 6⭐ and Candidate Master* (Hindi/English): https://www.youtube.com/watch?v=n-Xkbqcfi9w
- 🎥 Colin Galen: *My Competitive Programming Journey (and how to practice)* (English): https://www.youtube.com/watch?v=cQSIxGtCsIU
- 🎥 Kunal Kushwaha: *Java + DSA + Interview Preparation Course* (English, **Java**). Watch only the Java basics videos for now: https://www.youtube.com/playlist?list=PL9gnSGHSqcnr_DxHsP7AW9ftq0AtAyYqJ
- 🎥 MagentaCobra (Codeforces Master, max 2237): *My Java Competitive Programming Template (and advice on how to write one yourself)* (English, **Java**). Compare his template with the one in section 3.1: https://www.youtube.com/watch?v=d7Vqq_CBg-w

**Exit test:** you can read input, print output, and get "Accepted" without help.

---

## Phase 1: Newbie basics (Months 1–3) → target rating 1000–1100

### Learn
- Java basics for contests: loops, `if`, arrays, `String`, `char` math (`c - 'a'`), `long`
- Simple math: even/odd, `%` (remainder), divisibility, min/max, ceiling division `(a + b - 1) / b`
- "Implementation" problems: just do exactly what the statement says, carefully

### Reading list: Newbie (0 → 1100)

**CPH** = *Competitive Programmer's Handbook* by Antti Laaksonen, a [free PDF](https://cses.fi/book/book.pdf). The USACO Guide pages have a language switch at the top. Pick **Java**.

For each row: read the page, watch the video, then solve its **Practice same day** problems that day. The number in brackets is the Codeforces rating of the problem. Stuck on one for 45 minutes? Follow the steps in section 2.

Videos are in English unless marked Hindi. Videos marked **Java** show Java code; the others mostly use C++, but the idea is the same, so write the code yourself in Java.

| Done | Topic | Read | Watch | Practice same day |
|---|---|---|---|---|
| [ ] | Reading input and printing output | [USACO: Input & Output](https://usaco.guide/general/input-output?lang=java), [Fast I/O](https://usaco.guide/general/fast-io?lang=java) | 🎥 [Java template + fast I/O](https://www.youtube.com/watch?v=d7Vqq_CBg-w) (MagentaCobra, **Java**) | [791A Bear and Big Brother](https://codeforces.com/problemset/problem/791/A) (800), [116A Tram](https://codeforces.com/problemset/problem/116/A) (800) |
| [ ] | `int` vs `long`, overflow | [USACO: Data Types](https://usaco.guide/general/data-types?lang=java) | 🎥 [Overflow, precision errors](https://www.youtube.com/watch?v=9S-b52CSCbQ) (Luv, Hindi) | [486A Calculating Function](https://codeforces.com/problemset/problem/486/A) (800), [1475A Odd Divisor](https://codeforces.com/problemset/problem/1475/A) (900) |
| [ ] | Time complexity (Big-O) | [USACO: Time Complexity](https://usaco.guide/bronze/time-comp), CPH ch. 2 | 🎥 [Time and space complexity](https://www.youtube.com/watch?v=mV3wrLBbuuE) (Kunal Kushwaha, **Java**) | [1520B Ordinary Numbers](https://codeforces.com/problemset/problem/1520/B) (800), [1335A Candies and Two Sisters](https://codeforces.com/problemset/problem/1335/A) (800) |
| [ ] | Simulation (do exactly what the statement says) | [USACO: Simulation](https://usaco.guide/bronze/simulation) | 🎥 [CSES Introductory, live](https://www.youtube.com/watch?v=pL7Jy3g62GM) (Errichto) | [677A Vanya and Fence](https://codeforces.com/problemset/problem/677/A) (800), [96A Football](https://codeforces.com/problemset/problem/96/A) (900) |
| [ ] | Ad hoc and casework (think, then split into cases) | [USACO: Ad Hoc](https://usaco.guide/bronze/ad-hoc), [Casework](https://usaco.guide/bronze/casework) | 🎥 [How to solve hard problems](https://www.youtube.com/watch?v=1f6N2UrCK6o) (Colin Galen) | [1899A Game with Integers](https://codeforces.com/problemset/problem/1899/A) (800), [1352A Sum of Round Numbers](https://codeforces.com/problemset/problem/1352/A) (800) |
| [ ] | Complete search (try every option) | [USACO: Basic Complete Search](https://usaco.guide/bronze/intro-complete), CPH ch. 5 | 🎥 [Apple Division solution](https://www.youtube.com/watch?v=aKSvf17-Pi4) (TLE Eliminators) | [479A Expression](https://codeforces.com/problemset/problem/479/A) (1000), [122A Lucky Division](https://codeforces.com/problemset/problem/122/A) (1000), [Apple Division](https://cses.fi/problemset/task/1623) |
| [ ] | Sorting basics | [USACO: Intro to Sorting](https://usaco.guide/bronze/intro-sorting), CPH ch. 3 | 🎥 [Merge sort: why sorting is O(n log n)](https://www.youtube.com/watch?v=bOk35XmHPKs) (Coding with John, **Java**) | [405A Gravity Flip](https://codeforces.com/problemset/problem/405/A) (900), [1399A Remove Smallest](https://codeforces.com/problemset/problem/1399/A) (800) |
| [ ] | Sets and maps (first look) | [USACO: Intro to Sets & Maps](https://usaco.guide/bronze/intro-sets) | 🎥 [Set and HashSet](https://www.youtube.com/watch?v=QvHBHuuddYk) (Coding with John, **Java**), 🎥 [Map and HashMap](https://www.youtube.com/watch?v=H62Jfv1DJlU) (Coding with John, **Java**) | [469A I Wanna Be the Guy](https://codeforces.com/problemset/problem/469/A) (800), [4C Registration System](https://codeforces.com/problemset/problem/4/C) (1300) |
| [ ] | Simple greedy (take the best choice now) | [USACO: Intro to Greedy](https://usaco.guide/bronze/intro-greedy) | 🎥 [Greedy method intro](https://www.youtube.com/watch?v=ARvQcqJ_-NY) (Abdul Bari) | [996A Hit the Lottery](https://codeforces.com/problemset/problem/996/A) (800), [1901A Line Trip](https://codeforces.com/problemset/problem/1901/A) (800) |
| [ ] | Debugging your own code | [USACO: Basic Debugging](https://usaco.guide/general/basic-debugging?lang=java), [Debugging Checklist](https://usaco.guide/general/debugging-checklist) | 🎥 [How I debug my code](https://www.youtube.com/watch?v=8ymiMHQPgZY) (Priyansh Agarwal, Hindi) | Your next Wrong Answer: stress-test it (see *Find your own bugs* below) |

### Watch
- 🎥 Kunal Kushwaha Java + DSA course (English, **Java**): videos on arrays, strings, and time complexity. https://www.youtube.com/playlist?list=PL9gnSGHSqcnr_DxHsP7AW9ftq0AtAyYqJ
- 🎥 Abdul Bari: *Algorithms* (English). Watch the first videos, on time complexity. https://www.youtube.com/playlist?list=PLDN4rrl48XKpZkf03iYFl-O29szjTrs_O
- 🎥 Luv: *Competitive Programming/DSA Course* (Hindi). Watch the early episodes on time complexity and basics. https://www.youtube.com/playlist?list=PLauivoElc3ggagradg8MfOZreCMmXMmJ-

### Problems: CSES Introductory (with a grandmaster's solutions)

Errichto (Codeforces Legendary Grandmaster at his peak) solved **exactly these 12 problems** live on stream and put his code on GitHub.

- 🎥 Errichto: *CSES Introductory Problems* (problems 1–12): https://www.youtube.com/watch?v=pL7Jy3g62GM
- 💻 His code: https://github.com/Errichto/youtube/tree/master/CSES/Introductory

**How to use it:** solve the problem yourself in Java first, and get "Accepted". Only then watch his part of the stream and read his code. Write down one thing he did better (shorter, simpler, or a trick you missed).

| Done | Problem | Errichto's code (C++) |
|---|---|---|
| [ ] | Weird Algorithm | [01-weird.cpp](https://github.com/Errichto/youtube/blob/master/CSES/Introductory/01-weird.cpp) |
| [ ] | Missing Number | [02-missing.cpp](https://github.com/Errichto/youtube/blob/master/CSES/Introductory/02-missing.cpp) |
| [ ] | Repetitions | [03-repetitions.cpp](https://github.com/Errichto/youtube/blob/master/CSES/Introductory/03-repetitions.cpp) |
| [ ] | Increasing Array | [04-increasing.cpp](https://github.com/Errichto/youtube/blob/master/CSES/Introductory/04-increasing.cpp) |
| [ ] | Permutations | [05-permutations.cpp](https://github.com/Errichto/youtube/blob/master/CSES/Introductory/05-permutations.cpp) |
| [ ] | Number Spiral | [06-number.cpp](https://github.com/Errichto/youtube/blob/master/CSES/Introductory/06-number.cpp) |
| [ ] | Two Knights | [07-two-knights.cpp](https://github.com/Errichto/youtube/blob/master/CSES/Introductory/07-two-knights.cpp) |
| [ ] | Two Sets | [08-two-sets.cpp](https://github.com/Errichto/youtube/blob/master/CSES/Introductory/08-two-sets.cpp) |
| [ ] | Bit Strings | [09-bit-strings.cpp](https://github.com/Errichto/youtube/blob/master/CSES/Introductory/09-bit-strings.cpp) |
| [ ] | Trailing Zeros | [10-trailing.cpp](https://github.com/Errichto/youtube/blob/master/CSES/Introductory/10-trailing.cpp) |
| [ ] | Coin Piles | [11-coin-piles.cpp](https://github.com/Errichto/youtube/blob/master/CSES/Introductory/11-coin-piles.cpp) |
| [ ] | Palindrome Reorder | [12-palindrome.cpp](https://github.com/Errichto/youtube/blob/master/CSES/Introductory/12-palindrome.cpp) |

Finished all 12 and want more? Errichto also solved the other 12 Introductory problems (Gray Code → Grid Path Description):
- 🎥 *CSES Introductory Problems part II*: https://www.youtube.com/watch?v=cRHe4Ig3JnE
- 💻 Files `13-gray.cpp` to `24-grid-path.cpp` in the same folder.

### Problems: Codeforces 800–1000 (classic starters)
- [ ] 4A Watermelon
- [ ] 71A Way Too Long Words
- [ ] 158A Next Round
- [ ] 231A Team
- [ ] 282A Bit++
- [ ] 50A Domino piling
- [ ] 263A Beautiful Matrix
- [ ] 112A Petya and Strings
- [ ] 339A Helpful Maths
- [ ] 281A Word Capitalization
- [ ] 266A Stones on the Table
- [ ] 236A Boy or Girl
- [ ] 546A Soldier and Bananas
- [ ] 617A Elephant
- [ ] 59A Word
- [ ] 977A Wrong Subtraction
- [ ] 520A Pangram
- [ ] 271A Beautiful Year
- [ ] 344A Magnets
- [ ] 1176A Divide it!
- [ ] 118A String Task
- [ ] 69A Young Physicist
- [ ] 1A Theatre Square
- [ ] 160A Twins
- [ ] 26A Almost Prime
- [ ] 337A Puzzles
- [ ] 318A Even Odds
- [ ] 230A Dragons

Then: **Problemset → filter rating 800–1000 → sort by "solved" count**, and solve **70 more**.

### Read a Java grandmaster's code

**uwi** is a Codeforces International Grandmaster who still submits in **Java** (48 of his last 50 submissions were Java 21 when this was checked in December 2026).

- His submissions: https://codeforces.com/submissions/uwi
- Another way: after you get "Accepted" on any Codeforces problem, open the problem's **Status** tab and filter by language **Java** and verdict **Accepted**. Then read a short solution from a high-rated user (red or orange name).

Read for **style only**: how they name variables, read input, and keep code short. Don't copy their template yet.

### Find your own bugs: stress testing

**The problem:** you get "Wrong Answer on test 5", but Codeforces doesn't show you test 5.
**The fix:** write a slow solution that you're sure is correct, then let the computer try thousands of random small tests until your fast solution and the slow one disagree.

- 🎥 Errichto: *How to test your solution in Competitive Programming, on Linux?*: https://www.youtube.com/watch?v=JXTVOyQpSGM
- 💻 His files (C++): https://github.com/Errichto/youtube/tree/master/testing

The same idea in Java. Example problem: *given n distinct numbers, print the second smallest.*

`Main.java`: your fast solution, with a hidden bug.

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        // How many numbers.
        int n = sc.nextInt();
        // Read the numbers.
        Integer[] a = new Integer[n];
        for (int i = 0; i < n; i++) {
            a[i] = sc.nextInt();
        }
        // BUG: sorts only positions 0..n-2, so the last number is left out.
        Arrays.sort(a, 0, n - 1);
        // After sorting, the second smallest is at position 1.
        System.out.println(a[1]);
    }
}
```

`Brute.java`: slow but surely correct (tries every number).

```java
import java.util.*;

public class Brute {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        // How many numbers.
        int n = sc.nextInt();
        // Read the numbers.
        int[] a = new int[n];
        for (int i = 0; i < n; i++) {
            a[i] = sc.nextInt();
        }
        // Try every number as the answer.
        for (int i = 0; i < n; i++) {
            // Count how many numbers are smaller than a[i].
            int smaller = 0;
            for (int j = 0; j < n; j++) {
                if (a[j] < a[i]) {
                    smaller++;
                }
            }
            // Exactly one number is smaller, so a[i] is the second smallest.
            if (smaller == 1) {
                System.out.println(a[i]);
            }
        }
    }
}
```

`Gen.java`: makes one random small test.

```java
import java.util.*;

public class Gen {
    public static void main(String[] args) {
        // The test number is the seed, so test 7 is always the same test 7.
        Random rnd = new Random(Long.parseLong(args[0]));
        // Small n: a small failing test is easy to check by hand.
        int n = 2 + rnd.nextInt(9);
        System.out.println(n);
        // Remembers which numbers we already used (numbers must be distinct).
        HashSet<Integer> used = new HashSet<>();
        // Builds the line of numbers.
        StringBuilder line = new StringBuilder();
        while (used.size() < n) {
            // A random number from 1 to 10.
            int x = 1 + rnd.nextInt(10);
            // Skip it if we already used it.
            if (used.contains(x)) {
                continue;
            }
            used.add(x);
            line.append(x).append(' ');
        }
        System.out.println(line.toString().trim());
    }
}
```

`stress.sh`: runs test 1, 2, 3, … and stops at the first test where the answers differ.

```bash
# Compile all three programs once.
javac Main.java Brute.java Gen.java
# Run test 1, 2, 3, ... until the answers differ.
for ((i = 1; ; i++)); do
    echo "test $i"
    # Make a random input file.
    java Gen $i > input.txt
    # Your fast solution's answer.
    java Main < input.txt > out1.txt
    # The slow but surely correct answer.
    java Brute < input.txt > out2.txt
    # diff prints nothing when the files match. -w ignores spaces.
    if ! diff -w out1.txt out2.txt; then
        echo "Answers differ on this input:"
        cat input.txt
        break
    fi
done
```

Tested locally (OpenJDK 25):

```
$ bash stress.sh
test 1
1c1
< 4
---
> 3
Answers differ on this input:
8
9 8 4 5 7 10 3 1
```

The smallest number, `1`, is the **last** one, and the buggy sort skipped it. After fixing the line to `Arrays.sort(a);`, tests 1–20 all passed.

Java starts slowly, so this runs only a few tests per second. That's fine, because a bug usually shows up within the first 100 tests.

### Contests
- Every Div 4 and Div 3. Goal: always solve A and B.

**Exit test:** you solve Div 3 problem A in under 15 minutes and B in under 30, **5 contests in a row**.

---

## Phase 2: Core tricks (Months 4–6) → target rating 1200 (Pupil)

### Learn (one topic every 1–2 weeks)
1. **Big-O**: read limits, then pick an algorithm (section 2 table)
2. **Sorting + greedy**: sort first, then take the best choice each step
3. **Prefix sums**: sum of any range in O(1) after O(n) setup
4. **Two pointers**: two indexes moving through an array together
5. **Binary search**: on a sorted array, and "first position where the condition becomes true"
6. **Java collections**: HashMap, TreeMap, TreeSet, PriorityQueue (section 3.3)

### Reading list: Newbie → Pupil (1100 → 1200)

| Done | Topic | Read | Watch | Practice same day |
|---|---|---|---|---|
| [ ] | Prefix sums | [USACO: Prefix Sums](https://usaco.guide/silver/prefix-sums), [More Prefix Sums](https://usaco.guide/silver/more-prefix-sums) (2D, difference arrays) | 🎥 [Prefix sums](https://www.youtube.com/watch?v=PhgtNY_-CiY) (Errichto) | [Static Range Sum Queries](https://cses.fi/problemset/task/1646), [313B Ilya and Queries](https://codeforces.com/problemset/problem/313/B) (1100), [816B Karen and Coffee](https://codeforces.com/problemset/problem/816/B) (1400) |
| [ ] | Sorting with your own rule (comparators) | [USACO: Custom Comparators](https://usaco.guide/silver/sorting-custom) | 🎥 [Comparator vs Comparable](https://www.youtube.com/watch?v=ZA2oNhtNk3w) (Telusko, **Java**) | [166A Rank List](https://codeforces.com/problemset/problem/166/A) (1100), [Movie Festival](https://cses.fi/problemset/task/1629) |
| [ ] | Greedy after sorting | [USACO: Greedy with Sorting](https://usaco.guide/silver/greedy-sorting), CPH ch. 6 | 🎥 [Exchange arguments (why sorting greedy works)](https://www.youtube.com/watch?v=7hFWrKa6yRM) (Errichto) | [Tasks and Deadlines](https://cses.fi/problemset/task/1630), [1849B Monsters](https://codeforces.com/problemset/problem/1849/B) (1000) |
| [ ] | Two pointers | [USACO: Two Pointers](https://usaco.guide/silver/two-pointers), ITMO EDU "Two Pointers Method" (https://codeforces.com/edu/courses) | 🎥 [Sliding window and 2 pointers](https://www.youtube.com/watch?v=9kdHxplyl5I) (Striver) | [Sum of Two Values](https://cses.fi/problemset/task/1640), [Subarray Sums I](https://cses.fi/problemset/task/1660), [279B Books](https://codeforces.com/problemset/problem/279/B) (1400) |
| [ ] | Binary search on a sorted array | [USACO: Binary Search on a Sorted Array](https://usaco.guide/silver/binary-search-sorted-array) | 🎥 [Binary search tutorial](https://www.youtube.com/watch?v=GU7DpgHINWQ) (Errichto) | [706B Interesting drink](https://codeforces.com/problemset/problem/706/B) (1100), [474B Worms](https://codeforces.com/problemset/problem/474/B) (1200), [1324D Pair of Topics](https://codeforces.com/problemset/problem/1324/D) (1400) |
| [ ] | Binary search on the answer | [USACO: Binary Search](https://usaco.guide/silver/binary-search), [CP-Algorithms: Binary search](https://cp-algorithms.com/num_methods/binary_search.html), ITMO EDU "Binary Search" | 🎥 [Koko Eating Bananas (BS on answer)](https://www.youtube.com/watch?v=qyfekrNni90) (Striver) | [Factory Machines](https://cses.fi/problemset/task/1620), [1201C Maximum Median](https://codeforces.com/problemset/problem/1201/C) (1400), [371C Hamburgers](https://codeforces.com/problemset/problem/371/C) (1600) |
| [ ] | Priority queue (heap) | [USACO: Priority Queues](https://usaco.guide/silver/priority-queues) | 🎥 [Priority queue intro](https://www.youtube.com/watch?v=wptevk0bshY) (WilliamFiset) | [Room Allocation](https://cses.fi/problemset/task/1164), [1526C1 Potions (Easy Version)](https://codeforces.com/problemset/problem/1526/C1) (1500), [681C Heap Operations](https://codeforces.com/problemset/problem/681/C) (1600) |
| [ ] | TreeSet / TreeMap (sorted sets and maps) | [USACO: Sorted Sets](https://usaco.guide/gold/intro-sorted-sets), section 3.3 of this guide | 🎥 [Java TreeMap with examples](https://www.youtube.com/watch?v=WNh6RzHlS9Q) (in28minutes, **Java**) | [Concert Tickets](https://cses.fi/problemset/task/1091), [Traffic Lights](https://cses.fi/problemset/task/1163) |
| [ ] | Generating subsets and permutations (recursion) | [USACO: Complete Search with Recursion](https://usaco.guide/bronze/complete-rec) | 🎥 [Subsets and subsequences](https://www.youtube.com/watch?v=gdifkIwCJyg) (Kunal Kushwaha, **Java**), 🎥 [Permutations](https://www.youtube.com/watch?v=gDGw0cvFXPQ) (Kunal Kushwaha, **Java**) | [Creating Strings](https://cses.fi/problemset/task/1622), [Chessboard and Queens](https://cses.fi/problemset/task/1624) |
| [ ] | Why two pointers is fast (amortized analysis) | CPH ch. 8 | 🎥 [What is amortized time?](https://www.youtube.com/watch?v=MTl8djZFWE0) (Gaurav Sen) | [Playlist](https://cses.fi/problemset/task/1141), [Distinct Values Subarrays](https://cses.fi/problemset/task/3420) |

### Watch
- 🎥 Errichto: *Binary Search tutorial* (English). The single best binary search video. https://www.youtube.com/watch?v=GU7DpgHINWQ
- 🎥 Striver: *Binary Search Beginner to Advanced* (English, shows **Java**): https://www.youtube.com/playlist?list=PLgUwDviBIf0pMFMWuuvDNMAkoQFi-h0ZF
- 🎥 Errichto: *Edu* playlist (English). Watch "Prefix Sums". https://www.youtube.com/playlist?list=PLl0KD3g-oDOEbtmoKT5UWZ-0_JbyLnHPZ
- 🎥 Luv CP course (Hindi). Watch the episodes on prefix sums (EP 13) and binary search. https://www.youtube.com/playlist?list=PLauivoElc3ggagradg8MfOZreCMmXMmJ-

### Problems: CSES Sorting and Searching (first half)
- [ ] Distinct Numbers
- [ ] Apartments
- [ ] Ferris Wheel
- [ ] Concert Tickets (TreeMap)
- [ ] Restaurant Customers
- [ ] Movie Festival
- [ ] Sum of Two Values
- [ ] Maximum Subarray Sum
- [ ] Stick Lengths
- [ ] Missing Coin Sum
- [ ] Collecting Numbers
- [ ] Playlist (two pointers + set)
- [ ] Towers
- [ ] Factory Machines (binary search on the answer)
- [ ] Tasks and Deadlines
- [ ] Subarray Sums I
- [ ] Subarray Sums II (prefix sum + HashMap)

### Problems: CSES Range Queries (just the prefix sum ones)
- [ ] Static Range Sum Queries
- [ ] Forest Queries (2D prefix sums)

### Problems: Codeforces
- [ ] 1360B Honest Coach (sorting)
- [ ] 158B Taxi (greedy)
- [ ] 368B Sereja and Suffixes
- [ ] 706B Interesting drink (binary search)
- [ ] 489B BerSU Ball (greedy + sorting)
- [ ] 492B Vanya and Lanterns (sorting)
- [ ] 433B Kuriyama Mirai's Stones (prefix sums)
- [ ] 474B Worms (prefix sums + binary search)
- [ ] 545D Queue (greedy)
- [ ] 4C Registration system (HashMap)
- [ ] 279B Books (two pointers)
- [ ] 1324D Pair of Topics (sorting + two pointers)
- [ ] 1201C Maximum Median (binary search on the answer)

Then: filter **rating 1000–1300**, tags `greedy`, `sortings`, `binary search`, `two pointers`. Solve **100 more**.

**Exit test:** rating ≥ 1200, and you solve Div 3 A–C in most contests.

---

## Phase 3: Tools (Months 7–9) → target rating 1400 (Specialist)

### Learn
1. **Number theory**: GCD (`gcd(a, b)` with Euclid's method), LCM, primes, the **Sieve of Eratosthenes** (find all primes up to n fast), divisors in O(√n)
2. **Modular arithmetic**: `(a + b) % MOD`, `(a * b) % MOD` with `long`, fast power (exponentiation)
3. **Bit manipulation**: `&`, `|`, `^`, `<<`, checking bit i, trying all subsets with a bitmask
4. **Constructive problems**: "build an array/string with property X". Practice small cases by hand.
5. **Stack / queue tricks**: monotonic stack (nearest smaller value)

### Reading list: Pupil → Specialist (1200 → 1400)

| Done | Topic | Read | Watch | Practice same day |
|---|---|---|---|---|
| [ ] | GCD and LCM | [CP-Algorithms: Euclidean algorithm](https://cp-algorithms.com/algebra/euclid-algorithm.html), CPH ch. 21 | 🎥 [Euclidean algorithm, visually](https://www.youtube.com/watch?v=Jwf6ncRmhPg) (Proof of Concept) | [1665A GCD vs LCM](https://codeforces.com/problemset/problem/1665/A) (800), [1458A Row GCD](https://codeforces.com/problemset/problem/1458/A) (1600) |
| [ ] | Primes, the sieve, divisors | [USACO: Divisibility](https://usaco.guide/gold/divisibility), [CP-Algorithms: Sieve](https://cp-algorithms.com/algebra/sieve-of-eratosthenes.html), [Number of divisors](https://cp-algorithms.com/algebra/divisors.html) | 🎥 [Sieve of Eratosthenes](https://www.youtube.com/watch?v=g5Fuxn_AvSk) (Striver) | [Counting Divisors](https://cses.fi/problemset/task/1713), [230B T-primes](https://codeforces.com/problemset/problem/230/B) (1300) |
| [ ] | Prime factorization in O(√n) | [CP-Algorithms: Integer factorization](https://cp-algorithms.com/algebra/factorization.html) (read only "Trial division") | 🎥 [All prime factors of a number](https://www.youtube.com/watch?v=LT7XhVdeRyg) (Striver) | [1294C Product of Three Numbers](https://codeforces.com/problemset/problem/1294/C) (1300), [1360D Buying Shovels](https://codeforces.com/problemset/problem/1360/D) (1300) |
| [ ] | Modular arithmetic | [USACO: Modular Arithmetic](https://usaco.guide/gold/modular) | 🎥 [Computations modulo P](https://www.youtube.com/watch?v=-OPohCQqi_E) (Errichto) | [Bit Strings](https://cses.fi/problemset/task/1617), [1514B AND 0, Sum Big](https://codeforces.com/problemset/problem/1514/B) (1200), [1827A Counting Orders](https://codeforces.com/problemset/problem/1827/A) (1100) |
| [ ] | Fast power | [CP-Algorithms: Binary Exponentiation](https://cp-algorithms.com/algebra/binary-exp.html) | 🎥 [Binary exponentiation](https://www.youtube.com/watch?v=L-Wzglnm4dM) (Errichto) | [Exponentiation](https://cses.fi/problemset/task/1095), [Exponentiation II](https://cses.fi/problemset/task/1712) |
| [ ] | Bit manipulation | [USACO: Intro to Bitwise Operators](https://usaco.guide/silver/intro-bitwise), [CP-Algorithms: Bit manipulation](https://cp-algorithms.com/algebra/bit-manipulation.html), CPH ch. 10 | 🎥 [Bitwise operations: XOR, shift, subsets](https://www.youtube.com/watch?v=xXKL9YBWgCY) (Errichto) | [579A Raising Bacteria](https://codeforces.com/problemset/problem/579/A) (1000), [1097B Petr and a Combination Lock](https://codeforces.com/problemset/problem/1097/B) (1200), [1615B And It's Non-Zero](https://codeforces.com/problemset/problem/1615/B) (1300) |
| [ ] | Monotonic stack | [USACO: Stacks](https://usaco.guide/gold/stacks) | 🎥 [Next greater element](https://www.youtube.com/watch?v=e7XQLtOQM3I) (Striver) | [Nearest Smaller Values](https://cses.fi/problemset/task/1645), [Advertisement](https://cses.fi/problemset/task/1142) |
| [ ] | Sliding window (min/max of every window) | [USACO: Sliding Window](https://usaco.guide/gold/sliding-window), [CP-Algorithms: Minimum stack / queue](https://cp-algorithms.com/data_structures/stack_queue_modification.html) | 🎥 [Sliding window maximum, monotonic queue](https://www.youtube.com/watch?v=DfljaUwZsOk) (NeetCode) | [Sliding Window Sum](https://cses.fi/problemset/task/3220), [Sliding Window Minimum](https://cses.fi/problemset/task/3221) |
| [ ] | HashMap tricks (counting, pairs) | [USACO: Hashmaps](https://usaco.guide/gold/hashmaps) | 🎥 [Hashing and maps](https://www.youtube.com/watch?v=KEs5UyBJ39g) (Striver) | [Subarray Sums II](https://cses.fi/problemset/task/1661), [1520D Same Differences](https://codeforces.com/problemset/problem/1520/D) (1200), [1931D Divisible Pairs](https://codeforces.com/problemset/problem/1931/D) (1300) |
| [ ] | Constructive problems | No reading. Solve Codeforces problems with the tag `constructive algorithms` (rating 1000–1400) and try small cases on paper. | 🎥 [Constructive problems, noob to expert](https://www.youtube.com/watch?v=3D3XKJonua0) (Colin Galen) | [1343B Balanced Array](https://codeforces.com/problemset/problem/1343/B) (800), [1352B Same Parity Summands](https://codeforces.com/problemset/problem/1352/B) (1200), [1352G Special Permutation](https://codeforces.com/problemset/problem/1352/G) (1600) |

### Watch
- 🎥 Luv: *Number Theory Tutorials* (Hindi). Covers GCD, sieve, and modular arithmetic. https://www.youtube.com/playlist?list=PLauivoElc3giVROwL-6g9hO-LlSen_NaV
- 🎥 Errichto: *Algo Lectures* (English). Watch "Bitwise Operations tutorial #1 | XOR, Shift, Subsets". https://www.youtube.com/playlist?list=PLl0KD3g-oDOHpWRyyGBUJ9jmul0lUOD80

### Problems: CSES
- [ ] Exponentiation
- [ ] Exponentiation II
- [ ] Counting Divisors
- [ ] Common Divisors
- [ ] Apple Division (bitmask: try all subsets)
- [ ] Creating Strings
- [ ] Gray Code
- [ ] Nearest Smaller Values (monotonic stack)
- [ ] Room Allocation (PriorityQueue)
- [ ] Sum of Three Values

### Problems: Codeforces
- [ ] 230B T-primes (sieve)
- [ ] 1294C Product of Three Numbers (divisors)
- [ ] 1360D Buying Shovels (divisors in √n)
- [ ] 476B Dreamoon and WiFi (counting / probability)
- [ ] 1097B Petr and a Combination Lock (bitmask)
- [ ] 550B Preparing Olympiad (bitmask)
- [ ] 466C Number of Ways (prefix sums, harder)

Then: filter **rating 1200–1500**, tags `math`, `number theory`, `bitmasks`, `constructive algorithms`. Solve **120 more**.

**Exit test:** rating ≥ 1400. You solve Div 2 A–B in most contests and C sometimes.

---

## Phase 4: The two big ideas, DP and graphs (Months 10–14) → target rating 1600 (Expert)

This is the phase that makes you Expert. Take your time.

### 4A. Dynamic Programming (DP)
DP means solving a big problem by saving answers to smaller problems so you never compute the same thing twice.

**Learn, in order:** 1D DP (stairs, coins) → knapsack → grid DP → LIS (longest increasing subsequence) → DP on strings (edit distance) → interval DP

**Reading list: Specialist → Expert (DP part)**

| Done | Topic | Read | Watch | Practice same day |
|---|---|---|---|---|
| [ ] | What DP is, 1D DP | [USACO: Intro to DP](https://usaco.guide/gold/intro-dp), CPH ch. 7 | 🎥 [DP lecture #1](https://www.youtube.com/watch?v=YBSt1jYwVfU) (Errichto), 🎥 [DP lecture #2, coin change](https://www.youtube.com/watch?v=1mtvm2ubHCY) (Errichto) | [Dice Combinations](https://cses.fi/problemset/task/1633), [Minimizing Coins](https://cses.fi/problemset/task/1634), [DP A Frog 1](https://atcoder.jp/contests/dp/tasks/dp_a) |
| [ ] | Knapsack | [USACO: Knapsack DP](https://usaco.guide/gold/knapsack) | 🎥 [0/1 knapsack](https://www.youtube.com/watch?v=cJ21moQpofY) (WilliamFiset) | [Book Shop](https://cses.fi/problemset/task/1158), [Money Sums](https://cses.fi/problemset/task/1745), [DP D Knapsack 1](https://atcoder.jp/contests/dp/tasks/dp_d) |
| [ ] | Grid DP | [USACO: Paths on Grids](https://usaco.guide/gold/paths-grids) | 🎥 [DP on grids](https://www.youtube.com/watch?v=sdE0A2Oxofw) (Striver) | [Grid Paths I](https://cses.fi/problemset/task/1638), [DP H Grid 1](https://atcoder.jp/contests/dp/tasks/dp_h) |
| [ ] | LIS (longest increasing subsequence) | [USACO: LIS](https://usaco.guide/gold/lis) | 🎥 [LIS with binary search](https://www.youtube.com/watch?v=on2hvxBXJH4) (Striver) | [Increasing Subsequence](https://cses.fi/problemset/task/1145) |
| [ ] | Interval DP | [USACO: DP on Ranges](https://usaco.guide/gold/dp-ranges) | 🎥 [Partition DP (matrix chain)](https://www.youtube.com/watch?v=vRVfmbCFW7Y) (Striver) | [Removal Game](https://cses.fi/problemset/task/1097), [Rectangle Cutting](https://cses.fi/problemset/task/1744), [DP L Deque](https://atcoder.jp/contests/dp/tasks/dp_l) |

**Watch:**
- 🎥 Errichto: *Dynamic Programming lectures* (English, 3 videos). The best first DP videos. https://www.youtube.com/playlist?list=PLl0KD3g-oDOGJUdmhFk19LaPgrfmAGQfo
- 🎥 Striver: *Dynamic Programming Playlist* (English, shows **Java**). Very detailed. https://www.youtube.com/playlist?list=PLgUwDviBIf0qUlt5H_kiKYaNSqJ81PMMY
- 🎥 Aditya Verma: *Dynamic Programming Playlist* (Hindi). Famous for knapsack patterns. https://www.youtube.com/@TheAdityaVerma/playlists
- 🎥 Errichto: *CSES Dynamic Programming problems* (English, live stream solving the CSES DP set). Watch it **after** you try the problems. https://www.youtube.com/watch?v=1UTXTrTALlo

**Problems: CSES Dynamic Programming**
- [ ] Dice Combinations
- [ ] Minimizing Coins
- [ ] Coin Combinations I
- [ ] Coin Combinations II
- [ ] Removing Digits
- [ ] Grid Paths I
- [ ] Book Shop (0/1 knapsack)
- [ ] Array Description
- [ ] Counting Towers
- [ ] Edit Distance
- [ ] Rectangle Cutting
- [ ] Money Sums
- [ ] Removal Game (interval DP)
- [ ] Two Sets II
- [ ] Increasing Subsequence (LIS)
- [ ] Projects (DP + binary search)

**Problems: AtCoder Educational DP Contest** (atcoder.jp/contests/dp). A one-topic set built for learning DP.
- [ ] A Frog 1
- [ ] B Frog 2
- [ ] C Vacation
- [ ] D Knapsack 1
- [ ] E Knapsack 2
- [ ] F LCS
- [ ] G Longest Path
- [ ] H Grid 1
- [ ] I Coins
- [ ] K Stones
- [ ] L Deque

**Problems: Codeforces DP**
- [ ] 189A Cut Ribbon
- [ ] 698A Vacations
- [ ] 1195C Basketball Exercise
- [ ] 455A Boredom
- [ ] 1272D Remove One Element
- [ ] 545C Woodcutters
- [ ] 431C k-Tree

### 4B. Graphs
A graph is dots (nodes) connected by lines (edges), like cities and roads.

**Learn, in order:** storing a graph (adjacency list, `ArrayList<Integer>[]`) → DFS → BFS (shortest path when every edge costs 1) → grids as graphs → connected components → cycle detection → topological sort → DSU (Disjoint Set Union) → Dijkstra (shortest path with weights)

**Reading list: Specialist → Expert (graph part)**

| Done | Topic | Read | Watch | Practice same day |
|---|---|---|---|---|
| [ ] | What a graph is, how to store it | [USACO: Intro to Graphs](https://usaco.guide/bronze/intro-graphs), CPH ch. 11 | 🎥 [Graph theory intro](https://www.youtube.com/watch?v=eQA-m22wjTQ) (WilliamFiset) | [Building Roads](https://cses.fi/problemset/task/1666), [115A Party](https://codeforces.com/problemset/problem/115/A) (900) |
| [ ] | DFS and BFS | [USACO: Graph Traversal](https://usaco.guide/silver/graph-traversal), [CP-Algorithms: DFS](https://cp-algorithms.com/graph/depth-first-search.html), [BFS](https://cp-algorithms.com/graph/breadth-first-search.html), CPH ch. 12 | 🎥 [DFS](https://www.youtube.com/watch?v=7fujbpJ0LB4) (WilliamFiset), 🎥 [BFS](https://www.youtube.com/watch?v=oDqjPvD54Ss) (WilliamFiset) | [Counting Rooms](https://cses.fi/problemset/task/1192), [Message Route](https://cses.fi/problemset/task/1667), [520B Two Buttons](https://codeforces.com/problemset/problem/520/B) (1400) |
| [ ] | Grids as graphs | [USACO: Flood Fill](https://usaco.guide/silver/flood-fill) | 🎥 [BFS shortest path on a grid](https://www.youtube.com/watch?v=KiCBXu4P-2Y) (WilliamFiset) | [Labyrinth](https://cses.fi/problemset/task/1193), [377A Maze](https://codeforces.com/problemset/problem/377/A) (1600) |
| [ ] | Trees (first look) | [USACO: Intro to Tree Algorithms](https://usaco.guide/silver/intro-tree) | 🎥 [Intro to tree algorithms](https://www.youtube.com/watch?v=1XC3p2zBK34) (WilliamFiset), 🎥 [Subordinates](https://www.youtube.com/watch?v=fGznXJ-LTbI) (Kartik Arora) | [Subordinates](https://cses.fi/problemset/task/1674), [580C Kefa and Park](https://codeforces.com/problemset/problem/580/C) (1500) |
| [ ] | Shortest path when every edge costs 1 | [USACO: Unweighted Shortest Paths](https://usaco.guide/gold/unweighted-shortest-paths) | 🎥 [BFS shortest path](https://www.youtube.com/watch?v=oDqjPvD54Ss) (WilliamFiset) | [Monsters](https://cses.fi/problemset/task/1194) |
| [ ] | Topological sort | [USACO: Topological Sort](https://usaco.guide/gold/toposort), [CP-Algorithms](https://cp-algorithms.com/graph/topological-sort.html), CPH ch. 16 | 🎥 [Topological sort](https://www.youtube.com/watch?v=eL-KzMXSXXI) (WilliamFiset) | [Course Schedule](https://cses.fi/problemset/task/1679), [510C Fox And Names](https://codeforces.com/problemset/problem/510/C) (1600) |
| [ ] | DSU (Disjoint Set Union) | [USACO: DSU](https://usaco.guide/gold/dsu), [CP-Algorithms: DSU](https://cp-algorithms.com/data_structures/disjoint_set_union.html), ITMO EDU "Disjoint Sets Union" | 🎥 [Union Find intro](https://www.youtube.com/watch?v=ibjEGG7ylHk) (WilliamFiset), 🎥 [Path compression](https://www.youtube.com/watch?v=VHRhJWacxis) (WilliamFiset) | [Road Construction](https://cses.fi/problemset/task/1676), [277A Learning Languages](https://codeforces.com/problemset/problem/277/A) (1400), [1167C News Distribution](https://codeforces.com/problemset/problem/1167/C) (1400) |
| [ ] | Dijkstra (weighted shortest paths) | [USACO: Shortest Paths](https://usaco.guide/gold/shortest-paths), [CP-Algorithms: Dijkstra](https://cp-algorithms.com/graph/dijkstra.html), CPH ch. 13 | 🎥 [Dijkstra](https://www.youtube.com/watch?v=pSqmAO-m7Lk) (WilliamFiset) | [Shortest Routes I](https://cses.fi/problemset/task/1671), [Flight Discount](https://cses.fi/problemset/task/1195), [20C Dijkstra?](https://codeforces.com/problemset/problem/20/C) (1900) |
| [ ] | MST (minimum spanning tree) | [USACO: MST](https://usaco.guide/gold/mst), [CP-Algorithms: Kruskal](https://cp-algorithms.com/graph/mst_kruskal.html), CPH ch. 15 | 🎥 [Kruskal with Union Find](https://www.youtube.com/watch?v=JZBQLXgSGfs) (WilliamFiset) | [Road Reparation](https://cses.fi/problemset/task/1675), [1095F Make It Connected](https://codeforces.com/problemset/problem/1095/F) (1900) |

**Watch:**
- 🎥 Striver: *Graph Series* (English, shows **Java**). BFS, DFS, topological sort, Dijkstra, DSU. https://www.youtube.com/playlist?list=PLgUwDviBIf0oE3gA41TKO2H5bHpPd7fzn
- 🎥 WilliamFiset: *Graph Theory Playlist* (English, code is in **Java**). Clear animations. https://www.youtube.com/playlist?list=PLDV1Zeh2NRsDGO4--qE8yH72HFL1Km93P
- 🎥 Luv CP course (Hindi). Graph and DSU episodes (DSU is EP 85). https://www.youtube.com/playlist?list=PLauivoElc3ggagradg8MfOZreCMmXMmJ-

**Problems: CSES Graph Algorithms**
- [ ] Counting Rooms (DFS on a grid)
- [ ] Labyrinth (BFS + path recovery)
- [ ] Building Roads (components)
- [ ] Message Route (BFS)
- [ ] Building Teams (bipartite check)
- [ ] Round Trip (cycle)
- [ ] Monsters (multi-source BFS)
- [ ] Shortest Routes I (Dijkstra)
- [ ] Shortest Routes II (Floyd–Warshall)
- [ ] Flight Discount
- [ ] Course Schedule (topological sort)
- [ ] Longest Flight Route (DP on a DAG)
- [ ] Road Reparation (MST, minimum spanning tree)
- [ ] Road Construction (DSU)

**Problems: Codeforces graphs**
- [ ] 115A Party (tree depth)
- [ ] 520B Two Buttons (BFS)
- [ ] 580C Kefa and Park (DFS on a tree)
- [ ] 277A Learning Languages (DSU)
- [ ] 1167C News Distribution (DSU)
- [ ] 510C Fox And Names (topological sort)
- [ ] 20C Dijkstra?

Then: filter **rating 1400–1700**, tags `dp`, `graphs`, `dfs and similar`. Solve **150 more**.

**Exit test:** rating ≥ 1600 (**Expert**). You solve Div 2 A–C regularly.

---

## Phase 5: Data structures and trees (Months 15–19) → target rating 1700–1750

### Learn
1. **Fenwick tree (BIT)**: sum of a range with updates, in O(log n)
2. **Segment tree**: any range query (sum/min/max) with updates. Learn point update first, then lazy propagation.
3. **Trees**: subtree sizes, tree diameter, **LCA** (lowest common ancestor) with binary lifting
4. **Binary search on the answer** (harder versions)
5. **Sparse table**: range minimum with no updates, in O(1)

### Reading list: Expert (1600 → 1750)

| Done | Topic | Read | Watch | Practice same day |
|---|---|---|---|---|
| [ ] | Range queries (overview) | CPH ch. 9 | 🎥 [2D prefix sums and submatrix queries](https://www.youtube.com/watch?v=WibxoqMSMCw) (Profound Academy) | [Range Xor Queries](https://cses.fi/problemset/task/1650), [Forest Queries](https://cses.fi/problemset/task/1652) |
| [ ] | Fenwick tree | [USACO: Point Update Range Sum](https://usaco.guide/gold/PURS), [CP-Algorithms: Fenwick](https://cp-algorithms.com/data_structures/fenwick.html) | 🎥 [Fenwick tree range queries](https://www.youtube.com/watch?v=RgITNht_f4Q) (WilliamFiset) | [Dynamic Range Sum Queries](https://cses.fi/problemset/task/1648), [1676H2 Maximum Crossings (Hard Version)](https://codeforces.com/problemset/problem/1676/H2) (1500) |
| [ ] | Segment tree | ITMO EDU "Segment Tree" part 1 (the best free course for it), [CP-Algorithms: Segment Tree](https://cp-algorithms.com/data_structures/segment_tree.html) | 🎥 [Segment trees tutorial](https://www.youtube.com/watch?v=ciHThtTVNto) (Kunal Kushwaha, **Java**) | [Dynamic Range Minimum Queries](https://cses.fi/problemset/task/1649), [Hotel Queries](https://cses.fi/problemset/task/1143) |
| [ ] | Lazy propagation | ITMO EDU "Segment Tree" part 2, CPH ch. 28 | 🎥 [Lazy propagation, live coding](https://www.youtube.com/watch?v=rwXVCELcrqU) (Striver) | [Range Update Queries](https://cses.fi/problemset/task/1651), [Range Updates and Sums](https://cses.fi/problemset/task/1735) |
| [ ] | Sparse table | [CP-Algorithms: Sparse Table](https://cp-algorithms.com/data_structures/sparse-table.html) | 🎥 [Sparse table and RMQ](https://www.youtube.com/watch?v=0jWeUdxrGm4) (Errichto) | [Static Range Minimum Queries](https://cses.fi/problemset/task/1647) |
| [ ] | Tree diameter, subtree sizes | [USACO: Tree Diameter](https://usaco.guide/gold/tree-diameter), CPH ch. 14 | 🎥 [Tree diameter](https://www.youtube.com/watch?v=qNObsKl0GGY) (Kartik Arora) | [Tree Diameter](https://cses.fi/problemset/task/1131), [Tree Distances I](https://cses.fi/problemset/task/1132) |
| [ ] | Euler tour (flatten a tree into an array) | [USACO: Euler Tour](https://usaco.guide/gold/tree-euler), CPH ch. 18 | 🎥 [Euler tour: CSES Subtree Queries + Path Queries](https://www.youtube.com/watch?v=XqkneOGIJG4) (Not A Boring Developer, Hindi) | [Subtree Queries](https://cses.fi/problemset/task/1137), [Path Queries](https://cses.fi/problemset/task/1138) |
| [ ] | LCA with binary lifting | [USACO: Binary Jumping](https://usaco.guide/plat/binary-jump), [CP-Algorithms: LCA](https://cp-algorithms.com/graph/lca_binary_lifting.html) | 🎥 [Binary lifting](https://www.youtube.com/watch?v=oib-XsjFa-M) (Errichto), 🎥 [LCA](https://www.youtube.com/watch?v=dOAxrhAUIhA) (Errichto) | [Company Queries I](https://cses.fi/problemset/task/1687), [Company Queries II](https://cses.fi/problemset/task/1688), [Distance Queries](https://cses.fi/problemset/task/1135) |

### Watch
- 🎥 CodeNCode: *Segment Tree* (English). Step by step from zero. https://www.youtube.com/playlist?list=PL5DyztRVgtRWt0Kgy7fCN9OSPgr6AI3DO
- 🎥 WilliamFiset (English, code is in **Java**). Fenwick tree and other data structure videos. https://www.youtube.com/@WilliamFiset-videos/playlists
- 🎥 Kartik Arora: *DP on Trees (Beginner to advanced)* (English). Solves the **exact CSES tree problems** listed below. https://www.youtube.com/playlist?list=PLb3g_Z8nEv1j_BC-fmZWHFe6jmU_zv-8s

### Problems: CSES Range Queries
- [ ] Static Range Minimum Queries (sparse table)
- [ ] Dynamic Range Sum Queries (Fenwick)
- [ ] Dynamic Range Minimum Queries (segment tree)
- [ ] Range Xor Queries
- [ ] Range Update Queries
- [ ] Hotel Queries (segment tree descent)
- [ ] List Removals
- [ ] Salary Queries

### Problems: CSES Tree Algorithms
- [ ] Subordinates
- [ ] Tree Matching
- [ ] Tree Diameter
- [ ] Tree Distances I
- [ ] Tree Distances II (rerooting)
- [ ] Company Queries I (binary lifting)
- [ ] Company Queries II (LCA)
- [ ] Distance Queries
- [ ] Counting Paths
- [ ] Subtree Queries (Euler tour + Fenwick)

### Problems: Codeforces
- [ ] 339D Xenia and Bit Operations (segment tree)
- [ ] 1324F Maximum White Subtree (rerooting)
- [ ] 1092F Tree with Maximum Cost (rerooting)

Then: filter **rating 1600–1800**, **mixed tags** (don't pick a tag, so you must work out the topic yourself). Solve **150 more**.

**Exit test:** stable rating around 1700. You solve Div 2 C in most contests and D sometimes.

---

## Phase 6: Mastery and speed (Months 20–24) → target rating 1800–1900

### Learn
1. **Combinatorics with mod**: factorials, modular inverse, nCr % MOD
2. **Harder DP**: bitmask DP, digit DP, DP on trees
3. **Strings**: prefix function (KMP), Z-function, string hashing
4. Problem patterns: "fix one element and count the rest", "think backwards", "contribution technique"

### Reading list: Expert → Candidate Master (1750 → 1900)

| Done | Topic | Read | Watch | Practice same day |
|---|---|---|---|---|
| [ ] | Combinatorics, nCr % MOD | [USACO: Combinatorics](https://usaco.guide/gold/combo), [CP-Algorithms: Binomial coefficients](https://cp-algorithms.com/combinatorics/binomial-coefficients.html), CPH ch. 22 | 🎥 [nCr mod p with Fermat](https://www.youtube.com/watch?v=FMBW7m1Wap0) (codestorywithMIK, Hindi) | [Binomial Coefficients](https://cses.fi/problemset/task/1079), [Distributing Apples](https://cses.fi/problemset/task/1716) |
| [ ] | Modular inverse | [CP-Algorithms: Modular Inverse](https://cp-algorithms.com/algebra/module-inverse.html) | 🎥 [Modular inverse](https://www.youtube.com/watch?v=Gd9w8m-klho) (Luv, Hindi) | [Creating Strings II](https://cses.fi/problemset/task/1715) |
| [ ] | Bitmask DP | [USACO: Bitmask DP](https://usaco.guide/gold/dp-bitmasks) | 🎥 [DP with bitmasking #1](https://www.youtube.com/watch?v=685x-rzOIlY) (Kartik Arora) | [Elevator Rides](https://cses.fi/problemset/task/1653), [DP O Matching](https://atcoder.jp/contests/dp/tasks/dp_o) |
| [ ] | Digit DP | [USACO: Digit DP](https://usaco.guide/gold/digit-dp) | 🎥 [Intro to digit DP](https://www.youtube.com/watch?v=heUFId6Qd1A) (Kartik Arora) | [Counting Numbers](https://cses.fi/problemset/task/2220), [DP S Digit Sum](https://atcoder.jp/contests/dp/tasks/dp_s) |
| [ ] | DP on trees | [USACO: DP on Trees](https://usaco.guide/gold/dp-trees), [All Roots](https://usaco.guide/gold/all-roots) (rerooting) | 🎥 [Tree Matching](https://www.youtube.com/watch?v=RuNAYVTn9qM) (Kartik Arora) | [Tree Matching](https://cses.fi/problemset/task/1130), [Tree Distances II](https://cses.fi/problemset/task/1133), [DP P Independent Set](https://atcoder.jp/contests/dp/tasks/dp_p) |
| [ ] | KMP (prefix function) | [CP-Algorithms: Prefix function](https://cp-algorithms.com/string/prefix-function.html), CPH ch. 26 | 🎥 [KMP string matching](https://www.youtube.com/watch?v=V5-7GzOfADQ) (Abdul Bari) | [String Matching](https://cses.fi/problemset/task/1753), [Finding Borders](https://cses.fi/problemset/task/1732) |
| [ ] | Z-function | [CP-Algorithms: Z-function](https://cp-algorithms.com/string/z-function.html) | 🎥 [Z algorithm](https://www.youtube.com/watch?v=CpZh4eF8QBw) (Tushar Roy) | [Finding Periods](https://cses.fi/problemset/task/1733), [126B Password](https://codeforces.com/problemset/problem/126/B) (1700) |
| [ ] | String hashing | [USACO: Hashing](https://usaco.guide/gold/hashing), [CP-Algorithms: String Hashing](https://cp-algorithms.com/string/string-hashing.html) | 🎥 [Rolling hashes](https://www.youtube.com/watch?v=rA1ZevamGDc) (Algorithms Live!) | [Palindrome Queries](https://cses.fi/problemset/task/2420), [271D Good Substrings](https://codeforces.com/problemset/problem/271/D) (1800) |

### Watch
- 🎥 Kartik Arora: *DP with Bitmasks* (English): https://www.youtube.com/playlist?list=PLb3g_Z8nEv1icFNrtZqByO1CrWVHLlO5g
- 🎥 Kartik Arora: *Digit DP* (English): https://www.youtube.com/playlist?list=PLb3g_Z8nEv1hB69JL9K7KfEyK8iQNj9nX
- 🎥 Colin Galen: *Competitive Programming: How to Learn from Contests* (English): https://www.youtube.com/watch?v=E-aylp6MZnM

### Problems: CSES
- [ ] Binomial Coefficients
- [ ] Creating Strings II
- [ ] Distributing Apples
- [ ] Christmas Party
- [ ] Elevator Rides (bitmask DP)
- [ ] Counting Tilings (bitmask DP)
- [ ] Counting Numbers (digit DP)
- [ ] String Matching (KMP / Z)
- [ ] Finding Borders
- [ ] Word Combinations (DP + trie)

### Problems: AtCoder DP Contest (rest)
- [ ] M Candies (prefix sums in DP)
- [ ] N Slimes (interval DP)
- [ ] O Matching (bitmask DP)
- [ ] P Independent Set (tree DP)
- [ ] S Digit Sum (digit DP)

### Problems: Codeforces
- [ ] 300C Beautiful Numbers (nCr mod p)
- [ ] 271D Good Substrings (hashing)

### Training style for this phase
- **2 virtual contests a week** (old Div 2 rounds). Upsolve **every** problem up to one level above your last solved problem.
- Solve problems rated **1700–2000**, mixed tags.
- Re-solve your notebook's "failed" list every month.

**Exit test:** rating 1800+ and Div 2 A–D solved in most contests.

---

## 4. Contest strategy

- Read A, B, and C before coding anything. Sometimes C is easier for you than B.
- **Test the samples locally** before submitting. Also try edge cases: `n = 1`, all values equal, the largest values (overflow?).
- Wrong Answer? Re-read the statement first. Most WAs come from a misread line.
- Stuck for 20+ minutes? Move to the next problem, then come back.
- After the contest: read the editorial for every problem you didn't solve, then **upsolve**.
- Rating drops are normal. Judge your progress over **10 contests**, not 1.

---

## 5. Progress log

| Month | Phase | Problems solved (total) | Rating | Note |
|---|---|---|---|---|
| 1 | 1 | | | |
| 2 | 1 | | | |
| 3 | 1 | | | |
| 4 | 2 | | | |
| 5 | 2 | | | |
| 6 | 2 | | | |
| 7 | 3 | | | |
| 8 | 3 | | | |
| 9 | 3 | | | |
| 10 | 4 | | | |
| 11 | 4 | | | |
| 12 | 4 | | | |
| 13 | 4 | | | |
| 14 | 4 | | | |
| 15 | 5 | | | |
| 16 | 5 | | | |
| 17 | 5 | | | |
| 18 | 5 | | | |
| 19 | 5 | | | |
| 20 | 6 | | | |
| 21 | 6 | | | |
| 22 | 6 | | | |
| 23 | 6 | | | |
| 24 | 6 | | | |

Rough total by month 24: **about 900–1000 problems**.

---

## 6. Free resources (all in one place)

| Resource | Use it for |
|---|---|
| CSES Problem Set (cses.fi/problemset) | Classic must-know problems, one per idea |
| Codeforces Problemset (rating + tag filters) | Volume practice |
| Codeforces EDU, ITMO Academy pilot course | Binary search, two pointers, DSU, segment tree |
| USACO Guide (usaco.guide) | Topic-by-topic lessons, Bronze → Platinum |
| CP-Algorithms (cp-algorithms.com) | Exact algorithm explanations |
| Competitive Programmer's Handbook (Laaksonen) | Free book covering most of phases 1–5 |
| AtCoder DP Contest (atcoder.jp/contests/dp) | Learning DP step by step |
| AtCoder Beginner Contests (ABC) | Weekly clean practice contests, good for phases 1–4 |

---

## 7. YouTube channels (the popular ones)

**Rule:** watch one video, then **solve problems on that topic the same day**. Only watching videos does not raise your rating.

| Channel | Language | Best for | Link |
|---|---|---|---|
| Errichto | English | Binary search, DP, prefix sums. Red coder, very clear. | https://www.youtube.com/@Errichto |
| Striver (take U forward) | English | Full DP, graph, and binary search series. Shows **Java** code. | https://www.youtube.com/@takeUforward |
| WilliamFiset | English | Graphs and data structures with animations. Code is in **Java**. | https://www.youtube.com/@WilliamFiset-videos |
| Kunal Kushwaha | English | Java basics + DSA from zero. All in **Java**. | https://www.youtube.com/@KunalKushwaha |
| Abdul Bari | English | Classic algorithm theory (complexity, greedy, DP) | https://www.youtube.com/@abdul_bari |
| Kartik Arora | English | CSES solutions, DP on trees, bitmask DP, digit DP | https://www.youtube.com/@AlgosWithKartik |
| CodeNCode | English | Segment tree and other topic series | https://www.youtube.com/playlist?list=PL5DyztRVgtRWt0Kgy7fCN9OSPgr6AI3DO |
| Colin Galen | English | How to practice, mindset, roadmaps | https://www.youtube.com/@ColinGalen |
| Luv | Hindi | Full CP course from zero, number theory | https://www.youtube.com/@iamluv |
| Aditya Verma | Hindi | DP patterns (knapsack family) | https://www.youtube.com/@TheAdityaVerma |
| Priyansh Agarwal / TLE Eliminators | Hindi/English | Codeforces roadmaps, rating-wise problem sheets | https://www.youtube.com/@PriyanshAgarwal |

Most of these channels write C++. The **ideas are the same in Java**: watch the explanation, then write the code yourself in Java.

---

## 8. Code from Masters and Grandmasters

The ranks are each person's **highest** Codeforces rank (checked on the Codeforces API in December 2026). All the code is C++, except uwi's.

**Rule:** never copy a library you couldn't write yourself. Write your own version first, then compare it with theirs.

| Repo | Whose | Video to watch with it | Use it from |
|---|---|---|---|
| [Errichto/youtube](https://github.com/Errichto/youtube) | Errichto, Legendary Grandmaster | His CSES and testing videos (Phase 1). Channel: https://www.youtube.com/@Errichto | **Phase 1 (now)** |
| [codeforces.com/submissions/uwi](https://codeforces.com/submissions/uwi) | uwi, International Grandmaster (**Java**) | — | **Phase 1 (now)**, for style |
| [cp-algorithms](https://github.com/cp-algorithms/cp-algorithms) | Community (source of cp-algorithms.com) | — | Phase 2: look up the theory of a topic |
| [ShahjalalShohag/code-library](https://github.com/ShahjalalShohag/code-library) | Shahjalal Shohag (YouKn0wWho), Grandmaster | — | Phase 3: a huge library, organised by topic |
| [bqi343/cp-notebook](https://github.com/bqi343/cp-notebook) | Benq, Legendary Grandmaster | Pairs with USACO Guide (he co-wrote it) | Phase 3 |
| [atcoder/ac-library](https://github.com/atcoder/ac-library) | AtCoder (official) | Practice contest: https://atcoder.jp/contests/practice2 | Phase 5: segment tree, DSU, modint |
| [the-tourist/algo](https://github.com/the-tourist/algo) | tourist, Legendary Grandmaster | — | Phase 5: study his style |
| [nealwu/competitive-programming](https://github.com/nealwu/competitive-programming) | Neal Wu, Legendary Grandmaster | Contest screencasts: https://www.youtube.com/@NealWuProgramming | Phase 5 |
| [ecnerwala/cp-book](https://github.com/ecnerwala/cp-book) | ecnerwala, Legendary Grandmaster | Screencasts, e.g. https://www.youtube.com/watch?v=CBoukFNzHMA | Phase 6 |
| [kactl](https://github.com/kth-competitive-programming/kactl) | KTH ICPC team | — | Phase 6: advanced team notebook |
