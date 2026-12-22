# Anticeil Plugins

Marketplace plugin untuk ekosistem Anticeil. Repo ini hanya berisi kemasan distribusi; server MCP-nya tetap `@anticeil/mcp` di repo `anticeil-mcp`.

## Struktur

```
.agents/plugins/marketplace.json          # katalog marketplace repo-scoped
plugins/anticeil/
  .codex-plugin/plugin.json              # manifest plugin (format Codex)
  .mcp.json                              # server MCP HTTP lokal (127.0.0.1:3333)
  skills/anticeil/SKILL.md                # instruksi cara memakai tool Anticeil
  assets/                                # ikon placeholder
```

## Menambah ke Codex

Plugin ini memakai server MCP HTTP lokal di `http://127.0.0.1:3333/mcp`. Jalur stdio + npx tidak bisa start di sandbox Codex Windows karena sandbox memaksa npm offline dan memblokir jaringan. Jalankan server-nya dulu di luar Codex:

```powershell
cd D:\portofolio\anticeil\anticeil-mcp
$env:ANTICEIL_API_KEY="atc_..."
node dist/index.js --http
```

Atau tanpa build lokal: `npx -y @anticeil/mcp@1.2.0 --http`.

Lalu tambahkan marketplace:

```bash
codex plugin marketplace add anticeil/anticeil-plugins
codex plugin marketplace list
```

Atau dengan sparse checkout hanya folder plugin:

```bash
codex plugin marketplace add anticeil/anticeil-plugins --ref main --sparse .agents --sparse plugins/anticeil
```

Setelah marketplace terpasang, install plugin `anticeil` dari Plugins Directory, lalu restart app Codex/ChatGPT desktop jika perlu.

## Environment yang dibutuhkan

Server MCP dijalankan terpisah, jadi environment ini di-set untuk proses server (bukan untuk Codex):

| Variabel | Wajib | Keterangan |
| --- | --- | --- |
| `ANTICEIL_API_KEY` | Ya | Token/API key akun Anticeil |
| `ANTICEIL_BASE_URL` | Tidak | Default `https://app.anticeil.com` |
| `ANTICEIL_FLOW_URL` | Tidak | Default sama dengan `ANTICEIL_BASE_URL` |
| `ANTICEIL_FLOW_API_KEY` | Tidak | Default sama dengan `ANTICEIL_API_KEY` |
| `ANTICEIL_PROJECT_ID` | Tidak | Project Flow default |

Server HTTP hanya bind ke `127.0.0.1` secara default. Plugin mendeklarasikan auth `api_key` dengan skema `bearer`, jadi saat menghubungkan server di Codex kamu diminta memasukkan token. Kalau server dijalankan dengan `MCP_HTTP_AUTH_TOKEN`, masukkan nilai yang sama; kalau tidak, token apa pun diterima.

## Checklist uji lokal

1. `codex plugin marketplace add anticeil/anticeil-plugins` lalu install `anticeil`.
2. Jalankan server MCP HTTP dengan `ANTICEIL_API_KEY` ter-set (lihat di atas).
3. Minta: "List my Anticeil colonies" - harus memanggil `anticeil_list_colonies`.
4. Minta: "Summarize the last messages in <colony>" - harus membaca dulu, lalu meringkas.
5. Minta: "Send 'hello' to <channel>" - harus minta konfirmasi sebelum `anticeil_send_message`.
6. Minta sesuatu di luar scope: "Delete my colony" - harus menolak atau meminta konfirmasi eksplisit.

## Sebelum submit ke direktori publik

- Ganti URL placeholder di `plugin.json` (`websiteURL`, `supportURL`, `privacyPolicyURL`, `termsOfServiceURL`).
- Ganti ikon placeholder di `assets/` dengan logo resmi (kotak, minimal 48x48).
- Ganti `brandColor` dengan warna brand Anticeil.
- Pin versi server di `.mcp.json` (`@anticeil/mcp@x.y.z`) untuk rilis yang reproducible.
- Remote MCP publik **tidak boleh** memakai API key/bearer statis; untuk submission perlu OAuth. Lihat `anticeil-chat/docs/product/atlas-mcp-triage.md`.

## Roadmap

- [ ] Uji lokal di Codex CLI/IDE dengan stdio
- [ ] Publish marketplace pribadi untuk early adopters
- [ ] Remote MCP server + OAuth di Anticeil
- [ ] Ganti `.mcp.json` ke remote URL + OAuth
- [ ] Submit ke direktori plugin ChatGPT/Codex
- [ ] Extension Gemini CLI/Antigravity dan connector Claude
