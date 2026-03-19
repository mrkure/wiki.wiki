```bash
ffmpeg -h encoder=hevc_nvenc
```


Formát (Zkratka) | Rozlišení (v pixelech) | Poměr stran | Běžné FPS | Typický Bitrate (HEVC) | Barevná hloubka
-- | -- | -- | -- | -- | --
HD (720p) | $1280 \times 720$ | 16:9 | 24 / 25 / 30 | 2 000 – 4 000 kb/s | 8-bit (SDR)
Full HD (1080p) | $1920 \times 1080$ | 16:9 | 24 / 25 / 30 | 4 000 – 8 000 kb/s | 8-bit (SDR)
4K Ultra HD | $3840 \times 2160$ | 16:9 | 24 / 25 / 30 | 10 000 – 20 000 kb/s | 8-bit nebo 10-bit
4K HDR / Dolby Vision | $3840 \times 2160$ | 16:9 | 24 / 25 / 30 | 15 000 – 30 000+ kb/s | 10-bit (HDR)
4K Ultra-Wide | $3840 \times 1600$ | 21:9 | 24 | 6 000 – 15 000 kb/s | 8-bit nebo 10-bit

Formát | Rozlišení (px) | Běžné FPS | Typický Bitrate | Kde se s ním potkáte?
-- | -- | -- | -- | --
8K Ultra HD | $7680 \times 4320$ | 30 / 60 | 60 – 150 Mb/s | YouTube 8K, prémiové TV, profi kamery
4K Blu-ray (Disk) | $3840 \times 2160$ | 24 | 50 – 100 Mb/s | Nejvyšší možná kvalita pro domácí kino
1080p Blu-ray | $1920 \times 1080$ | 24 | 20 – 40 Mb/s | Fyzické disky (starší standard)
HFR (High Frame Rate) | Různé (4K/8K) | 48 / 120 | 40 – 100+ Mb/s | Hobit (48 fps), Blíženec (120 fps)
ProRes / RAW | Dle kamery | 24 – 120 | 1 000+ Mb/s | Profesionální střih a Hollywood (stovky GB na film)


Bitrate | Rozlišení 4K | Rozlišení Full HD | Vítěz
-- | -- | -- | --
2 000 kb/s | Katastrofa (šmouhy) | Snesitelné (pro mobily) | Full HD
5 000 kb/s | Slabé (viditelné vady) | Velmi solidní / Ostré | Full HD
10 000 kb/s | Průměrné | Špičkové (bluray kvalita) | Remíza
20 000 kb/s | Krásné a detailní | Plýtvání daty | 4K

```python
import ffmpeg

(
    ffmpeg
    .input('vstup_4k.mkv')
    .filter('scale', 1920, -1) # Sníží rozlišení na FHD při zachování poměru
    .output('vystup_fhd.mkv', 
            vcodec='hevc_qsv', # Použije hardware v N100
            video_bitrate='5M', # Nastaví bitrate na 5000 kb/s
            acodec='copy')      # Zvuk jen zkopíruje bez překódování (šetří čas)
    .run()
)
```