# WRILEN — PRD & Spesifikasi Teknis v3
**Smart Academic Repository & Split-Screen Reader**
**Untuk: Backend Agent, Worker Agent, Frontend Agent**

> **Cara membaca:** Dokumen ini adalah **satu-satunya kontrak** antara Backend, Worker, dan Frontend. Setiap agent hanya boleh mengubah kode dalam cakupan tanggung jawabnya. Perubahan nama tabel, kolom, enum, endpoint, atau bentuk response **wajib** memperbarui Bagian 8 dan disetujui ulang.
>
> **Status:** v3 — menutup gap audit v2 (status Summary, model block/asset in-place, endpoint yang hilang, kontradiksi AI recommendation, keamanan, seed, testing).
>
> **Dokumen turunan (detail implementasi):**
> - Backend: `plan_wrilen_v3_backend.md` — API, database, worker, ingestion, AI, keamanan.
> - Frontend: `plan_wrilen_v3_frontend.md` — Next.js, state, reader, upload, offline, a11y.
>
> Jika terjadi konflik, **dokumen ini (master) yang menang**; dokumen turunan wajib diperbarui agar sinkron.

---

## 0. Changelog v2 → v3

| # | Perubahan | Alasan |
| :--- | :--- | :--- |
| 1 | `doc_status` + `PUBLISHED`; CHECK memisahkan status Summary vs Source | v2 membuat Summary berstatus `UNVALIDATED`, melanggar aturan “Summary tidak punya status validasi” |
| 2 | `source_blocks`, `document_assets`, kolom original file & `conversion_status` | v2 hanya menyimpan teks; gambar/tabel Source hilang |
| 3 | `documents.material_id` NOT NULL + FK hierarki lengkap | Official Tag wajib (PDF §3.1/F-01/F-03) |
| 4 | HNSW index pada embedding | v2 tanpa index; L1/L2 dan rekomendasi lambat |
| 5 | `library_index_terms` di-scope per course + confidence/hit_count/upsert | `term UNIQUE` global salah untuk multi-course |
| 6 | Endpoint baru: reader-context, status, download, leaderboard, library-index, auto-tag, trends, refresh, relink, report | Fitur HTML V3 dan PDF §3.3/§6.4 belum punya kontrak |
| 7 | AI recommendation dua grup: validated selectable, unvalidated disabled | Menghilangkan kontradiksi v2 §7.7 |
| 8 | `document_tags` dipisah dari personal tags | Upload punya “Additional Tags”; v2 tidak punya tabelnya |
| 9 | `audit_logs`, `content_reports`, `refresh_tokens`, `ingestion_jobs` | Akuntabilitas approval, takedown, rotasi token, status job |
| 10 | Spesifikasi frontend lengkap: single/split, multi-source, preview, filter validasi, download modal, library index, trend, auto-tag | Fitur HTML V3 sebelumnya tidak dispesifikasikan |

---

## 1. Arah Proyek

Wrilen adalah repositori akademik berbasis mata kuliah yang menghubungkan **Summary** (rangkuman mahasiswa/senior) dengan **Source** (dokumen rujukan resmi yang divalidasi dosen). Setiap kalimat Summary dapat dilacak ke blok paragraf/gambar/tabel Source melalui split-screen reader.

**Visi:** Setiap rangkuman mahasiswa selalu terhubung ke sumber resmi yang akurat, tervalidasi, dan dapat diverifikasi real-time.

**Prinsip produk:**
1. Summary **bukan** Source dan tidak pernah bisa menjadi Source.
2. Hanya Source yang divalidasi dosen yang boleh dirujuk Summary.
3. Dokumen asli tidak diubah: gambar dan tabel dipertahankan pada posisi aslinya.
4. Validasi dosen terbatas pada Source; dosen tidak mengedit/menghapus Summary.
5. Role dipilih saat login dan tidak bisa diganti dalam sesi.

---

## 2. Fokus Utama

| Fokus | Deskripsi |
| :--- | :--- |
| Integritas Sumber | Summary wajib merujuk ≥1 Source `APPROVED`; Summary tidak bisa menjadi Source |
| Validasi Dosen | Dosen hanya approve/reject Source usulan mahasiswa; Source dosen otomatis `APPROVED` |
| Hierarki 4 Tingkat | Fakultas → Jurusan → Mata Kuliah → Official Tag; Official Tag wajib dan hanya dibuat dosen |
| Preservasi Aset | Gambar/foto/diagram diekstrak utuh ke object storage dan dipasang kembali di posisi teks asli; tabel menjadi GFM table |
| Split-Screen Reader | Summary kiri, Source kanan; resizable 25–75%; klik kalimat → scroll + highlight blok Source |
| AI Cascading Search | L0 Library Index → L1 Official Tag sama → L2 Mata Kuliah sama → L3 pilih mata kuliah lain |
| Dual Leaderboard | General (seluruh repositori) dan Contextual (mata kuliah/topik aktif) |
| Save List & Offline | Tag pribadi, tanpa voting; bundel Summary + Source + gambar ke IndexedDB |
| Transparansi & Keamanan | Audit log, report/takedown, sanitasi Markdown, RBAC, token rotation |

---

## 3. Tujuan Produk

1. **100% Summary** yang dipublikasikan merujuk minimal 1 Source `APPROVED`.
2. **Validasi < 48 jam** rata-rata untuk Source usulan mahasiswa.
3. **Pembaca terstruktur**: verifikasi kalimat ke blok Source tanpa pindah halaman.
4. **Zero theme flicker** pada dark/light mode.
5. **Offline andal**: dokumen/bundel tersimpan dapat dibuka tanpa internet.
6. **Akurasi linking terukur**: Top-1/Top-3 diuji dengan 30 pasangan berlabel.

---

## 4. Strategi Branching Git

```
main (produksi, stabil)
  ↑
dev (integrasi)
  ↑
backend        frontend        worker
```

**Alur wajib:**
1. Selalu mulai dari `dev`: `git checkout dev && git pull origin dev`.
2. Buat/aktifkan cabang sesuai tugas: `backend`, `frontend`, atau `worker`.
3. Commit kecil dengan pesan `feat:`, `fix:`, `docs:`, `refactor:`.
4. Push ke cabang masing-masing; **jangan** push langsung ke `main`/`dev`.
5. Pull Request ke `dev`; review + test lulus baru merge. Rilis `dev` → `main`.

**Batasan agent:** jangan merge, force-push, atau mengubah `main`/`dev` tanpa instruksi eksplisit user.

---

## 5. Petunjuk Umum untuk Semua Agent

- Baca Bagian 4, 6.8 (Kontrak API), dan 8 sebelum menulis kode.
- **Backend Agent:** `apps/api/`, `apps/worker/`, `prisma/`, migrasi, konfigurasi server.
- **Frontend Agent:** `apps/web/`, komponen, halaman, state klien.
- **Shared:** `packages/shared/` hanya boleh diubah jika disepakati kedua agent.
- Dilarang mengubah nama tabel/kolom/enum/endpoint tanpa memperbarui Bagian 8.
- TypeScript **strict mode** di semua paket.
- Semua tanggal API memakai ISO 8601 UTC; ID memakai string.
- Tidak ada secret di kode; gunakan `.env`.
- Komentar kode: Bahasa Indonesia atau Inggris, konsisten per file.
- Setiap endpoint baru wajib masuk OpenAPI/Swagger dan punya test.

---

## 6. Spesifikasi Backend

### 6.1 Stack

| Komponen | Teknologi | Versi | Fungsi |
| :--- | :--- | :--- | :--- |
| Bahasa | TypeScript (strict) | 5.x | API, worker, frontend |
| Runtime | Node.js | 22 LTS | API & worker |
| Framework API | NestJS | 11.x | Modules, controllers, guards, DTO validation |
| Framework Worker | NestJS standalone + BullMQ | 11.x | Job ingestion di proses terpisah |
| ORM | Prisma | 6.x | Type-safe query & migrasi |
| Database | PostgreSQL | 16+ | Relasional + audit |
| Vector | pgvector | 0.7+ | Embedding 768-dim, HNSW |
| Cache/Queue | Redis + BullMQ | Redis 7 | Queue, cache AI, rate limit |
| Object Storage | MinIO (dev) / S3 (prod) | S3 API | File asli & gambar ekstrak |
| Auth | `@nestjs/passport` + `@nestjs/jwt` | — | Access/refresh token, role claim |
| Validation | `class-validator` + `class-transformer` | — | DTO |
| DOCX | Mammoth | 1.8+ | DOCX → HTML/Markdown + `convertImage` |
| PDF | `pdfjs-dist` + `pdf-lib` | 4.x | Teks, koordinat, image XObject |
| Markdown | `unified` + `remark` + `rehype` | — | Normalisasi, sanitasi, `[[term]]` |
| Sanitasi | `isomorphic-dompurify` | — | Cegah XSS |
| S3 Client | `@aws-sdk/client-s3` | — | Upload/presign |
| Testing | Jest + Supertest + Testcontainers | — | Unit/integration |
| Container | Docker + Docker Compose | — | API, worker, DB, Redis, MinIO |

### 6.2 Struktur Monorepo

```
wrilen/
├── apps/
│   ├── api/
│   │   ├── src/
│   │   │   ├── auth/            # login, refresh, logout, guards
│   │   │   ├── users/
│   │   │   ├── hierarchy/       # faculties, departments, courses, materials
│   │   │   ├── documents/       # CRUD, upload, reader-context, status, download
│   │   │   ├── approval/        # queue, approve, reject, audit
│   │   │   ├── ai/              # search cascade, recommend, auto-tag, trends
│   │   │   ├── library-index/   # Level 0 CRUD/browse/upsert
│   │   │   ├── stars/           # star + leaderboard
│   │   │   ├── save-list/       # save list + personal tags
│   │   │   ├── assets/          # presigned/redirect asset
│   │   │   ├── reports/         # report/takedown
│   │   │   ├── health/
│   │   │   └── common/          # DTO, filters, interceptors, pagination
│   │   └── test/
│   └── worker/
│       ├── src/
│       │   ├── ingestion/       # docx, pdf, md, txt → blocks
│       │   ├── assets/          # upload gambar ke S3
│       │   ├── embedding/       # batch embedding
│       │   ├── linking/         # sentence → block links
│       │   └── queue/           # BullMQ consumer & retry
│       └── test/fixtures/       # .docx/.pdf dengan gambar + tabel
├── apps/web/                    # Next.js 15
├── packages/shared/             # enum, DTO, tipe, konstanta
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts
├── docker-compose.yml
├── pnpm-workspace.yaml
└── .env.example
```

### 6.3 Model Status (WAJIB)

```
SUMMARY:  → PUBLISHED            (tidak ada status validasi)
SOURCE:   UNVALIDATED → APPROVED
                     ↘ REJECTED
```

