# Before the site goes live on teodorolab.mcgill.ca

This copy of the site is a **beta preview** and is hidden from search engines.
Before uploading it to McGill, do these two things, or Google will never list the lab site:

1. **Delete `robots.txt`** from the site folder.
2. **Remove the "noindex" line** from the top of each page (`index.html`, `research.html`, `people.html`, `teaching.html`, `news.html`). Search for `noindex` and delete this line, along with the comment just above it:

   ```html
   <meta name="robots" content="noindex, nofollow">
   ```

3. Delete this file (`BEFORE-LAUNCH.md`).

Or ask Claude: "prepare the site for McGill launch" and it will do all three.
