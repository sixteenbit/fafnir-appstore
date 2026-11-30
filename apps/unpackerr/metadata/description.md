# Unpackerr

Unpackerr is a lightweight daemon that **automatically extracts completed
archives** (rar, zip, etc.) so your media manager can import them, then cleans
up the extracted files afterward. It integrates with **Sonarr, Radarr, Lidarr
and Readarr** (Whisparr is configured as a Radarr instance).

The app tile opens Unpackerr's **web UI on port `5656`**: dashboard, extraction
history, logs, and settings. The same server also serves an HTTP API and
Prometheus metrics.

## First login

On first start Unpackerr generates a **temporary password** for the user
`admin` and prints it **once** in the app's logs (look for
`Generated temporary UI password`). Log in with it, then change the password in
the UI.

Settings you change in the UI, the hashed password, API keys and the extraction
history are saved in the app's data folder (`/config` in the container), so
they survive restarts and updates.

## Media folder (no setup needed)

Unpackerr mounts the same `${ROOT_FOLDER_HOST}/media` folder as the official
Runtipi *arr apps, exposed inside the container at `/media`. Because Sonarr and
Radarr use the identical `/media` path, the download locations they report line
up automatically. There's nothing to configure. (Set your Runtipi **storage /
root folder** in Settings if you haven't already.)

It runs as user `1000:1000` to match the files the official *arr apps write.

## Connecting your *arr apps

Fill in the **Sonarr** and/or **Radarr** URL + API key in the install form
(find the key under Settings → General → API Key in each app). On the Tipi
network you can reach another app by its id, e.g. `http://sonarr:8989` and
`http://radarr:7878`. Leave a pair blank to skip that app.

The install form sets the first Sonarr and Radarr instance through environment
variables, so those two instances are **locked** in the web UI (even when the
fields are blank). Change them here instead. Lidarr, Readarr, Whisparr and
additional Sonarr/Radarr instances can be added from the web UI.

## Prometheus metrics

`/metrics` requires an API key with the `system:metrics:read` permission. Create
one in the web UI and send it as `Authorization: Bearer <key>` or `X-Api-Key`.

Source: https://github.com/Unpackerr/unpackerr · Docs: https://unpackerr.zip
