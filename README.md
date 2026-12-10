## The new LXQt Wiki

Based on [mkdocs-material](https://squidfunk.github.io/`mkdocs-material/), https://github.com/lxqt/lxqt/wiki/
and https://github.com/lxqt/pcmanfm-qt.wiki.

It does not display some documents meant mostly for the LXQt team.

Website: [lxqt-project.org/wiki/](https://lxqt-project.org/wiki/)

### Editing

See [lxqt-project.org/wiki/editing-wiki](https://lxqt-project.org/wiki/editing-wiki).

#### Making PRs

Every page shows a "edit" link where changes can be committed.
Merging triggers Github actions which will import the pcmanfm-qt wiki and rebuild the wiki pages.

**Note**: Only jobs less then 30 days old can be re-run, so the only way to import from the this wiki is making a PR and merge it.
This needs to be addressed somehow in the future.

## Files

* `update-pcmanfm-qt-wiki`: Script to import from GH wiki.
* `.github/workflows/deploy-material.yml`: GH action.
* `docs/mkdocs.yml`: Main config, exclude some pages, layout.
* `docs/lxqt.wiki`: Markdown files.
  * `index.md`: Home page of https://lxqt-project.org/wiki/.
  * `Home.md`: Home page of https://github.com/lxqt/lxqt/wiki/, not displayed int the new wiki.
  * `_assets`: Logos, css.
  