- Summary **tidak memiliki** `UNVALIDATED/APPROVED/REJECTED`.
- Source dosen: langsung `APPROVED`.
- Source mahasiswa: `UNVALIDATED` sampai dosen approve/reject.
- `REJECTED` tidak tampil di repositori publik dan tidak bisa dirujuk.
- `UNVALIDATED` tetap bisa dibaca untuk belajar, tetapi **tidak bisa** dirujuk Summary.

### 6.4 Skema Database (DDL Lengkap)

> Backend Agent wajib membuat migrasi Prisma yang menghasilkan skema di bawah. Nama kolom DB `snake_case`; nama field API `camelCase` (dipetakan Prisma).
>
> **Catatan Prisma:** kolom `vector(768)`, `tsvector` generated, partial/expression index, dan CHECK constraint dibuat melalui **raw SQL migration**. Di `schema.prisma`, gunakan `Unsupported("vector(768)")` / `Unsupported("tsvector")` dan jangan biarkan `prisma db push` menghapusnya.

```sql
-- ============================================================
-- EXTENSIONS
-- ============================================================
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
CREATE EXTENSION IF NOT EXISTS "vector";
CREATE EXTENSION IF NOT EXISTS "pg_trgm";

-- ============================================================
-- ENUMS
-- ============================================================
CREATE TYPE user_role AS ENUM ('MAHASISWA', 'DOSEN');

CREATE TYPE doc_type AS ENUM ('SUMMARY', 'SOURCE');

CREATE TYPE doc_status AS ENUM ('PUBLISHED', 'UNVALIDATED', 'APPROVED', 'REJECTED');

CREATE TYPE source_category AS ENUM (
  'JURNAL_ILMIAH',
  'EBOOK_BUKU_TEKS',
  'MATERI_DOSEN',
  'ARTIKEL_ILMIAH',
  'REGULASI_STANDAR'
);

CREATE TYPE conversion_status AS ENUM ('PENDING', 'EXTRACTING', 'EMBEDDING', 'READY', 'FAILED');

CREATE TYPE block_type AS ENUM ('HEADING', 'PARAGRAPH', 'LIST', 'IMAGE', 'TABLE', 'CODE');

CREATE TYPE report_reason AS ENUM ('COPYRIGHT', 'ABUSE', 'SPAM', 'OTHER');

CREATE TYPE report_status AS ENUM ('OPEN', 'REVIEWED', 'REMOVED');

-- ============================================================
-- USERS & HIERARCHY
-- ============================================================
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  nim_nidn VARCHAR(30) NOT NULL UNIQUE,
  nama VARCHAR(150) NOT NULL,
  email VARCHAR(255) UNIQUE,
  role user_role NOT NULL,
  password_hash VARCHAR(255),          -- nullable: demo login / SSO
  faculty_id VARCHAR(20),
  department_id VARCHAR(20),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE faculties (
  id VARCHAR(20) PRIMARY KEY,
  nama VARCHAR(150) NOT NULL
);

CREATE TABLE departments (
  id VARCHAR(20) PRIMARY KEY,
  faculty_id VARCHAR(20) NOT NULL REFERENCES faculties(id) ON DELETE RESTRICT,
  nama VARCHAR(150) NOT NULL
);

CREATE TABLE courses (
  id VARCHAR(20) PRIMARY KEY,
  department_id VARCHAR(20) NOT NULL REFERENCES departments(id) ON DELETE RESTRICT,
  kode VARCHAR(20) NOT NULL,
  nama VARCHAR(150) NOT NULL,
  UNIQUE (department_id, kode)
);

CREATE TABLE materials (                  -- Official Topic Tag
  id VARCHAR(20) PRIMARY KEY,
  course_id VARCHAR(20) NOT NULL REFERENCES courses(id) ON DELETE RESTRICT,
  nama VARCHAR(200) NOT NULL,
  created_by UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (course_id, nama)
);

ALTER TABLE users
  ADD CONSTRAINT fk_users_faculty FOREIGN KEY (faculty_id) REFERENCES faculties(id) ON DELETE SET NULL,
  ADD CONSTRAINT fk_users_department FOREIGN KEY (department_id) REFERENCES departments(id) ON DELETE SET NULL;
```

```sql
-- ============================================================
-- DOCUMENTS
-- ============================================================
CREATE TABLE documents (
  id VARCHAR(30) PRIMARY KEY,
  jenis doc_type NOT NULL,
  kategori_source source_category,
  status doc_status NOT NULL,

  judul VARCHAR(255) NOT NULL,
  raw_markdown TEXT,                     -- NULL selama ingestion
  extraction_version VARCHAR(20),

  original_bucket VARCHAR(100),
  original_object_key TEXT,
  original_filename VARCHAR(255),
  original_mime VARCHAR(100),
  original_size_bytes BIGINT,

  conversion_status conversion_status NOT NULL DEFAULT 'PENDING',
  conversion_error TEXT,

  faculty_id VARCHAR(20) NOT NULL REFERENCES faculties(id) ON DELETE RESTRICT,
  department_id VARCHAR(20) NOT NULL REFERENCES departments(id) ON DELETE RESTRICT,
  course_id VARCHAR(20) NOT NULL REFERENCES courses(id) ON DELETE RESTRICT,
  material_id VARCHAR(20) NOT NULL REFERENCES materials(id) ON DELETE RESTRICT,

  author_id UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  stars_count INT NOT NULL DEFAULT 0,

  is_hidden BOOLEAN NOT NULL DEFAULT FALSE,
  hidden_reason TEXT,
  hidden_at TIMESTAMPTZ,

  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

  search_vector tsvector GENERATED ALWAYS AS (
    to_tsvector('simple'::regconfig, COALESCE(judul, '') || ' ' || COALESCE(raw_markdown, ''))
  ) STORED,

  CONSTRAINT chk_source_category CHECK (
    (jenis = 'SUMMARY' AND kategori_source IS NULL) OR
    (jenis = 'SOURCE'  AND kategori_source IS NOT NULL)
  ),
  CONSTRAINT chk_status_by_type CHECK (
    (jenis = 'SUMMARY' AND status = 'PUBLISHED') OR
    (jenis = 'SOURCE'  AND status IN ('UNVALIDATED', 'APPROVED', 'REJECTED'))
  ),
  CONSTRAINT chk_summary_content CHECK (
    jenis <> 'SUMMARY' OR raw_markdown IS NOT NULL OR original_object_key IS NOT NULL
  )
);

CREATE INDEX idx_documents_material   ON documents (material_id);
CREATE INDEX idx_documents_course     ON documents (course_id);
CREATE INDEX idx_documents_department ON documents (department_id);
CREATE INDEX idx_documents_faculty    ON documents (faculty_id);
CREATE INDEX idx_documents_type_status ON documents (jenis, status);
CREATE INDEX idx_documents_stars      ON documents (stars_count DESC);
CREATE INDEX idx_documents_hidden     ON documents (is_hidden);
CREATE INDEX idx_documents_search     ON documents USING GIN (search_vector);
CREATE INDEX idx_documents_title_trgm ON documents USING GIN (judul gin_trgm_ops);

-- ============================================================
-- ASSETS (gambar ekstrak / lampiran)
-- ============================================================
CREATE TABLE document_assets (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  document_id VARCHAR(30) NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  bucket VARCHAR(100) NOT NULL,
  object_key TEXT NOT NULL,
  mime_type VARCHAR(100) NOT NULL,
  size_bytes BIGINT NOT NULL,
  width INT,
  height INT,
  checksum VARCHAR(64),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (document_id, object_key)
);

CREATE INDEX idx_assets_document ON document_assets (document_id);

-- ============================================================
-- SOURCE BLOCKS (teks + gambar + tabel pada posisi asli)
-- ============================================================
CREATE TABLE source_blocks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  document_id VARCHAR(30) NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  client_block_id VARCHAR(50) NOT NULL,
  block_type block_type NOT NULL,
  heading VARCHAR(255),
  markdown TEXT,                         -- IMAGE: ![alt](asset-url); TABLE: GFM; TEXT: isi
  text_content TEXT,                     -- teks polos untuk embedding/pencarian
  asset_url TEXT,                        -- URL stabil API, bukan presigned
  caption TEXT,
  order_index INT NOT NULL,
  embedding vector(768),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (document_id, client_block_id),
  UNIQUE (document_id, order_index),
  UNIQUE (id, document_id),
  CONSTRAINT chk_image_has_asset CHECK (block_type <> 'IMAGE' OR asset_url IS NOT NULL)
);

CREATE INDEX idx_blocks_document_order ON source_blocks (document_id, order_index);
CREATE INDEX idx_blocks_embedding ON source_blocks
  USING hnsw (embedding vector_cosine_ops) WHERE embedding IS NOT NULL;
```

