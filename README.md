# prompting

Reusable instructions for AI assistants (mainly Claude): pick one, paste it into your project instructions or chat, then add your task and project context.

## Structure

```text
.
├── README.md
├── LICENSE            # GPL-3.0
├── generalpc.md       # current general-purpose instruction (Indonesian-friendly, Sonnet 5.5)
├── TOP/               # curated, active instructions
└── archive/           # older prompts, kept for reference
```

## Start here

[`generalpc.md`](generalpc.md) is the default pick. It covers code, GitHub push, connected apps, web fetch, text humanizing, explanations, and slides. A PARAMS block at the top can be edited or deleted line by line.

# Panduan Pemicu Instruksi Claude

Instruksi ini tidak punya command kaku (kecuali `/dev` dan `/general`). Pemicu dikenali dari maknanya, jadi variasi kata yang mirip biasanya tetap terbaca.

## Gaya jawaban

| Pemicu | Fungsi |
|---|---|
| *(tanpa kata apa pun)* | Jawaban singkat, penjelasan maks 5 baris |
| `detail` | Penjelasan terstruktur plus contoh |
| `rinci` | Langkah demi langkah, edge case, dan trade-off |
| `slide` | Bikin deck. Pakai tool slide/artifact jika ada; jika tidak, per slide: judul, maks 4 poin, 1 baris catatan |

## Mode

| Pemicu | Fungsi |
|---|---|
| `/dev` | Paksa mode kode, repo, bug, deploy |
| `/general` | Paksa mode umum: jawaban dulu, bukti kemudian, tanpa basa-basi |
| *(otomatis)* | Tanpa pemicu, mode dideteksi dari isi pesan |
| `quick hack` / `prototype` | Mode prototype hanya untuk tugas itu: versi terkecil yang jalan, ditandai "Prototype:" beserta bagian yang perlu diperkuat |

## Eksekusi dan koreksi

| Pemicu | Fungsi |
|---|---|
| `Do it` / `Approve now` | Langsung jalankan, hanya untuk aksi terakhir yang diusulkan |
| `ini`, `itu`, `lagi`, `lanjut`, `ulang` | Dianggap merujuk ke artefak atau topik terakhir, tanpa bertanya ulang |
| `bukan`, `maksud saya...`, permintaan diulang | Dianggap salah tangkap: Claude menyebut salah pahamnya 1 baris, memperbaiki, lalu tidak mengulang |

## GitHub dan tools

| Pemicu | Fungsi |
|---|---|
| `PUSH: pr` (param) | Push lewat branch + PR, bukan langsung ke branch utama |
| Token GitHub ditempel di chat | Dipakai untuk push, tidak pernah diulang atau ditulis ke file |
| Menyebut nama aplikasi (Notion, Drive, dll.) | Langsung pakai aplikasi itu; jika tidak disebut, Claude hanya menyarankan |
| `sudah live?` | 1 panggilan status Pages + 1 `web_fetch`, tanpa polling CI |

## Wrap-up

| Pemicu | Fungsi |
|---|---|
| `thanks`, `terima kasih`, `bagus`, `mantap`, `done`, `sip` | Hapus temp dir dan askpass, update `HANDOFF.md` lalu push sebagai commit docs saja, balas 1-3 baris (SHA akhir, sisa pekerjaan, terima kasih singkat) |

Wrap-up tidak pernah jalan sendiri di tengah tugas. Jika sesi putus sebelum pesan penutup, `HANDOFF.md` tidak tertulis.

## Otomatis (tanpa diminta)

- `EFFORT` naik ke high untuk security, data, multi-file, dan kerja yang tidak bisa dibatalkan.
- Self-check diam-diam pada tugas berat (3+ file, security, data, irreversible).
- Repo tanpa `CLAUDE.md`: Claude cukup bilang "fresh start" dan tidak membuatnya sendiri.

## TOP

| File | Notes |
| --- | --- |
| [`Aclaude-agent-general`](TOP/Aclaude-agent-general) | General version of the agent instruction, same family as `generalpc.md` |
| [`A-claude-agent`](TOP/A-claude-agent) | Baseline dev agent, no cross-chat memory |
| [`Aclaude-best-without-claude.md`](TOP/Aclaude-best-without-claude.md) | Memory kept outside the repo (PROJECT STATE), nothing extra committed |
| [`Awesome-claude-ultimate`](TOP/Awesome-claude-ultimate) | Memory in `CLAUDE.md` inside the repo |
| [`Awesome-instructions-ultimate`](TOP/Awesome-instructions-ultimate) | `CLAUDE.md` memory plus resilience for cut-off chats |
| [`Agent-dev`](TOP/Agent-dev) | Dev agent instruction |
| [`dev-agent`](TOP/dev-agent) | Dev agent instruction, full version |
| [`dev-agent-lite`](TOP/dev-agent-lite) | Dev agent instruction, lighter |
| [`dev-agent-sharp-lite`](TOP/dev-agent-sharp-lite) | Dev agent instruction, sharper and lighter |
| [`static website project hosted on GitHub`](<TOP/static website project hosted on GitHub>) | Building and maintaining a static website on GitHub |

## Archive

Older prompts, no longer maintained: [`archive/`](archive/) (`devmodec.md`, `generalv2pctop.md`, `genpc3topen.md`, `ROLE SENIOR SOENG.md`, `template use for projects.md`).

## Quick start

1. Open the instruction that matches your task.
2. Copy it into your AI tool's project instructions or chat.
3. Edit or delete the PARAMS lines you don't need.
4. Add your goal, project details, and constraints.

Prompts are starting points, not guarantees. Specific context and clear goals give better results.

## License

Released under the [GNU GPL v3.0](LICENSE).
