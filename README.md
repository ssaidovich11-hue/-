# Намоз қулф (NamazLock)

Барномаи Android: 20 дақиқа пеш аз намоз телефонро пурра қулф мекунад
(Lock Task Mode + Device Owner), то вақти намоз. Ҳатто «Хона» ва «Қафо» кор намекунанд.
Танҳо тугмаи занги ёрии таъҷилӣ (112) дастрас аст.

## 1. Сохтани APK
1. Android Studio-ро кушо → File → Open → папкаи NamazLock.
2. Интизор шав, то Gradle синхрон шавад (интернет лозим).
3. Build → Build APK(s). Ё телефонро бо USB пайваст кун ва Run-ро зер кун.

## 2. Насби Device Owner (як маротиба)
1. Дар телефон: Танзимот → Дар бораи телефон → 7 маротиба «Build number» → Танзимоти таҳиягар → «USB debugging»-ро фурӯз кун.
2. **Ҳамаи ҳисобҳоро** (Google ва ғайра) муваққатан дар Танзимот → Ҳисобҳо нест кун. Бе ин Android иҷозат намедиҳад.
   Баъди насб метавонӣ ҳисобҳоро баргардонӣ.
3. Дар компютер:

   adb install -t app-debug.apk
   adb shell dpm set-device-owner com.namazlock.app/.AdminReceiver
   adb shell appops set com.namazlock.app SYSTEM_ALERT_WINDOW allow

4. Барномаро кушо. Бояд «Device Owner ✔» бинӣ. Тугмаи «Санҷиш»-ро зер кун, то қулфро 1 дақиқа тафтиш кунӣ.
5. Дар Танзимот → Батарея барои барнома «Бе маҳдудият» гузор (то ҳушдорҳо кушта нашаванд).
   Дар Xiaomi/Oppo/Huawei ва ғ. «Автостарт»-ро ҳам фурӯз кун.

## Роҳи наҷот (агар лозим шавад)
- Дар худи барнома: тугмаи «Бекор кардани Device Owner» (ҳангоми қулф набуда).
- Бо adb: adb shell dpm remove-active-admin com.namazlock.app/.AdminReceiver
  (кор мекунад, чунки дар манифест testOnly=true гузошта шудааст).
- Дар вақти қулф: телефонро хомӯш ва фурӯзон кун ва ё бо adb: adb shell am force-stop com.namazlock.app

## Танзимот
Дар Scheduler.kt: LEAD_MIN (20), координатаҳо, REQUIRE_CONFIRM (тугмаи «Намоз хондам»).
Усули ҳисоб: Муслим Ворлд Лига + мазҳаби ҳанафӣ. Агар вақтҳо аз вақти расмии Душанбе фарқ кунанд,
дар Scheduler.timesFor усули ҳисобро иваз кун.

## Сохтани APK бе Android Studio (GitHub)
1. Дар github.com ҳисоб кушо ва репозитории нав созед (New repository).
2. Ҳамаи файлҳои ИН папкаро (на худи ZIP-ро) ба репозиторий бор кун: Add file → Upload files.
3. Папкаи .github/workflows/build.yml-ро бо дасти худ созед, агар бор нашуд:
   Add file → Create new file → номи файл: .github/workflows/build.yml → мазмунро аз ин лоиҳа нусха кун.
4. Табъи Actions → «Build APK» → Run workflow. Баъд аз 3–6 дақиқа дар поёни саҳифа «NamazLock-apk» пайдо мешавад: онро боргирӣ кун ва ZIP-ро кушо.
