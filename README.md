# IG Follow Checker

A bookmarklet that shows who doesn't follow you back on Instagram, and who you don't follow back.

## Install

Go to [thanhk.com/projects](https://thanhk.com/projects) and drag the **IG Follow Checker** button to your bookmarks bar.

Bookmarklets don't update themselves. To get a new version, delete the old bookmark and drag the button again.

**Without installing:** paste the contents of [`src/bookmarklet.js`](src/bookmarklet.js) into the DevTools console on instagram.com.

## Usage

1. Log in to [instagram.com](https://www.instagram.com) and open the profile you want to check. Anywhere else on Instagram, it checks your own account.
2. Click the bookmarklet and wait for the lists to load.
3. Switch between tabs: **Don't follow me back**, **I don't follow back**, **Unfollowed**, **Followers** and **Following**.
4. Search, or hide people you don't expect to follow you back.
5. Export a list as JSON, @usernames or CSV.

**Unfollowed** compares against your earlier checks in the same browser, so it's empty the first time. Accounts that were deactivated or deleted show up there too.

## Privacy

Everything runs in your browser using your existing Instagram session. Requests only go to `www.instagram.com`, which you can confirm in the DevTools Network tab. Your follower list from the last check, the people you hide and your settings are saved in your browser's local storage, and never leave your device.

## Troubleshooting

| Problem | Try |
|---------|-----|
| `Could not find userId` | Check the spelling and that you're logged in |
| `HTTP 404` | Reinstall to get the latest version |
| `Unexpected API response` or `HTTP 429` | You may be rate limited. Wait a few minutes and try again |

You can only check private accounts that you follow, and very large accounts may hit rate limits. This tool relies on Instagram's internal APIs, which can change without notice. If it stops working, please [open an issue](https://github.com/thanhk/ig-follow-checker/issues).

## License

[MIT](LICENSE). Made by [Steven Khuu](https://thanhk.com). See the [changelog](CHANGELOG.md) for release notes.
