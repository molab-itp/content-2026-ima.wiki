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
<p>Final Project Development week</p>
<h1>Week 11</h1>
https://github.com/hungrykoala3/MoLAB-final <-- new private repo (added prof as a collaborator) 

I started to build a database from the archives I found on the internet. 

**Some challenges:**

**1. 348 Vogue covers have no palette yet.** 

725 of 1,073 got colors; the rest most likely failed to download because Wikimedia limited how fast the script could download images. This is easy to fix with a rerun that only fills in the missing ones. 

**2. Many Met requests failed.** 

The line 2895 could not be fetched means about 64% of Met lookups failed, which points to the Met throttling the requests. Most of those were the irrelevant results from the broad search, but some real New Yorker records may have been among them, so 21 is probably an undercount. 

**3. The New Yorker has no images, as predicted.** 

The Met doesn't release images of covers still under copyright. Those 21 will show as grey boxes with a date and artist, and no colors.
# Week 12

# Week 13

# Week 14 (Final Project Presentation)
<!-- notionvc: 22b6ad9b-2cf0-42fd-b467-8a00e4e1fd3c -->