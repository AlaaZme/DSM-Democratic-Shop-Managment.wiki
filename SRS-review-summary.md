![](https://raw.githubusercontent.com/AlaaZme/DSM-Democratic-Shop-Managment/master/Docs/imageedit_14_6936051189.gif)
# DSM - SRS review summary


* ### issues came up during the SRS

| # | Issue |  came up solutions   |
|---|-------|-----|
| 0 |    language to be used     |  english|
| 1 | determine  facebook posts  |  by admins choice     |
| 2 |    Volunteers contact list | from Volunteer's DB  |
| 3 |    volunteers schedule | include a link     |
| 4 |    different authentications  | shift manager / supplier|
| 5 |    discourse  | only a link|


 ## client's requirements mail 

1)  הזדהות: משתמש מנהל יוכל ליצור חשבון למשתמש חדש, פרטי משתמש יכילו: שם, אימייל וטלפון.
אפשרות ליצור חשבונות מתוך קובץ בפורמט csv או ג'סון
2) האפליקציה צריכה להכיל לינק לדיסקורס (הפורום שלנו)
3) האפליקציה צריכה להכיל דף קשר של כל החברים (שם טלפון ואימייל)
4)  האפליקציה צריכה להכיל לינק ללוח תורנויות
5)האפליקציה צריכה לספק ממשק REST, כך שנוכל לגשת דרך אפליקציות אחרות
6) שפת פיתוח לצד שרת: python Django  -> we discussed it with client and went with node-js
7) שפת פיתוח לצד לקוח: ionic  אם אתה רוצה לבנות אפליקציה היברידית (לדפדפן ולטלפון) או ב java לאנדרואיד.
האפליקציה צריכה ליהיות ניתן להורדה בפורמט apk
8) אפשרות לשליחת התראה כללית לכל המשתמשים

 ### second part
**רעיון 2: הצעת מוצרים חדשים לחנות**
הסבר כללי: הקואופרטיב מעוניין שהחברים בו יוכלו למצוא את המוצרים שהם רוצים בחנות ולא בחנויות אחרות. לכן חברי הקואופרטיב מעלים הצעות למוצרים חדשים. צוות ספקים הוא הצוות שאחראי לתקשורת מול ספקים חיצוניים שמהם הם מקבלים את המוצרים שצריך בחנות. הצוות גם אחראי על המלאי, כאשר מוצר מסוים מתחיל להיגמר הם צריכים להזמין עוד.

1)משתמש יכול להעלות הצעה למוצר חדש שכוללת תמונה וטקסט.

2)אפשרות למתן תגובות לכל הצעה ולעשות לייק

3)אפשרות להזין כמה לייקים ההצעה צריכה לאסוף על מנת שהיא תבחר, אפשרות אשר תהיה פתוחה רק לאנשי הצוות

4)לכל הצעה צריך ליהיות סטטוס (טרם התקבלה, עברה, הוזמנה לחנות, הגיע לחנות וכו)

5)אפשרות להציג את ההצעות על פי תאריך, סטטוס, שם חבר שהעלה, כמות הצבעות וכו

### team meeting & SRS review summary 
[Google Docs link](https://drive.google.com/open?id=0B_XSkcez-hlYS2R0d0VsOGJNNWs)

* ### Team members assignments - 

| # | Task | Assigned to | Status |
|---|------|-------------|--------|
| 0 | rest api     |   all          | in pogress all must be in sync         |
| 1 |login /create/edit  user     |  Alaa Daoud            | in progress       |
| 2 | suggest product /products list     | mustafa abu dalu         | in progress       |
| 3 | push notification     |  Zohdi khaskia       | to be started      |
| 4 | view employees      |   Zohdi khaskia          |to be started      |
| 5 | view schedule     |   khaled khaskia         | to be started        |
| 6 | DB managment & server    |  Alaa Daoud &    Mustafa abu dalu          | in progress         |
| 7 |facebook posts   |  ahmad sabbah        | to be started      |
| 8 | discourse link   |  ahmad sabbah        | to be started      |
| 9 |Design   |  khaled khaskia      | to be started      |

 * ### Technological experience with prototype. 
- **ionic 2** -the prototype was built mainly using the technology that is going to be used in the final product,
mainly to have our hands down on the programming language and environment that will used,the language we will be using is        ionic2   its derived from angular2 but simpler - the main routing in the language is mainly between pages and not 
components which makes it easier than regular angular 2 (main routing is components) in addition it support ios / andriod platforms. instead of writing two separate codes,
lot of documentation and ready components can be found in the ionic 2 official site which makes this language very suitable for our application.

- **server side nodejs** - first time will using nodejs - to be sure this technology suits us we started with a simple login/register functions - during the programming **we found a lot of helpful resources and user made libraries**
its not an easy language but thanks to all contributes to (npm) lib makes coding much easier. (open source)

- **DB - Mongo DB** - very popular with nodejs seemed like a natural choice - 
   during our programming we figured it was a Wise decision, it is pretty simple and convenient to work with mongo and nodejs while synchronizing (data) using nodejs schemes. found lot of helpful libraries and documentation (open source)
    
  
