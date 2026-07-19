# Hebereke — MMC3 (Mapper 4) Conversion

Converts **Hebereke** (Famicom) from Sunsoft's **FME-7** mapper (iNES mapper 69)
to the widely supported **MMC3 / TKROM** mapper (iNES mapper 4). Gameplay,
graphics, text, and music are unchanged — this is a pure hardware-compatibility
conversion. It has been played through to the end and is fully completable.

- **Author (mapper port):** zoommix
- **Version:** 1.0
- **Platform:** Nintendo Entertainment System / Famicom
- **Patch format:** BPS

## Why

FME-7 is an uncommon mapper that many flashcarts, reproduction PCBs, and older
emulators support poorly or not at all. MMC3 is the most common NES mapper in
existence, so this lets Hebereke run on standard MMC3-based reproduction
cartridges, flashcarts, and virtually any emulator.

The MMC3 banking, IRQ scanline splits, and CHR mapping were derived with
reference to Sunsoft's own official FME-7 → MMC3 build of this engine, the
European release *Ufouria: The Saga*. Audio is 2A03-only, so nothing is lost in
the conversion.

## Requires the English translation

This patch is an **addendum** to the English translation *U-four-ia: The Saga*
([RHDN #1798](https://www.romhacking.net/translations/1798/), v1.0, 2013) by
**RahanAkero** (script) and **BMF** (ROM hacking):

1. Apply the *U-four-ia: The Saga* English translation patch to a clean
   `Hebereke (Japan)` ROM (untranslated, CRC32 `2A137974`).
2. Apply **this** patch, `Hebereke-MMC3-Mapper4-v1.0.bps`, to the result.

Apply `.bps` patches with [Flips](https://github.com/Alcaro/Flips), beat, or any
BPS-compatible tool. The patch carries source/target CRC guards, so applying it
to the wrong ROM is rejected cleanly rather than producing a corrupt file.

## Checksums

| Stage | Size | CRC32 | MD5 |
|---|---|---|---|
| Clean `Hebereke (Japan)` (untranslated) | 262160 | `2A137974` | `1efdab0641c6d72c54bf5a57e23250bb` |
| After English translation (patch source) | 393232 | `AC2E16E9` | `562e3813d0ccb795dacefa2458c3571d` |
| **Final result (this patch)** | 393232 | `690D92B9` | `aad14233694a938fdcf9b48e6c0b6071` |

`Hebereke-MMC3-Mapper4-v1.0.bps` — 561 bytes, SHA-1 `da6781960e74148a0c751f32dcade0c844913ad1`.

## Credits

- **Mapper conversion (FME-7 → MMC3):** zoommix
- **English translation** (*U-four-ia: The Saga*, [RHDN #1798](https://www.romhacking.net/translations/1798/)): RahanAkero (script) & BMF (ROM hacking)
- **Original game:** Sunsoft
- **MMC3 reference build:** *Ufouria: The Saga* (Europe), Sunsoft

## Disclaimer

No copyrighted ROM data is distributed here — supply your own legally-obtained
cartridge dump. Provided as-is, for preservation and hardware-compatibility
purposes.
