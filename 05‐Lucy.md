# Lucy

github: [wl3512-lab](https://github.com/wl3512-lab) ·
classwork repo: [molab-2026-ima-wl3512-lab](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab)

**Languages I've used:** JavaScript / p5.js the most (creative coding, a browser game, a Next.js app), some Python, Arduino C for a physical computing project. Swift is new.

**Favorite mobile app:** I Am Sober. It is a recovery app but the habit design is the best I have seen anywhere: it asks you *why* before day one and shows that answer back to you on bad days. I borrowed the pattern for a gym app.

**Final project concept (early):** a phone-only gym logger you can run one-handed between sets, offline in a basement weight room. Might rebuild a web version I already have as a native SwiftUI app so I can use haptics and the rest timer properly.

## Weekly practice tracker

Running summary of Swift practice and what shipped each week. Hours are practice only (100 Days of SwiftUI, TRY exercises, Unwrap); the project column is the graded homework.

| Week | Swift practice | Hrs | Project | Status |
| --- | --- | --- | --- | --- |
| 01 | 100 Days, Days 1–7 (fundamentals) | 6.5 | [Text art playground](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week01/MyPlayground.playground) | Submitted |
| 02 | 100 Days, Days 8–14 (closures, structs, protocols, optionals) | 7.5 | [UIRender image playground](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week02) | Submitted |
| 03 | Unwrap review + TRY exercises + Days 15–16 (first SwiftUI) | 4.5 | [Canvas-Explore, multi-view](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/week03/homework-week3) | Submitted late |
| 04 | Days 17–19 (WeSplit finish, Guess the Flag) — planned | — | Time / audio app, 2+ pages — not started | In progress |

Running total: 18.5 hours of fundamentals practice. Days 1–16 of 100 Days of SwiftUI complete.

## How I'm approaching Swift fundamentals

I picked option 2, [100 Days of SwiftUI](https://www.hackingwithswift.com/100/swiftui), Days 1–14, because each day is about an hour and ends in a checkpoint I can't fake. I do the day's videos in a playground with the video paused, retype every example instead of copying, then do the checkpoint on paper first. When I hit an error I paste the exact message into a `// ERROR:` comment above the line so I can find it again for this page.

Plan: Days 1–7 in week 1, Days 8–14 in week 2, week 3 is review (Unwrap app + the TRY exercises) plus starting SwiftUI. Coming from JavaScript the syntax is not the hard part; the type system and optionals are.

## Week 01

**Part 1 — Swift fundamentals**

100 Days of SwiftUI, Days 1–7 — https://www.hackingwithswift.com/100/swiftui

| Day | Topic | Hours | Issues / errors |
| --- | --- | --- | --- |
| 1 | Variables, constants, strings, Int / Double | 1.0 | `let` vs `var` is fine. Tried `name[0]` on a String and got `'subscript(_:)' is unavailable: cannot subscript String with an Int`. Strings are not arrays in Swift; this bit me again in Part 2. |
| 2 | Booleans, string interpolation, Checkpoint 1 | 0.75 | Checkpoint 1 (Celsius → Fahrenheit): `Int * Double` does not compile, `Binary operator '*' cannot be applied to operands of type 'Int' and 'Double'`. Swift never auto-converts number types, had to wrap in `Double()`. |
| 3 | Arrays, dictionaries, sets, enums | 1.25 | `array.randomElement()` returns an optional, so appending it to a string failed with `value of optional type 'Character?' must be unwrapped`. Used `!` for now, came back to it on Day 14. Dictionary lookups are optional too, `dict["key", default: 0]` fixes it. |
| 4 | Type annotations, Checkpoint 2 | 0.5 | Easy day. Checkpoint 2 (unique items in an array) is just `Set(array).count`. |
| 5 | if / switch / ternary | 0.75 | `switch` must be exhaustive, `switch must be exhaustive` error until I added `default:`. No fallthrough by default, opposite of JS. Ternary reads the same. |
| 6 | for / while loops, break / continue, Checkpoint 3 (FizzBuzz) | 1.0 | `for i in 0..<width` where `i` is unused gives a yellow warning, `immutable value 'i' was never used; consider replacing with '_'`. Ranges: `0..<n` vs `0...n` off-by-one on the triangle in Part 2. |
| 7 | Functions, parameters, return values, tuples, argument labels | 1.25 | Argument labels: calling `shade(t)` failed with `missing argument label 't:'` until I wrote `func shade(_ t: Double)`. Tuples for multiple returns are nice. |

Total hours: 6.5

**Part 2 — Text art playground**

[Week01/MyPlayground.playground](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week01/MyPlayground.playground)
— variables, for-loops and functions; sine-wave shading, a triangle, and a random band.

Issues / errors:

- Wanted `palette[i]` to pick a shade character. Same String-subscript error as Day 1. Wrote a `charAt(_:_:)` helper using `s.index(s.startIndex, offsetBy:)` and `% s.count` so it wraps instead of crashing on `String index is out of bounds`.
- `sin(Double(x) / 4.0)` gives -2…2 when two waves are summed; forgot to normalise and every character came out as the darkest block. Mapped to 0…1 with `(a + 2) / 4` before calling `shade`.
- Rounding `Double` → `Int` truncates, so the lightest shade barely appeared. Added `+ 0.5` before `Int()`.
- The triangle row loop used `0...y` and printed one extra character per row. Changed to `0..<y`.
- AI (Claude) helped with the checkerboard modulo trick and with git; noted in the playground header.

## Week 02

**Part 1 — Swift fundamentals**

100 Days of SwiftUI, Days 8–14

| Day | Topic | Hours | Issues / errors |
| --- | --- | --- | --- |
| 8 | Default parameter values, throwing functions, Checkpoint 4 | 1.0 | `do / try / catch`: calling a throwing function without `try` fails with `call can throw but is not marked with 'try'`. Checkpoint 4 (integer square root) took a while because I kept looping to `number` instead of `1...100`. |
| 9 | Closures, passing functions as parameters, trailing closures, Checkpoint 5 | 1.5 | Hardest day so far. `{ (a: Int, b: Int) -> Bool in ... }` syntax is a lot. `sorted { $0 < $1 }` clicked once I saw it was the same as JS arrow functions. Checkpoint 5 (`filter` → `sorted` → `map` chain) worked first try after writing it as three lines, then collapsed. |
| 10 | Structs, computed properties, property observers, initializers | 1.0 | Got `cannot use mutating member on immutable value` when calling a method that changes a property. Had to mark the method `mutating` and the instance `var`. `didSet` is basically a watcher, useful. |
| 11 | Access control, static properties, Checkpoint 6 | 0.75 | Checkpoint 6 (Car struct with gears): `private(set)` so the gear can be read but only changed through the method. Static `let` for constants that belong to the type. |
| 12 | Classes, inheritance, init, deinit, copying | 1.0 | Subclass `init` failed with `'super.init' isn't called on all paths` until I called `super.init` last. The struct copy vs class reference difference is the thing I need to remember for SwiftUI. |
| 13 | Protocols, extensions, protocol extensions, Checkpoint 8 | 1.0 | Protocol property needs `{ get }` or `{ get set }`, wrote `var name: String` and got `property in protocol must have explicit { get } or { get set } specifier`. Extensions on `Int` and `String` feel like a superpower. |
| 14 | Optionals, unwrapping, `if let` / `guard let`, nil coalescing, optional chaining, `try?` | 1.25 | Finally fixed the Week 01 `randomElement()!`: `if let c = palette.randomElement()` or `?? "░"`. `guard let` must exit the scope, error `'guard' body must not fall through`. |

Total hours: 7.5

**Part 2 — Image playground (Option 2, UIRender)**

[Week02/RenderHomework.playground](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week02)
— a 2000×2000 `UIGraphicsImageRenderer` image: dark background, an 8×8 grid of randomly sized circles in a pink–magenta hue range, an SF Symbol `sparkles` in the middle, and my name drawn as an `NSAttributedString`. Saved as a PNG to the playground's Documents folder.

Issues / errors:

- `CGRect` wants `CGFloat` but my grid math was in `Double`. It compiled anyway on Apple Silicon (they are the same type on 64-bit) but I kept `Double` everywhere so I did not have to think about it.
- `UIImage(systemName: "sparkles")` is optional. Force-unwrapped it because the symbol name is fixed, after Day 14 I know that is the one case where `!` is fine.
- The symbol rendered black. Needed `.withTintColor(.white, renderingMode: .alwaysOriginal)`; without `.alwaysOriginal` the tint is ignored when drawn manually.
- `UIColor(hue:saturation:brightness:alpha:)` hue is 0–1, not 0–360. My first pass used `Double.random(in: 270...360)` and everything came out red.
- The `pngData()` write path is inside the playground sandbox. Printed the `cp` command so I can copy the file to Downloads instead of hunting for it.
- Claude helped with the repo layout and pushing; noted in the playground header.

## Week 03

**Part 0 — TRY exercises** (no AI, on paper first)

Did the first block of `TRY:` exercises in [00-molab-2026-jht](https://github.com/molab-itp/00-molab-2026-jht). ~1.5 hours. Missed the one about reversing words in a sentence on paper, I split on `" "` and reversed the characters instead of the words. `sentence.split(separator: " ").reversed().joined(separator: " ")` is the fix.

**Part 1 — review + SwiftUI start**

| What | Hours | Notes |
| --- | --- | --- |
| Unwrap app, Swift fundamentals review | 1.0 | Scored worst on closures and optionals, which matches Days 9 and 14 above. Redid both. |
| In-class counter app | 0.5 | First `@State`: a count, two buttons, and an SF Symbol that swaps on `count == 0`. Small, but it is the first time the view redrew because a value changed rather than because I told it to. |
| Days 15–16 of 100 Days (Swift review day + WeSplit) | 2.0 | First real SwiftUI: `@State`, `Form`, `NavigationStack`, `Picker`. The `some View` return type and the trailing-closure `body` are Day 9 and Day 13 showing up again. |

**Part 2 — multi-view Canvas app**

[week03/homework-week3](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/week03/homework-week3) — built on [03-Canvas-Explore](https://github.com/molab-itp/03-Canvas-Explore). A `TabView` with four screens:

- **10 Print** — the whole grid of random diagonals generated up front into a 2D `[[TenPrintCell]]`, then drawn in one `Canvas` pass. Model and rendering kept separate on purpose.
- **Circles** — 80 circles, each with random centre, radius, colour and opacity, held in an array of `CircleSpec` and redrawn by a Regenerate button.
- **Animated** — the same 10PRINT idea driven forward one slash per `TimelineView` tick, then cleared and restarted.
- **Shapes** — the starter view, kept as a fourth tab.

Issues / errors:

- Answered my own question from last week: the `Canvas` closure runs on every redraw, so anything random generated *inside* it reshuffles constantly. Storing the array in `@State` and only regenerating on `onAppear` or a button press is what makes the image hold still.
- `Canvas` has no size until it is laid out, so the grid maths ran against zero. Wrapping it in `GeometryReader` and capturing `geo.size` in `onAppear` fixed it.
- Grid coordinates to canvas points: `x = col * cellSize`, not `col * ncols`. Off by a whole grid the first time.
- `build/` ended up inside the project folder and nearly got committed. It is already in `.gitignore`; I had added the folder before that line existed.

Submitted late — the app was finished on my laptop on the 21st but I did not push it until the 24th.

## Week 04

**Assignment:** a SwiftUI app of my own using time and/or audio playback, at least two pages. [Details](https://github.com/molab-itp/content-2026-ima/blob/main/weeks/04_swiftui.md#homework-week04)

**Plan:** a rest timer, taken out of the gym app I keep describing as a final project. Page one is the timer itself (a ring that drains, a short tone when it ends); page two is the set of presets you pick from and edit. That gives me `TimelineView` again from Week 03, plus `AVAudioPlayer` and the background-audio question, and it is a piece of the final project rather than a throwaway.

Practice: Days 17–19 of 100 Days (finish WeSplit, Guess the Flag) for `@State` in lists and navigation between pages.

Questions for class:

- Does a `Timer` keep firing when the app goes to the background, or do I need to record the end time and recompute on return?
- For a short end-of-rest sound, is `AVAudioPlayer` the right tool or is there something lighter for one-shot system sounds?
- `Double` vs `CGFloat`: still unsure whether this matters in SwiftUI or whether I can ignore it.
