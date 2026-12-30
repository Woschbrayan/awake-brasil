# Awake Brasil Website

One-page website in Portuguese for Grupo Awake Brasil, a company that invests in real estate auctions. It has a video header, services, partner sections, a timeline and contact details.

![Home page](docs/home.jpg)

## Stack

HTML, CSS and JavaScript with jQuery, Glide.js and Magnific Popup, built on the Themekit theme. Photos are loaded from Unsplash.

## Run it

```bash
git clone https://github.com/Woschbrayan/awake-brasil.git
cd awake-brasil
python3 -m http.server 8000
```

Open http://localhost:8000.

## Structure

| Path | Contents |
|---|---|
| `index.html` | The page and its own styles |
| `skin.css` | Colors and typography |
| `media/` | Logos and the header video |
| `themekit/` | Theme styles and scripts in use |

## Tests

```bash
node --test
```

The test checks that every local link, picture, script and stylesheet file used by the pages exists. It needs Node.js 22 and no packages. CI runs it on every pull request.
