# Romka Soundz

A promotional website for Roman Ostrovsky (Romka), a Tel Aviv DJ, with his music, a blog he could update himself and a newsletter signup.

> Client project, 2022. No longer live. The Firebase project has been deleted, so any API key in the git history is revoked.

<img src="docs/desktop.jpg" alt="About page on desktop, with the DJ's photo and Hebrew biography" height="360"> <img src="docs/mobile.jpg" alt="About page on mobile, with the navigation in two columns" height="360">

## Key features

- An admin page where the client could sign in with Google and publish posts with an image and a music embed, without needing a developer.
- A newsletter signup that saved each subscriber and sent a notification email.
- A responsive layout with custom fonts, right-to-left Hebrew text and an animated background.

Built with React, React Router, Firebase (Firestore, Auth, Storage) and Yup.

## Run it locally

```bash
npm ci
REACT_APP_API_KEY=dummy npm start      # http://localhost:3000
```

In Windows PowerShell, start it with `$env:REACT_APP_API_KEY="dummy"; npm start` instead. The key can be any text, but without one Firebase stops the app and every page is blank.

The site runs without Firebase, but its original project has been deleted, so the parts that depend on it no longer work:

| Page | Without Firebase |
| --- | --- |
| Home, About, Music | Work normally |
| Blog | Opens, but shows no posts |
| Subscribe | The form opens, but nothing is saved or emailed |
| Admin | The login button shows, but sign-in fails |

To bring them back, create your own Firebase project, then set its ID in `src/config/fbaseCtrl.js` and the `REACT_APP_*` variables used there.

## How it works

- `src/config/fbaseCtrl.js` is the only file that talks to Firebase. Components call its functions.
- `src/contexts/BlogContext.js` and `src/hooks/useBlog.js` share the blog posts between pages.
- Blog cards, music players and the animated background are loaded only when needed.

## History

Site designed and hand-coded from February to June 2022, adjusted after feedback, and deployed to Netlify and later Hostinger. Retired in 2027, when this README and the screenshots were added and the photo metadata was removed, with AI assistance. Two leftover config files were also removed and the lockfile was refreshed; the application logic is unchanged since 2022.

## What I'd do differently today

- Limit `/admin` to an admin role, and keep the Firestore security rules in the repo with tests. Hiding a form in the browser doesn't protect the data.
- Send the notification email from a server-side function. Anything the browser can send, a visitor can forge.
- Write tests from the start. The signup accepts people who haven't ticked the consent box, and one test would have caught it.
- Keep configuration in environment variables from the first commit, because git history is permanent.
- Pre-render the pages or use server-side rendering (SSR), to support SEO and link previews.
- Name the icon links in the footer, so screen readers can announce them.
- Work in small pull requests that explain why, with the build and tests running on each one.

## Where I am now

Here, any Google account could open the admin form. In a more recent client project, [liansofer.online](https://liansofer.online), the client edits through a git-backed CMS secured with multi-factor authentication. You can see that project and my other recent work at [golan.fm](https://golan.fm).

## Content rights

The texts, logo and photographs belong to Roman Ostrovsky or their respective owners. Please don't reuse them without permission.