```sql
-- ============================================================
-- SUMMARY SENTENCES / BLOCKS
-- ============================================================
CREATE TABLE summary_sentences (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  document_id VARCHAR(30) NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  client_sentence_id VARCHAR(50) NOT NULL,
  block_type block_type NOT NULL DEFAULT 'PARAGRAPH',
  order_index INT NOT NULL,
  sentence_text TEXT,                    -- teks untuk kalimat/paragraf
  markdown TEXT,                         -- untuk TABLE/CODE
  image_url TEXT,                        -- untuk IMAGE
  caption TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (document_id, client_sentence_id),
  UNIQUE (document_id, order_index),
  UNIQUE (id, document_id),
  CONSTRAINT chk_sentence_image CHECK (block_type <> 'IMAGE' OR image_url IS NOT NULL)
);

CREATE INDEX idx_sentences_document_order ON summary_sentences (document_id, order_index);

-- ============================================================
-- RELASI SUMMARY ↔ SOURCE
-- ============================================================
CREATE TABLE summary_source_references (
  summary_id VARCHAR(30) NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  source_id  VARCHAR(30) NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  PRIMARY KEY (summary_id, source_id),
  CONSTRAINT chk_ref_not_self CHECK (summary_id <> source_id)
);

-- ============================================================
-- SENTENCE → SOURCE BLOCK LINK
-- ============================================================
CREATE TABLE sentence_source_links (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  summary_sentence_id UUID NOT NULL REFERENCES summary_sentences(id) ON DELETE CASCADE,
  source_document_id VARCHAR(30) NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  target_block_id UUID NOT NULL,
  confidence NUMERIC(4,3),
  is_primary BOOLEAN NOT NULL DEFAULT FALSE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (summary_sentence_id, target_block_id),
  FOREIGN KEY (target_block_id, source_document_id)
    REFERENCES source_blocks(id, document_id) ON DELETE CASCADE
);

CREATE INDEX idx_links_sentence ON sentence_source_links (summary_sentence_id);
CREATE INDEX idx_links_source   ON sentence_source_links (source_document_id);

-- Hanya satu primary link per kalimat
CREATE UNIQUE INDEX uq_links_primary
  ON sentence_source_links (summary_sentence_id) WHERE is_primary = TRUE;

-- ============================================================
-- LIBRARY INDEX (Level 0 AI Cache)
-- ============================================================
CREATE TABLE library_index_terms (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  term VARCHAR(120) NOT NULL,
  normalized_term VARCHAR(120) NOT NULL,
  definition TEXT NOT NULL,
  source_document_id VARCHAR(30) NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  target_block_id UUID NOT NULL,
  course_id VARCHAR(20) REFERENCES courses(id) ON DELETE CASCADE,
  material_id VARCHAR(20) REFERENCES materials(id) ON DELETE CASCADE,
  confidence NUMERIC(4,3) NOT NULL DEFAULT 1.000,
  hit_count INT NOT NULL DEFAULT 0,
  created_by UUID REFERENCES users(id) ON DELETE SET NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  FOREIGN KEY (target_block_id, source_document_id)
    REFERENCES source_blocks(id, document_id) ON DELETE CASCADE,
  CONSTRAINT chk_index_scope CHECK (material_id IS NULL OR course_id IS NOT NULL)
);

CREATE UNIQUE INDEX uq_library_term_scope
  ON library_index_terms (normalized_term, COALESCE(course_id, ''));
CREATE INDEX idx_library_term ON library_index_terms (normalized_term);

-- ============================================================
-- STARS & LEADERBOARD (denormalized stars_count di documents)
-- ============================================================
CREATE TABLE document_stars (
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  document_id VARCHAR(30) NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  PRIMARY KEY (user_id, document_id)
);

CREATE INDEX idx_stars_document ON document_stars (document_id);

-- ============================================================
-- SAVE LIST & PERSONAL TAGS
-- ============================================================
CREATE TABLE user_save_lists (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  document_id VARCHAR(30) NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (user_id, document_id)
);

CREATE TABLE user_custom_tags (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  tag_name VARCHAR(50) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (user_id, tag_name)
);

CREATE TABLE document_tag_assignments (
  save_list_id UUID NOT NULL REFERENCES user_save_lists(id) ON DELETE CASCADE,
  custom_tag_id UUID NOT NULL REFERENCES user_custom_tags(id) ON DELETE CASCADE,
  PRIMARY KEY (save_list_id, custom_tag_id)
);

-- ============================================================
-- DOCUMENT TAGS (tag publik saat upload; berbeda dari personal tags)
-- ============================================================
CREATE TABLE document_tags (
  document_id VARCHAR(30) NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  tag VARCHAR(50) NOT NULL,
  PRIMARY KEY (document_id, tag)
);

CREATE INDEX idx_document_tags_tag ON document_tags (tag);

-- ============================================================
-- AUDIT, REPORT, TOKEN, JOB
-- ============================================================
CREATE TABLE audit_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  actor_id UUID REFERENCES users(id) ON DELETE SET NULL,
  action VARCHAR(60) NOT NULL,
  entity_type VARCHAR(40) NOT NULL,
  entity_id VARCHAR(50) NOT NULL,
  prev_status VARCHAR(30),
  new_status VARCHAR(30),
  metadata JSONB NOT NULL DEFAULT '{}'::jsonb,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_audit_entity ON audit_logs (entity_type, entity_id);
CREATE INDEX idx_audit_created ON audit_logs (created_at DESC);

CREATE TABLE content_reports (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  document_id VARCHAR(30) NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  reporter_id UUID REFERENCES users(id) ON DELETE SET NULL,
  reason report_reason NOT NULL,
  details TEXT,
  status report_status NOT NULL DEFAULT 'OPEN',
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  resolved_at TIMESTAMPTZ,
  resolved_by UUID REFERENCES users(id) ON DELETE SET NULL
);

CREATE INDEX idx_reports_status ON content_reports (status);

CREATE TABLE refresh_tokens (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  token_hash VARCHAR(255) NOT NULL UNIQUE,
  expires_at TIMESTAMPTZ NOT NULL,
  revoked_at TIMESTAMPTZ,
  user_agent TEXT,
  ip VARCHAR(45),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_refresh_user ON refresh_tokens (user_id);

CREATE TABLE ingestion_jobs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  document_id VARCHAR(30) NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  bull_job_id VARCHAR(100) UNIQUE,
  state VARCHAR(30) NOT NULL DEFAULT 'QUEUED',
  attempts INT NOT NULL DEFAULT 0,
  last_error TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_jobs_document ON ingestion_jobs (document_id);
```

### 6.5 Aturan Integritas & Constraint

1. **Satu dokumen = satu tipe.** `jenis` tidak boleh diubah setelah dibuat (enforced service + no update endpoint).
2. **Summary ≠ Source.** `summary_source_references` melarang `summary_id = source_id`.
3. **Summary wajib punya konten.** `raw_markdown NOT NULL` untuk Summary.
4. **Source wajib punya kategori.** CHECK `chk_source_category`.
5. **Status sesuai tipe.** CHECK `chk_status_by_type`; Summary tidak boleh `UNVALIDATED`.
6. **Official Tag wajib.** `documents.material_id NOT NULL`.
7. **Konsistensi hierarki.** Service memvalidasi `material.course.department.faculty` sama dengan `documents.faculty_id/department_id/course_id`; tolak `HIERARCHY_MISMATCH`.
8. **Source rujukan harus APPROVED.** Divaksin di service saat publish Summary dan saat menambah referensi; DB tidak bisa menegakkan lintas baris, jadi wajib transaksi + test.
9. **Satu primary link per kalimat.** Unique partial index `uq_links_primary`.
10. **Stars idempoten.** PK `(user_id, document_id)`; `stars_count` di-update dalam transaksi yang sama.
11. **Library Index unik per scope.** Unique `(normalized_term, COALESCE(course_id,''))`.
12. **Aset tidak dihapus saat dokumen dihapus?** Gunakan `ON DELETE CASCADE` untuk row; worker/housekeeping menghapus objek S3 berdasarkan `document_assets` sebelum delete (soft-delete opsional).
13. **Audit wajib** untuk approve/reject, publish, relink, report resolve, role-sensitive actions.
14. **Source rujukan harus READY.** Summary publish ditolak jika Source `APPROVED` masih `PENDING/EXTRACTING/EMBEDDING/FAILED` → `SOURCE_NOT_READY`.
15. **Konten wajib.** Summary harus punya `contentMarkdown`/file; Source harus punya file atau `contentMarkdown` → `DOCUMENT_CONTENT_REQUIRED`.
16. **Dokumen hidden** (`is_hidden = TRUE`) tidak muncul di list, leaderboard, trend, atau picker publik; hanya author/dosen yang boleh melihat lewat filter khusus.

### 6.6 Ingestion Pipeline (Preservasi Gambar & Tabel In-Place)

**Tujuan:** hasil `.md` sangat mendekati dokumen asli; gambar dan tabel tidak dirender ulang, hanya dipindahkan dan dipasang kembali pada posisi teks yang sama.

#### Tahapan Worker

| Tahap | Aksi | Output |
| :--- | :--- | :--- |
| 0. Validasi | Cek ekstensi + magic bytes, ukuran ≤25 MB, tolak PDF terenkripsi | `UPLOAD_UNSUPPORTED_TYPE` / `UPLOAD_TOO_LARGE` |
| 1. Simpan asli | Upload byte asli ke S3 `originals/{docId}/{filename}` | `documents.original_*` |
| 2. Parse | DOCX → Mammoth; PDF → pdfjs-dist + pdf-lib; MD/TXT → parser langsung | AST/HTML + posisi |
| 3. Ekstrak aset | Gambar biner → S3 `documents/{docId}/assets/{uuid}.{ext}` | `document_assets` + URL stabil |
| 4. Susun block | Urutkan teks/gambar/tabel berdasarkan posisi dokumen | `source_blocks` |
| 5. Markdown | Susun `raw_markdown` dari block | `documents.raw_markdown` |
| 6. Embedding | Embed block `HEADING/PARAGRAPH/LIST/TABLE` (bukan `IMAGE`) batch 64 | `source_blocks.embedding` |
| 7. Link (Summary) | Hitung kandidat blok Source per kalimat | `sentence_source_links` |
| 8. Selesai | Set `READY`, audit, job complete | status polling |

#### Aturan Ekstraksi Gambar

- **DOCX:** Mammoth `convertToHtml({ convertImage: mammoth.images.imgElement(...) })`.
  - Handler membaca buffer asli, upload ke S3, kembalikan `{ src: "/api/v1/documents/{docId}/assets/{assetId}" }`.
  - Jangan re-encode; pertahankan byte asli (PNG/JPEG/GIF). Jika format tidak didukung browser (mis. EMF/WMF), simpan asli + buat turunan PNG untuk tampilan, catat `metadata.displayDerivative = true`.
  - Posisi gambar mengikuti urutan HTML Mammoth; blok gambar disisipkan tepat di antara paragraf sebelum/sesudahnya.
- **PDF:** `pdfjs-dist`:
  - Teks per halaman via `page.getTextContent()` + `transform` (x,y) → kelompOKkan per baris/paragraf.
  - Gambar via `page.getOperatorList()` (`OPS.paintImageXObject`) + `page.objs.get(name)`; decode ke PNG/JPEG; upload ke S3.
  - Urutkan teks dan gambar berdasarkan koordinat Y (atas→bawah), lalu X untuk kolom; sisipkan image block pada celah teks terdekat.
  - Format JPX/JBIG2: simpan asli + turunan PNG untuk tampilan (exception kompatibilitas, bukan perubahan sumber).
- **Tabel:**
  - DOCX: `<table>` → GFM table; pertahankan header, alignment, dan isi sel; jangan flatten.
  - PDF: deteksi kolom dari x-coordinate yang berulang + gap; jika confidence rendah, simpan sebagai `PARAGRAPH` + `metadata.tableConfidence = low` dan tampilkan peringatan di UI, bukan menebak.
  - Tabel **tidak** dipecah menjadi kalimat; tabel menjadi satu `source_block` bertipe `TABLE`.
- **Caption:** alt text DOCX / teks di sekitar gambar PDF disimpan di `caption` dan dirender `<figcaption>`.

#### Aturan Markdown

- `raw_markdown` disusun dari block dengan urutan `order_index`.
- Gambar: `![caption](/api/v1/documents/{docId}/assets/{assetId})` — **URL stabil**, bukan presigned (presigned kedaluwarsa).
- Tabel: GFM `| ... |`; escape pipe di dalam sel.
- Jangan menyimpan HTML mentah kecuali sudah disanitasi.
- `client_block_id` = `b{order_index}` (stabil untuk link).

#### Retry & Kegagalan

- BullMQ: 3 attempt, backoff eksponensial (5s, 30s, 2m).
- Idempotensi: hapus `source_blocks`/`document_assets` lama untuk `document_id` sebelum menulis ulang; jangan duplikasi.
- Jika gagal total: `conversion_status = FAILED`, `conversion_error` diisi, file asli tetap tersimpan; UI menawarkan **paste Markdown manual**.
- PDF scan/image-only: tidak ada teks → `FAILED` dengan pesan “Scanned PDF: please paste Markdown”; OCR **out of scope** untuk hackathon.

### 6.7 AI Cascading Search & Library Index

#### Urutan Pencarian (wajib berhenti di level pertama yang hit)

