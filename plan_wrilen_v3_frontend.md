# WRILEN — Plan Frontend v3 (Next.js)

**Implementasi detail untuk Frontend Agent**
**Master reference:** `plan_wrilen_v3.md` — jika ada konflik, master menang.
**Companion:** `plan_wrilen_v3_backend.md` — apa yang backend sediakan dan janjikan.

> **Baca ini dulu:** dokumen ini menjelaskan **cara membangun** UI, bukan daftar fitur. Semua nama field, bentuk response, dan `code` error harus sama dengan master §8 dan `packages/shared`. Jangan mendefinisikan ulang tipe di `apps/web`.

---

## 0. Cara Pakai & Batas Tanggung Jawab

### 0.1 Frontend Agent

**Boleh mengubah:**
- `apps/web/**`
- `packages/shared/**` **hanya** jika disepakati dengan Backend Agent
- `apps/web/tests/**`

**Tidak boleh:**
- Mengubah `apps/api/**`, `apps/worker/**`, `prisma/**`
- Mengubah nama field/tipe di `packages/shared` secara sepihak
- Menambahkan endpoint “karangan” yang tidak ada di master §6.8
- Menegakkan aturan bisnis **hanya** di UI (backend tetap sumber kebenaran)
- Menyimpan token di `localStorage` untuk production (gunakan memori + refresh flow)

### 0.2 Urutan Kerja yang Benar

1. Baca master §7, §8, dan `plan_wrilen_v3_backend.md` §14.
2. Setup shell: layout, theme anti-flicker, API client, auth store.
3. Login → dashboard (tree, grid, filter).
4. Reader (paling kompleks; kerjakan setelah `reader-context` siap).
5. Upload + polling status.
6. Approval (dosen) + save list.
7. Offline (IndexedDB).
8. AI popover, auto-tag, library index, trend.
9. A11y + E2E + polish.

### 0.3 Prinsip yang Tidak Boleh Dilanggar

1. **Satu panggilan `reader-context`** untuk membuka reader. Jangan N+1.
2. **Jangan render HTML mentah.** Semua Markdown lewat `react-markdown` + sanitasi.
3. **Jangan menyembunyikan `UNVALIDATED`** dari daftar; tampilkan dengan badge. Yang dilarang adalah **memilih** Source `UNVALIDATED` sebagai rujukan.
4. **Jangan membuat status sendiri.** Status dokumen datang dari API.
5. **Jangan menganggap gambar selalu ada.** Handle `assetUrl` null / 404.
6. **Jangan memblokir UI saat polling.** Polling berjalan di background.
7. **Optimistic hanya untuk star dan tag**, bukan untuk approval.
8. **Semua teks error diturunkan dari `code`**, dengan fallback `message`.

---

## 1. Konteks Produk (Ringkas)

Wrilen = repositori akademik per mata kuliah.

| Konsep | Arti untuk UI |
| :--- | :--- |
| **Summary** | Catatan mahasiswa/senior. Status selalu `PUBLISHED`. Wajib merujuk ≥1 Source `APPROVED`. |
| **Source** | Dokumen resmi. Status `UNVALIDATED` / `APPROVED` / `REJECTED`. Hanya `APPROVED` yang bisa dirujuk. |
| **Official Tag** | Level ke-4 hierarki (Fakultas → Jurusan → Matkul → Official Tag). Wajib saat upload. |
| **Split Reader** | Summary kiri, Source kanan, resizable. Klik kalimat → blok Source ter-highlight. |
| **`[[Term]]`** | Word as Link. Klik → popover definisi bertingkat L0–L3. |
| **Library Index** | Cache definisi (Level 0). Bisa dibrowse, dikurasi dosen. |
| **Save List** | Koleksi pribadi + tag pribadi. Tanpa voting. |
| **Offline Bundle** | Summary + Source + gambar disimpan di IndexedDB. |

---

## 2. Konteks Silang: Apa yang Backend Lakukan untuk Frontend

Frontend **tidak** menghitung aturan bisnis. Ini pembagian tugasnya.

| Hal | Backend | Frontend |
| :--- | :--- | :--- |
| Status Summary vs Source | Menentukan saat create (`PUBLISHED` / `UNVALIDATED` / `APPROVED`) | Hanya menampilkan badge |
| Validasi Source `APPROVED` | Menolak `sourceIds` yang belum approved/ready | Menonaktifkan Source yang tidak eligible di picker |
| Hierarki konsisten | Validasi `material → course → department → faculty` | Dropdown berantai; reset anak saat induk berubah |
| Gambar/tabel in-place | Worker mengekstrak + menyusun `source_blocks` | Render `IMAGE` → `<figure>`, `TABLE` → tabel GFM |
| Embedding/link kalimat | Worker menghitung `sentence_source_links` | Menampilkan link; relink manual lewat PATCH |
| Search & filter | Query `q`, `jenis`, `status`, `validation`, `tag`, hierarki | Mengirim query; menampilkan hasil; debounce |
| Pagination | `Page<T>` | Infinite/“Load more” atau pagination |
| AI cascade | L0→L3 + threshold + fallback | Menampilkan level, confidence, alternatif, eskalasi |
| Rekomendasi | Dua grup `validated`/`unvalidated` | `validated` selectable, `unvalidated` disabled |
| Auto-tag | Deterministik dari `library_index_terms` | Tombol → ganti teks editor → toast |
| Trend | Agregasi deterministik + cache | Panel 3 kartu; klik keyword → isi search |
| Offline | Menyediakan data + URL aset | Menyimpan ke IndexedDB, fallback saat offline |
| Star | Idempoten + `stars_count` | Optimistic update, rollback saat gagal |
| Approval | Guard DOSEN + audit | Tombol hanya untuk dosen; mahasiswa read-only |
| Report | Simpan + hide | Form alasan; konfirmasi |

### 2.1 Yang Frontend **Tidak** Boleh Lakukan

- Menampilkan Source `REJECTED` (backend sudah memfilter; jangan “mengakali”).
- Mengizinkan user memilih Source `UNVALIDATED` sebagai rujukan Summary.
- Mengubah `jenis` dokumen setelah dibuat (tidak ada UI untuk itu).
- Menampilkan tombol approve/reject ke mahasiswa (backend akan menolak, tapi UI harus benar).
- Menghitung ulang `starsCount` dari daftar lokal (pakai nilai server).
- Menyimpan `rawMarkdown` yang belum disanitasi lalu me-render sebagai HTML.

---

## 3. Stack & Versi

| Komponen | Teknologi | Versi | Fungsi |
| :--- | :--- | :--- | :--- |
| Bahasa | TypeScript strict | 5.x | Semua kode |
| Framework | Next.js App Router | 15 | Routing, RSC, optimasi |
| React | React | 19 | UI |
| Styling | Tailwind CSS | 4.x | Utility + dark mode |
| State klien | Zustand | 5.x | Auth, theme, reader, UI |
| Data server | `fetch` wrapper (+ TanStack Query opsional) | — | Cache, retry, invalidasi |
| Split pane | `react-resizable-panels` | terbaru | Divider 25–75% |
| Markdown | `react-markdown` + `remark-gfm` + `rehype-sanitize` | terbaru | GFM tabel, gambar, sanitasi |
| Ikon | `lucide-react` | terbaru | Ikon konsisten |
| Offline | `idb` | terbaru | IndexedDB wrapper |
| Form | `react-hook-form` + `zod` | terbaru | Validasi klien (bukan pengganti server) |
| Toast | internal / `sonner` | terbaru | Notifikasi |
| Test | Playwright + Vitest + axe | terbaru | E2E, unit, a11y |

**Aturan versi:** jangan menambah library besar (mis. editor WYSIWYG, chart lib, state lib kedua) tanpa persetujuan. Prioritaskan yang sudah ada.

---

## 4. Struktur Direktori (Lengkap)

