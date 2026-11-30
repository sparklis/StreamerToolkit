# Streamer Toolkit | أدوات الستريمر

**Live site / الموقع:** https://sparklis.github.io/Streamer-Toolkit/

Free browser tools for any streamer. Everything runs on your device, and your images are never uploaded anywhere. No sign-up, nothing to install.

## Tools

| Tab | What it does |
|---|---|
| **Panels** | Twitch "About" panels. Drag text anywhere, add images, logos, icons and social badges, put an image or GIF behind it. 9 ready presets. |
| **Stream Screens** | 1920×1080 screens for OBS: Starting soon, Be right back, Stream ended, Offline. |
| **Banners & Thumbnails** | Profile picture (with circle crop), channel banner, video thumbnail, X/Twitter header, Discord banner, square post. |
| **Weekly Schedule** | Fill in your week and get a ready schedule image. |
| **Emote & Badge Resizer** | One image or GIF to every Twitch size (emotes 112/56/28, badges 72/36/18). Pixel-art mode, sticker outline, chat preview, ZIP download, file-size warnings. |
| **Background Remover** | Makes plain-color backgrounds transparent (PNG, JPG, WebP, GIF) with an erase/restore brush. |
| **GIF Tools** | Change speed, reverse, ping-pong, shrink, or turn a short video into a GIF. |

Also: undo/redo, save and reopen your whole project, **English / العربية**, and install as an app (works offline).

## Vibes and quality

- **Vibe** (top of the page): Cyberpunk Edgerunner, Cozy, Gaming, Phantom Blade, Kawaii Pastel and Midnight Purple. Cozy, Phantom Blade, Kawaii and Midnight come with a scenic background. **Soft corners** rounds the sharp edges in every vibe. The **Background** button lets you use your own image for the current vibe. It stays on your device only.
- **Quality** (top of the page): one menu that controls every download. Pick *Small file*, *Balanced*, *High* or *Maximum*, or set it by hand: image size (×0.5 to ×3), format (PNG, JPG, WebP) and its quality, and GIF smoothness, frames and size. Panels can stay under Twitch's 2.9 MB limit automatically. Choose the quality before you add your image, because High and Maximum accept bigger imports.

## Shortcuts

- Click a panel, then **arrow keys** move the selected layer (**Shift** = faster).
- **Delete** removes the layer, **Ctrl + Z** undoes, **Ctrl + Y** redoes.
- In a text box, **Enter** = new line, **Alt + arrows** moves the text while you type.

## Publish your own copy (GitHub Pages)

Upload these files to a public GitHub repository, with exactly these names:

`index.html`, `config.js`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`

Then go to **Settings → Pages → Deploy from a branch → main → / (root)**. Your site will be at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

## Your settings (`config.js`)

Edit `config.js` to add your own social links at the bottom of the page.

---

## بالعربي

أدوات مجانية لأي ستريمر، تعمل كلها داخل متصفحك وصورك لا تُرفع إلى أي مكان.

- **البانلات**: بانلات Twitch مع نصوص وصور وشعارات وأيقونات وبادجات حسابات، وصورة أو GIF خلفها.
- **شاشات البث**: قريباً نبدأ، راجع بعد شوي، انتهى البث، غير متصل (1920×1080).
- **البنرات والمصغرات**: صورة البروفايل، بنر القناة، مصغرة الفيديو، هيدر X، بنر ديسكورد.
- **جدول الأسبوع**: عبّي أيامك وتطلع صورة جدول جاهزة.
- **تغيير حجم الإيموت والبادج**: صورة واحدة إلى كل مقاسات Twitch، مع وضع البيكسل آرت وإطار الملصق ومعاينة الشات وتحميل ZIP.
- **إزالة الخلفية**: للخلفيات ذات اللون الواحد، مع فرشاة مسح واسترجاع.
- **أدوات GIF**: تغيير السرعة والعكس والذهاب والإياب والتصغير، وتحويل فيديو قصير إلى GIF.

وكذلك: تراجع وإعادة، حفظ المشروع وفتحه لاحقاً، عربي وإنجليزي، وتثبيت كتطبيق يعمل بدون إنترنت.

**الستايل والجودة:**
- **الستايل** (أعلى الصفحة): سايبربانك، كوزي، قيمنق، فانتوم بليد، كاواي، وبنفسجي منتصف الليل. الكوزي والفانتوم والكاواي والبنفسجي لهم خلفيات مرسومة، وزر **حواف ناعمة** يدوّر الحواف الحادة في كل الستايلات، وزر **الخلفية** يخليك تحط صورتك للستايل الحالي، وتبقى على جهازك فقط.
- **الجودة** (أعلى الصفحة): قائمة وحدة تتحكم في كل التحميلات. اختر ملف صغير أو متوازن أو عالية أو أقصى جودة، أو اضبطها بيدك: حجم الصورة (من ×0.5 إلى ×3) والصيغة (PNG وJPG وWebP) وجودتها، ونعومة الـGIF وعدد إطاراته وحجمه. وتقدر تخلي البانلات تحت حد Twitch (2.9 ميغا) تلقائياً. اختر الجودة قبل ما تضيف صورتك، لأن العالية والقصوى تقبل صوراً أكبر.

**اختصارات:** الأسهم تحرك الطبقة المحددة (مع Shift أسرع)، وDelete يحذفها، وCtrl + Z يتراجع، وAlt + الأسهم تحرك النص وأنت تكتب.

**للنشر:** ارفع الملفات الستة (`index.html` و`config.js` و`manifest.webmanifest` و`sw.js` و`icon-192.png` و`icon-512.png`) إلى مستودع عام في GitHub، ثم من **Settings ← Pages** اختر الفرع **main** والمجلد **/ (root)**.
