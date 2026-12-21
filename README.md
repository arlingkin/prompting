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
| [`generalpc.md`](TOP/generalpc.md) | Instruksi umum sebelumnya |
| [`claude-agent-general.md`](TOP/claude-agent-general.md) | Versi umum dari agent, satu keluarga dengan `generalpc.md` |
| [`claude-agent.md`](TOP/claude-agent.md) | Agent dev dasar, tanpa memori antar chat |
| [`claude-best-without-claude.md`](TOP/claude-best-without-claude.md) | Memori di luar repo, tidak ada file tambahan yang di-commit |
| [`awesome-claude-ultimate.md`](TOP/awesome-claude-ultimate.md) | Memori di `CLAUDE.md` dalam repo |
| [`awesome-instructions-ultimate.md`](TOP/awesome-instructions-ultimate.md) | Memori `CLAUDE.md` plus tahan chat terputus |
| [`agent-dev.md`](TOP/agent-dev.md) | Instruksi dev agent |
| [`dev-agent.md`](TOP/dev-agent.md) | Dev agent versi penuh |
| [`dev-agent-lite.md`](TOP/dev-agent-lite.md) | Dev agent versi ringan |
| [`dev-agent-sharp-lite.md`](TOP/dev-agent-sharp-lite.md) | Dev agent ringan dan lebih tajam |
| [`impersonatedpc.md`](TOP/impersonatedpc.md) | Dev agent hemat kuota (free plan) |
| [`static-website-github.md`](TOP/static-website-github.md) | Website statis di GitHub |

Versi lama yang tidak lagi dirawat ada di [`archive/`](archive/).

## Struktur

```text
.
├── generalrevolution.md   # instruksi utama
├── TOP/                   # instruksi lain yang aktif
├── archive/               # versi lama untuk referensi
├── README.md
└── LICENSE
```

Instruksi hanya titik awal. Konteks dan tujuan yang jelas memberi hasil lebih baik.

## Lisensi

[GNU GPL v3.0](LICENSE).