```
apps/web/
├── app/
│   ├── layout.tsx                    # <html suppressHydrationWarning>, theme script
│   ├── globals.css                   # Tailwind + token warna
│   ├── page.tsx                      # redirect ke /dashboard atau /login
│   ├── (auth)/
│   │   └── login/page.tsx
│   └── (app)/
│       ├── layout.tsx                # AppShell: Sidebar, Navbar, Toast, ModalHost
│       ├── dashboard/page.tsx
│       ├── reader/[id]/page.tsx
│       ├── reader/[id]/loading.tsx
│       ├── reader/[id]/error.tsx
│       ├── upload/page.tsx
│       ├── approval/page.tsx
│       ├── savelist/page.tsx
│       ├── offline/page.tsx
│       └── reports/page.tsx          # dosen
├── components/
│   ├── layout/
│   │   ├── AppShell.tsx
│   │   ├── Sidebar.tsx
│   │   ├── Navbar.tsx
│   │   ├── ThemeToggle.tsx
│   │   ├── RoleBadge.tsx
│   │   └── ModalHost.tsx
│   ├── dashboard/
│   │   ├── DirectoryTree.tsx
│   │   ├── TreeSkeleton.tsx
│   │   ├── SegmentedSwitcher.tsx
│   │   ├── FilterBar.tsx
│   │   ├── ValidationFilter.tsx
│   │   ├── TagFilter.tsx
│   │   ├── SortSelect.tsx
│   │   ├── DocumentGrid.tsx
│   │   ├── DocumentCard.tsx
│   │   ├── StarButton.tsx
│   │   ├── Leaderboard.tsx
│   │   ├── TrendPanel.tsx
│   │   ├── LibraryIndexModal.tsx
│   │   └── EmptyState.tsx
│   ├── reader/
│   │   ├── SplitReader.tsx
│   │   ├── ReaderToolbar.tsx
│   │   ├── PaneResizer.tsx
│   │   ├── SummaryPane.tsx
│   │   ├── SentenceSpan.tsx
│   │   ├── SourcePane.tsx
│   │   ├── SourceSelector.tsx
│   │   ├── SourceUnavailableBanner.tsx
│   │   ├── UnvalidatedBanner.tsx
│   │   ├── MarkdownBlock.tsx
│   │   ├── FigureBlock.tsx
│   │   ├── TableBlock.tsx
│   │   ├── TermChip.tsx
│   │   ├── AiPopover.tsx
│   │   ├── LinkCorrectionPanel.tsx
│   │   └── DownloadModal.tsx
│   ├── upload/
│   │   ├── UploadForm.tsx
│   │   ├── TypeSelector.tsx
│   │   ├── SourceCategorySelect.tsx
│   │   ├── HierarchyCascade.tsx
│   │   ├── Dropzone.tsx
│   │   ├── MarkdownEditor.tsx
│   │   ├── EditorTabs.tsx
│   │   ├── PreviewFigures.tsx
│   │   ├── AiAutoTagButton.tsx
│   │   ├── AiRecommendPanel.tsx
│   │   ├── RecommendationCard.tsx
│   │   ├── SelectedSourceList.tsx
│   │   ├── ConversionStatusCard.tsx
│   │   └── RoleNotice.tsx
│   ├── approval/
│   │   ├── ApprovalQueue.tsx
│   │   ├── ApprovalCard.tsx
│   │   └── RejectDialog.tsx
│   ├── savelist/
│   │   ├── SaveListGrid.tsx
│   │   ├── PersonalTagManager.tsx
│   │   └── AddToSaveListDialog.tsx
│   ├── offline/
│   │   ├── OfflineLibrary.tsx
│   │   ├── StorageUsage.tsx
│   │   └── OfflineBanner.tsx
│   ├── reports/
│   │   ├── ReportQueue.tsx
│   │   └── ReportDialog.tsx
│   └── shared/
│       ├── Button.tsx
│       ├── IconButton.tsx
│       ├── Input.tsx
│       ├── Textarea.tsx
│       ├── Select.tsx
│       ├── Modal.tsx
│       ├── Drawer.tsx
│       ├── Toast.tsx
│       ├── Badge.tsx
│       ├── Pill.tsx
│       ├── Skeleton.tsx
│       ├── Spinner.tsx
│       ├── Tooltip.tsx
│       ├── ConfirmDialog.tsx
│       └── ErrorBox.tsx
├── lib/
│   ├── api/
│   │   ├── client.ts                 # fetch wrapper, auth, retry, refresh
│   │   ├── errors.ts                 # ApiError + code → pesan
│   │   ├── auth.ts
│   │   ├── hierarchy.ts
│   │   ├── documents.ts
│   │   ├── approval.ts
│   │   ├── ai.ts
│   │   ├── libraryIndex.ts
│   │   ├── leaderboards.ts
│   │   ├── saveList.ts
│   │   ├── reports.ts
│   │   └── assets.ts
│   ├── store/
│   │   ├── auth.ts
│   │   ├── theme.ts
│   │   ├── reader.ts
│   │   ├── filters.ts
│   │   └── ui.ts
│   ├── offline/
│   │   ├── db.ts                     # skema IndexedDB
│   │   ├── bundle.ts                 # simpan/baca bundel
│   │   └── assets.ts                 # Blob → objectURL
│   ├── markdown/
│   │   ├── render.tsx                # react-markdown config
│   │   ├── terms.ts                  # parse [[term]]
│   │   └── sanitize.ts
│   ├── hooks/
│   │   ├── useDebounce.ts
│   │   ├── usePolling.ts
│   │   ├── useMediaQuery.ts
│   │   ├── useOnlineStatus.ts
│   │   └── useClampedSelection.ts
│   └── utils/
│       ├── cn.ts
│       ├── format.ts                 # tanggal, ukuran file
│       └── text.ts
├── types/
│   └── index.ts                      # re-export packages/shared (jangan definisi ulang)
├── tests/
│   ├── e2e/
│   └── unit/
├── public/
├── next.config.ts
├── tailwind.config.ts
├── postcss.config.mjs
└── .env.local
```

**Aturan struktur:**
- Satu komponen = satu file; komponen >250 baris dipecah.
- Tidak ada `fetch` langsung di komponen; selalu lewat `lib/api/*`.
- Tidak ada tipe response yang didefinisikan ulang; impor dari `packages/shared`.

---

## 5. Konfigurasi & Environment

`.env.local`:

```bash
NEXT_PUBLIC_API_URL=http://localhost:3000/api/v1
NEXT_PUBLIC_ENABLE_TRENDS=true
NEXT_PUBLIC_ENABLE_LIBRARY_INDEX=true
```

**Aturan:**
- `NEXT_PUBLIC_*` hanya untuk nilai yang aman dilihat browser.
- Jangan menaruh secret di frontend.
- Jika `NEXT_PUBLIC_API_URL` kosong → tampilkan layar konfigurasi, jangan crash.
- Feature flag dibaca sekali di module scope.

---

## 6. Tipe & Kontrak Data

Semua tipe berasal dari `packages/shared`. Contoh yang dipakai UI:

```ts
import type {
  User, Role, DocType, DocStatus, SourceCategory,
  ConversionStatus, BlockType,
  DocumentCardDto, DocumentDetailDto, BlockDto, SentenceDto,
  ReaderContextDto, AiSearchResult, RecommendationDto, TrendDto,
  LibraryIndexItem, Page, ApiError, HierarchyNode
} from '@wrilen/shared';
```

**Aturan:**
- `DocStatus` `PUBLISHED` hanya untuk Summary; UI menampilkan badge berbeda per jenis.
- `starred?: boolean` hanya ada jika user login; jika `undefined` → anggap `false`.
- `unavailable?: boolean` pada Source di `reader-context` → tampilkan banner.
- `links[]` bisa kosong; jangan crash.

### 6.1 Peta Badge

| Nilai | Label | Warna |
| :--- | :--- | :--- |
| `SUMMARY / PUBLISHED` | Summary | biru |
| `SOURCE / UNVALIDATED` | Pending Validation | amber |
| `SOURCE / APPROVED` | Verified Source | hijau |
| `SOURCE / REJECTED` | Rejected | merah (hanya author/dosen) |
| `PENDING` | Queued | abu |
| `EXTRACTING` | Extracting… | biru |
| `EMBEDDING` | Embedding… | ungu |
| `READY` | Ready | hijau |
| `FAILED` | Failed | merah |

Badge **selalu** punya teks, bukan hanya warna (a11y).

---

## 7. API Client (Wajib)

### 7.1 Client Dasar

```ts
// lib/api/client.ts
interface RequestOptions {
  method?: 'GET' | 'POST' | 'PATCH' | 'DELETE';
  body?: unknown;
  formData?: FormData;
  auth?: boolean;         // default true
  signal?: AbortSignal;
  retry?: number;         // default 0 untuk mutasi, 1 untuk GET
}

export async function api<T>(path: string, options: RequestOptions = {}): Promise<T>
```

**Perilaku wajib:**

1. Prefix `NEXT_PUBLIC_API_URL`.
2. Sisipkan `Authorization: Bearer <accessToken>` jika `auth !== false`.
3. `Content-Type: application/json` kecuali `formData` (biarkan browser).
4. Jika `401` dan `code = AUTH_TOKEN_EXPIRED` → coba `refresh()` **sekali**, lalu ulangi request.
5. Jika refresh gagal → logout paksa + redirect `/login?reason=expired`.
6. Jika `429` → toast “Terlalu banyak permintaan, coba lagi nanti”; jangan retry otomatis.
7. Jika `5xx` → jangan retry untuk mutasi; GET boleh retry 1x dengan backoff 500 ms.
8. Semua error dilempar sebagai `ApiError` (bukan `Error` polos).
9. `AbortSignal` diteruskan; abort **tidak** boleh memunculkan toast error.
10. `X-Request-Id` dari response disimpan di `ApiError.requestId` untuk ditampilkan di mode debug.

