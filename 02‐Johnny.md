# Week 01 — JohnnyC
I’ve coded before, but Swift is new to me. I’m using A Swift Tour, starting with values, loops, and functions. 

## Fruit Machine
I wanted to make a small game for the text-art assignment. This playground prints a slot machine and plays three rounds with random fruit symbols. A pair gets 3 points and three matching fruits get 10.
The code is split into functions for spinning, checking matches, and drawing the machine. A loop runs the rounds and keeps the total score. The machine is drawn with text, so the button is just part of the picture.

Playground: [link](https://github.com/JohnnyChen535/molar-2026-IMA-JohnnyC/tree/main/Week01)

## Notes
- Time spent: 5hr
- What I covered: I focused on Simple Values, Control Flow, and basic functions. Haven’t covered closures yet.
- Swift syntax I’m focusing on: `let` and `var`, array types, ranges, and function argument labels.
- Changes I tried: 
- Problems or questions: 

One thing I’d like to try next is letting the player choose when to spin, instead of running all three rounds at once.
AI helped with the starter code and notes. 


# Week 02 — JohnnyC

I’m continuing to learn Swift, focusing on strings, arrays, loops, and functions.

## Fruit Table

For this week’s ASCII assignment, I made a picture of an apple, a banana, and cherries sitting on a table.

Each fruit is saved in a separate text file in the Resources folder. Following the class example, I used a `load` function to read the files. The code splits each picture into lines and uses loops to put the fruits next to each other. The table and its legs are also drawn with text.

Playground: [link](https://github.com/JohnnyChen535/molar-2026-IMA-JohnnyC/tree/main/Week02)

## Notes

- Time spent: 4 hr
- What I covered: Reading resource files, splitting strings into arrays, and combining text with loops.
- Swift syntax I’m focusing on: `for`, `if`, `.count`, `.split(separator:)`, and `String(repeating:count:)`.
- Changes I tried: Displaying the fruits separately, then arranging them together on a table. I also used some sample ascii paint as reference [reference drawing](https://ascii.co.uk/art/banana).

One thing I’d like to try next is letting the user choose which fruits appear on the table.

# Week 03 — JohnnyC
This week I started working with SwiftUI, focusing on views, state, and drawing with Canvas.

## Stained Glass

I wanted to make a random pattern inspired by church stained-glass windows. The app draws colorful triangles inside a pointed arch, with dark outlines separating the pieces.
I used the class’s Canvas example as a reference. Each grid cell is divided into two triangles in a random direction, and the colors are chosen from an array of six colors.
The New Window button generates another pattern. There are two tabs: Window displays the artwork, and About explains the idea and shows the palette. The current pattern stays the same when switching tabs.

Project: [link](https://github.com/JohnnyChen535/molar-2026-IMA-JohnnyC/tree/main/Week03)

## Notes

- What I covered: Drawing with `Canvas` and `Path`, keeping an array in `@State`, and separating the app into tab views.
- Swift syntax I’m focusing on: `@State`, `ForEach`, `struct`, and `Int.random(in:)`.
- Changes I tried: Dividing a grid into triangles, changing their colors and directions, and clipping the drawing to a pointed arch.
- Problems or questions: The simulator was slow when pressing buttons and switching tabs. I started trying my phone as another way to run the app.

UI source: The visual idea comes from church stained-glass windows. The window is drawn in code rather than loaded from a photo. The drawing reference was the class’s [03-Canvas-Explore](https://github.com/molab-itp/03-Canvas-Explore) example.

# Week 04 — JohnnyC

This week I started a new project and focused on sharing data between SwiftUI views.

## World Clock

I made a simple world clock with two tabs. Clocks shows the time and date in the selected cities. Cities lets me add or remove a city by tapping its name. There is also a switch for 12-hour or 24-hour time.

Both pages use the same ClockStore object. It keeps the selected city IDs, so changing the selection on one page updates the other page. Each City has a time-zone identifier, and the app formats the same Date for each time zone. TimelineView refreshes the clocks every second.

Project: [link](https://github.com/JohnnyChen535/molar-2026-IMA-JohnnyC/tree/main/Week04)

## Notes

- What I covered: Sharing a model between views, displaying lists, and formatting dates for different time zones.
- Swift syntax I’m focusing on: `@Observable`, `@State`, `@Bindable`, and `Identifiable`.
- Changes I tried: Adding city selection and a time-format toggle while keeping the interface simple.
- Problems or questions: This version keeps selections in memory. I wanted the app to remember them after closing it.

Sources: [Week04 data-modeling examples](https://github.com/molab-itp/content-2026-ima/blob/main/weeks/04_swiftui.md) and [Apple: Managing model data in your app](https://developer.apple.com/documentation/swiftui/managing-model-data-in-your-app).

# Week 05 — JohnnyC

This week I continued the world clock and worked on saving small pieces of data.

## World Clock — Saved Settings

I added @AppStorage so the app remembers the time format and selected cities after it closes. The time-format setting is a Boolean. For the city list, I join the time-zone IDs into a single string separated by commas. When the app opens, it splits that string back into an array.

The city selection is saved when the array changes. An empty selection is saved too, so removing every city does not bring back the default cities on the next launch.

Project: [link](https://github.com/JohnnyChen535/molar-2026-IMA-JohnnyC/tree/main/Week05)

## Notes

- What I covered: The difference between temporary view state and saved settings.
- Swift syntax I’m focusing on: `@AppStorage`, `.onAppear`, `.onChange`, `.joined(separator:)`, and `.components(separatedBy:)`.
- Changes I tried: Saving the time format first, then adding storage for the city selection.
- Problems or questions: The city list is an array, so this version converts it into text for storage. I wanted to learn how to save more structured data.

Source: The class’s [05-AppStorageDemo](https://github.com/molab-itp/05-AppStorageDemo) was the reference for saving settings. The clocks still use TimelineView to refresh.

# Week 06 — JohnnyC

This week I worked on saving JSON files and added an alarm to the world clock.

## World Clock — Alarm

The Alarm tab lets me choose a future date and time in my phone’s time zone. It then shows that same moment in every selected city, including the date. This helps show when an alarm falls on a different day in another time zone.

The selected cities are now stored in cities.json. An Alarm struct stores the alarm date and whether it is on, and the app saves it in alarm.json using Codable. The 12-hour or 24-hour preference still uses @AppStorage.

A timer checks the alarm every second while the app is active. When the time is reached, the app plays a sound and shows a Stop alarm button. This is a one-time alarm that requires the app to stay open; it does not send a background notification. If the alarm time passes while the app is inactive, the app marks it as missed when it becomes active again.

Project: [link](https://github.com/JohnnyChen535/molar-2026-IMA-JohnnyC/tree/main/Week06)

## Notes

- What I covered: Reading and writing JSON, selecting a date, checking time, and playing an audio file.
- Swift syntax I’m focusing on: `Codable`, `JSONEncoder`, `JSONDecoder`, `do` / `try` / `catch`, and optional values.
- Changes I tried: Moving the city list from a stored string to a JSON file and displaying one alarm across several time zones.
- Problems or questions: The alarm should not trigger repeatedly on every timer tick. The code turns it off before starting the sound. It also rejects a time that has already passed.

Sources: [06-ImageEditDemoJSON](https://github.com/molab-itp/06-ImageEditDemoJSON) for saving files, [05-TimerDemo](https://github.com/molab-itp/05-TimerDemo) for checking time, and [04-Audio-State-Demo](https://github.com/molab-itp/04-Audio-State-Demo) for audio playback.

# Week 07 — JohnnyC

This week I started a photo project and explored moving pixels around an image.

## Pixel Shuffle

I wanted to make an app that scrambles a photo and can restore an image scrambled by the same app. It imports images from Photos or Files and has Shuffle, Restore, Export PNG, and Save to Photos buttons.

Shuffle moves pixels horizontally within each row, then vertically within each column. The shift amounts are calculated from the row and column coordinates. The remainder operator `%` wraps positions at the image edges. This process repeats three times. Restore reverses the column shifts first, then the row shifts, also three times.

The rule is fixed, so restoring an exported image does not require keeping the original photo. Shuffling twice requires restoring twice. The image must be saved as an unchanged PNG: JPEG conversion, cropping, or resizing can prevent correct restoration.

Project: [link](https://github.com/JohnnyChen535/molar-2026-IMA-JohnnyC/tree/main/Week07)

## Notes

- What I covered: Photo selection, image data, pixel arrays, PNG export, and permission to add photos to the library.
- Swift syntax I’m focusing on: `guard let`, `Task`, `try await`, nested loops, and `%`.
- Changes I tried: Adding file import and direct saving to Photos, and moving image processing away from the interface thread.
- Problems or questions: The photo picker did not open reliably inside the menu, so the menu button now opens a picker attached to the main view. Saving to Photos also needs permission and a message when access is denied.
- Testing: Simulator checks covered saving, reopening, importing the shuffled PNG, and restoring it. Pixel comparisons matched the normalized imported image. Both allowing and denying photo-saving permission were checked.

Source: The class’s [07-Instafilter](https://github.com/molab-itp/07-Instafilter) example was the reference for photo selection, loading, previews, and sharing. Pixel access and direct photo saving required supplementary study of [CGContext](https://developer.apple.com/documentation/coregraphics/cgcontext), [Image I/O](https://developer.apple.com/documentation/imageio), and [PHAssetCreationRequest](https://developer.apple.com/documentation/photos/phassetcreationrequest).

Related algorithm reference: [Arnold’s Cat Map example](https://github.com/zhanxw/cat/blob/master/cat.py) also uses coordinate formulas and modulo to rearrange pixels. It is a comparison for understanding the idea; this app uses custom row and column shift formulas rather than the standard cat map.


# Final Project Proposal

## Museum Passport

I want to make an iPhone app for discovering museums and collecting achievements through museum visits. The idea is to create a digital passport that records the museums, exhibition areas, and artworks a person has visited.

The app would show the museums included in its collection on a city map. Each museum would be marked as not visited, visited, or completed. Users could tap a museum to see its information and their progress.

After arriving, users would start a visit and open the museum’s floor map. The map would show exhibition areas and distinguish visited areas from those still unexplored. Tapping an area would open its introduction and featured artworks.

I would like to use NFC for check-ins. Users would hold their iPhone near a checkpoint to collect a stamp for that area. Location would help identify a nearby museum, while NFC would confirm visits to specific exhibition areas. A manual check-in could be available where NFC is unavailable, with those visits marked as self-recorded.

## Collection and Achievements

Users would collect several types of achievements:

- Museum Visit: Check in at a museum.
- Exhibition Stamp: Visit a specific exhibition area.
- Museum Explorer: Complete all required permanent exhibition areas.
- City Explorer: Visit every museum in a defined city collection.
- Artwork Discovery: Visit a featured painting or artwork.
- Limited Exhibition: Visit a temporary exhibition during its run.

Progress could continue across multiple visits. Temporary exhibitions would have separate achievements, so an exhibition closing would not remove an achievement the user had already earned.

Artwork cards would include the title, artist, date, a short introduction, and a detail to look for in person. I want collecting a card to encourage users to spend time looking at the artwork.

## Visit History and Rankings

The app would record the date and duration of each visit, along with newly collected stamps. Users would start and end a visit themselves. If they forgot to end it, the app would ask them to confirm the ending time.

Possible rankings include museums visited, exhibition areas completed, unique artworks collected, and progress in a city challenge. Visit duration would mainly be a personal record. Public rankings would be optional and distinguish verified check-ins from self-recorded visits.

## First Version

For the final project, I plan to start with:

- One city map containing three museums.
- One museum with an interactive floor map.
- Five exhibition checkpoints.
- Three collectible artworks.
- NFC check-ins and locally saved progress.
- Basic achievements and visit history.

For the classroom demonstration, I could place NFC tags on cards representing exhibition areas. Scanning each card would update the museum map and collection.

Additional cities, online rankings, and updates for temporary exhibitions would be future extensions.

## Notes

- Main interaction: Find a museum, start a visit, explore exhibition areas, and collect stamps.
- iPhone features: Location services, maps, and NFC.
- New topics to study: Reading NFC tags and connecting checkpoints to exhibition information.
- Design questions: How can achievements encourage exploration without making museum visits feel rushed?
- Practical challenges: Indoor location accuracy, museum floor maps, changing exhibitions, and permission to install NFC checkpoints.
- Data questions: Which museums provide usable artwork information and current exhibition details?

## References

- [Apple — Building an NFC Tag-Reader App](https://developer.apple.com/documentation/corenfc/building-an-nfc-tag-reader-app)
- [Apple — MapKit for SwiftUI](https://developer.apple.com/documentation/mapkit/mapkit-for-swiftui)
- [Apple — Location Accuracy](https://developer.apple.com/documentation/corelocation/cllocation/horizontalaccuracy)
- [The Metropolitan Museum of Art Collection API](https://metmuseum.github.io/)
```

# Week 11 — JohnnyC

## Museum Passport

I am continuing my final project, a museum passport app. The city map includes The Met, MoMA, and the Guggenheim. For the first version, I am focusing on one interactive museum: The Met, with five gallery check-ins and three artwork cards.

The app uses real museum maps with their original proportions. The Met map uses room boundaries from its official map. MoMA uses its official floor drawings, and the Guggenheim uses the building section from its visitor guide. Map sources and saved editions are listed in the project.

This week I redesigned the app because the earlier version had too many steps and the map was too small. Before, the user had to start a visit, open the floor maps, and then find a gallery under several filters. Now the museum page opens directly on the map, zoomed in to the galleries that can be checked in. The user taps a gallery on the map or in the list and checks in with one button. The gallery turns black on the map.

Checking in all five Met galleries earns the Met stamp. MoMA and the Guggenheim do not have gallery check-ins yet, so they use one check-in on the museum page. The Passport tab shows stamps, artwork cards, and a list of check-ins with the date and time. Check-ins are manual for now, and NFC is postponed.

After that, I made every gallery on the Met map clickable, not only the five route galleries. The official map data has 440 numbered galleries, so I wrote a small script that turns them into my map data. Then I moved the Met map onto MapKit. My map data used rotated tile units from the official map, so the script turns them back into latitude and longitude. Now each floor is drawn with `MapPolygon` on the real city map, in the right place on Fifth Avenue. It stays sharp when zoomed in, and gallery numbers appear when you get close. The five route galleries are gray and still earn the Met stamp.

I also simplified the look. I removed the custom fonts, small labels, and cards, and used system lists and a segmented picker for floors. The app now has two tabs instead of three.

I used [Curate](https://github.com/brentnettles/Curate) as a reference for selecting a gallery on the map and highlighting it. I wrote this in Swift with my own room boundaries and progress data.

I track the project in the `FinalProject` folder of my course repository. The source code, map sources, and documentation are kept together.

Project: [Museum Passport](https://github.com/JohnnyChen535/molar-2026-IMA-JohnnyC/tree/main/FinalProject)

## Notes

- What I covered: MapKit, local progress storage with `Codable`, museum floor maps, gallery selection, and a check-in history.
- Swift syntax I am focusing on: structs, arrays, for loops, `@Observable`, `Codable`, `if let`, and closures used for selection callbacks.
- Supplementary topics: `MapPolygon` draws each gallery on MapKit, `MapReader` turns a tap into a coordinate, and a simple ray-casting loop finds which gallery contains it. `MapCameraBounds` keeps the map near the Met. The MoMA and Guggenheim pictures still use `UIViewRepresentable` and `UIScrollView`.
- Changes I tried: Removing "Start visit / End visit", the filters, and the search; putting the map at the top of the museum page; zooming the map to the galleries; making a check-in one tap; merging the visit history into Passport; making all 440 Met galleries clickable; and drawing the Met map on MapKit instead of a picture.
- Problems or questions: The old map pictures got blurry when zoomed, and floors 3–5 were tiny in a big empty picture. Drawing the floors on MapKit fixed both. The hardest part was finding how the official coordinates were rotated (61 degrees) so they could go back to latitude and longitude. Small rooms are still hard to tap without zooming, and a few tiny rooms have overlapping numbers.
- Testing: In the Simulator I checked in Gallery 131 from the list, saw it fill on the map, switched to Floor 2, and relaunched the app to confirm the progress was saved. After moving to MapKit I checked that the floor plan lines up with MapKit's building outline, tapped Gallery 153 on the map, and chose a gallery from the list to fly the map to it. Direct room taps, pinch gestures, and the MoMA and Guggenheim check-ins still need testing on an iPhone.
- Next steps: Test on an iPhone, collect feedback on the new flow, and improve the gallery introductions.
- Feedback question: Is it clear which rooms can be checked in, and which rooms have already been visited?

References: [MapKit for SwiftUI](https://developer.apple.com/documentation/mapkit/mapkit-for-swiftui), [MapPolygon](https://developer.apple.com/documentation/mapkit/mappolygon), [MapReader](https://developer.apple.com/documentation/mapkit/mapreader), [Displaying an Indoor Map](https://developer.apple.com/documentation/mapkit/displaying-an-indoor-map), [UIScrollView](https://developer.apple.com/documentation/uikit/uiscrollview), and [The Met Collection API](https://metmuseum.github.io/).

# Week 12 — JohnnyC

## Museum Passport

I kept building my final project, the museum passport app. Last week the app had one interactive museum with a five-gallery route. Now two museums have routes, the city map has a new look, and Passport has achievements and a ranking.

The Met route grew from five galleries to twelve, and each gallery has one artwork card. I checked every artwork against the Met Collection API. The map now shows icons for restrooms, places to eat, shops, and coat checks, and all 440 galleries show their official names. Gallery numbers used to overlap, so a number is now shown only when its room is big enough on screen.

MoMA is the second museum with a route. Its official floor maps are SVG files, so I wrote a small script that reads the gallery shapes from them. 72 galleries can be tapped on the picture, and twelve of them make a route with artworks like The Starry Night. The Guggenheim still uses one check-in on the museum page.

The Explore tab is now a full-screen city map that looks like a notebook page, with cream paper, brown ink, and a handwriting font. A list button slides in a sidebar with the distance to each place. When I come within 150 meters of a place, a card says "You have arrived at" and offers to open the galleries or check in. I added 370 Jay Street as a place so I can show this in class.

Passport now shows achievements and records. There are five kinds of achievements from my proposal: Museum Visit, Exhibition Stamp, Museum Explorer, City Explorer, and Artwork Discovery. All of them are counted from the saved check-ins, so nothing extra is stored. The records show the time at each museum and how many cards and galleries I have.

I also added accounts and an online ranking. A user can create an account with a name, email, and password, and the ranking compares users by artworks, galleries, and time. I used Firebase for this, but without the Firebase package. The app sends JSON with `URLSession`, the same way as the class examples that load data from the web. The app still works with no account and no internet.

I still track the project in the `FinalProject` folder of my course repository.

Project: [Museum Passport](https://github.com/JohnnyChen535/molar-2026-IMA-JohnnyC/tree/main/FinalProject)

## Notes

- Progress: twelve-gallery routes at The Met and MoMA with artwork cards, facility icons, the arrival card, the notebook city map, achievements and records, and accounts with an online ranking.
- What I covered: MapKit, Core Location, `Codable` with `UserDefaults`, loading and sending JSON with `URLSession`, and `async` and `await`.
- Swift syntax I am focusing on: structs, arrays and dictionaries, for loops, computed properties, `@Observable` classes, `async` functions, and `do` / `catch`.
- Supplementary topics: `MKMapView` through `UIViewRepresentable` with `MKPolygon` overlays; `CAShapeLayer` for the gallery shapes on the MoMA picture; blend modes for the notebook map; the Firebase Auth and Firestore REST APIs.
- Changes I tried: growing the route from five to twelve galleries; reading MoMA's galleries from its SVG maps instead of drawing them; a notebook style for the city map; an arrival card based on distance; achievements counted from check-ins instead of stored; sample visitors in the ranking first, then real accounts.
- Problems: With SwiftUI's `Map`, the old floor's shapes stayed on screen after switching floors on iOS 27. Rebuilding the map fixed that, but then the map jumped away from the museum on my iPhone. I rewrote the Met map with `MKMapView`, where the app removes and adds the floor's shapes itself and the camera does not move. The redesign also changed the saved data format, so progress from the earlier version is not shown.
- Testing: In the Simulator I checked the twelve-gallery route, the MoMA galleries, the arrival card with simulated locations, switching Met floors quickly, the achievements, and the sign-in form with its error messages. Creating a real account and seeing two users in the ranking still need a test on an iPhone.
- Plans: Ask a classmate to build the app and test the accounts, fix what they find, add one more museum if there is time, and finish the documentation for the presentation.
- Questions: Do the achievements and the ranking make you want to visit more galleries, or is the passport enough by itself? Is the notebook map still easy to read?

References: [MKMapView](https://developer.apple.com/documentation/mapkit/mkmapview), [CLLocationManager](https://developer.apple.com/documentation/corelocation/cllocationmanager), [URLSession](https://developer.apple.com/documentation/foundation/urlsession), [Firebase Auth REST API](https://firebase.google.com/docs/reference/rest/auth), [Cloud Firestore REST API](https://firebase.google.com/docs/firestore/use-rest-api), [The Met Collection API](https://metmuseum.github.io/), and [MoMA collection data](https://github.com/MuseumofModernArt/collection).

# Week 13 — JohnnyC

## Museum Passport

This is the final version of my museum passport app. It has four museums in New York: The Met, MoMA, the Guggenheim, and the American Museum of Natural History. Three of them have a gallery route with cards to collect. The Explore tab is a notebook-style city map, and Passport keeps the stamps, achievements, records, cards, and check-ins.

This week I added the Natural History museum. It uses the floor plans from the museum's printable map, from the Lower Level to Floor 4. The map has no hall shapes that a program can read, so I traced eight famous halls over the pictures by hand, such as Ocean Life with the Blue Whale and the dinosaur halls with Tyrannosaurus rex. Each hall has an exhibit card with facts from the museum's website.

A classmate built the app from my repository and sent feedback. She could not find the Floor 2 galleries of the Met route, because the list showed all twelve galleries on every floor. Now the list follows the floor picker. She also thought the circles next to the gallery names were checkboxes, so I replaced them with a check mark and an arrow. She created an account and saw herself in the ranking, which was the first test of the accounts by another person.

Passport is now a notebook too. Its pages turn left and right, and each page is drawn in its own way: ink stamps for the museums, a checklist with pen ticks for the achievements, a receipt for the records, albums with taped-in cards, and a diary for the check-ins.

Last, I made an app icon, a museum stamp on a notebook page, drawn with a small Core Graphics script. The phone also gives a short tap when a check-in is added, and the three museum names around Central Park no longer cover each other on the city map.

The project is in the `FinalProject` folder of my course repository. To try it, open `MuseumPassport.xcodeproj` in Xcode and run the MuseumPassport scheme on iOS 17 or later. There are no packages to install, and the app works without an account. The README lists the files, the tests I ran, and every source for the maps, artworks, and code.

Project: [Museum Passport](https://github.com/JohnnyChen535/molar-2026-IMA-JohnnyC/tree/main/FinalProject)

## Notes

- Progress: the Natural History museum with eight halls, fixes from a classmate's test, the notebook Passport, an app icon, and finished documentation.
- What I covered: MapKit, Core Location, `Codable` with `UserDefaults`, loading and sending JSON with `URLSession`, `async` and `await`, lists, sheets, and navigation.
- Swift syntax I am focusing on: structs, arrays and dictionaries, for loops, `if let`, computed properties, `@Observable` classes, `async` functions, and `do` / `catch`.
- Supplementary topics: Core Graphics for the app icon and for turning the Natural History map PDF into pictures; `sensoryFeedback` for the tap on check-in; a paging `TabView` and custom `Shape`s for the Passport notebook.
- Changes I tried: Passport as one long scrolling page first, then as pages that turn left and right; a route list that follows the floor picker; pin names on different sides of the pins.
- Problems: GitHub sent a warning about the Firebase key in my code. I learned that this key only names the project, and the sign-in and database rules are what protect the data. When the Passport arrows turned the page with an animation, touching the screen in the middle of it left the wrong page showing, so the arrows now jump to the page.
- Testing: In the Simulator I checked the Natural History halls on the map and in Passport, the route list on each floor, and every Passport page. A classmate tested the accounts and the ranking on her own. The app runs on my iPhone. The Natural History halls, the tap on check-in, and the ranking rows with the new look still need a walk-through on the phone.
- Lessons learned: Official map data is worth looking for before drawing anything by hand. Counting everything from one list of check-ins kept the saved data small and the numbers consistent. A test by another person found problems I could not see myself. When a SwiftUI view could not do what I needed, wrapping the UIKit view was simpler than working around it.
- Next steps: A gallery route for the Guggenheim, temporary exhibitions, saving check-ins to the account so they move to a new phone, and maybe NFC check-ins.
- Questions: Which should come first after the class, more museums or NFC check-ins?

References: [MapKit for SwiftUI](https://developer.apple.com/documentation/mapkit/mapkit-for-swiftui), [MKMapView](https://developer.apple.com/documentation/mapkit/mkmapview), [CLLocationManager](https://developer.apple.com/documentation/corelocation/cllocationmanager), [URLSession](https://developer.apple.com/documentation/foundation/urlsession), [PageTabViewStyle](https://developer.apple.com/documentation/swiftui/pagetabviewstyle), [Firebase Auth REST API](https://firebase.google.com/docs/reference/rest/auth), [Cloud Firestore REST API](https://firebase.google.com/docs/firestore/use-rest-api), [The Met Collection API](https://metmuseum.github.io/), [MoMA collection data](https://github.com/MuseumofModernArt/collection), [AMNH museum map](https://www.amnh.org/plan-your-visit/museum-map), and [AMNH permanent exhibitions](https://www.amnh.org/exhibitions/permanent).

