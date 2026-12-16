# SarxClient

Aangepaste build van OneClient/OneLauncher (GPL-3.0, © Polyfrost Inc.).

## Wat is aangepast
- Naam overal "SarxClient" (interface, venstertitel, tray, meldingen, installer, exe-eigenschappen)
- Kleurenthema rood, afgeleid van het logo (#F61528 / #99010E / #3D0004): alle 4 de thema's in `packages/oneclient_app/assets/themes/`, de blauwe info-kleur in `theme/colors.rs`, het Microsoft-inlogscherm en de achtergrondafbeelding
- Logo = jouw rode vlam-afbeelding: alle iconen (`icons/*.png`, `icon.ico`, `icon.icns`, tray, store) zijn ervan gemaakt, `icons/sarx-client-icon.svg` is een vectorversie, wordmark `assets/logo.svg` ("SarxClient" in rood)
- Automatische updates uitgezet (anders overschrijft de officiële OneClient je build) - zie `updater.rs`

## Windows .exe-installer bouwen
### Optie A - GitHub (makkelijkst, geen installatie nodig)
1. Maak een gratis GitHub-account en een nieuwe (private) repository.
2. Upload de volledige inhoud van deze map.
3. Ga naar Actions -> "SarxClient - Windows installer" -> Run workflow.
4. Download na ~30-45 min de installer onder "Artifacts".

### Optie B - lokaal op Windows
1. Installeer Rust (rustup) + "Visual Studio Build Tools" (C++), Python 3, LLVM.
2. `cargo install cargo-packager --version 0.11.8 --locked`
3. `cargo build --release --bin oneclient_app`
4. `python distribution/windows/bundle-crt.py --arch x64`
5. `cargo packager --release --formats nsis`
   Installer komt in `target/release/`.


## Let op: in-game onderdeel
De in-game menu's/wardrobe komen uit mods van Polyfrost (OneConfig / Poly+ / OneClient-mod) die de launcher bij het starten downloadt. De broncode van die mods zit niet in deze map, dus de launcher kan ze niet hernoemen of rood maken.