### 7.2 Bentuk Error

```ts
export class ApiError extends Error {
  constructor(
    readonly status: number,
    readonly code: string,
    message: string,
    readonly requestId?: string,
    readonly details?: unknown
  ) { super(message); }
}
```

**Peta pesan (wajib, bukan opsional):**

| Code | Pesan UI |
| :--- | :--- |
| `AUTH_INVALID_CREDENTIALS` | NIM/NIDN atau kata sandi salah. |
| `AUTH_ROLE_MISMATCH` | Peran yang dipilih tidak sesuai dengan akun ini. |
| `FORBIDDEN_ROLE` | Hanya dosen yang dapat melakukan tindakan ini. |
| `DOCUMENT_NOT_FOUND` / `DOC_NOT_FOUND` | Dokumen tidak ditemukan. |
| `DOCUMENT_NOT_READY` | Dokumen masih diproses. Coba lagi sebentar. |
| `SUMMARY_REQUIRES_SOURCE` | Pilih minimal satu Source yang sudah divalidasi. |
| `SOURCE_NOT_READY` | Source yang dipilih belum selesai diproses. |
| `UPLOAD_TOO_LARGE` | Ukuran file melebihi 25 MB. |
| `UPLOAD_UNSUPPORTED_TYPE` | Format file tidak didukung. Gunakan PDF, DOCX, MD, atau TXT. |
| `INGESTION_FAILED` | Konversi gagal. Anda dapat menempelkan Markdown manual. |
| `HIERARCHY_MISMATCH` | Hierarki tidak cocok. Periksa kembali pilihan Anda. |
| `MATERIAL_REQUIRED` | Official Tag wajib dipilih. |
| `RATE_LIMITED` | Terlalu banyak permintaan. Tunggu sebentar. |
| `VALIDATION_ALREADY_DONE` | Source ini sudah diproses. |
| `SOURCE_CATEGORY_REQUIRED` | Pilih kategori Source. |
| `ORIGINAL_NOT_AVAILABLE` | File asli tidak tersedia untuk dokumen ini. |
| `INVALID_STATE` | Tindakan ini tidak dapat dilakukan pada status saat ini. |

Fallback: gunakan `message` dari server; jika kosong, “Terjadi kesalahan. Coba lagi.”

### 7.3 Auth Store

```ts
interface AuthState {
  user: User | null;
  accessToken: string | null;      // memori saja
  status: 'idle' | 'loading' | 'authenticated';
  login(input: { nama?: string; nimNidn: string; role: Role; password?: string }): Promise<void>;
  refresh(): Promise<boolean>;
  logout(): Promise<void>;
}
```

**Aturan:**
- `accessToken` **tidak** dipersist ke `localStorage`.
- `refreshToken` disimpan di `sessionStorage` (demo) atau HttpOnly cookie (jika backend mendukung). Jangan di `localStorage` production.
- `hydrate()` dipanggil di `AppShell`: jika tidak ada access token tapi ada refresh token → coba refresh; gagal → `/login`.
- Setelah login, `role` **tidak** bisa diubah di UI. Tidak ada komponen role switcher di dalam app.
- Logout memanggil `POST /auth/logout` (best-effort) lalu bersihkan store.

---

## 8. Shell, Tema, dan Login

### 8.1 `app/layout.tsx`

```tsx
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="id" suppressHydrationWarning>
      <head>
        <script dangerouslySetInnerHTML={{ __html: themeScript }} />
      </head>
      <body className="bg-[var(--bg)] text-[var(--fg)] antialiased">{children}</body>
    </html>
  );
}
```

`themeScript` (inline, sebelum paint):

```js
(function(){try{
  var t=localStorage.getItem('wrilen_theme');
  var d=t? t==='dark' : matchMedia('(prefers-color-scheme: dark)').matches;
  document.documentElement.classList.toggle('dark', d);
  document.documentElement.style.colorScheme = d ? 'dark' : 'light';
}catch(e){}})();
```

**Kenapa inline:** mencegah flash putih pada dark mode. Jangan pakai `useEffect` untuk ini.

### 8.2 Token Warna

`globals.css` mendefinisikan variabel CSS untuk kedua tema:

```css
:root {
  --bg: #ffffff;
  --surface: #f8fafc;
  --surface-2: #f1f5f9;
  --fg: #0f172a;
  --muted: #64748b;
  --border: #e2e8f0;
  --primary: #2563eb;
  --primary-fg: #ffffff;
  --amber: #b45309;
  --green: #15803d;
  --red: #b91c1c;
}
.dark {
  --bg: #0b1020;
  --surface: #111827;
  --surface-2: #1f2937;
  --fg: #e5e7eb;
  --muted: #9ca3af;
  --border: #1f2937;
  --primary: #60a5fa;
  --primary-fg: #0b1020;
}
```

Komponen memakai `bg-[var(--surface)]`, bukan warna Tailwind hardcoded, agar tema konsisten.

### 8.3 Login

**Layout:** dua kolom di desktop (branding kiri, form kanan); satu kolom di mobile.

**Field:**
1. Nama (opsional, hanya untuk akun baru demo).
2. NIM/NIDN (wajib, autofocus).
3. Peran: dua kartu radio — “Mahasiswa” / “Dosen”.
4. Kata sandi (opsional; tampil jika `NEXT_PUBLIC_REQUIRE_PASSWORD=true`).

**Perilaku:**
- Submit → disable tombol + spinner; jangan reset form saat error.
- Error ditampilkan di `ErrorBox` di atas tombol, dengan teks dari peta `code`.
- Sukses → `router.replace('/dashboard')`.
- Jika `reason=expired` di query → tampilkan “Sesi berakhir, silakan masuk lagi.”
- Tidak ada tombol “masuk sebagai tamu”.
- Tidak ada role switch setelah login (tidak ada UI-nya sama sekali).

**A11y:** label eksplisit, `aria-invalid`, `aria-describedby` untuk error, Enter men-submit.

---

## 9. Dashboard

### 9.1 Layout

**Desktop ≥1280px:** 3 kolom.

```
┌──────────────┬────────────────────────────┬──────────────────┐
│ DirectoryTree│ FilterBar + Switcher        │ Leaderboard      │
│ (260px)      │ DocumentGrid (fluid)        │ TrendPanel       │
│              │                             │ (320px)          │
└──────────────┴────────────────────────────┴──────────────────┘
```

**Tablet 768–1279px:** tree jadi drawer, leaderboard/trend di bawah grid.
**Mobile <768px:** satu kolom; filter di bottom sheet; tree drawer.

### 9.2 DirectoryTree

- Sumber: `GET /hierarchy/tree?includeCounts=true`.
- Render rekursif 4 level dengan ikon per level.
- Klik node → set `filters.{level}Id` + reset level di bawahnya.
- Node aktif punya `aria-current="true"` dan highlight.
- Badge count: `summaries` + `sources`.
- Breadcrumb di atas grid: `FIK / Informatika / AI & Deep Learning / Transformer`.
- Loading: `TreeSkeleton` (bukan spinner kosong).
- Error: “Gagal memuat hierarki” + tombol Retry.
- Keyboard: `ArrowUp/Down` pindah node, `ArrowRight` buka, `ArrowLeft` tutup, `Enter` pilih.

### 9.3 SegmentedSwitcher

- Dua opsi: **Summary** dan **Source**.
- Pill geser beranimasi (`transform: translateX`), `role="tablist"`.
- Menampilkan count dari response (`total`).
- Default: `SUMMARY`.
- Mengubah switcher **tidak** mereset hierarki; mereset `validation` ke `all` jika pindah ke Summary (karena tidak relevan).

### 9.4 FilterBar

| Kontrol | Perilaku |
| :--- | :--- |
| Search input | Debounce 300 ms; min 2 karakter; kirim `q` |
| `ValidationFilter` | Hanya tampil saat `jenis=SOURCE`; opsi All / Validated / Unvalidated |
| `TagFilter` | Dropdown dari tag yang ada di hasil; pilih satu; kirim `tag` |
| `SortSelect` | Newest / Most Stars; kirim `sort` |
| Clear filters | Tombol muncul jika ada filter aktif |

- Semua filter disimpan di URL query (`?jenis=SOURCE&validation=validated&q=...`) agar bisa dibagikan dan tahan refresh.
- Gunakan `useRouter().replace` dengan `scroll: false` saat filter berubah.

### 9.5 DocumentGrid & DocumentCard

