<h2><strong>Week 1 Swift Basics</strong></h2>
<p>A lot of the stuff I learned in Swift Basics part of the course was easy because I knew most of them.</p>
<ol>
<li>Variables</li>
</ol>

Variables / constants | var can change, let cannot
-- | --
Strings / numbers | Int, Double, String; Swift won’t mix Int and Double implicitly
Booleans | true / false; used to drive conditions
String interpolation | Insert values into text with \(value)
Type annotations | Explicit type: let age: Int = 30 (usually inferred)
  |  


<h1>Week 1</h1>
<p>Did assignment 1 based on the lessons I learned on Swift Basics</p>
<p>Used var and let and also time tracking function</p>
<p><strong>func</strong> generateFoodLine(_ numberOfFoods: Int) {</p>
<p><strong>var</strong> foodLine = &quot;&quot;</p>
<p><strong>for</strong> _ <strong>in</strong> 0..&lt;numberOfFoods {</p>
<p><strong>let</strong> randomIndex = Int.random(in: 0..&lt;foodEmojis.count)</p>
<p>foodLine += charAt(foodEmojis, randomIndex)</p>
<p>}</p>
<p>Food emojis of food you would eat for breakfast/lunch/dinner shows up depending on what time of the day you visit the website.</p>
<p><img src="attachment:c54abfbe-fcfc-4117-8eaa-dba9519ce494:Screenshot_2026-11-19_at_7.30.13_PM.png" alt="Screenshot 2026-11-19 at 7.30.13 PM.png"></p>
<h1>Week 2 SwiftUI XCode</h1>
<p>How the files are structured</p>
<ul>
<li>WeSplitApp.swift contains code for launching your app. If you create something when the app launches and keep it alive the entire time, you’ll put it here.</li>
<li>ContentView.swift contains the initial user interface (UI) for your program, and is where we’ll be doing all the work in this project.</li>
<li>Assets.xcassets is an <em>asset catalog</em> – a collection of pictures that you want to use in your app. You can also add colors here, along with app icons, iMessage stickers, and more.</li>
<li>Preview Content is a group, with Preview Assets.xcassets inside – this is another asset catalog, this time specifically for example images you want to use when you’re designing your user interfaces, to give you an idea of how they might look when the program is running.</li>
</ul>
<p>Forms: scrolling lists of static controls like text and images, but can also include user interactive controls like text fields, toggle switches, buttons, and more.</p>
<p>Use Secion { to section text lists into different parts</p>
<p><strong><code>@State</code></strong> allows us to work around the limitation of structs: we know we can’t change their properties because structs are fixed, but <strong><code>@State</code></strong> allows that value to be stored separately by SwiftUI in a place that <em>can</em> be modified.</p>
<p><strong><code>@State</code></strong> is specifically designed for simple properties that are stored in one view. As a result, Apple recommends we add <strong><code>private</code></strong> access control to those properties, like this: <strong><code>@State private var tapCount = 0</code></strong></p>
<p>Assignment 2 Ascii art example code</p>
<p><img src="attachment:d46e4e75-a42e-4eaf-ae41-4f59f9f21bbb:Screenshot_2026-09-16_at_1.19.24_PM.png" alt="Screenshot 2026-09-16 at 1.19.24 PM.png"></p>
<p><img src="attachment:f9a6241a-8b05-46f9-8d63-2a37604dd671:Screenshot_2026-11-19_at_7.31.04_PM.png" alt="Screenshot 2026-11-19 at 7.31.04 PM.png"></p>
<h1>Week 3</h1>
<p><img src="attachment:893c88a9-a0c6-42dc-ba49-475e9e068da3:Screenshot_2026-11-19_at_7.32.09_PM.png" alt="Screenshot 2026-11-19 at 7.32.09 PM.png"></p>
<p>This week, I learned how to use <strong>arrays, randomization, and Canvas in SwiftUI</strong> to generate different visual patterns. For my project, I created a friendship bracelet generator that displays three bracelets, each containing 12 diamond-shaped knots with randomized colors and patterns.</p>
<h3>Key Code Features</h3>
<p><strong>1. <code>TileData</code> Struct and Arrays</strong></p>
<p>I used a <code>TileData</code> struct to store the properties of each knot, including its pattern, color, accent color, and direction. The <code>makeTiles()</code> function organizes 36 knots into an array, allowing the program to manage each knot individually.</p>
<p><strong>2. <code>Int.random()</code> and <code>Bool.random()</code></strong></p>
<p>These functions are responsible for generating different bracelet designs. <code>Int.random()</code> randomly selects a pattern and accent color, while <code>Bool.random()</code> determines the direction of the stitch. This allows each bracelet to have a unique design every time it is generated.</p>
<p><strong>3. <code>Canvas</code> and <code>GraphicsContext</code></strong></p>
<p>I learned how to use <code>Canvas</code> to draw custom shapes rather than relying on predefined SwiftUI shapes. The <code>drawKnot()</code> function uses <code>Path</code> to create diamonds and stitches, while <code>GraphicsContext</code> fills and outlines them with different colors.</p>
<p><strong>4. <code>@State</code> for Interactive Updates</strong></p>
<p>One of the most important features I learned was <code>@State</code>, which allows SwiftUI to track changes in data and automatically update the interface.</p>
<pre><code class="language-swift">@State private var tiles: [TileData] = makeTiles()
</code></pre>
<p>When the user presses the &quot;Make Another&quot; button, the following code generates a new array:</p>
<pre><code class="language-swift">Button(&quot;Make Another&quot;) {
    tiles = makeTiles()
}
</code></pre>
<p>Because <code>tiles</code> is a state variable, SwiftUI redraws the Canvas using the newly generated patterns.</p>
<h3>Key Takeaway</h3>
<p>My biggest takeaway this week was understanding <strong>how data can control visual design in SwiftUI</strong>. Instead of manually drawing each bracelet, I used arrays and loops to organize the patterns, random functions to create variations, and <code>@State</code> to make the design interactive. I learned that combining these features allows me to create generative artwork where a simple user interaction produces a completely new visual result.</p>
<h1>Week 4</h1>
<p><img src="attachment:9cfb44e3-4daa-49d2-9f72-348c17a20679:Screenshot_2026-11-20_at_5.24.44_PM.png" alt="Screenshot 2026-11-20 at 5.24.44 PM.png"></p>
<p>Continuing off of my Week 1 project, I added a <strong>randomization function</strong> so that the users are able to get a recommendation for what to eat per meal.</p>
<h1>Week 5</h1>
<p><img src="attachment:e76f9433-9f4b-4280-aef6-c0e9b13bf33f:Screenshot_2026-11-20_at_5.28.08_PM.png" alt="Screenshot 2026-11-20 at 5.28.08 PM.png"></p>
<p><img src="attachment:712c74f5-9b97-4099-b7f1-bff949e8d006:Screenshot_2026-11-20_at_5.30.37_PM.png" alt="Screenshot 2026-11-20 at 5.30.37 PM.png"></p>
<p>This week, I built a functional swift app that will save your phone in situations before your phone completely becomes dysfunctional. I added the AudioState swiftUI feature where a sound plays after the phone detects the user’s phone is soaked in water.</p>
<h2>Challenge:</h2>
<p>The timer model was the most tricky to implement.</p>
<p><code>Timer.publish()</code> <strong>+</strong> <code>.onReceive()</code><br>
Creates a timer that checks every second and updates the countdown.</p>
<p><code>ProcessInfo.processInfo.thermalState</code><br>
Checks the system's thermal condition and identifies whether the device is running unusually hot.</p>
<p>However, this was a very practical project and it was fun to expand the features by brainstorming what might work alongside one feature (the water spill) I thought of initially when building this project.</p>
<p>I’ve encountered many situations where my phone needed immediate attention. I often find myself dropping my phone in the water, having dusts stuck on it, or it overheating when I use my phone for too long. Inspired by this clumsy nature of mine, I created an app for myself and others to navigate such situations with less panic, as this app will have every single information users need to know to do the right action when their phone is about to be broken completely.</p>
<h1>Week 6</h1>
<p><img src="attachment:d25eeb15-8033-4ebf-a4be-e76ecc5d5803:Screenshot_2026-11-20_at_5.40.18_PM.png" alt="Screenshot 2026-11-20 at 5.40.18 PM.png"></p>
<p>Adding on top of my previous week’s assignment, I added a history feature where you could add the date and time your phone was in danger and a calender where you can see your loggings for each incidents in one-view.</p>
<h1>Week 7</h1>
<p><img src="attachment:eb208ed2-d5f0-4187-b629-7952973e17d8:Screenshot_2026-11-20_at_5.43.53_PM.png" alt="Screenshot 2026-11-20 at 5.43.53 PM.png"></p>
<p>Combined PHphotopicker code and backGroundColorPicker code that were demonstrated to us in class. I also added a feature where the app tracks how many times a user generated background color.</p>
<h1>Week 8</h1>
<p><img src="attachment:f539000e-5ae2-4858-b60c-0bfa9bceed3d:IMG_4445.jpg" alt="IMG_4445.jpg"></p>
<h1>Week 9</h1>
<p>Firebase connect</p>
<h1>Week 10</h1>
<p1>Final Project Proposal:</p1>
<p2>An archival app that allows users to view archives of magazines with illustrated covers like Vogue, The New Yorker, or the New York Times and in addition to that, will have a colorpicker feature where users can extract colors used in the covers to save it to their color swatches. Will possibly add a feature where those colors become filters and can be applied when the user turns on the camera within the app.
It will not only show you the cover, but also information about the artist, when it was published, who was the editor at the time etc so users can feel like they actually traveled some time back alongside with the covers
</p2>
<h1>Week 11-13 (Final Project Development Weeks)</h1>
https://github.com/hungrykoala3/MoLAB-final <-- new private repo (added prof as a collaborator) 

I started to build a database from the archives I found on the internet. 

**Some challenges:**

**1. 348 Vogue covers have no palette yet.** 

725 of 1,073 got colors; the rest most likely failed to download because Wikimedia limited how fast the script could download images. This is easy to fix with a rerun that only fills in the missing ones. 

**2. Many Met requests failed.** 

The line 2895 could not be fetched means about 64% of Met lookups failed, which points to the Met throttling the requests. Most of those were the irrelevant results from the broad search, but some real New Yorker records may have been among them, so 21 is probably an undercount. 

**3. The New Yorker has no images, as predicted.** 

The Met doesn't release images of covers still under copyright. Those 21 will show as grey boxes with a date and artist, and no colors.

Each cover's 6 main colors come from k-means clustering, run byApple's built-in Core
Image filter; the same code runs in the builder (for archive covers) and on the phone (for
covers users add). File: CoverKit/PaletteExtractor.swift .
What k-means does

1. Treat every pixel as a point in color space (red, green, blue).
2. Place 6 cluster centers.
3. Assign each pixel to its nearest center, then move each center to the average of its
pixels.
4. Repeat ( passes = 10 ). The centers settle on the image's dominant colors, and the
share of pixels in each cluster is that color's weight.

## 5. CoverStore: the app's single source of truth

**CoverStore loads all three databases at launch and answers every question the screens
ask: what to show, how to search, what's saved, how to add a cover.** 

**Files: Zine/CoverStore.swift , Zine/Models.swift** 

**Code Highlight**

Observable state
@MainActor
@Observable
final class CoverStore {
private(set) var items: [CoverItem] = []
private(set) var favorites: Set<String>
private(set) var recentSearches: [String]
...
}
- **@Observable :** any view that reads store.items redraws automatically when it
changes. No manual refresh.
- **@MainActor :** all UI state changes happen on the main thread, which SwiftUI requires.
- **private(set)** : views can read the data but only the store can change it, so every
change goes through one place.
The app creates one store in ZineApp.swift and passes it down with
.environment(store) ; views get it with @Environment(CoverStore.self) .
Loading three databases into one list
items = load(vogueDB, .vogue) + load(newYorkerDB, .newYorker) + load(userDB,
.user)
Each cover is wrapped in a CoverItem together with its palette and its origin. The origin
matters: cover id 5 in the Vogue database and id 5 in user.db are different covers, so
[CoverItem.id](http://coveritem.id/) is "vogue-5" or "user-5" .

**One search bar, three kinds of search**
if let color = ColorQuery.parse(q) { // "red", "navy",
"#AA3355"
return items
.compactMap { item in item.colorDistance(to: color).map { (item, $0)
} }
.filter { $0.1 < 0.22 }
.sorted { $0.1 < $1.1 }
.map(\.0)
}
let matched = items.filter { $0.searchText.contains(q) } // zine name, date,
artist, title
- **Color search:** a color name or hex code becomes an RGB point. For each cover, the
distance from that point to its nearest palette color is measured: the square root of
(Δred² + Δgreen² + Δblue²). Covers within 0.22 are kept, closest first.
- **Text search:** everything searchable about a cover is joined into one lowercase string,
so "1917", "august" and "vogue" all work.
- **Sorting by color** uses the hue of each cover's dominant color, so the grid runs through
the rainbow; greys sort last.

**User-added covers ( addUserCover )**

1. Save the photo as a JPEG in the app's private folder, recorded as
local:user_covers/<uuid>.jpg (a relative path, because the absolute path changes
when the app is reinstalled).
2. Compute its palette on the phone with PaletteExtractor .
3. Insert a Cover into user.db with source: "user" and isVerified: false .
4. Reload, so the grid shows it with an Unverified badge.
existingIssue(magazine:date:) warns when the archive already has a cover for that
magazine and day. That's the app's answer to "how do you check what users submit?":
label it, keep it separate and private, and flag duplicates.

# Changes I made after Week 13 class

Challenge: I had issue with scraping The New Yorkers copies because of copyright issues, so I only had 8 copies of The New Yorker which is not enough archives. Hence, I added a section where you could browse The New Yorkers’ official cover website so users have the choice to directly visit the site and save the cover that they like, without having to leave the app.

**In-app New Yorker cover archive (Add Cover screen)**

- Added a "Find a cover" section to the Add Cover form (`AddCoverView.swift`) with a button that opens The New Yorker's official cover archive inside the app, so users don't have to switch to Safari.
- Built the in-app browser with Apple's `SFSafariViewController`. SwiftUI has no built-in equivalent that supports iOS 17, so I wrapped it in a small `UIViewControllerRepresentable` struct (`SafariView`) that SwiftUI can display.
- The browser opens as a sheet over the form, controlled by a `@State` variable (`showArchive`). Tapping the button also sets the zine picker to "The New Yorker" automatically.
- User flow: browse the archive → long-press a cover → Save to Photos → close the browser → choose the image with the existing photo picker → save it to the private gallery, marked Unverified.
- Design reasoning: the app only links to the official site; it doesn't download, store or redistribute New Yorker images. Users save covers for their own private gallery, which keeps the app clear of the copyright and scraping problems that ruled out building a New Yorker archive directly.
- Requirements: imported the `SafariServices` framework. Saving images relies on the Photo Library Additions permission already in the app's Info settings.

**Carousel Animation for Cover View Mode (UI enhancement)**
https://www.framer.com/marketplace/components/3d-image-wheel-cms/ 
--> Inspiration


**Fly-through depth effect**
https://apps.apple.com/us/app/rumor-invites-that-matter/id6503365397
Rumor: Invites That Matter
--> Inspiration



How it works

Each cover has a depth (z) that cycles from far (6) to near (0.6). Ordinary perspective does the rest:

Size and spread = 1 ÷ depth. Far covers are small and close to the center; near ones are big and pushed toward the edges, so they fly outward as they approach.
Blur and fade depend on depth. Far covers are blurry and transparent, like out-of-focus objects in the distance, and sharpen as they come closer.
Each cover starts at a different point in the cycle, so they arrive one after another instead of all at once.
Each cover flies in its own direction, spaced by the "golden angle" (about 137.5°), which spreads directions evenly around the center without visible patterns.



**Liquid Glass Effect**
Learned that Apple introduced Liquid Glass as its navigation-layer material system so it's for controls that float above content.
# Week 14 (Final Project Presentation)
<!-- notionvc: 22b6ad9b-2cf0-42fd-b467-8a00e4e1fd3c -->