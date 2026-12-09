# Pictures from the launch evening (3 Dec 2026, MOB-ART studio)

Photographs by Naderi Photography (81 originals, full resolution, `DSC0….jpg`) and 24 phone pictures of the
set-up, the displays and the evening that Eytan added on 9 Dec 2026 (`IMG_….jpeg`). All originals are kept
outside this repo in `~/ashth/event-photos/2026-12-03-launch-event-naderi-photography/`.

## What is here

- `NN.jpg` — the full picture the slideshow shows (long edge 2000 px, camera metadata removed; the phone
  pictures are also converted from Display P3 to sRGB and carry no location data).
- `t/NN.jpg` — its tile in the grid: 720×480, or 720×960 for an upright picture; `t/NNw.jpg` (1440×480) for a
  picture shown two columns wide.

The gallery opens straight from https://www.ashth.eu/thank-you/#pictures (`#photos` and `#evening` land on the
same place). It is drawn from the `EVENING_PHOTOS` array near the
end of `thank-you/index.html`; the order of the array is the order on the page. An upright picture carries
`tall:1` and takes two rows; `wide:1` takes two columns on desktop and is an ordinary tile on phones. To close
the grid with no gap, count an upright picture as two tiles: the total must be a multiple of three with the
wide one counted as two (desktop, three columns) and even with it counted as one (phones, two columns). With
71 pictures that is 15 upright tiles, 55 landscape tiles and the wide one: 87 on desktop, 86 on phones.

The gallery ends on picture 75, Kuntal beside the Thank You banner: Eytan asked for it "at the very end", so
keep it the last entry of the array. It sits bottom right at both widths. On desktop that follows from the
order of the last four entries (two landscape tiles, the wide street view, then 75). On phones the last three
carry `m:1` or `m:2`, which pins them to the left or right column; without those flags 75 would leave a gap.

## The slideshow

A click or tap on a tile opens the picture over the page (it used to open in a new tab, which took visitors
off the site; Eytan, 9 Dec 2026). Arrows, the arrow keys, a swipe or a click on the picture move to the next
one; Close, Esc, a click beside the picture, a swipe down or the browser's Back button return to the page at
the same place. The code is at the end of the same script as the array. Without JavaScript a tile opens its
picture in the same tab.

## The link preview and the pictures link (9 Dec 2026)

`og-pictures.jpg` (1200×630) is the picture WhatsApp, Messages and the social networks show for
www.ashth.eu/thank-you/. It is a collage of four gallery pictures with no guest's face in it: 02 (Kuntal), 04 (rings
chosen from a tray), 37 (the collar necklace) and 43 (the heart earrings). Until 9 Dec the preview was the
Thank You card (`img/thanks/og-thanks.jpg`); Eytan asked for the preview picture and text to be about the
pictures once the thank-you messages had gone out, and did not want a separate page for it. If one of the four
pictures leaves the gallery, rebuild the collage.

The send tool's Pictures tab (www.ashth.eu/send/#pictures) sends each guest
`https://www.ashth.eu/thank-you/?pictures#n=First`. `?pictures` makes the page open at the gallery (a short
script next to the personal-link code) and gives the link an address WhatsApp has never previewed, so the old
card cannot come back from its cache. The first name stays in the `#fragment`, as on every other personal link.

## The photographer's pictures: selection of 9 Dec 2026 (23 pictures)

Chosen on Eytan's instruction: the nicest frames, no near-duplicates, as much jewellery as possible, and
Kuntal (the lady in the blue dress) in six of them. Source frame of each file:

| File | Source | File | Source | File | Source |
|---|---|---|---|---|---|
| 02 | DSC09527 | 10 | DSC09530 | 20 | DSC09621 |
| 03 | DSC09640 | 11 | DSC09383 | 21 | DSC09438 |
| 04 | DSC09595 | 13 | DSC09456 | 22 | DSC09636 |
| 05 | DSC09551 | 14 | DSC09367 | 23 | DSC09629 |
| 06 | DSC09557 | 15 | DSC09647 | 24 | DSC09343 |
| 07 | DSC09475 | 16 | DSC09541 | 25 | DSC09415 |
| 08 | DSC09411 | 18 | DSC09420 | 27 | DSC09432 |
| 09 | DSC09622 | 19 | DSC09350 | | |

Cropped: 27 (the lit windows only; it closes the grid as the one wide tile).

