# משתמשים ב-image בסיס של Python בגרסה מוגדרת.
FROM python:3.11-slim

# מורידים את סקריפט התקנת תעודות ה-CA של נטפרי (הגדרה קיימת בפרויקט).
ADD https://netfree.link/dl/unix-ca.sh /home/netfree-unix-ca.sh
# מריצים את הסקריפט להתקנת תעודות האבטחה.
RUN sh /home/netfree-unix-ca.sh
# מגדירים את נתיב התעודות עבור Node.js.
ENV NODE_EXTRA_CA_CERTS=/etc/ca-bundle.crt
# מגדירים את נתיב התעודות עבור ספריית requests.
ENV REQUESTS_CA_BUNDLE=/etc/ca-bundle.crt
# מגדירים את נתיב התעודות עבור בדיקות SSL.
ENV SSL_CERT_FILE=/etc/ca-bundle.crt
# מגדירים את נתיב התעודות עבור pip.
ENV PIP_CERT=/etc/ca-bundle.crt

# קובעים את תיקיית העבודה בתוך ה-container.
WORKDIR /app

# מעתיקים תחילה רק את רשימת התלויות כדי לנצל את ה-cache.
COPY requirements.txt ./
# מתקינים את התלויות לפני העתקת קוד האפליקציה.
RUN pip install --no-cache-dir -r requirements.txt

# מעתיקים את קוד האפליקציה לאחר התקנת התלויות.
COPY app.py ./
# מתעדים את הפורט שבו Greeter מאזין בתוך ה-container.
EXPOSE 8000
# מריצים את שרת Flask באמצעות Python בצורת exec.
CMD ["python", "app.py"]
