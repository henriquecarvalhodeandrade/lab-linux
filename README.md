# Linux Hands-on Labs — Practical Exercises & Terminal Walkthroughs

Hands-on Linux system administration, command-line muscle-memory drills, and lab walkthroughs covering **Chapters 01 through 08** of the *Introduction to Linux (LFS101)* curriculum.

> **Looking for the theoretical study notes?** All chapter-by-chapter Markdown summaries and reference guides are maintained in my main study repository: **[henriquecarvalhodeandrade/fuzzy-octo-pancake](https://github.com/henriquecarvalhodeandrade/fuzzy-octo-pancake)**.

## Lab Environments

Every command, output inspection, and terminal screenshot in this repository was executed and verified on real Linux systems:
* **Primary Host:** Debian GNU/Linux 13 (Trixie) — GNOME / Wayland
* **Virtualization Lab:** Oracle VM VirtualBox running Debian GNU/Linux (used for isolated user, permission, and manual tests)

## Repository Structure

```text
lab-linux/
├── drills/                                          # Command-line muscle-memory drills (40 exercises)
│   ├── drill-01-arquivos-e-navegacao.md             # Directory trees, wildcards, cp/mv/rm, navigation
│   ├── drill-02-leitura-filtros-e-pipes.md          # head/tail, wc, grep filters, pipes, sort/uniq
│   ├── drill-03-permissoes-usuarios-e-links.md      # chmod symbolic/octal, sudo, chown, hard/soft links
│   └── drill-04-busca-pacotes-hardware-e-docs.md    # free/du, find, dpkg/apt, apropos, zcat
├── workbooks/                                       # Guided lab exercises & visual walkthroughs
│   ├── exercicios-praticos-linux-cap01-08.pdf       # Blank lab workbook (18 hands-on tasks + answer key)
│   ├── linux-activities-answer.pdf                  # Completed workbook with English answers & screenshots (PDF)
│   └── linux-activities-answer.docx                 # Completed workbook with English answers & screenshots (DOCX)
├── .gitignore
├── LICENSE
└── README.md
```

## Covered Lab Modules

### 1. Guided Workbooks (`workbooks/`) — 18 Hands-on Tasks
* **Distribution Identity, Kernel & FHS (Chapters 01 & 02):** Inspecting `/etc/os-release`, `uname -a`, virtual files in `/proc` (`procfs`), and comparing static configurations (`/etc`) against variable logs (`/var/log`).
* **Boot Process, Display Server & Storage (Chapters 03, 04 & 05):** Checking `systemd` default targets vs. SysVinit runlevels, verifying `$XDG_SESSION_TYPE` (Wayland vs. X11), and inspecting block devices/storage with `lsblk -f` and `df -h`.
* **Navigation, Permissions & Inodes (Chapter 07):** Analyzing `ls -la` permission masks, directory toggling with `cd -`, and testing inode behavior when deleting targets of hard links (`ln`) vs. symbolic links (`ln -s`).
* **Access Control & I/O Redirection (Chapter 07):** Setting octal permissions (`chmod 750`), testing `/etc/shadow` vs. `/etc/passwd` read restrictions, and separating or merging `stdout` and `stderr` streams (`>`, `2>`, `&>`, `2>&1`).
* **File Search & Package Management (Chapter 07):** Rebuilding the `locate` index via `sudo updatedb`, filtering files with `find` while discarding errors to `/dev/null`, and tracing file ownership with `dpkg --search`.
* **Integrated Linux Documentation (Chapter 08):** Distinguishing manual sections (`man 1`, `man 5`, `man 1ssl`), testing shell built-ins (`help cd` vs. `help ls`), and reading gzip-compressed changelogs in `/usr/share/doc` with `zcat`.

### 2. Daily Command-Line Drills (`drills/`) — 40 Practice Exercises
* **[Drill 01 — File Management & Navigation](drills/drill-01-arquivos-e-navegacao.md):** Brace expansion, batch file creation, `>` vs. `>>`, wildcards, recursive operations, and safe deletion.
* **[Drill 02 — Reading, Filtering & Pipes](drills/drill-02-leitura-filtros-e-pipes.md):** `head`/`tail`, `wc -l`, `grep` flags (`-i`, `-n`, `-v`), piping, `stderr` suppression, `sort | uniq -c`, and `less`.
* **[Drill 03 — Permissions, Users & Links](drills/drill-03-permissoes-usuarios-e-links.md):** Symbolic vs. octal `chmod`, `sudo -l`, `/etc/group`, `chown`, and hard vs. symbolic links.
* **[Drill 04 — Search, Packages, Hardware & Docs](drills/drill-04-busca-pacotes-hardware-e-docs.md):** `free -h`, `du -sh`, `which` vs. `whereis`, `find` filters (`-mtime`, `-size`), `dpkg`/`apt`, `apropos`, and `zcat`.

## Related Repository

| Repository | Focus | Content |
| :--- | :--- | :--- |
| **[rique-decoder/lab-linux](https://github.com/rique-decoder/lab-linux)** *(this repo)* | Hands-on Security & Sysadmin Labs | Practical terminal exercises, muscle-memory drills, and real Debian/VirtualBox screenshots |
| **[henriquecarvalhodeandrade/fuzzy-octo-pancake](https://github.com/henriquecarvalhodeandrade/fuzzy-octo-pancake)** | Theoretical & Reference Notes | Chapter-by-chapter Markdown summaries and Bash scaffolding scripts |

## License & Attribution

* **Lab Answers, Technical Explanations & Screenshots:** Licensed under [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/). You are free to share and adapt this material for study or reference, provided you give appropriate credit to **Henrique Carvalho de Andrade (Rique DeCoder)**, link back to this repository, and distribute any derivative work under the same license.
* **Code & Scripts:** Licensed under the [MIT License](LICENSE).

## Acknowledgments & Transparency

* **Curriculum Reference:** Exercises modeled after the *Introduction to Linux (LFS101)* syllabus (Linux Foundation / freeCodeCamp).
* **AI Assistance Disclosure:** An AI assistant (Gemini) was used as a study tutor to generate the practice exercise prompts and proofread the English grammar of the final write-ups. All hands-on commands, virtual machine setups, troubleshooting, technical observations, and terminal screenshots were executed and documented directly by the author.
