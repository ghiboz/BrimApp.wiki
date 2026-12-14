# Accounts and calendars

Brim reads your events and tasks from the services you already use. It only **reads** (the one exception: ticking a Todoist task completes it), and passwords and tokens stay **encrypted on your PC**.

They're in the **Calendars and tasks** page of the [Settings](Settings): click the **⚙** in the Calendar panel, or choose **Settings…** in the notification area menu and go to **Calendars and tasks**.

## Adding an account

Click one of the buttons at the bottom:

### + Google

1. Press **Connect**: the browser opens.
2. Pick your Google account and grant access. Brim only asks to **read** the calendars.
3. Back in Brim, the account appears with all its calendars.

> If Google shows a warning that the app hasn't been verified, you can continue from **Advanced**: the access Brim asks for is read-only.

### + iCloud

You need an **app-specific password**, not your Apple ID password:

1. Go to [account.apple.com](https://account.apple.com) → **Sign-In and Security → App-Specific Passwords**, and create one (call it "Brim").
2. In Brim, type your **Apple ID** (email) and that password, then **Connect**.

Brim reads iCloud with the standard CalDAV protocol: recurring events, single changed occurrences, excluded dates and time zones are handled. **Subscribed calendars** (webcal) are listed too, switched off by default: tick them to see them.

### + iCal calendar

The address of any calendar published as **`.ics`** or **`webcal://`**: a published Outlook calendar, Google's "Secret address in iCal format", public holidays, sports schedules…

### + Todoist

Your **personal API token**: Todoist → **Settings → Integrations → Developer → API token**. Copy it and paste it into Brim.

## Choosing what to see

Every account lists its calendars (or, for Todoist, its projects) with a checkbox: tick the ones you want in Brim. The change is immediate.

## Turning an account off

Each account has a **checkbox in its header**. Untick it to turn the whole account off:

- its events or tasks disappear from Brim, and nothing is downloaded from it;
- its card shows "turned off", and its calendars or projects are hidden — but **kept as they are**.

Tick it again and everything comes back, with the same calendars and projects chosen. Handy for a work account during the holidays, or a second Todoist you only use sometimes.

## Colors

Each calendar or project has a **colored dot** on the right. Click it to:

- pick a color from the palette,
- choose **Other color…** for any color,
- or go back to the service's own color (Google, iCloud, Todoist) or to the default one.

The new color applies right away, without downloading anything again.

## Removing an account

The **bin** next to an account's name signs it out and deletes its saved tokens.

## Problems

If an account can't be read (expired password, revoked access, no connection), the calendar's bottom line says so and the Settings page shows the error next to the account. Usually removing it and adding it again fixes it.

**Google asks you to sign in again?** Until Google finishes verifying Brim, it makes the sign-in last about a week. Click **Sign in again** under the account: the browser opens, you confirm, and the account keeps its calendars and colors. To avoid it altogether, you can add a Google calendar with its **secret address in iCal format** (Google Calendar → the calendar's settings → Integrate calendar) using **+ iCal calendar**: that link doesn't expire.

## Where it's saved

The list of accounts is in `%LOCALAPPDATA%\Brim\accounts.json` (Google's sign-in in the `Tokens` folder), with passwords and tokens encrypted by Windows for your user only (DPAPI). See [Privacy and your data](Privacy-and-data).
