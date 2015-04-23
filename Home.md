# Syntax

Here's a summary of the syntax of Slade. This syntax can still, because I'm not quite sure yet if this is the best and easiest syntax I can think of.

## Tags

If you want to let Slade generate an html tag, simple write the name of the tag lower cased. So if index.slade looks like this:

```slim
div
```

Then it will compile to:

```html
<div></div>
```

Slade actually assumes that any line beginning with a lower-cased word, represents and html tag. So you could use that to also generate custom elements like so:

```slim
my-component
```

Which translates to

```html
<my-component></my-component>
```

And Slade is also aware of self-closing tags of course, so `meta` converts to `<meta>`.  
Now I assume you might also want to add an id, some classes, other attributes and some inner text, don't you? That's easy:

```slim
div#main.container.well layout="vertical" This is my content
```

Will translate to:

```html
<div id="main" class="container well" layout="vertical">This is my content</div>
```

By the way, if you start a tag with an id, or a class, instead of a tag-name then Slade will assume you want to use a div.  
If you want to nest tags then that is done by indentation. In fact, all of Slade works like that. There are no ways to open or close blocks other than to use indentation.

```slim
#container
  h1 My first article

  p Here's my body text
```

Turns into

```html
<div id="container">
  <h1>My first article</h1>

  <p>Here's my body text</p>
</div>
```

## Variables

Variables can be put in many places in many different ways. Say you want to use a variable for an attribute of an html tag, you can do it by omitting the quotation signs:

```slim
meta author=username
```

If the view was passed data that looks like `['username' => 'Evert']` then the html would be:

```html
meta author="Evert"
```

You can also access data that's nested somehow. So `user.username` will either look for a nested array that looks like `['user' => ['username' => 'Evert']]` or it will try if the `user` key happens to contain an object that has a publicly accessible property called `username`.

If you want to insert variables as the text content of a tag, you can do it like this:

```slim
h1 = article.title

p == article.body
```

```html
<h1>Nuts &amp; Bolts</h1>

<p>My <strong>very important</strong> opinion</p>
```

Notice how the title was encoded with html-entities (because it was prefixed with only 1 `=` sign) and the body was inserted unencoded (because it was prefixed with 2 `=` signs).

To be continued...