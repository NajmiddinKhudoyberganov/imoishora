# Imo Ishora

Ishora tili so'zlari va o'quv videolari uchun Django asosidagi veb-sayt.
Sayt orqali so'zlarni kategoriyalar bo'yicha ko'rish, ularning ishora videolarini tomosha qilish va o'quv videolarini boshqarish mumkin.

## Imkoniyatlar

- So'zlar kategoriyalar bo'yicha guruhlangan (Oila, Vaqt, Olmoshlar, Muloqot, Shaxsiy)
- Har bir so'z uchun ishora videosi
- O'quv videolari (har bir so'zga bir nechta video bog'lanishi mumkin)
- Foydalanuvchilar va ularning natijalari (`users` ilovasi)
- Django admin paneli orqali kontentni boshqarish

## Texnologiyalar

| Qism | Texnologiya |
|---|---|
| Backend | Python, Django |
| Admin panel | django-unfold |
| API | Django REST Framework |
| Baza | SQLite (standart), PostgreSQL (ixtiyoriy) |

## Talablar

- Python 3.10 yoki yangiroq
- Git

PostgreSQL o'rnatish **shart emas**: standart holatda SQLite ishlatiladi.

## Tez ishga tushirish

```bash
# 1. Loyihani yuklab olish
git clone https://github.com/FOYDALANUVCHI/REPO_NOMI.git
cd REPO_NOMI

# 2. Virtual muhit yaratish va faollashtirish
python3 -m venv venv
source venv/bin/activate            # Windows: venv\Scripts\activate

# 3. Kutubxonalarni o'rnatish
pip install -r requirements.txt

# 4. Bazani yaratish
python3 manage.py migrate

# 5. So'zlar va videolarni bazaga yuklash
python3 manage.py loaddata initial_data

# 6. Admin hisobini yaratish
python3 manage.py createsuperuser

# 7. Serverni ishga tushirish
python3 manage.py runserver
```

Keyin brauzerda oching:

| Manzil | Nima |
|---|---|
| http://127.0.0.1:8000/ | Asosiy sayt |
| http://127.0.0.1:8000/admin/ | Admin panel (6-qadamda yaratgan hisobingiz bilan kiring) |

## PostgreSQL bilan ishlatish (ixtiyoriy)

1. PostgreSQL o'rnating va baza yarating:
   ```bash
   sudo apt install postgresql postgresql-contrib
   sudo -u postgres createdb sign_db
   sudo -u postgres psql -c "ALTER USER postgres PASSWORD 'sizning_parolingiz';"
   ```
2. `.env.example` faylini `.env` nomi bilan nusxalang:
   ```bash
   cp .env.example .env
   ```
3. `.env` ichida quyidagilarni to'ldiring:
   ```
   DB_ENGINE=postgres
   DB_NAME=sign_db
   DB_USER=postgres
   DB_PASSWORD=sizning_parolingiz
   DB_HOST=localhost
   DB_PORT=5432
   ```
4. `python3 manage.py migrate` va `python3 manage.py loaddata initial_data` buyruqlarini qayta bajaring.

`.env` fayli GitHub'ga yuklanmaydi, parolni hech qachon kodga yozmang.

## Loyiha tuzilmasi

```
.
├── config/                  # Django sozlamalari va asosiy urls
├── users/                   # Foydalanuvchilar ilovasi
├── words/                   # So'zlar, kategoriyalar, o'quv videolari
│   └── fixtures/
│       └── initial_data.json    # Boshlang'ich ma'lumotlar
├── templates/               # HTML shablonlar
├── media/                   # Video va rasm fayllari
│   ├── words/videos/        # So'zlarning ishora videolari
│   ├── words/images/        # Rasmlar
│   └── training/videos/     # O'quv videolari
├── extract_landmarks.py     # Videolardan landmark ma'lumotlarini ajratish
├── manage.py
├── requirements.txt
└── .env.example
```

## Ma'lumotlarni yangilash

Admin panel orqali yangi so'z yoki video qo'shgandan keyin, boshlang'ich ma'lumotlar faylini yangilash uchun:

```bash
python3 manage.py dumpdata words.category words.word words.trainingvideo --indent 2 -o words/fixtures/initial_data.json
```

Foydalanuvchilar va ularning natijalari bu faylga kirmaydi.

## Ma'lumotlar zaxirasi

```bash
# SQLite
cp db.sqlite3 db_backup.sqlite3

# PostgreSQL
sudo -u postgres pg_dump sign_db > sign_db_backup.sql
```

## Tez-tez uchraydigan muammolar

| Xato | Sababi | Yechim |
|---|---|---|
| `externally-managed-environment` | Virtual muhit faol emas | `source venv/bin/activate` |
| `ModuleNotFoundError: No module named '...'` | Kutubxona o'rnatilmagan | `pip install -r requirements.txt` |
| `Couldn't import Django` | Virtual muhit faol emas yoki Django yo'q | Muhitni faollashtirib, `pip install -r requirements.txt` |
| Sayt ochiladi, lekin so'zlar yo'q | Ma'lumotlar yuklanmagan | `python3 manage.py loaddata initial_data` |
| Video ochilmaydi | `media/` papkasi to'liq emas | `media/` ichida fayllar borligini tekshiring |
| `Error loading psycopg2 or psycopg module` | `.env` da PostgreSQL yoqilgan, drayver yo'q | `pip install "psycopg[binary]"` yoki `.env` dagi `DB_ENGINE` ni olib tashlang |

## Muallif

Najmiddin

## Litsenziya

Litsenziya hali tanlanmagan. Boshqalar kodni qayta ishlatishi uchun repoga `LICENSE` fayli (masalan, MIT) qo'shing.
