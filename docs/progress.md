# Progress

## Built so far

### World and seasons

- Four 10-day seasons on a smooth yearly curve of temperature and day length;
  a new game starts in summer. Winter is deliberately the hardest season.
- Daily weather (clear, overcast, rain, snow), snow lying through winter, and
  nature regrowth that pauses in the cold.
- A living forest floor: trees, bushes and berries, mushrooms at several
  stages, grass, rocks, a pond for fishing, and ambient animals (squirrel,
  hare, fox) behind the scenes.

### People

- Pawns are individuals: name, past, look, daily schedule, and per-pawn work
  priorities. Higher-priority work is claimed first; a resting higher-priority
  pawn also defers a lower-priority one from taking a job.
- Skills grow by doing — chopping, mining, construction, hauling, hunting,
  carpentry, medicine, cooking (butchering so far) — with no classes and no
  point-buy.
- Mood with stress and breakdowns, driven by cold, hunger, darkness, company
  and rest; social relations at a lit fire or shared table shape opinions,
  loneliness, company, rest, fire choice and grief.
- Health: six body parts, frostbite, work accidents, non-contagious diseases,
  automatic treatment jobs using medicinal herb, and carrying immobile
  patients to warmth and a bed.

### Survival core

- Fire as a living system: fuel burns down over time, pawns refuel fires,
  and warmth spreads through a diffused temperature field that room size
  naturally affects.
- Food from gathering (berries, mushrooms, medicinal herbs), fishing, and
  bow hunting with arrow crafting; carcasses are butchered into meat, bone
  and hide; mushrooms, meat and fish are roasted at a lit fire or stove —
  raw meat stays inedible until roasted.
- Spoilage and freshness for food and wooden items, wooden building wear
  with player-ordered repair, and layered storage: stockpile zones with
  priorities and filters, tool racks, planned hauling between stores, and a
  storage panel with totals.
- Tools in both hands: fetched or exchanged when missing, dropped and
  returned by hand from the pawn card, or parked on a tool rack.

### Building

- Full construction flow: sites, walls, doors, floors, foundations, furniture,
  demolition, and continuous placement — after placing, the building stays
  armed for the next one.
- Vertical settlement: upper floors, roofs and stairs, beams that carry
  cross-floors, a cellar dug into the ground, and ground-level structural
  support with collapse when support is removed.
- Rooms are detected from the built walls; pallets and beds give every pawn
  a place to sleep; a chopping block, sawmill and carpenter bench turn logs
  into firewood, planks and crafted goods.

### Knowledge

- Techniques are not researched at a bench. A fragment is remembered, tried
  for real with materials at a suitable station, then formalised by
  discussing it with the pawn who managed the trial, resting by a lit fire.
- Implemented so far: a discovery journal with progress bars whose segments
  are the actual requirements (talk, prove, trial, formalise), learning
  chains such as mushroom roasting, the sawmill, and the stone
  pickaxe — first stocked stone, overnight idea, short discussion, a quota
  of three stocked stones, a spent trial pick, then the real recipe.
- An in-game encyclopedia (Nature, Items, Buildings, Skills, Attributes,
  Mechanics), a staged guided tutorial, and full save/load. Trial tools are
  spent proving the technique and give no usable tool back.

## Recently fixed

- **Storage locking.** One stack (or one rack, or one ground pile) can be
  locked: pawns then never take from or deliver into it, with no emergency
  bypass, while spoilage continues. Fixed audit findings: single deliveries,
  feeding the sick, herb treatment, rack demolition spills, ground-pile
  merging, hauling claim/pickup rechecks, and tool-return replanning all
  respect the lock now.
- **Map objects panel (O key).** A right-side panel listing ground items
  outside storage, bushes and mushrooms, with search, filters and expandable
  groups; clicking a row flies the camera there and selects the object.
- **Object cards.** Nature cards show the base name with maturity as a
  separate stage line; single-verb action buttons (harvest, chop, cut, mine,
  fish, hunt) toggle the same designation as right-click; the animal card's
  follow button sits beside its activity label, like pawn cards.
- **Placement and jobs.** Building placement is unified: every building stays
  armed after placing (Esc / right-click / menu exits). Resting pawns with
  higher priority now correctly defer lower-priority job claims.
- **Knowledge bar segments** — quota is its own segment after the talk
  segment, not averaged into it; the idea that opens a page is a chronicle
  entry, not a bar segment. Trial knife, rod and pickaxe are spent.

- **Thermal core** — a fire's own cell is now the hottest point, with the
  surrounding warmth unchanged; a loaded gait fix scales the walk swing to
  the actual carried speed.
