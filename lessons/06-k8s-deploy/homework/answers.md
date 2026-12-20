# תשובות – שיעור 6

טיוטה לבדיקה: תשובות הנוגעות לתוצאות הרצה מתארות את התוצאה הצפויה; יש לאמת אותן ב-cluster המקומי לפני הגשה.

1. בנינו images בשמות ובתגיות מפורשים כדי שה-Deployments ימצאו בדיוק את ה-images המקומיים. בלי imagePullPolicy: Never, Kubernetes עשוי לנסות להוריד image מה-registry אם הוא אינו זמין מקומית, בהתאם למדיניות המשיכה.

2. פקודת פענוח לדוגמה ב-CMD (נדרש Python):
   `kubectl get secret postgres-secret -n shoplist -o jsonpath="{.data.POSTGRES_PASSWORD}" | py -c "import sys,base64; print(base64.b64decode(sys.stdin.read()).decode())"`
   Base64 הוא קידוד, לא הצפנה; מי שמורשה לקרוא את ה-Secret יכול לפענח את הערך.

3. ה-PVC שבקובץ postgres-pvc.yml ואופן חיבורו ב-postgres-deployment.yml שומרים את הנתונים מחוץ ל-pod. מחיקת ה-PVC עלולה למחוק את הנתונים, בהתאם למדיניות השמירה של אמצעי האחסון.

4. Kubernetes אינו משתמש ב-depends_on. אם backend עדיין לא מוכן, readinessProbe מונע הפניית תעבורה אליו דרך ה-Service עד שהבדיקה מצליחה; אם התהליך קורס הוא יופעל מחדש לפי מדיניות ה-Deployment.

5. תוצאה צפויה בד8: שינוי ה-selector ל-backnd משאיר את ה-pods רצים, אך ל-Service לא יהיו endpoints מתאימים. בדפדפן בקשות ל-backend ייכשלו, ולאחר החזרת התווית backend והחלת הקובץ הקישור יתחדש. יש לאמת בהרצה.

6. משתני סביבה שמקורם ב-ConfigMap נטענים בזמן יצירת ה-container. מעדכנים את ההגדרה ומריצים `kubectl rollout restart deployment/backend -n shoplist` כדי ליצור pods שקוראים את הערך החדש.

7. ב-12 קובצי המשאבים מוגדר namespace: shoplist, ובקובץ namespace.yml מוגדר שם ה-Namespace עצמו. לעותק נוסף נדרש לשנות את הגדרת ה-namespace בכל 13 קובצי ה-YAML (אין לשנות אוטומטית שמות images או מסד נתונים), וכן לבחור NodePort פנוי. Helm מאפשר להגדיר את ה-namespace והערכים באופן מרוכז.
