# Changelog

## v1.11.1

- The floating glass on phones bends what is behind it, and the service switcher is clear glass (kit 1.16.1).

## v1.11.0

- A new phone layout (kit 1.16): the top bar is only its buttons, floating as glass, and the tab bar is a floating glass pill; both slide away while you scroll down. The menu fits the visible screen and closes with a tap beside it, a swipe, Esc or its X.

## v1.10.2

- The sidebar and the content move together: the sidebar grows and shrinks in its frame while the content changes size at the same speed (kit 1.15.2).

## v1.10.1

- The folded sidebar is remembered from the first moment on every site, opens at once, and shows only icons when folded; the glass costs less to draw (kit 1.15.1).

## v1.10.0

- Calmer glass: no sheen or bright rim, and the inner panels are solid again; on computers the sidebar floats and folds to a rail of icons that opens when you point at it (kit 1.15).

## v1.9.0

- Liquid glass: frames, bars, menus and buttons are clear glass with a light rim; in Chrome and Edge what is behind bends around their edges (kit 1.14).

## v1.8.1

- The backdrop's light is as gentle in every theme colour as in orange (kit 1.13.1).

## v1.8.0

- Split follows the theme colour chosen in the dashboard (kit 1.13), with Bree Serif titles and dark grey text in the light theme.

## v1.7.0

- Every address comes from the platform file (kit 1.12), so Split runs on any domain; notices go to the blog only when it is installed.
- The notify secret is no longer in the repository (`config/notify.example.php` shows the format); deploy uses this server's PHP-FPM and web user.

## v1.6.4

- Page headings are a real frame with its inner panel; the main page's heading has the orange ring around the panel, as on widgets (kit 1.11.1).

## v1.6.3

- Page headings sit in a frame of their own; the group list's has the orange ring (kit 1.11).

## v1.6.2

- Background: large soft orange blobs that fade in, drift and fade out, lighting only the glyphs (kit 1.10).

## v1.6.1

- New background: embers from orange to yellow that move away from the pointer, so you can chase them (kit 1.9).

## v1.6.0

- Svenska, English och Nederlands: webbläsarens språk som standard, eller valt i kontomenyn.
- The account menu is the same in every app: Account, the app's own items, Language, Theme, Sign out.

## 1.4.0

- The PlainShow sidebar: your groups in it, and you at its foot with the account menu; a drawer on phones. The glyph backdrop behind the page. Kit 1.1.

## 1.3.1

- plainshow-kit 1.0.

## 1.3.0

- The Split API is reachable at plainshow.se/api/split/v1 with a personal API token, through core's gateway.
- `/api/v1/openapi.json` describes the API.

## 1.2.1

- Outfit for all text and the serif for titles (kit 0.5).

## 1.2.0

- Dashboard widget `split.balances`: what you owe and are owed per group, served to Core over a signed request.
- Served at split.plainshow.se with a Let's Encrypt certificate; the vhost lives in `ops/plainshow-split.conf`.

## 1.0.0

- Split moves out of the blog into its own PlainShow extension, with its own database.
- Amounts in whole öre, equal, amount and percent splits, the fewest settling payments with Swish links, payment history and an activity log.
- Only group members see a group. The creator renames, removes people and deletes; expenses are changed by whoever added or paid them.
- Nobody can leave or be removed while they owe or are owed money.
- CSRF on every change, prepared statements throughout, sessions on Split's own cookie.
