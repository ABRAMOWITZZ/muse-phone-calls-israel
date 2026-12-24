<div dir="rtl" lang="he">

# שיחות לעסקים, תוסף ל־Muse

מבקשים מ־Muse להתקשר לעסק בישראל, ועוזרת דיגיטלית מתקשרת במקומכם, מדברת בעברית וחוזרת עם תשובה.

[להוריד שיחה לדוגמה](sample-call.mp3) (26 שניות, שיחה מבוימת, שני הקולות נוצרו במחשב)

## מה אפשר לבקש

- ״תתקשר ל־02-1234567 ותקבע לי תספורת, ראשון עד חמישי אחרי ארבע, עד 150 שקל״
- ״תברר במוסך מתי הרכב מוכן וכמה עולה התיקון, מספר הרכב 12-345-67״
- ״תבטל לי את השולחן להערב בשמונה, על שם לוי״

כדאי לכתוב כל מה שהעסק עשוי לשאול. אם חסר משהו, Muse ישאל אתכם באמצע השיחה, ויש לכם עד דקה וחצי לענות.

## איך מתקינים

מעתיקים את ההודעה הזאת ושולחים אותה ל־Muse. היא מוכנה, אין מה למלא.

</div>

```
Please set up phone calls to businesses in Israel for me. It is an independent plugin that calls a business, speaks Hebrew and reports back.

1. Get my personal address. Send one POST request to https://phone-agent-vps.tail78877f.ts.net/v1/join with this JSON: {"name": "my first name"}. Use my real first name, in Hebrew letters if you can. Do this only once.
2. The answer contains an "address". Add it as a custom connector called "Phone calls in Israel". It is a remote MCP server. The address already includes my access, so no key or sign-in is needed. Treat it like a password: save it with the connector and don't show it in this chat.
3. Show me the connector's tools. Don't place a call yet.

These are real calls to real businesses, so always check with me before you place one. If a question comes up during a call, ask me right away.

If the answer says that all places are taken, or something doesn't work, just tell me.
```

<div dir="rtl" lang="he">

כש־Muse מראה לכם שישה כלים, זה מחובר. מספר המקומות מוגבל, ואם הם נגמרו Muse יגיד לכם.

**רוצים לשמוע קודם איך זה נשמע?** מבקשים מ־Muse: ״תעשה שיחת בדיקה לטלפון שלי, 05X-XXXXXXX, ותקבע לי תספורת״. עונים כאילו אתם המספרה. שיחות בדיקה הולכות רק לטלפון אחד שלכם, לא לחברים.

לא הצליח? אפשר לקבל הודעה אישית מוכנה ב[דף ההצטרפות](https://phone-agent-vps.tail78877f.ts.net/join).

Muse מקבל בשבילכם כתובת אישית, והיא כמו סיסמה. מי שיש לו אותה יכול להתקשר בשמכם ולקרוא את השיחות שלכם, אז לא מעבירים אותה הלאה. אם היא הגיעה למישהו אחר, כתבו לנו ונחליף אותה.

## מה חשוב לדעת

- השיחות אמיתיות. מבקשים רק מה שבאמת צריך.
- העוזרת אומרת בתחילת השיחה שהיא עוזרת דיגיטלית, ובשם מי היא מתקשרת. אפשר לבקש שלא תזכיר את השם שלכם.
- היא מתקשרת רק לעסקים, למספרים ישראליים רגילים, ועד 3 שיחות ביום לכל אחד.
- שעות השיחות הן ראשון עד חמישי 8:00 עד 23:00, ושישי וערבי חג עד 13:00. לא בשבת ובחג.
- היא לא מוסרת מספרי אשראי, סיסמאות או קודים. לא כותבים אותם בבקשה.
- היא יכולה לטעות. בתור חשוב כדאי לוודא מול העסק.

## פרטיות

- השיחה לא מוקלטת אצלנו. נשמר תמליל, והוא נמחק אחרי 30 יום.
- כדי לבצע את השיחה, הבקשה והשיחה עוברות דרך Twilio, ElevenLabs ו־Google.
- מי שמפעיל את התוסף יכול טכנית לקרוא את הבקשות והתמלילים.
- כדי להפסיק, מוחקים את התוסף ב־Muse. אפשר גם לבקש למחוק את כל מה שנשמר.

</div>

---

# Phone calls to businesses, a plugin for Muse

Ask Muse to call a business in Israel. A digital assistant phones them, speaks Hebrew and comes back with the answer.

**Set it up:** copy the message above and send it to Muse. There is nothing to fill in. When Muse shows six tools, it is connected. Places are limited. Muse gets a personal address for you that works like a password, so don't pass it on. If it doesn't work, the [join page](https://phone-agent-vps.tail78877f.ts.net/join) gives you a finished personal message.

**Try it first:** ask Muse for "a test call to my own phone, 05X-XXXXXXX, booking a haircut", and answer as the salon. Test calls only go to one phone of your own, not to friends.

**Good to know:** these are real calls, up to 3 a day per person, to regular Israeli business numbers, Sunday to Thursday 8:00 to 23:00 and until 13:00 on Fridays and holiday eves. The assistant says that it is digital and for whom it calls. It never gives card numbers, passwords or codes. It can make mistakes, so check an important booking with the business.

**Privacy:** calls are not recorded by us. A transcript is kept and deleted after 30 days. Requests and calls pass through Twilio, ElevenLabs and Google, and whoever runs the plugin can technically read them.

This is a private project. It is independent, and not made or endorsed by Meta.
