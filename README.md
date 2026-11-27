# Philippines: Supreme Court decisions in git

Decisions and signed resolutions of the Supreme Court of the Philippines as the Supreme Court E-Library
([elibrary.judiciary.gov.ph](https://elibrary.judiciary.gov.ph/thebookshelf/1)) publishes them: one Markdown file per
decision, one commit per decision dated noon (Asia/Manila) on the day it was promulgated, authored by the Court.

| Folder | What it holds |
| --- | --- |
| `supreme-court/<year>/<month>/` | Decisions and signed resolutions, named by case number (`G.R. No. 221554` is `gr-221554.md`) |
| `data/` | `sources.csv` (every decision here, with its source URL), `excluded.csv` (protected cases left out, by number, date and reason only) |

Each file starts with the case number and parties, the division, the date, the Philippine Reports citation where
the E-Library prints one, and the source page; the text follows as printed, one paragraph per line, footnotes
included, quoted passages marked `> `.

**Protected cases are left out**: every decision in which the Court replaced a party's or victim's name with
initials (AAA, BBB, XXX and the like, under Amended Administrative Circular No. 83-2015), and every decision whose
heading or first pages concern a sexual offence, trafficking, child abuse (R.A. 7610), violence against women and
children (R.A. 9262), children in conflict with the law, marriage (nullity, annulment, legal separation, bigamy,
foreign divorce), adoption, custody, support or filiation, or health matters, and suits between relatives on both
sides. They are listed in `data/excluded.csv` by number, date and reason only.

The E-Library's decision shelf starts in 1996; earlier decisions (the Philippine Reports from 1901) are not here yet.

Companion to [lexifina/philippines-law](https://github.com/lexifina/philippines-law) (legislation). Private.
