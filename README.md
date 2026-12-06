# Local Stellantis Login

This project lets users of the [Stellantis Vehicles HACS integration](https://github.com/andreadegiovine/homeassistant-stellantis-vehicles) run the login helper on their own hardware instead of using the shared, externally hosted service. The vehicle integration is the main project: it supplies the entities, vehicle data and commands. This add-on only runs the browser-login step on your own Home Assistant machine.

**Release candidate, not a stable release.** This standalone packaging combines tested login-recovery changes and newly locked dependencies. Native amd64 and aarch64 builds, including bundled Chromium startup, have passed. The source-built 0.3.0-rc.2 candidate completed a real MyPeugeot login on amd64 with Home Assistant 2026.9.4; see [test scope](docs/TESTING.md). A real aarch64 login, restart recovery and long-term token renewal remain unverified.

## Home Assistant OS installation

[Add this app repository to Home Assistant](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FFiraSenax%2Fstellantis-login-worker)

1. Add the repository using the link, or enter `https://github.com/FiraSenax/stellantis-login-worker` under the app/add-on store's repository settings.
2. Install **Stellantis Login Worker**, then start it. This preview builds from source on your host; public prebuilt images are not yet provided, and installation may take several minutes.
3. Read the internal helper URL from the add-on log. In the HACS integration's login form, enter that address in **Login service URL** before entering credentials. Do not use an internal hostname copied from another installation.
4. Sign in and confirm that the integration loads. Integration versions supporting persistent login-service preferences can save the address in **Reconfigure > Global preferences** before reauthentication. Older versions save it when setup succeeds. Automatic Supervisor discovery depends on integration support; entering the URL manually remains supported.

The default configuration does not publish a host port. Your email and password are submitted to your local worker, which contacts Stellantis. We do not operate a shared login server. Vehicle data and token renewal still require Stellantis services.

[Projektübersicht auf frank.cloud (EN)](https://frank.cloud/projects/stellantis-login-worker) · [Installation auf Deutsch](https://firasenax.github.io/stellantis-login-worker/de.html) · [Installation in English](https://firasenax.github.io/stellantis-login-worker/)

See [add-on documentation](stellantis_login_worker/DOCS.md) for troubleshooting and [dependency maintenance](docs/DEPENDENCIES.md) for updates. [Architecture](docs/ARCHITECTURE.md), [validation](docs/TESTING.md), [release process](docs/RELEASING.md) and [contribution guidance](CONTRIBUTING.md) describe the maintenance workflow.

## Development

```sh
python3.11 -m venv .venv
. .venv/bin/activate
pip install --require-hashes -r stellantis_login_worker/requirements.txt
pip install pytest pytest-asyncio
pytest -q stellantis_login_worker/tests
python stellantis_login_worker/tests/smoke_worker.py
```

Tests use synthetic credentials and fake browser/provider responses. CI also builds test images for amd64 and aarch64. Builds do not publish images automatically.

## License and origin

Based on Kilian Taubmann's MIT-licensed [StellantisHAAddon](https://github.com/ktaubmann/StellantisHAAddon). Original copyright and license notices are retained in [LICENSE](LICENSE) and [NOTICE](NOTICE), including inside built images. This repository distributes only the login worker; it does not vendor the vehicle integration or copy code from the unlicensed worker-v2 project. Upstream improvements remain submitted separately.

Python dependencies, Chromium and the base operating system retain their own licenses and notices; the MIT license here does not relicense those components. This is an independent community project, not an official Stellantis product. Project licensing does not grant Stellantis trademark rights or permission under the provider's service terms.
