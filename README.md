# AmneziaWG for Windows with outbound adapter selection

This unofficial fork of the [AmneziaWG Windows client](https://github.com/amnezia-vpn/amneziawg-windows-client) adds an outbound adapter setting per tunnel.

## Why this fork exists

When another VPN such as v2rayN owns the Windows default route, AmneziaWG can bind its UDP socket to that VPN's adapter even when Windows has a more specific route to the AmneziaWG server. This fork lets you explicitly select Wi-Fi, Ethernet, or a visible virtual adapter for the UDP connection to the server. Routes to networks inside the AmneziaWG tunnel are still controlled by `AllowedIPs`.

**По-русски:** форк сделан, чтобы трафик AmneziaWG до сервера мог идти напрямую через выбранный адаптер, пока другой VPN, например v2rayN, продолжает работать.

## How to use

1. Import a tunnel configuration.
2. Open **Edit → Outbound adapter**, choose an adapter, and save.
3. Activate the tunnel.

**Automatic** keeps the upstream behavior. An explicit choice is saved by adapter GUID. If the selected adapter becomes unavailable, the tunnel waits for it instead of switching to another network. Hidden devices and filter drivers are omitted from the list.

## Build an MSI

On Windows, run these commands from the fork checkout:

```powershell
.\build.bat
.\installer\build.bat
```

The first script builds the client and downloads its tools. If Windows `tar` cannot extract the Go ZIP, install 7-Zip in its default location and rerun the build. The second script builds the unsigned MSI packages in `installer\dist`. Use the `amd64` package for x64 Windows.

The client uses a pinned revision of the [companion tunnel backend fork](https://github.com/Mifody-07/amneziawg-windows).

## Documentation

In addition to this [`README.md`](README.md), the following documents are also available:

- [`adminregistry.md`](docs/adminregistry.md) &ndash; A list of registry keys settable by the system administrator for changing the behavior of the application.
- [`attacksurface.md`](docs/attacksurface.md) &ndash; A discussion of the various components from a security perspective, so that future auditors of this code have a head start in assessing its security design.
- [`buildrun.md`](docs/buildrun.md) &ndash; Instructions on building, localizing, running, and developing for this repository.
- [`enterprise.md`](docs/enterprise.md) &ndash; A summary of various features and tips for making the application usable in enterprise settings.
- [`netquirk.md`](docs/netquirk.md) &ndash; A description of various networking quirks and "kill-switch" semantics.
- [`userregistry.md`](docs/userregistry.md) &ndash; A list of registry keys settable by the user for changing the behavior of the application.

## License

This repository is MIT-licensed.

```text
Copyright (C) 2018-2022 WireGuard LLC. All Rights Reserved.

Permission is hereby granted, free of charge, to any person obtaining a
copy of this software and associated documentation files (the "Software"),
to deal in the Software without restriction, including without limitation
the rights to use, copy, modify, merge, publish, distribute, sublicense,
and/or sell copies of the Software, and to permit persons to whom the
Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
DEALINGS IN THE SOFTWARE.
```
