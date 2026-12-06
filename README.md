## hpaucar.github.io

Personal website of Herminio Paucar, associate professor at UNMSM (FISI). Built with Jekyll on GitHub Pages, using the free "print studio" template by [8B](https://8b.com/templates/dotdrum/) (MIT, see `LICENSE-TEMPLATE` and `CREDITS.md`).

### Edit the content
- `_config.yml`: name, email, social links, navigation.
- `_data/courses.yml`: the 8 course cards (keep exactly 8: the animation moves 4 lanes of 2).
- `_data/milestones.yml`: the dated path (education and positions).
- `_data/publications.yml`: selected publications.
- `_data/faq.yml`: questions for students, useful links and cheat sheets.
- `_includes/sections/*.html`: text of each section. Keep every `id`, `class` and `data-8b-*` attribute: the scroll animations depend on them.

### Run locally
`bundle exec jekyll serve` (or push to `main`, GitHub Pages builds it).
