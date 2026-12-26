# StarWarsEscape

**A\* (A-star) yol bulma algoritmasının** oyun içinde kullanımına örnek olarak geliştirdiğim, Star Wars temalı bir labirent oyunu. Python ve Pygame ile yazıldı.

Amaç, düşmana yakalanıp canlarını tüketmeden labirentteki kupaya ulaşmak.

## A* nerede kullanılıyor?

Sen her hareket ettiğinde düşman, bulunduğu kareden sana giden en kısa yolu A* ile yeniden hesaplar ve o yolda ilerler.

- Harita, `harita.txt` dosyasından okunan bir ızgaradır. Her kare bir düğümdür.
- Sezgisel fonksiyon (heuristic) olarak **Manhattan mesafesi** kullanılır: `|x1 - x2| + |y1 - y2|`
- Sıradaki düğüm, `heapq` ile tutulan öncelik kuyruğundan seçilir. Öncelik, o ana kadarki yol ile kalan tahmini mesafenin toplamıdır.
- Hedefe varınca yol geriye doğru izlenerek çıkarılır.

Algoritmanın iki sürümü var: biri duvarları engel sayar, diğeri Darth Vader için duvarları yok sayar.

## Karakterler

| Karakter | Rol | Özellik |
|---|---|---|
| Luke Skywalker | Oyuncu | 3 canı var, yakalanınca 1 can kaybeder |
| Master Yoda | Oyuncu | 3 canı var, yakalanınca yarım can kaybeder |
| Darth Vader | Düşman | Duvarların içinden geçer |
| Kylo Ren | Düşman | Her hamlede 2 kare ilerler |
| Stormtrooper | Düşman | Her hamlede 1 kare ilerler |

## Oynamak için (Windows)

Repoyu indir, `dist` klasöründeki `StarWarsEscape.exe` dosyasını çalıştır. Karakterini ok tuşlarıyla yönet.

## Not

Bu repoda oyunun derlenmiş sürümü bulunuyor. Eğitim amaçlı bir hayran projesidir, Lucasfilm veya Disney ile bağlantısı yoktur.
