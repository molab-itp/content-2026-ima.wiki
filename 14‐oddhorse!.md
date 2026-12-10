🤫🤫🤫

# Week 1

# Week 2

# Week 3

# Week 4

# Week 5

# Week 6
As we discussed in class, I explored Swift Charts to model the data that my phone throwing app collects. It works great—was super easy!

Unfortunately, I think I need to pick a different idea for an app. the sensors I have access to don't seem accurate enough to get the results I want.

# Week 7

# Week 8
Was unsure how to put a fresh spin on video manipulation. [08-CameraRecorder](https://github.com/molab-itp/08-CameraRecorder) individually filters each frame as they come in and just stitches them together at the end, which I thought I might be able to use to my benefit. Maybe something that inserts other photos from your camera roll as frames?

I decided to make the video degrade in resolution with a slider! I had to figure out how to render the frame between downscaling and upscaling it, because directly chaining them together as transforms just undoes them essentially. This exact problem is something I've run into in a lot of programmatic graphics manipulation software! I also added controls to change the resizing filter, because that really makes the outcome look different!

# Week 9
Decided to follow the FireCards tutorial. Old version stuff brought a few inconsistencies. First one was this super old version of the Firebase library being incompatible with Xcode 27, so a version bump (from v7 to v13) did the trick. It did introduce its own issues! The library used to be split into different imports that have since changed. I used Claude to help me investigate some of the more esoteric issues, but the library docs were enough to figure out what was missing or whatever most of the time.

I still need to get a better idea of the MVVM model, because I need to learn how to organize these things!

## final project proposal (rough)
* Rank albums by comparing two at a time.
* Scoring is ranked by a Beli-style/ELO-style algorithm.
* Log in with Spotify, import your listening history from Spotify
    * Need to see if I can do this for real!
    * Pulls all your albums in for you
    * It determines every album you've saved and/or listened to at least half of the songs on
* Why mobile? This concept in any other interaction scheme would feel a little weird! Mobile is the most comfortable place for this!

# Week 10
## Project Proposal Timeline

### Week 11: Fri Nov 13 → Thu Nov 19
- [ ] Name the app!
- [ ] Create GitHub repo, link it on the wiki
- [ ] Create the Xcode project (SwiftUI + SwiftData)
- [ ] Define the `Album` model (title, artist, artwork URL, optional iTunes ID, optional Spotify ID, bucket, rank position)
- [ ] Figure out binary-insertion comparison logic
  - [ ] Reason it out with Claude
  - [ ] Determine whether it needs preliminary three-segment sorting (loved / fine / disliked)
  - [ ] Then I have to write it!
- [ ] Build the comparison screen (two album covers side by side, tap to pick)
- [ ] Call the iTunes Search API and decode album results
- [ ] Build the search view with cover art

### Week 12: Fri Nov 20 (in-class build & test)
- [ ] Connect search → add → compare → save as one flow
- [ ] Build the ranked list view with scores
- [ ] Persist rankings with SwiftData; confirm they survive an app restart

### Thanksgiving stretch: Nov 21 → Wed Dec 2
- [ ] Register app in Spotify Developer Dashboard, add testers to allowlist (max 5 incl. me)
- [ ] Optional Spotify login (PKCE via ASWebAuthenticationSession, tokens in Keychain)
- [ ] Fetch saved albums (`GET /me/albums`), check it still works in Development Mode
- [ ] Import saved albums as an "unranked" queue, deduped against existing albums
- [ ] Add delete album
- [ ] Add re-rank album (remove + re-run comparisons)
- [ ] Make album detail view
- [ ] Make comparison screen prettier
- [ ] Make the ranked list prettier
- [ ] Empty states (no albums yet, no search results, empty import queue)

### Week 13: Fri Dec 4
- [ ] Bring a stable, testable build

### Dec 5 → Thu Dec 10: Documentation & presentation
- [ ] Write build instructions in the README (incl. Spotify allowlist note)
- [ ] Wiki: list all sources (APIs, tutorials, AI assistance)
- [ ] Wiki: lessons learned
- [ ] Wiki: next steps (public Spotify access via server proxy)
- [ ] Make presentation slides

### Week 14: Fri Dec 11
- [ ] Present

### Stretch (only if ahead)
- [ ] Export ranked list as a shareable image
- [ ] Rank from recently played / top albums]

# Week 11
## progress
Set up repo: https://github.com/oddhorse/album-ranker
This week, most work was just research and setting up for testing the algorithms, since the whole app is based on that part working well. Made this-or-that comparison screen for two albums, and Claude helped me implement algorithm logic within Swift.

My first choice for algorithm was binary search. I quickly ran into a problem, though: it's terrible with uncertainty. What if you can't pick between a choice? It needs an answer to continue. It's also very inflexible. Say album A is ranked in the top half of the list, and Z is ranked in the bottom half. If you like album M more than album A, but less than album Z, it should probably end up between them, but the first choice in binary search will solely dictate if album M lands in the top or bottom half of the list. No good!

Picked Bradley-Terry algorithm, which models the likelihood of an adversary winning against another in a dueling system with many participants, such as a sports league. It returns a strength value for each adversary based on win data, and I guess I'd just order the list from highest to lowest strength. I'm still using binary search on the list to pick which albums the user is asked to compare, but the resulting data seems a lot more accurate.

I also passed Claude my entire Spotify play history, and had it pull out my most listened albums and turn them into test data; a fast source of albums to quickly ask about, without me having to think of albums every time I tested the algorithm.

I first tried to do this querying Spotify's API for my history, but got rate limited, and just requested the raw play history with the GDPR exports.

## problems
Bradley-Terry has no modeling for ties! I've just been having it not consider ties as data, but I might wanna figure out something better.

# Week 12
## progress
learned that spotify api is super locked down if you have under 200k users. importantly, it doesn't allow spotify login app flows, so i decided to cut spotify login feature.
added itunes search api for ability to add any album. realized that itunes doesn't have lots of new releases it should have, so switched to deezer api.
i also added checkpoints for testing. 

### algo stuff
added "too similar" and "too different" buttons. too similar means you can't pick between them and algo should consider it a tie. too different means they're so different that you can't make a comparison, and algo should probably consider this as no data at all.
added more models, had claude add a model switcher. great that you can do this on the fly because all of these algorithms are cumulative based on solely a list of outcomes. added ELO (the chess rating system), a different version of bradley-terry i had been testing, and Davidson. Davidson is a version of Bradley-Terry that's modified to mathematically support ties.
two things i'd been trying to model ties in BT (bradley-terry): 1. plain BT, just ignored albums reported as a tie. this led to really skewed results, probably because ties are valid data that generally means the album is somewhere around the area. 2. modified the algorithm so ties each counted as half a win for both sides. this actually gets almost the same result as the Davidson model—with 70 albums ranked there was only one ranking difference. this is really interesting!! but davidson proper is what i wanna stick with because i know it's verified for this purpose. the Davidson model is NOTICEABLY more accurate to my feelings on which albums i like the best than plain BT or any other method here.

after all this i stuck the developer tooling in a submenu.

