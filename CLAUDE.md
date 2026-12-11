# Oyun Gecemiz: proje notları

Tek sayfalık oyun: `index.html` (CSS + oyun mantığı + arayüz hepsi içinde). GitHub Pages ile yayında (main dalı, kök klasör).

## Yapı (index.html içi)
- İlk `<script>`: saf oyun mantığı. Tohumlu rastgele (`RNG(seed)`), `manual(code)` = bomba kılavuzu (sadece 4 haneli koda bağlı), `bomb(code, level)` = bomba, `duetState(code, log)`, `korState(log)`.
- İkinci `<script>`: arayüz. `V.*` görünümler, `A.*` eylemler, `render()`.
- Oyun durumu = kod + hamle günlüğü (log). İki cihaz aynı kod ve günlükle aynı durumu üretir.

## Senkron
- `peerjs.min.js` (PeerJS 1.5.5, MIT, LICENSE-peerjs.txt). Oda kimliği isimlerden türetilir: `oyungecemiz-v1-<p1>-<p2>-a/b`.
- Her cihaz kendi durumunu `{v:1, me, duet:{c,l}, kor:{c,l}, bomb:{...}}` olarak karşıya yollar (`publish()`), karşıdan gelen `peers[0].presence` olur.
- Günlük birleştirme: `mergeLog` (önek uzatma, çakışmada küçük peer id kazanır).
- claude.ai artifact olarak açılırsa `window.claude.use('room')` kullanılır; PeerJS yoksa tek cihaz modu.

## Kurallar
- Telefon önce (390px). Türkçe arayüz.
- Bağlantı olmadan da her oyun kodla oynanabilir kalmalı.
- Bomba kuralları koda göre değişir; kılavuz doğrudan cevap vermez, kasadaki bilgilere (seri no, pil, göstergeler, düğme rengi) bağlıdır.
