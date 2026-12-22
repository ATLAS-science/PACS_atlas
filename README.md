# PACS Authors Atlas

**Open the atlas: https://atlas-science.github.io/PACS_atlas/**

A map of the people of **PACS, the International Workshop on Power-Aware Computer Systems**: a workshop on saving energy in computers, from the chip to the operating system.

- Every circle is a person who took part in PACS.
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at PACS.
Type a name or a word of a title in the search box.

## A workshop with several hosts

PACS has its own organizers. It met with ASPLOS in 2000, with HPCA in 2002, and with MICRO in 2003 and 2004.

| Host | Conference | Years in this atlas |
|---|---|---|
| ASPLOS | The ACM International Conference on Architectural Support for Programming Languages and Operating Systems | 2000 |
| HPCA | The IEEE International Symposium on High-Performance Computer Architecture | 2002 |
| MICRO | The IEEE/ACM International Symposium on Microarchitecture | 2003, 2004 |

## Where the data come from

- The papers come from dblp (https://dblp.org/db/conf/pacs/). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- Every known edition is here.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
