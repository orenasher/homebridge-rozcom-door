# homebridge-rozcom-door

English | [עברית](#עברית)

<!-- community-links:start -->
<div align="center">

<h3>📢 Apple Home Israel · בית חכם</h3>

<b>New plugins, updates and smart-home tips – first on the WhatsApp channel</b><br>
<b>פלאגינים חדשים, עדכונים וטיפים לבית החכם – קודם כל בערוץ הוואטסאפ</b>

<a href="https://whatsapp.com/channel/0029VaLzt1m77qVO7DFHaY2M"><img alt="Follow the WhatsApp channel" src="https://img.shields.io/badge/Follow%20the%20WhatsApp%20channel-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" height="46"></a>

<a href="https://whatsapp.com/channel/0029VaLzt1m77qVO7DFHaY2M"><b>👈 לחצו כאן ועקבו אחרי הערוץ בוואטסאפ 👉</b></a>

<a href="https://chat.whatsapp.com/CeHGsakbDbu6c12ygPSpp5"><img alt="WhatsApp community" src="https://img.shields.io/badge/WhatsApp%20community-128C7E?style=for-the-badge&logo=whatsapp&logoColor=white"></a>
<a href="https://www.facebook.com/share/g/1DbzBW7MWB/"><img alt="Facebook group" src="https://img.shields.io/badge/Facebook%20group-1877F2?style=for-the-badge&logo=facebook&logoColor=white"></a>
<a href="https://www.facebook.com/share/18DkzAx47R/"><img alt="Facebook page" src="https://img.shields.io/badge/Facebook%20page-0866FF?style=for-the-badge&logo=facebook&logoColor=white"></a>
<a href="https://t.me/homekitisrael"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-229ED9?style=for-the-badge&logo=telegram&logoColor=white"></a>

<sub>👥 קהילה בוואטסאפ · 👍 קבוצה בפייסבוק · 📘 דף בפייסבוק · ✈️ טלגרם</sub>

</div>
<!-- community-links:end -->

## English

Open your building's entrance door from Apple Home. The plugin shows a Rozcom Smart Intercom door as a HomeKit lock.

### Installation
1. In Homebridge UI open **Plugins**, search for `homebridge-rozcom-door` and click **Install**.
2. Open the plugin **Settings**, add a door, fill in the fields, save, and restart Homebridge.


> 📢 **Stay updated:** [follow the WhatsApp channel](https://whatsapp.com/channel/0029VaLzt1m77qVO7DFHaY2M) for new plugins and updates first. Need help? Ask in the [WhatsApp community](https://chat.whatsapp.com/CeHGsakbDbu6c12ygPSpp5), the [Facebook group](https://www.facebook.com/share/g/1DbzBW7MWB/) or on [Telegram](https://t.me/homekitisrael).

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

### Finding your values
The values come from the MQTT traffic of the Rozcom app. Do this only for your own door, and keep your building ID and code private. Never publish them.

### Support
If this plugin is useful to you, you can support its development: https://paypal.me/orenasher

## עברית

פתיחת דלת הכניסה של הבניין מאפליקציית הבית של אפל. הפלאגין מציג את האינטרקום החכם של Rozcom כמנעול ב-HomeKit.

### התקנה
1. ב-Homebridge UI עבור ל-**Plugins**, חפש `homebridge-rozcom-door` ולחץ **Install**.
2. פתח את **Settings** של הפלאגין, הוסף דלת, מלא את השדות, שמור והפעל מחדש את Homebridge.


> 📢 **רוצים להתעדכן?** [עקבו אחרי ערוץ הוואטסאפ](https://whatsapp.com/channel/0029VaLzt1m77qVO7DFHaY2M) – פלאגינים חדשים ועדכונים קודם כל שם. צריכים עזרה? שאלו ב[קהילת הוואטסאפ](https://chat.whatsapp.com/CeHGsakbDbu6c12ygPSpp5), ב[קבוצת הפייסבוק](https://www.facebook.com/share/g/1DbzBW7MWB/) או ב[טלגרם](https://t.me/homekitisrael).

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

### איך מוצאים את הערכים
הערכים נלקחים מתעבורת ה-MQTT של אפליקציית Rozcom. עשה זאת רק עבור הדלת שלך, ושמור את מספר הבניין והקוד בסוד. לעולם אל תפרסם אותם.

### תמיכה
אם הפלאגין שימושי לך, אפשר לתמוך בפיתוח שלו: https://paypal.me/orenasher

<!-- community-links-footer:start -->
## 📢 Community · קהילה

<div align="center">

<a href="https://whatsapp.com/channel/0029VaLzt1m77qVO7DFHaY2M"><img alt="Follow the WhatsApp channel" src="https://img.shields.io/badge/Follow%20the%20WhatsApp%20channel-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" height="46"></a>

</div>

**English** – Join **Apple Home Israel**, Israel's Apple Home community. The best way to stay in the loop is the **WhatsApp channel**: new plugins, updates and smart-home tips are posted there first.

| | Where | |
|:--:|---|---|
| 📢 | **WhatsApp channel** – news first ⭐ | **[Follow](https://whatsapp.com/channel/0029VaLzt1m77qVO7DFHaY2M)** |
| 👥 | WhatsApp community – questions and help | [Join](https://chat.whatsapp.com/CeHGsakbDbu6c12ygPSpp5) |
| 👍 | Facebook group – Apple HomeKit Israel | [Join](https://www.facebook.com/share/g/1DbzBW7MWB/) |
| 📘 | Facebook page | [Like](https://www.facebook.com/share/18DkzAx47R/) |
| ✈️ | Telegram channel | [Join](https://t.me/homekitisrael) |

**עברית** – הצטרפו ל‑**בית חכם – Apple Home Israel**, קהילת הבית החכם של אפל בישראל. הדרך הכי טובה להתעדכן היא **ערוץ הוואטסאפ**: פלאגינים חדשים, עדכונים וטיפים מתפרסמים שם קודם.

| | איפה | |
|:--:|---|---|
| 📢 | **ערוץ הוואטסאפ** – החדשות קודם כל ⭐ | **[עקבו](https://whatsapp.com/channel/0029VaLzt1m77qVO7DFHaY2M)** |
| 👥 | הקהילה בוואטסאפ – שאלות ועזרה | [הצטרפו](https://chat.whatsapp.com/CeHGsakbDbu6c12ygPSpp5) |
| 👍 | הקבוצה בפייסבוק – Apple HomeKit ישראל | [הצטרפו](https://www.facebook.com/share/g/1DbzBW7MWB/) |
| 📘 | הדף בפייסבוק | [לייק](https://www.facebook.com/share/18DkzAx47R/) |
| ✈️ | ערוץ הטלגרם | [הצטרפו](https://t.me/homekitisrael) |
<!-- community-links-footer:end -->
