Themes are just Git repositories with a tree like this:

- assets/
  - Images, CSS, etc.
- templates/
  - index.html
  - archive.html
  - post.html
  - Other templates.
- Other files, such as README.md.

# Assets

The `assets` folder is copied as `out/assets` during the build step.

# Templates

Templates are written in [Tenjin](https://github.com/quadrupleslap/tenjin). Each template has a specific set of variables passed to it, as documented below.

## index.html

- **config**: Dynamic Object - the contents of `Leven.toml`.
- **posts**: [{ post: String, 

