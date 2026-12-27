# Ruzifa Health demo data

Demo content for the **Ruzifa** WordPress theme and the **Ruzifa Core** plugin.
Ruzifa Core reads these files when you import a demo with **One Click Demo Import**
(WordPress admin: Appearance, Import demo).

## What is here

| Path | What it holds |
|---|---|
| `content.xml` | Pages, health guides, services, doctors, locations, conditions, events, FAQs, forms, menus and Elementor templates |
| `widgets.wie` | Sidebar and footer widgets |
| `customizer.dat` | Theme settings and Ruzifa Core settings |
| `media/` | The images the content uses, in the same folders as `wp-content/uploads` |
| `previews/` | One preview image for each of the 15 home demos |
| `manifest.json` | Build date and the list of demos |

## How the import uses it

* Every image in `content.xml` downloads from `media/` in this repository.
* Links in the content keep the live demo address (`https://ruzifahealth.devhafizur.com`).
  After the import, Ruzifa Core changes them to the new site's address.
* Image and page IDs in the settings are saved as `rz-media:<path>` and `rz-page:<slug>`
  and matched to the imported items after the import.
* All 15 home demos share the same content. The demo you pick becomes the home page.

To load the files from somewhere else, use the `ruzifa_core_demo_files_url` filter in a child theme or plugin.

## Updating the package

The package is built from the master site with a private build script, which also removes the admin account, comments and real email addresses. Replace the files in this repository with the new build and commit.

The demo contains no real patient, doctor or clinic data. Names, phone numbers and addresses are fictional.
Photo licenses are listed in `CREDITS.md`.
