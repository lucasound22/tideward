# Tideward UAT report (final)

Scripted end-to-end playthrough through the real UI on emulated iPhone and iPad sizes (Chromium with touch and pixel-ratio emulation), plus feature tests and long soak runs. Apple's WebKit engine was not available in the test environment, so Safari itself was **not** tested; please spot-check on a real iPhone and iPad. Audio was verified to compose and schedule without errors but I could not listen to it.

## Scenario (every step must pass)
1. splash dismissed
2. help guide shown on first game
3. game started with cash
4. tap port opens Port tab
5. offers fit starter ship and a bid can be won
6. Load & go sails ship
7. ship arrives and docking prompt appears
8. cargo delivered and paid
9. all tabs open (Bank shows office and rivals)
10. Fleet status strip shows each ship
11. Port tab shows backstory and regional goods
12. Captain log opens and lists events
13. Jobs tab shows board objective
14. Yard elevator floors incl. Future
15. Tech tab upgrades and terminals
16. Port tab animated harbour and trade goods
17. Globe opens
18. Bankruptcy restructures instead of ending
19. help button opens guide

## Device results
| Device | Steps passed | Horizontal overflow | Touch targets under 32px | Text under 10.5px |
|---|---|---|---|---|
| iPhone 13 portrait (chromium) | 19/19 | none | none | none |
| iPhone 13 landscape (chromium) | 19/19 | none | none | none |
| iPad portrait (chromium) | 19/19 | none | none | none |
| iPad landscape (chromium) | 19/19 | none | none | none |

## Feature tests
- **Docking mini-game:** all 7 harbour layouts (open quay, between ships, finger slip, river wharf, lock and basin, ferry terminal, T-pier) start, respond to throttle and rudder, move slowly, and complete when alongside the berth.
- **Hazard mini-games:** all 8 (iceberg, reef, rescue, storm, pirates, tsunami, volcano, naval cordon) run to completion; every detour, ransom, bribe and fight choice resolves.
- **Customs:** the contraband shell-game completes with a pass or a caught result.
- **Notifications:** background events go to the Captain's Log with an unread badge; only events that concern you show as toasts (maximum two at once, at the top of the map).
- **Fleet tracking:** a status strip shows every ship's stage (sailing with ETA, delayed, awaiting berth, idle, cargo waiting, needs repairs); tapping a chip selects the ship.
- **Ports:** 68 ports, all mutually reachable, each with a backstory and regional goods.
- **Soak:** start eras 1987, 1995, 2005, 2025 and 2050 auto-played 12 to 30 game years: no script errors, no NaN money, fleet never below one ship, saves about 55 KB.

## Fixed in this pass
Header crowding on phones, toasts covering buttons, cluttered map labels (now a label budget on small screens), speed too fast (1x is now 3 seconds per game day, speeds 1/2/4/8x), event frequency halved, dock canvas fitting phone height, a missing night-lights variable in ship drawing.
