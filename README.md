# AR RealSize — an AR app for Android (Unity 6 + AR Foundation + ARCore)

The app opens the camera, finds horizontal surfaces (floor, table), and, upon tapping, places a 3D model **in real 1:1 scale** (1 Unity unit = 1 meter).
Created following the instructions “Unity 6 AR app installation on phone” (Android section).

## Versions

| Component | Version |
|---|---|
| Unity | **6000.3.26f1** (Unity 6.3) |
| Project template | AR Mobile (`com.unity.template.ar-mobile` 2.1.3) |
| AR Foundation | 6.5.0 |
| Google ARCore XR Plugin | 6.5.0 |
| XR Plug-in Management | 4.6.1 |
| Input System | 1.20.0 (only the new Input System is included) |
| URP | 17.3.0 |
| Android SDK / NDK / JDK | from Unity modules: platforms 34–37, build-tools 36.0.0, NDK r27c (27.2.12479018), OpenJDK 17.0.18 |

## What is configured and why

All settings are made using Editor scripts (reproducible), the **AR RealSize** menu in Unity:

| Menu / method | What it does |
|---|---|
| `0. Setup All` → `ARProjectSetup.SetupAll` | everything below in order |
| `1. Configure Project` → `ARProjectSetup.ConfigureProject` | Android platform; Player settings; ARCore; XR Plug-in Management |
| `2. Build Models` → `BuildModels.BuildAll` | builds prefabs from primitives + size check |
| `3. Build Scene` → `ARProjectSetup.BuildScene` | scene `Assets/Scenes/ARRealSize.unity` |
| `4. Project Validation (Fix All)` → `ARProjectSetup.RunProjectValidation` | the same as the Fix All button in Project Validation |
| `5. Build Android APK` → `ARProjectSetup.BuildAndroid` | Setup All + build `Builds/ARRealSize.apk` |
| `Verify Model Sizes` → `BuildModels.VerifyAll` | only prefab size check |

Settings (steps 3–5 of the instructions):

- **Platform**: Android (Build Profiles / Switch Platform), build `.apk` (not `.aab`).
- **Scene List**: only `Assets/Scenes/ARRealSize.unity`.
- **XR Plug-in Management → Android: **Google ARCore** is enabled, Initialize XR on Startup.
- **Player**: Company `Student`, Product `AR RealSize`, Package `com.student.arrealsize`.
- **Minimum API Level = 25 (Android 7.1)**. The instruction says “24 or higher,” but ARCore 6.5 on Unity 6.3 requires a minimum of 25 with OpenGLES3 + ARCore Required (this is specified in the `ARCoreProjectValidationRules.cs` file in the ARCore package) — so 25.
- **Target API**: Automatic (maximum installed).
- **Scripting Backend IL2CPP**, **Target Architectures: ARM64 only** — a requirement of Google Play and ARCore.
- **Graphics APIs: OpenGLES3 only** (Vulkan removed; for Vulkan, ARCore requires API 29+).
- **ARCore = Required** — the app is installed only on devices with ARCore support.
- **Orientation**: Portrait.
- **URP**: in `URP-Performant-Renderer` there is **ARBackgroundRendererFeature** (from the template) — without it, there is a black screen instead of the camera.
- **Project Validation**: the script calls the rules of XR Core Utils (via reflection, since the method is internal) and performs Fix All; the result is written to the log in lines with `[Validation]`.

## Models (real dimensions)

Assembled by the script `Assets/Editor/BuildModels.cs` from primitives (Cube 1×1×1 m, Sphere Ø1 m, Cylinder Ø1 m × **2 m**). Prefabs are in `Assets/Prefabs`, URP/Lit materials are in `Assets/Materials`.
Each prefab has an empty root with scale (1,1,1), pivot at the bottom (y = 0 — floor), no colliders.

| Model | Parts | W × D × H (expected) | Measured by script |
|---|---|---|---|
| Cube | box 0.30³ | 30 × 30 × 30 cm, 30 × 30 × 30 cm ✅ |
| Table | tabletop 1.20 × 0.60 × 0.04 (top at 0.75), 4 legs 0.05 × 0.71 × 0.05 | 120 × 60 × 75 cm, 120 × 60 × 75 cm ✅ |
| Chair | seat: 0.45 × 0.45 × 0.04 (top: 0.45), 4 legs: 0.04 × 0.41 × 0.04, backrest: 0.45 × 0.45 × 0.01 | 45 × 45 × 90 cm | 45 × 45 × 90 cm ✅ |
| Ball | sphere Ø0.22 | 22 × 22 × 22 cm | 22 × 22 × 22 cm ✅ |
| Bucket | cylinder Ø0.30, scale Y = 0.35/2 | 30 × 30 × 35 cm | 30 × 30 × 35 cm ✅ |
| Door (optional) | panel 0.80 × 2.00 × 0.03 + handles | 80 × 4 × 200 cm | 80 × 4 × 200 cm ✅ |

Verification: `BuildModels.VerifyAll` calculates the overall Bounds of all meshes in the root’s coordinate system (tolerance ±1 cm), checks the pivot (bottom at y = 0), the root’s scale, and the absence of colliders.
The lines `[SizeCheck]` in `setup.log` / `build.log`.

## Scene and logic

