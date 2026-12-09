# spectroscopy-xas-workshops
Materials related to XAS Workshops at NSLS-II


## Dependencies

The recommended way to build the site is with
[Pixi](https://pixi.sh/). From the repository root, run:

```sh
pixi run --locked docs
```

Pixi installs Python, Sphinx, the book theme, and the required extensions
into an isolated `.pixi/` environment. No existing Python or Conda
installation is needed. Open `docs/_build/html/index.html` to view the
result. The environment is locked for Linux, macOS (Intel and Apple
Silicon), and Windows; CI uses Linux.

Dependencies are defined in `pixi.toml`, with exact versions recorded in
`pixi.lock`. After intentionally changing dependencies, run `pixi install`
and commit both files. The older `devtools/conda-envs/docs_env.yaml` is no
longer used by CI.

This still relies on these three packages:
1. [sphinx-math-dollar](https://github.com/sympy/sphinx-math-dollar/)
2. [sphinx-subfigure](https://github.com/sphinx-extensions2/sphinx-subfigure)
3. [spinx-book-theme](https://github.com/executablebooks/sphinx-book-theme)

## GitHub Actions

The workflow builds pull requests targeting `main` without publishing.
Pushes to `main` build and publish to the existing `gh-pages` branch.
Manual runs build only unless the **publish** input is enabled; publishing
is restricted to `main`. The repository's Pages source should remain
the `gh-pages` branch.

To test the workflow locally with [act](https://nektosact.com/) and Docker:

```sh
act workflow_dispatch \
  -W .github/workflows/sphinx_docs_to_gh_pages.yaml \
  -P ubuntu-24.04=catthehacker/ubuntu:act-24.04 \
  --input publish=false \
  --container-daemon-socket -
```

Publishing is always disabled under `act`, even if `publish=true` is
supplied. The workflow uses a pinned Ubuntu release, Pixi version, and
action revisions so runner and tooling upgrades can be tested deliberately.

## Hints

If you prefer pip instead of Pixi, you can still build using a Python
virtual environment.

First cd to the docs/ folder and do

    python3 -m venv ./my-venv
        
Then install the dependencies locally by doing:

    ./my-venv/bin/pip install sphinx_math_dollar
    ./my-venv/bin/pip install sphinx_subfigure
    ./my-venv/bin/pip install sphinx_book_theme

After installing the dependencies into the virtual environment, try
something like this:

     make SPHINXBUILD=./my-venv/bin/sphinx-build html

