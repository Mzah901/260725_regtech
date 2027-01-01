# UU 27/2026 old-to-new article map: wages (pilot)

**Date:** 2026-11-26
**Status:** _Draft, not yet reviewed by the owner._ Built with Claude Opus 5.5.

**Output:** `data/penyandingan/uu27-2026/pengupahan.csv` (41 rows, in Bahasa Indonesia), with column notes in `data/penyandingan/uu27-2026/README.md`.

## Question / hypothesis

UU 27/2026 tentang Pelindungan Ketenagakerjaan (promulgated and in force on 28 October 2026) repeals UU 13/2003 entirely, and repeals Pasal 80 huruf a and Pasal 81 of the UU 6/2023 Lampiran (Pasal 311 UU No. 27 Tahun 2026).
Readers need to know where each old provision went. Can AI, working only from public sources, build a correct old-to-new article map for one chapter, and say which changes are substantive?

Pilot chapter: wages (Pengupahan), BAB XIII Bagian Kedua, Pasal 134 to Pasal 154, plus the criminal and administrative sanctions that point to it.

## Method

1. Fixed the scope from the law itself. Pasal 311 sets what is repealed. Pasal 310 keeps implementing regulations of UU 13/2003 and UU 6/2023 in force "sepanjang tidak bertentangan". Pasal 313 sets the date.
2. Defined the "old" side as UU 13/2003 **as amended by** Pasal 81 UU No. 6 Tahun 2023 (angka 27 to 39 for wages, angka 66, 67 and 70 for sanctions), read with the conditional meanings in Putusan MK 168/PUU-XXI/2023. Mapping against the 2003 original would map text that no longer applied.
3. Extracted the UU 27/2026 text from the official PDF. Found the Pengupahan block (Pasal 134 to Pasal 154) and its Penjelasan. Searched the whole text for references back into Pasal 134 to Pasal 154. Only Pasal 287, 288 and 289 refer to it.
4. Read the MK 168/PUU-XXI/2023 amar from the official decision PDF. Amar items 9 to 18 cover wages.
5. Compared each old provision with its new counterpart ayat by ayat. Recorded each pair with a category I defined for this experiment: tetap, diubah, dipecah, baru, dihapus sebelum UU 27, tidak ada padanan.
6. The UU 27 PDF is a scan with an OCR text layer. Two numbers came out garbled ("5oo/o" in Pasal 144 ayat (3), "O,5" in Pasal 139 ayat (3)). I checked them, and every UU 27 phrase quoted in the map, against the page images (pages 58, 59, 61, 64, 65, 66, 67, 68): 50%, 0,5, and all quotes match. The printed page numbers match the physical PDF pages.
7. Checked UU 13/2003 Pasal 93 and Pasal 96 (rows 31 and 37) against page 16 of the archived official PDF. They match.

## Sources used

- UU 27/2026, official PDF from BPK: https://peraturan.bpk.go.id/Details/359755/uu-no-27-tahun-2026-pelindungan-ketenagakerjaan (176 pages, SHA-256 starting `d8ff6e4dac0e9c2d`; byte-identical to the copy archived by Pasal.id, https://pasal.id/peraturan/uu/uu-27-2026). The owner downloaded it by hand.
- UU 13/2003 Pasal 88 to Pasal 98: https://pasal.id/peraturan/uu/uu-no-13-tahun-2003 (official PDF https://peraturan.go.id/files/UU+13-2003.pdf).
- UU 6/2023 Pasal 81: https://pasal.id/peraturan/uu/uu-no-6-tahun-2023 (official PDF https://peraturan.go.id/files/uu-no-6-tahun-2023.pdf; marked verified against it by Pasal.id).
- Putusan MK 168/PUU-XXI/2023, amar (section 5): https://s.mkri.id/public/content/persidangan/putusan/putusan_mkri_11215_1730375514.pdf (687 pages).
- Putusan MK 100/PUU-X/2012 (old Pasal 96): Pasal.id record https://pasal.id/peraturan/putusan-mk/puu-mk-100-2012. The first run used only this summary. On 15 Dec 2026 the amar was read in the official decision PDF from s.mkri.id (67 pages).

No employer material was used. The task brief arrived with references to work files and earlier work notes; all of them were set aside, and every fact here was taken again from the public sources above.

## Tools and models

- Claude Code (desktop) with Claude Opus 5.5 and the Pasal.id MCP connector (resolve, read, relationships, MK search).
- `pdftotext` and `pdftoppm` (poppler) to extract text and render page images. No new code.