**Card berisi:**
- Badge jenis + badge status (`UNVALIDATED` amber, `APPROVED` hijau).
- Judul (maks 2 baris, `line-clamp-2`).
- Author + role kecil.
- Hierarki ringkas: `Matkul · Official Tag`.
- Kategori Source (jika Source).
- Bintang + `starsCount` (tombol `StarButton`).
- Preview teks 2 baris.
- Tombol “Open” → `/reader/[id]`.
- Jika `conversionStatus !== READY` → badge proses + tombol buka disabled (kecuali author melihat status).

**StarButton:**
- Optimistic: naikkan/turunkan count + toggle ikon segera.
- Kirim `POST`/`DELETE`.
- Jika gagal → rollback + toast error.
- Jika belum login → arahkan ke `/login`.
- `aria-pressed` mencerminkan status.

**Empty states:**
- Tidak ada dokumen di hierarki → “Belum ada dokumen di topik ini” + CTA Upload.
- Filter tidak menghasilkan → “Tidak ada hasil. Coba hapus filter.”
- Error → `ErrorBox` + Retry.

### 9.6 Pagination

- Gunakan “Load more” (tombol di bawah grid) dengan `page` bertambah.
- Tampilkan “Menampilkan X dari Y”.
- Reset ke halaman 1 saat filter berubah.
- Jangan memuat ulang seluruh grid saat menambah halaman (append).

### 9.7 Leaderboard

- Dua tab: **General** (`scope=general`) dan **Active Topic** (`scope=context` + `courseId`/`materialId` dari node aktif).
- Jika belum ada node aktif, tab Active Topic menampilkan hint “Pilih mata kuliah atau topik dulu.”
- Item: rank, judul, jenis badge, `starsCount`, author.
- Klik item → buka reader.
- Loading skeleton 5 baris; empty state “Belum ada bintang.”

### 9.8 TrendPanel

- Tampil jika `NEXT_PUBLIC_ENABLE_TRENDS=true`.
- Sumber: `GET /trends?scope=...`.
- Tiga kartu: **Keywords**, **Crucial Sentences**, **Problem Statements**.
- Keyword berupa chip; klik → isi search + submit filter.
- Kalimat crucial/problem: teks 2 baris + judul dokumen; klik → buka reader.
- Label scope: “Berdasarkan N dokumen pada topik ini”.
- Skeleton 3 kartu; empty state “Belum cukup data untuk analisis tren.”
- Jangan menampilkan data per mahasiswa (backend tidak mengirim).

### 9.9 LibraryIndexModal

- Dipicu tombol “Library Index” di Navbar.
- Isi: search input (debounce 300 ms), list `term` + definisi singkat + nama Source.
- Klik item → tutup modal, navigasi ke reader dokumen sumber dan scroll ke `blockId` (jika dokumen bisa diakses); jika tidak, tampilkan toast “Sumber tidak tersedia”.
- Pagination “Load more”.
- Empty state + error state.
- `role="dialog"`, `aria-modal`, focus trap, Esc menutup.


---

## 10. Reader (Inti Produk)

### 10.1 Alur Data

```
/reader/[id]
  → GET /documents/:id/reader-context
  → simpan di readerStore { document, sentences, sources }
  → render sesuai layout ('split' | 'single')
```

**Aturan keras:**
- **Satu** request. Jangan memanggil detail per Source.
- Jika `code = DOCUMENT_NOT_READY` → tampilkan layar “Masih diproses” + polling status jika author.
- Jika `404` → layar “Dokumen tidak ditemukan” + tombol kembali.
- Jangan simpan response di Zustand global lintas dokumen; bersihkan saat `documentId` berubah.

### 10.2 ReaderState

```ts
interface ReaderState {
  documentId: string | null;
  document: DocumentDetailDto | null;
  sentences: SentenceDto[];
  sources: ReaderSource[];
  layout: 'split' | 'single';
  activeSourceId: string | null;
  activeSentenceId: string | null;
  splitPercent: number;           // 25..75, persist
  loading: boolean;
  error: string | null;
  open(id: string): Promise<void>;
  setLayout(l: 'split' | 'single'): void;
  setActiveSource(id: string): void;
  selectSentence(sentenceId: string): void;
  jumpToBlock(sourceId: string, blockId: string): void;
  correctLink(sentenceId: string, links: LinkInput[]): Promise<void>;
  reset(): void;
}
```

**Persist:** `wrilen_reader_layout`, `wrilen_split_percent` (Zustand `persist`, hanya dua field ini — jangan persist dokumen).

### 10.3 Toolbar

Kiri → kanan:
1. Tombol kembali (`router.back()` dengan fallback `/dashboard`).
2. Judul (truncate) + badge jenis/status.
3. `StarButton`.
4. Tombol **Download** → `DownloadModal`.
5. Tombol **Save** → `AddToSaveListDialog`.
6. Toggle **Single / Split** (segmented kecil).
7. `SourceSelector` (hanya jika Summary punya >1 Source).

Sticky di atas pane; tidak ikut scroll konten.

### 10.4 Split Reader

```tsx
<Group direction="horizontal" autoSaveId="wrilen-split">
  <Panel defaultSize={splitPercent} minSize={25} maxSize={75}>
    <SummaryPane ... />
  </Panel>
  <PanelResizeHandle className="..." />
  <Panel defaultSize={100 - splitPercent} minSize={25} maxSize={75}>
    <SourcePane ... />
  </Panel>
</Group>
```

**Aturan:**
- Clamp 25–75 di kedua pane.
- `onLayout` → simpan `splitPercent` (debounce 200 ms).
- Divider: `role="separator"`, `aria-orientation="vertical"`, `aria-valuenow`, `aria-valuemin=25`, `aria-valuemax=75`, `tabIndex=0`.
- Keyboard: `ArrowLeft/Right` ±2%, `Home` → 25, `End` → 75.
- Di mobile (<768px): split **dimatikan**; default single dengan tab “Summary | Source”.
- Jangan render dua `react-markdown` berat sekaligus di mobile tanpa perlu.

### 10.5 SummaryPane

Render `sentences` urut `orderIndex`:

| `blockType` | Render |
| :--- | :--- |
| `PARAGRAPH` | `<p>` berisi `SentenceSpan` per kalimat (split teks per `.` yang aman, atau simpan 1 kalimat per baris) |
| `HEADING` | `<h2>`/`<h3>` |
| `LIST` | `<ul><li>` |
| `IMAGE` | `<figure>` + `<img loading="lazy">` + `<figcaption>` |
| `TABLE` | GFM table via `MarkdownBlock` |
| `CODE` | `<pre><code>` |

**SentenceSpan:**
- `data-sentence-id`, `onClick` → `selectSentence(id)`.
- Style aktif: `bg-[var(--primary)]/10`, border kiri 2px.
- `role="button"`, `tabIndex=0`, `onKeyDown` Enter/Space.
- `aria-pressed` saat aktif.
- Jangan membungkus seluruh paragraf jadi satu tombol; satu span per kalimat.
- Jika kalimat punya `links.length === 0` → gaya “no-source” (putus-putus) + tooltip “Belum ada rujukan; klik untuk menambahkan” (hanya author).

**Term chip:** teks `[[Term]]` dipecah oleh `lib/markdown/terms.ts` → `<TermChip term="Term" />`.

### 10.6 SourcePane

```tsx
<SourcePane
  source={activeSource}
  highlightBlockId={highlightBlockId}
  onBlockVisible={...}
/>
```

**Render blok:**
- `HEADING` → heading dengan `id={clientBlockId}`.
- `PARAGRAPH` → `<p id={clientBlockId}>`.
- `LIST` → list.
- `IMAGE` → `<figure id={clientBlockId}><img src={assetUrl} alt={caption}/><figcaption>{caption}</figcaption></figure>`.
- `TABLE` → `<div class="overflow-x-auto"><table>` dari GFM; jangan flatten.
- `CODE` → `<pre><code>`.

**Highlight:**
1. `scrollIntoView({ behavior: 'smooth', block: 'center' })`.
2. Tambah class `pulse` 1.2s (ring amber), lalu `ring-primary` tetap sampai kalimat lain diklik.
3. Simpan `highlightBlockId` di reader store.
4. `aria-live="polite"` mengumumkan “Berpindah ke paragraf sumber”.

**Jika `assetUrl` gagal load:** tampilkan placeholder abu-abu + caption + ikon broken image; jangan biarkan layout rusak.

**Jika Source `unavailable`:**
```tsx
<SourceUnavailableBanner reason="rejected" />
```
Teks: “Sumber ini tidak lagi tersedia karena ditolak atau dihapus. Ringkasan tetap dapat dibaca.” Link ke blok dinonaktifkan.

