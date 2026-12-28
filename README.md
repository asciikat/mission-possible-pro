# Mission Possible Pro

Mission Possible as an all-in-one: the to-do board, the **Ezycal** calendar,
**The Hood** (the GTA-style map of your homies from
[asciikat/homies](https://github.com/asciikat/homies)), **Notes**, **Wins**, **Shelf**, **Hours**, **Screenshots** and **Body & Head**,
each one tab away. Built on Mission Possible Plus.

Single page: `index.html`. The Ezycal tab shows the separate calendar at
`../calendar/`, and the Hood tab shows The Hood at `../homies/` (both in a frame,
loaded the first time you open the tab).

## Apps, each in its own window

The home screen shows nine big buttons: **Missions**, **Body & Head**, **Ezycal**, **Hood**, **Notes**,
**Wins**, **Shelf**, **Hours** and **Screenshots**. Tapping one opens that app in its own full-page window (in a browser tab it also
goes full screen; the installed app already fills the screen, so it skips that and
Android's "to exit full screen" message), so you only see that app, never the others.

Getting out is easy, and the same everywhere: **tap or click the screen**, in the app or
around it. The big pink **✕ Close**, the **Close** bar along the bottom on a phone, Esc and the
phone's back gesture work too, and so does The Hood's own button in its top bar. Anywhere works
except on something you can use (a button, a link, a box): the gaps in and around jobs, notes and
forms all close it. A drag, a scroll or a double-click on a tile doesn't, and with a phone's
keyboard up the first tap only puts that away. The same tap closes
Now now mode, and shrinks a raccoon timer into its corner (it keeps running).

The home screen has no scoreboard on it. Every 5 wins still score a heist: the message after each
job says how far along you are (**Heist 3/5**), and the lifetime totals are still saved, synced and
in backups.

**Missions** is the to-do board. Its lists only show once you open it:

- **Now**: today's jobs (was "Today")
- **Not now**: jobs lined up for later; they land on Now at 7 AM (was "Tomorrow")
- **Lock up**: jobs 7 days or older (was "Jail")
- **♥ LC**: a list with no timer, split into sections (see below; was the "Sahara" button)
- **Now now**: today only, first in the row. Missions still opens on Now. If you hide it with the gear,
  **+ Now now** (or pushing a job there) brings it back. It works like Now (stars, pay, finish), and whatever is still on it at midnight goes
  back to Now with its age and stars intact. Every list can move a job to Now now (**Push to Now
  now** / **Do it now now** in a job's tray), and from Now now a job can go back to Now, to Not now
  or to Notes, and a note has a **Now now** button too. Opening Now now goes into **Now now
  mode**: the list on its own, full screen, for a day that's too much. Big round buttons, bright
  colours, a splash and a firework for every job done, a "done today" count that only ever goes
  up (it never shows what's left), and **Pick my next job**. It keeps the board's street look: hard edges, a sunset and police lights, and a "Mission passed" stamp for every job. A job's options there are Back to Now, Tomorrow, Move to notes, Move to LC and Let it go. ✕, Esc, the back
  gesture or a tap anywhere that isn't a button goes back to the board. Hide the list again with the gear; hiding never deletes what's in it.

### Everything you finish stays, crossed off

It works the same on every list: **Now**, **Now now**, **Not now**, **Lock up** and **LC**. Tick a
to-do and its words turn into marker pen, a neon line swipes through them, then comes a "Mission
passed" stamp and a firework. It lands under **Crossed off today**, below the list, with what it paid
(an LC item gets a heart). Newest is at the top.

- **One list for the lot.** Everything finished today counts together, whichever list it was on,
  including things ticked off in Ezycal and a cashed-in Big Score. LC also keeps its own finished
  items crossed off in their section.
- **Five make a stack:** one card with the five still showing and what they paid together.
- **Ten get the whole screen** (**Ten down!!!**: police lights, a tick for each of the ten, the pay
  counting up, fireworks). Tap or press Esc to carry on. The ten then sits in the list as a gold card;
  tap it to see all ten, and tap again to fold it away. After that it starts again. A heist or
  promotion that lands on the tenth is shown on the same screen, not on a second one.
- **The "3 done" button** next to the job count is always in view; tap it to jump down to the list.
- **Not now** jobs have **Already done**: tap the job's text. (Its round button still moves it to Now.)
- **Not done after all?** Un-tick it in LC or Ezycal and it comes off the list.

The list is for today: it starts empty after midnight. It stays on the device it was done on, and
Nuke everything clears it. Big Score prep steps are in marker with a line through them too.

Missions always opens on Now. The count on the Missions button is how many jobs
are on Now. Inside the window you can switch lists, add jobs and finish them;
toasts, Undo and the heist celebration show on top. Pressing **/** or **n** on a
keyboard opens Missions and jumps to the job box.

### Today's Ezycal events are on Now

Anything on today in Ezycal is a job on **Now**, with a calendar icon and its time. Add it in Ezycal
and it's here straight away; if Pro was closed, it's here when you open it.

- Tick it in either app and it's done in both. It pays like any other job.
- Rename it, move it to another day or delete it in Ezycal, and the job follows.
- **Drop** it here and it only leaves this list. The event stays in Ezycal.
- Not done by midnight? It leaves Now (it never goes to Lock up) and stays un-ticked in Ezycal.
- Push it to Not now, move it to LC or change its time here, and it becomes an ordinary job that stays
  until it's done.
- Events that run over several days, like a holiday, stay in the calendar.

### Add to day planner

Every to-do has an **Add to day planner** button: tap a job on **Now**, **Now now**, **Not now** or
**Lock up**, or an item in **LC**. It asks when, with everything picked already, so the quick way is
just **Add**:

- **Which day?** Today, Tomorrow or any day. A Not now job starts on the day it lands.
- **What time?** The next free time (it shows which), a time you pick, or any time that day.
- **How long?** 15 or 30 minutes, 1 or 2 hours.

A line at the bottom says it back, like **Today, 10:15am to 10:45am**, and tells you if something is
already on then. The to-do then shows its time, and the button becomes **Change planner time**.

**Done in one is done in the other:**

- Tick it in Ezycal and the job is finished here, with its pay, win and heist slot. An LC item gets
  its heart filled in. If Pro was closed, it catches up when you open it.
- Finish it here and it's crossed out in Ezycal.
- Un-tick it in Ezycal and it comes back here, and the pay comes back off.
- Rename it in either app and the other follows (LC items can be renamed here; jobs only in Ezycal).

**Take out** (in the same sheet) removes it from the day. So does dropping the job, deleting the LC
item, moving the job to Notes or pushing it to Not now. Undo puts it back. Moving it in Ezycal works too: the time shown here
follows. Once a planned day has gone by, the button offers to add it again.

It loads Ezycal's own `../calendar/link.js`, so if the calendar isn't there the button just isn't shown.

## Mission Possible Pro vs Plus vs Mission Possible

All three live on `asciikat.github.io`, so on the same device they share the
same board (jobs, cash, notes) and, once you sign in, the same synced board.
They install as separate apps, and Pro keeps its offline copy under its own name
(`mppro-*`) so none of them clear each other's. The
**gear** at the top right switches any tab on or off; hiding a tab never deletes
what's in it. The **rank ladder** is in there too. The **raccoon icon** next to it opens raccoon mode (see below). **The Big
Score** is the slim gold bar under the banner; tap it to plan it, add prep steps or
cash it in.

**Search notes:** type a word in the search box above your notes and only the notes containing it
show (any case; type two words and a note needs both). **Copy these** then copies just those notes,
newest first with a blank line between each, and each note's own copy button copies one. Clear
the search with the × or Esc; it also clears when you add a note or leave Notes. Nuke notes hides
while you're searching, so it can't wipe notes you can't see.

**Notes tools:** tap the **pin** in a note's top-right corner to keep it at the top (pinned
notes get a gold tint; tap again to unpin, and pins sync too). **Share** opens your phone's share
menu (WhatsApp, Messages, email...) with the note's text; where there's no share menu it copies
the note instead. Each note also has a **copy** button, and the bar above the notes has **Copy all**
(every note, newest first, a blank line between each) and **Nuke notes**, which asks first,
wipes every note (on synced devices too) and gives you a few seconds to Undo. Jobs, cash and
everything else are untouched.

Notes and jobs trade places: each note has **Now** and **Not now** buttons that turn it
into a job (jobs are one line, 140 letters max), and a job's menu (tap its text) has
**Move to notes** and **Move to LC**. Every move has Undo.

**Quick notes** are notes for today only. The small, quiet **Quick notes** link at the top of Notes
opens them in their own full page. They work like regular notes (pin, **Now**, **Not now**, share, copy,
delete, edit in place) plus **Notes**, which moves one into regular Notes to keep it (the **To Notes**
button moves them all). The day turns over at 7 AM, like Now: leftover quick notes are wiped, unless
you open the **gear** and choose, under **Quick notes**, to move leftovers into Notes instead (at the
next day, or after 2 days, 3 days or a week). Every move and delete has Undo. Quick notes stay on the
device they're written on (they aren't synced or in the backup); only what lands in Notes syncs.

Notes sync between devices and are included in Save/Merge backup (newest edit wins; a
deleted note stays deleted). Tab choices and the running timer stay on each device.

## LC

**LC** (the pink heart, last in the Missions row) is a to-do list split into sections, dressed like the Sahara app (night purple, pixel
font, pixel hearts). The sections are **Plans**, **Fun**, **Friends**, **To-do**, **Fitness**,
**Calendar**, **Lessons**, **Dreams** and **Self care**; tap one to switch, and it opens on the one you used last.

- Type in the box and press Enter to add to the section you're on.
- Tap the heart to tick an item off (it fills in and drops to the bottom); tap again to undo.
- Tap an item's text to edit it, **Move to** another section, or **Delete** it (with Undo).
- **Clear done** removes the ticked items in that section (with Undo).

Things can be moved here from the other tabs. They land in **To-do** (tap one to move it to another
section), and every move has Undo:

- **Jobs** (Now, Now now, Not now, Lock up): tap the job's text, then **Move to LC**. It leaves
  the board, so it stops ageing and no longer pays.
- **Notes** and **Quick notes**: the pink **LC** button (200 letters max).
- **Wins**: the pink heart on the win. **Shelf**: open an item, then **Move to LC**.
- **Screenshots**: the **LC** choice when going through them; the info is kept under Saved info too.
  A saved one has a **Put in LC** button.

**Fitness** is the one section that isn't a list: it's a points system for getting active.

- Tap an activity (**Bike ride**, **Scooter**, **Hike**, **Walk**), then tap how long (15 min to
  2 h, or type your own minutes). The session earns points for the time: 1 hour of a 50-an-hour
  bike ride is 50 points, 30 minutes is 25. Every log has Undo.
- Points are worth money: **10 points = $1** by default, so a 1-hour bike ride is $5. The card at
  the top shows the points to cash in and what they're worth.
- **Pay out** when you settle up: it records the payout and starts the balance again (with Undo).
- **History** lists every session and payout; the × deletes one (with Undo).
- **Points & rates** (at the bottom) sets each activity's points per hour and how many points make
  $1, renames activities and adds your own (e.g. Swim). New rates count from the next session;
  sessions already logged keep their points.

The default rates are Bike ride 50, Scooter 40, Hike 60 and Walk 30 points an hour ($5, $4, $6 and
$3 an hour). Fitness syncs and backs up with everything else.

**Calendar** is the real Ezycal, in Sahara's look (it opens `../calendar/?embed=1&theme=sahara`).
It's the same calendar as the Ezycal button and the standalone Ezycal: same events, same sync, so
anything added in one shows in the others. It loads the first time you open the section.

**Coming up**, at the top of every other section, lists the next three events from Ezycal (today's
are highlighted; finished, dismissed and past events are skipped). Tap it to open the Calendar. It
only reads Ezycal's saved events and refreshes when the calendar saves.

The count on the LC tab is how many items are still to go, across all sections. LC is
kept apart from the jobs board: its items have their own storage and never touch jobs, cash or
heists. They sync between devices and are included in Save/Merge backup, like notes. The sections
are the `SAHARA_SECTIONS` list in `index.html` (keep a section's `id` the same when renaming it).

## Wins

**Wins** is where any win goes, big or small. Type it and hit Enter (or tap **Win**), or tap a
quick win (*Got out of bed*, *Drank water*...) to log it in one go. Every win:

- gets a number (#1 is your first),
- lands in a **random section**: Legendary, Certified Banger, Main Character, Galaxy Brain,
  Untouchable or Hall of Fame,
- and scores a **random amount of aura**: usually a few hundred, sometimes thousands, and now
  and then a five-figure **jackpot**.

Logging one plays the show: the sections spin like a slot machine, land on yours, the aura counts
up and fireworks go off (a jackpot gets the big fanfare). Tap anywhere or press Esc to skip it.
Inside, the total wins and aura sit at the top and your wins are grouped by section, newest first.
**Relive one** replays a random past win. The × on a win deletes it (with Undo). The count on the
Wins button is how many wins you've logged.

The sections, hype lines and quick wins are the `WIN_SECTIONS`, `WIN_HYPE` and `QUICK_WINS` lists
in `index.html`; edit them freely (keep a section's `id` the same so old wins stay in it). Wins
sync between devices like notes and are included in Save/Merge backup (a deleted win stays deleted).

## Shelf

**Shelf** remembers the films, TV, books and games you want to get to, so a good recommendation
doesn't get lost. It's the orange button on the home screen; the number on it is how many are
lined up.

- Pick a kind (**Film**, **TV**, **Video**, **Book**, **Game**, **Other**) and start typing the title. Matches
  appear underneath with their cover, year and who made them: tap one to save it. **Add** saves
  exactly what you typed instead, which also works offline. **Other** is for anything else (an
  album, a podcast, a place) and is never looked up.
- **Who told you?** is optional and sticks to the next thing you add, so you remember who to thank.
- Everything sits in one of three piles: **Lined up**, **On now** and **Finished**. **Start** moves
  one to On now; the **circle** finishes it and opens it so you can give it stars and a note.
- **Pick one for me** (shown when a kind has two or more lined up) chooses at random.
- Tap anything to open it: change its pile, rate it, add a note, follow a link out, or delete it
  (with Undo). **Change the title or kind** is tucked at the bottom.

**Where the matches come from.** All three are free and need no account or key:

| Kind | Looked up on | Link out |
| --- | --- | --- |
| Film | Wikipedia (posters and year) | **IMDb**, Wikipedia |
| TV | TVmaze | **IMDb**, TVmaze |
| Video | not looked up | **Watch on YouTube** (the video, or a search for its title) |
| Book | Open Library | Open Library, Goodreads |
| Game | Wikipedia | Wikipedia |

IMDb itself has no free lookup service (it's sold to businesses through Amazon), so Shelf finds
each title's IMDb number another way: TVmaze supplies it for TV, and Wikidata for films. With the
number the **IMDb** button opens the exact page; without it, it opens an IMDb search for the title.
Every item also has **Search the web**.

What you type in the title box is sent to the lookup site for that kind, and nothing else is. Covers
are loaded from those sites, so they need a connection; offline, each item shows its kind's icon.

Shelf syncs between devices and is in Save/Merge backup, like notes (newest change wins; a deleted
item stays deleted). The kinds are the `SF_TYPES` list in `index.html` (keep a kind's `id` the same
when renaming it). Nuke data doesn't touch Shelf.

## Body & Head

**Body & Head** answers "why do I feel like this?" before you start blaming yourself. It's the lime
button under Missions.

- **Tap how you feel**: **My body hurts**, **I feel flat** or **I'm stressed**. It says what's probably behind it and
  gives you one thing to do about it.
- **Three taps a day**: **Stretched today?**, **Slept last night?** and **Drank last night?** That's
  all it goes on. Tap an answer again to clear it.
- **My body hurts** looks at today's stretch, then the last few days, then last night's sleep.
  **Stretch now** starts a 5-minute timer, and letting it run out ticks the stretch off.
- **I feel flat** shows the last five nights and counts the bad ones and the ones with drinks (only
  the last three nights can take the blame). **Remind me tonight** puts **No drinks** and **In bed by
  11pm** on the home screen from three hours before bedtime.
- **I'm stressed** goes to whatever's still open under **On my mind**, or asks what it is (see below).
- **Got a day wrong?** Tap it in either row to change it. A **?** is a day with nothing logged; it's
  never counted as a miss.
- **My reasons** are your own words. Tap a card to write why, and it shows up in the answer and in the
  reminder. **+ Add one** makes more ("When I feel... remember..."). Deleting one has Undo.
- **Save a note for your doctor** puts the last week's numbers in Notes, with space for the rest.

**On my mind** is where a call or text you owe, or anything you keep putting off, waits so it isn't in
your head.

- **Park it** with **+ Add one**. It sits on the home screen until it's sorted or set for later.
- **Sort it** asks how much battery you've got and gives you a step that size: one text already
  written, a 5-minute call, or ring now. For anything else it's a 2, 10 or 25-minute timer.
- **Send the text** and **Ring now** open your phone's own messages and phone apps with it ready; you
  still press send. **Use another app** opens the share menu instead. Then it asks how it went.
- **Remind me** picks a day and time, and the words in the text follow it ("Ring you Wednesday?").
  Until then it leaves the home screen.
- **When it rings** is a plan made in advance: what to say if you answer, and what to text if you can't.
  The words are yours to change. **Missed one?** parks a call by name.
- **Dreading it?** before and **How was it really?** after build up **My stress**: how often it was
  easier than you thought, what sets it off (last three months), and whether it follows bad nights.
- **Notes to self** are lines you write when you're calm. One shows up each time you tap **I'm stressed**,
  a different one each time. Tap **Next one** for the others.
- **Too much at once** lets you empty your head into a list and pick one. **I don't know** checks last
  night's sleep and drinks, and offers two slow minutes.

It can't see your calls or messages, so you type who it was. A phone number is optional; Chrome on
Android can fill it in from your contacts.

**The reminder** is a card at the top of the home screen: **Stretch first**, from 8am until it's done
(change the time or switch it off under **Every morning**, or tap **Remind me in an hour**). If it comes
due while the app is open, a message says so. A web app can't buzz the phone while it's closed, so for
that use an alarm.

A day runs from 4 AM to 4 AM, so 1 AM still counts as the night before. It only ever says "probably":
it's a memory aid, not medical advice. It syncs and is in Save/Merge backup like notes (newest change
to a day wins). Nuke data doesn't touch it. The code is the `Body & Head` and `I'm stressed`
blocks of `index.html` and the `mp_body*`, `mp_mind*` and `mp_self*` keys. That includes any names and numbers you
add: they stay on your device, in your own private board if you sign in, and in backup files you save.

## Hours

**Hours** is a timesheet: log the hours you work and keep photos of receipts. It's the blue
button at the bottom of the home screen; the number on it is this week's hours (or **ON** while
the clock is running).

- **Clock in** starts timing; the same button turns into **Clock out** and logs the shift (date,
  start and finish) when you tap it again. The clock keeps going if you close the app. **Cancel
  the clock** stops it without logging anything.
- **Add hours by hand**: pick the date (**Today** / **Yesterday** are one tap), a start and a
  finish, an optional break and note, then **Log hours**. The times start on your last shift's. A
  finish earlier than the start counts as running past midnight.
- **Snap receipt** opens the camera; the photo is saved straight away and you can then add the
  amount, date and what it was for. **Use a photo I already have** picks one from the phone.
- **Hourly rate**: type what you're paid an hour and Hours shows what you're owed: this week at
  the top, all time beside it, and next to each week and each entry. One rate covers every hour
  logged, so changing it re-prices them all. Receipts are totalled separately and aren't added in.
- Tap any entry or receipt to change or delete it (with Undo). On a receipt, **Share photo** sends
  the picture to WhatsApp, email, Files and so on; **Retake** replaces it.
- The timesheet is grouped by week (Monday to Sunday) with each week's total. **Copy** copies the
  whole thing as text; **Spreadsheet** downloads it as a `.csv` file for Excel or Google Sheets.

Hours, the hourly rate and receipt details (date, amount, note) sync between devices and are in Save/Merge backup,
like notes. **Receipt photos stay on the device that took them** (they're too big for the free
sync), and aren't in the backup file: share the ones you need to keep. Photos are shrunk to
1600px so they don't fill the phone. Nuke data doesn't touch Hours.

Hours is self-contained: everything is in the `Hours` blocks of `index.html` and the `mp_hours*`,
`mp_rcpts*` and `mp_clock` keys, so it can be switched off with the gear or removed later.

## Screenshots

**Screenshots** goes through your recent screenshots one at a time, so the things you saved "to
deal with later" actually get dealt with. It's the wide cyan button at the bottom of the home
screen; the number on it is how many are left in the sweep you're on.

**Easiest: connect your Screenshots folder (Android, Chrome 132 or newer).** At the top of
Screenshots, tap **Connect Screenshots folder** once. In the folder picker go to **Pictures** (on
Samsung, **DCIM**), then **Screenshots**, tap **Use this folder** and **Allow**. After that:

- **Go through new screenshots** finds them by itself: the ones in that folder within the range
  you chose that you haven't gone through yet. No selecting.
- **Each screenshot is deleted from your phone once you've dealt with it**, a few seconds after you
  choose (Job, Note, Shelf, Receipt, Save the info, Remind me or Nothing to keep), so **Undo** can
  stop it. **Leave it for next time** never deletes. Turn this off with the tick box on the card.
  Only files in that folder that you went through here are ever deleted. A screenshot shared to
  the app from the Gallery is deleted too, if it's in that folder (matched by name and size).
- If the app is closed before a deletion happens, or Android asks to allow the folder again, it
  happens the next time you tap **Go through new screenshots**.
- **Disconnect the folder** stops it; nothing in the folder is touched.

This card doesn't show where the browser can't do it (iPhone, or older Chrome); the ways below still
work there, and deleting is then up to you in the gallery.

1. Pick how far back to go (**1 week**, **2 weeks**, **1 month** or **Any**), then pick them up
   one of two easy ways:
   - **From your Gallery or Photos app:** open the **Screenshots** album, select them (Samsung
     Gallery: tap **All**; Google Photos: press and hold one, then drag), tap **Share** and pick
     **Possible Pro**. The newest 100 come in.
   - **Or from here:** tap **Pick screenshots** and select a run of recent photos (press and hold
     one, then drag). There's no need to find the Screenshots album: photos that aren't
     screenshots are left out for you.

   Either way, ones you've already gone through are skipped, and ones older than the range are left
   out, each with a button to include them. How it tells a screenshot from a photo: phones save
   screenshots as PNG, or as a JPEG the size of the screen that records the date it was taken but no
   camera (photos always name the camera), so only the start of each file is read. That stored date
   also dates screenshots whose names don't (the photo picker gives names like `1000004349.jpg`), so
   **How far back** works for them too. A screenshot taken on
   another phone and sent to you counts as a photo; **Include the photos** brings those in. A
   single picture shared on its own always comes through.
2. Each screenshot comes up on its own with the text read off it, a **Title** guessed from that
   text, and a **Suggested** choice:
   - **Job**: the title goes on Now.
   - **Note**: the text is saved as a note, with the date of the screenshot.
   - **Shelf**: pick Film, TV, Book, Game or Other and a match, the same lookup as Shelf.
   - **Receipt**: the picture goes into Hours as a receipt, with the amount it found.
   - **Save the info**: into Saved info (below): the text, links and what it is.
   - **Nothing to keep**: done, nothing saved.
   - **Leave it for next time**: skipped for now; it comes back the next time you pick it.
   Under the hint, the screenshot's **links** show as buttons you can tap:
   - Any web address in it (a site's home page, and the exact page if one is visible).
   - **YouTube**: **Watch on YouTube**, straight to the video when its address is in the picture, otherwise
     a YouTube search for its title. The Shelf choice opens on the new **Video** kind, so it lands
     on your watch-later list.
   - **A product** (a plugin, an app, gear: words like plug-in, VST, AAX, free trial, buy now) or **a
     website**: the app looks the brand up and says **What it is** (from Wikipedia) and adds its
     official site (from Wikidata). If it can't find one, **Find its website** searches for it, and
     a sentence from the screenshot says what it's about. A website's title becomes the site's name.
   Products and websites are suggested for **Save the info**, and file under **Products** and
   **Websites**. Notes made from a screenshot keep its links.
3. Every choice has **Undo**. Tap the picture to see it bigger; edit the title, or open **All the
   text it read**, before choosing.
4. At the end you get a plain count of what went where (no confetti or fanfare), and the dates of
   the ones you can now delete from your gallery. **Go through more** picks again.

**Share it to the app (quickest).** On Android, once the app is installed, **Possible Pro** shows
in the share menu. Right after you take a screenshot, tap **Share** in its preview and pick it: the
app opens straight on that screenshot so you can say what it's for before you forget. It works for
links too, so sharing a video from the YouTube app puts it in front of you with **Watch on YouTube**
ready for the Shelf. Shared things that aren't dealt with (or are left for next time) wait in the
app: the Screenshots button counts them and the top of Screenshots has **Go through**. iPhones don't
let web apps into the share menu. After this update, Android may take a day to add Possible Pro to
the share menu; removing the app from the home screen and installing it again does it straight away.

**Remind me.** Under the choices, **Or remind me: Tomorrow, Weekend, Next week** makes a job that
lands on Now that morning (Weekend is Saturday, Next week is Monday). A kept screenshot has **Remind
me: Today, Tomorrow, Weekend, Next week** too. The job's menu has **See the screenshot**, and
finishing the job ticks it done in Saved info.

**Saved info.** The picture is only there to be read: what's kept is the **info**, meaning the text,
its links and what it is, never the picture. Every screenshot you keep (Job, Note, Shelf, Receipt or
**Save the info**) lands under the sweep in **Saved info**, so you can delete the original from your
gallery. (If nothing could be read off a screenshot, its picture is kept instead, so nothing is lost.
Receipts in Hours keep their photo, because that's the receipt.)

It's sorted into sections:

| Section | What goes there |
| --- | --- |
| **To do** | Things made into a job or a reminder |
| **Money** | Receipts, bills, bank details |
| **Health** | Vitamins, supplements, food, recipes, exercise, doctors and prescriptions |
| **Mental health** | ADHD, anxiety, therapy, mindfulness, stress, self-care |
| **Music production** | VST plugins, DAWs (Ableton, FL Studio, Logic...), synths, samples, mixing and mastering |
| **Watch & read** | Films, TV, YouTube, books, games |
| **Products** | Other things to buy, apps and gear |
| **Places**, **Websites**, **Info**, **Other** | Addresses and bookings, websites, everything else |

The section is guessed from the words in the screenshot (a topic like music production or health wins
over the kind of screen, so a YouTube video about mixing goes in Music production) and shown as
**Files under** while you sweep; change it there or later. Saved info is a list: each item shows its
title, a line saying what it is (or its first sentence), its section and date. **Search your saved
info** finds anything written in it, what it is or its links. Every item has a **tick** and an
**×**: the tick marks it done ✅, which crosses it out and moves it after the ones still to deal with
(it stays until you delete it; tap again to undo), and the × deletes it. **Delete the N done** clears
the crossed-out ones in one go. Every delete has Undo. Tap an item to read all its info, change its
title or section, follow its links, **Share** or **Copy text**, set a reminder, or delete it. The
sections are the `SW_CATS` list in `index.html` (keep a section's `id` the same when renaming it;
the old Food section is now part of Health).

Saved info stays on this phone only: it doesn't sync and isn't in the backup file. Items saved before
this change keep the picture they were saved with.

Ones you've gone through are remembered (by file name and size), so you can stop at any time with
**Stop for now** and pick the same screenshots again later: it carries on with the ones you haven't
done. Screenshots older than the range you chose are left out, with a button to go through them
too. A sweep takes up to 100 at a time.

**Read with Claude (optional, much better reading).** The phone's own reader struggles with app
screens, dark mode and fancy fonts. Under **Read with Claude** at the top of Screenshots, paste a
Claude API key and tap **Use Claude**: from then on each screenshot is read by Claude, which gets the
words right, gives it a proper title, writes one line on **What it is** (for a plugin, what it
does), picks the type (receipt, film, TV, book, game, YouTube, product, website or note) and the
section, and finds the receipt total.

- **Getting a key:** sign in at [platform.claude.com](https://platform.claude.com/settings/keys) with
  your Claude account, open **API keys**, tap **Create key** and paste it in. A Claude.ai
  subscription can't be used by a web page; the API is paid from API credit (some plans include
  monthly API credit, claimed under Settings, Billing on claude.ai). A monthly spend limit (under
  **Limits** in the Console) keeps it safe.
- **Which Claude:** **Best** (Claude Opus 5.5) costs about 3 US cents a screenshot; **Cheaper**
  (Claude Haiku 5.5) less than a tenth of a cent, and still reads far better than the phone. The box
  shows how many it has read this month and roughly what that cost (worked out from what Claude
  reports using; the Console has the exact figure). If Opus declines a screenshot, the request is
  re-run on a fallback model in the same call.
- **What's sent:** each screenshot, shrunk to at most 1800 pixels tall as a JPEG, goes straight from
  your phone to Anthropic's API (plus any text shared with it). What comes back is kept on your
  phone like before. Text and links shared without a picture aren't sent.
- **The key** is kept only in this phone's storage. It isn't in **Save backup** files or synced,
  and **Stop using Claude** forgets it. Anyone with the phone unlocked could find it, which is
  another reason for a spend limit.
- **When Claude can't read one** (offline, the key isn't accepted, the credit has run out, or it
  turns one down), that screenshot is read on the phone instead and a note says why. A key that
  isn't accepted, or credit that's run out, turns Claude off until a key is pasted in again.

**Good to know**

- A web page can't look through your photos by itself, so you always choose the screenshots in the
  picker. It also can't delete them from the phone: when a sweep is done, it tells you which dates
  to delete in your gallery.
- Without a Claude key, the text is read on your phone with [Tesseract](https://tesseract.projectnaptha.com/), so your
  screenshots are never uploaded anywhere. The reader (about 7 MB) downloads the first time you use
  it and is kept for next time. Without a connection the first time, you can still type a title
  yourself.
- The date comes from the screenshot's file name where the phone puts it there (Android does; the
  photo picker on some phones doesn't). Ones with no date always count as recent.
- The guesses are simple keyword checks (a total and a card payment means a receipt, Netflix or
  "season" means TV, Goodreads or "novel" means a book). They only highlight a button; every choice
  is always there.
- Looking up what something is sends only the brand (for a website, the part of its address
  before .com; for a product, its title) to Wikipedia and Wikidata, and only for screenshots that
  look like a product or a website. Messages, receipts and the rest are never looked up.
- What's been gone through, and the library, stay on this device; nothing in Screenshots syncs. What you send to
  Missions, Notes, Shelf or Hours syncs as usual.

## Raccoon mode

The raccoon icon opens the timers, laid out like the board. The first time, it asks you
to name your raccoon (**Rackem** unless you pick something else); **Rename** changes it
any time. Three tabs:

- **5 min**: one tap starts a 5-minute quick raid and goes full screen. The
  **+1 min** box adds a minute at a time, but the raccoon gets wilder with every
  minute, and every 5 extra minutes a message pops up: it's into your stash, then the
  stash is gone, then it's raiding your fridge, and so on. The messages are the
  `COON_CHAOS` list in `index.html` (`{name}` is the raccoon's name); edit them freely.
  The raccoon's face changes with the trouble too: calm at first, sneaky once it's into
  your stash (+5 and +10), feral from the fridge on (+15). The three faces are
  `icons/raccoon/calm.webp`, `sneaky.webp` and `feral.webp` (square, transparent, 512px);
  swap in new art with the same names.
- **You choose**: any length from 1 minute to 4 hours, with −5 / +5 buttons.
- **Plan**: line up 5-minute raids like jobs (or pull them in with **From Now**).
  Six raids make half an hour, then a 5-minute break; up to 12 raids, an hour. Tap a
  raid to move it earlier, later or remove it. **Start the run** plays them in order:
  the raid you're on shows as a job card, and tapping its circle moves on early.

Timers fill the whole app while they run (Shrink tucks one into a corner chip; tap it
or the icon to bring it back). The raccoon's name, your plan and a running timer stay on
each device.


## Host free on GitHub Pages
1. Merge to `main`.
2. Repo **Settings → Pages → Deploy from a branch → `main` / root → Save**.
3. Open `https://asciikat.github.io/mission-possible-pro/`.

Without sync, your jobs and cash are saved only in each browser. **Save backup**
/ **Merge backup** at the bottom of the page combine two devices by hand: jobs
from both are kept, jobs finished or dropped on either device stay gone, and
cash, wins and heists keep the higher number.

## Install as an app
Open the site and tap **Install app** (bottom of the page, or the pink ⤓ icon at
the top when your browser offers it). Android Chrome and desktop Chrome/Edge
install it directly; on iPhone the button shows the Safari *Share → Add to Home
Screen* steps. Once installed it opens full-screen with its own icon and works
offline; sync catches up when you're back online.

## Turn on sync (phone ↔ desktop, free)
Sync uses Firebase's free plan: you sign in with Google on each device and
changes show up on the other one within a few seconds. About 10 minutes, once.

1. Go to <https://console.firebase.google.com>, click **Create a project**,
   name it (e.g. `mission-board`). Google Analytics can be switched off.
   The free "Spark" plan is all you need; no card required.
2. **Build → Authentication → Get started → Sign-in method → Google → Enable**,
   pick your email as support email, **Save**.
3. Still in Authentication: **Settings → Authorized domains → Add domain** →
   `asciikat.github.io` (your GitHub Pages address, without `/todo`).
4. **Build → Firestore Database → Create database**. Pick a location near you,
   choose **production mode**, **Create**.
5. In Firestore open the **Rules** tab, replace everything with the whole of `firestore.rules`, then
   **Publish**. Each board, Hood and calendar is readable and writable only by the Google account that
   owns it; the `homies` and `calendar` rules are what turn on sync for The Hood and Ezycal.
   The same Firebase project also runs Little Kitty Cafe ([asciikat/lkc](https://github.com/asciikat/lkc)),
   and publishing replaces all the rules, so always paste the whole file. It is kept identical to
   `lkc/firestore.rules`.
6. Click the **gear → Project settings → Your apps → Web (`</>`)**, register an
   app called `Mission Board` (no Firebase Hosting needed), and copy the
   `firebaseConfig = { ... }` values it shows.
7. On GitHub open `firebase-config.js` → **Edit** (pencil) → replace `null`
   with those values (see the example in the file) → **Commit changes** to `main`.
8. After a minute, reload the site on each device, scroll to the bottom and tap
   **Sign in to sync**. Sign in with the same Google account everywhere.

The values in `firebase-config.js` are meant to be public; the rules in step 5
are what keep your board private. Your to-dos are stored in your Firebase
project.

How sync combines changes: new jobs from either device are added; finished,
dropped or moved jobs disappear everywhere; the newest star change wins; cash,
wins and heists keep the higher number. Undoable actions (drop, reset stars,
call off a big score) wait about 6 seconds before syncing so Undo still works.

### Hood and Ezycal sync too
The Hood (`homies/{uid}`) and Ezycal (`calendar/{uid}`) sync through the same Firebase project and the same
Google sign-in. Sign in once with **Sign in to sync** on the board and both tabs pick it up; each also has
its own sign-in when opened on its own. Nothing to configure beyond the two rules above.
Ezycal's events and the to-do list sync both ways through the board, even when Ezycal isn't open. If the
calendar can't sync, the board says why, under its own sync line.

### Always the newest version
Left open for days, Pro checks for a newer version when you come back to it. On the home screen it loads
it; with something open it shows **New version ready** and an **Update** button.

Optional: drop your own jingle next to `index.html` as
`Mission_passed_jingl_#2-1783759697834.mp3`; otherwise a built-in fanfare plays.

Little Kitty Cafe, the kid rewards tracker that used to live in `kid-rewards/`, now has its own repo:
[asciikat/lkc](https://github.com/asciikat/lkc).
