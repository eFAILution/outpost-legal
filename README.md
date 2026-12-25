# Outpost legal and support pages

The public privacy, terms and support pages for the Outpost app. Live at
[efailution.github.io/outpost-legal](https://efailution.github.io/outpost-legal/).

Plain HTML and one `style.css`. No build step. A push to `main` goes live.

## Don't break these addresses

People may already have links to them. Never rename or move them.

- `/`
- `/support`
- `/privacy`
- `/terms`

The last three also work with `.html` on the end. Links to a single answer, like
`/support#delete-account`, should keep working too.

## Before you change a page

- **Say only what the app does today.** Try the steps in the app first.
- **Change the date** at the top of the privacy policy or terms when their meaning changes.
- **Look at it on a phone**, in light and dark, with large text.

Look at your changes with `python3 -m http.server`, then visit
`localhost:8000/support.html`. The short addresses only work on the live site.
