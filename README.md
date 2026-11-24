# Mobile AR Solar System Interactive Map

[![Unity](https://img.shields.io/badge/Unity-2022.3%20LTS-000000?style=flat&logo=unity&logoColor=white)](https://unity.com)
[![C#](https://img.shields.io/badge/C%23-.NET%20Standard%202.1-239120?style=flat&logo=dotnet&logoColor=white)](https://docs.microsoft.com/dotnet/csharp/)
[![ARFoundation](https://img.shields.io/badge/ARFoundation-ARCore%20Android-green?style=flat)](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@latest)
[![DOTween](https://img.shields.io/badge/Animation-DOTween%20Pro-red?style=flat)](http://dotween.demigiant.com/)

> Здесь лежит архитектурный срез C#-кода (`Assets/Scripts`) для ревью. Тяжёлые 3D-ассеты планет, текстуры и платные пакеты в репозиторий не добавлены.

---

## О проекте

Образовательное мобильное AR-приложение, моя выпускная квалификационная работа (бакалавриат «Прикладная информатика (в экономике)», Тольяттинская академия управления, 2024).

Приложение находит горизонтальную поверхность, ставит на неё 3D-модель Солнечной системы, двигает планеты по орбитам и открывает карточки с описанием по нажатию.

---

## Схема работы

```mermaid
flowchart TD
    ARCamera["AR Camera (ARCore Video Feed)"] --> PlaneManager["ARPlaneManager (Horizontal Plane Tracking)"]
    PlaneManager --> Raycast["ARRaycastManager (Hit Testing on Planes)"]
    Raycast --> Placement["ARPlanePlacementController (Screen Tap Raycast)"]
    Placement --> Spawn["Spawn Solar System Root (DOTween Ease.OutBack)"]
    Spawn --> DisablePlanes["Disable Plane Visualizers (Draw Call Saving)"]

    Data["PlanetDataSO (Orbital Periods & Textual Info)"] --> Orbit["OrbitalMotionController (Zero-Allocation Update)"]
    Orbit --> Selection["Planet Tap / Interaction Trigger"]
    Selection --> Tween["Procedural Selection Pulse (DOTween)"]
    Selection --> UI["PlanetInfoView (uGUI Popup Modal Animation)"]
```

---

## Инженерные решения

### 1. Поиск плоскостей и экономия Draw Calls
`ARRaycastManager` фильтрует попадания по полигонам плоскостей (`PlaneWithinPolygon`). После спавна Солнечной системы визуализация плоскостей ARCore отключается, чтобы не тратить лишние draw calls.

### 2. Орбиты без лишних аллокаций
Расчёт позиций в `OrbitalMotionController` использует кэшированный `Vector3` и тригонометрию без выделения памяти в `Update`. Анимации появления и карточек сделаны через `DOTween` с очисткой твинов в `OnDestroy`.

### 3. Данные в ScriptableObjects
Параметры планет (периоды обращения, наклоны осей, радиусы, тексты и цвета орбит) вынесены в `PlanetDataSO`, поэтому новые объекты добавляются без правки кода.

---

## Структура кода

```text
Assets/Scripts/
├── AR/
│   └── ARPlanePlacementController.cs    # Поиск плоскостей, спавн и отключение визуализации ARCore
├── Configs/
│   └── PlanetDataSO.cs                  # ScriptableObject с параметрами и описанием планет
├── Simulation/
│   └── OrbitalMotionController.cs       # Орбиты, вращение и выбор планет
└── UI/
    └── PlanetInfoView.cs                # Карточка описания на uGUI Canvas с DOTween
```
