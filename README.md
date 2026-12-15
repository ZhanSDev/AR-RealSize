# AR RealSize — AR-приложение для Android (Unity 6 + AR Foundation + ARCore)

Приложение открывает камеру, находит горизонтальные поверхности (пол, стол) и по тапу
ставит 3D-модель **в реальном размере 1:1** (1 единица Unity = 1 метр).
Сделано по инструкции «Unity 6 AR қолданбасын телефонға орнату» (раздел Android).

## Версии

| Компонент | Версия |
|---|---|
| Unity | **6000.3.26f1** (Unity 6.3) |
| Шаблон проекта | AR Mobile (`com.unity.template.ar-mobile` 2.1.3) |
| AR Foundation | 6.5.0 |
| Google ARCore XR Plugin | 6.5.0 |
| XR Plug-in Management | 4.6.1 |
| Input System | 1.20.0 (включён **только** новый Input System) |
| URP | 17.3.0 |
| Android SDK / NDK / JDK | из модулей Unity: platforms 34–37, build-tools 36.0.0, NDK r27c (27.2.12479018), OpenJDK 17.0.18 |

## Что настроено и зачем

Все настройки делаются Editor-скриптами (воспроизводимо), меню **AR RealSize** в Unity:

| Меню / метод | Что делает |
|---|---|
| `0. Setup All` → `ARProjectSetup.SetupAll` | всё ниже по порядку |
| `1. Configure Project` → `ARProjectSetup.ConfigureProject` | платформа Android; Player-настройки; ARCore; XR Plug-in Management |
| `2. Build Models` → `BuildModels.BuildAll` | собирает префабы из примитивов + проверка размеров |
| `3. Build Scene` → `ARProjectSetup.BuildScene` | сцена `Assets/Scenes/ARRealSize.unity` |
| `4. Project Validation (Fix All)` → `ARProjectSetup.RunProjectValidation` | то же, что кнопка Fix All в Project Validation |
| `5. Build Android APK` → `ARProjectSetup.BuildAndroid` | Setup All + сборка `Builds/ARRealSize.apk` |
| `Verify Model Sizes` → `BuildModels.VerifyAll` | только проверка размеров префабов |

Настройки (шаги 3–5 инструкции):

- **Платформа**: Android (Build Profiles / Switch Platform), сборка `.apk` (не `.aab`).
- **Scene List**: только `Assets/Scenes/ARRealSize.unity`.
- **XR Plug-in Management → Android**: включён **Google ARCore**, Initialize XR on Startup.
- **Player**: Company `Student`, Product `AR RealSize`, Package `com.student.arrealsize`.
- **Minimum API Level = 25 (Android 7.1)**. Инструкция говорит «24 или выше», но ARCore 6.5 на Unity 6.3
  требует минимум 25 при OpenGLES3 + ARCore Required (это прописано в
  `ARCoreProjectValidationRules.cs` пакета ARCore) — поэтому 25.
- **Target API**: Automatic (максимальный установленный).
- **Scripting Backend IL2CPP**, **Target Architectures: только ARM64** — требование Google Play и ARCore.
- **Graphics APIs: только OpenGLES3** (Vulkan убран; для Vulkan ARCore требует API 29+).
- **ARCore = Required** — приложение ставится только на устройства с поддержкой ARCore.
- **Ориентация**: Portrait.
- **URP**: в `URP-Performant-Renderer` есть **ARBackgroundRendererFeature** (из шаблона) — без неё вместо камеры чёрный экран.
- **Project Validation**: скрипт вызывает правила XR Core Utils (через reflection, т.к. метод internal)
  и выполняет Fix All; результат пишется в лог строками `[Validation]`.

## Модели (реальные размеры)

Собраны скриптом `Assets/Editor/BuildModels.cs` из примитивов (Cube 1×1×1 м, Sphere Ø1 м,
Cylinder Ø1 м × **2 м**). Префабы в `Assets/Prefabs`, материалы URP/Lit в `Assets/Materials`.
У каждого префаба пустой корень со scale (1,1,1), pivot внизу (y = 0 — пол), коллайдеров нет.

