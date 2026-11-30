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
  <a href="https://a.devh.in" rel="nofollow"><img src="https://img.shields.io/badge/Code%20Time-2%2C080%20hrs-f2c35c?logo=wakatime&logoColor=white" alt="Code Time"></a>
  <a href="https://a.devh.in" rel="nofollow"><img src="https://img.shields.io/badge/Spotify-5%2C336%20hrs-1db954?logo=spotify&logoColor=white" alt="Spotify"></a>
</p>

```
# tip: scroll → for full view
• ▶ fastfetch -c adityaprasad502

                  -`                     pu94x@xoarch
                 .o+`                    ────────────
                `ooo/                    OS              Arch Linux x86_64
               `+oooo:                   Host            xoarch (219h 14m / 30D)
              `+oooooo:                  Terminal        kitty (fish)
              -+oooooo+:                 Editors         Antigravity (159h 51m · 72.9%)
            `/:-:++oooo+:                                Claude Code (39h 28m · 18.0%)
           `/++++/+++++++:                               OpenCode (11h 48m · 5.4%)
          `/++++++++++++++:              WM              Hyprland (Wayland) [riced]
         `/+++ooooooooooooo/`            Uptime          Since 2020 (tracked since 21st 2022)
        ./ooosssso++osssssso+`           ────────────────────────────────────────────────────────────────
       .oossssso-````/ossssss+`          30D Runtime
      -osssssso.      :ssssssso.           AgentOps*           52h 54m  [########################]  24.1%
     :osssssss/        osssso+++.          QML                 52h 43m  [########################]  24.1%
    /ossssssss/        +ssssooo/-          Markdown            17h 37m  [########----------------]   8.0%
  `/ossssso+/:-        -:/+osssso+-        Python              16h 19m  [#######-----------------]   7.4%
 `+sso+:-`                 `.-/+oso:       JavaScript          11h 30m  [#####-------------------]   5.2%
`++:.                           `-/+/    ────────────────────────────────────────────────────────────────
.`                                 `/    AI Orchestration · 30D
                                           Gemini          58.4k lines  [########################]  69.4%
                                           Sonnet           9.0k lines  [####--------------------]  10.6%
                                           Opus             6.9k lines  [###---------------------]   8.1%
                                           DeepSeek         5.6k lines  [##----------------------]   6.6%
                                           Tencent Hy       4.0k lines  [##----------------------]   4.7%
                                           Total           84.2k lines  ·  total generated
                                           Tokens              232.88M  ·  209.23M input / 23.66M output
                                         ────────────────────────────────────────────────────────────────
                                         All-Time
                                           Commits              6,168+  ·  210 (30D) · 47.1% night commits
                                           Repos              31 repos  ·  6 pub   · 25 priv   · 100.5 MiB
                                           LeetCode          91 solved  ·  77 Easy · 12 Medium ·   2 Hard
                                           Stack Overflow      471 rep  ·  1 Gold  · 5 Silver  · 8 Bronze
                                           Spotify           5,336 hrs  ·  91,767 streams
                                         ────────────────────────────────────────────────────────────────
                                           *scripting, device tuning, ricing & agent tasks
```

---

> *"Our goals are very simple. We're going to create the software that puts a computer on every desk and in every home."*  — Bill Gates

---

<p align="center">
  <code>sync: 2026-11-30 08:15 IST</code> &nbsp;·&nbsp; <code>next: ~08:15 IST</code><br>
  <sub>Metrics reflect a fraction of total activity across tracked environments.<br>
  Copyright © 2020 - 2026 | Aditya Prasad S</sub><br><br>
  <a href="https://a.devh.in" rel="nofollow"><img alt="Hits" src="https://da.gd/track0" width="94"></a>
</p>

<!--END_SECTION:waka-->
