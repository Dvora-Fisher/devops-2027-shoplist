# תשובות – שיעור 2

1. מהתיקייה הראשית של הריפו:
   `docker build -t greeter:v1 lessons/02-docker-basics/homework/greeter`
2. `docker run -d -p 9000:8000 --name greeter greeter:v1` — פורט 9000 במחשב ממופה לפורט 8000 ב-container.
3. מוסיפים את `-e GREETING=Shalom` לפני שם ה-image. הפקודה המלאה: `docker run -d -p 9000:8000 --name greeter -e GREETING=Shalom greeter:v1` (לאחר הסרת ה-container הקודם, אם הוא קיים).
4. `{"message":"Shalom, Rivka!"}`
5. בהנחה ששאר קלטי הבנייה לא השתנו, שלבי הבסיס, תיקיית העבודה, העתקת requirements.txt והתקנת התלויות נלקחים מה-cache. העתקת app.py והשלבים שאחריה מחושבים מחדש, מפני שקוד האפליקציה השתנה.
