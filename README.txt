================================================================================
  THEME PARK (ATARI JAGUAR, 1995) — STOCK (1993) OPTIMIZED EDITIONS (v2.0 & v1.0)
  Author       : Jano (2026)
  Release Date : 2026-12-10
  Target System: Atari Jaguar (1993 Stock Hardware / MiSTer FPGA / Emulators)
================================================================================

  [ENGLISH]  (Version en Espanol mas abajo / Spanish section below)

--------------------------------------------------------------------------------
1. TWO EDITIONS INCLUDED (CHOOSE IN THE OFFLINE BROWSER PATCHER: index.html)
--------------------------------------------------------------------------------
Edition A — v2.0: 4 MiB Stock (1993) Edition (RECOMMENDED)
  Built locally in your browser from your legal 2 MiB dump using our clean-room
  RNC1 unpacker + 12,589 B clean-room BPS1 overlay (zero copyrighted assets
  distributed). Includes EVERY v1.0 optimization and control feature PLUS:
  - 44 RNC1 blocks unpacked in ROM (engine, data, sprite bank, audio bank,
    built-in Mega-Park, and all 15 menu screens) -> 7.9x lower peak loading
    stalls and +20.3% extra throughput vs v1.0 in JagLab.
  - Fast unrolled 32-byte 68000 ROM-to-DRAM loader + 64-bit TOM Blitter DMA for
    in-DRAM memory copies and fills.
  - Additional fast-DRAM 68000 optimizations across random-number generation,
    sprite dispatch, HUD text rendering, and integer math.
  - 2-Page Native Bullfrog SETTINGS Menu (OPTION on Title or Pause; C flips page):
      * Page 1: Mouse Speed (1x-4x), Mouse Mode, Park Cursor (Free Roam / Lock),
        Edge Scroll, D-Pad Speed, optional live FPS Counter, Pro Controller L/R/X/Y/Z
        remapper (14 actions + DEFAULT / BUILDER / CUSTOM presets).
      * Page 2 (4MB Extras & Parks):
          - START MODE: NORMAL / MEGA-PARK ($250K) / SANDBOX 1M ($1M + All Rides)
            / RICH 250K.
          - UNLOCK ALL RIDES: instant unlock of 29 Rides, 17 Shops & 19 Features.
          - ADD 100K CASH: live +$100,000 injection inside a player park.
          - LOAD MEGA-PARK: load Bullfrog's complete built-in park anytime from
            Pause Settings (with playable $250,000 cash instead of -$1,294 debt).
          - EEPROM STORAGE: non-destructive auto-detection of 93C86 (2,048 B) vs
            93C46 (128 B). On MiSTer FPGA, Settings + 4MB Extras persist
            automatically in extended storage while keeping retail save slots intact.

Edition B — v1.0: 2 MiB Stock (1993) Edition (PURIST / ORIGINAL CART SIZE)
  Standalone Flips-compatible BPS1 patch [theme_park_stock_opt_v1_2mb.bps, 9,309 B]:
  - Exact original 2 MiB cartridge size (compatible with 2 MiB EPROM repros and
    2 MiB Skunkboard banks).
  - Full performance suite: 64-entry async GPU RLE engine, TOM vertical-counter
    odd-field timing fix (unlocks smooth 20 FPS instead of dropping 30->15 FPS),
    1-blit Phrase-Mode advisor speech-bubble cache, 32-bit cached JERRY DSP audio
    mixer (-28.2% DSP bus wait), and 68000 math/render optimizations.
  - Real-silicon MiSTer DE10-Nano Stock 1993 full-park FPS: 15.0-15.2 FPS vs
    9.6-10.0 FPS Retail (+50% to +58%).
  - Full Port 2 ST/Amiga Mouse (900 Hz fast-exit, Free Roam, Edge Scroll, LMB=B,
    RMB=A, 100 ms LMB+RMB=C chord, 1-click Advisor toolbar), Precision Q2 D-Pad,
    Pro Controller remapper, and 1-page Native Bullfrog SETTINGS menu.

--------------------------------------------------------------------------------
2. HOW TO APPLY
--------------------------------------------------------------------------------
  1. Open index.html in any modern browser (works 100% offline; your ROM never
     leaves your computer).
  2. Choose v2.0 (4 MiB — Recommended) or v1.0 (2 MiB — Purist).
  3. Drag & drop your legal dump of Theme Park (World).j64 (2,097,152 B,
     CRC32 0x47EBC158). Byte-swapped .jag and headered dumps
     are normalized automatically.
  4. Click Patch & Download and copy the signed .j64 to your MiSTer / GameDrive
     / emulator. (For v1.0 only, you can also apply theme_park_stock_opt_v1_2mb.bps with Flips.)

--------------------------------------------------------------------------------
3. CONTROLS & SETTINGS QUICK GUIDE
--------------------------------------------------------------------------------
  - Open SETTINGS : Press OPTION on Title Screen or while PAUSED (press C in
                    v2.0 to switch between Page 1 Controls & Page 2 4MB Extras).
  - Port 2 Mouse  : MiSTer OSD -> Mouse: JoyPort2 (any USB mouse).
                    LMB = Select/Place (B) · RMB = Cancel/Rotate/Bulldoze (A)
                    LMB + RMB = Toggle Build Toolbar (C, 100 ms latched chord)
                    Single LMB click on bottom-left Advisor opens Toolbar too!
                    Move pointer to screen edges in-park for smooth Edge Scroll.
  - Pause Hotkeys : * cycles Mouse Speed (1x-4x) · # cycles Mouse wiring/Y-axis.
  - Pro Controller: Port 1 L(4)/R(6)/X(9)/Y(8)/Z(7) fully remappable in SETTINGS.