| Level | Sumber | Metode | Syarat |
| :--- | :--- | :--- | :--- |
| L0 | `library_index_terms` | Exact `normalized_term` + scope course/material | Hit → definisi tersimpan |
| L1 | Source `APPROVED` di `material_id` sama | Lexical (trigram/BM25) + vector cosine; ambil top-1 | `similarity ≥ 0.62` |
| L2 | Source `APPROVED` di `course_id` sama | Sama seperti L1 | `similarity ≥ 0.62` |
| L3 | Source `APPROVED` di course lain pilihan user | Sama seperti L1 | `similarity ≥ 0.62` |

- L0 tidak memakai embedding; target ≤50 ms.
- L1/L2/L3 menggabungkan skor lexical + vector (bobot 0.4/0.6); simpan `confidence`.
- Respons selalu menyertakan `level`, `hit`, `confidence`, `excerpt`, `source`, `blockId`, `alternatives`, `canEscalate`.
- Jika tidak ada hasil: `hit=false`, `canEscalate=true` (L1/L2) atau pesan “not found” (L3).
- **Upsert Library Index** hanya setelah user mengonfirmasi hasil (“Use this definition”) atau saat definisi dibuat dosen; `hit_count++` saat L0 hit.
- **Koreksi manual:** user dapat memilih blok lain; endpoint relink menyimpan pilihan dan menaikkan `confidence` menjadi 1.0.
- **Fallback AI down:** tetap jalankan lexical; jangan error 500.

#### Rekomendasi Source (saat upload Summary)

- Scope: **satu Department**, cross-course diperbolehkan.
- Kembalikan dua grup:
  - `validated`: Source `APPROVED`, selectable, dengan skor + `matchedTerms` + `sameCourse`.
  - `unvalidated`: Source `UNVALIDATED`, **disabled**, hanya informasi.
- Skor: same course + lexical overlap + vector; urutkan validated dulu.
- `REJECTED` tidak pernah dikembalikan.

#### Auto-Tag `[[Term]]`

- Input teks + `documentId?` (untuk scope course).
- Cocokkan istilah dari `library_index_terms` (case-insensitive, word boundary), hindari yang sudah `[[...]]`.
- Kembalikan `taggedText` + daftar `terms`; maksimal 50 penggantian per request.
- Tidak memanggil LLM; deterministik dan dapat diuji.

#### Trend & Problem Detection

- Scope: `general` | `course` | `material`.
- Input: Summary `PUBLISHED` dan `is_hidden = FALSE` dalam scope.
- `keywords`: TF-IDF sederhana, stopword removal, top 10.
- `crucialSentences`: kalimat dengan jumlah link Source tertinggi / centrality, top 5.
- `problems`: kalimat dengan pola kesulitan (“sulit”, “bingung”, “why”, “how”, “confusing”) atau link confidence rendah, top 5.
- Cache Redis 1 jam; **tidak** memakai data perilaku per mahasiswa.

### 6.8 Kontrak API (Wajib)

Base: `/api/v1`. Auth: `Authorization: Bearer <accessToken>`. Content-Type JSON kecuali upload `multipart/form-data`.

#### Auth

| Endpoint | Metode | Akses | Body | Response |
| :--- | :--- | :--- | :--- | :--- |
| `/auth/login` | POST | Publik | `{nama?, nim_nidn, role, password?}` | `{accessToken, expiresIn, refreshToken, user}` |
| `/auth/refresh` | POST | Publik (refresh token) | `{refreshToken}` | `{accessToken, expiresIn, refreshToken}` |
| `/auth/logout` | POST | Terautentikasi | `{refreshToken}` | `204` |
| `/auth/me` | GET | Terautentikasi | — | `UserDto` |

- Role hanya dipakai saat login. Request setelah login **tidak** boleh mengubah role.
- Demo: `password` opsional; production: SSO/password wajib.
- Access token 15 menit; refresh 7 hari, rotasi setiap refresh; simpan hash.

#### Hierarki

| Endpoint | Metode | Akses | Query/Body | Response |
| :--- | :--- | :--- | :--- | :--- |
| `/hierarchy/tree` | GET | Publik | `includeCounts=true` | `HierarchyNode[]` (nested) |
| `/faculties` | GET | Publik | — | `{id,nama}[]` |
| `/departments` | GET | Publik | `facultyId` | `{id,nama,facultyId}[]` |
| `/courses` | GET | Publik | `departmentId` | `{id,kode,nama,departmentId}[]` |
| `/materials` | GET | Publik | `courseId` | `{id,nama,courseId}[]` |
| `/materials` | POST | DOSEN | `{courseId,nama}` | `MaterialDto` |

#### Dokumen

| Endpoint | Metode | Akses | Keterangan |
| :--- | :--- | :--- | :--- |
| `/documents` | GET | Publik/Terautentikasi | Query: `q, jenis, status, validation=all\|validated\|unvalidated, facultyId, departmentId, courseId, materialId, tag, sort=newest\|stars, page, limit, includeHidden=true` (author/dosen) |
| `/documents` | POST | Terautentikasi | `multipart/form-data`: `file?`, `jenis`, `kategoriSource?`, `judul`, `contentMarkdown?`, `facultyId`, `departmentId`, `courseId`, `materialId`, `tags?` (comma), `sourceIds?` (JSON array). Response `202` |
| `/documents/:id` | GET | Publik/Terautentikasi | Metadata + `rawMarkdown` + `assets` + `sourceIds` |
| `/documents/:id/reader-context` | GET | Publik/Terautentikasi | Summary + sentences + semua Source blocks dalam **satu** response; `409 DOCUMENT_NOT_READY` jika `conversion_status != READY` |
| `/documents/:id/status` | GET | Terautentikasi (author/dosen) | `{conversionStatus, progress?, error?, jobState, updatedAt}` |
| `/documents/:id/star` | POST | Terautentikasi | Idempoten; `{starsCount, starred:true}` |
| `/documents/:id/star` | DELETE | Terautentikasi | Idempoten; `{starsCount, starred:false}` |
| `/documents/:id/download/original` | GET | Sesuai akses dokumen | `{url, filename, expiresAt}` (presigned) |
| `/documents/:id/download/markdown` | GET | Sesuai akses dokumen | File `.md` (`text/markdown`) |
| `/documents/:id/assets/:assetId` | GET | Publik untuk `APPROVED`; auth untuk `UNVALIDATED` | `302` ke presigned S3 |
| `/documents/:id/sentences/:sentenceId/links` | PATCH | Author Summary | `{links:[{sourceId, blockId, isPrimary}]}`; audit |
| `/documents/:id/content` | PATCH | Author/Dosen | `{contentMarkdown}`; **hanya** jika `conversion_status = FAILED`; parse ulang → `READY`; `409` jika bukan FAILED |

> **Catatan:** pelaporan konten memakai satu endpoint kanonik `POST /reports` (lihat bagian Report/Takedown), bukan `POST /documents/:id/report`.

**Aturan upload:**
- Summary: `sourceIds` minimal 1, semuanya `APPROVED` **dan** `conversion_status = READY`; jika tidak → `SUMMARY_REQUIRES_SOURCE` / `SOURCE_NOT_READY`.
- Source mahasiswa: paksa `UNVALIDATED`; Source dosen: paksa `APPROVED`.
- `jenis` tidak bisa diubah setelah create.
- File >25 MB → `UPLOAD_TOO_LARGE`; ekstensi/MIME tidak valid → `UPLOAD_UNSUPPORTED_TYPE`.
- Source tanpa `file` dan tanpa `contentMarkdown` → `DOCUMENT_CONTENT_REQUIRED`.
- Jika **tanpa file** (Markdown langsung): API memproses sinkron dan mengembalikan `201 READY`; jika **dengan file**: `202` + polling status.
- `GET /documents` publik mengecualikan `REJECTED` dan `is_hidden = TRUE`; author/dosen dapat memakai filter `includeHidden=true`/`includeRejected=true`.

#### Approval Source (Dosen)

| Endpoint | Metode | Akses | Keterangan |
| :--- | :--- | :--- | :--- |
| `/approval/queue` | GET | DOSEN | Hanya Source `UNVALIDATED`; pagination |
| `/approval/:id/approve` | POST | DOSEN | `UNVALIDATED → APPROVED`; audit |
| `/approval/:id/reject` | POST | DOSEN | `UNVALIDATED → REJECTED`; alasan wajib; audit |

- Mahasiswa melihat status pengajuan lewat `GET /documents?jenis=SOURCE&status=UNVALIDATED` (read-only), bukan `/approval/queue`.
- Approve/reject bersifat idempoten: status akhir sama → `200` dengan pesan “already processed”, bukan error.

#### AI

| Endpoint | Metode | Akses | Query/Body | Response |
| :--- | :--- | :--- | :--- | :--- |
| `/ai/search` | GET | Terautentikasi | `term, documentId?, courseId?, materialId?` | `AiSearchResult` (level 0–2, bisa `canEscalate`) |
| `/ai/search/other-course` | POST | Terautentikasi | `{term, courseId}` | `AiSearchResult` (level 3) |
| `/ai/search/confirm` | POST | Terautentikasi | `{term, sourceId, blockId, definition?, courseId?, materialId?}` | `LibraryIndexItem` (upsert L0) |
| `/ai/recommend` | GET | Terautentikasi | `departmentId, courseId?, q?` | `{validated:[], unvalidated:[]}` |
| `/ai/auto-tag` | POST | Terautentikasi | `{text, documentId?}` | `{taggedText, terms:[{term, start, end}]}` |
| `/trends` | GET | Terautentikasi | `scope=general\|course\|material&courseId?&materialId?` | `TrendDto` |

#### Library Index

| Endpoint | Metode | Akses | Keterangan |
| :--- | :--- | :--- | :--- |
| `/library-index` | GET | Terautentikasi | `q?, courseId?, materialId?, page, limit`; browse Level 0 |
| `/library-index/:id` | GET | Terautentikasi | Detail definisi + source/block |
| `/library-index` | POST | DOSEN | `{term, definition, sourceId, blockId, courseId?, materialId?}`; manual curator |
| `/library-index/:id` | PATCH | DOSEN | Edit definisi/scope |
| `/library-index/:id` | DELETE | DOSEN | Hapus cache |

- Upsert otomatis (bukan endpoint publik) terjadi saat user mengonfirmasi hasil AI; `confidence` dan `hit_count` diperbarui.

#### Leaderboard

| Endpoint | Metode | Akses | Query | Response |
| :--- | :--- | :--- | :--- | :--- |
| `/leaderboards` | GET | Publik/Terautentikasi | `scope=general\|context, courseId?, materialId?, limit=10` | `{scope, items:[{rank, documentId, judul, jenis, starsCount, author, hierarchy}]}` |

- Leaderboard mengecualikan `REJECTED` dan `is_hidden = TRUE`; gunakan `stars_count` (bukan agregasi ulang).

#### Save List & Personal Tags

