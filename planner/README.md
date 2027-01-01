# The Family Club

Est. 2026 · Your household, in motion. The family planner, styled like a vintage motoring club: racing green, cognac leather, parchment, espresso and pepita, with houndstooth texture, an editorial serif and a technical monospace.

A shared planner for both parents: who has the kids, what's on the calendar, what's for dinner and what needs buying. Runs as a claude.ai artifact, from a phone, tablet or computer.

## Sections

| Tab | What it's for |
| --- | --- |
| **Dashboard** | This week as an editorial calendar (one row per day: events, dinner, what's due, trips, care gaps), family priorities on a leather card, care still to cover, the next dinner and what's coming up after this week. |
| **Calendar** | Day, Week, Month and Agenda views. Family avatars at the top show one person's events (tap again or Everyone to clear). Events carry a stripe in the colour of who's on them and can have several people. Drag a planner event, task or dinner to another day in the Week, Month or Agenda view (Google events stay put). The round **+** button adds an event, task, dinner or trip to the day you're on. **✈ Trip** is in the add menu. |
| **Tasks** | Tasks (owner, due date, area, repeat, ★ family priority; grouped Overdue / Today / This week / Later / Someday, with each person's load at the top), Errands, Groceries (the shared grocery list) and Maintenance (repeating house jobs; the full house history stays in the House Book). |
| **Household** | A card per person, kids included. Grown-ups show with this week's care, open tasks and standing responsibilities; tap one for their week day by day. The kids with today's care and gaps. **Settings** holds everything that used to be Setup. |
| **Plans** | Dinners & reservations (hosting, going out, at someone's place: guests, time, restaurant and confirmation, menu, a getting-ready checklist, notes), trips as tickets with their own packing lists, and reusable packing lists. |
| **Notes** | Things to remember, shared lists, recipes (the meal ideas box) and guests (what they love, what to avoid, and what you served them last time). |

Old links still work: #today and #week open the Calendar, #lists and #tasks open the Tasks, #meals opens the Plans and #family opens Household settings.

The weekly meal grid is gone; anything saved in it still shows as that day's dinner.

On phones the tabs sit along the bottom of the screen.

## Trips and stays

One entry covers a stretch of time: a family trip ("Visiting Mama's parents, Dec 20 – Jan 2") or a stay with someone ("Sleepover at Aya's, Friday evening → Saturday morning"). It fills every care block it covers for the kids picked, shows as a bar across the Week view, and is edited or removed in one place. Quick add understands both.

## How care is organized

- **School days** have Drop-off, Pickup and After school. **No-school days** have Daytime. **Evening** and **Overnight** apply every day. Each block can be turned on or off in Setup.
- A child who isn't in school always gets the no-school blocks.
- Office days: Setup tracks who's usually in the office and on which days (Baba: Wednesday and Thursday to start). The Calendar shows In office / Not in office for each day (weekends only when set), and any day can be switched.
- No-school days come from Google Calendar: a "No school" event marks the day, and the mark goes away if the event does. The planner only reads Google Calendar; it never changes it. Days someone set by hand are left alone.
- A weekly choice ("every Wednesday") applies from the chosen day forward and fills only days nobody has set. One-off choices are kept.

## Quick add

Type or say what's coming up, paste a school email, or add a photo or screenshot. Claude finds the events, to-dos and no-school days in it; you tick the ones to add.

## Meal ideas

Save a recipe you want to try: paste its link plus the caption or recipe text, or add screenshots, and Claude pulls out the name, ingredients and steps. The planner can't open links itself. From a saved idea, plan it for a day (and add its ingredients to the grocery list), or pick it from a day's meal. Recipes can be tagged (Quick, Kid-friendly, Slow cooker…), marked a family favorite or "not again", and filtered or searched. Each recipe counts how often it's been planned. "Cook it" opens a big-text view of the ingredients and steps that keeps the screen on. Any meal in the plan can be saved to the box. Claude's meal suggestions favor family favorites, skip "not again" recipes and avoid recent repeats.

The grocery list, pantry list and meal suggestions from Claude have been set aside for now; anything saved in them is kept.

## Kitchen display

Family photos (added under Household → Settings → Kitchen display) rotate on the kitchen display, and after a quiet spell (2–30 minutes, set per device) they play full screen with the clock. Tap to wake it. Photos are kept in the planner's own file storage, not the database.

Add `#kitchen` to the planner's link (or tap Kitchen display in Setup) for a full-screen, big-text view meant for a tablet or old phone on the counter: the time, weather, who has the kids today, today's events, dinner (tap to cook) and tasks due, and tomorrow. It updates by itself, dims from 9pm to 6am, and can keep the screen on.

## Connections

The page uses the viewer's own claude.ai connectors, so each person connects their own accounts.

| Connector | Used for |
| --- | --- |
| Google Calendar | Showing events and finding no-school days (read only) |
| AccuWeather® | Daily forecast in the Calendar, day and week |
| Google Drive | Backups |

It also uses Claude (quick add and meal ideas), voice input where the browser supports it, and file downloads (backups).

## Where data is kept

Family data (schedules, events, meals, groceries, tasks) is stored with the artifact on claude.ai and shared by everyone with edit access. **None of it is in this repository.** Setup → Backups can save a copy to Google Drive or download one, and restore from a backup file.

## Home-screen icon

`icon/family-planner-icon.png` (drawn from `icon/icon.svg`) is the planner's app icon. claude.ai decides the icon for a plain "Add to Home Screen", so to use this one on an iPhone or iPad, make a Shortcuts shortcut that opens the planner's link and give it this picture as its icon. `thumb.png` is the preview picture shown on the claude.ai gallery card and in shared links.
