# 4PlayersCoop for VODKA 0.6.0

**[Download for Windows x64](https://github.com/ToxiCreep/4PlayersCoopVodka0.6.0/releases/download/v0.6.0-coop.1/Vodka-Coop-0.6.0-coop.1-Windows-x64.zip)** · [Release files and checksums](https://github.com/ToxiCreep/4PlayersCoopVodka0.6.0/releases/tag/v0.6.0-coop.1) · [Español](#español)

Play GTA VI Story Mode locally on one shared screen. This community port integrates [vyksav's 4PlayersCoop](https://github.com/vyksav/4PlayersCoop) into [skuza's VODKA 0.6.0](https://git.gtahub.st/skuza/vodka/releases/tag/v0.6.0). It adds ScriptHook VI startup, individual controller routing and a dedicated F8 shortcut while retaining VODKA's renderer.

## English

1. Start Story Mode once with a working **VODKA 0.6.0** installation on Windows x64 with NVIDIA RTX and your own Xbox Series build **1.0.2.1**. Keep VODKA outside the game folder. Close the game.
2. Extract the **Windows-x64.zip** release directly beside `vodka.exe`. You should see `Play-Vodka-Coop.cmd`, `vodka-coop.exe` and the `coop` folder alongside it. GitHub's source archives require compilation.
3. Double-click **Play-Vodka-Coop.cmd**. Let the first graphics preparation finish, select your local profile and enter Story Mode.
4. Press **F8**, **L3 + R3** or **RB + D-pad Left**. Create **Clone 1** for a second player. In **Device**, assign a separate input to each player, e.g. Controller 1 for Protagonist and Keyboard for Clone 1. Enable **Dynamic camera** after creating the clone. Clone 2 and Clone 3 add players three and four.

Navigate with the arrow keys, Enter and Backspace. F9 shows performance and F10 opens VODKA settings. Use the regular launcher for solo play. Run one version at a time because they share a shader cache.

**Saves.** On first launch, the script copies local saves, storage, bindings and graphics settings if available. Co-op progress stays in `coop/data` and never syncs back. Use `Play-Vodka-Coop.cmd -Fresh` on first launch to skip importing saves and storage. Back up `coop/data` before removing the add-on.

**Testing.** The development build reached Story Mode at 1440p with DLSS frame generation 2×, displayed the menu, detected a USB DualSense and created a keyboard-controlled clone. Three or four simultaneous players, other versions and long sessions are unverified. Performance varies. Only the included co-op plugin is loaded by this launcher.

**Troubleshooting.** Run `Play-Vodka-Coop.cmd -Check` from a terminal to check paths and game version without starting the game. If F8 does nothing, check that you used the co-op shortcut and reached Story Mode. See `coop/logs/vodka.err.log` and `coop/runtime/shvi/shvi.log`. Remove private paths before sharing logs.

## Español

1. Inicia una vez el modo historia con **VODKA 0.6.0**, Windows x64, una NVIDIA RTX y tu copia de Xbox Series **1.0.2.1**. Instala Vodka fuera de la carpeta del juego. Cierra el juego.
2. [Descarga el ZIP para Windows](https://github.com/ToxiCreep/4PlayersCoopVodka0.6.0/releases/download/v0.6.0-coop.1/Vodka-Coop-0.6.0-coop.1-Windows-x64.zip) y extráelo junto a `vodka.exe`. Deben quedar ahí `Play-Vodka-Coop.cmd`, `vodka-coop.exe` y la carpeta `coop`.
3. Abre **Play-Vodka-Coop.cmd**, espera a que termine la preparación gráfica y entra en el modo historia.
4. Pulsa **F8**, **L3 + R3** o **RB + izquierda en la cruceta**. Crea **Clone 1**. En **Device**, elige un dispositivo distinto para cada jugador. Por ejemplo, usa el DualSense para **Protagonist** y el teclado para **Clone 1**. Activa **Dynamic camera** después de crear el clon.

El primer inicio copia tus partidas, almacenamiento y ajustes disponibles. El progreso del cooperativo se guarda aparte en `coop/data`. Para empezar sin importar partidas, ejecuta `Play-Vodka-Coop.cmd -Fresh` la primera vez. Usa el lanzador original para jugar solo. Ambas versiones comparten la caché, así que abre una a la vez.

Con la compilación de desarrollo comprobamos el menú, la detección del DualSense y la creación del primer clon con teclado. Queda por verificar la estabilidad con tres o cuatro jugadores. Si tienes problemas, ejecuta `Play-Vodka-Coop.cmd -Check` en una terminal. Los registros están en `coop/logs` y `coop/runtime/shvi/shvi.log`.

## Source and credits

[VODKA build instructions](BUILD-VODKA.md) · [Host patch](patches/vodka-v0.6.0-coop.patch) · [Original LARP documentation](UPSTREAM.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [GPL-3.0-or-later](LICENSE)

Original mod by **vyksav**. VODKA by **skuza** and contributors. VODKA integration by **ToxiCreep**. Thanks to ScriptHook VI, LarpCity and VIctory contributors. This independent project distributes no game files, saves or proprietary graphics runtimes.