| Endpoint | Metode | Akses | Keterangan |
| :--- | :--- | :--- | :--- |
| `/save-list` | GET | Terautentikasi | `tag?`; hanya milik user |
| `/save-list` | POST | Terautentikasi | `{documentId}`; idempoten |
| `/save-list/:documentId` | DELETE | Terautentikasi | Hapus item |
| `/save-list/tags` | GET/POST | Terautentikasi | List/buat tag pribadi `{tagName}` |
| `/save-list/tags/:tagId` | DELETE | Terautentikasi | Hapus tag |
| `/save-list/:documentId/tags` | POST/DELETE | Terautentikasi | `{tagIds}` assign/unassign |

- Tidak ada voting 5 mahasiswa; tag langsung aktif.
- Tidak ada visibilitas lintas user.

#### Report/Takedown

| Endpoint | Metode | Akses | Keterangan |
| :--- | :--- | :--- | :--- |
| `/reports` | POST | Terautentikasi | `{documentId, reason, details?}` |
| `/reports` | GET | DOSEN | Daftar laporan `OPEN` |
| `/reports/:id/resolve` | POST | DOSEN | `{action: "REVIEWED"\|"REMOVED"}`; `REMOVED` set `documents.is_hidden=TRUE`, `hidden_reason`, `hidden_at` + audit |

#### Health

| Endpoint | Metode | Akses |
| :--- | :--- | :--- |
| `/health` | GET | Publik | `{status:"ok", db, redis, storage}` |

### 6.9 Keamanan & RBAC

| Area | Aturan |
| :--- | :--- |
| Password | Argon2id (production); demo boleh tanpa password |
| Access token | JWT 15 menit; claim `sub, role, nim_nidn` |
| Refresh token | 7 hari, rotasi, hash disimpan, revoke saat logout |
| RBAC | `RolesGuard`: `DOSEN` untuk approval, materials POST, library-index POST/PATCH/DELETE, reports GET/resolve |
| Role lock | Role dari body hanya dibaca di `/auth/login`; endpoint lain mengabaikan `role` |
| Role verification | Role yang dikirim saat login **harus sama** dengan `users.role`; mismatch → `AUTH_ROLE_MISMATCH` (mencegah siapa pun memilih DOSEN) |
| CORS | Allowlist origin frontend dari env |
| Rate limit | login 5/menit/IP; AI 30/menit/user; upload 10/jam/user; report 5/jam/user |
| Upload | Max 25 MB; allowlist ekstensi + magic bytes; scan ClamAV jika tersedia |
| Presigned URL | TTL 10 menit; bucket private |
| Asset publik | Hanya `APPROVED`; `UNVALIDATED` butuh auth; `REJECTED` 404 |
| Sanitasi | DOMPurify saat simpan **dan** render; strip `<script>`, event handler, `javascript:` |
| CSRF | Refresh via HttpOnly cookie (opsional) + SameSite=Lax; jika body token, wajib HTTPS |
| Header | Helmet, HSTS, `X-Content-Type-Options`, CSP dasar |
| Audit | Semua transisi status + relink + report resolve |
| Backup | PostgreSQL harian + object storage versioning |
| AI privacy | Kirim hanya term + excerpt; tidak kirim dokumen penuh/PII |
| Log | Jangan log token/password; redact |

### 6.10 Aturan Bisnis Backend (Wajib)

1. Summary tidak bisa menjadi Source; `kategori_source` NULL untuk Summary.
2. Source dosen otomatis `APPROVED`; Source mahasiswa otomatis `UNVALIDATED`.
3. Summary hanya bisa publish jika ≥1 Source `APPROVED` dan `conversion_status = READY`.
4. Source `UNVALIDATED` boleh dibaca, tapi tidak muncul di picker rujukan dan tidak bisa di-link.
5. Source `REJECTED` hilang dari repositori publik; link lama menampilkan “source unavailable”.
6. Official Tag wajib; tidak ada dokumen di luar hierarki.
7. Dosen tidak bisa edit/hapus Summary; tidak ada endpoint untuk itu.
8. Role tidak bisa diganti setelah login.
9. Star idempoten; satu user satu dokumen.
10. Save list & personal tags privat; tanpa approval.
11. Rekomendasi AI hanya Department sama; `validated` selectable, `unvalidated` disabled.
12. Library Index di-upsert setelah konfirmasi; L0 hit menaikkan `hit_count`.
13. Relink manual hanya oleh author Summary; audit wajib.
14. Trend hanya agregat; tanpa data perilaku individu.
15. Semua Approval/Reject/Relink/Report resolve masuk `audit_logs`.
16. Upload Source oleh mahasiswa menampilkan banner ketentuan; backend tetap memaksa status.

### 6.11 Observability & Job Handling

- Structured JSON logs (`requestId`, `userId`, `route`, `latency`, `status`).
- Metrics: upload queue depth, job duration, failure rate, AI latency per level, L0 hit rate.
- Job state: `QUEUED → EXTRACTING → EMBEDDING → READY|FAILED`; `ingestion_jobs` untuk audit.
- Alert sederhana: job FAILED >5 dalam 10 menit; AI error rate >10%.
- Semua error API menyertakan `requestId` untuk korelasi.

### 6.12 Definition of Done Backend

- Migrasi `prisma migrate deploy` berhasil dari kosong.
- Seed hierarchy + akun demo + dokumen contoh berjalan.
- Semua endpoint punya Swagger + unit/integration test.
- Role guard diuji (mahasiswa vs dosen) untuk approval, materials, reports.
- Upload `.docx` dan `.pdf` berisi gambar + tabel menghasilkan `source_blocks` dengan `IMAGE`/`TABLE` dan `raw_markdown` yang memuat `![...]` + GFM table.
- `reader-context` mengembalikan Summary + Source blocks dalam satu call.
- Cascade L0–L3 diuji; fallback lexical saat AI down.
- Star idempoten; leaderboard general/context benar.
- `tsc --noEmit` dan ESLint lulus.
- Tidak ada secret hardcoded.

---

## 7. Spesifikasi Frontend

### 7.1 Stack

| Komponen | Teknologi | Versi | Fungsi |
| :--- | :--- | :--- | :--- |
| Bahasa | TypeScript (strict) | 5.x | Type safety |
| Framework | Next.js (App Router) | 15 | Routing, SSR/SSG, optimasi |
| Styling | Tailwind CSS | 4.x | Utility, dark mode |
| State | Zustand | 5.x | User, theme, reader, UI |
| Split-pane | `react-resizable-panels` | Latest | Divider 25–75% |
| Markdown | `react-markdown` + `remark-gfm` | Latest | Gambar, GFM table, `[[term]]` |
| Icons | `lucide-react` | Latest | Ikon |
| Offline | `idb` (IndexedDB) | Latest | Bundel offline |
| Lint | ESLint + Prettier | — | Konsistensi |

### 7.2 Struktur Direktori

```
apps/web/
├── app/
│   ├── layout.tsx                 # theme script anti-flicker
│   ├── globals.css
│   ├── (auth)/login/page.tsx
│   └── (app)/
│       ├── layout.tsx             # shell: sidebar, navbar, toast
│       ├── dashboard/page.tsx
│       ├── reader/[id]/page.tsx
│       ├── upload/page.tsx
│       ├── approval/page.tsx
│       ├── savelist/page.tsx
│       └── offline/page.tsx
├── components/
│   ├── reader/
│   │   ├── SplitReader.tsx
│   │   ├── ReaderToolbar.tsx
│   │   ├── Resizer.tsx
│   │   ├── Sentence.tsx
│   │   ├── SourcePane.tsx
│   │   ├── SourceSelector.tsx
│   │   ├── MarkdownBlock.tsx
│   │   ├── TermChip.tsx
│   │   └── AiPopover.tsx
│   ├── dashboard/
│   │   ├── DirectoryTree.tsx
│   │   ├── DocumentGrid.tsx
│   │   ├── DocumentCard.tsx
│   │   ├── SegmentedSwitcher.tsx
│   │   ├── ValidationFilter.tsx
│   │   ├── TagFilter.tsx
│   │   ├── Leaderboard.tsx
│   │   ├── TrendPanel.tsx
│   │   ├── LibraryIndexModal.tsx
│   │   └── StarButton.tsx
│   ├── upload/
│   │   ├── UploadForm.tsx
│   │   ├── Dropzone.tsx
│   │   ├── HierarchySelect.tsx
│   │   ├── MarkdownEditor.tsx
│   │   ├── PreviewPane.tsx
│   │   ├── AiRecommendPanel.tsx
│   │   ├── SourcePill.tsx
│   │   └── ConversionStatus.tsx
│   ├── approval/ApprovalQueue.tsx
│   ├── savelist/SaveList.tsx
│   ├── offline/OfflineLibrary.tsx
│   ├── shared/ (Button, Input, Modal, Toast, Badge, EmptyState)
│   └── layout/ (Sidebar, Navbar, ThemeToggle, RoleBanner)
├── lib/
│   ├── api.ts                     # fetch wrapper + token + error
│   ├── store.ts                   # Zustand stores
│   ├── offline.ts                 # IndexedDB
│   ├── markdown.ts                # parse [[term]], render helpers
│   ├── theme.ts
│   └── utils.ts
├── types/index.ts                 # re-export packages/shared
├── public/
├── next.config.ts
├── tailwind.config.ts
└── .env.local
```

### 7.3 State Management (Zustand)

```ts
interface AuthState {
  user: User | null;
  accessToken: string | null;
  login(input: LoginInput): Promise<void>;
  logout(): Promise<void>;
  refresh(): Promise<void>;
}

interface ThemeState { theme: 'light' | 'dark'; toggle(): void; }

interface ReaderState {
  documentId: string | null;
  layout: 'split' | 'single';
  activeSourceId: string | null;
  activeSentenceId: string | null;
  splitPercent: number;              // 25–75
  open(documentId: string): Promise<void>;
  setLayout(layout: 'split' | 'single'): void;
  selectSentence(sentenceId: string, sourceId: string, blockId: string): void;
  correctLink(sentenceId: string, link: LinkInput): Promise<void>;
}

interface UiState {
  toasts: Toast[];
  modal: 'library-index' | 'download' | null;
  filters: { jenis: 'SUMMARY' | 'SOURCE'; validation: 'all' | 'validated' | 'unvalidated'; tag?: string; q?: string; };
}
```

- Persist: `wrilen_theme`, `wrilen_reader_layout`, `wrilen_split_percent`.
- Server state: `fetch` wrapper; TanStack Query opsional jika waktu memungkinkan.
- Offline state di IndexedDB, bukan `localStorage` (multi-MB).

### 7.4 Rute & Layar

| Rute | Isi | Akses |
| :--- | :--- | :--- |
| `/login` | Nama, NIM/NIDN, pilihan role, error box | Publik |
| `/dashboard` | Tree, segmented switcher, filter, grid, leaderboard, trend | Login |
| `/reader/[id]` | Split/single reader, toolbar, AI popover | Login |
| `/upload` | Form upload + editor/preview + AI recommend | Login |
| `/approval` | Antrean Source (dosen) / status read-only (mahasiswa) | Login |
| `/savelist` | Save list + personal tags | Login |
| `/offline` | Offline library + storage stats | Login |

