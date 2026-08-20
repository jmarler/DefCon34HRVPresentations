# DEF CON 34 — Ham Radio Village Presentations

Slide decks presented by **Jon Marler (K4CHN)** at the DEF CON 34 Ham Radio Village (W321), August 2026.

Each deck is published in two formats:

- **HTML** — exported directly from Keynote, so layout, fonts, and slide builds are preserved. Open `index.html` in a browser, or view it on the web (link below). Use the arrow keys or click to advance.
- **PDF** — print-friendly, one page per slide.

## Presentations

### Amateur Radio Digital Modes: 2026 Update

32 slides. A tour of HF and VHF digital modes as they stand in 2026.

- What separates analog from digital, and the data vs. voice split
- FT8, FT4, JS8Call, WSPR, and VarAC
- WSJT-X 3.0.0 GA and the WSJT-X Improved fork
- The January 2024 FCC rule change: symbol-rate limit out, 2.8 kHz bandwidth limit in
- APRS, new hardware (PicoAPRS v4, TH-D75A), and LoRa APRS
- Digital voice: FreeDV with the RADE autoencoder, and M17
- Beginner hardware and software recommendations

[View slides](amateur-radio-digital-modes/) · [Download PDF](amateur-radio-digital-modes/Amateur-Radio-Digital-Modes-2026.pdf)

### Meshtastic: Mesh Networking Made Easy with LoRa & ESP32

24 slides. An introduction to off-grid mesh networking on cheap hardware.

- Mesh networking fundamentals and what LoRa/LoRaWAN actually are
- What Meshtastic is, and the hardware you need to start
- Live setup walkthrough
- Use cases: amateur radio operations, disaster response, off-grid and remote monitoring
- Threat model: what a shared channel key does and does not protect, and the DEF CON 33 NodeInfo spoofing incident
- Meshtastic vs. MeshCore

[View slides](meshtastic-mesh-networking/) · [Download PDF](meshtastic-mesh-networking/Meshtastic-Mesh-Networking-Made-Easy-2026.pdf)

## Repository layout

```
.
├── index.html                          landing page (GitHub Pages)
├── amateur-radio-digital-modes/
│   ├── index.html                      Keynote HTML export
│   ├── assets/                         slide media and player
│   └── Amateur-Radio-Digital-Modes-2026.pdf
└── meshtastic-mesh-networking/
    ├── index.html                      Keynote HTML export
    ├── assets/
    └── Meshtastic-Mesh-Networking-Made-Easy-2026.pdf
```

The Keynote HTML player loads its assets over HTTP, so serve the folder rather than opening
`index.html` from the filesystem. Any static server works:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Links from the talks

- [Meshtastic](https://meshtastic.org)
- [APRS Wiki](https://aprs.wiki) · [aprs.fi](https://aprs.fi)
- [LoRa APRS Tracker firmware](https://github.com/richonguzman/LoRa_APRS_Tracker)
- [LoRa APRS on 433 MHz (GX4MWS)](https://www.gx4mws.uk/2024/10/23/lora-aprs-on-433mhz)
- [WSJT-X](https://wsjt.sourceforge.io) · [WSJT-X Improved](http://wsjt-x-improved.sourceforge.net)
- [JS8Call](https://js8call.com)
- [FreeDV](https://freedv.org) (Codec2 / RADE)
- [M17 Project](https://m17project.org)
- [Digirig](https://digirig.net) · [QRP Labs](https://qrp-labs.com) · [Mobilinkd](https://store.mobilinkd.com)

## Contact

- QRZ: [qrz.com/db/K4CHN](https://www.qrz.com/db/K4CHN)
- Email: K4CHN@arrl.net
- GitHub: [github.com/jmarler](https://www.github.com/jmarler)

## License

Repository licensed under the MIT License (see [LICENSE](LICENSE)). Slide content © 2026 Jon Marler (K4CHN).
Third-party logos, product photos, and the bundled PDF.js player retain their respective licenses.
