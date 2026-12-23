# IG Follow Checker

A bookmarklet that shows who doesn't follow you back on Instagram, and who you don't follow back.

## Install

Go to [thanhk.com/projects](https://thanhk.com/projects) and drag the **IG_FOLLOW_CHECKER** button to your bookmarks bar.

Bookmarklets don't update themselves. To get a new version, delete the old bookmark and drag the button again.

**Without installing:** paste the contents of [`src/bookmarklet.js`](src/bookmarklet.js) into the DevTools console on instagram.com.

## Usage

1. Log in to [instagram.com](https://www.instagram.com) and open the profile you want to check.
2. Click the bookmarklet and wait for the lists to load.
3. Switch between tabs: **Don't follow me back**, **I don't follow back**, **Followers** and **Following**.
4. Export a list as JSON, @usernames or CSV.

Outside a profile page, it uses the last username you checked, or asks for one. Use **Change user** to switch.

## Privacy

Everything runs in your browser using your existing Instagram session. Requests only go to `www.instagram.com`, which you can confirm in the DevTools Network tab. The last username you checked is saved in your browser's local storage.

## Troubleshooting

| Problem | Try |
|---------|-----|
| `Could not find userId` | Check the spelling and that you're logged in |
| `HTTP 404` | Reinstall to get the latest version |
| `Unexpected API response` or `HTTP 429` | You may be rate limited. Wait a few minutes and try again |

You can only check private accounts that you follow, and very large accounts may hit rate limits. This tool relies on Instagram's internal APIs, which can change without notice. If it stops working, please [open an issue](https://github.com/thanhk/ig-follow-checker/issues).

## License

[MIT](LICENSE). Made by [Steven Khuu](https://thanhk.com). See the [changelog](CHANGELOG.md) for release notes.
