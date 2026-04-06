# Academic Pages — Erik Chang (ACL@NCU)

## What this is
This is a customized version of the [Academic Pages Jekyll template](https://academicpages.github.io/), pre-filled with your information and sample content.

## Files you need to edit next
| File | What to change |
|------|----------------|
| `_config.yml` | Update Google Scholar URL, ORCID, social profiles |
| `images/profile.png` | Replace with your own photo (keep filename) |
| `files/` | Add your CV PDF here |
| `_pages/about.md` | Expand your biography and news section |
| `_publications/` | Add more papers (one `.md` file per paper) |
| `_talks/` | Add conference presentations |
| `_teaching/` | Add course details |
| `_data/cv.json` | Fill in structured CV data for the auto-generated CV page |

## How to launch locally (requires Ruby + Jekyll)
```bash
# Install Ruby, then:
gem install bundler
bundle install
bundle exec jekyll serve
# Open http://localhost:4000
```

## How to deploy on GitHub Pages
1. Fork this repo (or push to a new repo named `audachang.github.io`)
2. GitHub Pages will build the Jekyll site automatically
3. No GitHub Actions setup needed — GitHub natively builds Jekyll

## Key design decisions made for you
- Navigation: About / Publications / Talks / Teaching / CV / Lab Wiki
- Two-column layout: sidebar with your photo, bio, and links on every page
- Publications, talks, and teaching are structured collections (one file per entry)
- Lab wiki linked in the top navigation
- Default light theme (6 additional themes available in `_config.yml`)
- MathJax, Mermaid, and Plotly enabled by default

## Available themes (change `site_theme` in _config.yml)
- `default` (current) — clean grey/white
- `air` — softer, airier palette
- `mint` — green accent
- `sunrise` — warm orange tones
- `dirt` — earthy brown
- `contrast` — high-contrast accessibility theme
