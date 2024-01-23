+++
title = 'How To Build A Hugo Site Using Simple.css'
date = 2024-01-19T11:01:39-08:00
draft = true
+++
In this guide, we will build a Hugo theme using [Simple.css][simplecss.org]. The CSS framework, created [Kev Quirk][kevquirk.com], makes semantic HTML look good. The project website describes itself simply.

> Simple.css is a CSS framework that makes semantic HTML look good, really quickly.
>
> -- <cite>https://simplecss.org</cite>

As mentioned, Kev Quirk created the framework to quickly spin up new projects that look decent without much fuss. This post is analogous to his guide [How To Build A Jekyll Site Using Simple.css][How To Build A Jekyll Site Using Simple.css].

It is worth noting that, although it is lightweight, it is a non-zero[^motherfuckingwebsite] addition and it is more than 7[^bettermotherfuckingwebsite] declarations, it weighs in at ~10KB.

In the spirit of MFW and its descendants, without further ado, let's crack on and build a Hugo site shall we?

Roughly speaking we will accomplish our goal in several steps.

1. Create a new Hugo site
1. Create a new Hugo theme within the site
1. Build the new theme using the generated starter theme
1. Extract the theme the the containing site
1. Follow the typical pattern of other theme developers and build an `exampleSite` to be published with the theme
1. Publish the theme so that it is installable in the usual way for a Hugo site

## Create a new Hugo Site

Let's first create a new Hugo site to serve as a temporary container in which to build our new theme.

This step is not required and will add a bit of extra work before optionally publishing the theme. That said, even if you do not plan to publish your theme, you may benefit from developing your theme as a bona fide theme as opposed to directly manipulating files within the first level of the site directory. Doing so may enable easier swapping of themes in the future should you even want to change the look and feel of your Hugo site.

```shell
hugo new site mysite
```

## Create a new Hugo Theme

Navigate to the new Hugo site (`cd mysite`) before creating the new Hugo theme. For this example, the new theme will be called "simplecss".

```shell
hugo new theme simplecss
```

## Build the Theme

Our new theme, located at `./mysite/themes/simplcss`, has been scaffolded by Hugo. From the site directory, run the server (`hugo serve --buildDrafts`) and open the URL (by default, http://localhost:1313/) in your browser. Because the site does not yet contain any content Hugo responds with a `404`. If you get a `200`, ensure that you ran the server from the site directory and not the theme directory.

```shell
> curl http://localhost:61973/
<h1>Page Not Found</h1>
```

Set the site theme in the normal way in the site's `hugo.toml`. The generated theme should include some example content. As such, the server will now respond with a `200 OK` and a working site skeleton complete with a collection of posts.

[kevquirk.com]: https://kevquirk.com
[simplecss.org]: https://simplecss.org
[How To Build A Jekyll Site Using Simple.css]: https://kevquirk.com/how-to-build-jekyll-site-simple-css
[^motherfuckingwebsite]: http://motherfuckingwebsite.com
[^bettermotherfuckingwebsite]: http://bettermotherfuckingwebsite.com.
