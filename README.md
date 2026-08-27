# SingSaver login-flow mockup

Static, self-contained recreation of the [MHG x Ada SingSaver demo](https://mhg-singsaver-ada-demo.fly.dev/#rewards)
home page, plus a mocked three-step login journey.

**Live:** https://jiapengchua.github.io/singsaver-login-mockup/

## The flow

| Step | URL | Screen |
| --- | --- | --- |
| 1 | `/` | Home page. Click the round account icon, top right. |
| 2 | `?screen=login&redirect_uri=...` | SingSaver "Log in or sign up" page - Continue with Google, or email. |
| 3 | `?screen=google&client_id=...` | Google "Choose an account" - Jia Peng Chua / jiapeng.chua@ada.support. |
| 4 | `?login=true&name=jiapeng` | Back on the home page, signed in. |

Step 4 is the point of the prototype: the post-login landing carries
`login=true&name=<first name>` in the URL, and the page reads it back out to
render the signed-in header chip. Opening that URL directly renders the
signed-in state, so the link is shareable.

Each step pushes a real history entry, so browser back/forward work. The final
landing uses `replaceState`, so Back does not bounce into the Google screen.
The email path derives the name from the address' local part, so
`jiapeng.chua@ada.support` also yields `name=jiapeng`.

## Notes

- Everything is one file, `index.html` - no external assets, no build step.
  The SingSaver wordmark is rebuilt in CSS.
- The hero assistant bar is visual only. The live demo it copies talks to an Ada
  backend; a static page cannot, so it says so rather than faking an answer.
- Both imitation screens carry a visible "Mockup" label. No credentials are
  collected and nothing is submitted anywhere - the flow is entirely client-side.
- Card data (Citi Rewards, DBS Altitude, OCBC 365) is the sample catalogue from
  the source demo's `/api/cards`.
- Served from `file://` the null origin blocks `pushState`, so the params fall
  back to the hash: `#login=true&name=jiapeng`.
