# HG633 Packages

Eight individual opkg/IPK packages for the maintained HG633 port. The router keeps the original OpenWrt Software page: Update lists populates Available packages; Installed packages uses the real opkg database. Available packages also includes the complete installed inventory; installed rows show plain, noninteractive Installed text. The default All view and package search cover both installed and repository entries.

- hg633-core: LuCI and shared services
- hg633-network: Network and Firewall
- hg633-wifi: Wi-Fi
- hg633-dsl: DSL and SNR
- hg633-sqm: SQM QoS
- hg633-zapret: Zapret
- hg633-doh: DNS over HTTPS
- hg633-system: System tools

Current opkg feed: `v3/Packages.gz`. Signed board/kernel and SHA256 metadata: `v3/catalog.json`, `v3/catalog.sig`, `v3/public-key.pem`. IPK assets are attached to individual versioned Releases. The maintained LuCI adapter verifies HTTPS/signatures before refreshing the opkg index or installing selected packages and required dependencies. The old Backfire wget is not used for HTTPS downloads.

Packages preserve settings and personal RF calibration. There are no automatic reboot or service-restart scripts. Existing opkg inventory is retained; package ownership is recorded by actual opkg installation. v1 remains only for compatibility with the superseded bundle client. No v2 component-HGU feed was published.

Native source materials and license notices: [sources-opkg-20261031](https://github.com/ozgunokan/HG633-Packages/releases/tag/sources-opkg-20261031). Never upload signing keys, personal firmware, credentials, calibration or client logs.

Existing firmware-integrated components are enrolled through standard opkg only after matching the signed package payload. Personal image builds seed matching opkg ownership/version records after verifying every component file; this does not qualify generic fresh installation.

2026-11-02: Wi-Fi now recovers calibration from the installed physical HG633 through a bounded read-only factory reader before radio programming. No calibration is distributed. Updated corresponding reader/decoder sources: `hg633-factory-rf-sources-20261102.tar.gz` on the Wi-Fi release. Matching Linux/toolchain materials remain at `sources-opkg-20261031`. Current-board read-only tests passed; second-board/fresh DATA boot remain unqualified.

2026-11-03: VDSL/PTM LAN4 bridge supports untagged and tagged output independently of the provider VLAN. Actual WAN-model PPP/IP/DNS/HTTP/certificate-verified HTTPS passed for provider35/output35 and provider35/output100; untagged/client forwarding also passed. Network module uses the existing hg633wan ownership rule so older catalog validators remain compatible. This update changes reviewed Lua/LuCI and MSS handling; matching native source materials remain at sources-opkg-20261031. Personal RF/settings are excluded. Bridge boot/power-cut and ADSL/ATM remain unqualified.

## IPv6 kernel #52

The separately signed `v3-ipv6-52` channel contains eight individual packages for the exact #52 kernel identity. The original #49 `v3` channel is retained. Kernel mismatches are rejected; do not mix catalogs or native modules.

## Optional add-ons (#52)

The separately signed `v3-ipv6-52-addons` channel holds optional add-ons that System > Software lists from core r16 on. They are not part of the firmware and are confined to their own files.

## Catalog-defined add-ons (#52, r32+)

The separately signed `v3-ipv6-52-extra` channel holds add-ons defined by the catalog itself (hg633-addon-*), listed by firmware r32 and later. Their files are confined to paths derived from the add-on name.
