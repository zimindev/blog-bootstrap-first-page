# Bootstrap 5: Your First Page in 5 Minutes 🅱️

![Bootstrap 5: Your First Page in 5 Minutes](cover.png)

> How to start with Bootstrap 5: two links from a CDN, the right page template, how the classes work and the mistakes beginners make. With a live demo.

📖 Read on the blog: [blog.zimin.dev/bootstrap-5-first-page-cdn-quick-start](https://blog.zimin.dev/bootstrap-5-first-page-cdn-quick-start/)

▶️ Live demo: [zimindev.github.io/blog-bootstrap-first-page](https://zimindev.github.io/blog-bootstrap-first-page/)

Hi, friends! Bootstrap is a box of ready parts for a site: a grid, buttons, cards, menus, forms and windows. You do not write CSS for them, you only put classes in HTML. In this article we make a first page with no installation at all. Change the code in the demo: the result appears at once.

```html
<div class="container py-4">
  <h1 class="display-5 fw-bold">Green Corner 🪴</h1>
  <p class="lead">Plants for people who forget to water them.</p>

  <button type="button" class="btn btn-success btn-lg">Choose a plant</button>
  <button type="button" class="btn btn-outline-secondary btn-lg">How to care</button>

  <div class="alert alert-warning mt-4" role="alert">
    Free delivery today for two cacti or more.
  </div>
</div>
```

## The page template

Two files are enough: one with styles, one with scripts. Here is a full page, save it as `index.html` and open it in the browser:

`index.html`:

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Green Corner</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/css/bootstrap.min.css"
        rel="stylesheet" integrity="sha384-yEPZ7jP9S0QKiUQ0m3jjsO4ProIW7wvR9gXkI7JOGa2XVsw53Yke2bsdkBbjmmiX" crossorigin="anonymous">
</head>
<body>
  <h1>Hello, plants!</h1>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/js/bootstrap.bundle.min.js"
          integrity="sha384-WyOxWvTyr1QaMPfiPJSv76iReVthorl5uWlFtZPyK0IEB0hGzo9y5Bp9mYanr8Bu" crossorigin="anonymous"></script>
</body>
</html>
```

- `<!doctype html>` is required. Without it the browser works in an old mode and the sizes are wrong.
- `viewport` is required too. Without it a phone shows a tiny desktop page, and the grid does not help.
- `integrity` is a fingerprint of the file. If somebody changes the file on the CDN, the browser will not run it. Change the version, and the fingerprint must be changed too.
- `bundle` means that Popper is already inside. Menus, tooltips and popovers need it.

## How to read the classes

There are three kinds of classes, and after one evening you will read them like words:

- **A component and its variant**: `btn` is a button, `btn-success` makes it green. You need both. `btn-success` alone does not make a button.
- **A size**: `btn-lg`, `form-control-sm`.
- **A utility**, one class for one job: `mt-4` is a margin at the top, `fw-bold` is bold text, `text-center` puts text in the centre.

## Your own styles

Connect your file **after** Bootstrap, otherwise its rules will win over yours:

```html
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/css/bootstrap.min.css" rel="stylesheet">
<link href="style.css" rel="stylesheet">
```

`style.css`:

```css
/* change a component through its own variables, no !important */
.btn-success {
  --bs-btn-bg: #2f6f4e;
  --bs-btn-border-color: #2f6f4e;
  --bs-btn-hover-bg: #24573d;
  --bs-btn-hover-border-color: #24573d;
}
```

## Typical mistakes

- The menu does not open: the script is not connected, or it is connected twice. Twice is a common one: the menu opens and closes at once.
- You copied an example for version 4: there it was `data-toggle`, in version 5 it is `data-bs-toggle`.
- `bootstrap is not defined`: your own script stands before the Bootstrap one. Put it after.
- Everything sticks to the edges of the screen: you forgot `container`.

CDN or npm? For a small site and for learning a CDN is fine. For a project with a build step read the article about Vite below. Documentation: [getbootstrap.com](https://getbootstrap.com/docs/5.3/getting-started/introduction/).

## Code examples

The demo is in `index.html`, `style.css` and `script.js`. Bootstrap 5.3.9 is loaded from jsDelivr. All snippets from the article as separate files:

- [01-intro.html](examples/01-intro.html)
- [02-the-page-template.html](examples/02-the-page-template.html)
- [03-your-own-styles.html](examples/03-your-own-styles.html)
- [04-your-own-styles.css](examples/04-your-own-styles.css)

---

Author: [Sasha Zimin](https://zimin.dev) · Blog: [blog.zimin.dev](https://blog.zimin.dev)