**Jika Source `UNVALIDATED` (data lama):**
Banner amber: “Sumber belum divalidasi dosen. Bacaan tetap ditampilkan, tetapi tidak dapat dijadikan rujukan baru.”

### 10.7 SourceSelector

- Dropdown di toolbar (hanya jika >1 Source).
- Menampilkan judul Source + badge status.
- Source `unavailable` tetap muncul tetapi disabled dengan label “Tidak tersedia”.
- Memilih Source → set `activeSourceId`, reset `highlightBlockId` jika blok tidak ada di Source baru (cari blok terdekat: `isPrimary` link untuk kalimat aktif).
- Perubahan Source **tidak** mengubah posisi scroll Summary.

### 10.8 Single Mode

- Toggle di toolbar.
- Tab `Summary | Source` di bawah toolbar.
- Summary full width, atau Source full width.
- Jika Source-only: tampilkan hint “Klik `[[istilah]]` atau sorot teks untuk definisi AI.”
- Pertahankan `activeSentenceId` & `highlightBlockId` saat berpindah tab.
- Mobile default: single.

### 10.9 TermChip & AiPopover

**TermChip:**
- Teks di dalam `[[...]]` dirender sebagai chip (background tipis, underline putus-putus).
- `role="button"`, `tabIndex=0`, `aria-haspopup="dialog"`.
- Klik → buka `AiPopover` dengan `term`.

**Popover trigger kedua:** seleksi teks 3–45 karakter tanpa newline di pane mana pun → tombol kecil “Define” muncul dekat seleksi (floating). Hindari trigger saat seleksi melewati batas paragraf.

**AiPopover alur:**
1. Buka instan dengan skeleton + `aria-busy`.
2. `GET /ai/search?term=...&documentId=...`.
3. Render hasil:
   - Badge level: `L0` (Library Index), `L1` (Official Tag), `L2` (Mata Kuliah), `L3` (Mata Kuliah lain).
   - Confidence bar (jika ada).
   - Definisi/excerpt (maks 6 baris, scroll dalam).
   - Breadcrumb Source: judul + matkul + tag.
   - Tombol **“Jump to Source”** → set `activeSourceId` + `jumpToBlock`.
   - Tombol **“Use this definition”** → `POST /ai/search/confirm` (L1/L2) → toast “Ditambahkan ke Library Index”.
   - Tombol **“Pick another passage”** → `LinkCorrectionPanel`.
   - Jika `hit=false` dan `canEscalate` → tombol **“Search in another course”** → pilih course (dari hierarki) → `POST /ai/search/other-course` → render hasil L3.
   - Jika `hit=false` dan tidak bisa eskalasi → “Definisi tidak ditemukan” + saran menambah Source.
4. Error: tampilkan pesan dari `code`; jangan tutup popover otomatis.
5. Tutup: Esc, klik luar, tombol X. Kembalikan fokus ke trigger.
6. `role="dialog"`, `aria-modal="false"` (non-blocking), focus trap ringan (Tab di dalam popover).

**Posisi:** anchor ke elemen trigger; clamp ke viewport dengan flip atas/bawah; jangan keluar layar. Gunakan `getBoundingClientRect()` + `ResizeObserver` pada scroll container.

### 10.10 LinkCorrectionPanel

- Muncul dari popover atau dari tombol kecil di samping kalimat aktif (hanya author Summary).
- Daftar blok Source aktif (heading + 80 char pertama), radio pilih satu.
- Tombol “Simpan koreksi” → `PATCH /documents/:id/sentences/:sentenceId/links` dengan `links: [{sourceId, blockId, isPrimary: true}]`.
- Sukses: update store lokal (`links` kalimat), `confidence = 1`, toast “Rujukan diperbarui”, tutup.
- Gagal: toast error, pertahankan pilihan.
- Non-author: panel tidak dirender sama sekali.

### 10.11 DownloadModal

Dua opsi:
1. **Original file** — `GET /documents/:id/download/original` → `{url, filename, expiresAt}` → buka `url` di tab baru atau `<a download>`.
   - Jika `ORIGINAL_NOT_AVAILABLE` → disable dengan tooltip “Dokumen ini tidak memiliki file asli.”
2. **Markdown** — `GET /documents/:id/download/markdown` sebagai blob → `URL.createObjectURL` → unduh `<judul>.md`.
   - Gambar di Markdown memakai URL API; beri catatan “Gambar memerlukan koneksi internet”.
3. **Simpan offline** — tombol ketiga: single dokumen / bundle (Summary + semua Source).
   - Tampilkan estimasi ukuran sebelum menyimpan (`HEAD`/`content-length` aset atau estimasi dari `sizeBytes`).
   - Progress bar per aset.
   - Sukses: toast + link “Lihat Offline”.
   - Jika `navigator.storage.estimate()` menunjukkan sisa < 50 MB → peringatan.

### 10.12 Reader Error & Loading

| Kondisi | UI |
| :--- | :--- |
| Loading | Skeleton 2 pane (judul + 8 baris) |
| `DOCUMENT_NOT_READY` | Kartu “Masih diproses” + progress (jika author) + tombol Refresh |
| `404` | “Dokumen tidak ditemukan” |
| Network error | Banner “Offline/koneksi gagal” + tombol Coba lagi + fallback IndexedDB jika tersedia |
| `FAILED` (author) | Banner + tombol “Tempel Markdown” → form → `PATCH /documents/:id/content` |

### 10.13 Reader A11y

- Dua pane punya `<section aria-label="Ringkasan">` dan `<section aria-label="Sumber">`.
- Divider keyboard-operable (lihat 10.4).
- Fokus terlihat di semua elemen interaktif.
- Jangan gunakan klik-only pada kalimat; sediakan `Enter`/`Space`.
- `aria-live` untuk perpindahan blok dan hasil AI (polite).
- Kontras teks ≥4.5:1 di kedua tema.


---

## 11. Upload

### 11.1 Struktur Halaman

```
/upload
├── RoleNotice (jika mahasiswa & jenis=SOURCE)
├── UploadForm
│   ├── TypeSelector (Summary | Source)
│   ├── SourceCategorySelect (jika Source)
│   ├── Judul
│   ├── HierarchyCascade (4 dropdown)
│   ├── Dropzone (file) ATAU EditorTabs (Markdown)
│   ├── TagInput (document_tags)
│   ├── AiRecommendPanel (jika Summary)
│   └── SubmitBar (ringkasan + tombol)
└── ConversionStatusCard (setelah submit)
```

### 11.2 TypeSelector

- Dua kartu besar: **Summary** (“Rangkuman yang merujuk sumber”) dan **Source** (“Dokumen resmi/usulan”).
- Memilih Source → tampilkan `RoleNotice` untuk mahasiswa:
  > “Source yang Anda unggah akan berstatus **Pending Validation** sampai disetujui dosen. Anda tetap dapat membacanya, tetapi belum bisa dijadikan rujukan.”
- `jenis` **tidak bisa diubah setelah submit**. Sebelum submit masih boleh.

### 11.3 SourceCategorySelect

Wajib untuk Source. Opsi sesuai enum:

| Value | Label |
| :--- | :--- |
| `JURNAL_ILMIAH` | Jurnal Ilmiah |
| `EBOOK_BUKU_TEKS` | E-Book / Buku Teks |
| `MATERI_DOSEN` | Materi Dosen |
| `ARTIKEL_ILMIAH` | Artikel Ilmiah |
| `REGULASI_STANDAR` | Regulasi / Standar |

Jika kosong saat submit → blokir dengan pesan “Pilih kategori sumber.”

### 11.4 HierarchyCascade

Empat `Select` berantai:

1. Fakultas → `GET /faculties`
2. Jurusan → `GET /departments?facultyId=`
3. Mata Kuliah → `GET /courses?departmentId=`
4. Official Tag → `GET /materials?courseId=`

**Aturan:**
- Mengubah level atas → reset semua level di bawahnya.
- Level bawah disabled sampai induk dipilih.
- Jika dosen dan Official Tag yang diinginkan belum ada → tombol “Buat Official Tag” (dosen) → modal `courseId + nama` → `POST /materials` → pilih otomatis.
- Mahasiswa **tidak** melihat tombol buat tag; tampilkan “Hubungi dosen untuk menambah Official Tag.”
- Semua empat wajib; submit diblokir jika kurang.

### 11.5 Dropzone

- Accept: `.pdf,.docx,.md,.txt`.
- Maks 25 MB; validasi ukuran di klien **sebelum** upload (pesan ramah).
- Drag & drop + klik; tampilkan nama file + ukuran + tombol hapus.
- Validasi ekstensi di klien, tetapi **jangan** mengandalkan itu; backend tetap memeriksa magic bytes.
- Jika file dipilih, editor Markdown menjadi opsional (namun tetap bisa menempel teks).
- Preview PDF/DOCX di klien **tidak wajib**; cukup nama file dan ikon.

