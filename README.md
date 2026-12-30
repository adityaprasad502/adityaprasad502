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
  <a href="https://a.devh.in" rel="nofollow"><img src="https://img.shields.io/badge/Code%20Time-2%2C210%20hrs-f2c35c?logo=wakatime&logoColor=white" alt="Code Time"></a>
  <a href="https://a.devh.in" rel="nofollow"><img src="https://img.shields.io/badge/Spotify-5%2C438%20hrs-1db954?logo=spotify&logoColor=white" alt="Spotify"></a>
</p>

```
# tip: scroll → for full view
• ▶ fastfetch -c adityaprasad502

                  -`                     pu94x@xoarch
                 .o+`                    ────────────
                `ooo/                    OS              Arch Linux x86_64
               `+oooo:                   Host            xoarch (140h 24m / 30D)
              `+oooooo:                  Terminal        kitty (fish)
              -+oooooo+:                 Editors         Claude Code (70h 10m · 50.0%)
            `/:-:++oooo+:                                Antigravity (56h 08m · 40.0%)
           `/++++/+++++++:                               OpenCode (10h 57m · 7.8%)
          `/++++++++++++++:              WM              Hyprland (Wayland) [riced]
         `/+++ooooooooooooo/`            Uptime          Since 2020 (tracked since Jan 2022)
        ./ooosssso++osssssso+`           ────────────────────────────────────────────────────────────────
       .oossssso-````/ossssss+`          30D Runtime
      -osssssso.      :ssssssso.           AgentOps*           70h 00m  [########################]  49.9%
     :osssssss/        osssso+++.          Java                25h 34m  [#########---------------]  18.2%
    /ossssssss/        +ssssooo/-          Markdown            14h 38m  [#####-------------------]  10.4%
  `/ossssso+/:-        -:/+osssso+-        JavaScript          11h 16m  [####--------------------]   8.0%
 `+sso+:-`                 `.-/+oso:       QML                  5h 49m  [##----------------------]   4.2%
`++:.                           `-/+/    ────────────────────────────────────────────────────────────────
.`                                 `/    AI Orchestration · 30D
                                           Sonnet          29.1k lines  [########################]  51.2%
                                           Opus            26.2k lines  [######################--]  46.1%
                                           Claude           1.5k lines  [#-----------------------]   2.7%
                                           Total           56.9k lines  ·  total generated
                                           Tokens               63.78M  ·  51.94M input / 11.84M output
                                         ────────────────────────────────────────────────────────────────
                                         All-Time
                                           Commits              6,655+  ·  306 (30D) · 27.1% night commits
                                           Repos              34 repos  ·  8 pub   · 26 priv   · 108.7 MiB
                                           LeetCode          91 solved  ·  76 Easy · 13 Medium ·   2 Hard
                                           Stack Overflow      471 rep  ·  1 Gold  · 5 Silver  · 8 Bronze
                                           Spotify           5,438 hrs  ·  93,440 streams
                                         ────────────────────────────────────────────────────────────────
                                           *scripting, device tuning, ricing & agent tasks
```

---

> *"JavaScript is the only language that I'm aware of that people feel they don't need to learn before they start using it."*  — Douglas Crockford

---

<p align="center">
  <code>sync: 2026-12-30 07:26 IST</code> &nbsp;·&nbsp; <code>next: ~07:26 IST</code><br>
  <sub>Metrics reflect a fraction of total activity across tracked environments.<br>
  Copyright © 2020 - 2026 | Aditya Prasad S</sub><br><br>
  <a href="https://a.devh.in" rel="nofollow"><img alt="Hits" src="https://da.gd/track0" width="94"></a>
</p>

<!--END_SECTION:waka-->
