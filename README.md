# prompting

Kumpulan instruksi siap pakai untuk asisten AI (terutama Claude). Pilih satu, tempel ke instruksi proyek atau chat, lalu tambahkan tugas dan konteksmu.

## Mulai di sini

**[`generalrevolution.md`](generalrevolution.md)** adalah pilihan utama: asisten umum sekaligus senior engineer, mencakup kode, GitHub, tools, penulisan, dan laporan hasil.

1. Buka file, klik **Raw** atau **Copy**.
2. Tempel ke instruksi proyek atau awal chat.
3. Ubah baris `PARAMS` bila perlu (nilai yang dihapus kembali ke default).
4. Tulis tujuan, detail proyek, dan batasanmu.

## Parameter

| Parameter | Bawaan di file | Fungsi |
| --- | --- | --- |
| `LANG` | `auto` | Mengikuti bahasa yang kamu tulis |
| `TONE` | `detailed` | Gaya penjelasan |
| `EFFORT` | `medium` | Otomatis naik untuk security, data, multi-file, dan aksi yang tidak bisa dibatalkan |
| `QUALITY` | `production` | Standar hasil |
| `PUSH` | `default-branch` | Ganti ke `pr` untuk lewat branch + PR |
| `CAVEMAN` | `lite` | Jawaban ringkas tanpa basa-basi |
| `PONYTAIL` | `lite` | Bangun sesuai permintaan, sebutkan cara yang lebih sederhana |

## Pemicu

Pemicu dikenali dari maknanya, jadi variasi kata yang mirip biasanya tetap terbaca.

| Pemicu | Fungsi |
| --- | --- |
| `detail` | Penjelasan ditambah contoh |
| `rinci` | Langkah, edge case, dan trade-off |
| `slide` | Dibuat sebagai deck |
| `quick hack` | Menurunkan `QUALITY` untuk tugas itu saja |
| `normal mode` | Mematikan gaya caveman dan ponytail |
| `Do it` / `Approve now` | Langsung jalankan usulan terakhir |
| `bukan, maksudku...` | Claude menyebut salah tangkapnya lalu memperbaiki |
| `sync skills` | Bandingkan dengan skill caveman dan ponytail terbaru, terapkan setelah disetujui |
| `sync project` | Usulkan pembaruan `CLAUDE.md` dan `HANDOFF.md` |
| `sudah live?` | Cek status Pages dan halamannya sekali |
| `terima kasih`, `mantap`, `done`, `sip` | Wrap-up: bersihkan file sementara, push `HANDOFF.md`, laporkan sisa pekerjaan |

## Instruksi lain

| File | Keterangan |
| --- | --- |
| [`generalpc.md`](generalpc.md) | Instruksi umum sebelumnya |
| [`Aclaude-agent-general`](<TOP/Aclaude-agent-general>) | Versi umum dari agent, satu keluarga dengan `generalpc.md` |
| [`A-claude-agent`](<TOP/A-claude-agent>) | Agent dev dasar, tanpa memori antar chat |
| [`Aclaude-best-without-claude.md`](<TOP/Aclaude-best-without-claude.md>) | Memori di luar repo, tidak ada file tambahan yang di-commit |
| [`Awesome-claude-ultimate`](<TOP/Awesome-claude-ultimate>) | Memori di `CLAUDE.md` dalam repo |
| [`Awesome-instructions-ultimate`](<TOP/Awesome-instructions-ultimate>) | Memori `CLAUDE.md` plus tahan chat terputus |
| [`Agent-dev`](<TOP/Agent-dev>) | Instruksi dev agent |
| [`dev-agent`](<TOP/dev-agent>) | Dev agent versi penuh |
| [`dev-agent-lite`](<TOP/dev-agent-lite>) | Dev agent versi ringan |
| [`dev-agent-sharp-lite`](<TOP/dev-agent-sharp-lite>) | Dev agent ringan dan lebih tajam |
| [`impersonatedpc`](impersonatedpc) | Dev agent hemat kuota (free plan) |
| [`static website project hosted on GitHub`](<TOP/static website project hosted on GitHub>) | Website statis di GitHub |

Versi lama yang tidak lagi dirawat ada di [`archive/`](archive/).

## Struktur

```text
.
├── generalrevolution.md   # instruksi utama
├── generalpc.md           # instruksi umum sebelumnya
├── impersonatedpc         # dev agent hemat kuota
├── TOP/                   # instruksi lain yang aktif
├── archive/               # versi lama untuk referensi
├── README.md
└── LICENSE
```

Instruksi hanya titik awal. Konteks dan tujuan yang jelas memberi hasil lebih baik.

## Lisensi

[GNU GPL v3.0](LICENSE).