- `AR Session` (ARSession + ARInputManager)
- `XR Origin (Mobile AR)` → Camera Offset → Main Camera (ARCameraManager, ARCameraBackground, TrackedPoseDriver);
 on XR Origin: `ARPlaneManager` (only Horizontal, visualization — `AR Feathered Plane` from AR Starter Assets),
  `ARRaycastManager`, `PlaceObjectRealSize`.
- UI: Canvas (Screen Space Overlay, 1080×1920), a hint at the top, the name and size above the buttons,
  240×120 buttons at the bottom: Cube / Table / Chair / Ball / Bucket / Door / **Reset**.
- `Assets/Scripts/PlaceObjectRealSize.cs`:
  - tap → `ARRaycastManager.Raycast(..., TrackableType.PlaneWithinPolygon)` → model at the hit point
    - rotation towards the camera only along the Y axis;
  - a second tap — movement; selecting another model — replacement (there is always one model on the scene); “Reset” — deletion;
  - tapping the button does not place the model: `EventSystem.IsPointerOverGameObject(touchId)` + UI-raycast at the touch point;
  - input: only the new Input System (`EnhancedTouch`); no gesture scaling, `localScale` is always (1,1,1);
  - The text “Table: 120 × 60 × 75 cm” is calculated **in runtime** from Bounds (`ModelMeasure.cs`) — proof 1:1.
- Hints: “Point the camera at the floor and slowly move the phone” → “Select the model and tap the floor”
  → “Tap the floor to move the model.”

## How to open and rebuild

1. Unity Hub → **Add → Add project from disk** → `C:\Users\user\Documents\Unity_games\AR_RealSize`
   (editor 6000.3.26f1 with the Android Build Support module).
2. In Unity: menu **AR RealSize → 5. Build Android APK** (or File → Build Profiles → Android → Build And Run).
3. Or from the command line (Unity must be closed):

```powershell
& "C:\Program Files\Unity\Hub\Editor\6000.3.26f1\Editor\Unity.exe" -batchmode -quit `
  -projectPath "C:\Users\user\Documents\Unity_games\AR_RealSize" -buildTarget Android `
  -executeMethod ARProjectSetup.BuildAndroid -logFile "C:\Users\user\Documents\Unity_games\AR_RealSize\build.log"
```

4. Installation on the phone:

```powershell
$adb = "C:\Program Files\Unity\Hub\Editor\6000.3.26f1\Editor\Data\PlaybackEngines\AndroidPlayer\SDK\platform-tools\adb.exe"
& $adb install -r Builds\ARRealSize.apk
& $adb shell monkey -p com.student.arrealsize 1
& $adb logcat -s Unity
```

The phone must have **Google Play Services for AR** (ARCore) installed from the Play Store.

## How to check the real size

1. Launch the app and allow access to the camera.
2. Slowly move the phone over the floor until a plane grid appears.
3. Select **Cube** and click on the floor — a box will appear, with the text “Cube: 30 × 30 × 30 cm” at the bottom.
4. Place the tape measure on the floor next to the cube: the side of the cube should be ≈ 30 cm
   (the typical ARCore error is 1–3 cm, depending on the lighting and floor texture).
5. Additionally: **Table** — height 75 cm (compare with a real table), **Door** — 200 cm in height
   next to a real door.

## Problems and Solutions

| Problem | Cause | Solution |
|---|---|---|
| In the AR Mobile template `Minimum API Level = 34` (Android 14) | This is how the template is configured | 25 is set: the minimum required by ARCore 6.5 on Unity 6.3 (according to the source code `ARCoreProjectValidationRules.cs`; 24, as specified in the instructions, no longer works on Unity 6.3) |
| The APK contained `uses-feature com.google.ar.core.depth required=true`, which filters out phones without the Depth API | in the template `ARCore Settings → Depth = Required` | the script sets `Depth = Optional`. The old tag remained in the cached Gradle project `Library/Bee/Android/Prj`: the ARCore processor only adds the tag and does not remove it. The cache was deleted, and the build was repeated from scratch.
| The phone is in `adb devices` with the status `unauthorized` | “Allow USB debugging” is not confirmed on the phone | confirm the request on the phone (see the checklist below). On Samsung, “Auto-lock” may interfere.
| There are many lines in build.log: `Failed to resolve System.Numerics.Vector4 | Code Coverage package (from the `feature.development` template) | does not affect the build, it’s noise |
| In the Unity report, `size=832.8 MB` | this is the total size of the resources in the BuildReport, not the APK size | the actual APK weighs ≈ 39 MB |
| `Project Validation` in batch mode: the method for retrieving errors is internal | XR Core Utils API | it is called via reflection, then the public `BuildValidator.FixIssues` is used. 10 rules for Android were checked, 0 issues |

## What has been checked and what hasn’t

- ✅ The project builds in batch mode without errors, APK: `com.student.arrealsize`, minSdk 25, targetSdk 36, only `arm64-v8a`,
  ARCore `required`, CAMERA permission.
- ✅ The dimensions of all 6 prefabs are checked by the script (deviation 0 mm), pivot at the bottom, scale 1, no colliders.
- ✅ Project Validation: 0 issues.
- ✅ Samsung Galaxy S22 (SM-S901B) phone, Android 16 (API 36), Google Play Services for AR 1.57:
  `adb install -r` was successful, the app launches, the ARCore session starts and finds the plane.
  The camera image is not black, the plane…


-----------------------------------------------------------------------------------------------------------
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
