# 🥃 Cachaça (Backup Privado — VODKA v0.9.2)

Backup pessoal offline do **VODKA v0.9.2** (camada de compatibilidade para rodar GTA VI no Windows com NVIDIA RTX), criado após a queda do repositório original.

> **Repositório privado:** apenas para uso e restauração pessoal. Não contém arquivos do jogo base.

---

## 📦 O que tem na Release (`v0.9.2`)

O arquivo `cachaca-v0.9.2-completo.zip` (~723 MB) contém:

- **`vodka/`** — Instalação completa do **VODKA v0.9.2** (`vodka.exe`, `vodka-launcher.exe`, `shader-replace/`, `scripts/`)
  - **Runtimes incluídos:** D3D12 Agility SDK, NVIDIA DLSS, Streamline, **MFG-Unlocker** (DLSS Frame Generation na RTX 3060), FSR e XeSS.
  - **Mods incluídos (`vodka/mods/`):**
    - **Kerosene** + `ViceHook.dll` (menu trainer em PT-BR)
    - **GTA VI Spotify Radio (`vi_radio.asi` + `vi_radio.toml`)** — estação Spotify na roda de rádio com capa do álbum (`album_art = true`, `volume_db = 10`)
- **`saves-e-configs/`** — Seus saves (`7952987A`), `storage`, `settings.ini` e `launcher-config.json` (configurado para `1920x1080`, `DLSS Quality`, `DLSS FG 2x`, `Preset K`, `mipBias -0.5`, `Ray Tracing hardware`).

*(O cache de shaders de ~16 GB não vai no ZIP porque é recompilado localmente na primeira abertura.)*

---

## 🔄 Como restaurar em outro PC (ou após formatar)

1. Baixe `cachaca-v0.9.2-completo.zip` na aba **Releases** e extraia.
2. Mova a pasta **`vodka/`** para **`C:\Users\Bruno\vodka`** (ou onde preferir).
3. Copie o conteúdo de **`saves-e-configs/`** para **`%APPDATA%\app.skuza.vodka\`**:
   - `launcher-config.json` → `%APPDATA%\app.skuza.vodka\launcher-config.json`
   - `saves/`, `storage/` e `settings.ini` → `%APPDATA%\app.skuza.vodka\data\7952987A\`
4. **Obrigatório na NVIDIA (1 vez):** abra o PowerShell como **Administrador** e rode:
   ```powershell
   & "C:\Users\Bruno\vodka\vodka.exe" nvprofile
   ```
5. Abra o **`vodka-launcher.exe`**, confira se a pasta do jogo está apontando para o local correto (ex.: `C:\Games\Grand Theft Auto VI`) e clique em **Jogar**.

---

## 🎮 Atalhos úteis no jogo

- **`F4`** *(ou `B + Direita` / `RB + Esquerda` no controle)*: abre o **Kerosene**
- **`F9`**: painel de FPS / VRAM do VODKA
- **`F10`**: configurações gráficas ao vivo do VODKA