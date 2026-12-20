<h1 align="center">⚽ World Stadiums</h1>

<p align="center">
  A website that takes you on a journey around the world to explore famous stadiums and learn interesting facts about them.
</p>

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white">
  <img alt="No JavaScript" src="https://img.shields.io/badge/JavaScript-none-lightgrey">
  <img alt="License" src="https://img.shields.io/github/license/Mohamed-salah09/world-stadiums">
</p>

![Stadiums page](screenshots/stadiums.jpg)

## ✨ Features

- **6 stadiums** with their own page: location, club, opening year, capacity, history and photos
- **The story of each stadium's famous song**, with an audio player or Spotify embed
- **Quick-facts cards** at the top of every stadium page
- **Football quiz** with a "show the answers" box
- **Dark, Spotify-style design** where each club page uses its own crest colors
- **Responsive design** that works on desktop and mobile
- Built with **pure HTML and CSS**, with no frameworks and no JavaScript

## 🏟️ Stadiums

| Stadium | City | Club |
|---|---|---|
| [Anfield](anfield.html) | Liverpool, England | Liverpool FC |
| [Camp Nou](camp-nou.html) | Barcelona, Spain | FC Barcelona |
| [Old Trafford](old-trafford.html) | Manchester, England | Manchester United |
| [Santiago Bernabéu](santiago-bernabeu.html) | Madrid, Spain | Real Madrid |
| [Cairo International Stadium](cairo-international-stadium.html) | Cairo, Egypt | Egypt national team |
| [Tottenham Hotspur Stadium](tottenham-hotspur-stadium.html) | London, England | Tottenham Hotspur |

![A stadium page](screenshots/stadium-page.jpg)

## 🚀 Run it locally

No install or build step is needed.

```bash
git clone https://github.com/Mohamed-salah09/world-stadiums.git
cd world-stadiums
```

Then open `index.html` in your browser.

## 📁 Project structure

```
world-stadiums/
├── index.html                       # Home page
├── stadiums.html                    # All stadiums (card grid)
├── quiz.html                        # Quiz page
├── anfield.html                     # One page per stadium
├── camp-nou.html
├── old-trafford.html
├── santiago-bernabeu.html
├── cairo-international-stadium.html
├── tottenham-hotspur-stadium.html
├── style.css                        # Shared styles (colors are in :root)
├── pics/                            # Stadium photos
├── audio/                           # Anfield anthem
└── screenshots/                     # Images used in this README
```

## ➕ Add a new stadium

1. Copy any stadium page, for example `anfield.html`, and edit the text, facts and image.
2. Put the photo in `pics/`.
3. Add a new `<article class="card theme-yourclub">` block in `stadiums.html`.
4. Add a `theme-yourclub` block in `style.css` (see below) and put the same class on the new page's `<body>`.

## 🎨 Themes and colors

The site uses a dark, Spotify-inspired design. The default accent is green, and each
club page wears its own colors through a theme class on `<body>` (and on its card in
`stadiums.html`):

| Page | Theme class | Colors |
|---|---|---|
| Anfield | `theme-liverpool` | Red |
| Camp Nou | `theme-barcelona` | Garnet and blue |
| Old Trafford | `theme-man-utd` | Red and gold |
| Santiago Bernabéu | `theme-real-madrid` | Gold and white |
| Cairo International Stadium | `theme-al-ahly` | Al Ahly red |
| Tottenham Hotspur Stadium | `theme-spurs` | Navy and white |

A theme only sets a few variables in `style.css`:

```css
.theme-liverpool {
    --accent: #ff3347;              /* buttons, links, highlights */
    --accent-2: #ffffff;            /* second color of the gradients */
    --glow: rgba(200, 16, 46, 0.55); /* tint behind the banner */
}
```

The base colors (`--bg`, `--surface`, `--text`, ...) are in `:root` at the top of the file.

## 👤 Author

**Mohamed Salah** - [@Mohamed-salah09](https://github.com/Mohamed-salah09)

## 📄 License

Released under the [MIT License](LICENSE).