Taken out the same evening at Eytan's request, so do not put these frames back: 26 = DSC09585 (two guests
holding up a ring), and two with the photographer's streaked-light effect that he found blurry: 01 = DSC09615
(necklace beside the Éternelle card) and 12 = DSC09614 (rings on stands). 17 = DSC09380 (a ring on a stand,
most of the frame out of focus) came out with them, but Eytan put that frame in his own selection later the
same night, so it is back as file 55. The numbers are not reused.

## The phone pictures added on 9 Dec 2026 (24 pictures, 47 in the gallery)

Eytan selected these in Finder and asked for all of them to be added (every `IMG_` file in the folder except
`IMG_2556`). Source of each file:

| File | Source | File | Source | File | Source |
|---|---|---|---|---|---|
| 28 | IMG_2553 | 36 | IMG_2585 | 44 | IMG_2612 |
| 29 | IMG_2554 | 37 | IMG_2586 | 45 | IMG_2613 |
| 30 | IMG_2557 | 38 | IMG_2597 | 46 | IMG_2616 |
| 31 | IMG_2558 | 39 | IMG_2598 | 47 | IMG_2618 |
| 32 | IMG_2562 | 40 | IMG_2599 | 48 | IMG_2619 |
| 33 | IMG_2568 | 41 | IMG_2600 | 49 | IMG_2622 |
| 34 | IMG_2576 | 42 | IMG_2605 | 50 | IMG_2624 |
| 35 | IMG_2583 | 43 | IMG_2609 | 51 | IMG_2625 |

The full pictures are not cropped. Upright tiles (`tall:1`): 28, 29, 30, 31, 33, 34. Picture 32 is upright
too but its tile is a landscape crop of the sculpture on the floor, which helps the tile count close. The
phone pictures are spread among the photographer's so that
frames of the same subject sit far apart: 33/34 (Kuntal beside the launch banner), 44/45 (the same moment at
the trays), 47 to 50 (the Éternelle table).

Things a reader can see in the full-size copies, as of 9 Dec 2026 not yet raised with Kuntal: euro price tags
(49, 50, 42, and the special-offer card in 41), stock tags with item codes and weights (35), and the mobile
number printed on the launch banner (33, 34).

## Eytan's folder of 9 Dec 2026 (23 more pictures) and the closing picture (71 in the gallery)

Eytan copied 31 files into a folder named `eytan` beside the originals and asked for all of them to be on
the page. Seven were already there (DSC09343, 09367, 09432, 09438, 09456, 09475, 09647). The Thank You card
in that folder is not in the grid: the card is the page itself, at the top (the copy in the folder shows a
different web address and contact number from the page; the page was left as it is). The other 23:

| File | Source | File | Source | File | Source |
|---|---|---|---|---|---|
| 52 | DSC09305 | 60 | DSC09463 | 68 | DSC09547 |
| 53 | DSC09312 | 61 | DSC09480 | 69 | DSC09555 |
| 54 | DSC09318 | 62 | DSC09486 | 70 | DSC09566 |
| 55 | DSC09380 | 63 | DSC09492 | 71 | DSC09570 |
| 56 | DSC09403 | 64 | DSC09499 | 72 | DSC09606 |
| 57 | DSC09410 | 65 | DSC09506 | 73 | 56A43CC8-… (phone picture) |
| 58 | DSC09424 | 66 | DSC09508 | 74 | 7B817DFC-… (phone picture) |
| 59 | DSC09449 | 67 | DSC09521 | | |

Upright tiles: 65, 66, 67, 73, 74. None of the full pictures is cropped.

75 is the closing picture, sent by Eytan the same night: Kuntal beside the Thank You banner (941×1672, kept
with the originals as `thank-you-banner-kuntal.png`). The web address printed on that banner reads
`www.asht.eu`, as on the client's card artwork.

## Rules for all three sets

A child is in two pictures, 64 (DSC09499) and 65 (DSC09506), and a guest who may be under 18 is in two, 56
(DSC09403) and 68 (DSC09547). All four had been left out of the first selection on purpose and are on the
page because they were in Eytan's folder. If a parent or a guest objects, these are the first to take down.
Still left out: DSC09505 and DSC09567 (a child), DSC09407 (the same young guest).

Guests are recognisable in these pictures. The page is `noindex`, but anyone with the link can see them:
if a guest asks to be taken out, delete the entry from the array (and its two files) and keep the tile
count closing as described above. Kuntal had not reviewed any of the three sets when they went live.
