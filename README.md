# IG Follow Checker

A browser bookmarklet to analyze your Instagram followers and following lists. Find out who doesn't follow you back, who you don't follow back, and more.

## Features

- **Privacy-first**: Runs entirely in your browser - no data sent to external servers
- **Modal UI**: Clean interface that overlays on Instagram
- **Multiple views**: Tabs for different comparisons (don't follow back, mutual, etc.)
- **Export options**: Copy as JSON, @usernames list, or download as CSV
- **Rate-limited**: Built-in delays to avoid Instagram rate limits

## Security & Privacy

This bookmarklet is designed with transparency in mind:

- **Runs locally**: All code executes in your browser on the Instagram page
- **Direct API calls**: Only communicates with Instagram's own GraphQL endpoints
- **No external servers**: Your follower data never leaves your browser
- **No tracking**: No analytics, logging, or data collection
- **Open source**: Full source code is readable and auditable

### How to Verify

1. Open your browser's DevTools (F12) → Network tab
2. Run the bookmarklet
3. Verify all requests go to `www.instagram.com` only

## Installation

### Option 1: Drag and Drop (Easiest)

Visit [my portfolio](https://stevenkhuu.com/projects) and drag the bookmarklet button to your bookmarks bar.

### Option 2: Manual Installation

1. Copy the minified code from `dist/bookmarklet.min.js` (or minify `src/bookmarklet.js`)
2. Create a new bookmark in your browser
3. Paste the code as the URL (must start with `javascript:`)

## Usage

1. Log into Instagram in your browser
2. Navigate to any Instagram page
3. Click the bookmarklet in your bookmarks bar
4. Wait for the data to load (may take a moment for large accounts)
5. Browse the tabs to see different comparisons
6. Export data using the action buttons

## Tabs Explained

| Tab | Description |
|-----|-------------|
| Don't follow me back | People you follow who don't follow you |
| I don't follow back | People who follow you that you don't follow |
| Followers | Your complete followers list |
| Following | Your complete following list |

## Export Options

- **Copy JSON**: Full data with usernames and display names
- **Copy @usernames**: Simple list of @handles
- **Download CSV**: Spreadsheet-compatible format

## Troubleshooting

### "Failed to get user ID"
- Ensure you're logged into Instagram
- Check the username is spelled correctly

### "Unexpected API response"
- Instagram may have rate-limited you
- Wait a few minutes and try again

### Bookmarklet doesn't work
- Make sure you dragged it to the bookmarks bar (not just clicked)
- Ensure you're on an Instagram page

### Incomplete results
- Very large accounts (10k+ followers) may hit rate limits
- The script includes delays to minimize this

## Limitations

- Uses Instagram's internal APIs which may change without notice
- Cannot access private accounts you don't follow
- Rate limits may apply for very large accounts

## Development

```bash
# Clone the repo
git clone https://github.com/thanhk/ig-follow-checker.git

# The source is in src/bookmarklet.js
# No build step required - it's vanilla JavaScript
```

## Versioning

This project uses [Semantic Versioning](https://semver.org/). See [CHANGELOG.md](CHANGELOG.md) for release notes.

## License

MIT License - See [LICENSE](LICENSE) for details.

## Author

Created by [Steven Khuu](https://stevenkhuu.com)
