[`grip`](https://github.com/joeyespo/grip) is an excellent tool that renders a live preview of your
GitHub Markdown content locally as you edit the source. It pulls in all of the styling data
directly from GitHub to guarantee a faithful rendering of how your content will look once pushed to
GitHub. This tool runs on Windows and Mac OS X.

Links
-----
- [Grip Repo](https://github.com/joeyespo/grip/)


Working Around The GitHub API Rate Limit
----------------------------------------
Because `grip` uses GitHub assets to drive render styles, intensive local editing sessions can hit
GitHub's API rate limit. When this happens, your local browser will show an error page instead of
your Markdown content. You can fix this using the workaround described in
[Issue 35](https://github.com/joeyespo/grip/issues/35#issuecomment-191944696).

__Windows__: Note that once you've generated your GitHub access token following these instructions, you can
create the `settings.py` file in `%HOME%\.grip` (if you have the environment variable `HOME`
defined) or `%USERPROFILE%\.grip`.
