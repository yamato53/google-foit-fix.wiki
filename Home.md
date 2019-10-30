# Info

Simple, no frills WordPress plugin that fixes Flash of Invisible Text (FOIT) errors for theme's that lack the `font-display: swap;` declaration.

To install:
* Download the repository
* Package the folder **as a ZIP archive**
* Navigate to your WordPress dashboard
* Go to the Plugins section
* Select "Upload Plugin"
* Load the ZIP folder and install / activate!

# What the heck is FOIT?

FOIT stands for Flash of Invisible Text - it's a fancy word for saying "those pretty web fonts you're importing aren't rendering on the page immediately, dummy!" When a web font is being downloaded by a user (or something is blocking it from loading), without the proper settings your website won't display any text until the web font assets have been acquired. The result? FOIT errors in page speed audits (GTmetrix, Insights, Lighthouse, etc), and a bad experience for users on bad internet connections.

# Solving the problem

FOIT errors are typically a very easy thing to avoid. Most experienced developers know you need to add `font-display: swap` to their font import section on their website. 

Here's how it should look:
```css
@font-face {
  font-family: ExampleFont;
  src: url(/path/to/fonts/examplefont.woff) format('woff'),
       url(/path/to/fonts/examplefont.eot) format('eot');
  font-weight: 400;
  font-style: normal;
  font-display: fallback;
}
```
Unfortunately, you never know what kind of quality work you're getting when it comes to WordPress themes. On top of not having the basics, adding custom code to a WordPress site can be challenging for many WordPress users.

So, long story short, I made this plugin to avoid the hassle of adding some code and messing with themes. It will tag on a URL query of `font-display:swap;` at the end of any Google Web Font.

Enjoy!

## Notes
There's no UI or additional settings. It simply runs the necessary function whenever a new page is loaded.

# Contributing to the code

If you'd like to make adjustments or add additional features to this plugin, feel free to clone and use it as you see fit.

Please note, I want to keep this repository as light weight as light weight as possible. Adding a bunch of additional functionality may not be approved for the main branch.