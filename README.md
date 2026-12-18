# Positron UI for Firefox

> [!NOTE]
> For the original Positron theme designed for Firefox's Proton UI, [see v1](https://github.com/fboulnois/positron-ui-firefox/tree/v1.0.3).

## Table of Contents

1. [Introduction](#Introduction)
2. [Screenshots](#Screenshots)
3. [Installation](#Installation)

## Introduction

The [Nova UI](https://www.firefox.com/en-US/blog/new-firefox-design/) for Firefox 157 and later substantially modifies Firefox's User Interface (UI). Although the overall design is refreshed, tabs have been redesigned to float as pills and are no longer connected to the address bar.

The goal of Positron 2 is to restore connected tabs while making minimal changes to the Nova UI.

Floating tabs disrupt the visual connection between the active tab and its controls. The back and forward buttons, for example, can appear to navigate between tabs. Connecting the active tab to the navigation toolbar makes it immediately apparent that these buttons navigate through the tab's browsing history. This follows the same design principle that led Firefox to [place tabs on top](https://www.youtube.com/watch?v=HmgtW2Iw-kE) in version 4 more than a decade ago.

Positron does not modify context menus, icons, or UI control positions. In dark mode, the active tab and toolbars use a custom shade of gray that matches the theme. It is also compatible with other Firefox themes and UI densities. The latest [`userChrome.css`](userChrome.css) supports Firefox 157+ on Linux, macOS, and Windows.

## Screenshots

Before (Nova UI):

![Nova UI Light](img/nova-light.png)
![Nova UI Dark](img/nova-dark.png)

After (Positron 2):

![Positron 2 Light](img/positron-2-light.png)
![Positron 2 Dark](img/positron-2-dark.png)

## Installation

1. Go to `about:profiles` in the address bar
2. Open the Root Directory for the profile in use
3. Create a `chrome` folder in the root directory
4. Copy the [Positron `userChrome.css`](userChrome.css) into the `chrome` folder (so that the directory hierarchy is `<root>/chrome/userChrome.css`)
5. Go to `about:config` in the address bar
6. Search the preference names for `legacyUser`
7. Toggle `toolkit.legacyUserProfileCustomizations.stylesheets` and set it to `true`
8. Restart Firefox
