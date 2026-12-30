# Tideward UAT report

Run on iPhone and iPad screen sizes in Chromium with touch emulation. Apple's WebKit engine was not available, so real Safari was **not** tested. Audio was not listened to. The test script was rebuilt after a workspace reset and is shorter than earlier runs; ship arrival is fast-forwarded with the auto-captain.

| Device | Passed | Script errors |
|---|---|---|
| iPhone portrait | 12/12 | 0 |
| iPhone landscape | 12/12 | 0 |
| iPad portrait | 12/12 | 0 |
| iPad landscape | 12/12 | 0 |

## Checks
- Donate button visible in the header with the PayPal link
- New game starts and the map renders
- A fitting offer can be won
- Load and go sails the ship
- Ship arrives, docks and is paid
- All tabs open
- Trade goods stays open and scroll is kept after buying
- Research completes and the almanac lists it
- Menu opens with donate link
- Touch docking screen opens with on-canvas controls
- Saved game restores after reload
- No sideways scrolling

## New-player playtest
Scripted play using only the yellow next-step bar reached 6 deliveries on all four screen sizes, with no script errors. This checks that the path works, not whether it is fun.
