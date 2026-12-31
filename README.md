# AFC for the Gemtek W1700K

This is [openwrt-fanboy's OpenW1700k](https://github.com/openwrt-fanboy/OpenW1700k/tree/ubi2)
(the `ubi2` branch) with AFC support, so the router can run 6 GHz at standard power
within the limits Axon's AFC server gives it. It uses the certificate and GPS
already in the router.

The build is unofficial and isn't made by openwrt-fanboy or OpenWrt.

## Install

You need to be running `ubi2` already. Copy the image from the
[latest release](https://github.com/smazurov/w1700k-afcd/releases/latest) to `/tmp`
on the router and flash it:

```sh
sysupgrade /tmp/openwrt-airoha-an7581-gemtek_w1700k-ubi-squashfs-sysupgrade.itb
```

It keeps your settings, and the router is down for a few minutes.

AFC is on in this image. It sends your router's serial number, certificate and
location to Axon at least once a day.

It only does anything when the 6 GHz radio's country is `US`, and `ubi2` doesn't set
a country for you:

```sh
uci set wireless.radio2.country=US
uci commit wireless
wifi reload
/etc/init.d/w1700k-afc restart
logread -e AFC -e w1700k-afc
```

With any other country, Canada included, AFC does nothing and the upstream OpenWrt
rules apply as usual.

The first GPS fix can take several minutes. If Axon doesn't grant the channel you
picked, hostapd moves to another one.

If there's no grant, or you turn AFC off, a router set to `US` uses the FCC's low power
indoor (LPI) limits. It also uses them for the channels and widths that a grant doesn't
cover. LPI is only allowed indoors. While AFC is on, hostapd tries again every 3
minutes until it gets one.

One failed renewal is enough to drop to LPI. hostapd renews early, but it discards the
old grant before it asks, even if that grant is still valid.

You can see the limits from the grant, per channel and in half dBm for each antenna,
with:

```sh
cat /sys/kernel/debug/ieee80211/phy0/mt76/afc_table
```

127 means the grant doesn't cover it. Without a grant, it says that the table doesn't
exist.

## Go back to plain `ubi2`

Turn AFC off before you flash. The hostapd in plain `ubi2` rejects the AFC settings,
and 6 GHz won't start.

```sh
uci set w1700k-afc.main.enabled=0
uci commit w1700k-afc
/etc/init.d/w1700k-afc restart
```

## How it works

hostapd already supports AFC, but OpenWrt builds it without `CONFIG_AFC`.
[Patch 0001](patches/0001-hostapd-enable-AFC-and-package-afcd.patch) turns that on and
packages `afcd`, the hostapd project's own daemon that talks to the AFC server.

That gets a grant and picks an allowed channel, but upstream hostapd never tells the
driver how much power was granted. MediaTek has patches for that.
[Patch 0002](patches/0002-hostapd-pass-AFC-limits-to-the-driver.patch) has the hostapd
side, plus a fix of mine so an access point still starts when its radio is also a client
(a repeater). [Patch 0003](patches/0003-mt76-apply-AFC-power-limits.patch) makes the mt76
driver apply the limits. Where I had to change something to fit `ubi2`, the patch says
what and where it came from. Two of MediaTek's three mt76 patches also apply to
[`openwrt/mt76`](https://github.com/openwrt/mt76) unchanged. The one with the limits
doesn't yet.

A grant limits the power after the antennas, so their gain counts too. That's 6 dB on
this router, from its FCC reports. [Patch 0004](patches/0004-airoha-set-the-6-GHz-antenna-gain-of-the-W1700K.patch)
puts it in the device tree, and [patch 0005](patches/0005-mt76-count-the-antenna-gain-in-AFC-limits.patch)
makes the driver take it off.

[Patch 0006](patches/0006-mt76-use-LPI-limits-in-the-US-without-a-grant.patch) adds the
LPI limits. It only does something when the country is `US`.

hostapd sends the limits again each time it renews the grant. If it stops doing that,
[patch 0007](patches/0007-mt76-drop-AFC-limits-that-are-not-renewed.patch) makes the
driver drop them after 24 hours.

Patches 0004 to 0007 are by [Patrick Steger](https://github.com/psteger).

[`w1700k-afc`](w1700k-afc) is the part specific to this router. It unlocks the
certificate, reads the serial number, FCC ID and GPS position, and passes them to
hostapd and `afcd`.

The release also includes `afcd` and `w1700k-afc` as separate packages, for when
`ubi2` has the hostapd and driver patches itself. Until then, use the image.

## Build

`./build.sh` builds the current `ubi2` with the
[w1700k/builds](https://github.com/w1700k/builds) settings and these patches, and puts
the image and packages in `dist/`. You need Go and OpenWrt's
[build requirements](https://openwrt.org/docs/guide-developer/toolchain/install-buildsystem).

## License

GPL-2.0-only. hostapd and its patches are BSD-3-Clause, and the driver patches are ISC.
