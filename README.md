# Stick Survey

A phone web app for the training center. Plug an ANT+ stick into an Android phone and walk the room to:

1. **Get a heat map** of the trainers' signals: where a stick would hear them well, and where it wouldn't.
2. **Find the best stick for each trainer**: every one of your sticks ranked by how well it hears that trainer.

The stick only listens, so you can survey **during a class** without disturbing anything. It's the most realistic time to do it anyway: real riders and real interference.

## Files
`index.html` (the app), `manifest.json`, `sw.js`, `app-icon.svg` (these three let you install it to the home screen and open it offline).

## Put it online (once, about 5 minutes)
Phones only allow USB access from an **https** page, so the files have to be hosted. GitHub Pages is free and the simplest option:

1. Make a free GitHub account and create a new public repository named `stick-survey`.
2. **Add file → Upload files**, drop in the 4 files, and click **Commit**.
3. **Settings → Pages → Branch: main / (root) → Save.**
4. After a minute it's live at `https://<your-username>.github.io/stick-survey/`.

Any https web host works too, for example a folder on the training-center WordPress site uploaded through the host's file manager. The 4 files just need to sit in the same folder.

## On the phone
- **What you need:** an Android phone, a USB-C OTG adapter, your ANT USB stick, and ideally a short USB extension on a selfie stick or monopod, so the stick sits at mounting height instead of in front of your body.
- Open the address in **Chrome**, then use ⋮ → **Add to Home screen**. It opens like an app from then on.
- **First time you connect**, if Android asks which app should handle the stick, choose Chrome. If Garmin's *ANT Radio Service* or *ANT USB Service* apps are installed and grab the stick, disable them in Android Settings → Apps while you survey.
- Turn the phone's Bluetooth off while surveying. It transmits in the same 2.4 GHz band.
- iPhones can't do this, because Safari doesn't support USB devices.

## Use
**Setup tab (one time)**
1. Room: trainers per row, front first (6, 7).
2. Your sticks: tap **Place sticks**, then tap the map where each one is mounted. Rename them if you like.
3. Pair trainers: tap **Connect**, power up the trainers, spin one bike at a time (its row shows watts), and pick its spot.

**Heat map tab**
- Tap where you're standing. Tapping a stick (◆) snaps to it. Hold the stick up at mounting height, and tap **Record here**. 20 seconds is plenty.
- Record at each of your sticks, then fill in the room: between the rows, along the walls, anywhere you could mount one. Once 3 spots are recorded, the map shades in.
- The chips along the top switch the map between the average trainer, the weakest trainer, or any single trainer.
- The **dashed circle** is the best point in the area you've measured. Faded shading is far from any reading, which means it's a guess, so go measure there.
- **Live at the phone** updates every second. Move the phone and watch the numbers change, which is handy for testing a spot before you mount anything.

**Trainers tab**
- A room map with a line from each trainer to its best stick, a table, and the weakest trainer called out.
- Tap a trainer to see every stick ranked for it (% received and signal strength), its own heat map, and whether a spot you've measured would beat its current best.
- **Limit trainers per stick**, if your studio software caps how many trainers one stick can run.

Rough guide: **95%+ of messages received is solid**, 85–95% marginal, below 85% you'll see dropouts.

## Data
Everything is saved on the phone, in Chrome's storage for that address. Under Setup → Data: **Export CSV** gives every reading, with spot positions, for a spreadsheet. **Back up** / **Restore** saves or reloads a JSON file. **Try the demo** runs a pretend stick in a pretend room, with its own separate data.
