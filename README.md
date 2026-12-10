# Codeforces Roadmap: Newbie → Expert (Java, 24 months)

Goal: reach **Expert (rating 1600+)** by about month 14–16, then use the remaining time to get **stable at 1700–1900**.

Time needed: about **10–12 hours a week** (1.5 hours on weekdays, plus a contest on the weekend).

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

**Exit test:** you can read input, print output, and get "Accepted" without help.

---

## Phase 1: Newbie basics (Months 1–3) → target rating 1000–1100

### Learn
- Java basics for contests: loops, `if`, arrays, `String`, `char` math (`c - 'a'`), `long`
- Simple math: even/odd, `%` (remainder), divisibility, min/max, ceiling division `(a + b - 1) / b`
- "Implementation" problems: just do exactly what the statement says, carefully

### Where to learn
- **USACO Guide → Bronze** (https://usaco.guide/bronze): read "Time Complexity", "Simulation", "Complete Search", "Sorting"
- Book: **Competitive Programmer's Handbook** (Antti Laaksonen, free PDF), chapters 1–3

### Watch
- 🎥 Kunal Kushwaha Java + DSA course (English, **Java**): videos on arrays, strings, and time complexity. https://www.youtube.com/playlist?list=PL9gnSGHSqcnr_DxHsP7AW9ftq0AtAyYqJ
- 🎥 Abdul Bari: *Algorithms* (English). Watch the first videos, on time complexity. https://www.youtube.com/playlist?list=PLDN4rrl48XKpZkf03iYFl-O29szjTrs_O
- 🎥 Luv: *Competitive Programming/DSA Course* (Hindi). Watch the early episodes on time complexity and basics. https://www.youtube.com/playlist?list=PLauivoElc3ggagradg8MfOZreCMmXMmJ-

### Problems: CSES Introductory
- [ ] Weird Algorithm
- [ ] Missing Number
- [ ] Repetitions
- [ ] Increasing Array
- [ ] Permutations
- [ ] Number Spiral
- [ ] Two Knights
- [ ] Two Sets
- [ ] Bit Strings
- [ ] Trailing Zeros
- [ ] Coin Piles
- [ ] Palindrome Reorder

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

### Where to learn
- USACO Guide → **Silver**: "Prefix Sums", "Two Pointers", "Binary Search", "Sorting with Custom Comparators", "Greedy"
- **Codeforces EDU → ITMO Academy pilot course** (codeforces.com/edu/courses): "Two Pointers Method", "Binary Search". Do the steps in order.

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

### Where to learn
- **CP-Algorithms** (cp-algorithms.com): "Euclidean algorithm", "Sieve of Eratosthenes", "Binary Exponentiation"
- Competitive Programmer's Handbook, chapters on number theory and bit manipulation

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

**Where:** USACO Guide Gold → "Introduction to DP", "Knapsack DP", "Paths on Grids", "LIS"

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
- [ ] Grid Paths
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

**Where:** USACO Guide Silver → "Graph Traversal", "Flood Fill"; Gold → "Shortest Paths", "Topological Sort", "DSU". ITMO EDU → "Disjoint Sets Union".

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

### Where
- **ITMO EDU → "Segment Tree" (part 1 and part 2)**. This is the best free course for it.
- CP-Algorithms: "Fenwick Tree", "Segment Tree", "LCA (binary lifting)"
- USACO Guide Gold → "Point Update Range Sum", "Tree Euler Tour"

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

### Where
- CP-Algorithms: "Modular Inverse", "Prefix function", "Z-function", "String Hashing"
- USACO Guide Gold/Platinum for bitmask DP and digit DP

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
