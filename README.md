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
  <a href="https://a.devh.in" rel="nofollow"><img src="https://img.shields.io/badge/Code%20Time-2%2C089%20hrs-f2c35c?logo=wakatime&logoColor=white" alt="Code Time"></a>
  <a href="https://a.devh.in" rel="nofollow"><img src="https://img.shields.io/badge/Spotify-5%2C338%20hrs-1db954?logo=spotify&logoColor=white" alt="Spotify"></a>
</p>

```
# tip: scroll → for full view
• ▶ fastfetch -c adityaprasad502

                  -`                     pu94x@xoarch
                 .o+`                    ────────────
                `ooo/                    OS              Arch Linux x86_64
               `+oooo:                   Host            xoarch (228h 24m / 30D)
              `+oooooo:                  Terminal        kitty (fish)
              -+oooooo+:                 Editors         Antigravity (153h 34m · 67.2%)
            `/:-:++oooo+:                                Claude Code (53h 27m · 23.4%)
           `/++++/+++++++:                               OpenCode (13h 02m · 5.7%)
          `/++++++++++++++:              WM              Hyprland (Wayland) [riced]
         `/+++ooooooooooooo/`            Uptime          Since 2020 (tracked since 21st 2022)
        ./ooosssso++osssssso+`           ────────────────────────────────────────────────────────────────
       .oossssso-````/ossssss+`          30D Runtime
      -osssssso.      :ssssssso.           AgentOps*           54h 28m  [########################]  23.9%
     :osssssss/        osssso+++.          QML                 48h 59m  [######################--]  21.4%
    /ossssssss/        +ssssooo/-          JavaScript          20h 44m  [#########---------------]   9.1%
  `/ossssso+/:-        -:/+osssso+-        Markdown            18h 26m  [########----------------]   8.1%
 `+sso+:-`                 `.-/+oso:       Python              15h 47m  [#######-----------------]   6.9%
`++:.                           `-/+/    ────────────────────────────────────────────────────────────────
.`                                 `/    AI Orchestration · 30D
                                           Gemini          56.9k lines  [########################]  62.1%
                                           Sonnet          12.6k lines  [#####-------------------]  13.7%
                                           Opus            11.0k lines  [#####-------------------]  12.0%
                                           DeepSeek         5.2k lines  [##----------------------]   5.7%
                                           Tencent Hy       4.0k lines  [##----------------------]   4.4%
                                           Total           91.6k lines  ·  total generated
                                           Tokens              228.54M  ·  204.46M input / 24.07M output
                                         ────────────────────────────────────────────────────────────────
                                         All-Time
                                           Commits              6,177+  ·  4 (30D) · 50.0% night commits
                                           Repos              32 repos  ·  6 pub   · 26 priv   · 100.6 MiB
                                           LeetCode          91 solved  ·  76 Easy · 13 Medium ·   2 Hard
                                           Stack Overflow      471 rep  ·  1 Gold  · 5 Silver  · 8 Bronze
                                           Spotify           5,338 hrs  ·  91,813 streams
                                         ────────────────────────────────────────────────────────────────
                                           *scripting, device tuning, ricing & agent tasks
```

---

> *"Walking on water and developing software from a specification are easy if both are frozen."*  — Edward V. Berard

---

<p align="center">
  <code>sync: 2026-12-02 22:21 IST</code> &nbsp;·&nbsp; <code>next: ~22:21 IST</code><br>
  <sub>Metrics reflect a fraction of total activity across tracked environments.<br>
  Copyright © 2020 - 2026 | Aditya Prasad S</sub><br><br>
  <a href="https://a.devh.in" rel="nofollow"><img alt="Hits" src="https://da.gd/track0" width="94"></a>
</p>

<!--END_SECTION:waka-->
