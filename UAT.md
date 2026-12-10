# Tideward UAT report (final)

Scripted end-to-end playthrough through the real UI on emulated iPhone and iPad sizes (Chromium with touch and pixel-ratio emulation), plus long soak runs. Apple's WebKit engine was not available in the test environment, so Safari itself was **not** tested; please spot-check on a real iPhone and iPad. Audio was verified to compose and schedule without errors but not listened to.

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
10. Jobs tab shows board objective
11. Yard elevator floors incl. Future
12. Tech tab upgrades and terminals
13. Port tab animated harbour and trade goods
14. Globe opens
15. Bankruptcy restructures instead of ending
16. help button opens guide

## Results
| Device | Steps passed | Horizontal overflow | Touch targets under 32px | Text under 10.5px |
|---|---|---|---|---|
| iPhone 13 portrait (chromium) | 16/16 | none | none | ⚓ TIDEWARD:10 |
| iPhone 13 landscape (chromium) | 16/16 | none | none | none |
| iPad portrait (chromium) | 16/16 | none | none | none |
| iPad landscape (chromium) | 16/16 | none | none | none |

The flagged text is the decorative pixel-font logo. Body text, port names and ship names are 11px or larger.

## Endless soak
All five start eras (1987, 1995, 2005, 2025, 2050) auto-played 20 to 30 game years with random purchases, upgrades, terminals, trades and card choices, re-rendering every tab each year. No script errors, no NaN money, fleet never below one ship, saves about 35-42 KB.

## Music
Eight original sea-shanty songs are composed in code (march, jig, rock, waltz, ballad, funk styles; dorian, mixolydian, harmonic minor, major and minor modes) with lead, harmony, bass, chords or arpeggios, pad and drums. Each runs 1.5 to 3 minutes, then the next begins: all eight compose with zero bad notes and rotate in order.

## Balance check
Each of the 28 ship types was auto-run alone for two years. Yearly return is now between about 0.2x and 2.4x of ship price (payback 6 months to several years), so small ships are viable early and big ships pay off later. Contracts include a flat per-distance fee so a starter Coaster earns a profit, and crew costs scale with ship size.

## Fixed in the final passes
- Day-1 milestone freeze, saved-game boot crash, buy-before-day-1 crash, missing starter offers, early Electronics cargo, lost taps from constant re-rendering, phone-landscape layout, small text and sliders.
- Economy rebalanced; new: coaching tips for the first three deliveries, one-tap Load and go from the Port tab, estimated profit on offers, on-time delivery streak bonus, richer docking and hazard mini-game graphics, map vignette.
