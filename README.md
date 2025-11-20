<img width="602" height="398" alt="image" src="https://github.com/user-attachments/assets/bc4c6f3e-a11e-42c6-ac44-674e533fc9d9" /># -Windows-Fundamentals-2-Practical-Training-Report
דוח זה מסכם את תהליך הלמידה והבדיקה שבוצע במסגרת Windows Fundamentals 2 ב־TryHackMe. בפרויקט זה חקרתי לעומק כלים מערכתיים חיוניים במערכת Windows, בדקתי כיצד הם פועלים מבחינה פרקטית וביצעתי ניתוח PT (Practical Training) המדמה עבודה של טכנאי, אנליסט או SOC Analyst בסביבת Windows


הנה **דוח PT מקצועי ומעוצב** עבור **Windows Fundamentals 2**, מוכן להדבקה ל־GitHub כ־README.md או כדוח PT מלא.

---

# 🖥️ Windows Fundamentals 2 – Practical Training Report

*Hands-On System Analysis & Administrative Tools Exploration*

## 📌 Overview

דוח זה מסכם את תהליך הלמידה והבדיקה שבוצע במסגרת **Windows Fundamentals 2** ב־TryHackMe.
בפרויקט זה חקרתי לעומק כלים מערכתיים חיוניים במערכת Windows, בדקתי כיצד הם פועלים מבחינה פרקטית וביצעתי **ניתוח PT (Practical Training)** המדמה עבודה של טכנאי, אנליסט או SOC Analyst בסביבת Windows.

הדוח מתאר:

* אילו כלים נבדקו
* מה תפקידם
* כיצד ניתן לפתוח אותם
* מה בדקתי בכל כלי
* תובנות שימושיות עבור אבטחת מידע ותפעול מערכות

---

# 📚 Table of Contents

1. What is Windows
2. NTFS – New Technology File System
3. Windows\System32 Folder
4. User Accounts, Profiles & Permissions
5. UAC – User Account Control
6. Settings & Control Panel
7. Task Manager
8. MSConfig – System Configuration
9. Change UAC Settings
10. Computer Management (compmgmt.msc)
11. System Information (msinfo32)
12. Resource Monitor (resmon)
13. Command Prompt (cmd)
14. Registry Editor (regedit)
15. Additional Tools Available via MSConfig

---

# 🧪 Practical Training Summary (PT Breakdown)

## 1️⃣ What is Windows

בצעתי סקירה היסטורית של התפתחות מערכת Windows, המעבר ממחשבים עצמאיים לרשתות, כניסת Active Directory וחשיבות ניהול מרכזי בארגונים.

---

## 2️⃣ NTFS – File System Analysis

<img width="794" height="703" alt="image" src="https://github.com/user-attachments/assets/82c2c635-ecd0-483f-ac71-7963669d188c" />

<img width="754" height="692" alt="image" src="https://github.com/user-attachments/assets/96547121-4878-4254-8135-4558342e9755" />


בדקתי את יכולות NTFS:

* הרשאות לפי משתמש (ACL)
* הצפנה EFS
* ADS – Alternate Data Streams
* דחיסת קבצים
* תמיכה בקבצים גדולים

✔️ זוהי מערכת קבצים מודרנית ובטוחה יותר לעומת FAT32.

---

## 3️⃣ Windows\System32
<img width="730" height="550" alt="image" src="https://github.com/user-attachments/assets/e3882a96-4d05-42e4-974d-ebb6991c17c7" />

בדקתי תפקיד תיקיית System32 והסברתי על משתנה הסביבה:

```
%windir%
```

שמבטיח שתוכנות יוכלו לאתר את תיקיית המערכת גם אם הותקנה בכונן שונה.

---

## 4️⃣ User Accounts & Permissions

<img width="732" height="436" alt="image" src="https://github.com/user-attachments/assets/f3936a5b-79bf-42ef-bc30-fb6e70596ad2" />


הבדיקה כללה:

* הפרדה בין **Administrator** ו־**Standard User**
* מיקום פרופילי משתמשים:

```
C:\Users\<username>
```

* בדיקה ב־Local Users & Groups (lusrmgr.msc)

---

## 5️⃣ User Account Control (UAC)

