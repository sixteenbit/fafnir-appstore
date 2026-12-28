# Calibre-Web Automated

A self-hosted ebook library built on Calibre. Books dropped into the ingest folder are imported automatically, and you can read them in the browser, send them to a Kindle, or sync them with Kobo, KOReader and OPDS apps.

## First sign-in

- Username: `admin`
- Password: `admin123`

**Change the password right away**, and before exposing the app to the internet.

## Folders

These live in the app's data folder on the Tipi host:

- `data/ingest`: drop new books here. **Files are deleted after import**, so only ever put copies in it.
- `data/library`: the Calibre library. CWA creates a new one on first start. To use an existing library, stop the app and copy in the whole folder, including `metadata.db`.
- `data/config`: settings, users and logs. Books placed in `data/config/originals` are imported as copies and left untouched.

Keep the library and config on local disk. Both use SQLite databases, which can lock up or corrupt on NFS and SMB shares.

## Exposing the app

- Cloudflare's free plan limits each request to 100 MB. Add larger files through the ingest folder.
- Kobo, KOReader and OPDS apps can't get through a login gateway such as Cloudflare Access. Exclude `/kobo`, `/kosync`, `/opds` and `/api/sync` from it.