| Модель | Части | Ш × Г × В (ожидаемо) | Измерено скриптом |
|---|---|---|---|
| Куб | коробка 0.30³ | 30 × 30 × 30 см | 30 × 30 × 30 см ✅ |
| Стол | столешница 1.20 × 0.60 × 0.04 (верх на 0.75), 4 ножки 0.05 × 0.71 × 0.05 | 120 × 60 × 75 см | 120 × 60 × 75 см ✅ |
| Стул | сиденье 0.45 × 0.45 × 0.04 (верх на 0.45), 4 ножки 0.04 × 0.41 × 0.04, спинка 0.45 × 0.45 × 0.03 | 45 × 45 × 90 см | 45 × 45 × 90 см ✅ |
| Мяч | сфера Ø0.22 | 22 × 22 × 22 см | 22 × 22 × 22 см ✅ |
| Ведро | цилиндр Ø0.30, scale Y = 0.35/2 | 30 × 30 × 35 см | 30 × 30 × 35 см ✅ |
| Дверь (доп.) | полотно 0.80 × 2.00 × 0.03 + ручки | 80 × 4 × 200 см | 80 × 4 × 200 см ✅ |

Проверка: `BuildModels.VerifyAll` считает общий Bounds всех мешей в системе координат корня
(допуск ±1 см), проверяет pivot (низ на y = 0), scale корня и отсутствие коллайдеров.
Строки `[SizeCheck]` в `setup.log` / `build.log`.

## Сцена и логика

- `AR Session` (ARSession + ARInputManager)
- `XR Origin (Mobile AR)` → Camera Offset → Main Camera (ARCameraManager, ARCameraBackground, TrackedPoseDriver);
  на XR Origin: `ARPlaneManager` (только Horizontal, визуализация — `AR Feathered Plane` из AR Starter Assets),
  `ARRaycastManager`, `PlaceObjectRealSize`.
- UI: Canvas (Screen Space Overlay, 1080×1920), сверху подсказка, над кнопками — название и размер,
  внизу кнопки 240×120: Куб / Стол / Стул / Мяч / Ведро / Дверь / **Сброс**.
- `Assets/Scripts/PlaceObjectRealSize.cs`:
  - тап → `ARRaycastManager.Raycast(..., TrackableType.PlaneWithinPolygon)` → модель в точку попадания,
    поворот к камере только по Y;
  - повторный тап — перемещение; выбор другой модели — замена (на сцене всегда одна модель); «Сброс» — удаление;
  - тап по кнопке не ставит модель: `EventSystem.IsPointerOverGameObject(touchId)` + UI-raycast в точке касания;
  - ввод: только новый Input System (`EnhancedTouch`); масштабирования жестами нет, `localScale` всегда (1,1,1);
  - текст «Стол: 120 × 60 × 75 см» считается **в рантайме** из Bounds (`ModelMeasure.cs`) — доказательство 1:1.
- Подсказки: «Наведите камеру на пол и медленно двигайте телефон» → «Выберите модель и нажмите на пол»
  → «Нажмите на пол, чтобы переместить модель».

## Как открыть и пересобрать

1. Unity Hub → **Add → Add project from disk** → `C:\Users\user\Documents\Unity_games\AR_RealSize`
   (редактор 6000.3.26f1 с модулем Android Build Support).
2. В Unity: меню **AR RealSize → 5. Build Android APK** (или File → Build Profiles → Android → Build And Run).
3. Или из командной строки (Unity должен быть закрыт):

```powershell
& "C:\Program Files\Unity\Hub\Editor\6000.3.26f1\Editor\Unity.exe" -batchmode -quit `
  -projectPath "C:\Users\user\Documents\Unity_games\AR_RealSize" -buildTarget Android `
  -executeMethod ARProjectSetup.BuildAndroid -logFile "C:\Users\user\Documents\Unity_games\AR_RealSize\build.log"
```

4. Установка на телефон:

```powershell
$adb = "C:\Program Files\Unity\Hub\Editor\6000.3.26f1\Editor\Data\PlaybackEngines\AndroidPlayer\SDK\platform-tools\adb.exe"
& $adb install -r Builds\ARRealSize.apk
& $adb shell monkey -p com.student.arrealsize 1
& $adb logcat -s Unity
```

На телефоне должен быть установлен **Google Play Services for AR** (ARCore) из Play Маркета.

## Как проверить реальный размер

1. Запустите приложение, разрешите доступ к камере.
2. Медленно водите телефоном над полом, пока не появится сетка плоскости.
3. Выберите **Куб** и нажмите на пол — появится коробка, внизу текст «Куб: 30 × 30 × 30 см».
4. Приложите рулетку к полу рядом с кубом: сторона куба должна быть ≈ 30 см
   (типичная погрешность ARCore — 1–3 см, зависит от освещения и текстуры пола).
5. Дополнительно: **Стол** — высота 75 см (сравните с настоящим столом), **Дверь** — 200 см по высоте
   рядом с настоящей дверью.

