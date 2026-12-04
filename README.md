# IMMS SAM: Outlook add-in

Outlook buttons for **IMMS SAM**, the matter and document management system of the ICAO South American (SAM) Regional Office. IMMS SAM runs on Microsoft 365 (Power Apps, SharePoint and Power Automate).

The add-in adds an **IMMS SAM** group to the Outlook ribbon with three buttons.

| Button | What it does |
|---|---|
| **Save to matter** | Opens the IMMS SAM app in a separate window, with the open email ready to file. |
| **Search matters** | Opens the IMMS SAM dashboard, where matters can be searched by number, title or country. |
| **IMMS Dashboard** | Opens the IMMS SAM dashboard. |

## How Save to matter works

1. The user opens an email in Outlook and selects **Save to matter**.
2. The add-in takes the identifier and the subject of the open email and opens the IMMS SAM app with them, as parameters of the app's web address. It does nothing else.
3. The user finds the matter in the app, opens it and selects **File this Outlook email here**.
4. The app runs the flow *IMMS - File emails* with the user's own Outlook and SharePoint connections. The email is saved as an `.eml` file in the matter's `Correspondence` folder and its attachments in `Documents`.
5. If the email is already in the matter, the app says so and saves nothing.

## What the add-in accesses

- **Permission requested:** `ReadItem`, the read item level.
- **Data read:** the identifier and the subject of the email that is open when the user selects the button.
- **Mailbox changes:** none. The add-in does not create, change, move, send or delete anything.
- **Network requests:** none, apart from loading the Office.js library from Microsoft.
- **Microsoft Graph and Entra ID:** not used. No app registration is needed.
- **Storage:** the add-in stores no data and no credentials.

Filing is done by the IMMS SAM app, inside Microsoft 365, with the signed-in user's own account and permissions. Confidential matters stay restricted to the Directorate and the matter team.

## Files

| File | Lines | Purpose |
|---|---|---|
| `manifest.xml` | 136 | Add-in definition: permission, buttons, labels, icons and the pages they open. |
| `taskpane.html` | 107 | The side panel. Reads the identifier and subject of the open email and opens the IMMS SAM app. |
| `open.html` | 20 | Opens the IMMS SAM app in a separate window. It only accepts the IMMS SAM app address. |
| `*.png` | | Button and add-in icons. |

The Outlook functions used are `item.itemId`, `item.subject`, `mailbox.convertToRestId` and `ui.displayDialogAsync`.

The files are served with GitHub Pages at `https://rcastillo-sam.github.io/imms-addin/`. This location is used for testing. The files can be moved to a hosting location chosen by ICAO ICT.

## Current status

- Version 1.0.0.2.
- Tested on 30 November 2026 in Outlook on the web and in classic Outlook for Windows.
- Installed only on the mailbox of the IMMS SAM administrator, for testing.
- Under review by ICAO ICT. It is not deployed to other users.

## Contact

IMMS SAM administrator: Roman Castillo Arce, ICT focal point, ICAO SAM Regional Office.
