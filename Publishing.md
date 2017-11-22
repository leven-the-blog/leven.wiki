So you have a bunch of posts - but Leven's job is to turn them into a website.

## 1. Build the Website

```sh
leven build
```

This builds your website into the `out` directory. You can test it by [running a static server](https://gist.github.com/willurd/5720255) in there, but that's entirely optional.

## 2. Deploy to Something

These are a few of the options for deploying your server onto the Internet.

### 2.1. Deploy to [Netlify](https://netlify.com)

This is the simplest place to upload your site. Just drag-and-drop the `out` folder onto the Netlify app wherever it asks you to (on the homepage for the first deploy, and in the deploy tab for subsequent deploys), and you're done!

### 2.2. Deploy via Git

This process can be used for [Netlify](https://netlify.com), for [GitHub Pages](https://pages.github.com) and probably for many other services, too, but it's more involved.

First you'll need to initialize a git repo in your blog directory (**not** in the `out` directory).

```sh
git init
git remote add origin { your-git-repo }
```

Then, whenever you want to publish the blog, push the `out` subtree.

```sh
leven build
git add out
git commit -m 'Blog updated.'
git subtree push --prefix out origin { your-branch }
```

In the case of GitHub Pages, your branch will be either `master` or `gh-pages`.

And with that, your blog should be online!