--------------------------------------------------------------------------------
4. CHECKSUMS (VERIFIED BIT-FOR-BIT)
--------------------------------------------------------------------------------
  Input Retail ROM : Theme Park (World).j64 (2,097,152 B, CRC32 0x47EBC158)
    SHA-256 : 11514e5b703d36329f2775b91afff139734aaeb3bab208613e4b250a7a8fa064
  Output v2.0 (4MB): Theme Park (4MB Opt v2.0).j64 (4,194,304 B, CRC32 0x709C556A)
    SHA-256 : 43756a501a6199725563eb3313291dc79dc986d7449627394c96dca31f914915
  Output v1.0 (2MB): Theme Park (Stock Opt v1.0 2MB).j64 (2,097,152 B, CRC32 0xFC578D77)
    SHA-256 : fbfa723c501aaf5371cee6aa8e83728e5cb67a9c0d6761cc8d6e6163503ddc2a
  v1.0 BPS1 File   : theme_park_stock_opt_v1_2mb.bps (9,309 B, CRC32 0x2144DF1C)
    SHA-256 : ad1e2d7c90b42583f3f9f3fe46048e7be905063c9c54346142b3031c9258665b
  v2.0 Clean Overlay (embedded in index.html): 12,589 B, CRC32 0x2144DF1C
    SHA-256 : 1f3229a7e0212b9bb6dcb14578aa8f94cd2ebcb201b0009576e1dbb73db882c7
  Web Patcher HTML : index.html (98,550 B)
    SHA-256 : d92cdfdda3c0d9262ccfb3b2c5a33fda2b14ae6f534b14f5e9512fbeb0d6bbe5

================================================================================
  [ESPANOL]
================================================================================

1. DOS EDICIONES INCLUIDAS (ELIGE EN EL PARCHEADOR WEB OFFLINE: index.html)
--------------------------------------------------------------------------------
Edicion A — v2.0: Edicion Stock (1993) de 4 MiB (RECOMENDADA)
  Se construye 100% local en tu navegador a partir de tu ROM legal de 2 MiB
  mediante descompresion RNC1 en JavaScript + un parche limpio de 12,589 B
  (cero recursos con copyright distribuidos). Incluye TODAS las mejoras de v1.0
  mas:
  - 44 bloques RNC1 descomprimidos en ROM (motor, datos, banco de sprites,
    banco de audio, Mega-Park de Bullfrog y las 15 pantallas de menus):
    7.9x menos tirones de carga y +20.3% rendimiento extra vs v1.0 en JagLab.
  - Arranque y copias ROM->DRAM aceleradas en 68000 + Blitter DMA de 64 bits
    para copias y rellenos en DRAM + optimizaciones extra de CPU en DRAM rapida.
  - Menu nativo Bullfrog SETTINGS de 2 paginas (OPTION en Titulo o Pausa; C
    alterna Pagina 1 <-> Pagina 2):
      * Pagina 1: Velocidad de raton (1x-4x), Modo raton, Cursor en parque
        (Free Roam / Center Lock), Edge Scroll, Velocidad D-Pad, contador de FPS
        en vivo opcional y remapeador completo de Pro Controller (L/R/X/Y/Z).
      * Pagina 2 (4MB Extras & Parks):
          - START MODE: NORMAL / MEGA-PARK ($250K) / SANDBOX 1M ($1M + Todo)
            / RICH 250K.
          - UNLOCK ALL RIDES: desbloquea 29 atracciones, 17 tiendas y 19 adornos.
          - ADD 100K CASH: +$100,000 en vivo dentro del parque.
          - LOAD MEGA-PARK: carga el parque completo de Bullfrog en cualquier
            momento desde Pausa (con caja jugable de $250,000).
          - EEPROM STORAGE: deteccion automatica no destructiva de 93C86 (2 KB)
            vs 93C46 (128 B). En MiSTer guarda automaticamente tus ajustes en
            memoria extendida respetando las 5 ranuras de partida originales.

Edicion B — v1.0: Edicion Stock (1993) de 2 MiB (PURISTA / TAMANO ORIGINAL)
  Parche BPS1 estandar compatible con Flips [theme_park_stock_opt_v1_2mb.bps, 9,309 B]:
  - Mantiene exactamente el tamano original de cartucho de 2 MiB (ideal para
    repros EPROM de 2 MiB o bancos de 2 MiB en Skunkboard).
  - Suite completa de rendimiento (GPU RLE asincrono de 64 entradas, fix de
    sincronizacion vertical TOM, cache Blitter del asesor y mezclador DSP
    cacheado en 32 bits): 15.0-15.2 FPS reales en MiSTer DE10-Nano Stock 1993
    frente a 9.6-10.0 FPS en Retail (+50% a +58%).
  - Raton Puerto 2 (900 Hz, Free Roam, Edge Scroll, acorde LMB+RMB=C de 100 ms,
    clic en asesor abre barra), D-Pad preciso, Pro Controller y SETTINGS (1 pag).

2. NOTA LEGAL
--------------------------------------------------------------------------------
No se distribuye ninguna ROM ni recurso con copyright de Bullfrog Productions,
Electronic Arts ni Atari. Debes aportar tu propia copia legal de
Theme Park (World).j64 (CRC32 0x47EBC158).