### 7.5 Dashboard

- **Layout 3 kolom** desktop: Directory Tree | Repositori | Leaderboard + Trend. Mobile: 1 kolom, tree jadi drawer.
- **Directory Tree:** Fakultas → Jurusan → Matkul → Official Tag; klik node memfilter grid, leaderboard, trend. Breadcrumb wajib.
- **Segmented Switcher:** `Summary` / `Source`, animated sliding pill, menampilkan count masing-masing.
- **Filter bar:**
  - search `q` (judul, isi, `[[term]]`, tag);
  - `ValidationFilter` (All / Validated / Unvalidated) hanya untuk Source;
  - `TagFilter` dropdown dari `document_tags`;
  - sort (Newest / Most Stars).
- **Document card:** badge jenis/status, judul, author + role, hierarki, kategori Source, bintang + count, preview singkat, tombol Open.
- **Leaderboard:** dua tab/panel “Most Favorites (General)” dan “Most Favorites (Active Topic)”; scope mengikuti node aktif.
- **TrendPanel:** keywords (klik → isi search), crucial sentences, problem statements; label “Scope: N filtered documents”.
- **Library Index:** tombol navbar membuka modal; search, list term, tombol “Jump to definition”.
- **Empty states:** tidak ada dokumen, tidak ada hasil filter, leaderboard kosong, trend kosong.
- **Star:** optimistic update, lalu sinkron; klik ulang = unstar.

### 7.6 Upload

- **Role banner:** mahasiswa upload Source → banner amber “Source will be UNVALIDATED until lecturer approval”.
- **Form:** jenis (Summary/Source), kategori Source (jika Source), judul, hierarki 4 dropdown (wajib), dropzone, editor Markdown, tags.
- **Dropzone:** accept `.pdf,.docx,.md,.txt`; tampilkan nama file; max 25 MB; error jelas.
- **ConversionStatus:** setelah submit, polling `/documents/:id/status`; tampilkan `PENDING/EXTRACTING/EMBEDDING/READY/FAILED`; jika FAILED tawarkan paste Markdown.
- **Editor/Preview:** tab “Editor” dan “Preview Figures”; preview merender gambar `<figure>` + `<figcaption>` dan GFM table; `[[term]]` jadi chip.
- **AI Auto-Tag:** tombol memanggil `/ai/auto-tag`, mengganti teks, toast jumlah term.
- **AI Recommend Panel:** dua grup; validated bisa diklik → pill; unvalidated disabled + label “Pending Lecturer Validation”; tampilkan skor + `matchedTerms` + Same/Cross Course.
- **Selected Sources:** pill list; jika Summary dan kosong → submit diblokir dengan pesan.
- **Submit:** multipart; Summary wajib ≥1 Source `APPROVED` + `READY`; redirect ke reader/status.
- **Preview tabel:** render GFM table; jangan flatten.

### 7.7 Reader

- **Toolbar:** back, judul, badge jenis/status, star, download, tag, `Single/Split` toggle, source selector (jika >1 Source).
- **Split mode:** kiri Summary, kanan Source; divider `react-resizable-panels` clamp 25–75; simpan persen; keyboard: Arrow ±2%, Home 25%, End 75%; `role="separator"`, `aria-valuenow/min/max`.
- **Single mode:** tampilkan Summary atau Source full width; Source-only mode menampilkan hint “Click [[term]] or highlight text for AI definitions”.
- **Render Summary:** urut `order_index`; `PARAGRAPH` → `<p><span data-sentence-id ...>`; `IMAGE` → `<figure>`; `TABLE` → GFM table; `CODE` → `<pre>`.
- **Render Source:** blok `HEADING/PARAGRAPH/LIST/IMAGE/TABLE/CODE`; gambar pakai `assetUrl` + caption; tabel GFM; heading anchor.
- **Sentence click:** set active; jika source berbeda → muat source; scroll ke `blockId`; pulse 1.2s lalu tint; `aria-live` “Moved to source paragraph”.
- **Multi-source:** selector di header kanan; ganti source tanpa keluar reader; pertahankan posisi.
- **Unavailable source:** jika `REJECTED`/tidak ada → banner amber “Source unavailable”; link disabled; jangan crash.
- **Unvalidated notice:** jika Source rujukan `UNVALIDATED` (data lama) → banner “Unvalidated — read-only”; tetap tampil.
- **Download modal:** unduh original (presigned) / Markdown; simpan offline single / bundle; tampilkan ukuran.
- **Link correction:** tombol “This is wrong — pick another passage” → daftar blok Source → PATCH link; toast sukses.

### 7.8 AI Popover

- Trigger: klik `[[Term]]` atau seleksi teks 3–45 karakter tanpa newline.
- Posisi: dekat seleksi, clamp viewport; tutup saat Esc/scroll/klik luar.
- Loading state; lalu kartu hasil:
  - badge level (L0/L1/L2/L3), confidence bar;
  - definisi/excerpt; source breadcrumb (judul + course/tag);
  - tombol “Jump to Source”;
  - “Pick another passage” (koreksi);
  - L3: select course + “Search in selected course”;
  - empty: “Not found” + saran.
- `role="dialog"`, focus trap, `aria-modal`, Esc.
- Jangan render HTML mentah; semua excerpt di-escape.

### 7.9 Library Index & Trend

- **Library Index modal:** search input, list term + definisi + source; klik → tutup modal + `jumpToDefinition`.
- **TrendPanel:** 3 kolom/kartu; keywords clickable; crucial/problem list; scope label; skeleton loading; empty state.
- Trend disembunyikan di balik feature flag `NEXT_PUBLIC_ENABLE_TRENDS` jika waktu mepet.

### 7.10 Approval

- Dosen: daftar Source `UNVALIDATED`; preview excerpt; tombol Approve/Reject (Reject wajib alasan); konfirmasi; optimistic update + refetch; badge count di sidebar.
- Mahasiswa: halaman read-only “My submissions” via `GET /documents?jenis=SOURCE&status=UNVALIDATED`; label “Pending Lecturer Review”; tanpa tombol aksi.
- Setelah approve: Source langsung muncul di picker Summary.

### 7.11 Save List

- Grid/list item; search; filter tag; buat/hapus tag pribadi; assign/unassign; tanpa voting.
- Tombol “Add to Save List” di card/reader; modal pilih tag + buat baru.
- Empty state + CTA ke dashboard.

### 7.12 Offline

- IndexedDB stores: `documents`, `bundles`, `assets` (Blob), `meta`.
- Single: simpan dokumen + blok + aset.
- Bundle: Summary + semua Source rujukan + aset; satu transaksi.
- Halaman Offline: storage stats (`navigator.storage.estimate()`), daftar, buka, hapus, clear all.
- Reader offline: jika fetch gagal, fallback ke IndexedDB; banner “Offline copy”; gambar dari Blob URL.
- Konflik: jika Source di server sudah `REJECTED` tapi tersimpan offline → tampilkan label “Cached — source may be outdated”, jangan hapus otomatis.

### 7.13 Dark Mode (Zero Flicker)

- Tailwind `darkMode: 'class'`.
- Inline script di `<head>` sebelum paint:
  ```html
  <script>
    (function(){try{var t=localStorage.getItem('wrilen_theme');
    var d=t?t==='dark':matchMedia('(prefers-color-scheme: dark)').matches;
    document.documentElement.classList.toggle('dark',d);}catch(e){}})();
  </script>
  ```
- `suppressHydrationWarning` pada `<html>`.
- Toggle menyimpan `wrilen_theme`; tidak ada flash.

### 7.14 Accessibility

- WCAG 2.1 AA kontras di kedua tema.
- Semua tombol punya `aria-label`; focus ring terlihat.
- Resizer keyboard-operable + `aria-valuenow`.
- Popover focus trap + Esc; toast `aria-live="polite"`, error `assertive`.
- Gambar `alt`; tabel punya caption/summary; heading hierarkis.
- Jangan hanya mengandalkan warna untuk status (selalu ada teks/ikon).

### 7.15 Konsumsi API

- Semua request lewat `lib/api.ts`; base URL dari `NEXT_PUBLIC_API_URL`.
- Bearer token; refresh otomatis sekali saat 401; jika gagal → logout.
- Error ditampilkan via toast + inline form error; gunakan `code` untuk pesan spesifik.
- Tipe response dari `packages/shared`; jangan mendefinisikan ulang.
- Tidak ada endpoint hardcoded di komponen.

### 7.16 Definition of Done Frontend

- Login → dashboard → upload → status → reader → sentence → term → save/offline → approval E2E Playwright lulus.
- Dark mode tanpa flicker (uji refresh).
- Split reader 25–75, keyboard, persist.
- Gambar + tabel tampil di Summary dan Source.
- AI popover 4 level + koreksi link.
- Library Index modal + trend panel + auto-tag.
- Approval dosen dan status mahasiswa.
- Save list + personal tags + offline bundle.
- `next build` + `tsc --noEmit` + ESLint lulus.

---

## 8. Kontrak Antar Tim

### 8.1 Shared Types (`packages/shared`)

