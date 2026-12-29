# homebridge-rozcom-door

English | [עברית](#עברית)

<!-- community-links:start -->
<div align="center">

<a href="https://whatsapp.com/channel/0029VaLzt1m77qVO7DFHaY2M"><img alt="Follow the WhatsApp channel" src="https://img.shields.io/badge/Follow%20the%20WhatsApp%20channel-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" height="64"></a>

<h3>Apple Home Israel · בית חכם</h3>

<b>New plugins, updates and smart-home tips – first on the WhatsApp channel</b><br>
<b>פלאגינים חדשים, עדכונים וטיפים לבית החכם – קודם כל בערוץ הוואטסאפ</b>

<a href="https://whatsapp.com/channel/0029VaLzt1m77qVO7DFHaY2M"><b>👈 לחצו כאן ועקבו אחרי הערוץ בוואטסאפ 👉</b></a>

<a href="https://chat.whatsapp.com/CeHGsakbDbu6c12ygPSpp5"><img alt="WhatsApp community" src="https://img.shields.io/badge/WhatsApp%20community-128C7E?style=for-the-badge&logo=whatsapp&logoColor=white"></a>
<a href="https://www.facebook.com/share/g/1DbzBW7MWB/"><img alt="Facebook group" src="https://img.shields.io/badge/Facebook%20group-1877F2?style=for-the-badge&logo=facebook&logoColor=white"></a>
<a href="https://www.facebook.com/share/18DkzAx47R/"><img alt="Facebook page" src="https://img.shields.io/badge/Facebook%20page-0866FF?style=for-the-badge&logo=facebook&logoColor=white"></a>
<a href="https://t.me/homekitisrael"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-229ED9?style=for-the-badge&logo=telegram&logoColor=white"></a>
<a href="https://www.instagram.com/homekitisrael"><img alt="Instagram" src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white"></a>
<a href="https://www.tiktok.com/@homekitisrael"><img alt="TikTok" src="https://img.shields.io/badge/TikTok-000000?style=for-the-badge&logo=tiktok&logoColor=white"></a>

</div>
<!-- community-links:end -->

## English

Open your building's entrance door from Apple Home. The plugin shows a Rozcom Smart Intercom door as a HomeKit lock.

### Installation
1. In Homebridge UI open **Plugins**, search for `homebridge-rozcom-door` and click **Install**.
2. Open the plugin **Settings**, add a door, fill in the fields, save, and restart Homebridge.


> 📢 **Stay updated:** [follow the WhatsApp channel](https://whatsapp.com/channel/0029VaLzt1m77qVO7DFHaY2M) for new plugins and updates first. Need help? Ask in the [WhatsApp community](https://chat.whatsapp.com/CeHGsakbDbu6c12ygPSpp5), the [Facebook group](https://www.facebook.com/share/g/1DbzBW7MWB/) or on [Telegram](https://t.me/homekitisrael). Also on [Instagram](https://www.instagram.com/homekitisrael) and [TikTok](https://www.tiktok.com/@homekitisrael).

### Settings
| Field | Meaning |
|---|---|
| `name` | Name shown in Apple Home, e.g. Front Door |
| `topic` | `Intercom/BUILDING_ID/startcall` |
| `payload` | `openDoor1:CODE` (case sensitive) |
| `mqttHost` | MQTT broker of the intercom system (default `62.219.14.161`) |
| `mqttPort` | Usually `1883` |
| `unlockSeconds` | How long the lock shows "unlocked" before returning to locked, 1-30 (default `2`) |

Example (`config.json`):
```json
{
  "platform": "RozcomDoor",
  "name": "Rozcom Door",
  "doors": [
    { "name": "Front Door", "topic": "Intercom/BUILDING_ID/startcall", "payload": "openDoor1:CODE", "unlockSeconds": 2 }
  ]
}
```

### Adding to Apple Home
1. After restarting Homebridge, open the Home app. If Homebridge is already paired, the lock appears by itself.
2. Otherwise tap **+**, **Add Accessory**, and scan the QR code from the Homebridge UI home page (or enter the PIN).
3. Tap the lock to open the door. It returns to locked after `unlockSeconds`.

If the intercom server can't be reached, Apple Home shows "No Response" instead of pretending the door opened.

### Moving from the old `accessories` setup
Older versions were configured under `accessories`. That still works, but the log shows a warning. To move to the platform, put the same values in a `doors` entry (above) and remove the old accessory. Apple Home will treat it as a new lock (room, name and automations must be set again), so do it once.

### Finding your values (topic and payload)
The Rozcom app does not show your building's `topic` and `payload`, but it sends them in plain text whenever you press the open-door button. You can read them with a free network-capture app on an Android phone (no root needed).

> ⚠️ Do this only for your own door. The code opens the building entrance for anyone who has it, so keep your building number and code private. Never post them (also not in screenshots or when asking for help).

**What you need:** an Android phone with the Rozcom app installed and signed in with your own phone number (a borrowed phone is fine), and the free app **PCAPdroid** (Google Play or F-Droid).

1. Install **PCAPdroid** and open it.
2. In the capture settings, choose **Rozcom** as the target app. (Menu names can differ a little between PCAPdroid versions.)
3. Tap **Start** and accept the VPN request. It stays on the phone; nothing is sent anywhere.
4. Open the Rozcom app and press the open-door button once.
5. Go back to PCAPdroid and stop the capture. In **Connections**, find the connection to `62.219.14.161` on port `1883` (MQTT) and tap it.
6. Open the **Payload** tab and switch to text view. If it is empty, turn on the **Full payload** option in the settings and repeat steps 3-5.
7. In the text you will see two values: `Intercom/<number>/startcall` (the **topic**) and `openDoor1:<code>` (the **payload**). Copy them exactly. Upper and lower case matter.
8. In Homebridge UI open the plugin **Settings**, add a door, paste the topic and the payload, save and restart Homebridge.

If your connection goes to a different address than `62.219.14.161`, put that address in `mqttHost`.

ℹ️ These Android steps follow how PCAPdroid works, and have not been confirmed on a real phone yet. If something is different for you, tell us in the community (links above). On an iPhone, capturing needs a Mac or a transparent proxy; the easiest way is an Android phone.

### Support
If this plugin is useful to you, you can support its development: https://paypal.me/orenasher

## עברית

פתיחת דלת הכניסה של הבניין מאפליקציית הבית של אפל. הפלאגין מציג את האינטרקום החכם של Rozcom כמנעול ב-HomeKit.

### התקנה
1. ב-Homebridge UI עבור ל-**Plugins**, חפש `homebridge-rozcom-door` ולחץ **Install**.
2. פתח את **Settings** של הפלאגין, הוסף דלת, מלא את השדות, שמור והפעל מחדש את Homebridge.


> 📢 **רוצים להתעדכן?** [עקבו אחרי ערוץ הוואטסאפ](https://whatsapp.com/channel/0029VaLzt1m77qVO7DFHaY2M) – פלאגינים חדשים ועדכונים קודם כל שם. צריכים עזרה? שאלו ב[קהילת הוואטסאפ](https://chat.whatsapp.com/CeHGsakbDbu6c12ygPSpp5), ב[קבוצת הפייסבוק](https://www.facebook.com/share/g/1DbzBW7MWB/) או ב[טלגרם](https://t.me/homekitisrael). עקבו גם ב[אינסטגרם](https://www.instagram.com/homekitisrael) וב[טיקטוק](https://www.tiktok.com/@homekitisrael).

### הגדרות
| שדה | משמעות |
|---|---|
| `name` | השם באפליקציית הבית, למשל דלת כניסה |
| `topic` | `Intercom/BUILDING_ID/startcall` |
| `payload` | `openDoor1:CODE` (רגיש לאותיות גדולות וקטנות) |
| `mqttHost` | שרת ה-MQTT של האינטרקום (ברירת מחדל `62.219.14.161`) |
| `mqttPort` | בדרך כלל `1883` |
| `unlockSeconds` | כמה זמן המנעול מוצג כפתוח לפני שהוא חוזר לנעול, 1-30 (ברירת מחדל `2`) |

### הוספה לאפליקציית הבית
1. אחרי הפעלה מחדש של Homebridge, פתח את אפליקציית Home. אם Homebridge כבר מחובר, המנעול יופיע לבד.
2. אם לא: לחץ **+**, **הוסף אביזר**, וסרוק את קוד ה-QR מדף הבית של Homebridge UI (או הזן את ה-PIN).
3. לחץ על המנעול כדי לפתוח את הדלת. הוא חוזר לנעול אחרי `unlockSeconds`.

אם אי אפשר להגיע לשרת האינטרקום, אפליקציית הבית תציג "אין תגובה" במקום להעמיד פנים שהדלת נפתחה.

### מעבר מהגדרה ישנה תחת `accessories`
גרסאות ישנות הוגדרו תחת `accessories`. זה עדיין עובד, אבל מופיעה אזהרה בלוג. למעבר לפלטפורמה, העתק את אותם ערכים לרשומה תחת `doors` (ראה למעלה) והסר את האביזר הישן. אפליקציית הבית תראה מנעול חדש (צריך להגדיר מחדש חדר, שם ואוטומציות), לכן עושים זאת פעם אחת.

### איך מוצאים את הערכים (topic ו-payload)
אפליקציית Rozcom לא מציגה את ה-`topic` וה-`payload` של הבניין שלך, אבל היא שולחת אותם בטקסט גלוי בכל לחיצה על כפתור פתיחת הדלת. אפשר לקרוא אותם עם אפליקציה חינמית ללכידת תעבורה בטלפון אנדרואיד (בלי root).

> ⚠️ עשה זאת רק עבור הדלת שלך. הקוד פותח את דלת הכניסה לכל מי שמחזיק בו, לכן שמור את מספר הבניין והקוד בסוד. לעולם אל תפרסם אותם (גם לא בצילומי מסך או כשמבקשים עזרה).

**מה צריך:** טלפון אנדרואיד עם אפליקציית Rozcom מותקנת ומחוברת עם מספר הטלפון שלך (אפשר טלפון שמישהו מכיר, זה בסדר), והאפליקציה החינמית **PCAPdroid** (ב-Google Play או ב-F-Droid).

1. התקן את **PCAPdroid** ופתח אותה.
2. בהגדרות הלכידה בחר את **Rozcom** כאפליקציית היעד. (שמות התפריטים יכולים להיות שונים מעט בין גרסאות.)
3. לחץ **Start** ואשר את בקשת ה-VPN. הכול נשאר בטלפון ושום דבר לא נשלח החוצה.
4. פתח את אפליקציית Rozcom ולחץ פעם אחת על כפתור פתיחת הדלת.
5. חזור ל-PCAPdroid ועצור את הלכידה. ב-**Connections** מצא את החיבור ל-`62.219.14.161` בפורט `1883` (MQTT) ולחץ עליו.
6. פתח את הלשונית **Payload** ועבור לתצוגת טקסט. אם היא ריקה, הפעל בהגדרות את האפשרות **Full payload** וחזור על שלבים 3-5.
7. בטקסט יופיעו שני ערכים: `Intercom/<מספר>/startcall` (ה-**topic**) ו-`openDoor1:<קוד>` (ה-**payload**). העתק אותם בדיוק. אותיות גדולות וקטנות חשובות.
8. ב-Homebridge UI פתח את **Settings** של הפלאגין, הוסף דלת, הדבק את ה-topic ואת ה-payload, שמור והפעל מחדש את Homebridge.

אם החיבור שלך הולך לכתובת אחרת מ-`62.219.14.161`, הכנס אותה בשדה `mqttHost`.

ℹ️ שלבי האנדרואיד האלה מבוססים על אופן הפעולה של PCAPdroid, ועדיין לא אושרו על טלפון אמיתי. אם אצלך זה שונה, ספרו לנו בקהילה (הקישורים למעלה). באייפון הלכידה דורשת מק או פרוקסי שקוף, והדרך הקלה היא טלפון אנדרואיד.

### תמיכה
אם הפלאגין שימושי לך, אפשר לתמוך בפיתוח שלו: https://paypal.me/orenasher

<!-- community-links-footer:start -->
## 📢 Community · קהילה

<div align="center">

<a href="https://whatsapp.com/channel/0029VaLzt1m77qVO7DFHaY2M"><img alt="Follow the WhatsApp channel" src="https://img.shields.io/badge/Follow%20the%20WhatsApp%20channel-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" height="64"></a>

</div>

**English** – Join **Apple Home Israel**, Israel's Apple Home community. The best way to stay in the loop is the **WhatsApp channel**: new plugins, updates and smart-home tips are posted there first.

| | Where | |
|:--:|---|---|
| ![](https://img.shields.io/badge/WhatsApp-25D366?style=flat-square&logo=whatsapp&logoColor=white) | **WhatsApp channel** – news first ⭐ | **[Follow](https://whatsapp.com/channel/0029VaLzt1m77qVO7DFHaY2M)** |
| ![](https://img.shields.io/badge/WhatsApp-128C7E?style=flat-square&logo=whatsapp&logoColor=white) | WhatsApp community – questions and help | [Join](https://chat.whatsapp.com/CeHGsakbDbu6c12ygPSpp5) |
| ![](https://img.shields.io/badge/Facebook-1877F2?style=flat-square&logo=facebook&logoColor=white) | Facebook group – Apple HomeKit Israel | [Join](https://www.facebook.com/share/g/1DbzBW7MWB/) |
| ![](https://img.shields.io/badge/Facebook-0866FF?style=flat-square&logo=facebook&logoColor=white) | Facebook page | [Like](https://www.facebook.com/share/18DkzAx47R/) |
| ![](https://img.shields.io/badge/Telegram-229ED9?style=flat-square&logo=telegram&logoColor=white) | Telegram channel | [Join](https://t.me/homekitisrael) |
| ![](https://img.shields.io/badge/Instagram-E4405F?style=flat-square&logo=instagram&logoColor=white) | Instagram | [Follow](https://www.instagram.com/homekitisrael) |
| ![](https://img.shields.io/badge/TikTok-000000?style=flat-square&logo=tiktok&logoColor=white) | TikTok | [Follow](https://www.tiktok.com/@homekitisrael) |

**עברית** – הצטרפו ל‑**בית חכם – Apple Home Israel**, קהילת הבית החכם של אפל בישראל. הדרך הכי טובה להתעדכן היא **ערוץ הוואטסאפ**: פלאגינים חדשים, עדכונים וטיפים מתפרסמים שם קודם.

| | איפה | |
|:--:|---|---|
| ![](https://img.shields.io/badge/WhatsApp-25D366?style=flat-square&logo=whatsapp&logoColor=white) | **ערוץ הוואטסאפ** – החדשות קודם כל ⭐ | **[עקבו](https://whatsapp.com/channel/0029VaLzt1m77qVO7DFHaY2M)** |
| ![](https://img.shields.io/badge/WhatsApp-128C7E?style=flat-square&logo=whatsapp&logoColor=white) | הקהילה בוואטסאפ – שאלות ועזרה | [הצטרפו](https://chat.whatsapp.com/CeHGsakbDbu6c12ygPSpp5) |
| ![](https://img.shields.io/badge/Facebook-1877F2?style=flat-square&logo=facebook&logoColor=white) | הקבוצה בפייסבוק – Apple HomeKit ישראל | [הצטרפו](https://www.facebook.com/share/g/1DbzBW7MWB/) |
| ![](https://img.shields.io/badge/Facebook-0866FF?style=flat-square&logo=facebook&logoColor=white) | הדף בפייסבוק | [לייק](https://www.facebook.com/share/18DkzAx47R/) |
| ![](https://img.shields.io/badge/Telegram-229ED9?style=flat-square&logo=telegram&logoColor=white) | ערוץ הטלגרם | [הצטרפו](https://t.me/homekitisrael) |
| ![](https://img.shields.io/badge/Instagram-E4405F?style=flat-square&logo=instagram&logoColor=white) | אינסטגרם | [עקבו](https://www.instagram.com/homekitisrael) |
| ![](https://img.shields.io/badge/TikTok-000000?style=flat-square&logo=tiktok&logoColor=white) | טיקטוק | [עקבו](https://www.tiktok.com/@homekitisrael) |
<!-- community-links-footer:end -->
