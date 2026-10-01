# Lucy

github: [wl3512-lab](https://github.com/wl3512-lab) · repo: [molab-2026-ima-wl3512-lab](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab)

- **coded before:** mostly JS / p5.js, some Python, a bit of Arduino. swift is new
- **fav app:** I Am Sober. on day one it asks *why* you're quitting and shows it back to you on bad days. stole that idea for a gym app
- **final project idea:** a one-handed gym logger that works offline in a basement gym. maybe a native version of a web app I already made (haptics + rest timer)

## tracker

| week | practice | hrs | project |
| --- | --- | --- | --- |
| 01 | 100 Days, days 1–7 | 6.5 | [text art playground](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week01/MyPlayground.playground) |
| 02 | 100 Days, days 8–14 | 7.5 | [image playground](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week02) |
| 03 | Unwrap + TRY + days 15–16 | 4.5 | [Canvas-Explore](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/week03/homework-week3) |
| 04 | – | – | [SongPlayer](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week04) |

18.5 hrs of practice so far, days 1–16 of [100 Days of SwiftUI](https://www.hackingwithswift.com/100/swiftui) done.
how I learn: ~1 hr a day, retype every example, checkpoints on paper first. coming from JS the syntax is fine, types + optionals are the hard part

## week 04: SongPlayer

[Week04](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week04): a music app with 2 pages

- **page 1:** playlist with 3 songs (Daft Punk, Young Thug, a free Pixabay track), song lengths + total time, and a mini player bar at the bottom
- **page 2:** now playing. cover, progress slider with elapsed / remaining time (drag to skip around), play/pause, back/next. the next song plays when one ends
- audio is `AVAudioPlayer`, time is a `Timer` ticking 4x a sec to move the slider
- the slider keeps its own value while you drag so the timer doesn't yank it back, then it seeks when you let go
- claude set up the xcode project and wrote most of the code this week, I picked the songs

questions:
- `Timer` vs `TimelineView` (used that last week) for a progress bar, which is better?
- is it ok to have real songs in a public class repo?

## week 03: Canvas-Explore

[week03](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/week03/homework-week3): built on [03-Canvas-Explore](https://github.com/molab-itp/03-Canvas-Explore). tab view with 4 screens: 10 print grid, random circles, animated 10 print (`TimelineView`), and the starter shapes

- TRY exercises on paper (~1.5 hr). messed up reversing words, I reversed the letters lol. fix: `split(separator: " ").reversed().joined(separator: " ")`
- Unwrap review: worst at closures + optionals, redid both
- first `@State` with the counter app in class, then WeSplit (days 15–16)
- random stuff made inside `Canvas` reshuffles on every redraw → keep it in `@State`
- `Canvas` has no size until layout → `GeometryReader`
- almost committed the `build/` folder, oops

questions:
- does the `Canvas` closure rerun on every redraw? (pretty sure yes)
- `Double` vs `CGFloat`, does it matter in SwiftUI?

## week 02: image playground

[Week02](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week02): 2000×2000 `UIGraphicsImageRenderer` image, 8×8 grid of random pink/magenta circles, `sparkles` symbol in the middle, my name in text, saved as a png

- days 8–14. closures (day 9) were the hardest, `sorted { $0 < $1 }` clicked once I saw it's just a JS arrow function
- hit `mutating`, `super.init` order, and protocol `{ get }` errors, all fixed
- symbol drew black → needed `.alwaysOriginal` for the tint to work
- hue is 0–1 not 0–360, so everything came out red at first
- claude helped with the repo layout + pushing

## week 01: text art playground

[Week01](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week01/MyPlayground.playground): sine-wave shading, a triangle, and a random band, all in text characters

- days 1–7 of 100 Days
- `name[0]` doesn't work on strings in swift, wrote a little `charAt` helper
- `Int * Double` won't compile, swift never converts number types for you
- `0...y` vs `0..<y` off-by-one on the triangle
- forgot to normalize the sine waves so everything was the darkest block
- claude helped with the checkerboard trick + git