```ts
export type Role = 'MAHASISWA' | 'DOSEN';
export type DocType = 'SUMMARY' | 'SOURCE';
export type DocStatus = 'PUBLISHED' | 'UNVALIDATED' | 'APPROVED' | 'REJECTED';
export type SourceCategory = 'JURNAL_ILMIAH' | 'EBOOK_BUKU_TEKS' | 'MATERI_DOSEN' | 'ARTIKEL_ILMIAH' | 'REGULASI_STANDAR';
export type ConversionStatus = 'PENDING' | 'EXTRACTING' | 'EMBEDDING' | 'READY' | 'FAILED';
export type BlockType = 'HEADING' | 'PARAGRAPH' | 'LIST' | 'IMAGE' | 'TABLE' | 'CODE';

export interface User { id: string; nama: string; nimNidn: string; role: Role; email?: string | null; facultyId?: string | null; departmentId?: string | null; }

export interface HierarchyNode { id: string; nama: string; level: 'FACULTY' | 'DEPARTMENT' | 'COURSE' | 'MATERIAL'; kode?: string; children?: HierarchyNode[]; counts?: { summaries: number; sources: number }; }

export interface DocumentCardDto {
  id: string; jenis: DocType; status: DocStatus; judul: string;
  kategoriSource?: SourceCategory | null; author: Pick<User, 'id' | 'nama' | 'role'>;
  hierarchy: { facultyId: string; facultyNama: string; departmentId: string; departmentNama: string; courseId: string; courseNama: string; materialId: string; materialNama: string; };
  starsCount: number; starred?: boolean; tags: string[]; preview: string;
  conversionStatus: ConversionStatus; createdAt: string; updatedAt: string;
}

export interface AssetDto { id: string; url: string; mimeType: string; width?: number | null; height?: number | null; caption?: string | null; }

export interface BlockDto { id: string; documentId: string; clientBlockId: string; blockType: BlockType; heading?: string | null; markdown?: string | null; text?: string | null; assetUrl?: string | null; caption?: string | null; orderIndex: number; }

export interface SentenceDto { id: string; clientSentenceId: string; blockType: BlockType; orderIndex: number; text?: string | null; markdown?: string | null; imageUrl?: string | null; caption?: string | null; links: LinkDto[]; }

export interface LinkDto { sourceId: string; blockId: string; confidence?: number | null; isPrimary: boolean; }

export interface DocumentDetailDto extends DocumentCardDto { rawMarkdown: string; assets: AssetDto[]; sourceIds: string[]; blocks?: BlockDto[]; sentences?: SentenceDto[]; }

export interface ReaderContextDto { document: DocumentDetailDto; sentences: SentenceDto[]; sources: Array<{ id: string; judul: string; status: DocStatus; blocks: BlockDto[] }>; }

export interface AiSearchResult {
  term: string; level: 0 | 1 | 2 | 3; hit: boolean; confidence?: number;
  definition?: string; excerpt?: string; source?: { id: string; judul: string; courseId?: string; materialId?: string };
  blockId?: string; alternatives?: Array<{ sourceId: string; blockId: string; excerpt: string; confidence: number }>;
  canEscalate: boolean; cached: boolean;
}

export interface RecommendationDto {
  scope: { departmentId: string; departmentName: string };
  validated: Array<{ documentId: string; judul: string; courseId: string; materialId: string; kategoriSource: SourceCategory; score: number; matchedTerms: string[]; sameCourse: boolean }>;
  unvalidated: Array<{ documentId: string; judul: string; courseId: string; materialId: string; kategoriSource: SourceCategory }>;
}

export interface TrendDto { scope: 'general' | 'course' | 'material'; generatedFrom: { documents: number; summaries: number }; keywords: Array<{ term: string; count: number; score: number }>; crucialSentences: Array<{ text: string; documentId: string; judul: string }>; problems: Array<{ text: string; documentId: string; judul: string }>; }

export interface LibraryIndexItem { id: string; term: string; definition: string; sourceId: string; sourceJudul: string; blockId: string; courseId?: string | null; materialId?: string | null; confidence: number; hitCount: number; }

export interface Page<T> { items: T[]; total: number; page: number; limit: number; totalPages: number; }

export interface ApiError { statusCode: number; code: string; message: string; details?: unknown; timestamp: string; path: string; requestId: string; }
```

### 8.2 Contoh JSON

**Login response**
```json
{
  "accessToken": "eyJ...",
  "expiresIn": 900,
  "refreshToken": "rt_...",
  "user": { "id": "u1", "nama": "Budi", "nimNidn": "2510511119", "role": "MAHASISWA" }
}
```

**Document card**
```json
{
  "id": "SUM-1700000001",
  "jenis": "SUMMARY",
  "status": "PUBLISHED",
  "judul": "Rangkuman Transformer & Attention",
  "kategoriSource": null,
  "author": { "id": "u1", "nama": "Budi Santoso", "role": "MAHASISWA" },
  "hierarchy": { "facultyId": "FAK-01", "facultyNama": "FIK", "departmentId": "JUR-01", "departmentNama": "Informatika", "courseId": "MK-01", "courseNama": "AI & Deep Learning", "materialId": "MAT-02", "materialNama": "Transformer" },
  "starsCount": 48,
  "starred": true,
  "tags": ["final-exam", "core-concepts"],
  "preview": "Transformer menghilangkan recurrence...",
  "conversionStatus": "READY",
  "createdAt": "2026-11-29T10:00:00Z",
  "updatedAt": "2026-11-29T10:01:00Z"
}
```

**Reader context (ringkas)**
```json
{
  "document": { "id": "SUM-1", "jenis": "SUMMARY", "status": "PUBLISHED", "judul": "..." },
  "sentences": [
    { "id": "s1", "clientSentenceId": "s1", "blockType": "PARAGRAPH", "orderIndex": 0,
      "text": "The [[Transformer]] architecture...", "links": [{ "sourceId": "SRC-1", "blockId": "b3", "confidence": 0.91, "isPrimary": true }] },
    { "id": "s2", "clientSentenceId": "s2", "blockType": "IMAGE", "orderIndex": 1,
      "imageUrl": "/api/v1/documents/SUM-1/assets/a1", "caption": "Attention diagram", "links": [] }
  ],
  "sources": [
    { "id": "SRC-1", "judul": "Buku Ajar Deep Learning", "status": "APPROVED",
      "blocks": [
        { "id": "b3", "clientBlockId": "b3", "blockType": "PARAGRAPH", "heading": "Attention", "text": "...", "orderIndex": 3 },
        { "id": "b4", "clientBlockId": "b4", "blockType": "IMAGE", "assetUrl": "/api/v1/documents/SRC-1/assets/a9", "caption": "Scaled dot-product", "orderIndex": 4 },
        { "id": "b5", "clientBlockId": "b5", "blockType": "TABLE", "markdown": "| Q | K | V |\n|---|---|---|\n| ... |", "orderIndex": 5 }
      ] }
  ]
}
```

**AI search hit**
```json
{
  "term": "Attention Mechanism", "level": 1, "hit": true, "confidence": 0.87,
  "definition": "Mekanisme pemetaan Query, Key, Value...",
  "excerpt": "Attention(Q,K,V)=softmax(QK^T/√d_k)V",
  "source": { "id": "SRC-1", "judul": "Buku Ajar Deep Learning", "courseId": "MK-01", "materialId": "MAT-02" },
  "blockId": "b3",
  "alternatives": [{ "sourceId": "SRC-2", "blockId": "b7", "excerpt": "...", "confidence": 0.71 }],
  "canEscalate": false,
  "cached": false
}
```

**Upload 202**
```json
{ "documentId": "SRC-1700000002", "status": "UNVALIDATED", "conversionStatus": "PENDING", "jobId": "job_123", "pollUrl": "/api/v1/documents/SRC-1700000002/status" }
```

**Status**
```json
{ "documentId": "SRC-1700000002", "conversionStatus": "EXTRACTING", "progress": 45, "error": null, "jobState": "active", "updatedAt": "2026-11-30T10:00:00Z" }
```

**Recommendation**
```json
{
  "scope": { "departmentId": "JUR-01", "departmentName": "Informatika" },
  "validated": [{ "documentId": "SRC-1", "judul": "Buku Ajar DL", "courseId": "MK-01", "materialId": "MAT-02", "kategoriSource": "EBOOK_BUKU_TEKS", "score": 91, "matchedTerms": ["transformer", "attention"], "sameCourse": true }],
  "unvalidated": [{ "documentId": "SRC-9", "judul": "Slide Usulan", "courseId": "MK-01", "materialId": "MAT-03", "kategoriSource": "MATERI_DOSEN" }]
}
```

**Leaderboard**
```json
{ "scope": "general", "items": [{ "rank": 1, "documentId": "SUM-1", "judul": "...", "jenis": "SUMMARY", "starsCount": 48, "author": { "id": "u1", "nama": "Budi", "role": "MAHASISWA" }, "hierarchy": { "courseNama": "AI", "materialNama": "Transformer" } }] }
```

### 8.3 Error Format & Codes

```json
{ "statusCode": 403, "code": "FORBIDDEN_ROLE", "message": "Only lecturers can approve sources.", "details": null, "timestamp": "2026-11-30T10:00:00Z", "path": "/api/v1/approval/1/approve", "requestId": "req_abc" }
```

| Code | HTTP | Arti |
| :--- | :--- | :--- |
| `AUTH_INVALID_CREDENTIALS` | 401 | Login gagal |
| `AUTH_TOKEN_EXPIRED` | 401 | Access token kedaluwarsa |
| `AUTH_ROLE_MISMATCH` | 403 | Role saat login tidak sama dengan role akun |
| `AUTH_ROLE_LOCKED` | 403 | Mencoba ganti role setelah login |
| `FORBIDDEN_ROLE` | 403 | Role tidak berwenang |
| `DOC_NOT_FOUND` | 404 | Dokumen tidak ada |
| `DOC_NOT_APPROVED` | 422 | Source belum approved |
| `DOC_TYPE_IMMUTABLE` | 422 | Mencoba ubah jenis |
| `DOCUMENT_CONTENT_REQUIRED` | 422 | Tidak ada file/Markdown |
| `DOCUMENT_NOT_READY` | 409 | Ingestion belum `READY` |
| `SOURCE_CATEGORY_REQUIRED` | 422 | Source tanpa `kategoriSource` |
| `ORIGINAL_NOT_AVAILABLE` | 404 | Source tidak punya file asli |
| `SUMMARY_REQUIRES_SOURCE` | 422 | Summary tanpa Source approved |
| `SUMMARY_CANNOT_BE_SOURCE` | 422 | Summary dijadikan Source |
| `SOURCE_NOT_READY` | 422 | Source approved belum selesai diproses |
| `MATERIAL_REQUIRED` | 422 | Official Tag kosong |
| `HIERARCHY_MISMATCH` | 422 | Hierarki tidak konsisten |
| `UPLOAD_TOO_LARGE` | 413 | >25 MB |
| `UPLOAD_UNSUPPORTED_TYPE` | 415 | Ekstensi/MIME tidak valid |
| `INGESTION_FAILED` | 422 | Konversi gagal |
| `TERM_NOT_FOUND` | 404 | Cascade tidak menemukan |
| `RATE_LIMITED` | 429 | Terlalu banyak request |
| `VALIDATION_ALREADY_DONE` | 409 | Approve/reject ganda |
| `REPORT_DUPLICATE` | 409 | Laporan ganda |

### 8.4 Pagination

- Query: `page` (default 1), `limit` (default 20, max 50).
- Response: `Page<T>` di 8.1.
- Sorting: `sort=newest|stars`; default `newest`.
- Search `q` minimal 2 karakter; case-insensitive; mendukung `[[term]]` (bracket di-strip) dan `#tag`.

### 8.5 Prosedur Perubahan Kontrak

1. Usulkan perubahan di PR/issue dengan alasan.
2. Update `packages/shared` + Bagian 8 dokumen ini.
3. Backend dan Frontend menyetujui; baru implementasi.
4. Jangan merge perubahan yang memecahkan tipe tanpa migrasi.

---

## 9. PRD Ringkasan

### 9.1 Persona

| Persona | Kebutuhan |
| :--- | :--- |
| Mahasiswa | Ringkasan ringkas, gambar/tabel utuh, rujukan resmi, offline |
| Senior | Membagikan rangkuman lintas angkatan |
| Dosen | Validasi Source, membuat Official Tag, moderasi laporan |
| Staf Berwenang | Upload materi resmi |

### 9.2 Functional Requirements

