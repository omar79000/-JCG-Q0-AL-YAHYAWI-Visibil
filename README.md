# AL-YAHYAWI JCG Q20

## Wi-Fi transmit-power options

LuCI's Wireless page obtains the transmit-power choices from the radio driver's
`iwinfo.txpowerlist` response. The menu displays every level returned by the
driver, with both dBm and mW. It must not invent extra values: a selectable
number is useful only when the radio/driver accepts it.

This build:
- Includes `iwinfo` and `wireless-regdb` so LuCI can query the driver's
  supported power list and the kernel can apply regulatory limits.
- Does not force `30 dBm`, issue raw per-PHY power commands, or use Panama's
  `PA` regulatory code.
- Leaves the country code unset in the default wireless configuration. Set the
  actual country in LuCI before enabling radio operation; available channels
  and power levels depend on the selected country, band, channel, driver, and
  radio hardware.

The list shown in LuCI is the complete list reported by the installed driver
for the current radio conditions. If it contains fewer levels than expected,
the next step is to inspect the device's actual `iwinfo txpowerlist` /
`iw phy` output and, if necessary, build or patch the wireless driver from
source. ImageBuilder alone cannot create additional hardware-supported power
steps.

## Build

Run the **Build AL-YAHYAWI JCG Q20 - Accurate Wi-Fi Power Options** workflow
manually from GitHub Actions. Firmware is published as a workflow artifact.
