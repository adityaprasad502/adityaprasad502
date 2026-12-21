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
  <a href="https://a.devh.in" rel="nofollow"><img src="https://img.shields.io/badge/Code%20Time-2%2C134%20hrs-f2c35c?logo=wakatime&logoColor=white" alt="Code Time"></a>
  <a href="https://a.devh.in" rel="nofollow"><img src="https://img.shields.io/badge/Spotify-5%2C393%20hrs-1db954?logo=spotify&logoColor=white" alt="Spotify"></a>
</p>

```
# tip: scroll → for full view
• ▶ fastfetch -c adityaprasad502

                  -`                     pu94x@xoarch
                 .o+`                    ────────────
                `ooo/                    OS              Arch Linux x86_64
               `+oooo:                   Host            xoarch (165h 32m / 30D)
              `+oooooo:                  Terminal        kitty (fish)
              -+oooooo+:                 Editors         Antigravity (87h 34m · 52.9%)
            `/:-:++oooo+:                                Claude Code (55h 31m · 33.5%)
           `/++++/+++++++:                               OpenCode (16h 27m · 9.9%)
          `/++++++++++++++:              WM              Hyprland (Wayland) [riced]
         `/+++ooooooooooooo/`            Uptime          Since 2020 (tracked since 21st 2022)
        ./ooosssso++osssssso+`           ────────────────────────────────────────────────────────────────
       .oossssso-````/ossssss+`          30D Runtime
      -osssssso.      :ssssssso.           AgentOps*           77h 20m  [########################]  46.7%
     :osssssss/        osssso+++.          QML                 23h 01m  [#######-----------------]  13.9%
    /ossssssss/        +ssssooo/-          JavaScript          19h 32m  [######------------------]  11.8%
  `/ossssso+/:-        -:/+osssso+-        Kotlin               5h 42m  [##----------------------]   3.5%
 `+sso+:-`                 `.-/+oso:       Python               5h 30m  [##----------------------]   3.3%
`++:.                           `-/+/    ────────────────────────────────────────────────────────────────
.`                                 `/    AI Orchestration · 30D
                                           Claude          61.8k lines  [########################]  50.6%
                                           Sonnet          33.0k lines  [#############-----------]  27.0%
                                           Gemini          10.6k lines  [####--------------------]   8.7%
                                           Opus            10.6k lines  [####--------------------]   8.7%
                                           Tencent Hy       3.4k lines  [#-----------------------]   2.8%
                                           Total          122.1k lines  ·  total generated
                                           Tokens               51.47M  ·  43.78M input / 7.69M output
                                         ────────────────────────────────────────────────────────────────
                                         All-Time
                                           Commits              6,242+  ·  69 (30D) · 55.1% night commits
                                           Repos              32 repos  ·  6 pub   · 26 priv   · 102.2 MiB
                                           LeetCode          91 solved  ·  76 Easy · 13 Medium ·   2 Hard
                                           Stack Overflow      471 rep  ·  1 Gold  · 5 Silver  · 8 Bronze
                                           Spotify           5,393 hrs  ·  92,719 streams
                                         ────────────────────────────────────────────────────────────────
                                           *scripting, device tuning, ricing & agent tasks
```

---

> *"Testing can be a very effective way to show the presence of bugs, but it is hopelessly inadequate for showing their absence."*  — Edsger W. Dijkstra

---

<p align="center">
  <code>sync: 2026-12-21 06:00 IST</code> &nbsp;·&nbsp; <code>next: ~06:00 IST</code><br>
  <sub>Metrics reflect a fraction of total activity across tracked environments.<br>
  Copyright © 2020 - 2026 | Aditya Prasad S</sub><br><br>
  <a href="https://a.devh.in" rel="nofollow"><img alt="Hits" src="https://da.gd/track0" width="94"></a>
</p>

<!--END_SECTION:waka-->
