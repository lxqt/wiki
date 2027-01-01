## The new LXQt Wiki

Based on [mkdocs-material](https://squidfunk.github.io/`mkdocs-material/), https://github.com/lxqt/lxqt/wiki/
and https://github.com/lxqt/pcmanfm-qt.wiki.

It does not display some documents meant mostly for the LXQt team.

Website: [lxqt-project.org/wiki/](https://lxqt-project.org/wiki/)

### Editing

See [lxqt-project.org/wiki/editing-wiki](https://lxqt-project.org/wiki/editing-wiki).

#### Making PRs

Every Wiki page shows a "edit" link where changes can be committed.

#### Local Preview

Running `mkdocs serve` in `docs` folder will display the local checkout in http://127.0.0.1:8000/


## Files

* `update-pcmanfm-qt-wiki`: Script to import from GH wiki.
* `.github/workflows/deploy-material.yml`: GH action.
* `docs/mkdocs.yml`: Main config, layout.
* `docs/lxqt.wiki`: Markdown files.
  * `index.md`: Home page of https://lxqt-project.org/wiki/.
  * `_assets`: Logos, css.
  
