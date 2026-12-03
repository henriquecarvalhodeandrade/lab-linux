# Linux Hands-on Labs — Practical Exercises & Terminal Walkthroughs

Hands-on Linux system administration and command-line lab exercises covering **Chapters 01 through 08** of the *Introduction to Linux (LFS101)* curriculum.

> **Looking for the theoretical study notes?** All chapter-by-chapter Markdown summaries and reference guides are maintained in my main study repository: **[henriquecarvalhodeandrade/fuzzy-octo-pancake](https://github.com/henriquecarvalhodeandrade/fuzzy-octo-pancake)**.

## Lab Environments

Every command, output inspection, and terminal screenshot in this repository was executed and verified on real Linux systems:
* **Primary Host:** Debian GNU/Linux 13 (Trixie) — GNOME / Wayland
* **Virtualization Lab:** Oracle VM VirtualBox running Debian GNU/Linux (used for isolated user, permission, and manual tests)

## Repository Structure

```text
lab-linux/
├── exercicios-praticos-linux-cap01-08.pdf   # Blank lab workbook (18 hands-on tasks + answer key)
├── linux-activities-answer.docx            # Completed workbook with English answers & screenshots
├── LICENSE
└── README.md
```

## Covered Lab Modules (18 Exercises)

1. **Distribution Identity, Kernel & FHS (Chapters 01 & 02):** Inspecting `/etc/os-release`, `uname -a`, virtual files in `/proc` (`procfs`), and comparing static configurations (`/etc`) against variable logs (`/var/log`).
2. **Boot Process, Display Server & Storage (Chapters 03, 04 & 05):** Checking `systemd` default targets vs. SysVinit runlevels, verifying `$XDG_SESSION_TYPE` (Wayland vs. X11), and inspecting block devices/storage with `lsblk -f` and `df -h`.
3. **Navigation, Permissions & Inodes (Chapter 07):** Analyzing `ls -la` permission masks, directory toggling with `cd -`, and testing inode behavior when deleting targets of hard links (`ln`) vs. symbolic links (`ln -s`).
4. **Access Control & I/O Redirection (Chapter 07):** Setting octal permissions (`chmod 750`), testing `/etc/shadow` vs. `/etc/passwd` read restrictions, and separating or merging `stdout` and `stderr` streams (`>`, `2>`, `&>`, `2>&1`).
5. **File Search & Package Management (Chapter 07):** Rebuilding the `locate` index via `sudo updatedb`, filtering files with `find` while discarding errors to `/dev/null`, and tracing file ownership with `dpkg --search`.
6. **Integrated Linux Documentation (Chapter 08):** Distinguishing manual sections (`man 1`, `man 5`, `man 1ssl`), testing shell built-ins (`help cd` vs. `help ls`), and reading gzip-compressed changelogs in `/usr/share/doc` with `zcat`.

## Related Repository

| Repository | Focus | Content |
| :--- | :--- | :--- |
| **[rique-decoder/lab-linux](https://github.com/rique-decoder/lab-linux)** *(this repo)* | Hands-on Security & Sysadmin Labs | Practical terminal exercises, output analyses, and real Debian/VirtualBox screenshots |
| **[henriquecarvalhodeandrade/fuzzy-octo-pancake](https://github.com/henriquecarvalhodeandrade/fuzzy-octo-pancake)** | Theoretical & Reference Notes | Chapter-by-chapter Markdown summaries and Bash scaffolding scripts |

## License & Attribution

* **Lab Answers, Technical Explanations & Screenshots:** Licensed under [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/). You are free to share and adapt this material for study or reference, provided you give appropriate credit to **Henrique Carvalho de Andrade (Rique DeCoder)**, link back to this repository, and distribute any derivative work under the same license.
* **Code & Scripts:** Licensed under the [MIT License](LICENSE).

## Acknowledgments & Transparency

* **Curriculum Reference:** Exercises modeled after the *Introduction to Linux (LFS101)* syllabus (Linux Foundation / freeCodeCamp).
* **AI Assistance Disclosure:** An AI assistant (Gemini) was used as a study tutor to generate the practice exercise prompts and proofread the English grammar of the final write-ups. All hands-on commands, virtual machine setups, troubleshooting, technical observations, and terminal screenshots were executed and documented directly by the author.