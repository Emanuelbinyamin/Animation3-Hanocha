<div align="center">

# 🕯️ Animation3-Hanocha

### Pure C# Blazor Server Animated Hanukkiyah & Multi-Loop Motion Lab

![.NET 7](https://img.shields.io/badge/.NET-7.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Blazor Server](https://img.shields.io/badge/Blazor-Server-FF6B00?style=for-the-badge&logo=blazor&logoColor=white)
![C#](https://img.shields.io/badge/Language-C%23-FFD700?style=for-the-badge&logo=csharp&logoColor=black)
![Scenes](https://img.shields.io/badge/Routes-2_Live_Scenes-A0522D?style=for-the-badge)
![Threads](https://img.shields.io/badge/Loops-4_%2B_8_Task.Run_Engines-FF4500?style=for-the-badge)
![Dependencies](https://img.shields.io/badge/NuGet_Packages-0-2ECC71?style=for-the-badge)

**Zero JavaScript animations. Zero external packages. Two live Blazor Server scenes driven purely by C# background loops pushing real-time CSS diffs over SignalR — a self-building Hanukkah Menorah (Hanukkiyah) with flickering flames and fireworks, plus a hidden 8-loop motion sandbox.**

</div>

---

## 🎨 Visual Theme & Palette

![Canvas Light](https://img.shields.io/badge/Canvas-%23F0F0F0-F0F0F0?style=flat-square)
![Candle Gold](https://img.shields.io/badge/Candles-%23FFD700-FFD700?style=flat-square)
![Flame Orange](https://img.shields.io/badge/Default_Flame-%23FF4500-FF4500?style=flat-square)
![Base Sienna](https://img.shields.io/badge/Base_%26_Connectors-%23A0522D-A0522D?style=flat-square)
![Sandbox Aqua](https://img.shields.io/badge/Width_Bar-Aqua-00FFFF?style=flat-square)
![Sandbox DodgerBlue](https://img.shields.io/badge/Height_Bar-DodgerBlue-1E90FF?style=flat-square)
![Sandbox Gold](https://img.shields.io/badge/Slider_Div-DarkGoldenRod-B8860B?style=flat-square)

```text
  [🎆]                                                                [🎆]
  top:0%⇄70%          🔥   🔥   🔥   🔥   🔥   🔥   🔥   🔥   🔥      top:0%⇄70%
                      ||   ||   ||   ||  [██]  ||   ||   ||   ||
                      ||   ||   ||   ||  [██]  ||   ||   ||   ||
                     [██] [██] [██] [██] [██] [██] [██] [██] [██]     (20px → 80px)
                     (4 side candles)   (Shamash)  (4 side candles)
                   ════════════════════════════════════════════════   1st: 500 px
                      ══════════════════════════════════════════      2nd: 400 px
                         ════════════════════════════════════         3rd: 300 px
                            ══════════════════════════════            4th: 200 px
              ══════════════════════════════════════════════════════  5th: 700 px

                            [   subscribe.png (50 → 650 px)   ]
```

*(Centered flexbox layout in `Hanocia.css`: `8` side candles at `30 px` wide, `1` central `main-candle` Shamash at `40 × 100 px`, `5` stepped `20 px`-tall `.surface` layers, flanking `zikokin.png` fireworks, and the expanding `subscribe.png` banner.)*

---

## ⚙️ SignalR Server-Driven Animation Flow

```mermaid
flowchart LR
    Init["OnInitialized()"] --> T1["WidthGrow (70 ms)<br/>Builds 5-tier base & banner"]
    Init --> T2["HeightBGrow (500 ms)<br/>Pulses 8 side candles"]
    Init --> T3["SetColor (500 ms)<br/>Randomizes flames & bases"]
    Init --> T4["SetzikokinDisplay (1000 ms)<br/>Toggles fireworks 0% ⇄ 70%"]
    T1 & T2 & T3 & T4 --> Render["await InvokeAsync(StateHasChanged)"]
    Render --> SignalR["Blazor SignalR DOM Diff"]
    SignalR --> Browser["Live CSS Style Update"]
```

---

## 🎆 Two Live Scenes

### 1️⃣ `/` — Animated Hanukkiyah (`Pages/Hanocia.razor`)

| Loop Method | Tick | Target Element | Exact Behavior & Bounds |
| :--- | :---: | :--- | :--- |
| `WidthGrow()` | `70 ms` | `.surface` (`width1`–`width5`) & `subscribe.png` | Expands `subscribe.png` from **`50 → 650 px`** (`+10 px`/tick) and constructs the 5 base bars sequentially (`+20 px`/tick): **`500 → 400 → 300 → 200 → 700 px`**. Full build completes in **`105` ticks (~`7.35 s`)**, then locks `width5 = 700 px`. |
| `HeightBGrow()` | `500 ms` | All `8` side `.candle` divs | Grows candle height **`20 → 80 px`** (`+5 px`/tick); pauses `1000 ms` at `80 px` and resets to `40 px` while building. Once `width5 >= 700`, snaps `heightB` back to **`80 px`**. |
| `SetColor()` | `500 ms` | `.flame` & `.connector` | Randomly picks `fireColor` from `{ "orange", "red", "purple" }` and `connectorColor` from `{ "black", "brown", "purple" }`. |
| `SetzikokinDisplay()` | `1000 ms` | Left & right `.zikokin` images | Flips `zikokintop` between **`0%`** and **`70%`**, making both side fireworks jump vertically in sync. |

### 2️⃣ `/v` — Hidden Motion Sandbox (`Pages/Index.razor`)

An unlinked experimental route running **8 concurrent `Task.Run` loops** (plus `HeightxGrow()`) to test real-time inline CSS binding:

| Loop Method | Tick | Element / State | Behavior |
| :--- | :---: | :--- | :--- |
| `WidthGrow()` | `500 ms` | `.purple` (styled `aqua`!) | Grows width **`10% → 100%`** (`+10%`/tick), resets to `10%`. |
| `MoveLeft()` | `100 ms` | Default `darkgoldenrod` `<div>` | Slides horizontally `left: 0% → 100%` (`+4%`/tick), wraps to `0%`. |
| `SetRndColor()` | `500 ms` | Dynamic background `<div>` | Calls `GetRndColor()` to generate a random 6-digit `#RRGGBB` hex color. |
| `SetFireColor()` | `500 ms` | `.fire span` | Randomly picks from `{ "blue", "red", "green" }`. |
| `SetFireDisplay()` | `0–750 ms` | `.fire span` | Random delay (`rnd.Next(0, 4) * 250 ms`), toggles `display` between `"none"` and `"block"`. |
| `HeightBGrow()` / `HeightxGrow()` | `50 ms` | `.skyBlue` (`dodgerblue`) | Moves vertically (`fromTop` `500 px` ⇄ `10 px`) while scaling height **`10 px` ⇄ `500 px`** (`±1 px`/tick). |
| `HeightGrow()` | `250 ms` | `height` field | Cycles `10 → 500` (`+50`/tick) — state-only test loop (not bound in markup). |
| `ChangeColor()` | `500 ms` | `cssColor` field | Toggles `"blue"` ⇄ `"green"` — state-only test loop (not bound in markup). |

---

## 🚀 Run Locally

Requires only the **.NET 7.0 SDK** — no database or external NuGet packages needed.

```bash
git clone [https://github.com/Emanuelbinyamin/Animation3-Hanocha.git](https://github.com/Emanuelbinyamin/Animation3-Hanocha.git)
cd Animation3-Hanocha
dotnet run --project "Animation[3]Hanocha.csproj"
```

Open the printed local URL in your browser:
* **Hanukkiyah scene:** `/`
* **Motion sandbox:** `/v`

---

## 📂 Project Structure

```text
Animation3-Hanocha/
├── Program.cs                              # Blazor Server host & middleware pipeline
├── App.razor                               # Router + NotFound fallback
├── MainLayout.razor                        # Minimal <main> @Body wrapper
├── _Imports.razor                          # Shared Razor imports
├── Animation[3]Hanocha.csproj              # Target: net7.0 (RootNamespace: Animation_3_Hanocha)
├── Animation[3]Hanocha.sln                 # Visual Studio solution
├── appsettings.json / .Development.json    # ASP.NET Core configuration
├── .config/dotnet-tools.json               # Local .NET tool manifest
├── Properties/
│   ├── launchSettings.json                 # Local launch profiles
│   └── PublishProfiles/FolderProfile.pubxml# Visual Studio folder publish profile
├── Pages/
│   ├── _Host.cshtml                        # Document shell & blazor.server.js
│   ├── Hanocia.razor                       # Main animated Hanukkiyah (route: /)
│   └── Index.razor                         # Hidden 8-loop motion sandbox (route: /v)
└── wwwroot/
    ├── css/
    │   ├── Hanocia.css                     # Menorah, candle, flame & surface styles
    │   ├── StyleSheet.css                  # Sandbox bar & .fire span styles
    │   └── site.css                        # Default Blazor error UI
    └── images/
        ├── zikokin.png                     # Left & right firework sprites
        └── subscribe.png                   # Expanding bottom banner image
```

---

<details>
<summary><b>🛠️ Technical Notes & Known Quirks</b></summary>

> [!WARNING]
> **Recursive Task Loops in `/v` (`Pages/Index.razor`):** When `heightB` hits `500` in `HeightBGrow()`, it calls `HeightxGrow()` **without returning**, then keeps calling `HeightBGrow()` — and `HeightxGrow()` does the same when `heightB <= 10`. Leave `/v` open briefly only, or refactor it to a single loop before deploying.

> [!TIP]
> **Modernizing the Loops:** Both pages use `Task.Run` + blocking `Thread.Sleep` + recursive `async void` calls (and keep running even after a user navigates away or closes the tab). A modern Blazor rewrite would replace them with `PeriodicTimer` + `CancellationToken` inside `IDisposable`.

> [!NOTE]
> * **CSS case sensitivity (Linux / macOS):** `Pages/Index.razor` links `css/stylesheet.css` (lowercase), while the file on disk is `wwwroot/css/StyleSheet.css`. Works on Windows; rename or match casing on Linux/macOS.
> * **Completed-state candle pulse:** Inside `HeightBGrow()` (`Hanocia.razor`), `int i = 5;` is declared at the top of the method, so even after `width5 >= 700` sets `i = 0; heightB = 80;`, the next recursive call briefly adds `5` (`85 px`) for `500 ms` before snapping back to `80 px`.
> * **Firework visibility comment vs. code:** Both `zikokinDisplay1` and `zikokinDisplay2` stay `"block"` (both side fireworks jump together between `top: 0%` and `top: 70%`), even though the Hebrew comment mentions alternating visibility.
> * **Sandbox quirks (`Pages/Index.razor`):** Class `.purple` is styled `aqua`; `ChangeColor()` recurses before `await InvokeAsync(StateHasChanged);`; `height`, `count`, and `cssColor` are never bound to HTML elements; and `new Random()` is created per tick inside the color/blink methods.
> * **Project vs. namespace:** Brackets aren't valid C# identifiers, so `Animation[3]Hanocha.csproj` sets `<RootNamespace>Animation_3_Hanocha</RootNamespace>`.

</details>

---

<div align="center">

<sub>Solution: `Animation[3]Hanocha.sln` · RootNamespace: `Animation_3_Hanocha` · Target: `net7.0`</sub>

</div>