### 11.6 EditorTabs

Dua tab:
1. **Editor** — `<textarea>` Markdown monospace dengan toolbar minimal: Bold, Italic, Heading, List, Link, Sisipkan Tabel, `[[Term]]`.
2. **Preview Figures** — render `react-markdown` + `remark-gfm`:
   - Gambar placeholder jika belum ada aset (sebelum upload) — tampilkan kotak “Gambar akan muncul setelah diproses”.
   - Tabel GFM dirender penuh; jangan di-flatten.
   - `[[Term]]` menjadi chip (non-klik di preview).

**AiAutoTagButton** di toolbar:
- Klik → `POST /ai/auto-tag` dengan `text` + `documentId` (jika sudah ada).
- Sukses: ganti isi textarea dengan `taggedText`, toast “N istilah ditandai”.
- Jika `terms` kosong: toast “Tidak ada istilah yang cocok di Library Index.”
- Jangan menimpa seleksi user; simpan posisi kursor sedapat mungkin.

### 11.7 AiRecommendPanel (Summary)

- Muncul setelah `judul` + hierarki terisi.
- Request: `GET /ai/recommend?departmentId=&courseId=&q=`.
- Render dua grup dengan judul jelas:

**Grup 1 — “Validated sources” (bisa dipilih)**
- Kartu: judul, kategori, matkul/tag, skor (progress bar), `matchedTerms` chips, badge “Same course”/“Other course”.
- Klik → tambah ke `SelectedSourceList` (pill). Klik lagi → hapus.
- Maks 10 Source terpilih.

**Grup 2 — “Pending lecturer validation” (tidak bisa dipilih)**
- Kartu sama tetapi `disabled`, `aria-disabled="true"`, opacity 60%, label “Menunggu validasi dosen”.
- Klik → toast “Source ini belum divalidasi dan belum bisa dijadikan rujukan.”
- **Jangan** menyembunyikan grup ini; tujuannya transparansi.

**Empty state:**
- Tidak ada validated → “Belum ada Source tervalidasi di program studi ini. Unggah Source terlebih dahulu.”
- Tidak ada unvalidated → sembunyikan grup 2.

**Loading:** skeleton 3 kartu per grup; jangan blokir form.

### 11.8 SelectedSourceList

- Pill per Source: judul pendek + tombol X.
- Jika kosong dan jenis=Summary → submit diblokir dengan pesan inline “Pilih minimal satu Source tervalidasi.”
- Jika ada Source yang kemudian menjadi `REJECTED` (mis. setelah refresh) → tandai merah, minta hapus sebelum submit.

### 11.9 Submit

**Payload `FormData`:**
```
file?               (File)
jenis               SUMMARY | SOURCE
kategoriSource?     enum (wajib jika SOURCE)
judul               string
contentMarkdown?    string (jika tanpa file)
facultyId departmentId courseId materialId
tags?               "a,b,c"
sourceIds?          JSON.stringify([...])  (Summary)
```

**Perilaku:**
1. Validasi klien (zod) → tampilkan error per field.
2. Disable tombol + progress upload (`XMLHttpRequest`/`fetch` tanpa progress → gunakan `xhr` untuk progress bar).
3. Jika response `202` (file) → tampilkan `ConversionStatusCard` + polling.
4. Jika `201` (tanpa file) → redirect ke `/reader/[id]`.
5. Error → tampilkan `ErrorBox` dari `code`, jangan reset form.
6. Jangan mengizinkan submit ganda; gunakan flag `submitting`.

### 11.10 ConversionStatusCard

- Polling `GET /documents/:id/status` setiap **1750 ms** (1.5–2 s), berhenti saat `READY`/`FAILED`.
- Tampilkan stepper: `PENDING → EXTRACTING → EMBEDDING → READY`.
- Progress bar jika `progress != null`; jika null → indeterminate.
- `jobState` ditampilkan kecil (debug).
- `READY` → tombol “Buka Dokumen” + “Lihat di Dashboard”.
- `FAILED` → pesan `error` + tombol **“Tempel Markdown manual”** → textarea → `PATCH /documents/:id/content` → polling ulang.
- Hentikan polling saat komponen unmount atau tab hidden (`visibilitychange`) lalu lanjut saat terlihat.
- Backoff jika gagal network: 2s → 4s → 8s (maks 15s).

### 11.11 Upload A11y & UX

- Dropzone bisa dioperasikan keyboard (`Enter`/`Space` membuka file picker).
- Semua field punya label; error `aria-describedby`.
- Progress bar `role="progressbar"` + `aria-valuenow`.
- Jangan menghilangkan data form saat ada error server.

---

## 12. Approval (Dosen)

### 12.1 Halaman `/approval`

**Dosen:**
- `GET /approval/queue?page=&limit=10` (FIFO).
- Kartu: judul, kategori, author, hierarki, tanggal, excerpt 3 baris, tombol **Preview** (buka reader Source), **Approve**, **Reject**.
- Approve → `ConfirmDialog` ringkas → `POST /approval/:id/approve` → hapus kartu dari list + toast + update badge sidebar.
- Reject → `RejectDialog` dengan textarea alasan (wajib 5–500 char) → `POST /approval/:id/reject`.
- Jika `VALIDATION_ALREADY_DONE` → hapus kartu + toast “Sudah diproses.”
- Jangan optimistic-remove sebelum server sukses (approval bukan aksi kosmetik).

**Mahasiswa:**
- Endpoint berbeda: `GET /documents?jenis=SOURCE&status=UNVALIDATED` (hanya milik sendiri; jika backend belum memfilter author, **jangan** tampilkan tombol aksi apa pun).
- Judul halaman: “Pengajuan Saya”.
- Kartu read-only dengan label “Menunggu validasi dosen”.
- Tidak ada tombol approve/reject di DOM (bukan hanya disabled).

### 12.2 Badge Sidebar

- Angka dari `total` queue; refresh saat halaman dibuka dan setelah approve/reject.
- Jangan polling terus-menerus; refresh manual + saat navigasi.

---

## 13. Save List

### 13.1 Halaman `/savelist`

- Grid kartu dokumen tersimpan.
- Search lokal (judul) + filter tag pribadi.
- Setiap kartu: judul, jenis/status badge, hierarki, tag pribadi (chips), tombol buka, tombol hapus.
- Empty state + CTA “Jelajahi repositori”.

### 13.2 PersonalTagManager

- List tag + jumlah item.
- Buat tag: input + Enter → `POST /save-list/tags`.
- Hapus: konfirmasi → `DELETE /save-list/tags/:tagId` (assignment ikut terhapus).
- Nama tag lowercase, maks 50 char, unik per user (server menolak duplikat → tampilkan pesan).

### 13.3 AddToSaveListDialog

- Dari kartu dashboard atau reader.
- Checkbox dokumen (jika dipanggil tanpa `documentId`).
- Pilih tag yang ada (multi) + buat baru inline.
- Simpan → `POST /save-list` lalu `POST /save-list/:documentId/tags`.
- Idempoten: jika sudah tersimpan, tampilkan “Sudah ada di Save List” dan tetap izinkan ubah tag.

---

## 14. Offline

### 14.1 Skema IndexedDB (`lib/offline/db.ts`)

```ts
interface WrilenDB extends DBSchema {
  documents: { key: string; value: StoredDocument };      // reader-context + metadata
  assets:    { key: string; value: StoredAsset };         // Blob per URL
  bundles:   { key: string; value: StoredBundle };        // summaryId + sourceIds
  meta:      { key: string; value: { savedAt: string; bytes: number } };
}
```

`StoredDocument` = `ReaderContextDto` + `savedAt`. **Jangan** simpan token/user.

### 14.2 Simpan

- Single: ambil `reader-context`, lalu semua `assetUrl` → `fetch` → `blob` → simpan.
- Bundle: Summary + semua Source di `sources[]`; satu transaksi per dokumen; jika satu aset gagal, catat `partial: true` dan tetap simpan teks.
- Batas: 200 MB total; jika lewat → tolak dengan pesan.
- Progress: `(aset selesai / total aset)`.

### 14.3 Baca

- Saat membuka reader: coba network dulu (timeout 3 s); jika gagal/offline → baca IndexedDB.
- Gambar: `URL.createObjectURL(blob)`; revoke saat unmount.
- Banner “Salinan offline” + tanggal simpan.
- Jika dokumen di server kini `REJECTED` (terdeteksi saat online) → label “Mungkin sudah kedaluwarsa”; **jangan** hapus otomatis.
- Jika `assetUrl` tidak ada di cache → placeholder.

### 14.4 Halaman `/offline`

