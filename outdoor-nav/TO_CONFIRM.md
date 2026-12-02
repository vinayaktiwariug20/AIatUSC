# Things to confirm

What Doorstep assumes but nobody has confirmed yet. When one is answered, update the data (the file and field are named), add who said it and the date to its note, and tick it here. Remove ticked items once the change has merged.

Last gathered: 2026-12-01.

## Ask USC Transportation (supervisors)

- [ ] **Orchard Ave entrance to the Jefferson structure: what does the arm check?** Any USC ID card, or a parking permit on the card? And is it really open to them at all hours? Doorstep treats it as USC ID only, all hours. Data: `data/gates.json` gate `orchard`.
- [ ] **Total spaces in each structure**, not counting reserved spots: Downey, Jefferson, Royal, McCarthy, Figueroa, Flower, Shrine, Grand, Lot 2, Lot V, 37th Place. Until then, staff type the total once per device in Space count, and the Parking overview shows "—". Data: add `spaces_total` to each structure in `data/mobility.json`.
- [ ] **When is a structure "Filling"?** Doorstep says Filling at a tenth of the total or less (50 or less without a total). Code: `ctResult` in `outdoor/static/index.html`.
- [ ] **Which days the gates run Holiday hours.** Doorstep uses every weekday that USC's academic calendar calls a Holiday. Open: the Wednesday before Thanksgiving, Veterans Day, Thanksgiving Saturday and Sunday (on weekend hours now), and the winter break days outside Dec 25 to Jan 1. Add the 2027-28 dates once USC publishes them. Data: `holidays` in `data/gates.json`.
- [ ] **Grand Avenue structure: is it USC ID only at all hours?** Street View (May 2024) shows a "USC ID required" sign at the entrance; the gate schedule says open 6 am to 6 pm on weekdays, USC ID at other times. Data: gate `grand` in `data/gates.json`.
- [ ] **Game-day visitor access** for Jefferson, Figueroa, Flower, Shrine, Lot 2, Lot V, 37th Place and Grand. Data: `game_access: "unconfirmed"` in `data/mobility.json`; Jefferson is left out on home-game dates until then.
- [ ] **Flower Street structure's height clearance.** Data: `clearance_in` in `data/mobility.json` (Flower has none, so drivers see "Clearance not on file").

## Check on site

- [ ] **Campus entrance pins**: Royal, Downey Way, Jefferson Blvd, McCarthy Way and the DCC-PSD gate were pinned from maps, not on site. McClintock and Watt Way came from the field survey. Data: `gates` in `data/mobility.json`.
- [ ] **Lot 2 walkways**, east and north. Data: `LOT2.ped.east`, `LOT2.ped.north` in `data/surveyed.json`.
- [ ] **Shrine**: car entrances on 32nd St and Jefferson, and the door for people on foot (placed 3 m east of the 32nd St entrance). Data: `SHRINE.*`.
- [ ] **Flower**: both car entrances and both doors. Data: `FLOWER.*`.
- [ ] **Grand**: car entrance and exit-only driveway; the doors for people on foot are not pinned yet (walks start at the car entrance). Data: `GRAND.*`.
- [ ] **37th Place**: the stretch, and the drives in from McClintock (past the Downey entrance) and Watt Way (past the booth). Data: `37st` in `data/mobility.json`, `37ST.veh.main`.
- [ ] **Orchard Ave driveway** pins: arm, 90-degree turn, structure. Data: gate `orchard` in `data/mobility.json`, `JEFFERSON.veh.orchard`.
