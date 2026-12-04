# Peer feedback response — December 3, 2026

Started from the teammates’ latest main revision, 86d16c5. Existing source, BOM and schematic improvements are preserved.

| Feedback | Action |
| --- | --- |
| Home too busy | Moved the full function story, browser game and hardware video to function.html, demo.html and video.html. Home now has ordered links followed by equal-format team credits. |
| Story too dense / out of order | Rewrote it chronologically with named inputs/outputs/components and larger text. Instructions appear above the playable game. |
| Wiring easier as an image | Added zoom/pan image reader, keyboard access and subsystem switching; PDFs remain available. The all-wire image is rendered at 7,000 pixels high. |
| Drawing dark | Teammates had already supplied the white-background drawing; kept it white in previews and reader. |
| Add part detail / exploded view | Latest assembly PDF already has an exploded view and dimensioned top/front views. Added an item-number mechanism guide and only dimensions explicitly supplied in that sheet. No guessed fabrication dimensions. |
| Conflicting model names | Latest CAD lists MG995, SG90 and MR106-2RS. Per Mitch’s direction, authored website/diagram labels follow that CAD. Original firmware bytes and source comments remain unchanged. |
| FSM labels and undefined shorthand | Added descriptions and local term definitions next to every diagram; clarified integer-score redraw and flip/new-ingredient labels. |
| Pseudocode hard to read | Fixed raw comparison symbols being parsed as markup, rewrote with spacing and descriptive wording, and increased the font/line spacing. |
| Code listings / BOM present | Preserved all 101 source entries and the team’s BOM values. |
| Gems brief | Kept the three core lessons and added concrete project examples plus optional fabrication/integration/documentation notes. |

Schematic label edits change the micro-servo annotation from S51 to SG90 and remove the old manufacturer label; electrical connectivity is unchanged. The unmodified assembly drawing is the naming authority. This is a documentation change, not a new hardware verification or firmware change.