- `navigator.storage.estimate()` → “Terpakai X MB dari Y MB”.
- Daftar dokumen tersimpan: judul, ukuran, tanggal, tombol buka/hapus.
- Hapus satu / hapus semua (konfirmasi).
- Tombol “Muat ulang dari server” untuk memperbarui salinan.
- Empty state: “Belum ada dokumen offline.”

### 14.5 Deteksi Online

`useOnlineStatus()`:
- `navigator.onLine` + `online`/`offline` events.
- Banner tipis di atas app saat offline: “Anda offline — menampilkan salinan tersimpan.”
- Jangan memblokir navigasi; halaman yang butuh network menampilkan error yang jelas.


---

## 15. Report & Moderasi (Dosen)

### 15.1 ReportDialog (semua user)

- Dipicu dari reader (`⋯` → “Laporkan”).
- Field: alasan (radio: Hak Cipta / Penyalahgunaan / Spam / Lainnya), detail opsional (maks 500 char).
- `POST /reports` dengan body `{ documentId, reason, details? }` (satu-satunya endpoint pelaporan di master).
- Sukses: toast “Laporan terkirim. Terima kasih.” Tutup dialog.
- Duplikat (`REPORT_DUPLICATE`): “Anda sudah melaporkan dokumen ini.”
- Jangan menampilkan laporan ke mahasiswa lain.

### 15.2 `/reports` (Dosen)

- Tabel: tanggal, dokumen, pelapor (boleh disamarkan), alasan, status, aksi.
- Filter status (`OPEN` default).
- Aksi:
  - **Review** → `POST /reports/:id/resolve {action:"REVIEWED"}` → status berubah, dokumen tetap.
  - **Remove** → konfirmasi tegas → `{action:"REMOVED"}` → dokumen disembunyikan; baris berubah status.
- Setelah remove: dokumen hilang dari dashboard/leaderboard/trend; beri tahu bahwa author masih bisa melihatnya (jika backend mengizinkan).
- Empty state + error state.

---

## 16. Dark Mode, Animasi, dan Detail Visual

### 16.1 Prinsip

- **Zero flicker**: theme script inline (lihat §8.1).
- `darkMode: 'class'` di Tailwind; semua warna lewat variabel CSS.
- Transisi warna 150 ms; **jangan** mentransisikan `height`/`width` pane (bikin berat).

### 16.2 Animasi

| Elemen | Animasi |
| :--- | :--- |
| Segmented switcher | pill `transform` 200 ms ease-out |
| Toast | slide-up + fade 150 ms |
| Modal | fade + scale 0.98→1, 150 ms |
| Highlight blok Source | pulse ring 1.2 s, lalu tint tetap |
| Skeleton | shimmer 1.5 s loop |
| Drawer (mobile) | translateX 250 ms |

Hormati `prefers-reduced-motion: reduce` → matikan semua animasi non-esensial.

### 16.3 Densitas & Tipografi

- Body 16px, line-height 1.65 untuk teks bacaan.
- Markdown reader maks-lebar 72ch agar nyaman.
- Judul pane sticky dengan backdrop blur tipis (opsional; pastikan kontras).
- Tabel: `overflow-x-auto` + border tipis; header sticky opsional.
- Gambar: `max-w-full h-auto rounded`; jangan crop.

### 16.4 Responsif

| Breakpoint | Perubahan |
| :--- | :--- |
| `<640` | 1 kolom; toolbar ikon saja; filter bottom sheet; reader single |
| `640–1023` | grid 2 kolom; tree drawer; leaderboard di bawah |
| `1024–1279` | grid 3 kolom; tree tetap drawer |
| `≥1280` | 3 kolom penuh; tree sidebar |

---

## 17. Aksesibilitas (Checklist Wajib)

- [ ] Semua gambar punya `alt` (dari `caption`; jika kosong, `alt=""` dekoratif).
- [ ] Semua tombol ikon punya `aria-label`.
- [ ] Fokus terlihat (ring 2px) di light & dark.
- [ ] Tidak ada `div onClick` tanpa `role`/`tabIndex`/keyboard handler.
- [ ] Divider reader: `role="separator"` + `aria-valuenow/min/max` + keyboard.
- [ ] Modal/popover: focus trap, Esc, kembalikan fokus.
- [ ] Toast: `aria-live="polite"`; error: `assertive`.
- [ ] Form: label eksplisit, `aria-invalid`, `aria-describedby`.
- [ ] Tabel: `<caption>` (judul tabel) atau `aria-label`.
- [ ] Heading hierarkis (tidak melompat h2 → h4).
- [ ] Status tidak hanya warna (selalu ada teks/ikon).
- [ ] Kontras ≥4.5:1 teks normal, ≥3:1 teks besar.
- [ ] `lang="id"` di `<html>`; istilah asing dibiarkan.
- [ ] Zoom 200% tidak memotong konten.
- [ ] `prefers-reduced-motion` dihormati.

---

## 18. Performa

| Target | Cara |
| :--- | :--- |
| Reader first paint ≤300 ms (cache) | `reader-context` tunggal; skeleton instan; tidak ada fetch berantai |
| Dashboard interaktif ≤1.5 s | tree di-cache; grid dimuat setelah tree |
| Bundle awal ≤200 KB gzip | dynamic import untuk reader, chart/trend, modal berat |
| Gambar | `loading="lazy"`, `decoding="async"`, ukuran intrinsik |
| Markdown besar | render per blok; `useMemo` untuk parse `[[term]]` |
| Polling | 1.75 s, berhenti saat `READY/FAILED`/hidden tab |
| Search | debounce 300 ms; abort request sebelumnya |

**Aturan:**
- Jangan memuat `react-markdown` di halaman login/dashboard awal.
- `dynamic(() => import(...), { ssr: false })` untuk komponen reader berat jika perlu.
- Jangan menyimpan seluruh daftar dokumen di Zustand; simpan per halaman.

---

## 19. Testing Frontend

### 19.1 Unit (Vitest)

| Target | Kasus |
| :--- | :--- |
| `lib/markdown/terms.ts` | parse `[[Term]]`, nested bracket, escape |
| `lib/api/errors.ts` | peta code → pesan, fallback |
| `lib/offline/bundle.ts` | simpan/baca, aset gagal sebagian |
| `usePolling` | berhenti saat READY, backoff saat error |
| `SentenceSpan` | klik & keyboard memanggil handler |

### 19.2 E2E (Playwright)

Alur wajib:

1. **Login** mahasiswa → dashboard tampil.
2. **Filter** Source + validation=validated → hanya `APPROVED`.
3. **Buka Summary** → split reader tampil; klik kalimat → blok Source ter-highlight (assert `data-block-id` aktif).
4. **Term chip** → popover muncul → “Jump to Source” mengganti Source.
5. **Upload Summary** → pilih Source validated → submit → status `READY` → reader terbuka.
6. **Upload Source** (mahasiswa) → status `UNVALIDATED`; picker Summary **tidak** menampilkan Source itu.
7. **Login dosen** → approve → Source muncul sebagai validated (setelah refresh).
8. **Save list** → tambah tag → filter tag.
9. **Offline** → simpan bundle → `context.setOffline(true)` → buka reader → gambar tampil (blob URL).
10. **Dark mode** → reload → tidak ada flash (screenshot awal sama dengan akhir).
11. **Approval mahasiswa** → tidak ada tombol approve/reject di DOM.

### 19.3 A11y

- `@axe-core/playwright` pada: login, dashboard, reader split, upload, modal library index.
- Keyboard-only: tab ke divider, arrow mengubah lebar, Esc menutup popover.

### 19.4 Visual

- Snapshot light/dark untuk dashboard, reader, upload.
- Split 25/75, 50/50.
- Mobile 390×844.

---

## 20. Urutan Implementasi & Checklist Frontend

### 20.1 Hari 1: Fondasi

- [ ] Scaffold Next.js 15 + Tailwind v4 + TypeScript strict.
- [ ] `globals.css` token warna + dark mode.
- [ ] Theme script inline + toggle.
- [ ] `packages/shared` terhubung (workspace).
- [ ] `lib/api/client.ts` + error map.
- [ ] `AppShell`, `Sidebar`, `Navbar`, `Toast`, `ModalHost`.
- [ ] Login + auth store + guard route.

### 20.2 Hari 2: Dashboard

- [ ] `DirectoryTree` + breadcrumb.
- [ ] `SegmentedSwitcher`, `FilterBar`, `ValidationFilter`, `TagFilter`, `SortSelect`.
- [ ] `DocumentGrid` + `DocumentCard` + `StarButton`.
- [ ] Pagination “Load more”.
- [ ] URL query sync.
- [ ] Empty/error/loading state.

### 20.3 Hari 3: Reader dasar

