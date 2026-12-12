# Tideward UAT report (final)

Scripted end-to-end playthrough through the real UI on emulated iPhone and iPad sizes (Chromium with touch and pixel-ratio emulation), plus feature tests and long soak runs. Apple's WebKit engine was not available in the test environment, so Safari itself was **not** tested; please spot-check on a real iPhone and iPad. Audio was verified to compose and schedule without errors but I could not listen to it, and I could not judge how the docking mini-game feels by hand, only that it runs and completes.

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
10. Zoom and pan: zoom in changes view, reset restores
11. Custom captain and home port carried into the game
12. Newspaper opens with an article
13. Port list is alphabetical
14. Fleet status strip shows each ship
15. Port tab shows backstory and regional goods
16. Captain log opens and lists events
17. Jobs tab shows board objective
18. Yard elevator floors incl. Future
19. Tech tab upgrades and terminals
20. Port tab animated harbour and trade goods
21. Globe opens
22. Bankruptcy restructures instead of ending
23. menu opens the how-to-play guide

## Device results
| Device | Steps passed | Horizontal overflow | Touch targets under 32px | Text under 10.5px |
|---|---|---|---|---|
| iPhone 13 portrait (chromium) | 23/23 | none | none | none |
| iPhone 13 landscape (chromium) | 23/23 | none | none | none |
| iPad portrait (chromium) | 23/23 | none | none | none |
| iPad landscape (chromium) | 23/23 | none | none | none |

## Feature tests
- New game flow: captain preset, full character and company customisation (skin, hair, style, look, jacket, portrait, hull colour, logo colour, office, name, motto), home port chosen from an A to Z list, difficulty and start era.
- Map: pinch, wheel and double-tap zoom, drag to pan, tap ports or ships, zoom buttons, enlarge-map toggle; labels scale with zoom.
- Docking: all 7 layouts complete; easier tolerances, slower ship, guide line to the berth.
- Hazards: all 8 mini-games and every choice resolve; floating crates can be collected for cash.
- New mini-games: supervise loading (crane timing, pay bonus) and the harbour regatta (card event).
- Ports: 68 ports with backstories, regional goods and local favour; 8 regional looks (plus 10 landmark ports) and 7 regional music themes.
- Press: newspaper articles for deliveries, milestones, losses, scandals, rescues, achievements and yearly results; unread badge.
- Soak: start eras 1987 to 2050, 12 to 30 game years each, no script errors, no NaN money.

## Fixed in this pass
Cluttered phone screen (menu replaces six header buttons, coaching tip only until the first delivery, collapsible port sections, compact fleet chips, music note moved off the toast stack, label budget), docking tolerances, alphabetical port list, home port selection.
