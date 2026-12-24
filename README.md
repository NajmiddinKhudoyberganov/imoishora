# ImoIshora

Imo-ishora tili so‘zlarini video orqali o‘rgatuvchi Django veb-sayti.

**Demo:** https://imoishora.pythonanywhere.com

## Imkoniyatlar

- Kategoriyalarga bo‘lingan so‘zlar va ularning ishora videolari
- Video tezligini tanlash va so‘zlarni qidirish
- O‘rganilgan so‘zlarni belgilash va profil
- Kamera bilan mashq: MediaPipe kadrda qo‘l borligini aniqlaydi (ishora to‘g‘riligini hozircha tekshirmaydi)
- Qorong‘i rejim va telefonga moslashgan ko‘rinish
- Admin panel orqali kontentni boshqarish

## Texnologiyalar

Python, Django, Django REST Framework, django-unfold, SQLite yoki PostgreSQL, MediaPipe Hands.

## Ishga tushirish

Python 3.12 yoki yangiroq kerak.

```bash
git clone https://github.com/NajmiddinKhudoyberganov/imoishora.git
cd imoishora
python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
export USE_SQLITE=1               # Windows PowerShell: $env:USE_SQLITE="1"
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

So‘zlar va videolar repozitoriyga kiritilmagan, ularni admin panel orqali qo‘shasiz.

## Muallif

Najmiddin Khudoyberganov
