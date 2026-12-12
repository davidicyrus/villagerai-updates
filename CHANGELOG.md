# VillagerAI update log

## Version 1.0.1 — Saves, weather and villager expressions

**December 12, 2026** · [Download 1.0.1 for Windows](https://davidicyrus.github.io/villagerai-updates/VillagerAI-v1.0.1-Windows.zip)

Windows build 1.11.1. Back up your village using Save file if the game is still open. Close the game, extract the full ZIP to a fresh folder and run Install VillagerAI.cmd. This installs the repaired Player along with the game. An update delivered through the game feed alone cannot replace an old Player.

- Saves now use 192 × 96 bounds for the large map and 48 × 32 for earlier maps. The old disk check could reject valid trees and other map objects. Previously exported village files can be imported into an empty slot. A failed write that left no file cannot be recovered by this update.
- Under Load Village, choose Delete village and confirm the slot. This clears that village, its rotating backups and its local memory archive. Separately exported files and other slots are kept. Stale windows cannot autosave into a reused slot.
- Generated villagers and newborns use different hairstyle selections for men and women. Existing appearances stay intact. To change one, select a villager and open More Info · Inventory → Hairstyle while paused. All 28 styles remain available.
- Weather reports, memories and AI prompts now include Fahrenheit and a description. 55 °F is cool. At 40 °F or below or 90 °F or above, villagers seek safe indoor shelter or take a short break when possible. They still attend to urgent needs and finish deliveries.
- Both living parents celebrate an actual birth. Relatives, friends and nearby witnesses grieve a loss. Strong feelings last up to four turns and show a cause in the profile. Hunger and tiredness alone no longer cause tears. Side views have a separate mouth and tear.
- The Player repairs missing or blank legacy settings using its bundled GitHub Pages address and trusted public key. It preserves configured custom feeds. On launch, a newer compatible signed game offers Install update or Play installed version. No network connection is required to open an already installed game after an unavailable check.

## Version 1.0 — First public release

**December 12, 2026** · [Download 1.0 for Windows](https://davidicyrus.github.io/villagerai-updates/VillagerAI-v1.0-Windows.zip) · [Release page](https://github.com/davidicyrus/villagerai-updates/releases/tag/v1.0)

Create a handful of villagers, give them different ambitions and watch what happens when their plans meet. VillagerAI runs their decisions locally through Ollama. The simulation checks each action and keeps track of what actually happened.

### Life in the village

- **People and families.** Villagers remember conversations, build trust, form rivalries and pursue personal goals. Couples can exchange vows at a landmark. Families can welcome and name children, and the community can gather to remember someone who died.
- **Building and farming.** Watch villagers haul materials and assemble homes in stages. They can furnish their cottages, build bridges and grow carrots, beans and strawberries from seed. Each crop has four visible growth stages.
- **Trade and money.** Villagers start with no coins or bills. Shopkeepers carry stock to their stands, and customers visit to buy goods. Villagers can barter, vote on legal tender and use sales tax revenue to buy materials for public projects.
- **Government.** Villagers elect a mayor, propose laws and cast votes over five turns. Click a completed government fortress to see the court, then open **Votes and rules** to follow a proposal.
- **Personal style.** Choose from 28 hairstyles and 14 clothing styles. Customize colors, patterns, accessories and glasses. Portraits and expressions carry those choices into conversations and scenes.

### Scenes, sound and water

- Weddings, memorials, law proposals, house fires and fatal conflicts play as short pixel-art scenes after a turn finishes. Canceling a turn discards its scenes. The conflict cuts away before contact.
- A flower arch, lanterns and a carpeted aisle mark the wedding venue. The dialogue bar highlights the speaker’s portrait. Proposals and tributes use words from the event. Other lines are scripted. Dialogue appears on screen without voice acting.
- Open **Scenes & audio** beside the save controls to preview all five scenes, replay up to 12 recent moments from this session or turn off automatic playback. Replays leave the village unchanged. Pause, advance, mute or press Escape to skip.
- Listen for wedding bells, rustling paper in court, footsteps, rain and surf. Click or press a key to start audio. Adjust master volume, music, effects and ambience separately.
- Waves, reflections and rain rings animate across the three lakes, pond and ocean. The completed town fountain keeps flowing while villagers are paused.

### Getting started on Windows

1. Extract the Windows ZIP to a fresh folder, then run **Install VillagerAI.cmd**. Allow time for the local AI model to download if needed.
2. Open **VillagerAI Player** and choose **New Village**. Five separate save slots keep villages and their rotating backups independent.
3. At startup, the Player checks GitHub Pages for signed game updates and asks before installing. Public version **1.0** appears as build **1.11.0** in setup and the Player.

## Development history before public 1.0

Earlier builds used internal version numbers.

### v1.10.1 — The village court and classic pixel art

- Click a completed government fortress to enter the court. The mayor sits on a raised dais under a brass scales crest. Stained glass, law books, gold-edged banners and carved oak desks frame the central aisle.
- A ballot box appears during elections and open votes. The court toolbar shows attendance. Use Previous seats and Next seats to see larger gatherings, then click the bottom doorway or Exit court to return to the map.
- Faces and hair use the original character pixel size. Six expressions stay readable at close zoom. Glasses follow the eyes during movement and switch to a single lens in profile.
- Choose from 28 hairstyles in Add → Customize. The 12 new styles include a high puff, a crown braid and a wavy lob. Existing styles retain their saved IDs. Eight accessories have new pixel art.
- Rotate the character or choose Outfit detail to inspect 14 clothing cuts. Look for the apron’s front pocket and rear ties, plaid checks, layered skirts and a festival coat with separate tails.
- Grass, trees and bushes use distinct pixel clusters. Zoom keeps the map’s proportions and enlarges the same artwork. Name labels leave more space for buns and other tall styles.

### v1.10.0 — Outfits, expressions and a village treasury

- Select Add → Customize to set accent and trim colours. Compare 14 outfit styles on shirts or dresses and rotate the preview. The new styles include overalls, a cape and a festival coat.
- Villagers smile, blush, frown, grieve and sleep. Each face follows the animated head. The small map uses simpler features, with finer details in portraits and larger views.
- Each new villager starts with zero coins and zero dollars. A home workshop can make one coin from one precious ore or four dollar bills from two wood. Existing savings are preserved.
- See the **Torch** recipe in Crafting → Workshop recipes. It costs **one wood** and requires no fiber. A villager keeps one torch in their equipment.
- Pixel icons accompany inventory counts, recipes and transaction records. A buyer shows the currency in a thought bubble. A gift giver shows a wrapped present.
- Sales tax starts at zero. Villagers can approve, change or repeal it in a five-turn vote. The treasury buys delivered wood and stone for roads, bridges, the town square and the government fortress. See Market for balances, totals and recent transactions.
- High sociopathy, maliciousness and evil settings can escalate adult feuds into house fires or fatal conflicts. These fictional events have consequences for moods, civic records and the village cemetery.

### v1.9.8 · Village laws, weddings and cottage gardens

**December 11, 2026** · [Download v1.9.8 for Windows](https://raw.githubusercontent.com/davidicyrus/villagerai-updates/main/VillagerAI-v1.9.8-Windows.zip)

- **Village laws.** Passing a law such as “Accept coins as legal tender” now enables coin payments. Villagers consider active laws when deciding what to do. To deliberately break a rule the game can enforce, a villager must identify the law and give a reason. The local AI can still interpret policies that have no programmed effect.

- **Weddings.** Villagers can propose marriage and hold a wedding at a landmark such as a garden or town square. Both partners must agree and exchange vows in person before a marriage goal counts as complete. Meeting someone no longer completes the goal.

- **Cottages.** Redesigned interiors feature detailed furniture, curtained windows and a hearth. Outside, cottages have new façades and fenced flower beds.

- **Clear entrances.** New building sites leave room in front of house doors so villagers can get in and out.

- **Gardens.** Carrots, climbing beans and strawberries each have their own seeds and four visible stages of growth. Garden plots vary in size. Carrots mature in 8 turns, beans in 10 and strawberries in 12.

- **Village commerce.** The village can vote on the rules for a new permanent market venue alongside existing refreshment stands.

#### Installing v1.9.8

This is a manual update. Close VillagerAI, extract the entire ZIP to a fresh folder, then open **Install VillagerAI.cmd**. Launch **VillagerAI Player** from the desktop after setup finishes. This version includes the v1.9.7 setup fix for the “path is not of a legal form” error.

**Windows ZIP SHA-256**

`3244003ab05e08d5c3e5a249c4dec544d49dafacf849352a6154eada4ffdae08`
