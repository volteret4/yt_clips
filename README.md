# yt_clips

Extrae clips de vídeos de YouTube (mejores momentos), los guarda en disco
y permite verlos en la web. Segunda pestaña para juntar varios clips en
un montaje y subirlo como vídeo nuevo a YouTube. Parte de
[tumtumpa](https://github.com/volteret4/tumtumpa-web).

**[Instalación](#instalación)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/proyectos/yt_clips/)

## Cómo funciona

- **Extraer**: pega una URL de YouTube + tiempo de inicio/fin (segundos,
  o `mm:ss`/`h:mm:ss`). El vídeo completo se descarga en la mejor calidad
  disponible una vez por `video_id` (yt-dlp, se reutiliza si ya se había
  descargado para un clip anterior del mismo vídeo) y el tramo se recorta
  localmente con ffmpeg, preservando la resolución nativa de la fuente.
- **Montaje**: elige varios clips guardados, en el orden deseado, y
  genera un vídeo concatenado. Si los clips tienen resoluciones distintas
  se escalan a la más alta del lote (nunca se downscala el de mayor
  calidad).
- **Subir a YouTube**: sube el montaje generado (privado por defecto,
  elegible no listado/público). Requiere conectar una cuenta de YouTube
  la primera vez (OAuth2, ver `CLAUDE.md` para cómo crear el cliente en
  Google Cloud Console — no usa la `YOUTUBE_API_KEY` de solo lectura del
  resto del repo).

## Instalación

Necesitas Docker.

```bash
git clone https://github.com/volteret4/yt_clips.git && cd yt_clips && cp .env.example .env
```

```bash
mkdir -p clips sources montages && touch clips.db
```

```bash
docker build -t yt-clips .
```

```bash
docker run -d --name yt-clips --restart unless-stopped --env-file .env -v "$PWD/clips.db:/app/clips.db" -v "$PWD/clips:/app/clips" -v "$PWD/sources:/app/sources" -v "$PWD/montages:/app/montages" -p 5000:5000 yt-clips
```

## Variables de entorno

```bash
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
DB_PATH=/app/clips.db
CLIPS_DIR=/app/clips
SOURCES_DIR=/app/sources
MONTAGES_DIR=/app/montages
YTCLIPS_COOKIES_FILE=/app/cookies.txt   # opcional, ver más abajo
PORT=5000
```

## Cookies (bloqueo anti-bot de YouTube)

Si yt-dlp falla con `Sign in to confirm you're not a bot` (frecuente
desde IPs de servidor), rellena `cookies.txt` en este directorio con
cookies de una sesión de YouTube logueada, formato Netscape — mismo
mecanismo que `services/tracklist` (ver su README para el paso a paso de
cómo exportarlas). Vacío por defecto, funciona igual sin cookies hasta
que YouTube empiece a pedir verificación.

## Uso

Abre <http://localhost:5000>. En **Extraer**, pega el enlace de un vídeo y los tiempos de inicio y fin. En **Montaje**, elige varios clips y júntalos; si conectas una cuenta de YouTube, puedes subir el resultado.

Sin Docker (necesita `ffmpeg`):

```bash
pip install -r requirements.txt
python3 server.py          # web en 0.0.0.0:5000
```

## Tests

```bash
pip install -r requirements.txt pytest
pytest tests/ -v
```

Los tests de `clip_extractor`/`montage` corren ffmpeg de verdad contra
vídeos sintéticos generados con `ffmpeg -f lavfi` (sin depender de
descargas reales de YouTube); `ytdlp_client`/`youtube_auth`/las rutas de
`server.py` van mockeados.
