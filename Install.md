# Style managers

* [Stylus](https://github.com/openstyles/stylus) for [Firefox](https://addons.mozilla.org/en-US/firefox/addon/styl-us/), [Chrome](https://chrome.google.com/webstore/detail/stylus/clngdbkpkpeebahjckkjfobafhncgmne) and [Opera](https://addons.opera.com/en-gb/extensions/details/stylus/).
* [Cascadea](https://cascadea.app/) for Safari.

# Installation

1. Install one of the style managers above.
2. Install [github-dark.user.css](https://raw.githubusercontent.com/StylishThemes/GitHub-Dark/master/github-dark.user.css), which supports automatic updates and the options below.
3. Set GitHub itself to [dark mode](https://github.com/settings/appearance).

# Options

Open the style's configuration to change these, in Stylus that is the gear icon next to the style.

### Base color

Use the color picker to choose a "base color". Essentially all the links and highlighted panels on GitHub will use this selected color.

### Background Color

The page background color, shown behind the background image.

### Background

Choose one of the bundled background images:

* Cross-Hatch - light diagonal blocks.
* Uniform Tile - evenly spaced blocks.
* Random Tile - blocks in various grey scales.
* None - no background image.

Or choose "Custom" and provide your own image in the "Custom Background" setting.

### Custom Background

Only used when "Background" is set to "Custom".

* :warning: Make sure to wrap the image in `url()`, a bare URL or a bare base64 string will not work.
* :warning: GitHub's Content Security Policy rejects images from most hosts. Please see the [[Image]] wiki page for the ones that do work.

### Background image type

Choose how to apply the background image:

* Tiled - Tiles the background image both horizontally and vertically (using `background-repeat: repeat`).
* Fit window size - Scales the background to fit the window (using `background-size: cover`).

### Background image attachment

Choose how to attach the background image:

* Fixed - The background remains fixed while scrolling the page both horizontally &amp; vertically.
* Scroll - The background scrolls while the page scrolls.

### Github syntax theme

Select one of the supported GitHub syntax themes. This syntax highlighting theme is used in GitHub's markdown.

### CodeMirror syntax theme

Select one of the supported CodeMirror syntax themes. This syntax highlighting theme is used when editing Gist's and wiki pages.

### Jupyter syntax theme

Select one of the supported Jupyter syntax themes. This syntax highlighting theme is used in Jupyter Notebook pages.

This is the only theme where you can [preview the style in this demo](https://stylishthemes.github.io/GitHub-Dark/).

### Code Tab size

Choose an available code tab size:

* Choices are 2, 4 and 8 - if you don't see your choice, open an issue to let us know.
* This sets the tab size only within code blocks and only when tabs are used in the code.

# Code fonts

Code fonts are configured in a separate style, [github-custom-fonts.user.css](https://raw.githubusercontent.com/StylishThemes/GitHub-Dark/master/github-custom-fonts.user.css), which has settings for the code font family, size, feature settings and ligatures.

* The font *must* be installed in your OS to be visible.
* The style does not use `@font-face` to load external fonts due to GitHub's Content Security Policy.
