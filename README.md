# Medicine Box for Home Assistant

A retro medicine cabinet for your dashboard. It counts down your household's medicines and tells you when it's time to go to the pharmacy.

> [!CAUTION]
> This is a project in active development and may not be stable; use at your own risk and back up often!

![Medicine Box with example medicines](screenshot.png)

## What it does

- Counts down scheduled medicines by itself and shows how many days are left
- Lists what to pick up, when you need it by, and what's coming up next
- Sends daily phone reminders until you mark a refill as picked up (optional)
- Tracks as-needed medicines with a "Used" button
- Handles tablets, inhalers, pump bottles, drops, liquids, creams, patches and injections
- Warns a week sooner when a prescription has no refills left
- Shares one list across everyone's devices

It's a single HTML file. No add-ons, accounts or outside services.

## What you need

- A recent Home Assistant. It was tested on 2026.12. If yours is too old, the page says so.
- An administrator login for anyone who makes changes. Other logins can only look.
- For reminders: the Home Assistant app on each phone, and `automation: !include automations.yaml` in `configuration.yaml`, which is there by default.

## Install

1. Open `medicine-box.html` in a text editor, search for `PEOPLE_AT_HOME`, and change the names. Do this before adding medicines.
2. Put the file in your Home Assistant config folder at `www/medicine/medicine-box.html`. If you had to create the `www` folder, restart Home Assistant.
3. Add a **Webpage** card to a dashboard with this URL:

   ```
   /local/medicine/medicine-box.html
   ```

4. For phone reminders, choose **Turn on phone reminders** at the bottom of the page, then send yourself a test.

Opened outside a dashboard, it shows example medicines and saves nothing.

## Update

Replace the file, then add `?v=2` to the end of the card's URL, and raise the number each time. Otherwise your browser may keep showing the old version. Your medicines stay put, but you'll need to set the names again.

## How it counts

It starts from your last count and assumes every scheduled dose is taken:

| Time | Counted at |
|---|---|
| Morning | 8 AM |
| Noon | 12 PM |
| Evening | 6 PM |
| Bedtime | 10 PM |

Skipped or extra doses throw it off, so check the bottle now and then and use **Fix count**.

## Privacy

- Your medicines are stored in Home Assistant, not in the HTML file. Anyone with a login to your Home Assistant can see them.
- Files in `www` can be opened without logging in. That includes the names you set in step 1, so use nicknames if that matters to you.
- Reminders leave out medicine names unless you turn them on. They travel through the Home Assistant app's normal notification service.

## Remove it

1. Remove each medicine from its **Edit** screen. That erases its details from Home Assistant.
2. Choose **Change reminders**, then **Turn off**. That deletes the automation and date helpers it made.
3. Delete the card and the file.

Older Home Assistant backups will still include whatever was saved when they were made.

## Please read

This is a home project, not a medical device. Its counts are estimates. Don't use it to decide whether a dose was taken or how much to take. Follow the label, and ask a pharmacist if you're unsure.

It keeps its list in storage that Home Assistant built for its own interface, so a future update could break it. Print the list now and then as a backup.

## Credits

Fonts included in the file: [Yellowtail](https://fonts.google.com/specimen/Yellowtail) (Apache License 2.0) and [Zilla Slab](https://fonts.google.com/specimen/Zilla+Slab) (SIL Open Font License).
