# boris-volkov.github.io

The landing page, and the design the other pages share. Plain HTML and
CSS: no frameworks, no build step, nothing to install.

| file | what it is |
|---|---|
| `index.html` | the page, **and the list of every project** |
| `style.css` | the landing page's own layout |
| `design/base.css` | shared colours, type and controls, for this page and any other |
| `design/index.html` | the design document, live at `/design/` |

---

## Adding or changing a project

**Everything lives in `index.html`.** Find the right
`<section data-dir="…">` and add, in alphabetical order:

```html
<li class="project" data-name="thing">
	<h3 class="name"><a href="/thing/">Thing</a></h3>
	<details><summary>One short line about it</summary>
		<p>What it does, in a sentence or two.</p></details>
	<a class="source" href="https://github.com/boris-volkov/thing" aria-label="Source of Thing">Source</a>
	<a class="run btn" href="/thing/" aria-label="Open Thing">Open</a>
</li>
```

- **Nothing to run in a browser?** Leave out the `run` link and point the
  name at the source. When "open" is the wrong verb, change the word: Go
  Station says "Download".
- **One of the most important ones?** Use `class="project starred"` and it
  gets a gold star. Put it at the top of its category, above the rest.
- **Needs something special?** Put it after the name, inside the `<h3>`:
  `<span class="needs">Desktop only</span>`. It shows in small red text. In
  use so far: Desktop only, Windows only, Needs a drawing tablet, Needs a
  MIDI keyboard.
- **A new category** is a copy of a whole `<section class="category">`, put
  in whichever `<div class="column">` is shorter. `data-dir` is the name of
  its folder in `Documents\GitHub`. Give it an underline colour next to the
  others in `style.css`. There is no Essays section until there
  is an essay.

## Things that will bite you

**Every project needs a source link.** The whole point of the site is
that anything you can run, you can also read.

**Internal links stay root-relative** — `/mandelbrot_set/`, not
`https://boris-volkov.github.io/mandelbrot_set/`. That is what lets the
whole site move to borisvolkov.com without editing every link. Only
github.com and matharcade.io are absolute.

**`design/base.css` is shared.** Once other programs link to it, a change
there changes them too. Anything particular to this page goes in
`style.css`.

## Bringing the other pages over

The rules are at `/design/`. Where each page stood in December 2026:

| page | what it needs |
|---|---|
| Still Life | sentence-case panel titles, name linked to `/`. The design is mostly taken from here |
| Mathematics Concept Atlas | name linked to `/`, slightly less yellow paper. Keeps its typeface and cards |
| Box Plots, Piano Lab, Little Man Computer, Perfect Pencil | already warm: swap in the shared colours and fonts, add or adjust the top bar |
| Juggler | right colours; the retro window becomes an ordinary panel |
| Pass-Alive Shapes, Fluids | sound layout, but cold greys or black and white, and their own fonts |
| Fifteen Puzzle, Sixteen Puzzle, Game of Life, 2D Engine | old blue-grey theme: new surroundings and controls, same picture |
| Mandelbrot Set | the picture stays; controls move onto paper |
| Sets Playground, The Princess Test, Piano Visualizer | dark or terminal-styled throughout: the most work |
| Math Arcade | nothing; it keeps its own look |

## Trying it before you push

```bash
python -m http.server 8000
```

Then open <http://localhost:8000/>. That is the whole toolchain.

After pushing, GitHub Pages takes roughly **40 seconds** to rebuild, and
then may serve a cached copy — hard-refresh, or add `?x=1`, before
concluding something is broken.

## Giving a new program its own repo

Each project is its own repository with its own Pages site, which is why
the links are short. To add another:

```bash
gh repo create thing --public --source=. --remote=origin --push
gh api repos/boris-volkov/thing/pages --method POST \
   -f 'source[branch]=master' -f 'source[path]=/'
```

Three things the repo needs:

- **`index.html`**, not `main.html` — so the URL is `/thing/` with
  nothing after it. Without an index, Pages serves the README instead.
- **`.nojekyll`** — otherwise any folder starting with `_` returns 404.
  This is a real bug that bit the old `games` repo for years.
- **`README.md`** — it is where `[source]` lands, so it is the first
  thing anyone reads about the program.

Then link `/design/base.css` from its page, and add the `<li>` here.

---

## Checking it still hangs together

```bash
python check.py            # structure only — instant, offline
python check.py --links    # also fetch every URL
```

`check.py` **generates nothing.** `index.html` stays hand-written and stays
the source of truth; the script only reports where it and the world have
drifted apart. Deleting it would cost the site nothing.

It catches the three things that go quietly wrong:

- a project on the site whose repo isn't cloned into the matching
  category folder, or is filed under a different one
- a repo sitting in `browser/`, `native/` or `python/` that never made it
  onto the site
- with `--links`, a `[run]` or `[source]` that has started 404ing —
  the one failure nothing else will ever tell you about

Repo names and site names deliberately differ (`3d_wireframes` lives in
the repo `spinning-cube`), so the script reads the repo out of
`data-code` rather than guessing from the name.

**If you want it enforced rather than remembered**, wire the fast check
into a pre-commit hook:

```bash
printf '#!/bin/sh\nexec python check.py\n' > .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```

Then a commit that leaves the site and the folders disagreeing will fail.
Keep `--links` out of the hook — it needs the network and takes half a
minute, which is not something to put in front of every commit.
