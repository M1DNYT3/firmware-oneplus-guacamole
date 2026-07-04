# firmware-oneplus-guacamole

Proprietary firmware for the OnePlus 7 Pro (guacamole, SM8150), extracted from
OxygenOS 11 (EU build) running on the device. See LICENSE for redistribution
terms.

Consumed by the postmarketOS `firmware-oneplus-guacamole` package via
`source=` URLs pinned to a commit of this repository.

## Layout

Paths mirror the install location under `/lib/firmware/`:

| Path | Contents |
|---|---|
| `qcom/` | Adreno 640 zap shader (split ELF for qcom_mdt_loader) + GMU |
| `qcom/sm8150/oneplus7/` | MPSS modem set (`modem.*`), `wlanmdsp.mbn` + `modemuw.jsn` (WLAN protection-domain, installed to the pd-mapper path `postmarketos/qcom/sm8150/oneplus7/`), adsp/cdsp/ipa sets |
| `ath10k/WCN3990/hw1.0/` | WiFi board data (`board.bin`, `board-2.bin`) |
