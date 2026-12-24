# Uninstrumephy

Copie o timbre de guitarra de uma música: o programa separa a guitarra com IA (Demucs), analisa o som e ajusta os efeitos, que podem ser enviados para uma pedaleira ESP32-S3.

> Em desenvolvimento. Suporte oficial: **Linux x86_64**. Windows 10/11: experimental.

## Usar (AppImage, Linux)

Instale o FFmpeg, baixe o AppImage em [Releases](https://github.com/not-cubic/uninstrumephy/releases) e rode:

```bash
chmod +x Uninstrumephy-*.AppImage
./Uninstrumephy-*.AppImage
```

O AppImage usa só a CPU. Para usar GPU NVIDIA, rode pelo código-fonte.

## Rodar pelo código-fonte

Precisa de [uv](https://docs.astral.sh/uv/getting-started/installation/) 0.13.5+ e FFmpeg. No Linux, instale também a PortAudio (`portaudio` no Fedora, `libportaudio2` no Ubuntu/Debian).

```bash
git clone https://github.com/not-cubic/uninstrumephy.git
cd uninstrumephy
uv sync
uv run main.py
```

- **Windows:** antes, rode `winget install --id=astral-sh.uv -e` e `winget install Gyan.FFmpeg`, e reabra o terminal.

## Pedaleira (opcional)

1. Conecte a ESP32-S3 pela USB nativa.
2. Na aba **Hardware**, carregue um preset e clique em **Enviar para hardware**.
3. Para ouvir: botão de gravação → **Entrada UAC** `ESP32-S3 Processed Audio` → **Monitorar ao vivo**.

## Desenvolvimento

```bash
uv run pytest
uv run main.py --self-test
```

Para publicar uma versão: **Actions** → **Release (AppImage)** → **Run workflow**.

## Créditos e licença

- Ícone: "Guitar bass head icon" by [Delapouite](https://delapouite.com) under [CC BY 3.0](http://creativecommons.org/licenses/by/3.0/).
- Licença [GPL-3.0](COPYING).
