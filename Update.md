##Step-by-step instructions for copying the Github Dark theme to userstyles.org:

1. Open github-dark.css in a text editor.

2. Remove the block of syntax highlighting code from the bottom:

  a. Select the block of code.

     ![syntax highlight selected](http://stylishthemes.github.io/Github-Dark/images/wiki/syntax-highlight-selected.png)

  b. The `/*[[pygments-theme]]*/` placeholder should now be at the bottom.

     ![syntax highlight removed](http://stylishthemes.github.io/Github-Dark/images/wiki/syntax-highlight-removed.png)

3. Remove the default background iamge:

  a. Select the entire url (including the outer `url()`).

    ![background image select](http://stylishthemes.github.io/Github-Dark/images/wiki/background-image-select.png)

  b. The `background-image` property should only contain the placeholder.

    ![background image removed](http://stylishthemes.github.io/Github-Dark/images/wiki/background-image-removed.png)

4. Remove the default base colors:

  a. Use your text editor to find & replace `]]*/ #4183C4` (in upper case, if case-sensitive) with `]]*/`.

    ![find and replace basecolor](http://stylishthemes.github.io/Github-Dark/images/wiki/find-and-replace-base-color.png)

  b. I include the last 4 characters of the placeholder (`/*[[base-color]]*/`) to ensure matching extraneous colors aren't completely removed; there are none now, but I do it just in case.

  c. Some base color placeholders are followed by additional styling (example below), so don't try to include the `!important` flag in the search:

   ```css
    .context-button:after {
      border-color: /*[[base-color]]*/ #4183C4 transparent transparent !important;
    }
   ```

5. Select all code (CTRL-A) and copy (CTRL-C).

6. Now you're ready to upload!

7. Go to http://userstyles.org/styles/37035/github-dark

8. Log in to the "Fudgey" account (password was emailed to you).

9. Open the editor

    ![open editor](http://stylishthemes.github.io/Github-Dark/images/wiki/open-editor.png).

10. Select all code (CTRL-A) in the css block, and paste in the updated code (CTRL-V).

    ![select and paste code](http://stylishthemes.github.io/Github-Dark/images/wiki/select-and-paste-code.png)

11. New Syntax highlighting theme

  a. If installing a new theme, click the "Add Option" button at the bottom of the Syntax Highlighting Theme block

    ![add syntax theme option](http://stylishthemes.github.io/Github-Dark/images/wiki/add-syntax-theme-option.png)

  b. The "Label" and "Install Key" are usually set with the same theme name.

  c. Paste in theme code in the "Code" text area.

  d. Use arrow in the upper right to organize (manual sort) the code block.

    ![sort theme](http://stylishthemes.github.io/Github-Dark/images/wiki/sort-theme.png)

12. Click the "Save" button at the bottom when done.

13. The code should upload and usually takes about 1 minute to process before redirecting the browser back to the main userstyle page.