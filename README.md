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
  <a href="https://a.devh.in" rel="nofollow"><img src="https://img.shields.io/badge/Code%20Time-2%2C102%20hrs-f2c35c?logo=wakatime&logoColor=white" alt="Code Time"></a>
  <a href="https://a.devh.in" rel="nofollow"><img src="https://img.shields.io/badge/Spotify-5%2C357%20hrs-1db954?logo=spotify&logoColor=white" alt="Spotify"></a>
</p>

```
# tip: scroll → for full view
• ▶ fastfetch -c adityaprasad502

                  -`                     pu94x@xoarch
                 .o+`                    ────────────
                `ooo/                    OS              Arch Linux x86_64
               `+oooo:                   Host            xoarch (229h 05m / 30D)
              `+oooooo:                  Terminal        kitty (fish)
              -+oooooo+:                 Editors         Antigravity (145h 54m · 63.7%)
            `/:-:++oooo+:                                Claude Code (56h 09m · 24.5%)
           `/++++/+++++++:                               OpenCode (16h 26m · 7.2%)
          `/++++++++++++++:              WM              Hyprland (Wayland) [riced]
         `/+++ooooooooooooo/`            Uptime          Since 2020 (tracked since 21st 2022)
        ./ooosssso++osssssso+`           ────────────────────────────────────────────────────────────────
       .oossssso-````/ossssss+`          30D Runtime
      -osssssso.      :ssssssso.           AgentOps*           68h 07m  [########################]  29.7%
     :osssssss/        osssso+++.          QML                 37h 03m  [#############-----------]  16.2%
    /ossssssss/        +ssssooo/-          JavaScript          20h 50m  [#######-----------------]   9.1%
  `/ossssso+/:-        -:/+osssso+-        Markdown            17h 58m  [######------------------]   7.8%
 `+sso+:-`                 `.-/+oso:       Python              13h 59m  [#####-------------------]   6.1%
`++:.                           `-/+/    ────────────────────────────────────────────────────────────────
.`                                 `/    AI Orchestration · 30D
                                           Gemini          51.6k lines  [########################]  59.2%
                                           Sonnet          13.4k lines  [######------------------]  15.4%
                                           Opus            11.0k lines  [#####-------------------]  12.6%
                                           DeepSeek         5.2k lines  [##----------------------]   6.0%
                                           Tencent Hy       4.0k lines  [##----------------------]   4.6%
                                           Total           87.2k lines  ·  total generated
                                           Tokens              215.11M  ·  192.28M input / 22.83M output
                                         ────────────────────────────────────────────────────────────────
                                         All-Time
                                           Commits              6,196+  ·  23 (30D) · 78.3% night commits
                                           Repos              32 repos  ·  6 pub   · 26 priv   · 100.9 MiB
                                           LeetCode          91 solved  ·  76 Easy · 13 Medium ·   2 Hard
                                           Stack Overflow      471 rep  ·  1 Gold  · 5 Silver  · 8 Bronze
                                           Spotify           5,357 hrs  ·  92,134 streams
                                         ────────────────────────────────────────────────────────────────
                                           *scripting, device tuning, ricing & agent tasks
```

---

> *"No matter how slow you are writing clean code, you will always be slower if you make a mess."*  — Robert C. Martin

---

<p align="center">
  <code>sync: 2026-12-06 07:56 IST</code> &nbsp;·&nbsp; <code>next: ~07:56 IST</code><br>
  <sub>Metrics reflect a fraction of total activity across tracked environments.<br>
  Copyright © 2020 - 2026 | Aditya Prasad S</sub><br><br>
  <a href="https://a.devh.in" rel="nofollow"><img alt="Hits" src="https://da.gd/track0" width="94"></a>
</p>

<!--END_SECTION:waka-->
