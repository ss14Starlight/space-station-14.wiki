# About

Github, the platform you are on now, is designed to store software code. Both open source and closed source. Each project/software has its own licenses and rights. In this table of contents, we'll look at licenses, what PR is, what criteries of different SS14 projects can have, and a bit about how to piss off SS14 developers.

# Pull requests (PR)

PR - describes its name, this is a request to pull your changes into the main repository.

## how to get the PR right?

The first and most important thing to note is to read the description comments(if there are any at all). They can summarize what a particular table of contents is responsible for. I will break down the important aspects of **our description** point by point:

1. Title - the title should be simple and easy to understand. It should not be a long description. Good Pull Requests should have a short title of two or three words that clearly describes the meaning. Of course, not everyone adheres to this.
2. Short description - a short description, a description of what you want to contribute. Why short? This is done so that the Maintainer (Main Developer, who is responsible for reviewing PRs) can quickly understand what you want.
3. Why we need to add this - a description of why a meintainer should adopt your PR. If you can't explain the reason, it doesn't make sense to make your changes, there are obvious exceptions, for example: Bug fixes.
4. Media - as well as the short description, is designed to briefly bring the Maintainer into the essence or whoever is reading your PR
5. Checks - checks created to understand whether you need help from the maintainer to complete your PR, whether you have checked your changes at all (Maintainer can check everything for you, only if he has the desire and time), Media check (created to change sprites for a quick assessment of appearance) and also license check, it is designed to minimize problems from the project, if it turns out that an unscrupulous contributor took code from another project or vice versa, to confirm that your code, which you **voluntarily** transferred to the project, will be protected by the license.
6. Changelog - it is worth emphasizing the Changelog, it is created for your changes to be displayed in the game and discord of our or other project. How it is compiled will be described below.

## How to design a Changelog using an explicit example

To illustrate, I'm a developer, my Ckey: Rinary, I'm adding crawl mechanics. I'm removing the auto stand up, fixing texture mapping issues when crawling under tables.

```
:cl: Rinary
- add: Added crawling.
- removed: Removed auto stand up.
- fix: Fixed texture issues when crawling under tables.
```

### Explanation

1. Author:
 - the author is listed after :cl:
2. List of editings:
 - A list of changes should always contain - at the beginning to indicate that it is a list, followed by a space for the type of change, a colon and a description. Always start the description with Fixed, Added, Removed, Changed, so that the person can clearly understand what has been changed.