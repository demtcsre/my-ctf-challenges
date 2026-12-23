# My CTF challenges

Hi, I'm Ahmad Rizki Daffaa, also known as ardaf or demtcsre. These are the pwn and reverse engineering challenges I wrote for COMPFEST 18 and Pekan RISTEK 2026.

I'm adding them one at a time as I clean up my notes. A challenge gets a link below once its source, solver, and write-up are here. In the write-ups I also try to explain why I built the challenge the way I did, including the parts that went wrong.

If you want to try one yourself, start with the files in its `public/` folder, if it has one. The write-up and `solve/` will spoil it.

## COMPFEST 18

| Challenge | Category | Round | What it's about |
|---|---|---|---|
| The Matrix | Pwn | Qualifier | Blind MIPS ROP, with no binary or libc given |
| IT'S ME, BURHAN! | Reverse | Qualifier | An obfuscated Java game with a different flag for each team |
| Buku Tamu | Pwn | Final | SROP |
| Ruang Baca | Pwn | Final | Reading the flag under a seccomp filter |
| Neraca | Reverse | Final | A constraint crackme for z3 |
| Burhan | Reverse | Final | An Android app with a Feistel cipher |
| Kepompong | Reverse | Final | A binary that decrypts its own second stage |
| simple-rev | Reverse | Final | The tiebreaker which is just simple xor  |

## Pekan RISTEK 2026

| Challenge | Category | Round |
|---|---|---|
| Kernel's Little Shop | Pwn | Qualifier |
| Sealed Courier | Pwn | Qualifier |
| Vault Heist | Pwn | Qualifier |
| Gatekeeper | Reverse | Qualifier |
| License to Compile | Reverse | Qualifier |
| Nightmare | Reverse | Qualifier |
| minikv | Pwn | Attack/Defense final |

## Running a challenge

Each challenge's own README has its setup steps. Some of these programs are vulnerable on purpose, so run them in a container or VM and keep them off the public internet.

If you solved one in a way I didn't expect, open an issue and tell me about it. I'd love to read it.