## Проблемы и решения

| Проблема | Причина | Решение |
|---|---|---|
| В шаблоне AR Mobile `Minimum API Level = 34` (Android 14) | так настроен шаблон | поставлено 25: минимум, который требует ARCore 6.5 на Unity 6.3 (по исходникам `ARCoreProjectValidationRules.cs`; 24, как в инструкции, на Unity 6.3 уже не проходит) |
| В APK был `uses-feature com.google.ar.core.depth required=true`, из-за чего телефоны без Depth API отфильтровываются | в шаблоне `ARCore Settings → Depth = Required` | скрипт ставит `Depth = Optional`. Старый тег оставался в закэшированном Gradle-проекте `Library/Bee/Android/Prj`: процессор ARCore тег только добавляет и не удаляет. Кэш удалён, сборка повторена начисто |
| Телефон в `adb devices` в статусе `unauthorized` | на телефоне не подтверждено «Разрешить отладку по USB» | подтвердить запрос на телефоне (см. чек-лист ниже). У Samsung может мешать «Автоблокировщик» |
| В build.log много строк `Failed to resolve System.Numerics.Vector4` | пакет Code Coverage (из `feature.development` шаблона) | на сборку не влияет, это шум |
| В отчёте Unity `size=832,8 MB` | это суммарный размер ресурсов в отчёте BuildReport, а не размер APK | реальный APK весит ≈ 39 МБ |
| `Project Validation` в batchmode: метод получения ошибок internal | API XR Core Utils | вызывается через reflection, затем используется публичный `BuildValidator.FixIssues`. Проверено 10 правил для Android, 0 проблем |

## Что проверено, а что нет

- ✅ Проект собирается в batchmode без ошибок, APK: `com.student.arrealsize`, minSdk 25, targetSdk 36, только `arm64-v8a`,
  ARCore `required`, разрешение CAMERA.
- ✅ Размеры всех 6 префабов проверены скриптом (отклонение 0 мм), pivot внизу, scale 1, коллайдеров нет.
- ✅ Project Validation: 0 проблем.
- ✅ Телефон Samsung Galaxy S22 (SM-S901B), Android 16 (API 36), Google Play Services for AR 1.57:
  `adb install -r` прошёл успешно, приложение запускается, ARCore-сессия стартует и находит плоскость.
  Изображение с камеры не чёрное, плоскость пола видна (точки). Модель ставится тапом через `adb shell input tap`,
  кнопка «Стол» заменила стоящую модель, текст в рантайме: «Стол: 120 × 60 × 75 см, масштаб 1 (1:1)».
  В `adb logcat` нет исключений Unity. Сообщения ARCore `width <= 0` при старте и
  `ACameraManager getCurrentDeviceId` — системный шум, на работу не влияют.
- ❗ Не проверено автоматически (нужен человек с рулеткой): совпадение размера с реальностью,
  поворот к камере, перемещение повторным тапом, «Сброс», то, что тап по кнопке не ставит модель.

## Чек-лист ручной проверки

1. [ ] При запуске видно изображение с камеры, а не чёрный экран. Сверху подсказка «Наведите камеру на пол…».
2. [ ] Через 2–5 с движения над полом появляется сетка/точки плоскости, подсказка меняется на «Выберите модель и нажмите на пол».
3. [ ] Нажать «Куб», затем на пол: появляется коробка, внизу «Куб: 30 × 30 × 30 см», масштаб 1.
4. [ ] Рулетка: сторона куба ≈ 30 см (±2–3 см).
5. [ ] Повторный тап по полу: куб **перемещается**, второй не появляется.
6. [ ] Куб повёрнут «лицом» к вам (по Y) и не наклонён; стоит на полу, не проваливается и не висит.
7. [ ] Нажать «Стол»: куб заменяется столом на том же месте, «Стол: 120 × 60 × 75 см». Высота ≈ высоте настоящего стола.
8. [ ] «Стул» 45 × 45 × 90, «Мяч» 22 см, «Ведро» 30 × 30 × 35, «Дверь» 80 × 4 × 200 (сравнить с дверью).
9. [ ] Нажатие на кнопку **не** переносит модель в точку под кнопкой.
10. [ ] «Сброс» удаляет модель, подсказка снова «Выберите модель и нажмите на пол».
11. [ ] Двумя пальцами модель не масштабируется (жестов масштаба нет).
12. [ ] Отойти на 2–3 м и вернуться: модель остаётся на месте (трекинг стабилен).
