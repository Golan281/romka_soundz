# Romka Soundz

A website for a Tel Aviv DJ: music, a blog he could update himself, and a newsletter signup.

> Client project, 2022. No longer live. The Firebase project has been deleted, so any API key in the git history is revoked.
>
> This is one of my early projects. I've kept the code as I shipped it and added a short review of what I'd change today.

<img src="docs/desktop.jpg" alt="About page on desktop, with the DJ's photo and Hebrew biography" height="360"> <img src="docs/mobile.jpg" alt="About page on mobile, with the navigation in two columns" height="360">

## What I built

- **Self-service blog:** an admin page where the client could sign in with Google and publish posts with an image and a music embed, without needing a developer.
- **Newsletter signup:** validated with Yup, stored in Firestore, with an email to the client for each new subscriber.
- **Responsive design:** custom fonts, Hebrew right-to-left text and an animated background.
- **Delivery:** built from February to June 2022, adjusted after feedback, and deployed to Netlify and later Hostinger.

**Stack:** React 17, React Router 6, Firebase (Firestore, Auth, Storage), Yup, tsParticles

## What I'd do differently today

| In this code | What I'd do now | Why |
|---|---|---|
| `/admin` shows the form to any signed-in Google user | Check for an admin role, and keep the Firestore security rules in the repo with tests | The browser can't enforce access, and rules that live only in a console never get reviewed |
| The browser writes the notification email | Send it from a server-side function | Anything the browser can send, a visitor can forge |
| No automated tests | Test the signup and publishing flows first | `Sub.jsx` accepts a signup with the consent box unticked; one test would have caught it |
| Firebase config was hardcoded, then moved to environment variables | Use environment variables from the first commit | Git history is permanent |
| Commits like "v5.5", pushed straight to `master` | Small pull requests that explain why, with CI running the build and tests | The history should help the next developer |

## Run it locally

```bash
npm ci
REACT_APP_API_KEY=dummy npm start
```

The About and Music pages work. The blog, signup and admin login need a Firebase project of your own: set its ID in `src/config/fbaseCtrl.js` and the `REACT_APP_*` variables used there.
