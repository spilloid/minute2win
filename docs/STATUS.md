---
title: Status and known issues
---

# Status and known issues

Version **0.6.1** updates the container builder and rebuilds the release packages. The VM and integration results below come from earlier builds. No new physical deployment is claimed. Release status does not imply that every hardware or integration path has been tested. The evidence and gaps are listed below. The server and helpers have automated checks; a disposable x64 UEFI VM has completed imaging and booted the installed Windows disk. The default profile reached the normal country-selection OOBE screen after a long setup delay; logs confirm automatic first-boot bootstrap success. The optional local-account profile reached the desktop automatically with verified admin membership and main-answer-file deletion. Next-logon password-change behavior and complete cached-XML cleanup remain unverified. No measured result supports the one-minute goal yet.

**Linux is experimental:** Debian preseed, Ubuntu Server autoinstall Proxmox-through-Debian and Bazzite AMD/Intel KDE boot/provisioning paths are implemented with automated server and simulated disk-policy checks. Bazzite has completed a native unattended UEFI VM install, automatic Plasma login, SSH access and an unarmed installed-disk reboot. Other installers, custom first-boot scripts and Proxmox conversion retain their prior verification limits. Existing Windows verification does not cover these paths. See [Linux installation](LINUX.md) for setup, limitations and VM validation steps.

The [Bazzite validation record](validation/2026-11-14-bazzite.md) tracks the native UEFI VM test.

The [2026-11-13 Linux server validation record](validation/2026-11-13-linux-server.md) lists the checks performed and their limits.

**Desktop companion:** native status icons are included for Windows, macOS and Linux. The host still runs separately. See [Desktop status icon](DESKTOP.md) for setup, signing and graphical validation limits.

**0.6.0 publication checks:** CI, packaged Linux/macOS smoke checks, Windows
signatures/timestamps and all eight asset hashes passed. Anonymous release,
download and guide checks also passed. These package/control checks do not
establish live IdP or new target-install coverage. The
[dated publication record](validation/2026-11-15-mcp-auth.md)
identifies the exact source and workflow runs.

## How this record is maintained

This page separates verified behavior, untested paths and unsupported features.
Missing manual hardware/integration coverage is documented here and in the
release notes; it does not require a GitHub pre-release designation. Run public
trials on disposable targets and keep the disk-erase warning in view.

When new tests complete, append dated evidence for the exact version, platform,
installer and test scope, then update this summary and the release notes. Retain
the original publication-time record so later tests are not presented as checks
that preceded release. A code or artifact change requires a new patch release;
new evidence about unchanged artifacts can update the existing documentation.

## Verification

**MCP and accounts (0.6.0):** native Windows protocol, role/image-scope,
media-job, persistence and signed mock-OIDC checks pass, including race checks.
Real MCP SDK clients connected over HTTP and stdio; browser tests exercised
one-login repeated arming, viewer restrictions, logout and phone/desktop layouts.
The Authentik and inactive Homelab rollout manifests render and pass static
policy checks. These are source/control checks: this release has not been
deployed to the live host or real Authentik tenant, and no new target install
was performed. See the [validation record](validation/2026-11-15-mcp-auth.md).

| Component | Evidence | Remaining work |
| --- | --- | --- |
| Deployment logic | Pester tests and a real WinPE engine run on a disposable 80 GB VM disk | Physical hardware validation |
| PowerShell compatibility | PowerShell 5.1 syntax lint and runtime in ADK WinPE | Other ADK versions and hardware |
| Server arm, boot, report and persistence rules | Go tests; race detector in CI | Operational validation on deployment hosts |
| Arm request protection (0.2.0) | Go tests for cross-origin refusal, JSON content type, the no-token host-name guard, loopback default, startup refusal and arm-time image checks; headless Chrome on Windows: a page on another origin could not arm, the console's own form could. One-time boot ticket: Go tests (a headerless GET leaves the arm; ticket single-use, secret, per arm, expires with it); headless Chrome: a page on another origin loading `/boot/<armed MAC>` by img, script, iframe and fetch consumed the arm on the previous build and not on this one, with the header check disabled in both to isolate the ticket | Playwright suite, PXE LAN harness (real iPXE following the chain) and VM run not repeated since this change |
| Console | Playwright flow, phone width, light/dark | Operator feedback |
| PXE policy and TFTP | Go tests plus real OVMF UEFI proxy DHCP and shim/iPXE TFTP from Windows | Port 4011 path, physical firmware and socket pressure |
| Simulated LAN | QEMU BIOS iPXE ROM, separate DHCP service; consume, ignore, re-arm checks | Physical BIOS/UEFI firmware and Secure Boot |
| Windows server | Native Go tests, console/API checks and UEFI VM PXE/deployment from Windows; signing verified for 0.1.1 | Concurrent clients and multi-interface validation |
| WinPE and Windows install | Automatic wimboot/WinPE, injected manifest, partition, verified download, DISM apply, bcdboot, reclaim and disk boot on one VM | Remaining setup checks and physical hardware |
| First boot and OOBE | Automatic bootstrap, normal OOBE and optional local-admin desktop logon on Windows 26300.9457 VM; main answer file deleted | Next-logon password-change behavior, cached XML and OEM-key behavior |
| Speed and hardware | One 4 GB/two-core VM: engine done at 359.4 s with remote 8.16 GB image | Physical machines and a local single-edition image; no one-minute claim |

