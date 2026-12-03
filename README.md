# Yuxiang Wang's homepage

Live at <https://jensenyx.github.io/JensenWang/>.

Built with Jekyll and the [al-folio](https://github.com/alshedivat/al-folio) theme (MIT),
starting from [horizonjohn.github.io](https://github.com/horizonjohn/horizonjohn.github.io).
Every push to `main` is built by GitHub Actions and published to the `gh-pages` branch.

Where things live:

- bio and research interests: `_pages/about.md`
- news: one file per item in `_news/`
- publications: `_bibliography/papers.bib` (`selected={true}` puts a paper on the home page)
- education, experience, service, honors: `_pages/experience.md`

Local preview (Homebrew `ruby@3.3`):

```sh
export PATH="/opt/homebrew/opt/ruby@3.3/bin:$PATH"
bundle install
bundle exec jekyll serve
# open http://127.0.0.1:4000/JensenWang/
```
