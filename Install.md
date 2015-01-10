Sections: <a href="#installing-a-style">Stylish</a> | Installation: <a href="#automatic-installation-from-userstylesorg">Automatic</a> / <a href="#manual-installation">Manual</a> ( Set up Style: <a href="#grunt">Using Grunt</a> / <a href="#manual-editing">Manual Editing</a> | Installing in: <a href="#installing-in-firefox">Firefox</a> / <a href="#installing-in-a-webkit-browser">Webkit</a> )

# Installing A Style

To install the GitHub-Dark style, you will first need the Stylish browser extension/addon. It is available for:

* [Firefox](https://addons.mozilla.org/en-US/firefox/addon/2108/)
* [Chrome](https://chrome.google.com/extensions/detail/fjnbnpbmkenffdnngjfgmeleoegfcffe)
* [Opera](https://addons.opera.com/en/extensions/details/stylish/)
* [Safari](http://sobolev.us/stylish/)
* [Firefox Mobile](https://addons.mozilla.org/en-US/firefox/addon/2108/)

The style can usually be installed automatically from userstyles.org, with Safari possibly being an exception, where you install the Style by using the 'S' button and searching for `Github Dark`. Manual installation is also possible, as described elow.

## Automatic installation from userstyles.org

![selections](http://stylishthemes.github.io/GitHub-Dark/images/wiki/userstyles-options.png)

* Go to https://userstyles.org/styles/37035/ to find the GitHub-Dark style.
* To the right of the screenshot, make your desired selections:
  * Select a syntax highlighting theme. You can [preview the style using this demo](http://stylishthemes.github.io/GitHub-Dark/).
  * Pick a base color scheme. Essentially all the links and highlighted panels on GitHub will use this selected color.
  * Choose to include a background image
    * Use the default (this adds a base64 encoded image).
    * Provide a link to your own. Please see the [[Image]] wiki page for more details on how to do this to get around the Content Security Policy.
    * Or, upload an image (this converts the image into a base64 encoded code).
  * Choose how to apply the background image:
    * Tiled, or to fit the window (uses `background: cover`).
    * Attachment: fix or scrolled.
  * Pick a code tab size to be applied to all pre code blocks (only seen if tabs are used).
* Click the "Install with Stylish" button.

## Manual installation

Manual installation varies between browsers as described below. To build a custom style package, refer to the [[Build]] section.

### Firefox

* In the browser, open the User Styles option page:
  * Either click on the Stylish icon.
  * Or, open the Firefox menu, click on Add-ons, then choose the "User Styles" tab.
* The "Install From URLs..." button can be used:
  * It installs the style directly from userstyles.org (using default settings).
  * Enter `https://userstyles.org/styles/37035/github-dark`.
* Or, use the "Write New Style" button to open a new window:
  * Name the Style, "GitHub-Dark" or whatever you desire.
  * Copy (<kbd>Ctrl</kbd>+<kbd>A</kbd>) the default or (Grunt or manually) modified style, then paste (<kbd>Ctrl</kbd>+<kbd>V</kbd>) it into the space below the Style Name.
  * Check for Errors, Preview or Save.
  * Finally, open your favorite GitHub page and enjoy happy retinas!

### Chrome and modern Opera

* Further style editing:
  * If you used Grunt, and set the `"webkit"` option to `true`, no further editing is needed.
  * Because webkit does not use `@-moz-document`, you will need to remove the entire first line of css

      ```css
      @-moz-document regexp("^https?://((gist|guides|help|status|developer)\.)?github\.com((?!generated_pages\/preview).)*$"), domain("render.githubusercontent.com") {
      ```

  * This will leave the comment at the top `/*! Github Dark Theme...`
  * Then remove the closing bracket `}` from the end of the file.
* In the browser, open the User Styles option page.
  * Click on the Stylish icon, then choose "Manage installed styles".
  * Open the browser options, find the Extensions page ("More Tools" &gt; "Extensions" in Chrome) and choose Stylish options.
* Click on the "Write new style" button:
  * Name the Style, "GitHub-Dark" or whatever you desire.
  * Copy (<kbd>Ctrl</kbd>+<kbd>A</kbd>) the default or (Grunt or manually) modified style, then paste (<kbd>Ctrl</kbd>+<kbd>V</kbd>) it into the space next to the Style Name.
  * Now you'll need to update the "Applies to" section:
    * Select "URLs matching the regexp", then enter the following into the input next to it.

       ```js
       ^https?://((gist|guides|help|status|developer).)?github.com((?!generated_pages/preview).)*$
       ```

    * Click "Add".
    * Select "URLs on the domain", then enter

       ```js
       render.githubusercontent.com
       ```

    * If you are using an Enterprise version, then click "Add" again and enter the url of your site.
  * Finally, open your favorite GitHub page and enjoy happy retinas!

## Manual Editing

Open the [GitHub-Dark.css](https://github.com/StylishThemes/GitHub-Dark/blob/master/github-dark.css) &amp; your desired minified syntax highlighting theme (found in the [themes folder](https://github.com/StylishThemes/GitHub-Dark/tree/master/themes)) files in your favorite editor, then:
  * Start a search in your editor for `]]*/` (it's the end of the userstyles placeholder).
  * When you find `/*[[bg-choice]]*/`, replace that entire line with

      ```css
      background-image: url() !important;
      ```

  then insert the URL of your selected background image (please see [[Image]] wiki page for more details).
  * The `/*[[bg-options]]*/` and `/*[[bg-options2]]*/` can be replaced with the `background-size`, `background-repeat`, `background-position` and `background-attachment` settings, as desired.
  * When encountering `/*[[base-color]]*/ #4183C4`, replace that entire selection with the desired base color which is essentially applied to all links and selected panels.
  * Then the `/*[[tab-size]]*/ 4` placeholder can get replaced if you want to change the `pre` code tab size.
  * Lastly, the `/*[[syntax-theme]]*/` will require you to remove everything from that placeholder to just before the closing bracket `}` at the end of the file, then replace it with the style from your selected syntax highlighting theme.

A little bit more detail is provided on the [[Update]] wiki page, see steps 2 through 5. The rest of the steps are instructions for the other admins on how to update the style at userstyles.org.
