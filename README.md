# Livre nouveau et subtil touchant l'art et science de brouderie (1527)

The [draft TXT gallery](https://hideftextiles.github.io/sjonabok-data-quinty1527/) contains 104 candidate grids from 42 pages. The coverage pass inspected all 59 scans and ran the current reader on 42 design and alphabet pages. Grid dimensions, segmentation and overlap with other Quentel editions still need review.

We fetched temporary page images via the [Internet Archive page-download route](https://archive.org/details/quinty1527livrebnfbtv1b105260462) from the [BnF copy](https://gallica.bnf.fr/ark:/12148/btv1b105260462). Most requests used `scale=4`; the initial samples n8, n16 and n24 used the native page download. The [coverage report](metadata/coverage.json) records the dimensions actually received, the source URL and the reader output for each page. Source scans and photograph overlays were discarded after processing.

We used the [current Sjónabók readers](https://github.com/HiDefTextiles/Sjonabok/tree/b4368ee4e7b0c33dd8102c4bd26c2a6f9b82f720/books/read.py). The woodcut reader attempts to recover counted cells. The line-drawing reader samples outlines onto a chosen grid of 120 cells across (`fill=false`, `cover=0.25`), including fallback on mixed or unreadable pages. Its output is an outline approximation. The [chart ledger](books/charts.csv) labels each method.

## Licence

The grids, previews and metadata in this repository are released under the
[Creative Commons Attribution 4.0 International licence (CC BY 4.0)](LICENSE).
Credit: *Helga Ingimundardóttir, Háskóli Íslands (HiDef Textiles)*, and name the
source shown above.

The source manuscript or book is in the public domain. Photographs and scans of it
are not covered by this licence: they keep the terms of the institution that holds
them, as stated above.
