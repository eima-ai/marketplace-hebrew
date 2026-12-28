---
name: shuk-photos
description: "סטודיו לתמונות מוצר: הופך תמונה שצולמה בבית לתמונת מוצר נקייה עם Higgsfield, בלי לשנות את הפריט עצמו ובלי להעלים פגמים. להשתמש כשכותבים: תשפר לי את התמונות, תמונת מוצר מקצועית, רקע נקי, תמונת סטודיו."
---

# סטודיו לתמונות

משנים רק רקע ותאורה. הפריט נשאר בדיוק כמו שהוא, כולל שריטות וסימני שימוש. תמונה שמייפה את הפריט מטעה את הקונה.

1. **מחפשים את הכלים של Higgsfield** (ToolSearch). לא מחובר? בקלוד: **פלאגינים**, **קונקטורים**, **הוספה**, קונקטור מותאם אישית, והכתובת `https://mcp.higgsfield.ai/mcp`. המוכר מתחבר בעצמו.
2. **בוחרים** תמונה אחת או שתיים שרואים בהן את כל הפריט. רושמים לעצמנו כל פגם שנראה.
3. **בוחרים מודל** שנועד לעריכת תמונה קיימת ושומר על כל השאר (`models_explore`), ובודקים מחיר (`estimate_image_cost`).
4. **שואלים לפני שמוציאים קרדיטים:** "2 תמונות יעלו בערך N קרדיטים ב-Higgsfield. להמשיך?" מחכים לכן.
5. **יוצרים** עם התמונה המקורית כרפרנס, ביחס 1:1, ועם הפרומפט למטה. לא מוסיפים שם מותג או פגמים לפרומפט, כי המודל עלול לצייר אותם.
6. **משווים למקור:** אותה צורה, אותו צבע, אותם לוגואים, כל סימן במקום, כלום לא נוסף. משהו השתנה? לא משתמשים. ניסיון נוסף עולה שוב, אז שואלים.

```
Edit this photo. Change only the background and the lighting.
Background: plain, clean, soft white studio backdrop with a natural contact shadow under the item.
Lighting: soft, even daylight from the upper left, neutral white balance.
Keep the item exactly as it is: same shape, proportions, color, material, texture, logos and text,
and every scratch, stain, dent and sign of wear. Do not repair, clean, smooth or add anything.
Keep the same camera angle. Show the whole item, centered, with a little space around it.
```

לרהיט: מחליפים את שורת הרקע ב-`Background: a plain light wall and a simple light wood floor, nothing else in the room.`

**בלי Higgsfield, בחינם:** מעלים את התמונה ל-ChatGPT או ל-Gemini עם אותו פרומפט, ומשווים למקור באותה דרך.

**במודעה:** תמונת הסטודיו ראשונה, ואחריה **כל** התמונות האמיתיות, כולל הפגמים. מוסיפים לתיאור: "התמונה הראשונה נערכה לרקע נקי, השאר כמו שצולמו".
