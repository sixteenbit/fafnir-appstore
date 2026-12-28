# Shelfmark

Searches for books and audiobooks, sends them to your download client, and drops finished books into Calibre-Web Automated (CWA), which imports them.

**Install this store's `calibre-web-automated` app first.** Shelfmark uses its ingest folder and its accounts.

## Setup

1. Create an API key with `openssl rand -hex 32` and enter it when installing.
2. Open Shelfmark and sign in with your CWA admin account. Do this once before connecting CWA, so that the API key has an admin account to act as.
3. In Shelfmark's settings, turn on a metadata provider. Open Library needs no key; Hardcover needs a free API key. Searches fail without one.
4. Turn on Prowlarr and add your download client. Use `http://<your-tipi-ip>:<port>` addresses.
5. In CWA, go to **Settings > Integrations > Add Shelfmark**. Enter `http://<your-tipi-ip>:8084` and the same API key, press **Test connection**, then turn the source on.

You can then type `/get` in CWA's search bar to find and request books.

## Download paths

Shelfmark must see finished downloads at the same path your download client reports. This app mounts `${ROOT_FOLDER_HOST}/media` at `/media`, like the official Runtipi download clients.

If your client uses a different path, add the same mount in this app's user config. For a client that maps `/mnt/downloads` to `/downloads`:

```yaml
services:
  shelfmark:
    volumes:
      - /mnt/downloads:/downloads
```

## Notes

- Keep **Hardlink Book Torrents** off. CWA deletes and changes files in its ingest folder, and a hardlink shares its contents with the file you are seeding.
- This is the lite image, without the built-in browser some direct-download sites need. Prowlarr and download clients work without it.
- The app can read CWA's config folder, including the key CWA uses to encrypt stored passwords.
