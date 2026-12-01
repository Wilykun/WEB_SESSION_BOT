# Catatan Fix index.js SessionBot — Sebelum vs Sesudah

**File:** `index.js` (SessionBot)
**Tanggal fix:** Selasa, 1 Desember 2026, 12.22 WIB
**Alasan:** WhatsApp menolak versi Baileys lama dengan kode **405** — pairing baru gagal total.
**Commit sebelum:** `2223275b` (ronde 49) — **Commit sesudah:** `7d3734f9` ("Pairing pakai versi WA Web live (fix 405) + Info Update")

## Masalahnya

`getBaileysVersion()` lama cuma ambil versi dari repo Baileys (`fetchLatestBaileysVersion`),
yang isinya versi **2.3000.1043857760**. Versi itu sudah ditolak WhatsApp (kode 405),
jadi pairing code baru tidak bisa terbit. Solusinya: ambil versi **live** dari
WhatsApp Web (`web.whatsapp.com/sw.js`) dulu lewat `fetchLatestWaWebVersion`,
baru kalau gagal jatuh ke versi repo, terakhir ke fallback.

## 1. Import Baileys

**SEBELUM:**
```js
import makeWASocket, {
  DisconnectReason,
  fetchLatestBaileysVersion
} from '@whiskeysockets/baileys'
```

**SESUDAH:**
```js
import makeWASocket, {
  DisconnectReason,
  fetchLatestBaileysVersion,
  fetchLatestWaWebVersion
} from '@whiskeysockets/baileys'
```

Perubahan: tambah `fetchLatestWaWebVersion` di import.

## 2. Komentar header (alur nomor 1)

**SEBELUM:**
```
 *  1. fetchLatestBaileysVersion() fallback [2,3000,1043857760], timeout 8 detik.
```

**SESUDAH:**
```
 *  1. Versi WA Web live dulu (fetchLatestWaWebVersion), lalu
 *     fetchLatestBaileysVersion(), lalu fallback [2,3000,1043857760],
 *     timeout 8 detik, hasil di-cache per proses (fix 405, 1 Des 2026).
```

## 3. Fungsi `getBaileysVersion()`

**SEBELUM** (tanpa cache, cuma versi repo):
```js
// ---------- Baileys version (fallback + timeout 8 detik, pola V1) ----------
async function getBaileysVersion() {
  const controller = new AbortController()
  const fetchP = fetchLatestBaileysVersion({ signal: controller.signal }).catch((error) => ({
    version: FALLBACK_VERSION, isLatest: false, error
  }))
  const timeoutP = new Promise((resolve) => setTimeout(() => resolve({
    version: FALLBACK_VERSION, isLatest: false, timedOut: true
  }), 8000))
  const result = await Promise.race([fetchP, timeoutP])
  controller.abort()
  if (result?.timedOut) console.warn('[SessionBot] Version check timeout 8 detik; pakai fallback', FALLBACK_VERSION)
  else if (result?.error) console.warn('[SessionBot] Version check gagal; pakai fallback:', result.error?.message || result.error)
  return Array.isArray(result?.version) ? result.version : FALLBACK_VERSION
}
```

**SESUDAH** (versi live dulu, hasil di-cache):
```js
// ---------- Baileys version (live dulu + timeout 8 detik, pola panel) ----------
// 1 Des 2026: WhatsApp menolak versi repo Baileys (2.3000.1043857760)
// dengan kode 405 — pairing baru gagal. Ambil versi live dari
// WhatsApp Web (sw.js) dulu, baru fallback ke versi repo Baileys,
// lalu FALLBACK_VERSION. Hasil di-cache per proses (pola panel).
let cachedBaileysVersion = null
async function getBaileysVersion() {
  if (cachedBaileysVersion) return cachedBaileysVersion
  const controller = new AbortController()
  const fetchP = (async () => {
    try {
      const live = await fetchLatestWaWebVersion({ signal: controller.signal })
      if (Array.isArray(live?.version) && live.version.length === 3 && !live.error) return live
    } catch { /* Jatuh ke versi repo Baileys. */ }
    try {
      return await fetchLatestBaileysVersion({ signal: controller.signal })
    } catch (error) {
      return { version: FALLBACK_VERSION, error }
    }
  })()
  const timeoutP = new Promise((resolve) => setTimeout(() => resolve({
    version: FALLBACK_VERSION, isLatest: false, timedOut: true
  }), 8000))
  const result = await Promise.race([fetchP, timeoutP])
  controller.abort()
  if (result?.timedOut) console.warn('[SessionBot] Version check timeout 8 detik; pakai fallback', FALLBACK_VERSION)
  else if (result?.error) console.warn('[SessionBot] Version check gagal; pakai fallback:', result.error?.message || result.error)
  cachedBaileysVersion = Array.isArray(result?.version) ? result.version : FALLBACK_VERSION
  return cachedBaileysVersion
}
```

Perubahan di fungsi ini:
- Tambah `cachedBaileysVersion` — hasil versi disimpan per proses, jadi tidak fetch ulang tiap pairing.
- Coba `fetchLatestWaWebVersion` **dulu** (versi live dari WhatsApp Web). Kalau hasilnya valid (array 3 angka, tanpa error), langsung dipakai.
- Kalau live gagal, jatuh ke `fetchLatestBaileysVersion` (versi repo).
- Kalau itu juga gagal, pakai `FALLBACK_VERSION`.
- Timeout 8 detik tetap dipertahankan (lomba `Promise.race`).

## Yang TIDAK berubah

- `FALLBACK_VERSION = [2, 3000, 1043857760]` — nilainya sama (cuma nomor barisnya geser 89 → 92).
- Timeout 8 detik — sama.
- Pemanggilnya — sama: `const version = await getBaileysVersion()` sebelum `makeWASocket({ version, ... })`.
- Semua fungsi lain di `index.js` — tidak disentuh.

## Bukti fix-nya jalan

- Server restart 12.21 WIB, pairing code terbit untuk nomor tes (kode `4E9M-4HFK`, berlaku 180 detik).
- 0× error 405 di `server.log`.
- Versi live yang dipakai saat verifikasi: **2.3000.1056653580** (bukan 1043857760 lagi).
- Sudah di-push ke GitHub `Wilykun/WEB_SESSION_BOT` commit `7d3734f9` + Info Update `20261201-1222`.
