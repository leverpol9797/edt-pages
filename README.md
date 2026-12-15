# edt-pages

دیپلویر [edgetunnel](https://github.com/cmliu/edgetunnel) برای Cloudflare Pages، میزبانی‌شده روی GitHub Pages.

## آدرس صفحه

https://leverpol9797.github.io/edt-pages/admin/

## کار صفحه

سه ورودی می‌گیرد:

- **آیدی اکانت کلادفلر**
- **توکن API کلادفلر** (با مجوز `Cloudflare Pages: Edit` و `Workers KV Storage: Edit`)
- **رمز پنل** (متغیر محیطی `ADMIN`)

و با زدن دکمهٔ **دیپلوی**، یک پروژهٔ جدید در Cloudflare Pages می‌سازد، متغیرها و KV را تنظیم می‌کند، `_worker.js` را آپلود می‌کند و در پایان **آدرس `*.pages.dev`** را نمایش می‌دهد.

## زیرساخت

- رلهٔ CORS: `https://edt-relay.pages.dev` (فقط درخواست‌ها را به `api.cloudflare.com` منتقل می‌کند؛ هیچ توکنی در آن ذخیره نمی‌شود)
