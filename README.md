# Quizora — a Java quiz app

**Live:** https://mi2584728-code.github.io/quizora/
**Desktop build:** `releases/download/v1.0/quizora.jar` in this repository (Java 11+, double-click or `java -jar quizora.jar`).

Quizora is a desktop quiz application written in Java Swing on a SQLite database, with an English interface, plus a small landing page that lets a visitor download the app or play a browser round.

## The desktop app

- Four Java files, 282 lines: the window and its flow, the database layer, the round logic and the question model.
- SQLite through `sqlite-jdbc`; the database file is created next to the jar on first run and seeded with questions.
- Every attempt is stored, so scores can be listed after a round.
- English interface, left to right.

It runs from the jar above, or in NetBeans as a Java with Ant project with `sqlite-jdbc` added under Libraries.

## The site

- `index.html`: what the app is, a download button for the jar, and a way into the browser round.
- `play.html`: the same quiz playable in the browser with no install, so the project can be tried from a link.
- No framework, no build step: plain HTML, CSS and JavaScript.

## Running it

Open `index.html` for the landing page, or run the jar for the desktop app. Nothing needs a server.

---

## بالعربي

كويزورا تطبيق اختبارات ديسكتوب بـ Java Swing على قاعدة بيانات SQLite، واجهته إنجليزي، وفيه صفحة صغيرة تنزّل التطبيق أو تلعب جولة من المتصفح من غير تحميل. الكود أربع ملفات و٢٨٢ سطر: النافذة، وقاعدة البيانات، ومنطق الجولة، وموديل السؤال. كل محاولة بتتسجل في قاعدة البيانات. والصفحة مبنية بـ HTML و CSS و JavaScript من غير فريمورك.