<img width="698" height="547" alt="image" src="https://github.com/user-attachments/assets/2dc9ead6-d190-48c7-99c2-d1efefed283a" />


בדקתי כיצד Windows מונע הרשאות אדמין אוטומטיות וכיצד UAC מציג חלון אישור לפני פעולות מערכת רגישות.

---

## 6️⃣ Settings & Control Panel

<img width="837" height="630" alt="image" src="https://github.com/user-attachments/assets/547f9329-c6e1-4aac-922d-ade2906cf6c1" />


בדקתי:

* ההבדל בין Settings המודרני
* Control Panel המסורתי
* מעבר בין השניים בזמן ביצוע הגדרות מערכת

---

## 7️⃣ Task Manager

<img width="804" height="716" alt="image" src="https://github.com/user-attachments/assets/e64ec05a-5bac-4137-b560-2765c41df49a" />


בדקתי:

* פתיחה:

```
Ctrl + Shift + Esc
```

* ניתוח תהליכים
* הערכת עומס CPU, RAM, Disk
* טיפול בתוכנות תקועות
* חקר חיבורים חשודים

---

## 8️⃣ System Configuration (MSConfig)
<img width="584" height="563" alt="image" src="https://github.com/user-attachments/assets/801a2ce7-5525-4942-878a-dbe674edefdf" />

<img width="602" height="398" alt="image" src="https://github.com/user-attachments/assets/b162d6a2-9114-451c-923d-1e2e3ed5cfc5" />


בדקתי 5 לשוניות:

* General
* Boot
* Services
* Startup
* Tools

למדתי כיצד לבצע איתור תקלות במצב Safe Boot, ניהול שירותים והפעלת כלי מערכת דרך Selected Command.

---

## 9️⃣ Change UAC Settings

הפעלתי את הכלי דרך MSConfig → Tools
וידאתי ש־Selected Command מציג את הפקודה להפעלה ישירה.

---

## 🔟 Computer Management

הפעלתי את:

```
compmgmt.msc
```

ובדקתי כלים חשובים:

* Event Viewer
* Shared Folders
* Device Manager
* Services
* Disk Management

---

## 1️⃣1️⃣ System Information – msinfo32

הפעלתי את הכלי:

```
msinfo32.exe
```

בדקתי:

* System Summary
* Components
* Software Environment
* Environment Variables

ומצאתי את הערך החשוב:

```
ComSpec = %SystemRoot%\system32\cmd.exe
```

---

## 1️⃣2️⃣ Resource Monitor – resmon

בדקתי שימוש אמיתי במשאבי מערכת:

* CPU
* Disk
* Network
* Memory
  כולל תהליכים תקועים, קבצים נעולים ו־TCP Connections.

---

## 1️⃣3️⃣ Command Prompt

השתמשתי בפקודות בסיסיות וחשובות:

### זיהוי מערכת:

```
hostname
whoami
```

### בדיקות רשת:

```
ipconfig /all
netstat -ano
```

### עזרה לפקודות:

```
command /?
```

### ניהול רשת:

```
net help
net help user
net help share
```

---

## 1️⃣4️⃣ Registry Editor

הפעלתי:

```
regedit.exe
```

בדקתי מבנה Registry, מפתחות עיקריים (HKLM, HKCU) והסכנות בשינוי לא זהיר.

---

## 1️⃣5️⃣ Tools Accessible via MSConfig

למדתי שכל הכלים ניתן להפעיל גם ללא MSConfig — דרך Run, CMD או Start Menu.

---

# 🧩 Conclusions & Insights

✔ הכרתי לעומק את כלי הניהול המרכזיים של Windows
✔ ביצעתי הפעלות של כלי מערכת דרך שורת הפקודה
✔ ניתחתי הרשאות, פרופילים, תהליכים ושירותים
✔ למדתי לזהות בעיות מערכת נפוצות
✔ התאמתי את הידע לשימוש מעשי בעולם ה־Cyber & SOC

---

# 📁 Repository Purpose

מאגר זה מדגים:

* תהליך PT מלא ומסודר
* הבנה מעשית של מערכת Windows
* ידע חשוב לתפקידים:

  * SOC Analyst
  * IT Administrator
  * Cyber Security Student
  * Helpdesk Tier 1/2

---


?