## Result

- 41 rows. 21 new Pasal (134 to 154) and 3 criminal provisions (287 to 289) are all accounted for.
- Rows by category: 12 tetap, 18 diubah, 1 dipecah, 8 baru, 1 dihapus sebelum UU 27, 1 tidak ada padanan.
- **Main finding:** UU 27 reflects all ten wage-related conditional meanings from MK 168/PUU-XXI/2023 (amar items 9 to 18) in its text or Penjelasan. Nine are close to the Court's wording. One (item 10) is adapted: the Court spoke of a regional wage council that includes local government, while Pasal 134 ayat (3) says the central government involves "Pemerintah Daerah dan dewan pengupahan". Examples: sectoral minimum wage (Pasal 137, 142), "indeks tertentu" (Penjelasan Pasal 139 ayat (2)), "atau Serikat Pekerja/Serikat Buruh" (Pasal 143), "termasuk kreditur preferen" (Pasal 151 ayat (3)), "berpartisipasi secara aktif" (Pasal 153).
- Other substantive changes:
  - minimum wage is now set by formula or by decent-living needs (kebutuhan hidup layak), taking the higher figure (Pasal 139);
  - the micro and small business wage floor is now 50% of the minimum wage (Pasal 144 ayat (3));
  - minimum-wage exemptions return through the governor (Pasal 140 ayat (6) to (8));
  - wage claims have no time limit (Pasal 152). This restates the result of MK 100/PUU-X/2012: the Court struck old Pasal 96 (2-year limit) on 19 Sep 2013, and UU 6/2023 later deleted it, so Pasal 152 is not a reversal of a rule then in force;
  - criminal fines move to KUHP categories, and Pasal 287 ayat (3) exempts agreed wages in micro and small businesses. For individuals the maximum fine goes down (old Rp400 million, now kategori IV, Rp200 million under Pasal 79 ayat (1) huruf d UU 1/2023) and the old minimums are gone; for corporations it goes up to kategori VI.
- No counterpart found for old Pasal 191A huruf b: the rule barring employers from reducing wages already set above the minimum wage. A text search of UU 27 found nothing. Pasal 300 covers lawsuits still pending, which can include wage disputes, but it does not restate this ban (nor do Pasal 301 to 306). A similar ban still exists in Pasal 83 ayat (1) PP 36/2021, kept by Pasal 310 "sepanjang tidak bertentangan" (Pasal.id text, not checked against the PDF; neither PP 51/2023 nor PP 49/2025 changes it). So the ban is gone from the statute but may live on in the PP. A person should confirm it.
- "Pengusaha" becomes "Pemberi Kerja" in several duties (Pasal 135, 144, 149). That widens who the duty applies to. This is worth a legal reading.

## Known limitations and error notes

- Only one chapter. The other 22 BAB are not mapped.
- The map is a judgment by one model, not yet checked by a person. The categories are mine, and "tetap" vs "diubah" is sometimes a close call.
- The UU 27 text comes from OCR. Quoted phrases in the map were checked against the page images (see Method, step 6). Everything else in the notes is paraphrase.
- The cross-reference search for Pasal 134 to 154 ran on OCR text, including common misreadings (l, I, t, O for digits). A reference garbled some other way could still have been missed.
- The "no counterpart" result for old Pasal 191A also rests on an OCR text search.
- MK 100/PUU-X/2012: amar read on 15 Dec 2026 (granted in full; Pasal 96 UU 13/2003 void). The reasoning in the decision was not studied.
- Pasal 79 UU 1/2023 (the fine categories) is not among the articles UU 1/2026 amends: its list goes from Pasal 77 (angka 9) to Pasal 82 (angka 10). Other amending laws were not searched.
- The second check of 15 Dec 2026 did not redo the MK 168 amar mapping (items 9 to 18). That mapping is still from the first run.
- No check yet on which implementing regulations of the old wage rules survive under Pasal 310 (for example the PP on wages). That is a separate experiment.

## Conflict-of-interest disclosure

The owner works in Indonesian regulatory compliance. This map was built only from public sources, with no employer data, templates or methods.

## What the owner reviewed

Nothing yet. On 15 Dec 2026 Claude re-checked the quotes and corrected rows 33 to 35, 37 and 41 against Pasal.id text and the MK 100 decision. That is a second pass by a model, not a review. On 1 Jan 2027 Claude closed three "not checked" notes (Pasal 79 UU 1/2023, Pasal 83 PP 36/2021, Pasal 301 to 306 UU 27/2026) against copies of the official texts.