- **FR-01** Autentikasi + role hanya saat login; tanpa quick switch.
- **FR-02** Hierarki 4 tingkat + tree + Official Tag (dosen).
- **FR-03** Klasifikasi Summary vs Source + validasi Source.
- **FR-04** Ingestion `.pdf/.docx/.md/.txt` dengan preservasi gambar/tabel in-place + download original/Markdown.
- **FR-05** Split-screen reader resizable + single mode + multi-source selector + sentence tracking.
- **FR-06** Word as Link + cascade L0–L3 + confidence + koreksi link.
- **FR-07** Rekomendasi Source per Department (validated selectable, unvalidated disabled).
- **FR-08** Star + dual leaderboard.
- **FR-09** Search/filter by title, content, `[[term]]`, tag, validation, hierarchy.
- **FR-10** Save list + personal tags (tanpa voting).
- **FR-11** Offline single/bundle + storage stats + clear.
- **FR-12** Library Index browse + AI auto-tag.
- **FR-13** Trend & Problem Detection (feature flag).
- **FR-14** Report/takedown + audit log.
- **FR-15** Dark/light mode zero flicker.

### 9.3 Non-Functional Requirements

- **Performance:** L0 ≤50 ms; L1/L2 ≤800 ms; reader first paint ≤300 ms (cache); upload 25 MB selesai ≤2 menit.
- **Accessibility:** WCAG 2.1 AA; keyboard; focus trap; aria-live.
- **Security:** RBAC, sanitasi, rate limit, presigned TTL, audit, backup.
- **Reliability:** job retry 3x; offline fallback; AI fallback lexical.
- **Observability:** structured log + metrics + requestId.
- **Privacy:** data minimization; AI hanya term + excerpt.

### 9.4 KPI

1. 100% Summary terhubung ke Source approved.
2. Top-3 link accuracy diukur pada 30 pasangan berlabel.
3. Waktu validasi dosen <48 jam.
4. Task completion usability ≥80%.
5. Adopsi offline bundle >25% pengguna aktif.

---

## 10. Seed Data & Demo

### 10.1 Akun Demo

| Nama | NIM/NIDN | Role |
| :--- | :--- | :--- |
| Budi Santoso | 2510511119 | MAHASISWA |
| Siti Aminah | 2510511120 | MAHASISWA |
| Dr. Rina Wijaya | 197801012005 | DOSEN |

### 10.2 Hierarki

- 1 Fakultas: `FAK-01` Fakultas Ilmu Komputer.
- 1 Jurusan: `JUR-01` Informatika.
- 2 Mata kuliah:
  - `MK-01` AI & Deep Learning.
  - `MK-02` Database Management Systems.
- 4 Official Tag:
  - `MAT-01` Deep Learning & Neural Networks.
  - `MAT-02` Transformer & Attention.
  - `MAT-03` Indexing & B-Tree.
  - `MAT-04` Normalization & ACID.

### 10.3 Korpus

| Jenis | Jumlah | Isi |
| :--- | :--- | :--- |
| Source | 4–6 | Slide dosen, chapter buku open-access, 1 jurnal, 1 regulasi |
| Summary | 8–12 | Ditulis tim sebagai mahasiswa/senior, masing-masing merujuk ≥1 Source |
| File uji | 4 | `.docx` dengan gambar + tabel; `.pdf` teks + gambar + tabel; `.md`; `.txt` |
| Labelled pairs | 30 | `{term, sourceId, blockId}` untuk Top-1/Top-3 |

**Aturan seed:** hanya materi tim atau open license (DOAJ/OpenStax/CC-BY); catat atribusi di `README` dan metadata dokumen.

### 10.4 Skenario Demo (5 menit)

1. Login sebagai mahasiswa → dashboard → filter Source validated.
2. Buka Summary → split reader → klik kalimat → Source block ter-highlight.
3. Klik `[[Attention Mechanism]]` → L1 hit → jump.
4. Upload Summary baru → AI recommend → pilih Source → publish.
5. Login dosen → approval queue → approve Source usulan.
6. Simpan bundle offline → matikan network → buka offline.
7. Buka Library Index → cari term; buka trend panel.

---

## 11. Testing & Validasi

### 11.1 Backend/Worker

- **Unit:** role guard, status transition, business rules, pagination, error codes.
- **Parser fixtures:** `.docx` gambar + tabel; `.pdf` teks + gambar + tabel; PDF scan (harus FAILED graceful); `.md`/`.txt`.
- **Integration (Testcontainers):** PostgreSQL+pgvector, Redis, MinIO; migrasi dari kosong; upload → job → READY; reader-context; cascade.
- **Contract:** setiap endpoint cocok dengan `packages/shared` + Swagger.
- **AI fallback:** matikan AI → lexical tetap jalan.
- **Security:** XSS payload di Markdown; file >25 MB; MIME spoof; role escalation.

### 11.2 Frontend

- **Playwright E2E:** login → upload → status → reader → sentence → term → correction → save/tag → offline → approval.
- **Visual:** dark/light, split 25/75, mobile 1 kolom.
- **A11y:** axe scan; keyboard-only reader; focus trap popover.
- **Offline:** simpan bundle → reload offline → gambar/tabel tetap tampil.

### 11.3 Akurasi AI

- Gunakan 30 labelled pairs.
- Hitung **Top-1** dan **Top-3** per level (L0–L2); L3 diuji manual.
- Catat confidence dan false positive; target awal Top-3 ≥70% (sesuaikan hasil nyata, jangan klaim tanpa data).
- Simpan hasil di `docs/eval-results.md`.

### 11.4 Usability

- 5–8 mahasiswa; 3 tugas: cari summary, buka split reader, gunakan term link.
- Ukur completion rate, time on task, satisfaction 1–5.
- Laporkan jumlah partisipan aktual.

---

## 12. Milestones & Prioritas

| Periode | Fokus | Deliverable |
| :--- | :--- | :--- |
| 27–30 Nov | Proposal + video | Dokumen final, demo HTML |
| 7 Des | Pengumuman finalis | Konfirmasi partisipasi |
| 7–10 Des | Fondasi | Monorepo, Docker Compose, migrasi v3, auth, hierarchy, seed |
| 11–13 Des | Core flow | Upload + worker DOCX/PDF + assets + blocks, reader-context, split reader, sentence links, approval, leaderboard, search/filter |
| 14–16 Des | Fitur pembeda | Cascade L0–L3 + koreksi, AI recommend, auto-tag, library index, trend, save list, offline, download, single/multi-source |
| 19 Des (Final Day) | Stabilisasi | 2–3 task substantif, bug fix, demo |

**Prioritas MoSCoW:**
- **Must:** FR-01–FR-06, FR-08, FR-09, FR-15.
- **Should:** FR-07, FR-10, FR-11, FR-12.
- **Could:** FR-13, FR-14 (report/takedown tetap disiapkan minimal), offline polish.

**Aturan waktu:** jika waktu mepet, trend dan report UI boleh di balik feature flag; **jangan** mengorbankan ingestion in-place, reader, atau validasi.

---

## 13. Risiko & Mitigasi

| Risiko | Likelihood | Impact | Mitigasi |
| :--- | :--- | :--- | :--- |
| Fitur tidak selesai | Tinggi | Tinggi | Prioritaskan Must; satu thin end-to-end flow dulu |
| AI linking tidak akurat | Sedang | Tinggi | Lexical + vector, confidence, koreksi manual, cache |
| Summary berkualitas rendah | Sedang | Sedang | Badge verified/unverified, report, edukasi upload |
| Partisipasi kontributor rendah | Sedang | Sedang | Seed tim/senior, leaderboard, tag |
| Copyright | Sedang | Tinggi | Hanya open license/izin; takedown; atribusi |
| Split-screen tidak efektif | Rendah–Sedang | Sedang | Uji awal; single-pane fallback; keyboard |
| PDF scan/layout kompleks gagal | Sedang | Rendah | Preservasi in-place; fallback paste Markdown; original tetap |
| Bundel offline terlalu besar | Sedang | Rendah | Kompresi gambar turunan; batas ukuran; storage estimate |
| Job ingestion macet | Sedang | Sedang | Retry 3x, status polling, alert, manual paste |
| Kebocoran akses file | Rendah | Tinggi | Presigned TTL, bucket private, RBAC, audit |

---

## 14. Keputusan yang Dikunci (Jangan Debat Lagi)

1. **Satu bahasa:** TypeScript end-to-end; backend NestJS 11; worker NestJS standalone + BullMQ.
2. **ORM:** Prisma 6 (bukan Drizzle).
3. **DB:** PostgreSQL 16 + pgvector; satu database untuk relasional + vektor.
4. **Storage:** MinIO/S3; bucket private; presigned 10 menit.
5. **Frontend:** Next.js 15 App Router, Tailwind v4, Zustand, `react-resizable-panels`, `react-markdown` + `remark-gfm`, `idb`.
6. **Status:** Summary = `PUBLISHED`; Source = `UNVALIDATED|APPROVED|REJECTED`.
7. **Official Tag wajib**; hanya dosen yang membuat.
8. **AI recommendation:** tampilkan dua grup; hanya `APPROVED` yang bisa dipilih.
9. **Approval queue:** `GET` hanya dosen; mahasiswa melihat status via filter dokumen.
10. **Tag upload** = `document_tags` publik; **personal tags** = privat di save list.
11. **Gambar:** byte asli dipertahankan; turunan PNG hanya untuk format tak didukung browser.
12. **OCR:** out of scope; PDF scan → fallback paste Markdown.
13. **Trend:** fitur `Should/Could`, di balik feature flag.
14. **Login demo:** tanpa password; produksi SSO/password (hash Argon2id).
15. **Tidak ada role switch** setelah login.

---

## 15. Definition of Done Keseluruhan

- [ ] `docker compose up` menyalakan API, worker, web, PostgreSQL+pgvector, Redis, MinIO.
- [ ] `prisma migrate deploy` + `seed` berhasil dari database kosong.
- [ ] Login mahasiswa/dosen; role guard terbukti.
- [ ] Upload Source `.docx`/`.pdf` berisi gambar + tabel → `READY`; `reader-context` menampilkan gambar/tabel pada posisi asli.
- [ ] Source mahasiswa `UNVALIDATED`; dosen approve → `APPROVED`; Summary bisa merujuk.
- [ ] Summary publish tanpa Source approved ditolak.
- [ ] Split reader 25–75, single mode, multi-source selector, sentence tracking, highlight.
- [ ] `[[term]]` cascade L0–L3 + confidence + koreksi + library index upsert.
- [ ] Star idempoten; leaderboard general/context benar.
- [ ] Search/filter title/content/term/tag/validation/hierarchy.
- [ ] Save list + personal tags; offline single/bundle; download original/Markdown.
- [ ] Library Index modal, trend panel, auto-tag.
- [ ] Dark mode zero flicker; WCAG AA; keyboard.
- [ ] E2E Playwright + backend integration test lulus.
- [ ] Swagger + `packages/shared` sinkron; tidak ada kontrak liar.
- [ ] 30 labelled pairs dievaluasi; Top-1/Top-3 dilaporkan.
- [ ] Dokumen ini diperbarui untuk setiap perubahan struktural.

---

*Dokumen v3 ini menggantikan `plan_wrilen_v2.md`. Setiap perubahan besar harus diperbarui di sini dan disetujui Backend, Worker, dan Frontend sebelum implementasi.*