- [ ] Fetch `reader-context`.
- [ ] `SplitReader` + resizer (keyboard, persist).
- [ ] `SummaryPane` + `SentenceSpan`.
- [ ] `SourcePane` + highlight + `SourceSelector`.
- [ ] Single mode + mobile tab.

### 20.4 Hari 4: Reader lanjutan

- [ ] `TermChip` + `AiPopover` (L0–L3, eskalasi).
- [ ] `LinkCorrectionPanel` (author).
- [ ] `DownloadModal` (original, markdown, offline).
- [ ] Banner unavailable/unvalidated.
- [ ] Error/loading/FAILED fallback.

### 20.5 Hari 5: Upload

- [ ] `TypeSelector`, `SourceCategorySelect`, `HierarchyCascade`.
- [ ] `Dropzone` + validasi klien.
- [ ] `EditorTabs` + `PreviewFigures` + `AiAutoTagButton`.
- [ ] `AiRecommendPanel` dua grup.
- [ ] Submit + progress + `ConversionStatusCard` polling.
- [ ] Fallback paste Markdown.

### 20.6 Hari 6: Fitur sekunder

- [ ] `ApprovalQueue` (dosen) + read-only mahasiswa.
- [ ] `SaveListGrid` + `PersonalTagManager` + dialog.
- [ ] `LibraryIndexModal`.
- [ ] `TrendPanel` (flag).
- [ ] `ReportDialog` + `/reports` (dosen).

### 20.7 Hari 7: Offline + A11y + Polish

- [ ] IndexedDB schema + simpan single/bundle.
- [ ] Halaman `/offline` + storage stats.
- [ ] Fallback offline di reader.
- [ ] Axe scan + perbaikan.
- [ ] Reduced motion.
- [ ] Empty/error state semua halaman.
- [ ] E2E lengkap.

### 20.8 Hari 8: Stabilisasi

- [ ] `next build` + `tsc --noEmit` + ESLint hijau.
- [ ] Lighthouse mobile ≥85 performance, ≥95 a11y.
- [ ] Uji 3 viewport.
- [ ] Hapus dead code & console.
- [ ] Cek semua teks bahasa konsisten (ID).

---

## 21. Definition of Done Frontend

### 21.1 Build & Kualitas

```bash
pnpm --filter web lint
pnpm --filter web exec tsc --noEmit
pnpm --filter web build
pnpm --filter web test
pnpm --filter web exec playwright test
```

### 21.2 Bukti Fungsional

| # | Bukti |
| :--- | :--- |
| 1 | Login mahasiswa & dosen; role tidak bisa diganti di app |
| 2 | Dark mode tanpa flash saat reload |
| 3 | Tree 4 level memfilter grid, leaderboard, trend |
| 4 | Segmented Summary/Source + filter validation berfungsi |
| 5 | Reader split 25–75, keyboard, persist setelah reload |
| 6 | Klik kalimat → Source scroll + highlight |
| 7 | Multi-source selector mengganti pane kanan tanpa reload halaman |
| 8 | Gambar + tabel Source tampil pada posisi benar |
| 9 | `[[Term]]` → popover L0–L3; “Use this definition” menambah library index |
| 10 | Koreksi link hanya untuk author; berhasil & toast |
| 11 | Upload dengan file → status stepper → READY → reader |
| 12 | Upload tanpa file → langsung READY |
| 13 | Recommend panel: validated selectable, unvalidated disabled |
| 14 | Summary tanpa Source → submit diblokir |
| 15 | Approval dosen bekerja; mahasiswa read-only tanpa tombol |
| 16 | Star optimistic + rollback saat gagal |
| 17 | Save list + tag pribadi |
| 18 | Offline bundle: gambar tetap tampil tanpa network |
| 19 | Download original & Markdown |
| 20 | Report terkirim; dosen bisa review/remove |
| 21 | Semua error memakai pesan dari `code` |
| 22 | Axe: 0 critical/serious di 5 halaman utama |

### 21.3 Larangan

- Jangan `fetch` langsung di komponen.
- Jangan mendefinisikan ulang tipe dari `packages/shared`.
- Jangan menyimpan token di `localStorage`.
- Jangan render `dangerouslySetInnerHTML` untuk Markdown user.
- Jangan menyembunyikan Source `UNVALIDATED` dari daftar.
- Jangan membuat status/aturan bisnis baru di klien.
- Jangan menambah endpoint yang tidak ada di master §6.8.

---

## 22. Ringkasan Kebutuhan Frontend ke Backend (Ceklis)

Jika salah satu belum ada, frontend **tidak bisa** menyelesaikan fitur terkait. Gunakan daftar ini saat sinkronisasi.

| # | Kebutuhan | Dipakai di |
| :--- | :--- | :--- |
| 1 | `reader-context` lengkap (Summary + sentences + Source blocks + `assetUrl`) | Reader |
| 2 | `status` dengan `conversionStatus`, `progress`, `error`, `jobState` | Upload |
| 3 | `assets/:assetId` 302 tanpa header tambahan di `<img>` | Reader, Offline |
| 4 | `download/original` + `download/markdown` | Download modal |
| 5 | `PATCH /documents/:id/content` untuk FAILED | Upload fallback |
| 6 | `PATCH .../links` | Koreksi link |
| 7 | `/ai/search` + `/ai/search/other-course` + `/ai/search/confirm` | Popover |
| 8 | `/ai/recommend` dua grup | Upload |
| 9 | `/ai/auto-tag` | Editor |
| 10 | `/library-index` browse | Modal |
| 11 | `/trends` | Dashboard |
| 12 | `/leaderboards?scope=general\|context` | Dashboard |
| 13 | `/save-list` + `/save-list/tags` | Save list |
| 14 | `/reports` GET/resolve | Moderasi |
| 15 | `includeHidden`/`includeRejected` untuk author/dosen | Reader error state |
| 16 | Error `code` stabil (lihat master §8.3) | Semua form |
| 17 | `starred` pada `DocumentCardDto` saat login | Dashboard |

### 22.1 Yang Frontend Janjikan ke Backend

1. Selalu mengirim `sourceIds` sebagai JSON array string di `FormData`.
2. Tidak mengirim `jenis` yang berbeda setelah create.
3. Tidak memanggil endpoint dosen sebagai mahasiswa (guard UI + backend).
4. Menangani `409/422` dengan pesan spesifik, bukan “terjadi kesalahan”.
5. Polling berhenti saat `READY/FAILED` (tidak membebani server).
6. Tidak meminta `reader-context` berulang saat hanya berpindah Source (sudah ada di response).
7. Tidak menyimpan `rawMarkdown` yang belum disanitasi ke DOM sebagai HTML.
8. Menggunakan `assetUrl` apa adanya, tidak menambahkan query acak.
9. Menghormati `expiresAt` presigned (tidak menyimpan URL lama).
10. Melaporkan bug kontrak ke Backend, bukan menambal di klien.

---

## 23. Risiko Frontend & Mitigasi

| Risiko | Dampak | Mitigasi |
| :--- | :--- | :--- |
| `reader-context` terlalu besar | Render lambat | Virtualisasi blok jika >300; skeleton; lazy image |
| Markdown user berisi HTML berbahaya | XSS | `rehype-sanitize` + larangan `dangerouslySetInnerHTML` |
| Split reader tidak nyaman di mobile | UX buruk | Single mode default <768px + tab |
| Polling menumpuk | Beban server | Stop saat READY/FAILED/hidden; backoff |
| IndexedDB penuh | Offline gagal | Cek `estimate()`, batas 200 MB, hapus per item |
| Presigned kedaluwarsa saat offline | Gambar rusak | Simpan Blob, bukan URL |
| Duplikasi tipe | Bug kontrak | Semua tipe dari `packages/shared` |
| Flash dark mode | UX buruk | Script inline + `suppressHydrationWarning` |
| Popover keluar layar | Tidak terbaca | Clamp + flip + ResizeObserver |
| Gambar hilang saat konversi | Kehilangan makna | Backend wajib preservasi; frontend placeholder + caption |

---

## 24. Sinkronisasi dengan Master

Dokumen ini **turunan**. Jika master berubah:

1. Perbarui master §7/§8 lebih dulu.
2. Perbarui `packages/shared`.
3. Perbarui dokumen ini pada bagian yang terdampak.
4. Perbarui `plan_wrilen_v3_backend.md` jika kontrak berubah.
5. Jalankan ulang E2E + contract test.

**Konflik:** master menang. Jangan mengimplementasikan perilaku yang hanya ada di dokumen turunan.

---

*Dokumen ini melengkapi `plan_wrilen_v3.md`. Backend, Worker, dan Frontend harus sepakat pada master §6.8 dan §8 sebelum menulis kode.*
