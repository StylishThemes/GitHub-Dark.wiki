## Changelog Announcement

While a dedicated changelog file is no longer maintained, we now support tag changelogs supported by @silverwind's [versions](https://github.com/silverwind/versions), you can access this by [viweing tags](https://github.com/StylishThemes/GitHub-Dark/releases/tag/v1.22.200) or expanding any [release commit](https://github.com/StylishThemes/GitHub-Dark/commit/e2026117df417aad93a9b8d4f97c91cccc198477).

There are various ways to access this tag changelog easily.

Find below a legacy outdated changelog that we have not for quite some time and no longer maintain.

### Version 1.16.2 (10/1/2016)

* Themes:
  * Update `github/_template.css`.
  * Add GitHub Dark theme (GitHub &amp; Jupyter).

### Version 1.16.1 (10/1/2016)

* Form Select: Fix arrow icon.
* Developer:
  * Fix plain code style. See [issue #424](https://github.com/StylishThemes/GitHub-Dark/issues/424).
  * Transparent table background & add border to `pre`.
* Themes:
  * Add partial Dracula support for CodeMirror &amp; Jupyter. See [issue #415](https://github.com/StylishThemes/GitHub-Dark/issues/415).
  * Fix up Dracula CodeMirror theme.
  * Added Monokai - Spacegray Eighties theme from [Sublime](https://github.com/pyoio/monokai-spacegray)  [pull #426](https://github.com/StylishThemes/GitHub-Dark/pull/426); thanks [@torrentails](https://github.com/torrentails); closes [issue #425](https://github.com/StylishThemes/GitHub-Dark/issues/425).
* Meta:
  * Ignore build folder in case it is not removed. See [issue #422](https://github.com/StylishThemes/GitHub-Dark/issues/422).
  * Remove `.min.css` files from git. Fixes [issue #424](https://github.com/StylishThemes/GitHub-Dark/issues/424).
  * Revert "Meta: Remove `.min.css` files from git". Fixes [issue #424](https://github.com/StylishThemes/GitHub-Dark/issues/424).
  * Move `archive` folder to https://github.com/StylishThemes/Syntax-Themes.
* Demo
  * Use source theme files. See [issue #424](https://github.com/StylishThemes/GitHub-Dark/issues/424).
  * Add Monokai Spacegray Eighties min &amp; demo.

### Version 1.16.0 (9/25/2016)

* Global: Remove `ace_` and `CodeMirror` selectors from the main theme. See [issue #422](https://github.com/StylishThemes/GitHub-Dark/issues/422).
* Guides: Brighten headers. Fixes [issue #418](https://github.com/StylishThemes/GitHub-Dark/issues/418).
* Trending: Style subheading.
* Organization: Add border to team info box. Fixes [issue #420](https://github.com/StylishThemes/GitHub-Dark/issues/420).
* Explore: Brighten subtitle.
* Themes:
  * Switch Twilight from ACE to CodeMirror. See [issue #422](https://github.com/StylishThemes/GitHub-Dark/issues/422).
  * Add CodeMirror theme for Ambiance.
  * Add CodeMirror theme for Cobalt.
  * Add CodeMirror theme for Monokai.
  * Add CodeMirror theme for Pastel-on-Dark.
  * Add CodeMirror theme for Solarized-Dark.
  * Add CodeMirror theme for Tomorrow-Night-Bright.
  * Add CodeMirror theme for Tomoorow-Night-Eighties.
  * Add CodeMirror theme for Vibrant Ink.
  * Restructure folders.
* Editor: Fix selection and remove selection style out of theme. See [issue #422](https://github.com/StylishThemes/GitHub-Dark/issues/422).
* Meta:
  * Add "Updating" section to README.
  * Update devDependencies.
  * Update issue template with instructions.
  * Switch theme src and min location.
  * Build min CSS from separate files with Twilight fallback. See [issue #422](https://github.com/StylishThemes/GitHub-Dark/issues/422).

### Version 1.15.4 (9/21/2016)

* Developer: More tweaks.
* Meta:
  * Optimize default background image further.
  * Optimize PNGs, add select-arrow image.

### Version 1.15.3 (9/19/2016)

* Global:
  * Tweak grey background shades.
  * Tweak light grey backgrounds.
* Blog:
  * Brighten H2 headers.
  * Brighten all dark blog styles.
* Developer:
  * Many fixes.
  * At least it's not fubar. Fixes [issue #413](https://github.com/StylishThemes/GitHub-Dark/issues/413).
* Review:
  * Fix another border.
  * Another border fix.
* Jupyter:
  * Remove universal selector in Twilight theme.
  * Remove table syntax highlight definition.

### Version 1.15.2 (9/17/2016)

* Global: Style disabled dropdown sections.
* Projects: Invert preview images.
* Developer:
  * Style current topic indicator.
  * Fix sidebar arrow hover.
* Libraries: Bright text & fix jumbotron.
* Blog: Use selected theme for `pre > code` block styling. See [issue #410](https://github.com/StylishThemes/GitHub-Dark/issues/410).

### Version 1.15.1 (9/16/2016)

* Global: Style tutorial bubbles.
* User:
  * Invert first and Joined GitHub images in timeline. See [issue #404](https://github.com/StylishThemes/GitHub-Dark/issues/404).
  * Add padding to month-year header.
  * Make timeline vertical bar full height.
  * Remove extra border on timeline events.
  * Fix contribution graph/dropdown selector. See [issue #404](https://github.com/StylishThemes/GitHub-Dark/issues/404).
  * Various tweaks related to recent updates. See [issue #404](https://github.com/StylishThemes/GitHub-Dark/issues/404).
* Project:
  * Add solid background to project panel. See [issue #406](https://github.com/StylishThemes/GitHub-Dark/issues/406).
  * Darken new project column border.
* Security: Darken confirm TFA borders. See [issue #404](https://github.com/StylishThemes/GitHub-Dark/issues/404).
* Pull Requests/Review:
  * Make review thread timeline visible. See [issue #404](https://github.com/StylishThemes/GitHub-Dark/issues/404).
  * Revert last commit and only set z-index.
  * Tweaks and fixes. See [issue #404](https://github.com/StylishThemes/GitHub-Dark/issues/404).
  * More fixes. Fix stylelint. See [issue #404](https://github.com/StylishThemes/GitHub-Dark/issues/404).
  * Fix a border. See [issue #404](https://github.com/StylishThemes/GitHub-Dark/issues/404).
  * Fix avatar timeline in review comments. See [issue #404](https://github.com/StylishThemes/GitHub-Dark/issues/404).
* Diff: Fixes to feature callout and disabled diff mode button.
* File:
  * Clipboard copy button. Fixes [issue #408](https://github.com/StylishThemes/GitHub-Dark/issues/408).
  * Revert above commit as GitHub fixed it.
* Readme: Fix link.

### Version 1.15.0 (9/14/2016)

* Global:
  * Restore color to commit refs.
  * Style color commit-ref user.
  * Fix sticky header.
* Integrations: Bright item header text. See [issue #388](https://github.com/StylishThemes/GitHub-Dark/issues/388).
* Code: Darken selection color slightly.
* Repo: Darken repo icon.
* User:
  * Fix contribution graph.
  * Fix year selector background.
  * Fix timeline borders & another timeline tweak.
  * Fix & darken contribution progress bars.
  * Add background to popular repo cards.
  * Add background to contribution graph.
  * Dim & pad timeline first images.
  * Remove text shadow on contribution dropdown.
  * Dim & pad join GitHub image.
* Project: Initial styling - probably missed a bunch!
* Developer: Style cards & headers.
* PR:
  * Style review thread. See [issue #404](https://github.com/StylishThemes/GitHub-Dark/issues/404).
  * Add solid background to review thread.
* Meta: Update dependencies and fix lint issues.

### Version 1.14.110 (9/6/2016)

* Global:
  * Remove darker h6 styling. See [issue #377](https://github.com/StylishThemes/GitHub-Dark/issues/377).
  * Override default h6 style. See [issue #377](https://github.com/StylishThemes/GitHub-Dark/issues/377) again.
  * Match HR background to H1 border. See [issue #377](https://github.com/StylishThemes/GitHub-Dark/issues/377).
  * Make markdown blockquote match other blockquotes.
  * Darken inline & unhighlighted code slightly.
  * Break up box- and text-shadow groups.
* Help:
  * Fix code styling. See [issue #377](https://github.com/StylishThemes/GitHub-Dark/issues/377).
  * Bright h4 headers. See [issue #377](https://github.com/StylishThemes/GitHub-Dark/issues/377).
* Frontpage: Tweaks 'show more repos' button once more.
* Meta: Use correct border shorthand ordering.
* Options: Fix access token color
* OAuth: Fix organization names.
* Fix background in payments for failed/refunded txn. See [pull #400](https://github.com/StylishThemes/GitHub-Dark/pull/400); thanks [yaauie](https://github.com/yaauie)!

### Version 1.14.109 (9/3/2016)

* Frontpage:
  * User high resolution spinner for "Show more repos" button.
  * Tweak and fix "Show more repos" buttons.
* Global:
  * Optimize SVG spinner further.
  * Fix various text colors.
  * Signup button: Consistent styling normal + hover is green. See [pull #397](https://github.com/StylishThemes/GitHub-Dark/pull/397).
  * Tweak green button style.
* Milestones: Fix open/close counters.
* Meta: Fix typo calendar. See [pull #396](https://github.com/StylishThemes/GitHub-Dark/pull/396).
* Readme: Fix dev dependencies link.

### Version 1.14.108 (8/30/2016)

* Graphs: Make network graph transparent to workaround Firefox bug. See [issue #395](https://github.com/StylishThemes/GitHub-Dark/issues/395).
* Frontpage: Fix color of linked inline code.
* Help: Brighten h2 & h3 headers.
* Readme: Remove older change.

### Version 1.14.107 (8/25/2016)

* Global:
  * FIx green/red text selectors.
  * Add a few more text color styles.
* Flashes: Remove double border.
* Organizations: Darken organization URL.
* Wiki: Add broken link style.
* PR/PR list:
  * Make failed discussion commit build status (x) icon red.
  * Fix build status icon colors x2.
* Commits: Style unsigned commits.
* Explore: Style new header.
* Meta:
  * Update AUTHORS
  * Update dependencies, styllint and its config.
  * Replace tabs in .gitattributes.

### Version 1.14.106 (8/18/2016)

* Open-source: Brighten "<> with ♥ by GitHub". See [issue #388](https://github.com/StylishThemes/GitHub-Dark/issues/388).
* Item hover: Bump selector specificity. See [issue #385](https://github.com/StylishThemes/GitHub-Dark/issues/385).
* Global:
  * Reduce gradient intensity slightly. Fixes [issue #392](https://github.com/StylishThemes/GitHub-Dark/issues/392).
  * Also tweak brighter gradients.
* Pulse: Fix bold text.
* Organization: Set organization text color. See [pull #393](https://github.com/StylishThemes/GitHub-Dark/pull/393).
* Search: Fix wiki search result highlights.
* Integrations:
  * Fix hover header text color.
  * Fix category hover color.

### Version 1.14.105 (8/10/2016)

* PR: Tweak background on branch actions frame.
* Global:
  * Brighten item hover text. Fixes [issue #385](https://github.com/StylishThemes/GitHub-Dark/issues/385).
  * Clean up a lot of accumulated cruft, fix quoted text. See [issue #377](https://github.com/StylishThemes/GitHub-Dark/issues/377).
* Discussion:
  * Fix Comment form error text color. See issues [#381](https://github.com/StylishThemes/GitHub-Dark/issues/381) and [#382](https://github.com/StylishThemes/GitHub-Dark/issues/382).
  * Tweak comment error color.
  * Tweak red boxes. See [issue #382](https://github.com/StylishThemes/GitHub-Dark/issues/382).
* Help:
  * Style main page. Fixes [issue #386](https://github.com/StylishThemes/GitHub-Dark/issues/386).
  * Use more general header selectors. See [issue #388](https://github.com/StylishThemes/GitHub-Dark/issues/388).
  * Brighten menu header text. See [issue #388](https://github.com/StylishThemes/GitHub-Dark/issues/388).
* Business: Invert pricing table. Fixes [issue #383](https://github.com/StylishThemes/GitHub-Dark/issues/383).

### Version 1.14.104 (8/5/2016)

* PR: Add build status styling. Fixes issue [#379](https://github.com/StylishThemes/GitHub-Dark/issues/379) and [#380](https://github.com/StylishThemes/GitHub-Dark/issues/380).

### Version 1.14.103 (8/4/2016)

* Global:
  * Brighten scrollbar. Fixes [issue #372](https://github.com/StylishThemes/GitHub-Dark/issues/372).
  * Set hovered scrollbar to base color. See [issue #372](https://github.com/StylishThemes/GitHub-Dark/issues/372).
  * Make hovered scrollbar more transparent.
  * Adjust label dropdown hovers. Fixes [issue #375](https://github.com/StylishThemes/GitHub-Dark/issues/375).
* Grunt:
  * Include "base-color-rgb" in custom build style.
  * Fix js issues.
  * Remove trailing space from `[alt=":ant:"],` selector.

### Version 1.14.102 (7/31/2016)

* Global:
  * Brighten mention suggester text. Fixes [issue #368](https://github.com/StylishThemes/GitHub-Dark/issues/368).
  * Add base-color to outlines.
  * Add outline to elements with a tabindex.
* Settings: Style add collaborator autocomplete dropdown.
* ZenHub: Fix new pipeline icon styles; but partially revert due to broken selector issues.
* Header: Remove input focus.
* Issues/PR: Add unread indicator. Fixes [issue #371](https://github.com/StylishThemes/GitHub-Dark/issues/371).

### Version 1.14.101 (7/29/2016)

* Global:
  * Fix rendering of certain buttons in Firefox.
  * Combine color definitions.
* Blame: Fix vertical alignment of paste button icon.
* Status Boxes:
  * `#message.major` add title to white selectors. See [pull #365](https://github.com/StylishThemes/GitHub-Dark/pull/365).
  * Make all status box text white.
* Settings: Make GitHub pages text white.
* Help: Fix alert boxes.
* Issues: Timeline icons need solid background color.
* Readme:
  * Update logo links and relative links. See [pull #366](https://github.com/StylishThemes/GitHub-Dark/pull/366).
* Misc:
  * Fix Emoji userscript dropdown text color (partially reverted).

### Version 1.14.100 (7/27/2016)

* Global: Revert part of [pull 358](https://github.com/StylishThemes/GitHub-Dark/pull/358); see [pull #364](https://github.com/StylishThemes/GitHub-Dark/pull/364).
* Diff: Fix line comment [+] sign.
* Readme: draw attention to tag line. See [pull #363](https://github.com/StylishThemes/GitHub-Dark/pull/363).
* Meta: Update deps, update stylelint rules for 7.0.3.
* Grunt: Fix unicode-range block & add missing comma to main CSS file.

### Version 1.14.99 (7/26/2016)

* ZenHub:
  * Fix banner selector (readonly)
  * One more selector Fix.
  * More tweaks for issue popovers.

### Version 1.14.98 (7/26/2016)

* Status: Fix pagination hover underline.
* ZenHub: Update to new styles.

### Version 1.14.97 (7/25/2016)

* Global:
  * Brighten placeholders a bit. Fixes [issue #359](https://github.com/StylishThemes/GitHub-Dark/issues/359).
  * Darken brighter text colors. See [pull #358](https://github.com/StylishThemes/GitHub-Dark/pull/358).
* PR: Make stale files link match base color. See [issue #360](https://github.com/StylishThemes/GitHub-Dark/issues/360).
* Settings: Remove session device background & hover. Fixes [issue #361](https://github.com/StylishThemes/GitHub-Dark/issues/361).
* Status: brighten disabled pager. Fixes [issue #362](https://github.com/StylishThemes/GitHub-Dark/issues/362).
* Grunt: Add back perfectionist & clean up code selectors.

### Version 1.14.96 (7/24/2016)

* Global:
  * Switch to target githubusercontent domain.
  * Brighten most text by 20 lightness (HSL).
  * Adjust red panel colors.
  * Blue labels: make text white.
* Pull Request: Fix Travis pending dot x2.
* Comments: Bright quote block text.
* Status: Change red text to white x2.
* Readme:
  * Beautify readme; See [pull #356](https://github.com/StylishThemes/GitHub-Dark/pull/356); thanks [@un1versal](https://github.com/un1versal)!
  * Center images.

### Version 1.14.95 (7/24/2016)

* Global: Include "patch-diff" GitHub user content.

### Version 1.14.94 (7/24/2016)

* Global: Fix GitHub content regex.

### Version 1.14.93 (7/22/2016)

* Diff: Add image preview background to diff view.
* Global:
  * Include raw gist view. See [pull #355](https://github.com/StylishThemes/GitHub-Dark/pull/355).
  * Combine `@-moz-document` domains into a regexp.

### Version 1.14.92 (7/19/2016)

* Global: Fix signed out comment style. See [pull #350](https://github.com/StylishThemes/GitHub-Dark/pull/350).
* Readme: Add link to selected tab color style.
* Network:
  * Tweak invert.
  * Tweaks, remove #000 backgrounds.
* Member:
  * Tweaks, remove #000 backgrounds.
  * Add tree images.
* Frontpage/Feed:
  * Make feed icon orange. See [pull #348](https://github.com/StylishThemes/GitHub-Dark/pull/348).
  * Use more specific icon selector (x3).
* Contact: Fix side menu border.

### Version 1.14.91 (7/18/2016)

* Global: Split out selected tab color into a separate repo/style.

### Version 1.14.90 (7/17/2016)

* Global:
  * Set brown panels background-color to preserve background image on feed page. Fixes [issue #346](https://github.com/StylishThemes/GitHub-Dark/issues/346).
* Tabs - add border matching base color to:
  * Site navigation tabs.
  * Comment tabs.
  * User profile tabs.
  * Settings side navigation.
* Network: Darken network graph. This does invert some avatars, which may not be ideal!
* Feed
  * Remove user RSS icon background & set color. Fixes [issue #345](https://github.com/StylishThemes/GitHub-Dark/issues/345).
  * Darken `.atom` page feed button (in Firefox). Fixes [issue #346](https://github.com/StylishThemes/GitHub-Dark/issues/346).

### Version 1.14.89 (7/16/2016)

* Global
  * Make it more apparent that `<details>` is clickable.
  * Tweak counters.
  * Remove "classy" button class.
  * Change yellow panels to semi-transparent brown. See [issue #340](https://github.com/StylishThemes/GitHub-Dark/issues/340).
  * Replace yellow buttons/text. See [issue #340](https://github.com/StylishThemes/GitHub-Dark/issues/340).
  * Combine text color definitions.
* Milestones: Style progress bar & calendar.
* Issues:
  * Fix rare white background on issue hover.
  * Remove "contributing" class from blue styles.
  * Make labels & milestones hover brighter.
  * Brighten labels & milestones text color on hover. See [issue #340](https://github.com/StylishThemes/GitHub-Dark/issues/340).
  * Fix `.RecentBranches` and text pending colors. See [pull #343](https://github.com/StylishThemes/GitHub-Dark/pull/343).
* Pull:
  * Comparing change; no merge.
  * Fix unstyled border. Fixes [issue #342](https://github.com/StylishThemes/GitHub-Dark/issues/342).
* Code:
  * Fix highlight color. See [issue #339](https://github.com/StylishThemes/GitHub-Dark/issues/339).
  * Brighten hover over selected lines. See [issue #339](https://github.com/StylishThemes/GitHub-Dark/issues/339).
  * Move highlighted code out of "yellow" section.
* Gists: Add a border to the "Secret" label.
* Explore: Many tweaks & fixes to cards.
* Profile: Darken "New" bio label.
* ZenHub: Style epic filter.
* Readme: Add minor space to shield/io labels. See [pull #341](https://github.com/StylishThemes/GitHub-Dark/pull/341).

### Version 1.14.88 (7/5/2016)

* Global:
  * Fix `<detail>` arrow in Firefox & include bugzilla link.
  * Update `<details>` arrow to work on not just markdown.
* Issues: Tweak sidebar text color, fix bold links.
* Help: Style version dropdown arrow. Fixes [issue #333](https://github.com/StylishThemes/GitHub-Dark/issues/333).
* Organization: Style arrow in Settings > Billing overview. Fixes [issue #332](https://github.com/StylishThemes/GitHub-Dark/issues/332).

### Version 1.14.87 (6/21/2016)

* Issues:
  * Add style to new hover class. See [issue #330](https://github.com/StylishThemes/GitHub-Dark/issues/330).
  * More fixes for new classes.
* ZenHub: Update menu styling & some borders.

### Version 1.14.86 (6/18/2016)

* Organizations: Fix header. Fixes [issue #329](https://github.com/StylishThemes/GitHub-Dark/issues/329).
* Grunt: Update dependencies.

### Version 1.14.85 (6/16/2016)

* Global:
  * Unify button colors for the edit box.
  * Style a few missing borders.
* Markdown:
  * Fix non-inverted emoji images.
  * Fix emoji inversion for unicode emoji (macOS).
* User page:
  * Fix pinned repo border.
  * More fixes to pinned repos.

### Version 1.14.84 (6/13/2016)

* Code: Include code in diffs. Fixes [GitHub-Dark-Script/17](https://github.com/StylishThemes/GitHub-Dark-Script/issues/17).
* Script: Add class for userscripts to invert elements.
* Guides: Darken alert boxes.

### Version 1.14.83 (6/9/2016)

* Join: Darken plan choices.
* Feed: Darken placeholder border.
* Integrations: Make selected filter text readable. Fixes [issue #327](https://github.com/StylishThemes/GitHub-Dark/issues/327).

### Version 1.14.82 (6/4/2016)

* Help page: Improve blue box text visibility.
* Upgrade plan: Darken table background. Fixes [issue #326](https://github.com/StylishThemes/GitHub-Dark/issues/326).

### Version 1.14.81 (6/3/2016)

* Tools: Fix issue template checklist rendering. See [pull #322](https://github.com/StylishThemes/GitHub-Dark/pull/322); thanks [jawshooah](https://github.com/jawshooah)!
* Account:
  * Various fixes on the Upgrade page. Fixes [issue #323](https://github.com/StylishThemes/GitHub-Dark/issues/323).
  * Fix hidden label for radio-boxes. See  [issue #323](https://github.com/StylishThemes/GitHub-Dark/issues/323).
* Code: Add overflow-wrap to wrap code in Chrome. See [code-wrap issue #1](https://github.com/StylishThemes/GitHub-code-wrap/issues/1).

### Version 1.14.80 (5/30/2016)

* Issues: Also fix the drag handle. See [issue #318](https://github.com/StylishThemes/GitHub-Dark/issues/318).
* Ace: Fix search and replace boxes. Fixes [issue #320](https://github.com/StylishThemes/GitHub-Dark/issues/320).
* Global: Fix emoji positioning bias. See [pull #319](https://github.com/StylishThemes/GitHub-Dark/pull/319); thanks [@SSARCandy](https://github.com/SSARCandy)!

### Version 1.14.79 (5/28/2016)

* About: Add tab styling.
* Settings: Darken Oauth border. See [issue #316](https://github.com/StylishThemes/GitHub-Dark/issues/316).
* Issues: Fix hovered task group. Fixes [issue #318](https://github.com/StylishThemes/GitHub-Dark/issues/318).
* Themes: Fix linter issue.

### Version 1.14.78 (5/24/2016)

* Code: Make sure theme color applied to code view.
* Themes:
  * Update Twilight in default stylesheet.
  * All: Make sure code color is correct in code views.
  * Monokai: lots of tweaks, more purple.
  * Cobalt: Fix Cobalt strings.

### Version 1.14.77 (5/24/2016)

* Themes: Monokai; make all strings match the quotes. See [GitHub-Dark-Script issue #14](StylishThemes/GitHub-Dark-Script/issues/14).

### Version 1.14.76 (5/24/2016)

* Global:
  * Override "text-blue" style; mostly to fix [this userscript](https://github.com/Mottie/GitHub-userscripts/wiki/GitHub-image-preview).
  * Fix repository invitations; Fixes [issue #315](https://github.com/StylishThemes/GitHub-Dark/issues/315).
* Themes: Monokai; make CSS strings match quotes. Fixes [GitHub-Dark-Script issue #14](StylishThemes/GitHub-Dark-Script/issues/14).

### Version 1.14.75 (5/21/2016)

* Pull Requests: Add box shadow to dropdowns.
* Discussions: Another attempt at centering reactions.
* Issues: Fix hover over current pagination page.
* Meta:
  * Optimize all PNGs for size.
  * Optimize all GIFs for size.

### Version 1.14.74 (5/19/2016)

* User page: Fix info icon.
* Discussions: Recenter reaction emoji in inline comments.
* Logos: Style feature boxes (see See https://github.com/logos).
* Preview images: remove background behind images.
* Settings: Fix border for access tokens.
* Global: Restyle dropdown item background. Fixes [issue #312](https://github.com/StylishThemes/GitHub-Dark/issues/312).

### Version 1.14.73 (5/13/2016)

* Global: Fix link buttons like "view more".
* Issues: Style view more issues button.
* Main:
  * Style shelf. See [issue #309](https://github.com/StylishThemes/GitHub-Dark/pull/309).
  * Refactor shelf border styling.
  * Add style for featurette.
* Markdown:
  * Fix inverted emoji background and hue-rotate them.
  * Re-center emoji on the line.
* Readme:
  * Many tweaks, add additional styles section.
  * Center title & tags - reverted.
* Discussions: Fix commit reference's repo color.
* ZenHub: Multiple card select styling.
* Commits: Fix contributor counter.

### Version 1.14.72 (5/10/2016)

* Frontpage: Style various things on the logged-out page.
* Help:
  * Add deprecation notice style.
  * Add deprecation warning style.
* Issues:
  * Style explore signup dialog. See [pull #310](https://github.com/StylishThemes/GitHub-Dark/pull/310).
  * Style intro-shelf. See [pull #309](https://github.com/StylishThemes/GitHub-Dark/pull/309).

### Version 1.14.71 (5/5/2016) :dancer:

* Markdown: Fix quoted linked codeblocks.
* Meta:
  * Bump dependencies.
  * Expand stylelint config.
* ZenHub: Darken read only message.
* Settings: Style key email address.
* Importer:
  * Fix a border.
  * Various fixes.

### Version 1.14.70 (4/29/2016)

* Repo: Fixes for the fork popup.
* Markdown: Tweak emoji centering fix to cover unicode emoji.
* Commits: Fix verified badge.
* Diff: Fix rare layout issue with diff bar.
* Global: Remove markdown table border.
* Grunt: Update dependencies.

### Version 1.14.69 (4/24/2016)

* ZenHub: Tweak repo switcher button & fix border in issue cards.
* Discussions: Color tweaks.
* Issues: Add background to reactions filter dropdown hover.

### Version 1.14.68 (4/14/2016)

* Repo:
  * Fix focus outline on https/ssh selector.
  * Add pull request link styling.
* Pull Request: Add verified tooltip arrow style. Fixes [issue #306](https://github.com/StylishThemes/GitHub-Dark/issues/306).

### Version 1.14.67 (4/10/2016)

* Help: Add search autocomplete styling.
* Settings: Keys Add border style to key badge.
* Options: Style saved replies boxes.
* Commits: Style signed commits.
* Pull Requests: Add backgrounds to small badges.
* Grunt: update dependencies.

### Version 1.14.66 (4/4/2016)

* Settings: Webhooks - style item border.
* ZenHub: Add style for Epic functionality.

### Version 1.14.65 (4/1/2016)

* Global:
  * Add selected dropdown item hover style.
  * Tweak heading colors.
  * Style arrow for dropdown.
* Issue:
  * Fix filter by author background.
  * Comments: Fix arrow on saved reply dropdown.
* Feed: Fix "More" button focus highlight.
* Settings: Style saved reply form.
* ZenHub: Remove upload selector.
* Readme: Misc updates.

### Version 1.14.64 (3/24/2016)

* Global:
  * Tweak Jupyter graphs and GeoJSON maps. See [issue #297](https://github.com/StylishThemes/GitHub-Dark/issues/297).
  * Fix outline buttons with custom colors.
  * Fix header search styling, then reverted & manually merged [pull #299](https://github.com/StylishThemes/GitHub-Dark/pull/299); thanks [rayrutjes](https://github.com/rayrutjes)!
  * Add color to focused search box badge.
  * Add GitHub Awesome Autocomplete support!
* Maps: Tweak maps overlay.
* Issues:
  * Fix sort by reactions style.
  * Update label dropdown.
  * More tweaks to label dropdown.
* Pull request diff: Style "This page is out of date. Refresh" label.
* Showcase:
  * Remove header styling. Fixes [issue #301](https://github.com/StylishThemes/GitHub-Dark/issues/301).
  * Tweak side panels.
  * Fix header color.
* Integrations: Fix header color.
* ZenHub: Switch repo button tweaks x2. Fixes [issue #303](https://github.com/StylishThemes/GitHub-Dark/issues/303).
* Grunt: Update stylelint rules for version 5. See [pull #300](https://github.com/StylishThemes/GitHub-Dark/pull/300); thanks [rayrutjes](https://github.com/rayrutjes)!

### Version 1.14.63 (3/21/2016)

* Gist: Style banner seen when logged out.
* Global: Color the top loading bar.
* Jupyter: Adjust image color to more closely match original. Fixes [issue #297](https://github.com/StylishThemes/GitHub-Dark/issues/297).

### Version 1.14.62 (3/20/2016)

* Notifications: Fix notificiation settings button border.
* Diff: Fix jumping toolbar.
* Home & loggedout: add section styles.
* ZenHub:
  * Style fixes to icon & switch boards popup.
  * Style toolbar icon - for [toggle meta button](https://github.com/Mottie/ZenHub-userscripts) userscript.

### Version 1.14.61 (3/15/2016)

* Global: More button tweaks.
* Diff:
  * Disable useless position: sticky on PR diffs.
  * Fix prev/next buttons.
  * Fix top notice.
* Grunt: update dependencies.

### Version 1.14.60 (3/15/2016)

* Issues:
  * Add blue background to own reactions.
  * Tweak reactions, reduce size.
  * Better centering of reaction emoji.
* Grunt: update dependencies.
* New Styles:
  * Style reviews tools bar. Fixes [issue #293](https://github.com/StylishThemes/GitHub-Dark/issues/293).
  * Style new blog header.
  * Style GitHub business page.
  * Style project showcases.
  * Help: remove link background.

### Version 1.14.59 (3/10/2016)

* Issues:
  * Handle reaction image borders.
  * Add reactions backgrounds.
  * Fix reaction menu arrow.

### Version 1.14.58 (3/5/2016)

* Gist: Fix user actions.
* Readme: Fix broken link. See [pull #291](https://github.com/StylishThemes/GitHub-Dark/pull/291); thanks [liquiddandruff](https://github.com/liquiddandruff)!
* Tools:
  * Add pre-commit run lint.
  * Update dependencies.

### Version 1.14.57 (2/27/2016)

* Themes: Properly add escapes to CSS selectors.
* Demo: Fix url to Obsidian theme.
* Frontpage: Fix repo tabs.

### Version 1.14.56 (2/27/2016)

* Readme:
  * Make syntax highlighting demo link more obvious.
  * Fix grammar.
  * Add Obsidian theme to list of available themes.
* Themes:
  * Add Obsidian theme. Fixes [issue #290](https://github.com/StylishThemes/GitHub-Dark/issues/290).
  * Fix class for code type tweaks in various themes. Note: These tweaks currently *only work* on [wiki pages](https://github.com/StylishThemes/GitHub-Dark/wiki/Highlighting). Main files &
    diffs do no include the "highlight-source-..." code type class name (e.g. "highlight-source-css")!

### Version 1.14.55 (2/24/2016)

* Issues: Fix comment icon on commentless issues.
* Comments:
  * Add toolbar focus color.
  * Add style for a WIP script ;)
* Diff: Tweak red blocks.
* Profiles: Better image crop spinner.
* API: Various fixes.
* Blog: Various fixes.
* Graphs:
  * Fix anonymous site favicons.
  * Fix popular content icons.
* Add support for [github-canned-responses](https://github.com/notwaldorf/github-canned-responses) addon.
* GHD Readme: Reorganized a bit.

### Version 1.14.54 (2/20/2016)

* Global:
  * Darker green boxes + tweak.
  * Darker red boxes.
* Commits: Fix ellipsis button.
* Discussions:
  * Fix tab colors.
  * Fix lock links.
  * Fix misaligned issue close icon.
* ZenHub + Octotree: Fix expanded boards toolbar position.

### Version 1.14.53 (2/18/2016)

* Global:
  * Clean up fixes for GitHub bugs.
  * Clean up old sidebar styles and comments.
* Organizations:
  * Don't add background to team member lists.
* Search: Tweak border.
* Authentication: Fix logo.
* Markdown: Invert :ant:.
* Readme: Add link to lovely-forks addon.
* Repo/Files:
  * Add support for lovely-forks addon.
  * Style new feature callout.
* Upload:
  * Style file upload overlay.
  * Lots of fixes - upload progress, errors, etc.
  * Lock text area resize to vertical only.
  * Tweak overlay to be more transparent.
* Help:
  * Fix hover links.
  * Fix footer.
  * Fix search box.
* Misc:
  * Update dependencies.
  * Messed with authors code & editorconfig.
  * Optimize wiki and screenshots PNGs.
  * Add issue template (experimental).

### Version 1.14.52 (2/13/2016)

* ZenHub:
  * Use base color on hover of pipeline options.
  * Shift expanded boards toolbar if Octotree exists.
* Octotree:
  * Fix icon colors. Sorry we can't perfectly color background svg :(
  * Remove double colon - lint was unhappy.
* Fileview: Trash icon hover back to red.
* Gist: Fix file icons.
* Issues: Fix sidebar going off-screen in Firefox.
* Blog: Use at-rule to scope position: sticky.

### Version 1.14.51 (2/10/2016)

* Global: Fix disabled outline buttons hover.
* User Page: Better contrast on the calendar. Fixes [issue #286](https://github.com/StylishThemes/GitHub-Dark/issues/286).
* Readme: update screenshot.
* Pull requests: Style CI callout.
* Integrations: General fixes.
* Options: Fixes for the application tab.
* Issues: Fix emoji &amp; @person suggestion highlight.
* Tools:
  * Removed contributors from package.json.
  * Build `AUTHORS` file using shell script.
  * Bump dependencies.

### Version 1.14.50 (2/4/2016)

* Global: Change default background.
* ZenHub: Invert updated ZenHub icons.
* Issues: Add collapsed timeline style. Fixes [issue #284](https://github.com/StylishThemes/GitHub-Dark/issues/284).
* Discussions:
  * Fix 'View More' button on collapsed sections.
  * Fix commit refs in linked commits.
* Organizations:
  * Fix hover in member list.
  * Add repo issues bug icon style (icon added by [github-show-repo-issues](https://github.com/Mottie/Github-show-repo-issues).
* Gist: Fix logo color.
* Script: Add GHD Script class for styling (icon active matching base color).

### Version 1.14.49 (1/31/2016)

* Global: Fix OS X emoji invert; see [issue #283](https://github.com/StylishThemes/GitHub-Dark/issues/283).

### Version 1.14.48 (1/31/2016)

* Global (see [issue #283](https://github.com/StylishThemes/GitHub-Dark/issues/283)):
  * Exclude more hard-to-read unicode codepoints.
  * Handle two more dark emoji.
  * Fix all remaining unicode issues, add generator script.
  * Slightly darken inverted unicode.
  * Yet more unicode fixes, handle image fallback.
  * Fix style, add comment.
  * Apply invert only to unicode fallback images.

### Version 1.14.47 (1/30/2016)

* Stylelint: Add some rules and fix errors.
* Build:
  * Drop perfectionist, rebuild themes.
  * Reformat dotfiles.
* Global: Exclude hard-to-read unicode codepoints. Fixes [issue #283](https://github.com/StylishThemes/GitHub-Dark/issues/283).

### Version 1.14.46 (1/27/2016)

* Code: Make line highlight work better with themes.
* Global:
  * Tweak emoji centering.
  * Remove all unnecessary icon font selectors.
  * Numerous fixes for icons and text colors.
* Notifications: Fix broadcast icon.
* Discussions:
  * Fixes for the new edit box buttons.
  * Slightly darker markdown hint.
* Options: Add missing selector for headers.
* Frontpage:
  * Fix broadcast icon.
  * Match news box color to primary color.

### Version 1.14.45 (1/25/2016)

* Grunt:
  * Update dependencies.
  * Disable code wrap by default.
* Readme: Add note about GitHub Commit Limit style.
* Code: Remove code wrap style.

### Version 1.14.44 (1/24/2016)

* Grunt: Fix scripts.
* Markdown: Fix quoted bold text color.
* ZenHub: Board tweaks.
* Pull requests: Fixes for the command line help.
* Discussions: Fix reference colors.

### Version 1.14.43 (1/20/2016)

* Gist: Various fixes on 'Forks' tab.
* News feed: Fix code blocks.
* Grunt:
  * Update dependencies.
  * Add stylelint.
  * Gruntfile tweaks.
* Repo:
  * Add missing hover effect on tabs.
  * Tweak tab octicon color.
* ZenHub: Darken issue popup header.

### Version 1.14.42 (1/16/2016)

* Global: Add table-list background.
* Options: Fix authorized application color.
* Markdown: darker quoted text.
* Twilight: Darker base code color.
* Issues: Fix milestone name hover.

### Version 1.14.41 (1/13/2016)

* Readme: move script to new line.
* Discussions: Update timeline line hack.
* Issues: Fix meta octicons.
* Global: Fix octicon buttons.

### Version 1.14.40 (1/4/2016)

* Wiki: Darken "Edit Mode" dropdown.
* Global: Add missing disabled button styling.
* Twilight theme: Fix overly bright `<pre>` contents.
* Readme: Add link to [GitHub-Dark-Script](https://github.com/StylishThemes/GitHub-Dark-Script).

### Version 1.14.39 (1/1/2016)

* Repo: Fix border of recently pushed branches, fixes [issue #280](https://github.com/StylishThemes/GitHub-Dark/issues/280).

### Version 1.14.38 (1/1/2016)

* ZenHub:
  * More style tweaks.
  * Fix selector.
  * Style sign-in box. Fixes [issue #279](https://github.com/StylishThemes/GitHub-Dark/issues/279).
* Global:
  * Constrict horizontal scrollbar height. See [pull #278](https://github.com/StylishThemes/GitHub-Dark/pull/278); thanks [keith](https://github.com/keith)!
  * Make vertical scrollbar width consistent with horizontal height.
* Pull Requests: Make contributing notice box blue.
* Grunt: Add code-wrap option. See [issue #277](https://github.com/StylishThemes/GitHub-Dark/issues/277).

### Version 1.14.37 (12/31/2015)

* ZenHub: Fix pipeline icon colors.

### Version 1.14.36 (12/27/2015)

* Global: Make scrollbar thumb slightly transparent - allows search result lines to be seen (Chrome).
* Notifications: Fix indicator style.
* Script: Add checkbox focus outline color.
* Themes:
  * Add API highlighting to Twilight.
  * Modified all Jupyter themes to include GitHub API pages.

### Version 1.14.35 (12/21/2015)

* Script:
  * Add focus style for options panel.
  * Update for recent id change.
* Login page: various fixes.
* Readme: Update badges.
* Code:
  * Fix black borders on expanded diff lines.
  * Restore original font stack.
* Repo: Update summary hover color.
* MediaWiki: Apply background-color to the TOC. See [pull #276](https://github.com/StylishThemes/GitHub-Dark/pull/276); thanks [SEAPUNK](https://github.com/SEAPUNK)!
* Markdown:
  * Fix wrapping of code block in lists.
  * Add border to TOC and related tweaks.
  * More TOC tweaks.
* Global: Darken webkit scrollbar corners. See [pull #273](https://github.com/StylishThemes/GitHub-Dark/pull/273); thanks [mmizutani](https://github.com/mmizutani)!

### Version 1.14.34 (12/20/2015) :christmas_tree:

* Octotree: Update style.
* Diff: Update colored diff blocks.
* Repo: Make recently pushed box blue.

### Version 1.14.33 (12/17/2015)

* Diff: Fix edit button.
* Discussions: Fix commit hash hover.
* Readme: Add missing vibrant ink to themes.
* Commit log: Make avatar child background transparent.
* Code: disable code wrap with body.nowrap class.

### Version 1.14.32 (12/13/2015)

* Issues: Fix text color in travis status.
* Global: Darken scrollbars & add hover style. Thanks [@mmizutani](https://github.com/mmizutani)!

### Version 1.14.31 (12/5/2015)

* Organizations:
  * Fix members table background.
  * Tweaks & fixes to owner group popup.
  * More fixes to button and input elements.
* Global: Fix 'generic' label.
* Options: Fix a border in billing.
* Issues: Fix milestone name label.
* Milestones: Fix title hover.
* Wiki:
  * Darken edit icon in sidebar.
  * Fix date and commit color in history.
* Pulse: Tweak summary box hover effect.
* GitHub-Dark: Remove GitHub diff examples from [archived pygments demo](https://stylishthemes.github.io/GitHub-Dark/archived/).

### Version 1.14.30 (11/29/2015)

* Readme: Update screenshot.
* Global:
  * Fix hover color on certain dropdowns.
  * Cleanup some unused selectors.
* Organizations:
  * Fix member management dropdown. See [issue #269](https://github.com/StylishThemes/GitHub-Dark/issues/269).
  * Fix white border.
  * Fix border of dropdowns - Fixes [issue #269](https://github.com/StylishThemes/GitHub-Dark/issues/269).
* Discussions: Fix timeline icons.
* Issues: Restore background for issue list.

### Version 1.14.29 (11/26/2015)

* Frontpage: make pagination button match base color.
* Options:
  * Fix font colors, remove danger gradient.
  * Fix add collaborator form.
* Organizations:
  * Minor fixes to member page.
  * Style "Manage Access" page.
* Gist: Fix meta links hover effect.
* Markdown: Ensure links are always colored correctly. See [issue #268](https://github.com/StylishThemes/GitHub-Dark/issues/268).

### Version 1.14.28 (11/21/2015)

* Frontpage:
  * Style pagination button. Fixes [issue #265](https://github.com/StylishThemes/GitHub-Dark/issues/265).
  * Fix pagination spinner. Fixes [issue #265](https://github.com/StylishThemes/GitHub-Dark/issues/265).
* New repos: Fix repository meta/description.

### Version 1.14.27 (11/18/2015)

* New repos:
  * Style feature panel.
  * Various tweaks.

### Version 1.14.26 (11/17/2015)

* Organizations: Fix secret teams label & tweak colors.
* Add GitHub new tab design styling. See [pull #264](https://github.com/StylishThemes/GitHub-Dark/pull/264); thanks [mkoch227](https://github.com/mkoch227)!
* Build
  * Update dependencies.
  * Add quotes to all data-uri & apply modified perfectionist.

### Version 1.14.25 (11/15/2015)

* Gist
  * Tweak search box color for 'no result'.
  * More search box tweaks.
* Discussion: Fix 'Show outdated diff'.
* Settings: Fixed Leave button. See [pull #258](https://github.com/StylishThemes/GitHub-Dark/pull/258).

### Version 1.14.24 (11/6/2015)

* ZenHub: Style updates & icon changes.

### Version 1.14.23 (10/31/2015)

* ZenHub:
  * Add to do item selector.
  * Add to do sortable styling.
  * Fix "Add a Pipeline" border.
* Readme: Add dev dependencies indicator.
* Commit:
  * Fix "committed for" in author section. See [pull #259](https://github.com/StylishThemes/GitHub-Dark/pull/259); thanks [auscompgeek](https://github.com/auscompgeek)!
  * Darkerize commit meta (Enterprise). See [pull #260](https://github.com/StylishThemes/GitHub-Dark/pull/260); thanks [jucrouzet](https://github.com/jucrouzet)!
* User page: Fix Halloween colors in contribution calendar. See [issue #261](https://github.com/StylishThemes/GitHub-Dark/issues/261).

### Version 1.14.22 (10/19/2015)

* Download: Fix backgrounds.
* Frontpage: Fix jobs promotion text.
* ZenHub: Add todo element & page styling.

### Version 1.14.21 (10/14/2015)

* Files:
  * Adapt to latest class name change.
  * Fix non-anchor user names.
* Build: update dependencies.

### Version 1.14.20 (10/14/2015)

* Files:
  * Clean up and tweak new commit tease.
  * Fix file contributor panel (again).
  * More tweaks to commit tease.

### Version 1.14.19 (10/13/2015)

* File blob:
  * Style tease contributors.
  * Make tease sha & message grey & darken contrib.
  * See [issue #257](https://github.com/StylishThemes/GitHub-Dark/issues/257).

### Version 1.14.18 (10/13/2015)

* Markdown: Invert 'zzz' emoji.
* Repo: style commit teaser. Fixes [issue #257](https://github.com/StylishThemes/GitHub-Dark/issues/257).

### Version 1.14.17 (10/12/2015)

* Markdown:
  * Force transparent background on emojis.
  * Use transparent background on all img tags.

### Version 1.14.16 (10/10/2015)

* Blame: Fix heat colors.
* Gist: Various fixes to own gist list.
* Code: Simplify tab-size selector.
* ZenHub: Add & update styles for pipeline options.

### Version 1.14.15 (9/25/2015)

* Discussions:
  * Fix comment box error message.
  * Style upload callout.
* Code: Add experimental wrapping in discussions.
* Demo:
  * Update to match changed syntax highlight classes. See [issue #256](https://github.com/StylishThemes/GitHub-Dark/issues/256).
  * Darken code expand row.
* User page: Fix contribution calendar highlight.
* Traffic graph: Fix GitHub favicon.

### Version 1.14.14 (9/8/2015)

* Code:
  * Enable experimental wrapping.
  * Ensure all long lines are wrapped.
  * Make sure diff lines don't overflow. See [issue #253](https://github.com/StylishThemes/GitHub-Dark/issues/253).
  * Black box borders on expanded lines. See [issue #253](https://github.com/StylishThemes/GitHub-Dark/issues/253).
* Themes:
  * Fix typo "repitition". See [pull #254](https://github.com/StylishThemes/GitHub-Dark/pull/254); thanks [TheTypoMaster](https://github.com/TheTypoMaster).
  * Override tag styles inside comments. See [issue #255](https://github.com/StylishThemes/GitHub-Dark/issues/255).
* Global: Fix bold colored text.
* Diff:
  * Enable syntax color in changed parts.
  * Color tweaks.
  * Reverted these changes due to readability issues.
* Organizations: Some fixes for migration pages.
* Demo: use protocol relative urls.

### Version 1.14.13 (9/2/2015)

* Diff: Image slider..
* Files: Style new hover highlight.

### Version 1.14.12 (8/22/2015)

* Update support files:
  * Add updated screenshot to readme.
  * Update contributing content.
  * Update `.editorconfig` file.
* Timelines: flat branch backgrounds.
* Global:
  * Flash message (organizational page).
  * Brown warning panels get light brown text.
* Teams:
  * Use base color on mega octicons.
  * Team count styling.
* Migration page: add styling.
* Issues: Fix filter dropdown menu.
* Releases:
  * Darken "Latest Release" label.
  * Fix "Show # other tags" hover style.
* New repo: Fix clone buttons.
* Grunt build: move perfectionist to devDeps, update deps

### Version 1.14.11 (8/19/2015)

* Build:
  * Add perfectionist to build to allow reformatting of selectors (use `grunt clean` to reformat).
  * Reformat CSS to fit 80 columns. Fixes [issue #239](https://github.com/StylishThemes/GitHub-Dark/issues/239).
* Update the timeline line hack.
* Pull requests: fix a white border in teh checks box.
* Discussions: Fix a multicolored header.

### Version 1.14.10 (8/5/2015)

* Readme: Better theme table.
* Discussions: Fix triangle beside avatars.
* Markdown:
  * Make bold text slightly brighter. Fixes [issue #250](https://github.com/StylishThemes/GitHub-Dark/issues/250).
  * Fix bold links.
  * Make sure to not change header colors.
  * Fix overflow on single line code blocks. Fixes [issue #239](https://github.com/StylishThemes/GitHub-Dark/issues/239).
* Guides: Fix links in header.
* Gist: Fix file icon background.
* Branches: Flat footer background.
* Build: include updated build option.

### Version 1.14.9 (7/30/2015)

* Organization:
  * Darken selected tab top border. See [issue #247](https://github.com/StylishThemes/GitHub-Dark/issues/247).
  * Numerous tweaks to the new headers. Fixes [issue #247](https://github.com/StylishThemes/GitHub-Dark/issues/247).
* Diff: Fix GeoJSON diffs. See [issue #242](https://github.com/StylishThemes/GitHub-Dark/issues/242)
* Pull requests: Update branch action class. Fixes [issue #249](https://github.com/StylishThemes/GitHub-Dark/issues/249).

### Version 1.14.8 (7/27/2015)

* Comments: Fix commit SHA.
* Pull requests: Fix various status text colors.
* Gist: search result styling. Fixes [issue #243](https://github.com/StylishThemes/GitHub-Dark/issues/243).
* Notifications: Fix type icon colors. Fixes [issue #246](https://github.com/StylishThemes/GitHub-Dark/issues/246).
* Organization: add organization tab styling. Fixes [issue #247](https://github.com/StylishThemes/GitHub-Dark/issues/247).
* Repo: Branch dropdown selector - make Tags tab text white. Fixes [issue #248](https://github.com/StylishThemes/GitHub-Dark/issues/248).

### Version 1.14.7 (7/26/2015)

* Themes: make invalid code styling more readable.
* Demo: update HTML in diff examples.
* Grunt: fix tab-size string replacement

### Version 1.14.6 (7/26/2015)

* Notifications: correct closed issue icon color. Fixes [issue #245](https://github.com/StylishThemes/GitHub-Dark/issues/245).

### Version 1.14.5 (7/25/2015)

* Graphs:
  * Brighten highlight on contribution graph. Fixes [issue #241](https://github.com/StylishThemes/GitHub-Dark/issues/241).
  * Fix tooltip.
* Pull request:
  * Style new status icons.
  * Fix grey status icons.
  * Fix new checks form.
  * Change sidebar tooltip z-index. See [pull #244](https://github.com/StylishThemes/GitHub-Dark/pull/244) thanks to [40n](https://github.com/40n)!
* Gist
  * Add description & meta link styles. Fixes [issue #243](https://github.com/StylishThemes/GitHub-Dark/issues/243).
  * Fix secret button & gist descriptions.
  * Fix secret label.
  * Fix secret button disabled state.
* ZenHub: add style for new toggle buttons.
* Diff:
  * Color tweaks (darker)
  * More color tweaks, make all line selections yellow.
* Global: Fix misaligned counters in boxes.
* GeoJSON map styling (darken). Fixes [issue #242](https://github.com/StylishThemes/GitHub-Dark/issues/242).
* Maintenance: remove all empty lines.

### Version 1.14.4 (7/20/2015)

* Themes: Fix an issue with backgrounds in notebook renders.
* Pull requests:
 * Fix merge form on Windows.
 * Fix border on pull request checks.

### Version 1.14.3 (7/15/2015)

* Global search: word result highlight for code & users. Fixes [issue #238](https://github.com/StylishThemes/GitHub-Dark/issues/238).
* Build
  * Add font parameter & fix tabs in custom builds.
  * Disable cleancss advanced optimization for themes. Fixes [issue #240](https://github.com/StylishThemes/GitHub-Dark/issues/240).
  * Disable cleancss advanced optimization for userstyle minified file (not currently being used).
* Update "Industrial Mono Clear" theme on userstyles.

### Version 1.14.2 (7/14/2015)

* Change default tab size to `2` (this does not effect the userstyle).
* Diff: Fix table change backgrounds. Fixes [issue #236](https://github.com/StylishThemes/GitHub-Dark/issues/236).
* User page: Fix 'Block User' link.
* Added new theme "Industrial Mono Clear" by [beefmaster](https://github.com/beefmaster).

### Version 1.14.1 (7/12/2015)

* Issues: Fix sidebar tooltip z-index.
* Diff:
 * Fix another line number issue.
 * Fix line number color.
* Gist: Fix line number background on revisions.
* ZenHub: Vote button highlighting.

### Version 1.14.0 (7/3/2015)

* Readme: add links to Octotree & ZenHub.
* Diffs:
  * Darker unchanged stat boxes
  * Few more minor tweaks
  * Fixes for line numbers and highlighted lines.
* File view: Many tweaks to last commit box.
* Global:
  * Fix issue link in commit titles.
  * Fix red text.
  * Clean up and fix dropdown text colors.
* License
  * Use CC-BY-SA-4.0 license.
  * Update package.json.
  * Add LICENSE file.
  * Fixes [issue #235](https://github.com/StylishThemes/GitHub-Dark/issues/235).
* Build: update devDependencies.
* User page: Fix member badge color.

### Version 1.13.5 (6/22/2015)

* ZenHub
  * Add missing `!important` flag.
  * Burndown style updates.
  * Fix burndown chart styling.
* Milestones: expand link style.
* Top menu (create new & profile) hover styling.

### Version 1.13.4 (6/20/2015)

* Code: add custom hover color over diff lines.
* ZenHub: style updates.

### Version 1.13.3 (6/13/2015)

* Repo View: Fix branch action icons.
* Sidebar: Hide icons when loader is shown.
* Global:
  * Dropdown menu tweaks.
  * Make dropdown shadow a bit more apparent.

### Version 1.13.2 (5/31/2015)

* Fix pull request icon color.
* Issues: fix a white border.

### Version 1.13.1 (5/21/2015)

* Themes:
  * Fix css error.
  * Update min files.
* Options:
  * Remove gradient from dashboard notice.
  * Tweak a few text colors.
  * Fix payment tab.
  * Tweak coupon form.
* Global: Fix clone input test color.

### Version 1.13.0 (5/15/2015)

* Add Jupyter notebook support
  * Style fixes
  * Use same shade colors for I/O labels
  * Fix inline code blocks
  * Fix background color of graphs (using a filter invert style, so the original colors will not be seen).
  * Add syntax highlighting (pygments) - see ["Available Syntax Highlight Themes"](https://github.com/StylishThemes/GitHub-Dark#available-syntax-highlighting-themes) to see which themes are supported.
* File View: Fix delete button hover.
* Global:
  * Update filter rules.
  * Fix "Search GitHub" focus box shadow.
  * Various tweaks.
* Organizations: Fix team names.
* Gist: Fix comment box action hover.
* ZenHub: Add burndown page styling.
* Status page: use high-res spinner.
* Markdown: Fix links in code tags.

### Version 1.12.8 (5/8/2015)

* ZenHub: give card content some contrast.
* Discussions
  * Fix inline comment form.
  * Update hack for the timeline line.
* Renderers: add styling to jupyter pages. See [issue #230](https://github.com/StylishThemes/GitHub-Dark/issues/230).
* Gist: add search results styling. Fixes [issue #231](https://github.com/StylishThemes/GitHub-Dark/issues/231).
* Fix typo in class name for yellow flash message. Thanks [roblabla](https://github.com/roblabla)! [pull #232](https://github.com/StylishThemes/GitHub-Dark/pull/232).

### Version 1.12.7 (5/5/2015)

* Various tweaks to code blocks in markdown.
* More tweaks to code block backgrounds.
* Sticky sidebar
  * Add `position: sticky` (only works in Firefox at the moment).
  * Add z-index.
  * Applied to repo, blog & gists.
* Organizations: fix team member ellipsis.

### Version 1.12.6 (4/26/2015)

* Discussion: Fix merge PR form.
* Themes: Add `!important` to chaos theme. Fixes [issue #](https://github.com/StylishThemes/GitHub-Dark/issues/229).

### Version 1.12.5 (4/23/2015)

* Markdown: Fix new `<a>` tags in content.
* Fix some more gist buttons and 2-factor-auth page.
* Code: Fix default text colors in some cases. Fixes [issue #228](https://github.com/StylishThemes/GitHub-Dark/issues/228).

### Version 1.12.4 (4/18/2015)

* Global:
  * Unify rule color.
  * Add background attachment fixed. Fixes [issue #226](https://github.com/StylishThemes/GitHub-Dark/issues/226).
* Labels: fix editor background style & add box shadow.

### Version 1.12.3 (4/15/2015)

* Organizations:
  * Fix admin member label.
  * Fix org title.
* Network graph: minor fixes to keyboard shortcuts.
* Gists: Fix some gist buttons that didn't receive styles. Fixes [issue #225](https://github.com/StylishThemes/GitHub-Dark/issues/225).

### Version 1.12.2 (4/8/2015)

* Fix inline code in frontpage feed. Fixes [issue #223](https://github.com/StylishThemes/GitHub-Dark/issues/223).
* Gist: Fix comment actions.
* Options: Fix inactive ssh keys color.
* Issues:
  * Colored unread issue indicator.
  * Tweak label text colors.
* Global: Slightly brighter hover highlights.
* Add missing selector on Repositories page. Thanks [iJunkie22](https://github.com/iJunkie22) ([pull request #224](https://github.com/StylishThemes/GitHub-Dark/pull/224))!

### Version 1.12.1 (4/3/2015)

* Image preview: remove double border.
* File history: fix breadcrumb color.
* Global: Remove box shadow from keyboard shortcuts.
* File finder: Remove input styles.
* Gist: Fix delete gist button.
* Discussions: Fix speech bubble arrow colors.
* Darkened the 'private' label in the repo list ([pull #222](https://github.com/StylishThemes/GitHub-Dark/pull/222)); thanks [EvanDarwin](https://github.com/EvanDarwin)!

### Version 1.12.0 (3/26/2015)

* Global
  * Fix disabled buttons.
  * Update header dropdown arrow hover.
  * Remove a lot of gradients! See [issue #221](https://github.com/StylishThemes/GitHub-Dark/issues/221).
  * More gradient work & related things.
  * Graph fixes.
  * Border color fixes.
  * Style tweaks out-the-whazoo!
* Issues:
  * Table header and hover highlight more closely match GH's colors.
  * Fix pagination.
  * Fix new comment header.
* Milestones: Date selector tweaks.
* Front page: Tweak 'More' link.

### Version 1.11.24 (3/21/2015)

* Commits:
  * Remove box shadow from avatar childs.
  * Fix 'Browse Files' button.
* Issues:
  * Fix comment header mail icon & color.
  * Fix assign self sidebar link.
  * Fix comment icons in issue list.
  * Remove box shadow from inline labels.
* Global:
  * Fix outline buttons.
  * Remove remaining cases of `.button`.
* Gist: Fix buttons by re-adding `.button` [#220](https://github.com/StylishThemes/GitHub-Dark/issues/220).
* Pull request: Add padding to bottom info box.

### Version 1.11.23 (3/20/2015)

* Global:
  * Buttons tweaks galore!
  * Fix octicon buttons.
* Issues:
  * Fix comment box header, fixes [issue #219](https://github.com/StylishThemes/GitHub-Dark/issues/219).
  * Simplify header button styling.
* ZenHub: styling tweaks.
* Octotree:
  * Button tweaks.
  * The save option button was not styled on purpose. Simply adding a "btn" class name would style it ([pull request submitted](https://github.com/buunguyen/octotree/pull/162)).

### Version 1.11.22 (3/19/2015)

* Repo:
  * '(+) Create new file here' styling.
  * Use correct class for '+'.
  * Fix language bar bottom border.
* Buttons: update button styles.
* Remove Opera vendor prefix.
* Organizations:
  * Fix up invite page.
  * Fix teams notice.
* Help: Fix version dropdown in header.
* Branches: Fix disabled branch delete icon.
* Breadcrumb: file name styling.
* Diff: Fix non-expandable expander hover.

### Version 1.11.21 (3/17/2015) :four_leaf_clover:

* Labels: Tweak text colors, fix labels on pull request overview.
* Add Monaco to font stack.
* Global:
  * Move Monaco before Consolas.
  * Fix breadcrumb color.
* Branches: Fix border on multiple recently touched branches.
* Twilight: Remove bold from JS regexes.

### Version 1.11.20 (3/5/2015)

* Global: style raw urls - see [issue #214](https://github.com/StylishThemes/GitHub-Dark/issues/214).
* File:
  * Add csv/tsv table formatting.
  * Fix csv header color.
* Help: Fix search bottom border.
* Repo: Use filters on language colors - see [issue #68](https://github.com/StylishThemes/GitHub-Dark/issues/68).

### Version 1.11.19 (2/22/2015)

* Blame: heat map update
* Help
  * Lots of tweaks & fixes
  * Fix start page title
* Removed unnecessary margin/paddings
* Releases: Fix some borders
* Diff
  * Fix cutoff message
  * Fix warning flash

### Version 1.11.18 (2/17/2015)

* Discussions
  * Slightly brighter toggle buttons.
  * Honor tab size preference in inline diffs.
  * Slightly darken commit messages.
  * Include conversation tab in fixes.
  * Update label styling.
* Frontpage
  * Update protip.
  * Fix 'show more repos' link.
* Tree browser hover icon styling.
* Branch comparison: various fixes.
* Issues: Fix label styling. Fixes [issue #208](https://github.com/StylishThemes/GitHub-Dark/issues/208).
* Branches: Fix pending travis icon.
* Global: Tweak border colors, merge some selector groups.
* Wiki: Add background for custom sidebar.
* Repo: Fix branch selector color.
* Diff:
  * Fix file header
  * Fix disabled buttons in file header.
* File: More fixes for new headers.
* Gist: Fix header.

### Version 1.11.17 (2/12/2015)

* Add custom code fonts. Fixes [issue #210](https://github.com/StylishThemes/GitHub-Dark/issues/210).
* Markdown:
  * Fix padding on `tt` elements.
  * Fix nested code tags in `a` tags. Fixes [issue #209](https://github.com/StylishThemes/GitHub-Dark/issues/209).
  * Fix underline on hover on things nested inside links.
* Discussions:
  * Fix yellow travis status triangle.
  * Better background for speech triangle.
  * Better background for own speech triangle.
* Issues:
  * Update travis checkmark success & failure.
  * Update travis icon for error.

### Version 1.11.16 (2/8/2015)

* Gist: fix row highlight background.
* Move _custom-theme-template.css file.
* Developer: Fix Octocat icons.
* Frontpage: fix broadcast close button.
* Diff:
  * Fix image swipe handles.
  * Fix onion diff slider, fix iframe boarder radii.
* OAuth page: Fix organization access box.

### Version 1.11.15 (1/30/2015)

* Markdown
  * Remove extra line on inline code boxes.
  * Experiment with inline code block.
  * Remove vertical padding on inline code.
* Search: Fix code search result highlight.
* Organizations:
  * Fix emphasized text.
  * Fix "x" links.
* Readme: Rename to ".md".

### Version 1.11.14 (1/23/2015)

* Global: Unify branch tags.
* ZenHub: vote button style applied to proper element.
* Settings: Tweak 2-factor-auth page.
* Wiki: Remove semi-transparent background.
* Homepage (logged out) megaicon styling.
* Rendering: remove marker background from geojson maps.
* Markdown: Don't add padding to 'big' code blocks.
* Keyboard shortcuts popup (press ?): darken box shadow.
* Labels:
  * Optimize selector. Fixes [issue #208](https://github.com/StylishThemes/GitHub-Dark/issues/208).
  * Back slashes not needed in selector.
* Issues: style unread issues indicator.
* User page: Fix a border color.

### Version 1.11.13 (1/18/2015)

* Repo list: Participation graph changed from canvas to svg.
* Pull requests: Remove background on branch message
* Global: Search fixes & tweak text colors
* ZebHub
  * Update vote & upload target styling
  * Style dragged issue placeholder.

### Version 1.11.12 (1/13/2015)

* Readme:
  * Add link to Safari Stylish extension.
  * Remove note about unavailable themes.
* Wiki editor: Fix a few white highlights.
* Fullscreen editor: Remove box shadows and fix icons.
* Add [ZenHub](https://www.zenhub.io/) styling.
* Fix background colors for GitHub enterprise. Fixes [issue #205](https://github.com/StylishThemes/GitHub-Dark/issues/205); thanks [chimericdream](https://github.com/chimericdream)!

### Version 1.11.11 (1/10/2015)

* Pull request:
  * Fix range editor background
  * Fix build status details box
* Merge dark borders to `#383838`, tweak build status
* Add documentation on how to [manually install this style](https://github.com/StylishThemes/GitHub-Dark/wiki/Install). Fixes [issue #204](https://github.com/StylishThemes/GitHub-Dark/issues/204).

### Version 1.11.10 (1/3/2015)

* Releases:
  * Fix big expander dots and tag dates
  * Fix tag reference links
* Fix commit hash links in markdown
* Discussions: Fix travis status bubble border and icon background
* Help: Fix search box icon

### Version 1.11.9 (12/31/2014)

* Theme: Fix Twilight markdown heading text color
* Diff: Remove forced border from suppressed diff
* Organization: Add invitation banner styling
* Notifications: Selected notification item styling color matches base color

### Version 1.11.8 (12/22/2014)

* Contrib calendar
  * Highlighted selected dates
  * Fix & shorten styles
* Readme
  * Fix grammatical error
  * Add tag badge
  * Update screenshot

### Version 1.11.7 (12/17/2014)

* Diffs: Change tab-size to user preference.
* Contribution calendar & heat map colors now use the base color.
* :christmas_tree: And Happy Holidays! :christmas_tree:

### Version 1.11.6 (12/5/2014)

* Themes
  * Readme updated to show fully supported themes.
  * All partially supported themes are now fully supported.
  * Again, the colors are not a perfect match, and surely specific language styles will still need some tweaks to look better.
* Developer
  * Style blue info boxes
  * Add json syntax styling to make the colors less harsh (temporary fix until GitHub updates the syntax highlighter in that subdomain)
* Pull requests:
  * Tweak Travis status, merge some styles for #222
  * Style "Add more commits..." block ([ref](https://github.com/StylishThemes/GitHub-Dark/pull/200))
* Issues
  * Fix assignee dropdown background
  * Fix inline comment color
* Gist: Fix diff line counters
* Releases: Fix upload file box

### Version 1.11.5 (11/28/2014)

* Readme: fix plaintext readme background.
* Settings: fix delete buttons.
* Organizations:
  * Lots of tweaks/fixes.
  * Fix members tables.
* Global: fix header logo hover.
* Themes:
  * Twilight - fix java variables & ruby regex highlighting.
  * Tomorrow Night, Tomorrow Night Blue, Tomorrow Night Bright & Tomorrow Night Eighties themes now fully supported.
  * Monokai theme now fully supported.
  * Idle Fingers theme now fully supported.
  * Pastel on Dark theme now fully supported.

### Version 1.11.4 (11/24/2014)

* Themes:
  * Update custom theme template
  * Add default twilight syntax code highlighting to all partially supported themes
  * Updated demo/readme to indicate which themes are partially supported
* Diff: fix line number color & highlights
* Gist: fix "View gist" button
* Developer: Few tweaks/fixes

### Version 1.11.3 (11/21/2014)

* Global:
  * Fix ellipsis button.
  * Match all inline code blocks with the theme, using a split selector group.
* Themes:
  * Lots of adjustments made to Twilight & Solarized Dark themes as the syntax highlighting systems changed slightly. See [issue #197](https://github.com/StylishThemes/GitHub-Dark/issues/197).
  * Removed most pygments references from this repo as GitHub no longer uses it, except maybe some in Enterprise.
  * We will start work on other syntax themes once things have stablized.
* Repo view: Slightly darker summaries.
* Code:
  * Remove overriding background color styling.
  * Diff: fix text coloring of new/deleted content.
  * In issue code now has a very slight border.
  * Fix hover highlight in code blocks.
* Ace editor:
  * Fix find highlight.
  * Move some styles out of the theme file.
* Explore: Fix showcase borders.
* File tree: Fix up navigation hover.
* Readme:
  * Flat buttons.
  * Change demo link to updated version.
* OAuth page: lots of tweaks/fixes.
* Gists:
  * Fix diff background.
  * Diff expanded code background will match (slightly darker) selected theme.
* Markdown:
  * Fix code in unhighlighted inline code.
  * Tweak inline code blocks.
* Enterprise:
  * Fix background colors on files & diffs.
  * Fix background colors on code blocks in markdown.
  * Thanks [chimericdream](https://github.com/chimericdream) for contributing!

### Version 1.11.2 (11/15/2014)

* Themes
  * Add full Twilight theme syntax highlighting support
  * Add full Solarized Dark theme syntax highlighting support
  * Removed unused pygments selectors (pygments selectors still remain in Gists, but GitHub will remove them soon)
  * Renamed `ace-themes` directory to `src` as source files will contain a combination of syntax highlighting types.
  * Add an empty template containing the new syntax highlighter selectors, with comments.
  * Please note that due to the differences in how the syntax highlighter formats the HTML, there will be differences in the new syntax highlighting styles when compared to pygments - there is no way around it!
* Demo
  * Moved pygments demo file into archived folder - it still works with pygments only themes and can be accessed [from here](http://stylishthemes.github.io/GitHub-Dark/archived/).
  * Modified demo to load in the new format themes
  * The select contains all themes with syntax highlighting for Ace editor themes
  * Not all syntax highlighting themes are supported for code views! So far only Twilight & Solarized Dark themes are fully supported.
* Gist: Fix code view hover highlight

### Version 1.11.1 (11/13/2014)

* Userstyles has increased its size limit to 200k!
  * Language colors: removed and restored to get it under 100k
  * Shadow: text & box shadow selectors modified then restored.
* Diffs: #181818 background.

### Version 1.11.0 (11/12/2014)

* Themes
  * Archived pygments themes as GitHub is no longer using Pygments.
  * Add 19 dark Ace editor themes. Thanks [ThePenultimateOne](https://github.com/ThePenultimateOne)!
  * Set Twilight as default.
* Build:
  * Preserve version number & agent sheet comments when minifying.
  * Update grunt to only build ace themes.
* Branches: Fix branch diff meter.
* Ace Editor: Add, but later reverted update to background & keyword style in lieu of adding Ace theme support. See [issue #196](https://github.com/StylishThemes/GitHub-Dark/issues/196).
* Filter lists: Fix count color on selected item.

### Version 1.10.6 (11/8/2014)

* Themes
  * Added missing style to all theme files. Fixes [issue #195](https://github.com/StylishThemes/GitHub-Dark/issues/195).
  * Added grunt theme build to minify CSS & made comments permanent.
  * Added 15 (dark only) themes from https://github.com/idleberg/base16-pygments.
* Repo: Modify .editorconfig to set a root & only apply to CSS.

### Version 1.10.5 (11/6/2014)

* Blame: darken line numbers cell.
* Diff: Fix expander colors.
* Editor: Add trasnparency to top. Fixes [issue #193](https://github.com/StylishThemes/GitHub-Dark/issues/193).
* Profile: Side menu headers & selected indicator style.
* Popup: Dark popup footer style.
* Global: Remove side menu selected border styling.
* Image preview: Add dark grid background to all images.
* Markdown: Slightly brighter horizontal rule.
* Gist: Fix file icon.
* Add .editorconfig file.

### Version 1.10.4 (10/29/2014)

* Side navigation: add back sunken-menu-contents selector for gist pages. See [issue #191](https://github.com/StylishThemes/GitHub-Dark/issues/191)

### Version 1.10.3 (10/29/2014)

* Global:
  * Fix clipboard button color
  * Revert removing `<a>` style
  * Try a flat header
  * Add slight box-shadow to selected input elements
* Notifications: Fix filter colors
* New issue: make form background colors consistent. Fixes [issue #190](https://github.com/StylishThemes/GitHub-Dark/issues/190).
* Commits: fix bottom border on commit-groups
* Gist: fix background on gist file.
* Side navigation, update styling. Fixes [issue #191](https://github.com/StylishThemes/GitHub-Dark/issues/191).

### Version 1.10.2 (10/25/2014)

* Repo view: remove breadcrumb background
* Global: Change button hovers to grey, fix mute icons
* Issues: Fix pagination buttons
* Pull requests: Fix repo color in title
* Commit: Improve browse button
* Commit log: Improve outlined buttons a lot

### Version 1.10.1 (10/16/2014)

* Loading icon:
  * Optimized svg, removed white spaces updated encoding.
  * Improved path symmetry.
  * See [issue #166](https://github.com/StylishThemes/GitHub-Dark/issues/166).
* Fixed progress barf
* Commits: Remove inline comment border
* Base color: change `background` to `background-color` to correctly minify the CSS ([ref](https://github.com/jakubpawlowicz/clean-css/issues/369))
* User page: Restore stat count color
* Issue search: Various fixes.

### Version 1.10.0 (10/11/2014)

* Add Firefox Mobile styles
  * Fixes [issue #185](https://github.com/StylishThemes/GitHub-Dark/issues/185)
  * Add link to Firefox Mobile in readme
* Settings: fix sidebar
* Contributor popup: Fix user color
* Releases: Fix tag color
* Images:
  * preview: Update borders
  * preview: Add darker background. Fixes [issue #186](https://github.com/StylishThemes/GitHub-Dark/issues/186)
  * Rendering: Tweak borders & background
* ProTip: Darken code & linked code

### Version 1.9.3 (10/4/2014)

* Fork: fix background fork target box.
* Notifications: Fix PR icon color and age text.
* Global:
  * Make green panels more readable.
  * Tweak green colors.
  * Replace some yellow styles with brown. Fixes [issue #184](https://github.com/StylishThemes/GitHub-Dark/issues/184).
  * Add missing important flag
  * Fix alert (blue tips) text & link colors to make them more readable.
* Code view: Make linked highlight more visible.
* Main repo page: fix recently pushed branches notification
* Compare: Match button text color to links
* Fix readme & comment unstyled links

### Version 1.9.2 (10/2/2014)

* Fullscreen editor: Remove border.
* Auth form: Various improvements.
* Gist:
  * Fix comment field border.
  * Fix comment form preview tab.
* Notifications: read notifications are dimmer. Fixes [issue #183](https://github.com/StylishThemes/GitHub-Dark/issues/183).
* Organization page: various tweaks.
* Blame:
  * Fix line number background.
  * Fix highlight and author text color.
* Commit log: Fix child avatar border.
* Discussions: fix expander colors.

### Version 1.9.1 (9/27/2014)

* Readme: Adding back star/fork badges.
* Pull request:
  * Add unknown Travis build status yellow border.
  * Tweak inline comment boxes.
* User page: update styling for contribution counters.
* Discussions: Fix 'assign self' link.
* Inline default tile background. Fixes [issues #166](https://github.com/StylishThemes/GitHub-Dark/issues/166).
* Notifications: Fix icon and header colors.
* Gist:
  * Fix dropdown menus.
  * Fix image backgrounds.
* Diffs: Fix inline comments border.

### Version 1.9.0 (9/21/2014)

* Add a grunt build process. See the [Build wiki page](https://github.com/StylishThemes/GitHub-Dark/wiki/Build) for more information.
* Updated dependencies
* Fix organization page: Fix selected plan
* Commit compare: Fix branch tags & backgrounds
* Inline code: Restore background to
* Branches: Fix state label color

### Version 1.8.41 (9/18/2014)

* Developer: numbered list border
* Code: fix blog code & add prefix code selectors to syntax highlighting themes

### Version 1.8.40 (9/18/2014)

* Dev pages: fix code styling
* Commit page: add style to button text "x changed files"
* Code highlighting: force dark red background on syntax highlighting errors
* Octotree support added. See [issue #180](https://github.com/StylishThemes/GitHub-Dark/issues/180)
* File view: match folder icons to base color
* Remove build & unused files
* Update package.json
* Update screenshots

### Version 1.8.39 (9/18/2014)

* API pages: fix some boxes
* Readme: remove svg buttons until caching is resolved
* New repo page: lots of fixes
* Issues:
  * Improve pagination buttons
  * Fix pending travis icons
* Pull requests: fix composer form

### Version 1.8.38 (9/12/2014)

* Removed svg namespace. Fixes [issue #177](https://github.com/StylishThemes/GitHub-Dark/issues/177).

### Version 1.8.37 (9/12/2014)

* Developer
  * Inline code: fix style on developer.github.com
  * fix header links
  * Move table styling to header cells instead of entire table ([example](https://developer.github.com/webhooks/#ping-event-payload))
* Wiki
  * Update wiki documentation images
  * Make "Add a custom..." background semi-transparent
  * Added new [emoji reference page](https://github.com/StylishThemes/GitHub-Dark/wiki/Emoji)
* Code
  * Fix expand button hover color
  * Fix background for help.github.com articles
* Advanced search: Fix search box & borders
* Issues: Fix label text color
* Notifications: Color pull request icon again. See [issue #175](https://github.com/StylishThemes/GitHub-Dark/issues/175)
* Prose diffs: Fix backgrounds, diff borders
* Settings > GitHub pages: site published at box styling
* Diffs: FIx deletion line numbers
* Markdown: invert a few missing emoji
* Main page: protip panel styling
* Discussions: Color help icon
* Compare page: Update styles
* User page: Tweak borders, add dev program border
* Commit: Better matching browse button

### Version 1.8.36 (9/5/2014)

* User page:
  * Style new ProTip using flat blue background
  * Update contribution calendar selectors
* Blog: Change feedback background color

### Version 1.8.35 (9/3/2014)

* Global
  * Made semi-transparent backgrounds slightly darker
  * Remove font-size hacks
  * Remove three url() images
* Private repo: Alter background color
* Branches: Fix "More branches" button
* Markdown: Fix plaintext readmes
* Diffs: Fix empty cells for split diffs. Fixes [issue #170](https://github.com/StylishThemes/GitHub-Dark/issues/170)

### Version 1.8.34 (8/31/2014)

* Wiki: Fix history table
* Repo: Fix blank repo icon
* User page: Fix boxes & repo list colors
* Private repos: fixing repo item color
* Branches: Restyle branch labels
* Pulse: dark empty progress bar background
* Markdown: remove background & tweak a few colors
* Spinners
  * Add SVG SMIL animated octocat spinners. Fixes [issue #164](https://github.com/StylishThemes/GitHub-Dark/issues/164)
  * Graphs: fix loading spinners
  * Add background spinners
* Traffic
  * Remove SVG path adjoining class. Fixes [issue #165](https://github.com/StylishThemes/GitHub-Dark/issues/165)
  * Restore path color
  * Add back axis coloring
* Developer: Darken stripe so octicons are visible
* Gist: Add dark background for readme.

### Version 1.8.33 (8/25/2014)

* Notifications: Remove background from avatar stacks
* Code
  * Update class for line numbers & code lines
  * Update to latest class changes for diffs
  * Update selector for expanded code parts
* Wiki editor: Fix a white border
* Graphs: Fix background behind boxes

### Version 1.8.32 (8/23/2014)

* Global
  * Add missing dark emoji invert
  * Change selection back to base color
* Themes
  * Add selector change to all theme styles ([ref](https://github.com/StylishThemes/GitHub-Dark/commit/92ef1cda64ce9806eda6ef5ecfad4851cdffda5f))
  * Add [Dracula](https://github.com/zenorocha/dracula-theme) syntax highlighting theme.
  * Add [Darcula](https://github.com/alem0lars/vim-colorscheme-darcula) syntax highlighting theme.
  * Updated [syntax highlighting demo](http://stylishthemes.github.io/GitHub-Dark/) with new themes.
* Diffs:
  * Fix background on expanded code
  * Fix diff files inside issues
* Issues:
  * Fade out issues with no comments
  * Kill off a white border when creating issues
* Audit log
  * Style search clear. See [issue #163](https://github.com/StylishThemes/GitHub-Dark/issues/163)
  * Darken map colors & fix filter hover colors
  * Darken map tooltip

### Version 1.8.31 (8/22/2014)

* Global:
  * Unify box header border
  * Move all #111 styles to #222
  * Make inline code background brighter
  * Tweak search scope field
  * Tweak footer logo
  * Fix tip code background
  * Fix keyboard shortcuts
  * Change input & button borders to #444
  * Fix SHA borders
  * Style disabled checkboxes too
* Readme:
  * Add star/fork buttons
  * Move buttons besides name
* Diffs
  * Let theme background work on diffs
  * Fix new line comment icons
* Repo view:
  * Fix language summary & box borders
  * Tweak social counter border
* Markdown:
  * Use #282828 for all inline code blocks
  * Slightly darker inline code blocks
* Search box: fix scope badge color
* Frontpage: Minor tweaks
* Audit log:
  * Various fixes
  * Fix border on organization page
* Options:
  * Fix borders/text in billing section
  * Fix API token scope colors
* Help page: Fix inline code, tables, search form
* Branches
  * Fix compare button
  * Remove ugly bold font on the infobar
* User profiles: Fix stat count color and hover
* Pulse: Update text & borders
* Explore page: Fix grid border
* Header: Tweaks for new notification icon
* Code: Update line number highlighting from location hash

### Version 1.8.30 (8/16/2014)

* Global:
  * Tweak text selection for Chrome once more
  * Slightly darker text color
  * Make selected buttons more noticeable
  * Merge #1b1b1b and #181818 background categories
* Markdown:
  * Fix horizontal rule color
  * Simpler styling rules, fix <tt> color
  * Fix quotes, remove unnecessary styles
* Discussions:
  * Fix SHAs
  * Fix referenced issue hover
  * Lots of minor tweaks
  * Tweaks to header colors, color own header
  * Fix timeline commit icons
* Frontpage: Unify icon and time color on events
* Branches: Fix PR button on 'Recently pushed branches'
* Organization:
  * invite member autocomplete results
  * Organization: select team for invited member page
* Issues: make new issue button green again
* Wiki: semi-transparent body & darken sidebar
* Blog:
  * Fix text color
  * Add a bit of padding to blog posts
* Commits:
  * fixing issue with commit-line colors
  * Adapt to recent class renames, fix SHAs
  * More fixes to class selectors
  * Fix SHA colors
  * Fix comment header SHA
* New project page: Minor tweaks
* Pages Themes:
  * Exclude pages preview from being styled #161
  * Fix preview and style the page, fix #161
* Network tree:
  * Remove obsolete Images, fixes #162
  * Remove network images from directory.
* Gist/Ace Editor
  * Tweak row highlight and selection
  * Lots of tweaks, including Ace. Fix #160
  * gutter fix for #160.
  * Fix logout button
  * Ace: Fix word highlight
* Gollum Editor: Style help
* 3D renders
  * Style bottom bar
  * Fix border between modes

### Version 1.8.29 (8/9/2014)

* Code view: Slightly brighten line numbers
* Global: Change selection color to grey

### Version 1.8.28 (8/9/2014)

* Code view:
  * Fix plaintext color
  * Update line number color & line number highlighting. Fixes [issue #158](https://github.com/StylishThemes/GitHub-Dark/issues/158)
  * Change tab size to 4 when installing by hand. Fixes [issue #159](https://github.com/StylishThemes/GitHub-Dark/issues/159)
  * Fix inline comment form
* Ace Editor:
  * Fix active row highlight
  * Lots of tweaks
* Global: Tweak borders on form elements
* Header: Simplify styling rules

### Version 1.8.27 (8/6/2014)

* Markdown: Fix bold text inside links
* Options: Fix plans table
* Commits: Tweak shadow for committer avatars
* Global: Fix borders of modal dialogs
* File view: Fix header buttons
* Issues: Fix label editor background
* Developer pages: Various fixes
* Code: Add new diff class names. Fixes [issue #158](https://github.com/StylishThemes/GitHub-Dark/issues/158)

### Version 1.8.26 (7/30/2014)

* Commits:
  * Vertical timeline styling
  * Lots of tweaks for the new design
* Tree browser: restore navigation focus higlight
* Header: Fix signout button hover
* File view:
  * Fix button hover
  * Fix code block padding and backgrounds, #154
* Discussions: Fix mentions colors to be in line with the default theme
* Issues:
  * Update for new timeline entries, #155
  * Over 9000 Changes. #155
  * Fix label color editor
  * Fix label icons, removed global octicon style
  * Another attempt at label text color
  * Fix label selector
  * Fix travis error icons
* Dropdown menus:
  * Selected check mark is now visible. Fixes #156
  * Menu action icons now always visible. Fixes #156
* Markdown:
  * Invert copyright emoji
  * Fix copyright emoji background
* Milestones: Restyle date picker
* Blog: Minor fixes to text/icon colors
* Traffic Stats: Fix tables
* Notifications: Unify table lists, fix hover highlight
* Organizatons: Fix a border
* Tags: Fix a few link colors

### Version 1.8.25 (7/19/2014)

* Code Editor: More padding tweaks
* News feed: Add padding so top entry icons doesn't get cut off
* Alert: fix brown panel text color
* Text color:
  * fix dark text against dark background
  * fix bootcamp conflict
* Dashboard: fix notice subtitle color
* Version 2
  * Fix whitespace error
  * Convert indents to spaces per guidelines
  * Minor whitespace/bracket cleanup
  * Fix 500 error page text

### Version 1.8.24 (7/6/2014)

* Teams:
  * Update styles. Fixes [issue #152](https://github.com/StylishThemes/GitHub-Dark/issues/152).
  * Fix number hover color.
* Discussions: Tweak sidebar text color
* Diffs: fix icon color & line borders in TOCs
* Main site: Fix GitHub logo while logged out
* Code:
  * Adjust margin/padding to fix [issue #153](https://github.com/StylishThemes/GitHub-Dark/issues/153).
  * Gist: allow theme background color to fill code area.
  * Remove extra padding from top.

### Version 1.8.23 (6/29/2014)

* Gist:
  * Replace logo image & brighten
  * Style header link hover color ("All Gists")
* ACE Editor: Darken indent guides
* File view: Style truncation info
* Firefox: Fix SVG badges by not styling SVG text inside an `<img>`
* Code
  * Darken highlighted row so it doesn't match the background of any syntax theme
  * Diff styling updated to override diff styles set by the syntax highlighting themes
  * The biggest effect is modifing Gist diffs. Fixes [issue #151](https://github.com/StylishThemes/GitHub-Dark/issues/151).
  * Updated the [syntax highlighting demo](http://stylishthemes.github.io/GitHub-Dark/) to include samples of commit &amp; gist diffs.

### Version 1.8.22 (6/27/2014)

* Guides:
  * Flow diagram missing style, small icons still flash. See [issue #150](https://github.com/StylishThemes/GitHub-Dark/issues/150)
  * Invert poll iframes. Fixes [issue #150](https://github.com/StylishThemes/GitHub-Dark/issues/150)
* Discussions: style new PR revert buttons
* Branches: update to recent class swap by GitHub
* Settings: webhook failure icon & GUID block styling
* Gist: Temporary fix added &amp; removed to fix code line spacing

### Version 1.8.21 (6/21/2014)

* Overall
  * Remove background &amp; border styling from dropdown arrow. Fixes [issue #148](https://github.com/StylishThemes/GitHub-Dark/issues/148)
  * Index boxes: Remove slight inner shadow
* Readme: update raw url.
* Main page: Fix rss link color
* Wiki: Style 'Add footer' button
* Branches page:
  * Lots of fixes for new design. Fixes [issue #149](https://github.com/StylishThemes/GitHub-Dark/issues/149)
  * Fix loading overlay
* Organization page: Various fixes to backgrounds &amp; borders
* Team: Various fixes
* Markdown/Discussions: Remove red color/background on strikethrough text
* Markdown: Brighten hover link color
* Discussions: Fix active tab border color
* Repo page: Fix selected item menu border
* Guides:
  * Various fixes all around
  * Added flow diagram styling. Fixes part of [issue #150](https://github.com/StylishThemes/GitHub-Dark/issues/150)
* Gist
  * Fix new sidebar coloring
  * Fix gist type label border
  * Revision view: fix top line of code styling
  * Revision view: restore negative left margin in code
* GitHub-Dark v2 miscellaneous updates

### Version 1.8.20 (6/13/2014)

* Use bright text:
  * Dropdown warning
  * Alerts
  * Page notice
* Discussions
  * Fix lock link color
  * Fix reply box link hover colors
  * Improve emoji suggestion list
* Improve table in repo finder, fix keyboard shortcut color
* Demo
  * load jQuery using a protocol-relative url. Fixes [issue #146](https://github.com/StylishThemes/GitHub-Dark/issues/146).
  * Fix body &amp; code font to match GitHub
* Explore page: Fix stats colors
* GitHub-Dark v2 alpha experiment added

### Version 1.8.19 (6/5/2014)

* Tooltip: use bright text
* PSD view: darken background of iframe

### Version 1.8.18 (6/1/2014)

* Frontpage:
  * Fix selected tab
  * Fix tab colors
* Gist: Fix file name box
* Search: Brigther language stat bars
* Network graph: Fix background

### Version 1.8.17 (5/26/2014)

* Ace editor: Fix text color &amp; styled the selection background
* Use page: remove useless border on contribution stats
* Badges: fix contrasty number of repos badge
* Info tip: use bright text color

### Version 1.8.16 (5/10/2014)

* Remove outdated raw subdomain from site regex. Fixes [issue #143](https://github.com/StylishThemes/GitHub-Dark/issues/143).
* Wiki: Edit link tweaks
* Global: Darker heading borders

### Version 1.8.15 (5/3/2014)

* Main repo page:
  * Darken file box borders
  * Branch info bar fixes
* New repo page: Fix a few text colors
* Gists: style gist not found page text
* Organization page:
  * Fix link colors & dropdown menu
  * More dropdown fixes
* New issue:
  * Darken border
  * Fix text color of info box
* Trending repos: fix language color
* Discussions
  * Various fixes; remove 2 color definitions
  * Update line length hack. See [issue #136](https://github.com/StylishThemes/GitHub-Dark/issues/136).
* Ace (file) editor:
  * Darken active line style. Fixes [issue #140](https://github.com/StylishThemes/GitHub-Dark/issues/140).
  * Remove arrow hover shadow
* Wiki pages:
  * Remove sidebar, footer & editor background color. Fixes [issue #141](https://github.com/StylishThemes/GitHub-Dark/issues/141).
  * Fix sidebar link colors
  * Add hover to title back arrow
  * Brighten wiki edit link
* General
  * Style accessibility aid box
  * Fix red button hover, remove another color def

### Version 1.8.14 (4/25/2014)

* Update language color selectors for CSS and JS. Fixes [issue #68](https://github.com/StylishThemes/GitHub-Dark/issues/68).

### Version 1.8.13 (4/25/2014)

* Releases: color fixes
* Issues:
  * Slightly darker clock icon in the issue list
  * Fix icon color in milestone selector popup
* Explore page:
  * Fix icons in language selection popup
  * Fix numbering labels
* Options: Fox OAuth logo box
* Developer pages: Various fixes
* Pulse page:
  * Fix summary color
  * Restore icon colors
* Gists: fix revision numbers

### Version 1.8.12 (4/18/2014)

* Discussions
  * Slightly darker issue refs
  * Fix a few hover colors
  * Fix comment type icon
* Gists
  * Fix social counters
  * Fix comment header colors
  * Fix markdown background
* Repo sidebars: fix currently selected item color
* News
  * Fix color of certain messages
  * Fix branch link color
* Issues: fix keyboard shortcuts link
* Improve diff file highlighting in the native color scheme.

### Version 1.8.11 (4/12/2014)

* Discussion: Fix commit ref title
* Label colors
  * Fix attribute link selector
  * Fix #139, and the issues that arose.
* Issues: Fix filter list color
* Repo view: Fix SHA text
* Gist: Fix delete button

### Version 1.8.10 (4/11/2014)

* PR status: Add background to hide timeline. Fixes [issue #136](https://github.com/StylishThemes/GitHub-Dark/issues/136).
* Discussions:
  * Fix white border between items
  * Remove notification box background
  * Fix info boxes below comment box
  * Fix linkified code tag color
* Releases: Fix top border
* Add [CONTRIBUTING.md](https://github.com/StylishThemes/GitHub-Dark/blob/master/CONTRIBUTING.md) file.
  * Readme: fix contributing links & remove list of contributors
  * Fixes [issue #135](https://github.com/StylishThemes/GitHub-Dark/issues/135).
* Icons: Add red color to octicon-x

### Version 1.8.9 (4/4/2014)

* Discussion:
  * Fix icons: closed, reopened & merged
  * Fix current user highlight, once more...
  * Fix comment action icon hover
  * Slightly brighter comment label border
* Traffic stats: fix border
* Commit: fix modified icon
* Add Emoji alignment
* Fix dashboard notice color
* Prose diffs: update styling. Fixes [issue #132](https://github.com/StylishThemes/GitHub-Dark/issues/132)
* Issues:
  * Color picker & filter tweaks
  * Tweak travis icon
  * Fix label hover
  * Fix sidebar hovers
  * Restore navigation focus background
* Repo sidebar: fix selected item color
* Notifications: fix header color
* Followers: fix name color

### Version 1.8.8 (3/28/2014)

* Showcases: Fix sidebar border
* Trending Repos:
  * Fix owner name color
  * Fix "built by" text color
* Pull Request creation page: Fix border
* Collaboration settings page styling
* RSS Feed: Add styling. Fixes [issue #130](https://github.com/StylishThemes/GitHub-Dark/issues/130)
* Issues: Remove participation background
* Commit view: Fix participation background
* Options:
  * Some tweaks to SSH keys
  * Fix colors for the security menu
* Darker boxed groups, mainly for option boxes
* Branch PR link: Fix hover color
* Branches: More text color fixes

### Version 1.8.7 (3/22/2014)

* GitHub bootcamp images are visible again. Fixes [issue #124](https://github.com/StylishThemes/GitHub-Dark/issues/124).
* GitHub Enterprise support
  * Add readme note about adding a domain for GitHub Enterprise.
  * Fix sidebar styles & other visual tweaks.
  * See [issue #123](https://github.com/StylishThemes/GitHub-Dark/issues/123).
* Switch pages to use https urls. Fixes [issue #114](https://github.com/StylishThemes/GitHub-Dark/issues/114)
* Add 128x128 loading spinner via URL.
* Diff view: Fix file box background
* Explore Showcase page. Fixes [issue #128](https://github.com/StylishThemes/GitHub-Dark/issues/128)
* Incorporate ["better-sized tabs in code"](http://userstyles.org/styles/70979/github-better-sized-tabs-in-code) into our styles.

### Version 1.8.6 (3/15/2014)

* Flash (blue notices) use better contrast colors
* Discussions: FIx header tag border, again
* status.github.com: More color tweaks
* Code tag now wraps. Fixes [issue #122](https://github.com/StylishThemes/GitHub-Dark/issues/122)

### Version 1.8.5 (3/7/2014)

* Discussions:
  * Fix mentions text color
  * Fix tag border
* Commit page:
  * Fix author text color
  * Fix anonymous author name color
* Timeline: fix timeline merge PR border (green) &amp; merged (purple) styling
* Fork selection popup: Fix hover text color
* Member list: Fix hover
* Made green text more vibrant (using GitHub color)
* Code: set font size on pre instead of span
* Add integrations page styling

### Version 1.8.4 (3/1/2014)

* Starred repos: Improve background &amp; focus highlight
* Milestones: Add background
* Issue list header: Fix double border
* Add new yellow panel for recently pushed branches
* Rearranged some demo markup
* Saved index.html as utf-8 no BOM
* Fix contributions-calendar border colors
* Issues: Fix label hover once more
* Fixing profile name
* Styling coupon page
* Discussions: Fix auto merge box
* Ok, no more bubbles
* Discussions:
  * Fix PR footer text color
  * Fix merged PR icon
* Add border to list of PR
* Fix new commit-sha
* Restore search bar focus highlight. Fixes [issue #120](https://github.com/StylishThemes/GitHub-Dark/issues/120)

### Version 1.8.3 (2/22/2014)

* Commits:
  * Commit page: Use a blue box for the header box
  * Fix file view commit box
  * Commit log: fix anonymous author color
* Tweak box colors on project pages slightly
* Fix frontpage job ad text color and logo
* OAuth
  * OAuth panel fixes
  * lots of tweaks/fixes on the OAuth page
* Merge style colors, brighten some boxes slightly
* Tweak menu backgrounds
* Gist
  * Fix hover backgrounds on truncated text
  * Fix box borders
  * Inline gists: tweak footer
* Blame page: fix date color
* Pricing page: fix big notice color
* Issue list: border tweaks
* Fix issue list double background on hover
* Embed 128x128 spinner, language stats background
* Fix double border on own comments
* Slightly darken markdown tables
* About page: icon color & border
* Updated syntax highlighting visualization demo
* Added 26 new syntax highlighting themes
  * 256 Jungle
  * Anotherdark
  * Asmanian-Blood
  * BlackSea
  * Brookstream
  * BusyBee
  * Candycode
  * Dark
  * Dark2
  * DarkBlue2
  * DarkBone
  * DarkBurn
  * DarkDevel
  * DarkOcean
  * DarkRobot
  * DarkSpectrum
  * DarkZ
  * DarkerDesert
  * Deveiate
  * Dim
  * Dim2
  * Herald
  * Jellybeans
  * Refactor
  * Sahara
  * Synic

### Version 1.8.2 (2/15/2014)

* Strong tag styling
  * Repo page: SSH clone url style
  * Pulse page: fix bold text
* Tweak merable pull request box
* File commit form: many improvements
* Fix webhooks text colors
* Fix team description colors
* Made commit status icon background transparent, again
* Tweak notifaction avatars
* Fix breadcrumb final path
* Fix a few text color issues in option boxes
* Remove content padding. Fixes [issue #116](https://github.com/StylishThemes/GitHub-Dark/issues/116)
* Fix timeline ending once more
* Fix line number shadow when clicking "add comment"
* Add rendered diff styling. Fixes [issue #117](https://github.com/StylishThemes/GitHub-Dark/issues/117)
* Fix issue label hover
* Fix thread subscription color
* Fix merge tag, label and pulse bar color
* Use single 64x64 spinner image &amp; inline it.
* Fix selected filter label color

### Version 1.8.1 (2/14/2014)

* Happy VD!
* Added url protocols back (userstyles does not allow protocolo relative urls)
* Fix blog rss color
* Remove deprecated and unsupported placeholder definitions
* Fix command bar background when searching
* Fix help search border pushing the icon down
* Add highlight to help page search button
* Fix all hover links in markdown
* Email settings: fix usage bar
* Pulse page: add padding to headers; remove background from comments
* Readme
  * Note that Stylish for Opera is available.
  * Update titles
* Fix [issue #113](https://github.com/StylishThemes/GitHub-Dark/issues/113) - Email options border
* Fix file header dividers
* Fix issue comment tab background
* Limit `<strong>` style to fix gist filenames
* Fix gist logo hover
* Fix status.github.com text color
* Organization creation page: various tweaks/fixes
* Repo creation page: various fixes; remove broadcast icon code
* Help page: Restyle common issue list
* Fix frontpage news feed button
* Conversation list: fix number color
* Reduce notification inbox octocat image brightness
* Notification icon: remove box shadow
* Fix new code overflow issue (obvious in Chrome)

### Version 1.8 (2/9/2014)

* Renamed Repo from "Github-Dark" to "GitHub-Dark".
  * Adjusted links in the style, demo page, readme files and Userstyles.org site.
  * Removed `http:` from urls to prevent insecure content warnings
* Fix article `<code>` tags
* Make commit status icons background transparent. Thanks [@Thann](https://github.com/Thann)!
* Change manual installation link to raw url.
* Remove notification avatar shadows
* Wiki diff
  * brighten text color
  * tweaks, and editor tweaks
* Help page
  * fix headings color
  * various tweaks. Restyle warnings
* Fix pulse page comment links
* Option menu: tweak border; minor fixes
* Fix `<select>` styles in Firefox
* Fix commit log author color
* Remove a few color declarations & fixed issues that came up
* Fix readme title color
* Fix dropdown menu hover

### Version 1.7.17 (2/5/2014)

* Add style
  * Default background image
  * Own &amp; commiter page labels, and message box
  * Add guide subdomain styling: guides.github.com
  * Match `tt` blocks to `code` blocks
  * Blue styling to Octotips
  * Contact page "Subject" input autocomplete
* Update
  * Developer page styling & remove footer background
  * Projects page
  * Search page: github main &amp; blog results highlighting
  * Wiki sidebar, buttons &amp; merged some styles
  * Options menu
  * Help page logo custom image replaced by inverted original
  * Consolidate `strong` tag styling
  * Consolidate some `pre` and `code` tag styling
  * Current user speed bubble color; brighter commit SHA
  * Replaced hideous yellow panel background with more pleasant brown
* Fix
  * Discussion side bar borders
  * Organization page link colors
  * sort order of syntax highlight themes
  * Job &amp; press info pages borders
  * Checkbox styling in Firefox. Fixes [issue #99](https://github.com/StylishThemes/Github-Dark/issues/99)
  * Pull request creation box & form borders/text color
  * Issues: darken arrow border. Fixes [issue #109](https://github.com/StylishThemes/Github-Dark/issues/109)
  * Own comment styling updated (it was removed, then replaced with different classes by GitHub)
  * Code backgrounds (from consolidating `pre` and `code` styling)
  * Gist editor header text, stats
  * Graph loading text color
* Removed
  * Obsolete wiki page styling including specific Wiki save button styling
  * Repo list participation graph background color
* Made default base color more consistent.
* Add userstyles installation instructions
* New screenshot

### Version 1.7.16 (1/31/2014)

* Fix diff statistics colors
* Add text-box shadow, fix zen mode, comment box tweaks
* Exclude compare button from green coloring
* Fix some timeline item colors &amp; diff text color
* Some fixes to pull request code discussion
* Timeline: darken a few more round icons
* Fix branch switching tab color
* Fix repo edit link, issue asingee color
* Fix dropdown hover icon color
* Add new syntax highlighting styles:
  * Birds of Paradise
  * Digerati
  * Idle Fingers
  * Neverland
  * Pastels on Dark
  * Up
  * Vitamins
  * Zenesque

### Version 1.7.15 (1/31/2014)

* Network-Members page:
  * Encode network connection images
  * remove CSS invert on an already modified image
* Commit diff: image comparison footer styling
* Reorganize CSS to put body background at the top
* Apply background to raw URLs too
* Lots of tweaks/fixes on the logged out frontpage
* Network members: transparent background &amp; brighter guidelines
* Various tweaks to repo options
* Brighten markdown text
* Add a default background image - updated at userstyles as well. Fixes [issue #105](https://github.com/StylishThemes/Github-Dark/issues/105)

### Version 1.7.14 (1/30/2014)

* Issue page:
  * Fix timeline round icon background colors
  * Matched background of pre & code (no syntax highlighting)
  * More timeline tweaks to fix [issue #100](https://github.com/StylishThemes/Github-Dark/issues/100).
  * Add style to reopened issue icon.
* Fix green button & button hovering in general
* Release page: remove solid background
* Discussion
  * Lots of tweaks
  * Highlight own comments
  * Sidebar color tweaks
  * Green buttons from labels change of gradient colors
* Conversations: lots of tweaks &amp; fixes
* Inline comments tweaks
* Activity tab: fix `<code>` background
* Language stats: reduced height
* Range editor fixes
* Merge label styles, tweak border color
* Fix active labels everywhere!
* Use sexy blue box for frontpage job promotion
* Pull request block styling update. Fixes [issue #101](https://github.com/StylishThemes/Github-Dark/issues/101).
* Change pro tip text to white
* Add intellij specific files to gitignore

### Version 1.7.13 (1/28/2014)

* Notification center: style notification list like similar lists
* Unify nagivation focus backgrounds
* Removed universal `<strong>` color and began fixing issues resulting from it
* Various tweaks to in-issue code boxes
* Commit list tweaks, remove shadow from unread notification icon
* Issue list:
  * Filter text color
  * Match filter text colors more closely to GH's style
* Options: lots of text color fixes
* Fix plaintext readme &amp; a few text color tweaks
* Add a lot of link hover colors
* Files box header: font color tweaks
* Organization page:
  * Fix organization name in repo list hover
  * Darken member row border
  * Fix button hover &amp; icon color on org pages &amp; probably elsewhere
  * Chevron hover color, organization text color
  * Various fixes to member/teams pages
* Also apply button icon color to minibuttons
* Fix the icon color on watch buttons
* Issue page:
  * Basic styling for new comments
  * A bunch of tweaks to timeline & round icons
  * Fixes [issue #97](https://github.com/StylishThemes/Github-Dark/issues/97)

### Version 1.7.12 (1/25/2014)

* Darken multiple pull request border. Fixes [issue #92](https://github.com/StylishThemes/Github-Dark/issues/92).
* Organization page:
  * Fix participation graph z-index to make links clickable
  * Adjust style of organization name hover color
  * Color tweaks
  * Other page fixes
* Team page
  * background &amp; hover fixes
  * Limit team-members background class to team page, or it covers the background image
* Commits:
  * Fix multi-line text color
  * Title: fix issue links
* Search result page: fix code divider style
* Tweak search popups
* Move main background image position to userstyle options
* Issue creation: fix label hover
* Repo head: replace loading spinner
* Side (sunken) menu: restore left border (oops!)
* Fix command bar help; tweak wiki table
* Frontpage:
  * Update news box styling
  * Fix broadcast icon animation

### Verison 1.7.11 (1/22/2014)

* Commit title &amp; branches/tags colors
* Fix plaintext readme text color
* Fix button text color
* Fix comment preview border
* Merge/brighten a lot of text color styles
* Fix dropdown background &amp; tweak a few more text colors
* Issue list tweaks, includes front page tab
* Fix red links
* Issue labels: remove modifications to text color &amp; hover. Fixes [issue #93](https://github.com/StylishThemes/Github-Dark/issues/93).
* Side menu: added semi-transparent background. See [issue #95](https://github.com/StylishThemes/Github-Dark/issues/95).
* Style new PR tab counters &amp; also fix a GH bug on them
* Remove unused sunken menu (side menu) styling
* Organization pages: add style to organization page, members &amp; teams

### Version 1.7.10 (1/19/2014)

* Fix comment text being wrongly colored in some cases
* Darker:
  * Gist search box
  * Added subtle color variation in markdown tables
  * vcard icons
  * Common issues border
* Brighter
  * markdown text
  * PR/issue counter
* Tweaks
  * Few text colors (including issues page)
  * Better frontpage "more" and tweaked inline info boxes
  * Explore page
  * Repo octicon
  * Box borders
  * Header logo color & blog link colors
* Update README - replaced screenshot thumbnails with one image
* Fix commit list comment hover
* Fix diff stats alignment
* Fix up blog feedback box
* Fix gist description colors
* Fix commit title color text
* Fix color input field
* Restore syntax highlighting on help pages, clean up text color selectors
* Restore original language stats height, fix commit comment count color
* Fix issue list colors
* Fix repo search button hover
* Improve issues/milestone pages

### Version 1.7.9 (1/15/2014)

* Checkboxes &amp; radios
  * Style checkboxes and radios, and add the applied svg's to the project
  * Add radio button checked background
  * Include indeterminate checkbox and radio states in styling
* Readme tweaks - now using a single preview image
* Fix gist footer
* Removed
  * Remove unneeded whitespace
  * Remove graph hover hack as Github fixed it on their side
  * Remove header text-shadow
  * Remove box shadow on vertical separators in the file headers
  * Remove a few unneeded form styles
  * Remove bottom border from modal menus
* Slightly darken the command-bar border
* Improve contributor boxes on the contributor graph page
* Narrow down the selector for contributor boxes
* Aligned code blockes. Fixes [issue #90](https://github.com/StylishThemes/Github-Dark/issues/90)

### Version 1.7.8 (1/13/2014)

* Remove avatar background; to see background image
* Pull request (issues) - fix clean merge arrow color.
* Add padding instead of margin to code view. Fixes [issue #89](https://github.com/StylishThemes/GitHub-Dark/issues/89)
* Fix minibutton text color

### Version 1.7.7 (1/10/2014)

* Remove side menu backgroud to allow image to show through
* Another fix to graph colors
* Pull request: fix dirty merge arrow color
* Clean up background image options; reduced to two options:
  * Image type: Fit window size versus Tiled
  * Image attachment: scroll versus fixed

### Version 1.7.6 (1/9/2014)

* Added background image properties
  * Fixes [issue #88](https://github.com/StylishThemes/Github-Dark/issues/88) to now allow using a tiled background image versus a full background image
  * Background-repeat: repeat or no-repeat
  * Background-size: cover, container, auto or 50% 50%
  * Background-attachment: fixed or scroll

### Version 1.7.5 (1/9/2014)

* "New" dropdown styling
  * fix dropdown arrows
  * remove underline from `+` in header
* Status page
  * Hide loading icon image, add dark background image
  * Fix tab loading style. See [issue #87](https://github.com/StylishThemes/Github-Dark/issues/87)
  * Graph tweaks. Fixes [issue #87](https://github.com/StylishThemes/Github-Dark/issues/87)
  * Style svg tooltips
  * Fix graph preview hover offsets
  * Restore status history colors & repo list border
  * Remove diff text-shadow
  * Tweaks to traffic stats
* Tweaks to inline comments
* Repo sidebar tweaks
* Center octocat on frontpage message boxes
* Fix repo-editing text color
* Fix commit activity graph line color
* Fix markdown base text color
* Fix ellipsis color on truncated text
* Remove text shadow on flash boxes
* Improve merge messages in issues
* Add more background properties.
  * Please note that this doesn't work properly for tiled background images
  * Thanks [Pmmlabs](https://github.com/Pmmlabs)!
* Fix text colors in file boxes & user page
* SSH keys text colors
* Removed background color from
  * Issue milestone meta data
  * status page footer background
  * These changes allow background image to show through

### Version 1.7.4 (1/4/2014)

* Fix date truncation
* Fix gist styles:
  * Secret gist coloring
  * Hover effect &amp; white border
  * Creator line color
  * Font size fix for gist diff stats
* Fix button &amp; header hovers
* Fix popup menu colors
* Various front page tweaks
* Added OSX font rendering tweaks. Fixes [issue #86](https://github.com/StylishThemes/Github-Dark/issues/86)
* Darken borders to #333333
* Add more contrast to readme headings &amp; bold text
* Tweak to option pages

### Version 1.7.3 (12/22/2013)

* File tree header styling
* Added screenshot with background image

### Version 1.7.2 (12/22/2013)

* More cleanup to allow some of the body background image to show through
* Darkened some borders to make them more subtle.

### Version 1.7.1 (12/21/2013)

* Body background tweaks to get it working again.
* Give page head some transparency, allowing background image to show through.
* Removed dev page image - repeated definition.

### Version 1.7 (12/21/2013)

* Added new syntax highlighting themes:
  * 3024 Dark theme by [idleberg](http://github.com/idleberg)
  * Tomorrow Night, Tomorrow Night Blue, Tomorrow Night Bright &amp; Tomorrow Night Eighties theme by [chriskempson](https://github.com/chriskempson/tomorrow-theme); converted to Pygments by [MozMorris](https://github.com/MozMorris/tomorrow-pygments).
* Added the ability to add a background image to the body via userstyles.org only. Fixes issue [#84](https://github.com/StylishThemes/Github-Dark/issues/84] &amp; [#85](https://github.com/StylishThemes/Github-Dark/issues/85).
* Fix development page styling.
* Add SVG spinner image (not yet implemented)
* Tweak comment header colors. Fixes [issue #83](https://github.com/StylishThemes/Github-Dark/issues/83).
* Set up organization page styling.
* Set selection text color. Fixes [issue #82](https://github.com/StylishThemes/Github-Dark/issues/82).
* Fixed plain text readmes.
* Added new screenshot images.

### Version 1.6.11 (12/15/2013)

* Improved loading images. See [issue #79](https://github.com/StylishThemes/Github-Dark/issues/79)
* Diff page
  * Update/fix dif page styling
  * Inline comment editor styling
  * Diff color tweaks
* Blame page: Styling for heat map
* Issues: Darken in-issue commit comments
* Fix keyboard mappings popup
* Remove `pre` padding
* Release page - fix uploaded file background
* Clean up of CSS file to make it more readable (minimal horizontal scrolling when viewing the file)
* Fix steps in sign-in page
* Contributor graph page styling (new classes introduced)
* Fix bright blue merge/merged status icons
* Restore pull request header border
* Fix repo menu hover color
* Fix featured label
* Removed Opera specific selectors (userstyles throws an error)

### Version 1.6.10 (12/12/2013)

* Graphs
  * Slightly darken network canvas graph. See [issue #73](https://github.com/StylishThemes/Github-Dark/issues/73)
  * Color graph labels for additions/deletions
  * More SVG styling, improved punchcard
* Text selection styling
  * Now matches the base color (bad idea?)
  * Gist ace editor selection color now matches the base color
* Code
  * Add padding to inline code
  * pre & code base background colors now match (non-syntax highlighted code)
* Issue list
  * Fix icon hover color
  * Fix border-radii
* Fix loading spinner on settings page (it uses an img & not a background spinner)
* Gist
  * Add slow loading search overlay styling
  * Select item coloring (Gist advanced options)
* Fix new release page & edit boxes
* Darken comment content
* Fix repo sidebar selection
* Restore whitespace

### Version 1.6.9 (12/9/2013)

* moved repo to https://github.com/StylishThemes/Github-Dark

### Version 1.6.8 (12/5/2013)

* Various improvements:
  * Network page
  * Commit list & fix browser arrow hover
  * Signup page
* Issues
  * Fix issue action background
  * Fix label hover for new issues
* Milestone selector: fix border
* Restore footer logo hover effect
* Slightly brighten red tone; fix pulse page
* Match the Compare & review button to the branch button.
* Enforce geometric precision on all SVGs
* Pulse page: Fix header background & borders
* Simplify & fix repo labels
* Diff page: New styling for code expanders

### Version 1.6.7 (11/29/2013)

* Graph previews in Firefox:
  * Darken & desaturate.
  * Hovering over graphs now properly highlights (not working by default).

### Version 1.6.6 (11/27/2013)

* Fix `svg|.link` format - userstyles.org prevented saving the style.
* Help page: Adjusted formatted code line numbering. Fixes #71.

### Version 1.6.5 (11/27/2013)

* Fix colors of the language summary bar
* Fix RSS icons on news &amp; activity pages
* Help page:
  * Improve contrast on the search icon
  * Fix header link colors
* Fix line numbering - missing !important flag
* Commit page: Fix diff stats button
* Comments:
  * Fix inline comment width
  * Improve comment box coloring
  * Fix inline comment hilight
* Pull request preview: fix background
* New wiki page: various improvements
* Fix select element styling
* Fix pulse page svg lines &amp; merges background.
* Continue to be in awe of silverwind ;P

### Version 1.6.4 (11/25/2013)

* Add brighter, more readable language colors.
* Edit box highlight color &amp; Team mention styles now match the base color theme

### Version 1.6.3 (11/../2013)

* Add twilight syntax hilighting theme.
* Global Warning: darker style (seen after activating two factor authentication)
* Issues: email quote reply left border styling (same as blockquote styling)
* Change all orange indicators to white (#eee). Fixes [issue #70](https://github.com/Mottie/Github-Dark/issues/70).
* Restore project page link colors
* Re-center octocat, brighten activity feed icons
* Lots of tweaks to news page
* Fix input focus &amp; lots of improvments to the comment box
* Session history: Fix white background
* Help page: fix border issues and such

### Version 1.6.2 (11/20/2013)

* Themes
  * Add new themes to readme
  * Fix inkpot theme - it had two #'s together causing CSS validation errors
* Buttons - add style to close &amp; cancel buttons (including hover states)

### Version 1.6.1 (11/20/2013)

* Fix Github Dark theme file location
* Forgot to mention in the last update, all un-minified CSS files moved to the src folder within the themes folder.

### Version 1.6.0 (11/20/2013)
* Tag page: Fix hover to include the icon
* Settings menu
  * Various improvements
  * Fix delete button for emails
* Slightly brighten markdown &amp; file backgrounds &amp; fix borders
* Code
  * Slightly darken the inline code borders
  * Improve line number borders
* Issues
  * Various improvements to issue discussions
  * Creation box - fix white border
  * Header - Tighten the bottom border to 1px
  * Fix merge pull request button. Fixes [issue #69](https://github.com/Mottie/Github-Dark/issues/69) dude!
* Fix milestone background
* User page:
  * Darken a few borders on the user-page &amp; remove empty lines
  * Set all borders darker &amp; made boxes slightly darker
* Commits
  * Main page - add border to header; fix browser button
  * Header - allow border radius
  * Log - fix browse button
  * Log - fix border-radii &amp; borders
* Gist
  * Style the secret gist label
  * Fix gist diff padding &amp; revision heading
  * Fix gist boxes background, makde bold text slightly darker
* Add more themes &amp; updated demo
  * Desert
  * Freya
  * Inkpot
  * Mustang
  * No Quarter
  * Peaksea
  * Railscasts
  * Rdark

### Version 1.5.6 (11/20/2013)

* Search issues: Add missing `:before` selector for octicons.
* Fix Private repo label

### Version 1.5.5 (11/20/2013)

* Fix readme width, match repo summary color to other headers
* Wiki: fix clone URL button (hover doesn't work since it's flash)
* Add better solarized dark code screenshot.
* Search issues: Restore open/close octicon color

### Version 1.5.4 (11/18/2013)

* Added solarized dark screen shot.
* Fix selection menu highlighted text.

### Version 1.5.3 (11/17/2013)

* Removed default truncate styling
* Added new screenshots!
* More panels now match the color scheme

### Version 1.5.2 (11/17/2013)

* Lots of updates, summarizing it as:
  * Fix button hover states
  * Octicon color corrections
  * Gist page updates
  * Darken text &amp; some gradients, including alerts &amp; activity
  * Notification indicator changes
  * Remove 100% max-width from truncated text. Fixes #63.

### Version 1.5.1 (11/17/2013)

* Added base color to all octicon &amp; links - still need to revert some special styles
  * Buttons, in general, have white octicons & base color background while hovering
  * New repo octicon returned to white (green buttons)
  * Select menu (e.g. switching time span on https://github.com/explore) check mark octicons styled appropriately.
  * Select menu close icon now white (needs hover color)
  * Feature tag on the above explore page now has greyed octicon
  * Header links/icons now white, base color on hover
* Notification indication now matches base-color

### Version 1.5 (11/15/2013)

* Add style to proposed tags
* Add links to contributor names
* Added a new base-color variable
  * This allows setting a base-link color to change the overall look of this style
  * The color also applies to some selector backgrounds.
  * Sadly, userstyles does not yet allow use of LESS or SCSS, so instead of adding a bunch of offset colors, I just left it as one color setting.
* Removed gradient styling from red, green, yellow and blue panels/tags.
* Light blue panels/buttons are now incorporated into the base-color variable.
* A bunch of other tweaks to the style that I didn't keep track of, sorry.

### Version 1.4.7 (11/14/2013)

* Contributions calendar: reverse color scheme.
* Removed diff specific syntax highlighting from the solarized dark min theme.

### Version 1.4.6 (11/14/2013)

* Add missing important flag to zenburn theme.
* Contributions calendar:
  * Add missing selectors specific to Chrome (webkit?) browsers.
  * Reverse contributions color scheme.
* Add tables to highlight themes; See commit pages.

### Version 1.4.5 (11/14/2013)

* Thanks silverwind for all these updates!
* Github Dark theme: Fix error background color
* Fix padding in markdown inline code tags
* Page header: Improve summary stats
* Contributions calendar
  * Improve coloring alot!
  * Style the legend too
  * Fix other minor issues
  * Fix a few borders & brighten up the calendar a bit
* Minibutton
  * Fix minibutton text color
  * Shade slightly darker
* Following page: Fix overflow and borders
* Strong text is now white
* Timeline dots: fix border
* Tages page: various fixes
* Merged in styling for private repos. Thanks [ddavison](https://github.com/ddavison)
* Removed `pygments-github-dark.min.css` file from themes folder as it is already contained within `github-dark.css`. No need for duplicates.

### Version 1.4.4 (11/11/2013)

* Commit log: Various improvements
* Commit page: Fix browse button
* Popup: Choose fork repo destination (when part of an organization)
* Popup: Delete repo alerts
* Notice: flash notice (success message after deleting repo)

### Version 1.4.3 (11/5/2013)

* Modified all themes to include `pre` tags within the highlight class to target gists and code in issues.

### Version 1.4.2 (11/5/2013)

* Fixed gist tab color.
* Fixed gist title color.
* Various improvements to graphs (graphs page)
  * Note: GitHub uses rendered grey-on-white images for the graph previews here,
    and the best way to handle them would probably be filter: invert, which isn't supported
    on Firefox yet, so we just reduce the opacity (and contrast) for now.
  * See [issue #53](https://github.com/Mottie/Github-Dark/issues/53) for the discussion.
* Update default syntax highlight, improve box headers.
* Tweak borders, fix section link colors.
* Commit page:
  * Restore borders.
  * Fix vertical scrolling.
* Header: Restore the slight border.
* Added more code examples to the [syntax highlighting demo page](http://mottie.github.io/Github-Dark/).
* Removed unnecessary text truncation
  * See [this list of long file names](https://github.com/jquery/api.jquerymobile.com/tree/master/entries) and commit descriptions.
  * The commit descriptions are already truncated, so even after removing the max width of the content, the text is still cut off.
  * Restored truncation in the News Feed.

### Version 1.4.1 (11/1/2013)

* userstyles.org does not allow having namespace variables inside of the wrapper
* Added permanent demo link to readme.

### Version 1.4.0 (11/1/2013)

* Fix overly wide SVG graph (this seems to be a GitHub bug)
* Restore header logo hover effect
* Fix Gist logout button
* Fix commit SHA font size and background
* Improve SHA in commits and consolidate a few styles
* Renamed "pygments themes" directory to just "themes".
* Moved namespace variables inside of the wrapper as Chrome was applying the namespace to every page.
* Added more pygment (syntax highlighting) themes:
  * Native-mod renamed to Github-dark
  * slate
  * solarized-dark (unminified &amp; minified versions are slightly different)
  * vim
  * wombat
  * zenburn
* Added a [themes demo](http://mottie.github.io/Github-Dark/):
  * Linked to the userstyles.org site to allow the user to visualize the syntax highlighting theme before choosing one.
  * The demo and the userstyles.org themes only include the minified versions of the themes.

### Version 1.3.18 (10/30/2013)

* User page: improve coloring to more closely match GitHubs original style
* Contributors page: SVG Graph styling

### Version 1.3.17 (10/30/2013)

* Fixed contribution square styling for Firefox!
* Added [Fruity syntax highlighting](http://blog.favrik.com/2011/02/22/preview-all-pygments-styles-for-your-code-highlighting-needs/#stylesheetNavigator) theme.
* Updated Github-Dark on [userstyles.org](http://userstyles.org/styles/37035) to now allow choosing a syntax highlighting theme.

### Version 1.3.16 (10/30/2013)

* Fix diff hovering &amp; "view file" button on commit pages
* Avoid unnecessary horizontal scrolling on commit diffs.
* Improve row highlights in code editor &amp; gists.
* Correct color for clone help icon.
* Fix code indentation by using correct selector.
* Commits page updates:
  * Darken &amp; narrow go button with comments divider
  * Fixed add comment form styling (including inline comments)
  * Added "browse code" button styling

### Version 1.3.15 (10/28/2013)

* Dark inline code background color.

### Version 1.3.14 (10/28/2013)

* Fix rss icon in user activity log.
* Fix gist line numbers. Actually fix [issue #51](https://github.com/Mottie/Github-Dark/issues/51).
* Remove white background from commit log avatars.
* Improve "view file" button on commit pages.
* Thanks silverwind!

### Version 1.3.13 (10/26/2013)

* Avatar &amp; line numbering fixes - thanks [silverwind](https://github.com/silverwind)!

### Version 1.3.12 (10/22/2013)

* Updated right navigation menu (now called sunken menu) styling.

### Version 1.3.11 (10/12/2013)

* Added hidden vertical overflow for the main profile name. Fixes [issue #50](https://github.com/Mottie/Github-Dark/issues/50).

### Version 1.3.10 (10/2/2013)

* Added [developer.github.com](http://developer.github.com/) to the list of styled pages & needed images
* Jenkins build failure alert box is now red. Fixes [issue #49](https://github.com/Mottie/Github-Dark/issues/49).
* Gist pages:
  * Styled revision page code headers.
  * Gist search autocomplete styling.
  * Gist search result page key word hilighting
  * Gist user page labels (# files # forks # comments # stars) hover style.
* Added a wiki page of [Github-Dark Tested Pages](https://github.com/Mottie/Github-Dark/wiki/Pages)

### Version 1.3.9 (9/29/2013)

* Added contrast to commit history "go" buttons. Fixes [issue #47](https://github.com/Mottie/Github-Dark/issues/47).
* Added style to commit meta (pull request).
* Fixed right side nav bar styling.
* Removed top &amp; bottom padding in code editor ([pull #48](https://github.com/Mottie/Github-Dark/pull/48)) - thanks Silverwind!
* Tweaks to search result page.

### Version 1.3.8 (9/28/2013)

* Oops, restored github:help logo transparent background.

### Version 1.3.7 (9/28/2013)

* Fixed the dashboard tabs to use the correct "selected" class.
* Updated Explore page styling.
* Modified domain regex ([ref](http://forum.userstyles.org/discussion/36203)).
* Modified HR tags to not use a semi-transparent gradient - it didn't appear to work properly.
* General cleanup:
  * Removed gist subdomain logo image as it now uses an octicon.
  * Removed status subdomain logos. As the status is no longer applied to the body making it difficult to differentiate from other subdomains.
  * Removed github invertocat logo from the footer - it's an octicon now.

### Version 1.3.6 (9/28/2013)

* Added dashboard navigation tab styling. Fixes [issue #44](https://github.com/Mottie/Github-Dark/issues/44).
* Removed line-height setting. Fixes [issue #45](https://github.com/Mottie/Github-Dark/issues/45).
* Added styling for two types (so far) of release pages ([example 1](https://github.com/lycus/exmake/releases); [example 2](https://github.com/Mottie/Github-Dark/releases)).
  * Included green button styling.
  * Fixes [issue #46](https://github.com/Mottie/Github-Dark/issues/46).

### Version 1.3.5 (6/27/2013)

* Embedded Gists borders fixed
* Code blocks in Wikis normalized to fit other parts of GitHub
* GitHub Help Tip/Alert box background-color fixed
* Repository Reference on Network Graph page colored (probably needs work, color is meh)

### Version 1.3.4 (6/24/2013)

* Lightened Language Statistic (Background & Font-Color)
* ReadMe Header styled

### Version 1.3.3 (6/24/2013)

* Dashboard Notices styled
* Right Repo Menu styles

### Version 1.3.2 (6/21/2013)

* Various Firefox specific fixes

### Version 1.3 (6/18/2013)

* "Repository Next" styles

### Version 1.2.66 (6/14/2013)

* closed state indicator on issue references now red as well
* HR tags ( ```----``` in Comments) colored a little darker to be more distinguished from background

### Version 1.2.65.4 (6/13/2013)

* Pending Branch Status Panel colored

### Version 1.2.65.3 (6/13/2013)

* open state indicator on issue references now green as well

### Version 1.2.65.2 (6/12/2013)

* Merge icon panel background blue as well

### Version 1.2.65 (6/12/2013)

* Markdown Cheatsheet Popover Background darkened
* Merge State is now Dark Blue, Grey should be reserved for General Purpose Buttons
* Fixed Travis CI Branch status colored accordingly (failure/error - red, success - green)

### Version 1.2.64 (6/10/2013)

* Make Avatar backgrounds transparent, as they had the dark background anyway

### Version 1.2.63 (6/7/2013)

* Fixed bright-colored commit range on merges etc.

### Version 1.2.62 (6/4/2013)

* Updated to work with new github style changes
* Thanks to [mihawk90](https://github.com/mihawk90) for all the help!

### Version 1.2.61 (5/28/2013)

* Fixed annoying link highlighting of all files when hovering over a single file on the code page.

### Version 1.2.60 (5/27/2013)

* Made some minor adjustments to the pulse page styling.
* Gist styling cleanup.
* Issue page tweaks; unread issues are no longer blue (it was too distracting).
* Searchbox result hover styling is now readable; fixes [issue #20](https://github.com/Mottie/Github-Dark/issues/20), thanks [mihawk90](https://github.com/mihawk90) for the CSS!
* Git diff line numbers now match the addition/removable colors.

### Version 1.2.59 (4/24/2013)

* Added missing styling to the closed pull request page.
* Open &amp; closed issues and pull request icons are once again colored green and red, respectively.
* Swapped diff line code highlighting as [suggested](https://github.com/Mottie/Github-Dark/commit/158a4104887db209a965ef379be8609acf43c705#commitcomment-3075610) by [mihawk90](https://github.com/mihawk90).
* Added miscellaneous border darkening.

### Version 1.2.58 (4/21/2013)

* Added styling to the new pulse page.
* Command bar background no longer flashes white.
* Syntax highlighting error background fixed.

### Version 1.2.57 (4/17/2013)

* Added styling to commit summary and comment info in blame view. Fixes [issue #19](https://github.com/Mottie/Github-Dark/issues/19).
* Style applied to autocomplete suggestions.

### Version 1.2.56 (4/11/2013)

* Added styling of the [file diffs](https://github.com/Mottie/Github-Dark/commit/85e3342f61e916d72dd0ef5c7642fe35b0c59749).

### Version 1.2.55 (4/11/2013)

* Updated code line numbering styling
* Changed the color of pull requests blocks. Mergeable are green, while non-mergeable pull requests are now red.
* Updated navigation focus (hover) styling of pull requests.

### Version 1.2.54 (4/8/2013)

* Fixed repo message styling - fixes [issue #18](https://github.com/Mottie/Github-Dark/issues/18).
* Fixed advanced search input border styling (again o.O).
* Made placeholder text darker.
* Cleaned up pagination styling.
* Made unread issues more obvious.

### Version 1.2.53 (4/5/2013)

* Oops, forgot to add Gist ACE editor cursor style - fixes [issue #16](https://github.com/Mottie/Github-Dark/issues/16).

### Version 1.2.52 (4/5/2013)

* Added new issue styles - fixed [issue #17](https://github.com/Mottie/Github-Dark/issues/17).
* Fixed advanced search styling.
* Darkened the "Repositories you contribute to" background.

### Version 1.2.51 (1/30/2013)

* Updated style for repo clone buttons.
* Updated search result dropdown text color to make it more readable.
* Added main page jumbotron styling.

### Version 1.2.50 (1/25/2013)

* Styled branch label in rss feed.
* Darkened the star, fork, pull requests, issue, branch and tag counts.
* Some contributor calendar tweaks - it's still not working in Firefox =(
* Pygments themes:
  * Moved pugments themes into a new directory
  * Modified the pygments "native" theme, renamed it as "pygments-native-mod.css" and merged it into the main CSS.

### Version 1.2.49 (1/12/2013)

* Added pygments "native" theme for syntax highlighting:
 * It is now compressed at the end of the github-dark.css file.
 * I've included raw native and monokai pygments CSS files.
 * I may eventually make a custom version that isn't so bright LOL.
* Updated diff file view colors:
 * Lines that have additions or deletions are now darker.
 * In line changes stand out more.
 * See [this diff page](https://github.com/Mottie/Github-Dark/commit/8da32cae90102d22c3a3df54dc50ccaca8aba2a4), with github dark installed of course, to see the code highlighting.
* Fixed code line hovering to not be bright blue and make it impossible to read since I originally had comments the same color blue.

### Version 1.2.48 (1/10/2013)

* Fixed selected/non-selected tab styling - fixes [issue #14](https://github.com/Mottie/Github-Dark/issues/14).
* Added styling for http://github.github.com/github-flavored-markdown/ (including embedded gist).
* Fixed clone urls &amp; clipboard button styling.

### Version 1.2.47 (1/9/2013)

* Styled the updated branch modal window, which now includes tags.
* Styled invalid pull request page.
* Log in popup styling.

### Version 1.2.46 (1/8/2013)

* Added styling to new contributions tab; Firefox doesn't seem to want to select the white rects in the graph =(
* Updated styling changes on help.github.com.

### Version 1.2.45 (1/3/2013)

* Added styling to clipboard button.
* Added styling to recently touched branches - fixes [issue #11](https://github.com/Mottie/Github-Dark/issues/11).
* Removed wiki editor image icons.
* The repo list's forked repo links are no longer behind the activity graph.
* Clone in Windows button icon is now always white.
* Rounded corners all changed from 5px to 3px.

### Version 1.2.44 (12/18/2012)

* Style for empty pull request added. See [issue #9](https://github.com/Mottie/Github-Dark/issues/9).
* Fixed styling for hovering over inline commnets, hopefully for good! See [issue #10](https://github.com/Mottie/Github-Dark/issues/10).

### Version 1.2.43 (12/17/2012)

* Cleaned up gist styling.
* Added header (future implementation), footer and sidebar styling - fixes [issue #8](https://github.com/Mottie/Github-Dark/issues/8).
* Added empty issue list styling - fixes [issue #9](https://github.com/Mottie/Github-Dark/issues/9).

### Version 1.2.42 (12/7/2012)

* Styled new drag-n-drop bar.
* Updated github status styling; removed status images.
* Fixed notification indicator style.

### Version 1.2.41 (11/24/2012)

* Added some missing styling
  * Blog posts
  * Participation graphs (still not working in Firefox)
  * Pull info sha box
* Activity graph background is visible again in the repo list.
* Restored the [userstyles.org page](http://userstyles.org/styles/37035/github-dark). It was deleted by the admin for missing images?

### Version 1.2.40 (11/20/2012)

* New header &amp; footer styling.
* Fixed error in code syntax highlighting (it was red on red).
* Fixed help.github.com styling.
* Repo svg graphs should now have a dark background, except it's not working in Firefox?
* Updated the gradient styling.

### Version 1.2.39 (9/22/2012)

* Repo commit bars were too bright!
* Minor cleanup & tweaks to text-shadows.
* Green new repo button.

### Version 1.2.38 (9/21/2012)

* Style the command input, dropdown and help.
* Issues styling updates.
* Dashboard updates to news and my repo.
* Hovered row styling updates (pull request, issues & stars pages).
* Pushed down content that was overlapping the main nav bar.

### Version 1.2.37 (9/6/2012)

* Updated issue comment styling

### Version 1.2.36 (8/31/2012)

* Added missing background and hover colors after the last update.

### Version 1.2.35 (8/6/2012)

* New notification styling

### Version 1.2.34 (8/4/2012)

* Pagination fixes
* Admin page tweaks
* Github search table styling

### Version 1.2.33 (6/15/2012)

* Corrected footer colors
* Minibuttons are now more buttony! (gradient background)
* Darkened watch & fork labels.
* Added progress bar styling.
* Fixed diff code coloring.
* Removed go button arrow.

### Version 1.2.32 (5/9/2012)

* Removed admin icon images - replaced by font-face icons.
* Added pull request comment background fix, for Chrome.
* Removed bug icon needed for Github-show-repo-issues.

### Version 1.2.31 (3/18/2012)

* Added user box icons in white (notifications, account settings &amp logout)
* Replaced main search icon
* Darkened Repository borders
* News Feed button now highlights on hover

### Version 1.2.30 (3/7/2012)

* Added profile page
* Pull request comment
* SSH key audit page

### Version 1.2.29 (3/2/2012)

* Make labels readable - added text shadow
* Styled contributors panel

### Version 1.2.28 (2/18/2012)

* Oops, fixed the watcher icon.

### Version 1.2.27 (2/18/2012)

* pre and code backgrounds are now #111 with no margins
* Fixed watchers watching and forker forking icons ;)
* No more huge text on plain readme's ([example here](https://github.com/lynnwallenstein/jQuery-Github-Badge)).
* Removed header overflow hidden - it was hiding the search results.

### Version 1.2.26 (2/16/2012)

* Added repo language tooltip background.
* Removed main search box shadow.

### Version 1.2.25 (2/3/2012)

* Changed style to only target specific github subdomains
  * Subdomains: `github.com`, `gist.github.com`, `help.github.com` and `status.github.com`.
  * Thanks to [datamuc](https://github.com/datamuc) for the addition.
* Added darker yellow background to missing readme file notification.
* Added logo images for the above subdomains.

### Version 1.2.24 (2/3/2012)

* Fix for chrome line numbering
* Fixed chrome code hightlight. Needed to add a [space after the selector](https://github.com/Mottie/Github-Dark/blob/master/github-dark.css#L265)

### Version 1.2.23 (1/30/2012)

* Made the "Comment on this issue" button green and the "Close & comment" button red... people seem to push the wrong one all the time.

### Version 1.2.22 (1/30/2012)

* Updated styling to match changes.
* Removed input background images in the CSS. HTML5 placeholder should be taking care of it now.

### Version 1.2.21 (1/8/2012)

* Styled the updated readme section.
* Updated logo styling, hid the black logo and added a hover underline.
* Added styling to header links.

### Version 1.2.20 (12/14/2011)

* Fixed background color when looking at your own page: https://github.com/Your-Name-Here

### Version 1.2.19 (12/14/2011)

* New header styling
* New search icon

### Version 1.2.18 (11/30/2011)

* Logo is clickable again - thanks Aalvarado!
* Added [wtfpl](http://sam.zoy.org/wtfpl/) license note in the CSS file.

### Version 1.2.17 (11/28/2011)

* Forgot the silly Feed button styling.

### Version 1.2.16 (11/28/2011)

* Firefox now has styling of the inputs and textareas - thanks to aalvarado for sharing!
* Added styling to the user issue section.
* General cleanup of code section.

### Version 1.2.15 (10/12/2011)

* New pagehead styling

### Version 1.2.14 (9/8/2011)

* Updated to include new styling

### Version 1.2.13 (8/9/2011)

* Updated to style the new footers

### Version 1.2.12 (7/11/2011)

* Fixed closed issue color - it's red again.. oops!

### Version 1.2.11 (7/10/2011)

* Added background gradients to colored panels.
* Green download button, just because :P
* Fixed watched icon.
* Updated styling changes to main pages and popups.

### Version 1.2.10 (6/27/2011)

* Closed pull request styling

### Version 1.2.9 (6/27/2011)

* Added style to Markdown Cheat Sheet popup
* New styling for help.github.com
* Styling for status.github.com
* Contact troubles style
* Octotip styling

### Version 1.2.8 (5/6/2011)

* Added milstone calendar styling.
* Issue dropdown styling.
* Search button fix.
* Assignee icon fix.

### Version 1.2.7 (4/13/2011)

* Added styling to new issues layout.
* Minor fixes to wiki, editor, repository and pull request page styling.

### Version 1.2.6 (2/25/2011)

* Wiki Editor styling with icons

### Version 1.2.5 (2/21/2011)

* Fixed some borders - made them darker.
* Added styling to code pages - hover code, comments.
* Repository Network images replaced.

### Version 1.2.4 (2/18/2011)

* Added styling to Blame file view.

### Version 1.2.3 (2/7/2011)

* Fixed file listing background.
* Added style to search autocomplete dropdown.
* Styled wiki page code.

### Version 1.2.2 (1/10/2011)

* Added CSS for watched repo list.

### Version 1.2.1 (1/4/2011)

* Added images hosted in the gh-pages.
* Fixed a few other problems.

### Version 1.2 (1/4/2011)

* Updated to style missed github pages.
* Optimized using http://www.cleancss.com/
* Added comments for each block.
* Copied to github.

### Version 1.1 (11/1/2010)

* Updated to fix overflow issue - pushed the floating panels to the bottom of the page

### Version 1.0 (9/19/2010)

* Original version submitted to userstyles.org
