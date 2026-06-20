# Not Following Back — Instagram Export Checker

A dead-simple, single-file web app that takes your Instagram data export and shows you
**everyone you follow who doesn't follow you back** — each with a direct link to their
profile so you can go unfollow them.

Everything runs **100% in your browser**. Your follower data is never uploaded anywhere —
there are no network calls, no servers, no dependencies.

## Usage

Just open `index.html` in any modern browser (double-click it, or serve the folder).
Then drop in your Instagram export and you're done.

### Getting your Instagram export

1. In the Instagram app: **Settings → Accounts Center → Your information and permissions → Download your information**
2. Choose **Download or transfer information → [your account] → Some of your information**
3. Under **Connections**, select **Followers and following**
4. Set **Format** to **JSON** (this matters), date range **All time**, and create the file
5. Instagram emails you a download link (usually within minutes). Download the `.zip`.

### Checking who doesn't follow you back

- Drop the `.zip` straight onto the page — no need to unzip it.
- (Or, if you've already unzipped it, drop the `following.json` and `followers_1.json` files.)
- You'll get a list of everyone who doesn't follow you back, with an **Open profile** link for each.

## How it works

The app reads `following.json` and `followers_*.json` from your export and computes
`following − followers`. Files like pending requests, close friends, and recently
unfollowed accounts are ignored. It includes a tiny built-in ZIP reader (using the
browser's native `DecompressionStream`), so there are zero external dependencies and it
works fully offline.

## Roadmap

- **Coming soon:** compare two exports to see who *unfollowed you* since your last export.
