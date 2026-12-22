# Anticeil Plugins

Marketplace plugin untuk ekosistem Anticeil. Repo ini hanya berisi kemasan distribusi; server MCP-nya tetap `@anticeil/mcp` di repo `anticeil-mcp`.

## Struktur

```
.agents/plugins/marketplace.json          # katalog marketplace repo-scoped
plugins/anticeil/
  .codex-plugin/plugin.json              # manifest plugin (format Codex)
  .mcp.json                              # server MCP yang dibundel (stdio: npx @anticeil/mcp)
  skills/anticeil/SKILL.md                # instruksi cara memakai tool Anticeil
  assets/                                # ikon placeholder
```

## Menambah ke Codex

> Sementara dipin ke `@anticeil/mcp@1.0.0`: versi 1.1.0 di npm rusak (shebang ganda di `dist/index.js` sehingga gagal start). Setelah `1.2.0` dipublish dari `anticeil-mcp`, naikkan pin-nya.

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

Plugin menjalankan `npx -y @anticeil/mcp` (stdio). Variabel berikut diteruskan dari environment Codex lewat `env_vars` di `.mcp.json`:

| Variabel | Wajib | Keterangan |
| --- | --- | --- |
| `ANTICEIL_API_KEY` | Ya | Token/API key akun Anticeil |
| `ANTICEIL_BASE_URL` | Tidak | Default `https://app.anticeil.com` |
| `ANTICEIL_FLOW_URL` | Tidak | Default sama dengan `ANTICEIL_BASE_URL` |
| `ANTICEIL_FLOW_API_KEY` | Tidak | Default sama dengan `ANTICEIL_API_KEY` |
| `ANTICEIL_PROJECT_ID` | Tidak | Project Flow default |

Kalau versi Codex-mu belum menghormati `env_vars` di `.mcp.json`, ganti dengan blok `env` berisi nilai literal (jangan commit nilainya):

```json
"env": {
  "ANTICEIL_API_KEY": "<isi-di-sini>"
}
```

## Checklist uji lokal

1. `codex plugin marketplace add anticeil/anticeil-plugins` lalu install `anticeil`.
2. Set `ANTICEIL_API_KEY` di environment sebelum membuka Codex.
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
