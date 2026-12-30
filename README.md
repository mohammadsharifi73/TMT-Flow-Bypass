<a name="top"></a>

# TMT Flow Bypass

**[دانلود آخرین نسخه / Download the latest version](https://github.com/mohammadsharifi73/TMT-Flow-Bypass/releases/latest/download/tmt-flow-bypass.zip)** · Chrome 120 or newer

**[راهنمای فارسی](#fa)** · **[English guide](#en)**

<a name="fa"></a>

<div dir="rtl">

## راهنمای فارسی

این افزونهٔ کروم گوگل فلو (`flow.google.com`) را وقتی می‌نویسد «در کشور شما در دسترس نیست» باز می‌کند، اگر فلو عوض شد خودش را تعمیر می‌کند، و کنار جعبهٔ پرامپت چند ابزار فارسی می‌گذارد.

خود افزونه VPN نیست و IP شما را عوض نمی‌کند.

### نصب

1. فایل zip را از لینک بالای صفحه دانلود و باز کنید و پوشهٔ `tmt-flow-bypass` را جایی دائمی مثل Documents بگذارید. داخل `AppData` نگذارید، چون کروم آنجا اجازهٔ آپدیت نمی‌دهد.
2. در کروم صفحهٔ `chrome://extensions` را باز و **Developer mode** را روشن کنید.
3. &rlm;**Load unpacked** را بزنید و پوشهٔ `tmt-flow-bypass` را انتخاب کنید.
4. افزونه‌های دیگر فلو (Flow Fardin، Artech، HeleniiAi، AI Flow Bypasser) را خاموش کنید. همان پاسخ را تغییر می‌دهند و تداخل دارند.
5. تب‌های باز فلو را یک بار بارگذاری کنید.

بعد از نصب پوشه را پاک یا جابه‌جا نکنید. کروم افزونه را از همان‌جا اجرا می‌کند.

### شروع سریع

1. &rlm;VPN را وصل کنید و در `flow.google.com` با حساب گوگل خود وارد شوید.
2. روی آیکون افزونه بزنید. کلید بزرگ باید بالا باشد.
3. **باز کردن گوگل فلو** را بزنید. وقتی سیم‌ها سبز شدند، فلو باز است.

### چطور کار می‌کند

پای DNS خاصی در میان نیست. فلو موقع باز شدن از سرور گوگل تنظیماتش را می‌گیرد و یک خانهٔ آن می‌گوید کشور شما پشتیبانی می‌شود یا نه. افزونه فقط همان یک خانه را داخل مرورگر شما روشن می‌کند. درخواست‌ها، حساب و بقیهٔ پاسخ‌ها دست نمی‌خورند.

### خودش را چطور به‌روز می‌کند

- **دنبال کردن تغییرات:** هر ۱۲ ساعت کد عمومی فلو را می‌خواند. اگر جای آن خانه عوض شده باشد، روش جدید را از خود کد درمی‌آورد.
- **تعمیر خودکار:** اگر صفحهٔ محدودیت باز هم آمد، این راه‌ها را به‌ترتیب در همان تب امتحان می‌کند: بارگذاری تازه، خواندن کد فلو، روش پیش‌فرض، روش منتشرشدهٔ TMT، منبع عمومی. فقط راهی می‌ماند که واقعاً فلو را باز کرده باشد.
- **اگر هیچ راهی جواب نداد:** علت را در تب **تعمیر** می‌نویسد و روش قبلی را برمی‌گرداند.

### آپدیت افزونه

افزونه هنگام باز شدن کروم و هر ۱۲ ساعت دنبال نسخهٔ جدید می‌گردد و خبر می‌دهد.

1. **بار اول:** روی **آپدیت** بزنید و پوشهٔ `tmt-flow-bypass` را انتخاب کنید. انتخاب پوشه فقط یک بار لازم است.
2. **بار بعد:** اگر کروم برای پوشه اجازه خواست، **Allow on every visit** را بزنید.
3. **از آن به بعد:** نسخه‌های جدید بدون کلیک نصب می‌شوند. اگر تب فلو باز باشد، صبر می‌کند تا کارتان قطع نشود.

هر نسخه قبل از نصب با اثر انگشت SHA-256 بررسی می‌شود. نصب بی‌کلیک در **تنظیمات** خاموش می‌شود.

### ابزارهای استودیو

کنار جعبهٔ پرامپت خود فلو می‌نشینند و هر کدام در تب **استودیو** جدا خاموش می‌شود.

| ابزار | کارش |
| --- | --- |
| **پرامپت راست‌چین** | متن فارسی و انگلیسی درهم با ترتیب درست دیده می‌شود |
| **ترجمه به انگلیسی** | بخش‌های فارسی پرامپت انگلیسی می‌شوند. Ctrl+Z برمی‌گرداند |
| **میز کارگردان** | حرکت دوربین، قاب، لنز، نور و سبک را فارسی انتخاب می‌کنید و انگلیسی‌اش نوشته می‌شود |
| **گنجهٔ پرامپت** | ذخیرهٔ پرامپت، به‌علاوهٔ ۳۰ پرامپت آخر |
| **پرامپت منفی** | چیزهایی که نمی‌خواهید، در خط آخر پرامپت |
| **پیش‌نمایش رفرنس** | با بردن موس روی رفرنس، تصویرش دیده می‌شود |
| **خبر پایان ساخت** | وقتی در تب دیگری هستید، با اعلان و صدا |
| **تلاش دوبارهٔ خودکار** | تا ۲ بار برای هر ساخت ناموفق. از اول خاموش است، چون ممکن است اعتبار مصرف کند |

### برگشت به حالت اولیه

در **تنظیمات**، بخش **برگشت به حالت اولیه** دو دکمه دارد: **فقط روش بایپس** و **همهٔ تنظیمات**. پرامپت‌های ذخیره‌شده می‌مانند، مگر تیک پاک شدنشان را بزنید. هر دکمه دو کلیک می‌خواهد.

### محدودیت‌ها

- اگر خود سرور گوگل ساخت را از کشور یا IP شما رد کند، هیچ افزونه‌ای نمی‌تواند عوضش کند. افزونه این را در صفحه می‌گوید؛ کشور VPN را عوض کنید.
- خطای «فعالیت غیرعادی» معمولاً از IP شلوغ است. چند دقیقه صبر کنید یا سرور VPN را عوض کنید.
- بررسی سن فلو دست نمی‌خورد.
- اعتبار و سهمیهٔ حساب شما همان است که بود.

### حریم خصوصی

افزونه سروری ندارد و چیزی از حساب، پرامپت یا کوکی شما را برای TMT نمی‌فرستد. با این نشانی‌ها تماس می‌گیرد:

| نشانی | برای چه |
| --- | --- |
| `flow.google.com` و `www.gstatic.com` | خواندن کد عمومی فلو و سنجش پاسخ آن |
| `api.country.is` و `www.cloudflare.com` | پیدا کردن کشور IP برای پرچم |
| `translate.googleapis.com` | فقط وقتی دکمهٔ ترجمه را می‌زنید؛ متن فارسی پرامپت |
| `github.com`، `raw.githubusercontent.com` و `cdn.jsdelivr.net` | آپدیت افزونه و روش منتشرشدهٔ TMT |
| `flow.cfcnode.com` | آخرین راه تعمیر؛ در تنظیمات خاموش می‌شود |

</div>

[بازگشت به بالا](#top)

<a name="en"></a>

## English guide

This Chrome extension opens Google Flow (`flow.google.com`) when it says it is not available in your country, repairs itself when Flow changes, and adds a few prompt tools with full Persian support.

It is not a VPN and does not change your IP.

### Install

1. Download the zip from the link at the top, unzip it and put the `tmt-flow-bypass` folder somewhere permanent, such as Documents. Keep it out of `AppData`, where Chrome does not allow updates.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and choose the `tmt-flow-bypass` folder.
4. Turn off other Flow extensions (Flow Fardin, Artech, HeleniiAi, AI Flow Bypasser). They change the same answer and get in each other's way.
5. Reload any Flow tabs that are open.

Do not delete or move the folder afterwards. Chrome runs the extension from there.

### Quick start

1. Connect your VPN and sign in to `flow.google.com` with your Google account.
2. Click the extension's icon. The big switch should be up.
3. Click **Open Google Flow**. When the wires turn green, Flow is open.

### How it works

No special DNS is involved. While it opens, Flow asks Google's server for its configuration, and one field in it says whether your country is supported. The extension sets that one field inside your browser. Requests, your account and every other answer stay as they are.

### How it keeps itself working

- **Following Flow's changes:** every 12 hours it reads Flow's public code. If the field has moved, it takes the new place from the code itself.
- **Automatic repair:** if the country page still appears, it tries these ways in that tab, one by one: a fresh load, Flow's code, the default method, the method TMT published, the public source. It keeps only a way that really opened Flow.
- **When nothing works:** the **Repair** tab names the cause, and the earlier method comes back.

### Extension updates

The extension looks for a new version when Chrome starts and every 12 hours, and tells you.

1. **First time:** click **Update** and choose the `tmt-flow-bypass` folder. You choose it only once.
2. **Next time:** if Chrome asks about the folder, choose **Allow on every visit**.
3. **From then on:** new versions install without a click. While a Flow tab is open it waits, so your work is not interrupted.

Each version is checked against its SHA-256 fingerprint before it is installed. Installing without a click can be turned off in **Settings**.

### Studio tools

They sit next to Flow's own prompt box. Each one can be turned off in the **Studio** tab.

| Tool | What it does |
| --- | --- |
| **Right-to-left prompts** | Mixed Persian and English text shows in the right order |
| **Translate to English** | Turns the Persian parts of a prompt into English. Ctrl+Z brings them back |
| **Director's desk** | Camera moves, framing, lens, light and style at a click |
| **Prompt vault** | Saved prompts, plus the last 30 you used |
| **Negative prompt** | What you do not want, on the last line of the prompt |
| **Reference preview** | Point at a reference to see its image |
| **Tell me when it is done** | A notification and a sound while you are in another tab |
| **Retry automatically** | Up to twice for each failed generation. Off at first, since it may use credits |

### Restore to default

**Settings** > **Restore to default** has two buttons: **Bypass method only** and **All settings**. Saved prompts stay unless you tick the box to delete them. Each button needs two clicks.

### Limits

- If Google's server itself refuses to generate for your country or IP, no extension can change that. The extension tells you so on the page. Switch your VPN to another country.
- "Unusual activity" usually comes from a crowded IP. Wait a few minutes or switch the VPN server.
- Flow's age check is left alone.
- Your account's credits and quota stay the same.

### Privacy

There is no TMT server, and nothing about your account, prompts or cookies is sent to TMT. The extension contacts these addresses:

| Address | Why |
| --- | --- |
| `flow.google.com`, `www.gstatic.com` | To read Flow's public code and time its answer |
| `api.country.is`, `www.cloudflare.com` | To find the country of your IP for the flag |
| `translate.googleapis.com` | Only when you click translate; the Persian text of the prompt |
| `github.com`, `raw.githubusercontent.com`, `cdn.jsdelivr.net` | Extension updates and the method TMT published |
| `flow.cfcnode.com` | The last resort of a repair; can be turned off in Settings |

Google Flow is a product of Google. TMT Flow Bypass is not made, endorsed or supported by Google.

[Back to top](#top)
