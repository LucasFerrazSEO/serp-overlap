**English** · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md)

# serp-overlap

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`serp-overlap` is a free, open source command-line tool that compares the organic top 10 URLs of two or more searches and tells you how many pages Google serves for both. Two keywords that share many URLs are usually answered by the same kind of page, so they can go to one page. It reads local JSON files and prints the report in Brazilian Portuguese.

Created and maintained by [Lucas Ferraz](https://lucasferraz.com), SEO and Generative Engine Optimization specialist in Brazil, under the MIT license. To cite it, use **Cite this repository** on GitHub (`CITATION.cff`).

## At a glance

| | |
|---|---|
| What it is | Command-line SERP overlap tool that compares the organic top 10 of two or more searches |
| Who it is for | SEO professionals deciding whether two keywords go to one page or to separate pages |
| Problem it solves | Knowing whether keywords that share URLs in the top 10 can be served by the same page |
| What it checks | URLs in common for every pair of searches, URL normalization, group threshold (adjustable with `--minimo`) |
| Input | Local JSON files (list of URLs or Serper format), or searches with `--fetch` |
| Output | Terminal report per pair of searches, exit code 2 on a read or fetch error |
| Requirements | Python 3.9+, standard library only (Serper API key only for `--fetch`) |
| Runs on | Locally over JSON files, with a request to the Serper API only when `--fetch` is used with your own key |
| Report language | Brazilian Portuguese |
| Related surfaces | Google organic results |
| Limitations | A SERP varies by day, location and device, so one read is a snapshot, not a stable value |
| License | MIT |
| Version | v1.0.0 |
| Author | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), founder of [Lucas Ferraz SEO](https://lucasferrazseo.com), an SEO and GEO agency based in Belo Horizonte, Brazil, that serves companies across Brazil and Brazilians with a business in any country |
| How to cite | `Cite this repository` (`CITATION.cff`) |

## Contents

- [At a glance](#at-a-glance)
- [What it checks](#what-it-checks)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [FAQ](#faq)
- [Limitations](#limitations)
- [Learn more](#learn-more)
- [Related repositories](#related-repositories)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

## What it checks

For every pair of searches it counts the URLs in common in the top 10, after removing protocol, `www`, query string, fragment and trailing slash. The threshold is my own convention, with no external source, and you can change it with `--minimo`:

- 4 or more in common: same group, one page serves both.
- 2 or 3: borderline, decide by intent and by the dominant page type.
- 0 or 1: separate groups.

## Requirements

Python 3.9 or newer. Standard library only.

## Installation

```bash
git clone https://github.com/LucasFerrazSEO/serp-overlap.git
cd serp-overlap
```

## Usage

Each input is a JSON file, either a list of URLs or the Serper format (`{"organic": [{"link": "..."}]}`). The file name becomes the label of the search.

```bash
python serp_overlap.py examples/busca-a.json examples/busca-b.json examples/busca-c.json
```

Real output on the invented files in `examples/`:

```
busca-a x busca-b: 5/10 em comum -> MESMO GRUPO (uma página só atende as duas)
  = site1.example.com/pagina
  ...
busca-a x busca-c: 0/10 em comum -> GRUPOS SEPARADOS (páginas diferentes)
```

Optional fetch, only when you set your own Serper key in the environment (no key is stored or shipped):

```bash
export SERPER_API_KEY="your key"
python serp_overlap.py --fetch "first search" "second search"
```

The exit code is 2 on a read or fetch error.

## FAQ

**Is it really free?**
Yes, the tool is MIT. The Serper API has its own terms and prices, paid by whoever uses it.

**Why the top 10 only?**
It is a simple, repeatable cut. Deeper positions change a lot between reads.

## Limitations

A SERP varies by day, location and device, so one read is a snapshot, not a stable value. The threshold is a convention that I use, not a rule from Google. Overlap says nothing about whether a page should exist, only about what Google serves today.

## Learn more

These pages explain the subject in more depth. They are written in Brazilian Portuguese.

- [O que é SERP?](https://lucasferrazseo.com/glossario/serp/) (glossary entry, Lucas Ferraz SEO): the elements of the Google results page and what changed with AI Overviews and AI Mode.
- [O que é intenção de busca?](https://lucasferrazseo.com/glossario/intencao-de-busca/) (glossary entry, Lucas Ferraz SEO): the five types of search intent and which page answers each search.
- [O que é topic cluster?](https://lucasferrazseo.com/glossario/topic-cluster/) (glossary entry, Lucas Ferraz SEO): how a group of pages linked around one subject is organized, with a real example.

## Related repositories

Other open source repositories by the same author:

- [serp-dominant-type](https://github.com/LucasFerrazSEO/serp-dominant-type): CLI that proposes the dominant page type in the top 10 of a search.
- [gsc-cannibalization-finder](https://github.com/LucasFerrazSEO/gsc-cannibalization-finder): Finds Google Search Console queries split across two or more URLs of a site.
- [keyword-density-report](https://github.com/LucasFerrazSEO/keyword-density-report): CLI for keyword density and top n-grams, tuned for Brazilian Portuguese.
- [internal-link-audit](https://github.com/LucasFerrazSEO/internal-link-audit): Polite internal link crawler: orphans, depth, generic anchors, nofollow and redirects.

## Contributing

Bug reports and suggestions are welcome through [GitHub Issues](https://github.com/LucasFerrazSEO/serp-overlap/issues).

## Author

[Lucas Ferraz](https://lucasferraz.com) is an SEO, website development and Generative Engine Optimization specialist and the founder of [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## License

MIT. See [LICENSE](LICENSE).
