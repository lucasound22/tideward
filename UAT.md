# Tideward UAT report (final)

Scripted end-to-end playthrough through the real UI on emulated iPhone and iPad sizes (Chromium with touch and pixel-ratio emulation), plus feature, regression and soak tests. Apple's WebKit engine was not available in the test environment, so Safari itself was **not** tested; please spot-check on a real iPhone and iPad. Audio was verified to compose and schedule without errors but I could not listen to it, and I could not judge how the docking mini-game feels by hand.

## Scenario (every step must pass)
1. splash dismissed\n2. help guide shown on first game\n3. game started with cash\n4. tap port opens Port tab\n5. offers fit starter ship and a bid can be won\n6. Load & go sails ship\n7. ship arrives and docking prompt appears\n8. cargo delivered and paid\n9. all tabs open (Bank shows office and rivals)\n10. Zoom and pan: zoom in changes view, reset restores\n11. Custom captain and home port carried into the game\n12. Newspaper opens with an article\n13. Port list is alphabetical\n14. Country flag shown on the Port tab\n15. Zoom buttons hidden on touch devices\n16. Headquarters upgrade and home-port registry work\n17. On-canvas touch docking controls respond (throttle lever and steering)\n18. Fleet status strip shows each ship\n19. Port tab shows backstory and regional goods\n20. Captain log opens and lists events\n21. Jobs tab shows board objective\n22. Yard elevator floors incl. Future\n23. Tech tab upgrades and terminals\n24. Port tab animated harbour and trade goods\n25. Globe opens\n26. Bankruptcy restructures instead of ending\n27. menu opens the how-to-play guide\n28. Returning player: saved game restores after reload and the map renders

## Device results
| Device | Steps passed | Horizontal overflow | Touch targets under 32px | Text under 10.5px |
|---|---|---|---|---|
| iPhone 13 portrait (chromium) | 28/28 | none | none | none |\n| iPhone 13 landscape (chromium) | 28/28 | none | none | none |\n| iPad portrait (chromium) | 28/28 | none | none | none |\n| iPad landscape (chromium) | 28/28 | none | none | none |

## The "stalls after the loading screen" bug
Cause: the start-up code ran before several later definitions existed. Anyone with a saved game hit an error while drawing the first screen and the game never started. Start-up now runs last, and is wrapped so a bad or old save falls back to a fresh start. Tested: fresh start, saved game, old-format save, corrupt save and invalid save all start correctly and render the map.

## Feature and regression tests
- Touch-first controls: zoom and docking buttons hidden on touch devices; docking uses an on-canvas throttle lever, drag-to-steer and four thruster pads. Mouse-and-keyboard mode shows buttons and can be switched in the menu.
- Flags: 68 ports with a pixel-art national flag on the map, in the port list and in the Port tab; ships fly your home-port ensign.
- Home port: your base and ship registry; new ships are delivered there; crew costs depend on the flag; headquarters upgrades appear on the map; relocation option.
- Mini-games: docking (7 layouts, gusts, fishing boats, star rating), 8 hazard games (shield pickups, combo crates, paired pirate skiffs), customs shell game, sway-and-weight loading, regatta with gusts and rocks, and the engine-room repair game (win and fail paths).
- Sound: 26 effect names run without errors; engine and thruster sounds in docking, regional port ambience, event sounds.
- Soak: start eras 1987 to 2050, 12 to 30 game years, no script errors, no NaN money.
