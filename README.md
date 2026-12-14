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
  <a href="https://a.devh.in" rel="nofollow"><img src="https://img.shields.io/badge/Code%20Time-2%2C116%20hrs-f2c35c?logo=wakatime&logoColor=white" alt="Code Time"></a>
  <a href="https://a.devh.in" rel="nofollow"><img src="https://img.shields.io/badge/Spotify-5%2C375%20hrs-1db954?logo=spotify&logoColor=white" alt="Spotify"></a>
</p>

```
# tip: scroll → for full view
• ▶ fastfetch -c adityaprasad502

                  -`                     pu94x@xoarch
                 .o+`                    ────────────
                `ooo/                    OS              Arch Linux x86_64
               `+oooo:                   Host            xoarch (183h 37m / 30D)
              `+oooooo:                  Terminal        kitty (fish)
              -+oooooo+:                 Editors         Antigravity (105h 25m · 57.4%)
            `/:-:++oooo+:                                Claude Code (57h 19m · 31.2%)
           `/++++/+++++++:                               OpenCode (13h 11m · 7.2%)
          `/++++++++++++++:              WM              Hyprland (Wayland) [riced]
         `/+++ooooooooooooo/`            Uptime          Since 2020 (tracked since 21st 2022)
        ./ooosssso++osssssso+`           ────────────────────────────────────────────────────────────────
       .oossssso-````/ossssss+`          30D Runtime
      -osssssso.      :ssssssso.           AgentOps*           73h 15m  [########################]  39.9%
     :osssssss/        osssso+++.          QML                 23h 03m  [########----------------]  12.6%
    /ossssssss/        +ssssooo/-          JavaScript          19h 32m  [######------------------]  10.6%
  `/ossssso+/:-        -:/+osssso+-        Markdown            11h 40m  [####--------------------]   6.4%
 `+sso+:-`                 `.-/+oso:       Python               9h 10m  [###---------------------]   5.0%
`++:.                           `-/+/    ────────────────────────────────────────────────────────────────
.`                                 `/    AI Orchestration · 30D
                                           Claude          61.8k lines  [########################]  48.3%
                                           Sonnet          33.7k lines  [#############-----------]  26.3%
                                           Gemini          15.6k lines  [######------------------]  12.2%
                                           Opus            10.6k lines  [####--------------------]   8.3%
                                           Tencent Hy       3.6k lines  [#-----------------------]   2.8%
                                           Total          127.9k lines  ·  total generated
                                           Tokens               70.61M  ·  61.73M input / 8.87M output
                                         ────────────────────────────────────────────────────────────────
                                         All-Time
                                           Commits              6,214+  ·  41 (30D) · 70.7% night commits
                                           Repos              32 repos  ·  6 pub   · 26 priv   · 101.8 MiB
                                           LeetCode          91 solved  ·  76 Easy · 13 Medium ·   2 Hard
                                           Stack Overflow      471 rep  ·  1 Gold  · 5 Silver  · 8 Bronze
                                           Spotify           5,375 hrs  ·  92,427 streams
                                         ────────────────────────────────────────────────────────────────
                                           *scripting, device tuning, ricing & agent tasks
```

---

> *"Sometimes it pays to stay in bed on Monday, rather than spending the rest of the week debugging Monday’s code."*  — Dan Salomon

---

<p align="center">
  <code>sync: 2026-12-14 15:03 IST</code> &nbsp;·&nbsp; <code>next: ~15:03 IST</code><br>
  <sub>Metrics reflect a fraction of total activity across tracked environments.<br>
  Copyright © 2020 - 2026 | Aditya Prasad S</sub><br><br>
  <a href="https://a.devh.in" rel="nofollow"><img alt="Hits" src="https://da.gd/track0" width="94"></a>
</p>

<!--END_SECTION:waka-->
