# FluentPath English Academy — Vercel-ready

## Жариялау
1. ZIP архивін ашыңыз. `index.html`, `src/`, `vercel.json` файлдары бір түбірде болуы керек.
2. GitHub репозиторийіне осы файлдарды салыңыз.
3. Vercel → Add New Project → Import Git Repository.
4. Framework Preset: **Other**. Build Command: **бос**. Output Directory: **бос** (жоба түбірі). Deploy.
5. Жарияланған `https://...vercel.app` сілтемесін телефоннан ашыңыз.

Сайт HTML/CSS/JavaScript модульдерінен тұрады. `file://` арқылы ашқанда ES modules шектелуі мүмкін; жергілікті іске қосу: `python3 -m http.server 8000` және http://localhost:8000.

## Нақты онлайн тіркелу және синхрондау
Бұл жоба **әдепкіде жергілікті демо профильмен** жұмыс істейді. Тіркелу мен құрылғылар арасында синхрондау үшін өз Firebase жобасын қосу міндетті:
1. Firebase Console → Create project.
2. Authentication → Sign-in method → Email/Password → Enable.
3. Firestore Database → Create database. `firestore.rules` ішіндегі қауіпсіздік ережесін Firebase Rules бөліміне көшіріп, Publish.
4. Project settings → Your apps → Web app → Firebase SDK config деректерін алыңыз.
5. `firebase-config.example.json` файлын `firebase-config.json` деп **түбірге** көшіріп, нақты config мәндерін енгізіңіз. Firebase Web config құпия емес, бірақ Firebase Security Rules міндетті.
6. Firebase Authentication → Settings → Authorized domains бөліміне Vercel доменіңізді қосыңыз.
7. Vercel-де қайта жариялаңыз. «Параметрлер» бөлімінде Email/Password арқылы тіркелу мен кіру іске қосылады.

Маңызды: Firebase орнатылмаған кезде тіркелу серверде жасалмайды. LocalStorage прогресі тек сол браузерде сақталады. Демо профиліңізді JSON арқылы экспорттай аласыз.

## Оқу мазмұны
- A1, A2, B1, B2, C1: әрқайсысында 8 авторлық Grammar сабағы = **40 сабақ**.
- 10 авторлық Франк стиліндегі мәтін; аударманы жасыру/көрсету.
- 6 авторлық диалог; дыбыстау, қазақша субтитр, браузер қолдаса speech recognition.
- 40 writing prompts; сөз санын тексеру, сақтау, чеклист.
- Cinema Lab: Blender қысқаметраждары және British Council/TED-Ed ресми ресурстарына сілтемелер. Видео мен субтитр үшінші тарап платформасында көрсетіледі.
- Сабақтың 4 дағдысын аяқтау, күнтізбе, деңгей бойынша прогресс, сөздік, JSON экспорт/импорт.

## Әдістемелік ескерту
Raymond Murphy, *English Grammar in Use* (5th ed.) — intermediate деңгейіндегі кітап, A1 үшін емес. B1/B2 сабақтарының тақырыптары кітап мазмұнына сәйкес таңдалды. Түсіндірмелер мен тапсырмалар авторлық, кітаптың мәтіні көшірілмейді. C1 — авторлық жоғары деңгей мазмұны, Murphy кітабының толық C1 курсы емес.

## Шектеулер
Бұл дайын жарияланатын фронтенд, бірақ толық коммерциялық LMS емес. Writing бағасы AI арқылы тексерілмейді; микрофонның сөйлеуді тануы браузерге тәуелді; сыртқы фильм субтитрлері сайттың ішінде синхрондалмайды. Серверлік тіркелу үшін жоғарыдағы Firebase қадамдары қажет.
