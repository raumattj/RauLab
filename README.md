# Rau Lab website

Built with [Quarto](https://quarto.org) and published with GitHub Pages.
Every push to `main` rebuilds and publishes the site automatically.

## Where things live

| To change...                | Edit                                   |
|-----------------------------|----------------------------------------|
| Home page text              | `index.qmd`                            |
| Add a news item             | new file in `news/posts/`              |
| People / alumni             | `people.qmd` (photos in `images/people/`) |
| Research projects           | files in `research/current/` and `research/previous/` |
| Publications                | `publications.qmd`                     |
| Videos                      | `videos.qmd`                           |
| Menu, footer, site title    | `_quarto.yml`                          |
| Colors and fonts            | `styles.scss`                          |

## Adding a news item

Copy any file in `news/posts/`, rename it (e.g. `2026-11-dfd.qmd`), and change
the title, date and text. It shows up on the News page and in "Latest news"
on the home page, newest first.

## Previewing locally

    quarto preview

This opens the site in your browser and refreshes as you save files.
