# Letter | TryHackMe Write-up

## Introduction

Letter is an open-source intelligence (OSINT) room built around a damaged French envelope, a note from Audette to Édouard, and a newspaper clipping. The envelope holds the destination postal code. The note and clipping point to a maritime rescue and the identity of Édouard’s great-grandfather. [TryHackMe room](https://tryhackme.com/room/letter)

The room supplies [the envelope](letter.png), [Audette’s note](Note.txt), and [the newspaper clipping](Newspaper_clipping.png). The research screenshots and [saved archive links](links%20to%20archive%20pages.) document how I followed those clues.

## 1. Pull the clues from Audette’s note

Audette says she found the clipping in her grandparents’ attic. Three lines tell us what to look for in the paper. [Original French note](Note.txt)

| Clue from the note | What it tells us |
| --- | --- |
| `Ton arrière-grand-père n'avait même pas l'âge de passer le permis` | Édouard’s great-grandfather was still too young to get a driver’s license when the event happened. |
| `Le benjamin de l’équipe` | He was the youngest member of the crew. This gives us a way to pick him out once we find the roster. |
| `te voir sur l'eau à ton tour` | Audette connects Édouard’s time on the water with his great-grandfather’s story. That makes the maritime headline in the clipping worth checking. |

![Working English translation of Audette’s French note to Édouard](translation%20of%20the%20note%20from%20french%20using%20AI.png)

## 2. Decode the La Poste routing barcode

The damaged address still shows `SNSM`, the initials of France’s sea rescue organization, the *Société nationale de sauvetage en mer*. The envelope is marked *Lettre Verte* and carries the La Poste logo. The orange bars and dots near the lower-right edge are the marks used for sorting. [French postal barcode reference](https://fr.wikipedia.org/wiki/Code-barres_postal_fran%C3%A7ais#Code_routage)

![Original Lettre Verte envelope with the handwritten address and orange sorting marks](letter.png)

A Google visual search suggested that the orange marks were a French postal routing barcode. The dCode and Wikipedia guides give the digit patterns and the reading direction. [dCode French Postal Barcode](https://www.dcode.fr/french-postal-barcode) · [French postal barcode reference](https://fr.wikipedia.org/wiki/Code-barres_postal_fran%C3%A7ais#Code_routage)

<details>
<summary>Barcode identification and reference screenshots</summary>

![Google visual-search result identifying the orange marks as a La Poste sorting barcode](research%20on%20google%20on%20bracodes..png)

![French postal barcode reference explaining the start bar and the right-to-left reading direction](how%20to%20decode.png)

![dCode’s French postal barcode digit table and worked examples](decode%20french%20barcode.png)

</details>

### Read the groups from right to left

![Enlarged crop of the five orange groups on the bottom edge of the envelope](envelope-barcode.png)

1. Zoom in and use the wider gaps to separate the five digit groups. Write `|` for a bar and `.` for a position without a bar, shown as a small orange dot here.
2. Start at the **rightmost group**. Copy the marks **left to right within each group** to match the way dCode prints its lookup table. In that printed orientation, the rightmost position of each six-position pattern is the start bar. The other five positions carry three bars and two dots. [dCode digit table](https://www.dcode.fr/french-postal-barcode)
3. Look up each group and record its digit as you work toward the left edge.

| Order to read | Group as it appears on the envelope | Digit |
| --- | --- | --- |
| 1 · Rightmost | `.\|\|.\|\|` | `2` |
| 2 | `\|\|\|..\|` | `9` |
| 3 | `\|\|..\|\|` | `7` |
| 4 | `\|.\|\|.\|` | `6` |
| 5 · Leftmost | `..\|\|\|\|` | `0` |

The leftmost cluster appears to show two dots followed by **five** orange strokes. The first six positions match `..||||` for `0`. Including the extra stroke would make the group seven positions long. Here is the normalized transcription in the order the groups appear on the envelope.

```text
..||||  |.||.|  ||..||  |||..|  .||.||
```

The digits in reading order are **`29760`**. As a cross-check, France’s commune API returns **Penmarch** for that postal code. The name also appears in the newspaper article about the rescue. [French government postcode lookup](https://geo.api.gouv.fr/communes?codePostal=29760&fields=nom,code,codesPostaux) · [Gallica front page](https://gallica.bnf.fr/ark:/12148/bpt6k4965688/f1.item)

## 3. Identify the newspaper issue

The clipping’s masthead reads *L’Ouest-Éclair*. Search the newspaper name with either “Amundsen a-t-il atteint le pôle Nord ?” or “Les événements du Maroc.” Check the other headline and the column order against the archive scan to verify the match. [Gallica front page](https://gallica.bnf.fr/ark:/12148/bpt6k4965688/f1.item)

![Original damaged L’Ouest-Éclair clipping with its masthead and adjacent headlines](Newspaper_clipping.png)

The Bibliothèque nationale de France’s Gallica archive has the matching issue. The front page has the same sequence of headlines, and both the printed date and the archive’s issue picker show **Sunday, 24 May 1925**. [L’Ouest-Éclair, 24 May 1925, page 1](https://gallica.bnf.fr/ark:/12148/bpt6k4965688/f1.item)

![Gallica’s readable front-page scan with the matching headlines and printed date](found%20the%20archive%20of%20the%20original%20which%20is%20readable..png)

<details>
<summary>Gallica’s issue date selector</summary>

![Gallica date selector with 24 May 1925 highlighted](date%20for%20the%20newspaper.png)

</details>

The column headed “Une catastrophe sur les côtes du Finistère” reports that two fishing boats were in distress and two lifeboats sank off Penmarch. The dispatch is datelined **Quimper, 23 May**. Use **23 May 1925** when looking up the disaster and **24 May 1925** when looking up the newspaper issue. [Gallica front page](https://gallica.bnf.fr/ark:/12148/bpt6k4965688/f1.item)

## 4. Identify the youngest crew member

The history of the 23 May disaster names the *Arche d’Alliance* and *Gérard Samuel* as the two fishing boats that rescued survivors. The boat name and the disaster date give us terms to look up the awards, such as `"Arche d'Alliance" Penmarch 1925 médailles`. [Penmarch rescue history](https://fr.wikipedia.org/wiki/Penmarch#Les_principaux_sauvetages_effectu%C3%A9s)

The supplied roster screenshot shows the crew of the *Arche d’Alliance*. The corresponding French entry reads “Yves-Marie Gourlaouen, 15 ans, mousse.” In a crew list, *mousse* means cabin boy, which explains the role rendered as “foam” in the screenshot. [French roster excerpt reproduced by RedWarrior](https://github.com/Red-Warrior-hkg/Tryhackme-Writeups/blob/main/letter/Letter_CTF_Report.pdf#page=4)

![Translated medal-recipient roster naming Yves-Marie Gourlaouen, known as Yvon, and giving his age as 15](name%20and%20age.png)

Under the second-class silver medal, the roster lists **Yves-Marie Gourlaouen**, known as **Yvon**, aged **15**. The other listed members of that crew are 20 or older. His age and role fit Audette’s description of the youngest member of the crew.

## Room answers

| Finding | Answer |
| --- | --- |
| Postal code of the delivery address | `29760` |
| Édouard’s great-grandfather | Yves-Marie Gourlaouen, aged 15 |
| Flag | `THM{…}` |

The flag format comes from RedWarrior’s report. [Letter walkthrough](https://github.com/Red-Warrior-hkg/Tryhackme-Writeups/blob/main/letter/Letter_CTF_Report.pdf)

## Lessons learned

- **Record the direction at both levels.** For this barcode, read the groups from right to left and compare each group with the reference in its printed orientation. Count the six positions before assigning a digit.
- **Match multiple features before citing an archive scan.** The masthead, neighboring headlines, and their layout identify the issue. The article’s dateline gives the separate date needed to research the rescue.
- **Check machine translations against the context.** The translation helped surface the age clue, while the nautical meaning of *mousse* explained the youngest crew member’s role.

## Conclusion

The postal marks recovered **29760**, placing the envelope’s destination in Penmarch. The newspaper gave the date and setting of the rescue, and the crew roster identified **Yves-Marie Gourlaouen**, aged **15**, as the youngest sailor described in Audette’s note.
