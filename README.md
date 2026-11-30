# Shop1

Onlayn do'kon Django loyihasi.

## Tuzilishi

- `manage.py` — Django buyruqlarini ishga tushirish.
- `myshop/` — loyiha sozlamalari, URL va ASGI/WSGI konfiguratsiyasi.
- `shop/` — mahsulotlar, savat, buyurtmalar, admin va ularning testlari.
- `shop_auth/` — ro'yxatdan o'tish, kirish va parol boshqaruvi.
- `templates/` va `static/` — umumiy HTML shablonlar va statik fayllar.
- `scripts/` — yordamchi ishga tushirish skriptlari.
- `media/` — yuklangan/namuna rasmlar; `db.sqlite3` — mahalliy ma'lumotlar bazasi.
- `requirements.txt` va `render.yaml` loyiha ildizida qoladi, chunki paket o'rnatish va Render deploy sozlamalari ulardan shu joyda foydalanadi.

## Buyruqlar

```text
python manage.py runserver
python manage.py test
python manage.py seed_data
python scripts/seed_data.py
```
