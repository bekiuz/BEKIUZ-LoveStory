# BEKIUZ LoveStory

A mobile-friendly Uzbek interactive invitation maker. Create a personalized, multi-step romantic invitation and share it with a link.

## Pages

- `index.html` — landing page in a midnight-purple, starry visual style.
- `create.html` — form for the sender, recipient, occasion, optional date/place/photo and closing note.
- `story.html` — interactive invitation flow with welcome screens, Yes/No response, date and time selection, place choices, activity and gift choices, and a final plan summary.

## How it works

1. Open the home page and choose **Taklifnoma yaratish**.
2. Enter the sender and recipient names and personalize the invitation.
3. Copy the generated URL and send it to the recipient.
4. The recipient moves through the interactive steps and can share the invitation link.

## Current implementation

- Uzbek-first responsive layout.
- No account or backend required.
- Share URLs are generated with URL query parameters.
- Web Share API is used where available; clipboard fallback is provided.
- Optional public image URL can be added to the final invitation.
- Reduced-motion preference is respected for decorative animation.

## Important limitations

- Responses and choices are currently shown in the recipient's browser only. They are **not sent back to the creator** and are not stored on a server.
- Invitation data is encoded in the URL. Do not include private or sensitive information.
- Images must be reachable through a public URL. Direct file upload and permanent image hosting are not implemented.
- There is no database, login, analytics, or response dashboard yet.

## Run locally

Open `index.html` in a browser, or run a local static web server from the repository root.

## Deploy with GitHub Pages

The GitHub Actions workflow in `.github/workflows/pages.yml` deploys the repository root when changes are pushed to `feature/lovestory-v1-polish`. In the repository settings, Pages source should be set to **GitHub Actions**.
