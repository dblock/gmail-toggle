# Changelog

## 0.6.3 (Next)

* [#38](https://github.com/dblock/gmail-toggle/pull/38): Pin GitHub Actions to commit SHAs, and have Dependabot update npm-package-release and its release workflow in one pull request - [@dblock](https://github.com/dblock).
* Your contribution here.

## 0.6.2 (2026/11/27)

* [#29](https://github.com/dblock/gmail-toggle/pull/29): Show hidden read mail while any message is selected or under the keyboard cursor, so selecting all and deleting never touches mail you can't see - [@dblock](https://github.com/dblock).
* [#30](https://github.com/dblock/gmail-toggle/pull/30): Hide GMail's link to select every conversation, including those on other pages, while read mail is hidden - [@dblock](https://github.com/dblock).
* [#31](https://github.com/dblock/gmail-toggle/pull/31): Show only the selected read messages, not the whole list, so checking a conversation doesn't move the rows under the pointer - [@dblock](https://github.com/dblock).
* [#33](https://github.com/dblock/gmail-toggle/pull/33): Hide the read message you just opened when you go back, and block keyboard shortcuts that would change a hidden message under the cursor instead - [@dblock](https://github.com/dblock).

## 0.6.1 (2026/11/26)

* [#28](https://github.com/dblock/gmail-toggle/pull/28): Rename the extension to Toggle Read and Unread Labels and Mail in GMail, and describe what it hides - [@dblock](https://github.com/dblock).

## 0.6.0 (2026/11/26)

* [#21](https://github.com/dblock/gmail-toggle/pull/21): Install from the Chrome Web Store, and document uploading releases to it - [@dblock](https://github.com/dblock).
* [#22](https://github.com/dblock/gmail-toggle/pull/22): Add Chrome Web Store screenshots and promo tiles, generated from the demo with `npm run store-images`, and a narrated explainer video - [@dblock](https://github.com/dblock).
* [#23](https://github.com/dblock/gmail-toggle/pull/23): Fix [#7](https://github.com/dblock/gmail-toggle/issues/7): keep the toolbar button when GMail shows a label, category, or search - [@dblock](https://github.com/dblock).
* [#24](https://github.com/dblock/gmail-toggle/pull/24): Show a closed envelope on the toolbar button while read categories and labels are hidden, and an open one while everything is shown - [@dblock](https://github.com/dblock).
* [#25](https://github.com/dblock/gmail-toggle/pull/25): Fix [#9](https://github.com/dblock/gmail-toggle/issues/9): show the button next to "+" in the Labels header too, and choose the message toolbar, the Labels header, or both from the extension's popup - [@dblock](https://github.com/dblock).
* [#26](https://github.com/dblock/gmail-toggle/pull/26): Replace the README demo with a new recording of both buttons, hiding read labels and mail, and opening a label; regenerate the Chrome Web Store images and the video from its stills; and record it with `npm run record-demo` - [@dblock](https://github.com/dblock).
* [#27](https://github.com/dblock/gmail-toggle/pull/27): Fix [#1](https://github.com/dblock/gmail-toggle/issues/1): choose whether the button hides read labels and categories, read mail, or both from the extension's popup - [@dblock](https://github.com/dblock).

## 0.5.0 (2026/11/26)

* [#13](https://github.com/dblock/gmail-toggle/pull/13): Remove Renovate configuration - [@dblock](https://github.com/dblock).
* [#14](https://github.com/dblock/gmail-toggle/pull/14): Test on current Node.js with current GitHub Actions and fix the corrupt `package-lock.json` - [@dblock](https://github.com/dblock).
* [#15](https://github.com/dblock/gmail-toggle/pull/15): Lint code, Markdown, and spelling, and clean up documentation - [@dblock](https://github.com/dblock).
* [#16](https://github.com/dblock/gmail-toggle/pull/16): Speed up CI - [@dblock](https://github.com/dblock).
* [#19](https://github.com/dblock/gmail-toggle/pull/19): Remember whether read categories and labels are hidden when GMail reloads, and hide read labels that GMail renders later - [@dblock](https://github.com/dblock).
* [#20](https://github.com/dblock/gmail-toggle/pull/20): Release with [npm-package-release](https://github.com/dblock/npm-package-release) from a manually dispatched workflow - [@dblock](https://github.com/dblock).

## 0.4.0 (2025/03/04)

* Added tooltip on button hover - [@dblock](https://github.com/dblock).
* Renamed to gmail-toggle - [@dblock](https://github.com/dblock).
* Removed `activeTab` and `scripting` permissions - [@dblock](https://github.com/dblock).

## 0.3.0 (2025/03/02)

* Preserves parent read nodes - [@dblock](https://github.com/dblock).
* Toggles read/unread - [@dblock](https://github.com/dblock).
* Added tests - [@dblock](https://github.com/dblock).

## 0.2.0 (2025/03/01)

* Reduce the amount of permissions required - [@dblock](https://github.com/dblock).

## 0.1.0 (2025/03/01)

* Initial public release - [@dblock](https://github.com/dblock).
