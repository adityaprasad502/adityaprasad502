<div align="center">
  <a href="https://a.devh.in" rel="nofollow">
    <img src="https://media4.giphy.com/media/rar203X81bEN2bVdYJ/giphy.gif" height="194" width="194" alt="">
  </a>

  <br>

  <h1>
    <a href="https://a.devh.in" rel="nofollow"><img src="https://media.giphy.com/media/Sh1iCtJZEdx4PFYy4q/giphy-downsized.gif" height="39" width="38" alt="" align="middle"></a>
    Howdy, &lt;Peepers /&gt;
    <a href="https://a.devh.in" rel="nofollow"><img src="https://media.giphy.com/media/cYU6YcPE5YlJxh6otp/giphy.gif" height="40" width="40" alt="" align="middle"></a>
  </h1>
</div>

```kt 
// try this on a Kotlin IDE, IntelliJ IDEA? 
// (avoid online compiler && notebooks) 
fun main() {
    val l = listOf(
        65, 68, 73, 84, 89, 65, 32, 
        80, 82, 65, 83, 65, 68, 83
    )
    val pu94x = sequence {
        while (true) {
            yieldAll(l.indices)
            yieldAll(l.lastIndex - 1 downTo 1)
        }
    }
    pu94x.forEach { i ->
        println("xo | ".repeat(i) + l[i].toChar())
        Thread.sleep(94)
    }
}
``` 


<!--START_SECTION:waka-->

<p align="center">
  <a href="https://a.devh.in" rel="nofollow"><img src="https://img.shields.io/badge/OS-Arch%20Linux-1793d1?logo=archlinux&logoColor=white" alt="Arch Linux"></a>
  <a href="https://a.devh.in" rel="nofollow"><img src="https://img.shields.io/badge/Code%20Time-2%2C090%20hrs-f2c35c?logo=wakatime&logoColor=white" alt="Code Time"></a>
  <a href="https://a.devh.in" rel="nofollow"><img src="https://img.shields.io/badge/Spotify-5%2C347%20hrs-1db954?logo=spotify&logoColor=white" alt="Spotify"></a>
</p>

```
# tip: scroll → for full view
• ▶ fastfetch -c adityaprasad502

                  -`                     pu94x@xoarch
                 .o+`                    ────────────
                `ooo/                    OS              Arch Linux x86_64
               `+oooo:                   Host            xoarch (226h 16m / 30D)
              `+oooooo:                  Terminal        kitty (fish)
              -+oooooo+:                 Editors         Antigravity (150h 45m · 66.6%)
            `/:-:++oooo+:                                Claude Code (53h 27m · 23.6%)
           `/++++/+++++++:                               OpenCode (13h 28m · 5.9%)
          `/++++++++++++++:              WM              Hyprland (Wayland) [riced]
         `/+++ooooooooooooo/`            Uptime          Since 2020 (tracked since 21st 2022)
        ./ooosssso++osssssso+`           ────────────────────────────────────────────────────────────────
       .oossssso-````/ossssss+`          30D Runtime
      -osssssso.      :ssssssso.           AgentOps*           58h 11m  [########################]  25.7%
     :osssssss/        osssso+++.          QML                 44h 05m  [##################------]  19.5%
    /ossssssss/        +ssssooo/-          JavaScript          20h 49m  [#########---------------]   9.2%
  `/ossssso+/:-        -:/+osssso+-        Markdown            17h 58m  [#######-----------------]   7.9%
 `+sso+:-`                 `.-/+oso:       Python              15h 47m  [#######-----------------]   7.0%
`++:.                           `-/+/    ────────────────────────────────────────────────────────────────
.`                                 `/    AI Orchestration · 30D
                                           Gemini          55.9k lines  [########################]  61.7%
                                           Sonnet          12.5k lines  [#####-------------------]  13.8%
                                           Opus            11.0k lines  [#####-------------------]  12.1%
                                           DeepSeek         5.2k lines  [##----------------------]   5.8%
                                           Tencent Hy       4.0k lines  [##----------------------]   4.4%
                                           Total           90.6k lines  ·  total generated
                                           Tokens              226.27M  ·  202.54M input / 23.73M output
                                         ────────────────────────────────────────────────────────────────
                                         All-Time
                                           Commits              6,194+  ·  21 (30D) · 76.2% night commits
                                           Repos              32 repos  ·  6 pub   · 26 priv   · 100.9 MiB
                                           LeetCode          91 solved  ·  76 Easy · 13 Medium ·   2 Hard
                                           Stack Overflow      471 rep  ·  1 Gold  · 5 Silver  · 8 Bronze
                                           Spotify           5,347 hrs  ·  91,955 streams
                                         ────────────────────────────────────────────────────────────────
                                           *scripting, device tuning, ricing & agent tasks
```

---

> *"In theory, there is no difference between theory and practice. But, in practice, there is."*  — Jan L. A. van de Snepscheut

---

<p align="center">
  <code>sync: 2026-12-04 02:31 IST</code> &nbsp;·&nbsp; <code>next: ~02:31 IST</code><br>
  <sub>Metrics reflect a fraction of total activity across tracked environments.<br>
  Copyright © 2020 - 2026 | Aditya Prasad S</sub><br><br>
  <a href="https://a.devh.in" rel="nofollow"><img alt="Hits" src="https://da.gd/track0" width="94"></a>
</p>

<!--END_SECTION:waka-->
