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
               `+oooo:                   Host            xoarch (209h 04m / 30D)
              `+oooooo:                  Terminal        kitty (fish)
              -+oooooo+:                 Editors         Antigravity (131h 12m · 62.8%)
            `/:-:++oooo+:                                Claude Code (56h 09m · 26.9%)
           `/++++/+++++++:                               OpenCode (13h 48m · 6.6%)
          `/++++++++++++++:              WM              Hyprland (Wayland) [riced]
         `/+++ooooooooooooo/`            Uptime          Since 2020 (tracked since 21st 2022)
        ./ooosssso++osssssso+`           ────────────────────────────────────────────────────────────────
       .oossssso-````/ossssss+`          30D Runtime
      -osssssso.      :ssssssso.           AgentOps*           74h 40m  [########################]  35.7%
     :osssssss/        osssso+++.          QML                 23h 17m  [#######-----------------]  11.1%
    /ossssssss/        +ssssooo/-          JavaScript          19h 38m  [######------------------]   9.4%
  `/ossssso+/:-        -:/+osssso+-        Markdown            14h 37m  [#####-------------------]   7.0%
 `+sso+:-`                 `.-/+oso:       Python               9h 10m  [###---------------------]   4.4%
`++:.                           `-/+/    ────────────────────────────────────────────────────────────────
.`                                 `/    AI Orchestration · 30D
                                           Gemini          41.9k lines  [########################]  56.0%
                                           Sonnet          13.3k lines  [########----------------]  17.8%
                                           Opus            11.0k lines  [######------------------]  14.6%
                                           Tencent Hy       4.0k lines  [##----------------------]   5.3%
                                           DeepSeek         2.7k lines  [##----------------------]   3.6%
                                           Total           74.9k lines  ·  total generated
                                           Tokens              181.68M  ·  162.36M input / 19.32M output
                                         ────────────────────────────────────────────────────────────────
                                         All-Time
                                           Commits              6,207+  ·  34 (30D) · 64.7% night commits
                                           Repos              32 repos  ·  6 pub   · 26 priv   · 101.6 MiB
                                           LeetCode          91 solved  ·  76 Easy · 13 Medium ·   2 Hard
                                           Stack Overflow      471 rep  ·  1 Gold  · 5 Silver  · 8 Bronze
                                           Spotify           5,368 hrs  ·  92,325 streams
                                         ────────────────────────────────────────────────────────────────
                                           *scripting, device tuning, ricing & agent tasks
```

---

> *"Programming is at least as difficult as developing a mathematical theory."*  — Daniel T. Barry

---

<p align="center">
  <code>sync: 2026-12-10 15:17 IST</code> &nbsp;·&nbsp; <code>next: ~15:17 IST</code><br>
  <sub>Metrics reflect a fraction of total activity across tracked environments.<br>
  Copyright © 2020 - 2026 | Aditya Prasad S</sub><br><br>
  <a href="https://a.devh.in" rel="nofollow"><img alt="Hits" src="https://da.gd/track0" width="94"></a>
</p>

<!--END_SECTION:waka-->
