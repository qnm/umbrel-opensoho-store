# QNM Umbrel Community App Store

A community app store for [umbrelOS](https://umbrel.com) containing the following apps:

## Apps

### OpenSOHO

Lightweight network management system for small office/home office (SOHO) environments, designed to manage 2 to 20 OpenWRT-based network devices.

- **Website:** https://github.com/rubenbe/opensoho
- **Version:** 0.16.0

### lldpd

Runs LLDP on your Umbrel so switches and access points can see it. No web UI.

- **Website:** https://lldpd.github.io
- **Version:** 1.0.22

## Installation

Add this app store to your Umbrel by entering the GitHub URL of this repository in the umbrelOS Community App Stores section.

## Notes

- The OpenSOHO shared secret comes from your Umbrel's unique app seed. It stays the same across restarts, is unique to your installation, and is not the admin password. See [OpenSOHO shared secret](#opensoho-shared-secret).
- The admin account `admin@opensoho.local` is created on first launch. Its password is shown in Umbrel.
- Point your OpenWRT devices at port `18090`, for example `http://<umbrel-ip>:18090`. Port `8090` is the web UI and requires your Umbrel login, so devices cannot use it.
- PocketBase data is persisted in the app data directory.

## OpenSOHO shared secret

Devices use the shared secret once, to register. To read it, open the umbrelOS terminal (**Settings > Advanced settings > Terminal**) and run:

```sh
sudo docker inspect --format '{{range .Config.Env}}{{println .}}{{end}}' qnm-opensoho_server_1 | grep OPENSOHO_SHARED_SECRET
```

On the device, enter the value after `=` as the shared secret in the OpenWISP settings.

Before `0.16.0-patch.1`, the shared secret was the admin password. After you update:

- Devices that are already registered use their own key and keep working.
- New devices, and devices still waiting to register, need the new secret.
- A device you register again needs the new secret. It can show up in OpenSOHO as a new device, because its key is made from the secret.
