# دخل‌وخرج — نسخه وب آفلاین ۲

یک برنامه فارسی برای ثبت هزینه‌ها، مدیریت بدهی و طلب، بودجه ماهانه و مرور هزینه‌ها. این نسخه یک وب‌اپ استاتیک است و به سرور برنامه‌نویسی یا حساب کاربری نیاز ندارد.

## امکانات
- ثبت هزینه با دسته‌بندی و یادداشت
- گزارش هزینه امروز و ماه جاری
- جست‌وجو و فیلتر تراکنش‌ها
- نمایش مجموع هزینه بر اساس دسته‌بندی
- تنظیم بودجه ماهانه و نمایش درصد مصرف
- ثبت بدهی و طلب، افزودن مبلغ به مورد موجود و ثبت تسویه جزئی
- خروجی CSV و پشتیبان‌گیری/بازیابی JSON
- ذخیره اطلاعات در IndexedDB و کش فایل‌های برنامه برای استفاده آفلاین

## انتشار با GitHub Pages
فایل‌های این پوشه را در همان مسیر فعلی فایل‌های نسخه قبلی قرار دهید و فایل‌های هم‌نام را جایگزین کنید. در GitHub Pages، شاخه `main` و پوشه `/ (root)` را انتخاب کنید.

## افزودن به iPhone
آدرس HTTPS سایت را در Safari باز کنید، صبر کنید تا کامل بارگذاری شود، سپس Share → Add to Home Screen را بزنید. برای اولین بار باید آنلاین باشید تا فایل‌ها کش شوند. پس از آن برنامه و داده‌های ذخیره‌شده می‌توانند بدون اینترنت باز شوند.

## نکات مهم
- داده‌ها در حافظه همان مرورگر و همان دستگاه ذخیره می‌شوند؛ پاک کردن داده‌های سایت یا مرورگر ممکن است آن‌ها را حذف کند.
- نسخه ۲ از همان پایگاه داده نسخه ۱ استفاده می‌کند و اطلاعات هزینه‌ها، بدهی‌ها و تسویه‌های قبلی را نگه می‌دارد.
- بازیابی پشتیبان، داده‌های فایل را به داده‌های فعلی اضافه یا بر اساس شناسه جایگزین می‌کند؛ پیش از بازیابی، یک پشتیبان تازه بگیرید.
- اعلان‌های زمان‌بندی‌شده در وب‌اپ iOS تضمین‌شده نیستند.
- همگام‌سازی بین چند دستگاه وجود ندارد.


## Version 3 additions
- Income entries and monthly income/net totals.
- Six-month income-versus-expense chart and category spending chart.
- Separate حساب و کتاب project accounts with optional budgets and their own expense records.
- Existing IndexedDB data is retained; the database is upgraded in place.
- Version 3 backup includes incomes, projects, and project expenses.


## Version 3.1
- Added separate savings goals with deposits, withdrawals, progress, and transaction history.
- Moved the monthly budget to its own page without changing the existing localStorage budget key.
- Added custom date/time selection for expenses, income, and project expenses.
- Added 30-day and selectable-month charts, full CSV export, and a print-ready Persian financial report (Save as PDF in the print dialog).
- IndexedDB schema version 3 adds savings stores in-place; existing stores and records are retained.
