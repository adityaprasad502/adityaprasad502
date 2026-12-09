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
  <a href="https://a.devh.in" rel="nofollow"><img src="https://img.shields.io/badge/Code%20Time-2%2C111%20hrs-f2c35c?logo=wakatime&logoColor=white" alt="Code Time"></a>
  <a href="https://a.devh.in" rel="nofollow"><img src="https://img.shields.io/badge/Spotify-5%2C368%20hrs-1db954?logo=spotify&logoColor=white" alt="Spotify"></a>
</p>

```
# tip: scroll → for full view
• ▶ fastfetch -c adityaprasad502

                  -`                     pu94x@xoarch
                 .o+`                    ────────────
                `ooo/                    OS              Arch Linux x86_64
               `+oooo:                   Host            xoarch (216h 48m / 30D)
              `+oooooo:                  Terminal        kitty (fish)
              -+oooooo+:                 Editors         Antigravity (137h 37m · 63.5%)
            `/:-:++oooo+:                                Claude Code (56h 09m · 25.9%)
           `/++++/+++++++:                               OpenCode (14h 39m · 6.8%)
          `/++++++++++++++:              WM              Hyprland (Wayland) [riced]
         `/+++ooooooooooooo/`            Uptime          Since 2020 (tracked since 21st 2022)
        ./ooosssso++osssssso+`           ────────────────────────────────────────────────────────────────
       .oossssso-````/ossssss+`          30D Runtime
      -osssssso.      :ssssssso.           AgentOps*           72h 58m  [########################]  33.7%
     :osssssss/        osssso+++.          QML                 27h 23m  [#########---------------]  12.6%
    /ossssssss/        +ssssooo/-          JavaScript          20h 10m  [#######-----------------]   9.3%
  `/ossssso+/:-        -:/+osssso+-        Markdown            16h 13m  [#####-------------------]   7.5%
 `+sso+:-`                 `.-/+oso:       Python              10h 00m  [###---------------------]   4.6%
`++:.                           `-/+/    ────────────────────────────────────────────────────────────────
.`                                 `/    AI Orchestration · 30D
                                           Gemini          48.4k lines  [########################]  59.5%
                                           Sonnet          13.3k lines  [#######-----------------]  16.4%
                                           Opus            11.0k lines  [#####-------------------]  13.5%
                                           Tencent Hy       4.0k lines  [##----------------------]   4.9%
                                           DeepSeek         2.7k lines  [#-----------------------]   3.3%
                                           Total           81.3k lines  ·  total generated
                                           Tokens              196.05M  ·  175.48M input / 20.56M output
                                         ────────────────────────────────────────────────────────────────
                                         All-Time
                                           Commits              6,205+  ·  32 (30D) · 62.5% night commits
                                           Repos              32 repos  ·  6 pub   · 26 priv   · 101.6 MiB
                                           LeetCode          91 solved  ·  76 Easy · 13 Medium ·   2 Hard
                                           Stack Overflow      471 rep  ·  1 Gold  · 5 Silver  · 8 Bronze
                                           Spotify           5,368 hrs  ·  92,322 streams
                                         ────────────────────────────────────────────────────────────────
                                           *scripting, device tuning, ricing & agent tasks
```

---

> *"From an artistic standpoint, the best software comes from the realm of intuition."*  — Bob Carr

---

<p align="center">
  <code>sync: 2026-12-09 11:26 IST</code> &nbsp;·&nbsp; <code>next: ~11:26 IST</code><br>
  <sub>Metrics reflect a fraction of total activity across tracked environments.<br>
  Copyright © 2020 - 2026 | Aditya Prasad S</sub><br><br>
  <a href="https://a.devh.in" rel="nofollow"><img alt="Hits" src="https://da.gd/track0" width="94"></a>
</p>

<!--END_SECTION:waka-->