Board reports are telemetry, not independent deployment verification. The simulated BIOS iPXE result covers the network front end. The separate OVMF UEFI run demonstrates imaging and Windows disk boot, with OOBE/first-boot limits stated above.

[Windows validation record](https://github.com/spilloid/minute2win/blob/main/docs/validation/2026-10-11-windows-server.md) documents the persistence fix, UEFI/WinPE run, timing and remaining setup limits.

## Known limitations

The original deployment issues are tracked in [#2](https://github.com/spilloid/minute2win/issues/2). Additional PXE validation items are listed here and in the development history.

| Issue | Impact | Workaround or next step |
| --- | --- | --- |
| Default-profile setup takes additional time | Board done precedes Windows setup and OOBE | Wait for installed-OS setup; validate OOBE and first-boot logs separately |
| Limited install coverage | One VM is insufficient to establish production readiness | Capture OOBE/first-boot evidence and validate physical machines |
| Windows 0.1.1 persistent arming ([#7](https://github.com/spilloid/minute2win/issues/7)) | Directory sync fails and degrades the server | Fixed in 0.1.2 source; for an older lab build, `-data ""` disables persistence |
| No default image or boot-asset host (changed in 0.2.0) | The server refuses to arm without `-image-base`; the WinPE builder, loader and static iPXE script stop without a base; the shipped profile is a template the server will not arm | Set your own `-image-base`, builder `-Base` (or `m2w-base`) and profile image URL/hash; 0.1.2 and earlier defaulted to the maintainer's restricted host |
| Older maintainer WinPE lacks auto-run | Boot can stop at a prompt | Build with this repository's builder, or manually launch the loader |
| OEM product keys may skip SetupComplete | First-boot bootstrap and logs may not run | No verified fallback; test a firmware-key machine |
| Report key available during manifest delivery window | A LAN host knowing the MAC can forge a board outcome | Isolate deployment traffic; verify the installed OS and logs |
| Static iPXE route repeats deployment | A forced network/USB-first boot can wipe again | Use server arms or a deliberate per-boot opt-in |
| Token can be switched off | Since 0.2.0, a network listener needs M2W_TOKEN, but `-insecure-no-token` lets any reachable host arm a wipe. 0.1.2 and earlier listened on every interface with no token by default, and any web page in the operator's browser could arm a wipe on a server without a token | Set M2W_TOKEN; use `-insecure-no-token` only on an isolated lab network. With 0.1.2, set the token even on loopback |
| Read routes are open | `/api/state` and the console list armed MACs and deployments to anyone who can reach the server; the token gates only changes | Keep the server on a trusted deployment network |
| Arms are dropped on restart | Pending work must be re-armed | Deliberate fail-closed behavior; review the target before re-arming |
| Physical firmware/Secure Boot unverified | OVMF UEFI worked; target firmware may differ | Test your firmware and signed chain; existing boot infrastructure remains an option |
| AD/Entra/hybrid joins not implemented | Tenant configuration only logs that work is unimplemented | Use joinMethod none; manage enrollment separately |
| Optional-account follow-up checks ([#8](https://github.com/spilloid/minute2win/issues/8)) | Auto-admin desktop and main answer-file deletion passed; next-logon password-change flow and remaining setup XML were not verified | Keep adminUser null until the optional route is validated for your image |
| Public OOBE administrator password | Creating an admin uses Password1!; forced change at next logon is intended and still needs verification | Leave adminUser null unless this behavior is acceptable |

## Next validation milestones

1. Repeat the VM run with your own images, profiles and firmware settings.
2. Complete next-logon password-change and cached-XML checks; repeat the observed VM setup on additional images.
3. Verify bootstrap on OEM-key hardware and establish any fallback.
4. Exercise physical firmware, the port 4011 path, Secure Boot and multi-interface behavior.
5. Measure each phase with a single-edition image on a local network before publishing performance claims.

These are validation goals, not shipped or scheduled features. Contributors should include exact environment details and evidence when changing a verification claim.
