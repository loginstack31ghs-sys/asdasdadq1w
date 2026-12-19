# LobiPlugin

Spigot **1.21.11** için lobi plugini.

## Özellikler
- Oyuncu girişte ve ölünce lobi spawn'ına ışınlanır (`371.452 -10.0 103.567`)
- `pvp` dünyasında lobiye atılmaz; ölünce pvp dünyasında `0.468 125 0.489`'da doğar
- `/register` ve `/login` sistemi (şifreler PBKDF2 ile hash'lenir)
- Sadece `lobi` dünyasında görünen scoreboard
- Multiverse ile birlikte çalışır

## Derleme
JDK 21 ve Maven gerekir.

```
mvn clean package
```

`target/LobiPlugin-1.0.0.jar` dosyasını sunucunun `plugins/` klasörüne at.
GitHub Actions her push'ta otomatik derler (Actions → Artifacts).

## Komutlar
| Komut | Açıklama | Yetki |
|---|---|---|
| `/register <şifre> <şifre>` | Kayıt ol | herkes |
| `/login <şifre>` | Giriş yap | herkes |
| `/lobi reload` | Config'i yeniler | `lobi.admin` |

## Ayarlar
`plugins/LobiPlugin/config.yml`:
- `world`, `spawn`: lobi dünyası ve doğma noktası
- `no-lobby-worlds`: lobiye atılmayacak dünyalar
- `world-spawns`: bu dünyalarda ölünce doğulacak koordinat
- `auth`, `scoreboard`: giriş süresi ve scoreboard satırları
