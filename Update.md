## Step-by-step instructions for copying the GitHub Dark theme to userstyles.org:

* Note: As of v1.9.0, you can just use `grunt user` to complete steps 2 through 5.

1. Open github-dark.css in a text editor; Open `github-dark-userstyle.build.css` if you used `grunt user` first.

2. Remove the block of syntax highlighting code from the bottom:

  a. [Select the entire block of code](http://stylishthemes.github.io/GitHub-Dark/images/wiki/syntax-highlight-selected.png), starting before `/* GitHub-Dark syntax` and ending before the last closing bracket.

   ```css
     /*[[pygments-theme]]*/
     /* GitHub-Dark syntax highlighting */
     .highlight, .highlight pre,
     .highlight table { background-color:#111 !important; color:#d0d0d0 !important; }
     .highlight .hll { background-color:#404040 !important; }
     .highlight .err { color:#a61717 !important; background-color:#311 !important; }
     .highlight .o { color:#777 !important; }
     .highlight .p { color:#E9B96E !important; }
     .highlight .cs { color:#e50808 !important; background-color:#520000 !important; }
     .highlight .gp { color:#aaa !important; }
     .highlight .nf { color:#098 !important; }
     .highlight .w { color:#666 !important; }
     .highlight .c, .highlight .cm, .highlight .c1 { color:#3677a9 !important; }
     .highlight .g, .highlight .l, .highlight .ge, .highlight .gs, .highlight .ld, .highlight .ni,
     .highlight .nl, .highlight .nx, .highlight .py { color:#d0d0d0 !important; }
     .highlight .k, .highlight .n, .highlight .go { color:#ccc !important; }
     .highlight .cp, .highlight .s, .highlight .sb, .highlight .sc, .highlight .sd, .highlight .s2, .highlight .se,
     .highlight .sh, .highlight .si, .highlight .s1, .highlight .ss { color:#D2691E !important; }
     .highlight .gr, .highlight .gt { color:#d22323 !important; }
     .highlight .gh { color:#666 !important; }
     .highlight .gu { color:#f81 !important; font-weight: normal !important }
     .highlight .kc, .highlight .kd, .highlight .kn, .highlight .kp, .highlight .kr, .highlight .kt, .highlight .nt,
     .highlight .ow { color:#6ab825 !important; }
     .highlight .m, .highlight .mf, .highlight .mh, .highlight .mi, .highlight .mo, .highlight .sr,
     .highlight .il { color:#cd2828 !important; }
     .highlight .na, .highlight .ne { color:#bbb !important; }
     .highlight .nb, .highlight .bp { color:#24909d !important; }
     .highlight .nc, .highlight .nn { color:#447fcf !important; }
     .highlight .no, .highlight .nv, .highlight .vc, .highlight .vg, .highlight .vi { color:#4ca !important; }
     .highlight .nd, .highlight .sx { color:orange !important; }

   }
   ```

  b. The `/*[[pygments-theme]]*/` placeholder should now be [at the bottom](http://stylishthemes.github.io/GitHub-Dark/images/wiki/syntax-highlight-removed.png).

   ```css
     /*[[pygments-theme]]*/

    }
   ```

3. Remove the default background image:

  a. [Select the entire background-image url](http://stylishthemes.github.io/GitHub-Dark/images/wiki/background-image-select.png) (including the outer `url()`); also remove the "fixed" setting for the background attachment.

   ```css
   body {
     background-color: #222 !important;
     background-image: /*[[bg-choice]]*/ url(https://stylishthemes.github.io/GitHub-Dark/images/backgrounds/bg-tile1.png) !important;
     background-clip: border-box !important;
     background-origin: padding-box !important;
     background-attachment: /*[[bg-attachment]]*/ fixed !important;
     /*[[bg-options]]*/
   }
   ```

  b. The `background-image` property should [only contain the placeholder](http://stylishthemes.github.io/GitHub-Dark/images/wiki/background-image-removed.png).

   ```css
   body {
     background-color: #222 !important;
     background-image: /*[[bg-choice]]*/ !important;
     background-clip: border-box !important;
     background-origin: padding-box !important;
     background-attachment: /*[[bg-attachment]]*/ !important;
     /*[[bg-options]]*/
   }
   ```

4. Remove the default base colors:

  a. Use your text editor to [find & replace](http://stylishthemes.github.io/GitHub-Dark/images/wiki/find-and-replace-base-color2.png) `]]*/ #4183C4` (in upper case, if case-sensitive) with `]]*/`.

   ```css
   color: /*[[base-color]]*/ #4183C4 !important;
   ```

    ![find and replace basecolor](http://stylishthemes.github.io/GitHub-Dark/images/wiki/find-and-replace-base-color.png)

  b. I include the last 4 characters of the placeholder (`/*[[base-color]]*/`) to ensure matching extraneous colors aren't completely removed; there are none now, but I do it just in case.

  c. Some base color placeholders are followed by additional styling (example below), so don't try to include the `!important` flag in the search:

   ```css
    .context-button:after {
      border-color: /*[[base-color]]*/ #4183C4 transparent transparent !important;
    }
   ```

5. Remove the default tab size: Find and replace `/*[[tab-size]]*/ 4 !important;` with `/*[[tab-size]]*/ !important;`.

   ```css
   pre, .highlight {
          tab-size: /*[[tab-size]]*/ !important;
     -moz-tab-size: /*[[tab-size]]*/ !important;
   }
   ```

6. Select all code (<kbd>CTRL</kbd>+<kbd>A</kbd>) and copy (<kbd>CTRL</kbd>+<kbd>C</kbd>).

7. Now you're ready to upload!

8. Go to https://userstyles.org/styles/37035/github-dark

9. Log in to the "StylishThemes" account (password was emailed to you).

    ![open editor](http://stylishthemes.github.io/GitHub-Dark/images/wiki/login.png).

10. Open the editor

    ![open editor](http://stylishthemes.github.io/GitHub-Dark/images/wiki/open-editor.png).

11. Select all code (<kbd>CTRL</kbd>+<kbd>A</kbd>) in the css block, and paste in the updated code (<kbd>CTRL</kbd>+<kbd>V</kbd>).

    ![select and paste code](http://stylishthemes.github.io/GitHub-Dark/images/wiki/select-and-paste-code.png)

12. To add a new syntax highlighting theme:

  a. If installing a new theme, click the "Add Option" button at the bottom of the Syntax Highlighting Theme block

    ![add syntax theme option](http://stylishthemes.github.io/GitHub-Dark/images/wiki/add-syntax-theme-option.png)

  b. The "Label" and "Install Key" are usually set with the same theme name.

  c. Paste in theme code in the "Code" text area.

  d. Use arrow in the upper right to organize (manual sort) the code block.

    ![sort theme](http://stylishthemes.github.io/GitHub-Dark/images/wiki/sort-theme.png)

13. Click the "Save" button at the bottom when done.

14. The code should upload and usually takes about **1 minute** to process before redirecting the browser back to the main userstyle page.
