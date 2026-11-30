# WRILEN — Plan Backend v3 (API + Worker + Database)
**Implementasi detail untuk Backend Agent & Worker Agent**
**Master reference:** `plan_wrilen_v3.md` — jika ada konflik, master menang.
**Companion:** `plan_wrilen_v3_frontend.md` — apa yang frontend konsumsi dan harapkan.

> **Baca ini dulu:** dokumen ini menjelaskan **cara membangun** backend, bukan hanya daftar fitur. Semua nama tabel, kolom, enum, endpoint, dan bentuk response harus sama dengan master §6 dan §8. Jangan mengubah kontrak secara sepihak.

---

## 0. Cara Pakai & Batas Tanggung Jawab

### 0.1 Backend Agent

**Boleh mengubah:**
- `apps/api/**`
- `apps/worker/**`
- `prisma/**` (schema, migrations, seed)
- `packages/shared/**` **hanya** jika disepakati dengan Frontend Agent
- `docker-compose.yml`, `.env.example`, konfigurasi server

**Tidak boleh:**
- Mengubah `apps/web/**`
- Mengubah nama field response tanpa memperbarui master §8 + frontend
- Menambah endpoint yang tidak ada di master tanpa persetujuan
- Mengubah aturan bisnis (mis. melonggarkan validasi Source) tanpa memperbarui master

### 0.2 Urutan Kerja yang Benar

1. Baca master §6 dan §8.
2. Implementasi **database + seed** lebih dulu.
3. Implementasi **auth + hierarchy**.
4. Implementasi **documents CRUD + upload**.
5. Implementasi **worker ingestion** (paling berisiko; kerjakan lebih awal).
6. Implementasi **reader-context + sentence links**.
7. Implementasi **AI cascade + library index + recommendation**.
8. Implementasi **approval, leaderboard, save list, report**.
9. Jalankan **integration test** dengan fixture `.docx`/`.pdf`.
10. Baru serahkan kontrak ke frontend (OpenAPI + `packages/shared`).

### 0.3 Prinsip yang Tidak Boleh Dilanggar

1. **Sumber kebenaran aturan bisnis ada di server.** Frontend tidak boleh menjadi satu-satunya penegak aturan.
2. **Summary bukan Source.** Tidak ada endpoint yang mengubah `jenis`.
3. **Hanya Source `APPROVED` + `READY` yang boleh dirujuk.**
4. **Gambar/tabel tidak boleh hilang** saat konversi.
5. **Semua transisi status harus diaudit.**
6. **API harus idempoten** untuk star, approve/reject, dan job retry.
7. **Jangan pernah mengirim dokumen penuh ke LLM.** Hanya term + excerpt.

---

## 1. Konteks Produk (Ringkas)

Wrilen adalah repositori akademik per mata kuliah:
- **Source**: dokumen resmi (slide dosen, jurnal, e-book, regulasi) yang divalidasi dosen.
- **Summary**: catatan mahasiswa/senior yang wajib merujuk ≥1 Source `APPROVED`.
- **Reader**: Summary kiri, Source kanan; klik kalimat → blok Source yang dirujuk ter-highlight.
- **Word as Link**: `[[term]]` → definisi bertingkat L0–L3.
- **Dual leaderboard**, **save list**, **offline bundle**, **library index**, **trend analytics**.

Hierarki wajib: **Fakultas → Jurusan → Mata Kuliah → Official Tag**. Official Tag hanya dibuat dosen dan wajib dipilih saat upload.

---

## 2. Konteks Frontend (Yang Backend Harus Pahami)

Backend tidak bekerja di ruang hampa. Frontend akan:

1. **Login** dan menyimpan `accessToken` di memori + `refreshToken` (HttpOnly/secure storage).
2. Memanggil `GET /documents` dengan filter hierarki, jenis, status, tag, dan pencarian.
3. Membuka reader lewat **satu** panggilan `GET /documents/:id/reader-context`.
4. Menampilkan gambar lewat URL stabil `/api/v1/documents/:id/assets/:assetId` (bukan presigned yang cepat kedaluwarsa).
5. Melakukan **polling** `GET /documents/:id/status` setiap 1.5–2 detik selama `PENDING/EXTRACTING/EMBEDDING`.
6. Menampilkan dua grup rekomendasi: `validated` (bisa dipilih) dan `unvalidated` (disabled).
7. Mengirim `sourceIds` saat publish Summary; backend **wajib** memvalidasi ulang.
8. Menyimpan bundel offline (Summary + Source + gambar) di IndexedDB; backend hanya menyediakan data + URL aset.
9. Menampilkan error berdasarkan `code`, bukan hanya `message`.
10. Melakukan **optimistic star**; backend harus idempoten.

**Konsekuensi untuk backend:**
- Bentuk response harus stabil dan typed.
- Jangan mengembalikan HTML mentah; kembalikan Markdown/teks.
- Jangan mengandalkan frontend untuk menyembunyikan `UNVALIDATED`; backend harus memfilter.
- Sediakan `reader-context` yang lengkap agar tidak ada N+1 request.
- Sediakan `status` yang jelas agar UI bisa menampilkan progress.
- Sediakan `assetId`/URL yang bisa langsung dipakai `<img>`.

---

## 3. Arsitektur & Repo

```
Client (Next.js)
   │ HTTPS / JWT
API (NestJS 11)
   ├── Prisma ── PostgreSQL 16 + pgvector
   ├── BullMQ ── Redis 7
   └── S3 SDK ── MinIO / S3
Worker (NestJS standalone)
   ├── Mammoth / pdfjs-dist / pdf-lib
   ├── S3 upload
   └── embedding + linking
```

**Repo:**

```
apps/api/src/
├── auth/            # login, refresh, logout, guards, strategies
├── users/           # profil
├── hierarchy/       # faculties, departments, courses, materials
├── documents/       # list, detail, upload, reader-context, status, download, relink
├── approval/        # queue, approve, reject, audit
├── ai/              # search, recommend, auto-tag, trends
├── library-index/   # browse/curate/upsert
├── stars/           # star/unstar, leaderboard
├── save-list/       # save list + personal tags
├── assets/          # redirect/presign
├── reports/         # report/takedown
├── health/
└── common/          # dto, filters, interceptors, pagination, errors

apps/worker/src/
├── ingestion/       # orchestrator + docx/pdf/md/txt parsers
├── assets/          # S3 upload + checksum
├── embedding/       # batch embedding
├── linking/         # sentence → block matching
└── queue/           # BullMQ consumer, retry, job state

prisma/
├── schema.prisma
├── migrations/
└── seed.ts

packages/shared/src/
├── enums.ts
├── dto.ts
└── constants.ts
```

**Prinsip arsitektur:**
- API **stateless**; semua state di DB/Redis/S3.
- Worker **terpisah**; parsing 25 MB tidak boleh memblokir HTTP.
- Satu database untuk relasional + vektor.
- Tidak ada microservice tambahan.

---

## 4. Environment & Konfigurasi

`.env.example`:

```bash
NODE_ENV=development
PORT=3000
WEB_ORIGIN=http://localhost:3001
DATABASE_URL=postgresql://wrilen:wrilen@localhost:5432/wrilen?schema=public
REDIS_URL=redis://localhost:6379
JWT_ACCESS_SECRET=change-me
JWT_REFRESH_SECRET=change-me
JWT_ACCESS_TTL=15m
JWT_REFRESH_TTL=7d
S3_ENDPOINT=http://localhost:9000
S3_REGION=us-east-1
S3_BUCKET=wrilen
S3_ACCESS_KEY=minio
S3_SECRET_KEY=minio123
S3_FORCE_PATH_STYLE=true
S3_PRESIGN_TTL=600
AI_PROVIDER=gemini
AI_API_KEY=
AI_EMBEDDING_MODEL=text-embedding-004
AI_LLM_MODEL=gemini-1.5-flash
UPLOAD_MAX_BYTES=26214400
RATE_LIMIT_LOGIN=5
RATE_LIMIT_AI=30
RATE_LIMIT_UPLOAD=10
ENABLE_TRENDS=true
```

**Aturan:**
- Jangan commit `.env`.
- Semua secret dari env; tidak ada fallback hardcoded di production.
- `WEB_ORIGIN` dipakai CORS allowlist.
- `S3_FORCE_PATH_STYLE=true` untuk MinIO.
- `S3_PRESIGN_TTL` dalam detik.

---

## 5. Domain Model & Invariants

### 5.1 Aktor

| Aktor | Hak |
| :--- | :--- |
| `MAHASISWA` | Upload Summary, usul Source, star, save list, report, baca semua dokumen publik, koreksi link Summary miliknya |
| `DOSEN` | Semua hak mahasiswa + approve/reject Source, buat Official Tag, kurasi Library Index, lihat/resolve report, lihat queue |
| Sistem/Worker | Parsing, embedding, linking, audit otomatis |

### 5.2 State Machine

**Summary**
```
create (content/file) → PUBLISHED
```
Tidak ada `UNVALIDATED/APPROVED/REJECTED` untuk Summary.

**Source**
```
create oleh DOSEN      → APPROVED
create oleh MAHASISWA  → UNVALIDATED
UNVALIDATED ─approve→ APPROVED
UNVALIDATED ─reject─→ REJECTED
```
`REJECTED` tidak boleh kembali `APPROVED` (buat dokumen baru jika perlu).

**Conversion**
```
PENDING → EXTRACTING → EMBEDDING → READY
        ↘ FAILED (bisa retry manual)
```

**Link**
```
generated (confidence < 1) → confirmed (confidence = 1, manual/AI accepted)
```

### 5.3 Hierarki

- `materials` = Official Tag.
- Setiap dokumen wajib punya `faculty_id`, `department_id`, `course_id`, `material_id`.
- Validasi: `material.course_id = course_id`; `course.department_id = department_id`; `department.faculty_id = faculty_id`.
- Jika tidak cocok → `HIERARCHY_MISMATCH`.

### 5.4 Tipe Dokumen

| Aspek | Summary | Source |
| :--- | :--- | :--- |
| Status | `PUBLISHED` | `UNVALIDATED/APPROVED/REJECTED` |
| Kategori | NULL | wajib |
| Rujukan | wajib ≥1 Source `APPROVED` + `READY` | tidak merujuk |
| Validasi dosen | tidak ada | ada |
| Bisa jadi Source | tidak pernah | ya |
| Gambar/tabel | didukung | didukung |
| Link kalimat | punya `sentence_source_links` | menjadi target link |

---

## 6. Database

### 6.1 Aturan Prisma & Migrasi

1. `schema.prisma` adalah sumber model; **tetapi** fitur berikut dibuat via raw SQL migration:
   - tipe `vector(768)`
   - kolom generated `search_vector tsvector`
   - partial index (`WHERE ...`)
   - expression index (`COALESCE(...)`)
   - CHECK constraint kompleks
2. Gunakan `Unsupported("vector(768)")` dan `Unsupported("tsvector")` di Prisma.
3. Jangan gunakan `prisma db push` di staging/production; gunakan `prisma migrate deploy`.
4. Semua migration harus bisa dijalankan dari database kosong.
5. Seed harus idempoten (`upsert`), aman dijalankan berulang.
6. `updated_at` di-update oleh service (Prisma `@updatedAt` atau trigger).
7. Nama kolom DB `snake_case`; nama field API `camelCase`.

### 6.2 DDL Lengkap

```sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
CREATE EXTENSION IF NOT EXISTS "vector";
CREATE EXTENSION IF NOT EXISTS "pg_trgm";

CREATE TYPE user_role AS ENUM ('MAHASISWA', 'DOSEN');
CREATE TYPE doc_type AS ENUM ('SUMMARY', 'SOURCE');
CREATE TYPE doc_status AS ENUM ('PUBLISHED', 'UNVALIDATED', 'APPROVED', 'REJECTED');
CREATE TYPE source_category AS ENUM (
  'JURNAL_ILMIAH', 'EBOOK_BUKU_TEKS', 'MATERI_DOSEN', 'ARTIKEL_ILMIAH', 'REGULASI_STANDAR'
);
CREATE TYPE conversion_status AS ENUM ('PENDING', 'EXTRACTING', 'EMBEDDING', 'READY', 'FAILED');
CREATE TYPE block_type AS ENUM ('HEADING', 'PARAGRAPH', 'LIST', 'IMAGE', 'TABLE', 'CODE');
CREATE TYPE report_reason AS ENUM ('COPYRIGHT', 'ABUSE', 'SPAM', 'OTHER');
CREATE TYPE report_status AS ENUM ('OPEN', 'REVIEWED', 'REMOVED');

CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  nim_nidn VARCHAR(30) NOT NULL UNIQUE,
  nama VARCHAR(150) NOT NULL,
  email VARCHAR(255) UNIQUE,
  role user_role NOT NULL,
  password_hash VARCHAR(255),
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

CREATE TABLE materials (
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

CREATE TABLE documents (
  id VARCHAR(30) PRIMARY KEY,
  jenis doc_type NOT NULL,
  kategori_source source_category,
  status doc_status NOT NULL,
  judul VARCHAR(255) NOT NULL,
  raw_markdown TEXT,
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

CREATE INDEX idx_documents_material    ON documents (material_id);
CREATE INDEX idx_documents_course      ON documents (course_id);
CREATE INDEX idx_documents_department  ON documents (department_id);
CREATE INDEX idx_documents_faculty     ON documents (faculty_id);
CREATE INDEX idx_documents_type_status ON documents (jenis, status);
CREATE INDEX idx_documents_stars       ON documents (stars_count DESC);
CREATE INDEX idx_documents_hidden      ON documents (is_hidden);
CREATE INDEX idx_documents_search      ON documents USING GIN (search_vector);
CREATE INDEX idx_documents_title_trgm  ON documents USING GIN (judul gin_trgm_ops);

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

CREATE TABLE source_blocks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  document_id VARCHAR(30) NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  client_block_id VARCHAR(50) NOT NULL,
  block_type block_type NOT NULL,
  heading VARCHAR(255),
  markdown TEXT,
  text_content TEXT,
  asset_url TEXT,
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
CREATE TABLE summary_sentences (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  document_id VARCHAR(30) NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  client_sentence_id VARCHAR(50) NOT NULL,
  block_type block_type NOT NULL DEFAULT 'PARAGRAPH',
  order_index INT NOT NULL,
  sentence_text TEXT,
  markdown TEXT,
  image_url TEXT,
  caption TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (document_id, client_sentence_id),
  UNIQUE (document_id, order_index),
  UNIQUE (id, document_id),
  CONSTRAINT chk_sentence_image CHECK (block_type <> 'IMAGE' OR image_url IS NOT NULL)
);

CREATE INDEX idx_sentences_document_order ON summary_sentences (document_id, order_index);

CREATE TABLE summary_source_references (
  summary_id VARCHAR(30) NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  source_id  VARCHAR(30) NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  PRIMARY KEY (summary_id, source_id),
  CONSTRAINT chk_ref_not_self CHECK (summary_id <> source_id)
);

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
CREATE UNIQUE INDEX uq_links_primary
  ON sentence_source_links (summary_sentence_id) WHERE is_primary = TRUE;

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

CREATE TABLE document_stars (
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  document_id VARCHAR(30) NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  PRIMARY KEY (user_id, document_id)
);

CREATE INDEX idx_stars_document ON document_stars (document_id);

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

CREATE TABLE document_tags (
  document_id VARCHAR(30) NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  tag VARCHAR(50) NOT NULL,
  PRIMARY KEY (document_id, tag)
);

CREATE INDEX idx_document_tags_tag ON document_tags (tag);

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

### 6.3 Constraint yang Sering Lupa

- `documents.status` **tidak punya default**; service wajib set `PUBLISHED` untuk Summary dan `UNVALIDATED/APPROVED` untuk Source.
- Summary dengan file: `raw_markdown` boleh NULL saat insert, asalkan `original_object_key` terisi; CHECK mengizinkan.
- `source_blocks` dan `summary_sentences` punya unique `(document_id, order_index)`; worker harus memberi order unik.
- `sentence_source_links` memakai composite FK ke `(source_blocks.id, source_blocks.document_id)`; jangan hanya FK ke `id`.
- `library_index_terms` unik per `(normalized_term, COALESCE(course_id,''))`; jangan pakai `term UNIQUE`.
- `document_tags.tag` dan `user_custom_tags.tag_name` disimpan **lowercase** oleh service.
- `is_hidden` dipakai report/takedown; jangan hapus row Summary (audit tetap ada).

### 6.4 Seed

`prisma/seed.ts` wajib membuat:

| Data | Isi |
| :--- | :--- |
| Akun | 2 mahasiswa, 1 dosen |
| Hierarki | 1 fakultas, 1 jurusan, 2 matkul, 4 Official Tag |
| Source | 4–6 dokumen `APPROVED`, `READY`, dengan gambar + tabel |
| Summary | 8–12 dokumen `PUBLISHED`, merujuk Source |
| Library Index | 10–15 term |
| Stars | beberapa kombinasi user–dokumen |
| Labelled pairs | 30 pasangan di `fixtures/eval-pairs.json` |

Aturan seed:
- Idempoten (`upsert` berdasarkan ID tetap).
- Jangan membuat Source `UNVALIDATED` yang tidak punya isi.
- Jangan mengandalkan AI saat seed; gunakan data statis.
- Seed harus selesai < 30 detik.


---

## 7. API Contract (Detail Implementasi)

### 7.0 Konvensi

- Base URL: `/api/v1`.
- JSON camelCase; DB snake_case.
- Tanggal ISO 8601 UTC (`2026-11-30T10:00:00.000Z`).
- ID string; `documentId` = `SUM-...`/`SRC-...`; `userId` UUID.
- Auth: `Authorization: Bearer <accessToken>`.
- Content-Type:
  - JSON: `application/json`
  - Upload: `multipart/form-data`
  - Markdown download: `text/markdown`
- Semua response error memakai format master §8.3.
- Semua list memakai `Page<T>` (kecuali leaderboard/tree/trend).
- `requestId` dibuat middleware dan dikembalikan di header `X-Request-Id`.

### 7.1 Auth

#### `POST /auth/login`
**Body:**
```json
{ "nama": "Budi", "nim_nidn": "2510511119", "role": "MAHASISWA", "password": "opsional" }
```
**Validasi:**
- `nim_nidn` wajib, 3–30 karakter.
- `role` wajib `MAHASISWA|DOSEN`.
- `role` **harus sama** dengan `users.role`; jika beda → `403 AUTH_ROLE_MISMATCH`.
- `password` opsional untuk demo; jika `users.password_hash` ada, wajib cocok (Argon2id).
- User tidak ditemukan → `401 AUTH_INVALID_CREDENTIALS` (jangan bocorkan apakah NIM ada).

**Response 200:**
```json
{
  "accessToken": "eyJ...",
  "expiresIn": 900,
  "refreshToken": "rt_...",
  "user": {
    "id": "uuid", "nama": "Budi", "nimNidn": "2510511119",
    "role": "MAHASISWA", "email": null, "facultyId": "FAK-01", "departmentId": "JUR-01"
  }
}
```
**Efek:** simpan hash refresh token di `refresh_tokens`; audit `LOGIN` (tanpa token).

#### `POST /auth/refresh`
**Body:** `{ "refreshToken": "rt_..." }`
**Validasi:** token ada, belum revoked, belum expired, hash cocok.
**Response 200:** access token baru + refresh token baru (rotasi). Token lama di-revoke.
**Error:** `401 AUTH_TOKEN_EXPIRED` / `AUTH_INVALID_CREDENTIALS`.

#### `POST /auth/logout`
**Body:** `{ "refreshToken": "..." }`
**Efek:** revoke token; response `204`.
**Idempoten:** token sudah revoke → tetap `204`.

#### `GET /auth/me`
**Response 200:** `UserDto`.
**Error:** `401`.

### 7.2 Hierarki

#### `GET /hierarchy/tree?includeCounts=true`
**Response 200:**
```json
[
  { "id": "FAK-01", "nama": "Fakultas Ilmu Komputer", "level": "FACULTY",
    "children": [
      { "id": "JUR-01", "nama": "Informatika", "level": "DEPARTMENT",
        "children": [
          { "id": "MK-01", "nama": "AI & Deep Learning", "kode": "CS-301", "level": "COURSE",
            "children": [
              { "id": "MAT-02", "nama": "Transformer & Attention", "level": "MATERIAL", "counts": { "summaries": 4, "sources": 2 } }
            ] } ] } ] }
]
```
- `includeCounts` menghitung dokumen publik (`is_hidden=false`, Source `REJECTED` tidak dihitung).
- Cache Redis 60 detik (opsional).

#### `GET /faculties`, `/departments`, `/courses`, `/materials`
- `departments?facultyId=` wajib.
- `courses?departmentId=` wajib.
- `materials?courseId=` wajib.
- Jika parent tidak ada → `404`.
- Response array flat, urut `nama`.

#### `POST /materials` (DOSEN)
**Body:** `{ "courseId": "MK-01", "nama": "Transformer & Attention" }`
**Validasi:** course ada; nama 3–200; unik per course.
**Response 201:** `{ id, courseId, nama, createdBy, createdAt }`
**Error:** `403 FORBIDDEN_ROLE`, `409` duplikat, `404` course.

### 7.3 Dokumen

#### `GET /documents`
**Query:**

| Param | Tipe | Default | Catatan |
| :--- | :--- | :--- | :--- |
| `q` | string | — | min 2 char; judul, raw_markdown, tag, `[[term]]` |
| `jenis` | `SUMMARY\|SOURCE` | — | filter tipe |
| `status` | `PUBLISHED\|UNVALIDATED\|APPROVED\|REJECTED` | — | hanya valid untuk tipe terkait |
| `validation` | `all\|validated\|unvalidated` | `all` | alias status Source |
| `facultyId/departmentId/courseId/materialId` | string | — | filter hierarki |
| `tag` | string | — | `document_tags` |
| `sort` | `newest\|stars` | `newest` | |
| `page` | int | 1 | ≥1 |
| `limit` | int | 20 | 1–50 |
| `includeHidden` | bool | false | hanya author/dosen |

**Aturan:**
- Publik: `is_hidden=false`; Source `REJECTED` tidak muncul.
- `validation=validated` → Source `APPROVED`; `unvalidated` → Source `UNVALIDATED`.
- `q` yang mengandung `[[term]]` di-strip menjadi `term`; `#tag` mencari tag.
- Search memakai `search_vector` + `ILIKE judul` (trigram).
- Response `Page<DocumentCardDto>`.

**Response 200 (ringkas):**
```json
{
  "items": [{
    "id": "SUM-1", "jenis": "SUMMARY", "status": "PUBLISHED", "judul": "...",
    "kategoriSource": null, "author": { "id": "u1", "nama": "Budi", "role": "MAHASISWA" },
    "hierarchy": { "facultyId": "FAK-01", "facultyNama": "FIK", "departmentId": "JUR-01", "departmentNama": "Informatika", "courseId": "MK-01", "courseNama": "AI", "materialId": "MAT-02", "materialNama": "Transformer" },
    "starsCount": 12, "starred": false, "tags": ["final-exam"], "preview": "...",
    "conversionStatus": "READY", "createdAt": "...", "updatedAt": "..."
  }],
  "total": 1, "page": 1, "limit": 20, "totalPages": 1
}
```
`starred` dihitung untuk user yang login; publik false.

#### `POST /documents`
**Content-Type:** `multipart/form-data`.

| Field | Wajib | Catatan |
| :--- | :--- | :--- |
| `file` | kondisional | `.pdf/.docx/.md/.txt`, ≤25 MB |
| `jenis` | ya | `SUMMARY\|SOURCE` |
| `kategoriSource` | jika Source | enum |
| `judul` | ya | 3–255 |
| `contentMarkdown` | kondisional | jika tanpa file |
| `facultyId/departmentId/courseId/materialId` | ya | harus konsisten |
| `tags` | tidak | comma-separated; lowercase |
| `sourceIds` | jika Summary | JSON array string; ≥1 |

**Validasi berurutan:**
1. Auth + role.
2. `jenis` valid.
3. Hierarki lengkap + konsisten → `HIERARCHY_MISMATCH`.
4. `file` atau `contentMarkdown` ada → `DOCUMENT_CONTENT_REQUIRED`.
5. File: ekstensi + magic bytes + size → `UPLOAD_*`.
6. Source: kategori wajib → `SOURCE_CATEGORY_REQUIRED` (gunakan `chk_source_category`).
7. Source: status dipaksa (dosen `APPROVED`, mahasiswa `UNVALIDATED`).
8. Summary: `sourceIds` ≥1; semua Source `APPROVED` + `READY` → `SUMMARY_REQUIRES_SOURCE`/`SOURCE_NOT_READY`; tidak boleh `sourceId == summaryId`.
9. Simpan dokumen + referensi + tags dalam satu transaksi.
10. Jika ada file: upload original ke S3, buat `ingestion_jobs`, enqueue BullMQ, `conversion_status=PENDING`, response `202`.
11. Jika tanpa file: parse Markdown sinkron menjadi `summary_sentences` (Summary) atau `source_blocks` (Source), embedding async, response `201` dengan `conversionStatus=READY` (Summary) atau `EMBEDDING` (Source).

**Response 202 (file):**
```json
{ "documentId": "SRC-2", "status": "UNVALIDATED", "conversionStatus": "PENDING", "jobId": "job_1", "pollUrl": "/api/v1/documents/SRC-2/status" }
```
**Response 201 (tanpa file):**
```json
{ "documentId": "SUM-2", "status": "PUBLISHED", "conversionStatus": "READY", "jobId": null, "pollUrl": null }
```
**Error:** `401`, `403`, `404` hierarki, `409` duplikat judul? (tidak wajib), `413`, `415`, `422`.

#### `GET /documents/:id`
**Akses:** publik untuk dokumen publik; `UNVALIDATED` boleh dibaca semua user login; `REJECTED`/hidden hanya author/dosen.
**Response:** `DocumentDetailDto` (metadata + `rawMarkdown` + `assets` + `sourceIds` + blocks/sentences bila READY).
**Error:** `404 DOC_NOT_FOUND` (jangan bocorkan dokumen hidden ke publik).

#### `GET /documents/:id/reader-context`
Ini endpoint terpenting untuk frontend. **Satu call** mengembalikan:
- `document` (ringkas)
- `sentences[]` (Summary) atau `blocks[]` (Source)
- `sources[]` untuk Summary: semua Source rujukan + blocks.

**Aturan:**
- Jika `conversion_status != READY` → `409 DOCUMENT_NOT_READY`.
- Untuk Summary: hanya Source `APPROVED` yang dikembalikan; Source `REJECTED/hidden` diberi `status` dan `blocks: []` + `unavailable: true`.
- `assetUrl` di block memakai URL stabil, bukan presigned.
- Urutkan `order_index` ascending.
- Jangan mengembalikan `embedding`/`search_vector`/internal fields.

**Response 200 (ringkas):**
```json
{
  "document": { "id": "SUM-1", "jenis": "SUMMARY", "status": "PUBLISHED", "judul": "...", "author": { "id": "u1", "nama": "Budi", "role": "MAHASISWA" } },
  "sentences": [
    { "id": "s1", "clientSentenceId": "s1", "blockType": "PARAGRAPH", "orderIndex": 0,
      "text": "The [[Transformer]] ...", "links": [{ "sourceId": "SRC-1", "blockId": "b3", "confidence": 0.91, "isPrimary": true }] }
  ],
  "sources": [
    { "id": "SRC-1", "judul": "...", "status": "APPROVED", "unavailable": false,
      "blocks": [{ "id": "b3", "clientBlockId": "b3", "blockType": "PARAGRAPH", "heading": "Attention", "text": "...", "orderIndex": 3 }] }
  ]
}
```

#### `GET /documents/:id/status`
**Akses:** author/dosen.
**Response 200:**
```json
{ "documentId": "SRC-2", "conversionStatus": "EXTRACTING", "progress": 45, "error": null, "jobState": "active", "updatedAt": "..." }
```
- `progress` opsional 0–100; jika tidak tersedia, `null`.
- `jobState` dari BullMQ (`waiting|active|completed|failed|delayed`).
- Frontend polling 1.5–2 detik; jangan cache.

#### `POST /documents/:id/star` / `DELETE /documents/:id/star`
**Aturan:**
- Dokumen harus publik (`is_hidden=false`, Source bukan `REJECTED`).
- Insert `document_stars` + `UPDATE documents SET stars_count = stars_count + 1` dalam transaksi.
- Jika sudah ada → `200` dengan `starred:true`, **jangan** tambah count.
- Unstar: delete + decrement (tidak di bawah 0).
**Response:** `{ "starsCount": 13, "starred": true }`.

#### `GET /documents/:id/download/original`
- Jika `original_object_key` null → `404 ORIGINAL_NOT_AVAILABLE`.
- Response:
```json
{ "url": "https://s3...presigned", "filename": "slide.pdf", "expiresAt": "..." }
```
- TTL 10 menit.

#### `GET /documents/:id/download/markdown`
- Response file `text/markdown; charset=utf-8` dengan `Content-Disposition: attachment; filename="<judul>.md"`.
- Isi = `raw_markdown` (gambar memakai URL stabil).
- Jika `raw_markdown` null → `409 DOCUMENT_NOT_READY`.

#### `GET /documents/:id/assets/:assetId`
- Cari `document_assets` dengan `id=assetId` dan `document_id=:id`.
- Akses: `APPROVED` → publik; `UNVALIDATED` → login; `hidden/REJECTED` → 404.
- Response `302 Location: <presigned>`; TTL 10 menit.
- Jangan cache 302 terlalu lama; `Cache-Control: private, max-age=60`.

#### `PATCH /documents/:id/sentences/:sentenceId/links`
**Akses:** author Summary.
**Body:**
```json
{ "links": [ { "sourceId": "SRC-1", "blockId": "uuid-block", "isPrimary": true } ] }
```
**Validasi:**
- Summary milik user.
- Source termasuk `summary_source_references` dan `APPROVED`.
- Block milik Source tersebut.
- Minimal 1 link; maksimal 5.
- Tepat 1 `isPrimary=true` (jika tidak, link pertama jadi primary).
**Efek:** hapus link lama untuk sentence, insert baru, set `confidence=1.0` untuk manual, audit `RELINK`.
**Response:** `SentenceDto` terbaru.

### 7.4 Approval

#### `GET /approval/queue?page=&limit=`
**Akses:** DOSEN.
**Response:** `Page<DocumentCardDto>` dengan `status=UNVALIDATED`, `jenis=SOURCE`, `is_hidden=false`.
**Urut:** `created_at ASC` (FIFO).
**Catatan:** mahasiswa **tidak** memakai endpoint ini; lihat `GET /documents?jenis=SOURCE&status=UNVALIDATED`.

#### `POST /approval/:id/approve`
**Akses:** DOSEN.
**Validasi:** dokumen ada, `jenis=SOURCE`, `status=UNVALIDATED`.
**Efek:** `status=APPROVED`, audit `SOURCE_APPROVE` (`prev=UNVALIDATED`, `new=APPROVED`).
**Response 200:** `{ "id": "...", "status": "APPROVED", "audited": true }`.
**Idempoten:** sudah `APPROVED` → `200 VALIDATION_ALREADY_DONE` (bukan 500).

#### `POST /approval/:id/reject`
**Body:** `{ "reason": "..." }` wajib 5–500 char.
**Efek:** `status=REJECTED`, audit `SOURCE_REJECT`, simpan alasan di metadata.
**Catatan:** link Summary lama ke Source ini tetap ada; reader menampilkan `unavailable`.

### 7.5 AI

#### `GET /ai/search?term=&documentId=&courseId=&materialId=`
**Akses:** login.
**Algoritma:**
1. Normalisasi term (`trim`, lowercase, collapse spaces).
2. L0: cari `library_index_terms` dengan `normalized_term` sama dan scope cocok (course/material). Jika ketemu → hit L0, `hit_count++`.
3. L1: cari Source `APPROVED`, `READY`, `is_hidden=false` di `material_id` aktif; lexical + vector; ambil top 1.
4. L2: sama, scope `course_id`.
5. Jika tidak ada → `hit=false`, `canEscalate=true`.
**Response 200:**
```json
{
  "term": "Attention Mechanism", "level": 1, "hit": true, "confidence": 0.87,
  "definition": "Mekanisme ...", "excerpt": "Attention(Q,K,V)=...",
  "source": { "id": "SRC-1", "judul": "Buku Ajar DL", "courseId": "MK-01", "materialId": "MAT-02" },
  "blockId": "b3",
  "alternatives": [{ "sourceId": "SRC-2", "blockId": "b7", "excerpt": "...", "confidence": 0.71 }],
  "canEscalate": false, "cached": false
}
```
**Aturan:**
- `definition` untuk L0 dari cache; L1/L2 dari excerpt + LLM (jika tersedia) atau excerpt saja.
- Jangan memanggil LLM jika `confidence < 0.5`; kembalikan excerpt.
- Jika AI down → tetap lexical; `cached=false`.
- `term` kosong/<2 char → `400`.

#### `POST /ai/search/other-course`
**Body:** `{ "term": "...", "courseId": "MK-02" }`
**Akses:** login.
**Efek:** jalankan L3 hanya pada course tsb; response sama; `level=3`.
**Error:** course tidak ada → `404`.

#### `GET /ai/recommend?departmentId=&courseId=&q=`
**Akses:** login.
**Aturan:**
- Scope **satu department**; cross-course allowed.
- Ambil Source `APPROVED/READY` dan `UNVALIDATED` (bukan `REJECTED/hidden`).
- Skor: `sameCourse ? 58 : 42` + lexical match (max 38) + vector (max 20), clamp 99.
- Urut: validated dulu, lalu skor descending.
- `q` = judul + isi Summary (opsional).
**Response:**
```json
{
  "scope": { "departmentId": "JUR-01", "departmentName": "Informatika" },
  "validated": [{ "documentId": "SRC-1", "judul": "...", "courseId": "MK-01", "materialId": "MAT-02", "kategoriSource": "EBOOK_BUKU_TEKS", "score": 91, "matchedTerms": ["transformer"], "sameCourse": true }],
  "unvalidated": [{ "documentId": "SRC-9", "judul": "...", "courseId": "MK-01", "materialId": "MAT-03", "kategoriSource": "MATERI_DOSEN" }]
}
```

#### `POST /ai/auto-tag`
**Body:** `{ "text": "...", "documentId": "opsional" }`
**Aturan:**
- Ambil term dari `library_index_terms` (scope course jika `documentId` ada).
- Regex word-boundary, case-insensitive; jangan menimpa `[[...]]` yang sudah ada.
- Maksimal 50 penggantian.
- Tidak memanggil LLM.
**Response:** `{ "taggedText": "...", "terms": [{ "term": "...", "start": 10, "end": 25 }] }`.
**Error:** text kosong → `400`; text >100k char → `413`.

### 7.6 Library Index

| Endpoint | Metode | Akses | Detail |
| :--- | :--- | :--- | :--- |
| `/library-index` | GET | login | `q?, courseId?, materialId?, page, limit`; `Page<LibraryIndexItem>` |
| `/library-index/:id` | GET | login | detail + source + block |
| `/library-index` | POST | DOSEN | `{term, definition, sourceId, blockId, courseId?, materialId?}`; validasi source `APPROVED`, block milik source |
| `/library-index/:id` | PATCH | DOSEN | `{definition?, courseId?, materialId?}` |
| `/library-index/:id` | DELETE | DOSEN | hapus cache |

**Upsert saat user mengonfirmasi hasil AI:**
- Endpoint: `POST /ai/search/confirm` (sudah ada di master §6.8).
- Body: `{ term, sourceId, blockId, definition?, courseId?, materialId? }`.
- Validasi: Source `APPROVED`, block milik Source, term 2–120 char.
- Upsert `library_index_terms`; `confidence=1.0`; `hit_count=0`; `created_by=userId`.
- Response: `LibraryIndexItem`.
- Ini satu-satunya jalan bagi mahasiswa untuk menumbuhkan cache; jangan buka `POST /library-index` untuk mahasiswa.
- Dosen tetap bisa membuat definisi manual via `POST /library-index`.

**Response 200:**
```json
{ "id": "li_1", "term": "Attention Mechanism", "definition": "...", "sourceId": "SRC-1", "sourceJudul": "...", "blockId": "b3", "courseId": "MK-01", "materialId": "MAT-02", "confidence": 1.0, "hitCount": 0 }
```

### 7.7 Leaderboard

#### `GET /leaderboards?scope=general|context&courseId=&materialId=&limit=10`
**Aturan:**
- `general`: seluruh dokumen publik.
- `context`: wajib `courseId` atau `materialId`.
- Exclude `REJECTED`, `is_hidden=true`, `conversion_status != READY`.
- Urut `stars_count DESC`, tie-break `created_at ASC`.
- `limit` 1–50.
**Response:**
```json
{ "scope": "general", "items": [{ "rank": 1, "documentId": "SUM-1", "judul": "...", "jenis": "SUMMARY", "starsCount": 48, "author": { "id": "u1", "nama": "Budi", "role": "MAHASISWA" }, "hierarchy": { "courseNama": "AI", "materialNama": "Transformer" } }] }
```

### 7.8 Save List

| Endpoint | Metode | Body | Response |
| :--- | :--- | :--- | :--- |
| `/save-list` | GET | — | `{ items: [{ saveListId, document: DocumentCardDto, tags: [{id, tagName}] }] }` |
| `/save-list` | POST | `{documentId}` | `201` item; idempoten |
| `/save-list/:documentId` | DELETE | — | `204`; idempoten |
| `/save-list/tags` | GET | — | `[{id, tagName}]` |
| `/save-list/tags` | POST | `{tagName}` | `201`; lowercase; unik per user |
| `/save-list/tags/:tagId` | DELETE | — | `204`; hapus assignment dulu |
| `/save-list/:documentId/tags` | POST | `{tagIds: []}` | assign |
| `/save-list/:documentId/tags` | DELETE | `{tagIds: []}` | unassign |

**Aturan:** semua scoped `user_id`; user lain → `404` (bukan `403`, agar tidak bocor).

### 7.9 Reports

| Endpoint | Metode | Akses | Body |
| :--- | :--- | :--- | :--- |
| `/reports` | POST | login | `{documentId, reason, details?}` |
| `/reports` | GET | DOSEN | `?status=OPEN` |
| `/reports/:id/resolve` | POST | DOSEN | `{action: "REVIEWED"|"REMOVED"}` |

**REMOVED:** set `documents.is_hidden=TRUE`, `hidden_reason`, `hidden_at`; audit `REPORT_REMOVE`.
**REVIEWED:** hanya status report; dokumen tetap.
**Idempoten:** resolve dua kali → `409` atau `200` dengan status akhir.

**Detail `POST /reports`:**
- Body: `{ "documentId": "SRC-1", "reason": "COPYRIGHT|ABUSE|SPAM|OTHER", "details": "..." }`.
- Tolak laporan ke dokumen sendiri (`403 FORBIDDEN`).
- Maksimal 1 report `OPEN` per user/dokumen (`409 REPORT_DUPLICATE`).
- Dokumen hidden/rejected → `404 DOC_NOT_FOUND`.
- Response `201`: `{ "id": "uuid", "status": "OPEN" }`; audit `REPORT_CREATE`.

### 7.10 Health

`GET /health` → `{ "status": "ok", "db": "ok", "redis": "ok", "storage": "ok" }`; jika salah satu gagal → `503`.

---

## 8. Business Rules & Enforcement Matrix

| # | Aturan | Enforce di | Test |
| :--- | :--- | :--- | :--- |
| 1 | Summary bukan Source | DB CHECK + service | `jenis` immutable |
| 2 | Summary status `PUBLISHED` | DB CHECK | create summary |
| 3 | Source dosen `APPROVED` | service | login dosen |
| 4 | Source mahasiswa `UNVALIDATED` | service | login mahasiswa |
| 5 | Summary ≥1 Source `APPROVED` + `READY` | service transaksi | publish tanpa source |
| 6 | Source `UNVALIDATED` tidak bisa dirujuk | service + query filter | sourceIds berisi unvalidated |
| 7 | `REJECTED` hilang dari publik | query filter | list/detail |
| 8 | Official Tag wajib | DB NOT NULL + service | create tanpa material |
| 9 | Hierarki konsisten | service | mismatch |
| 10 | Dosen tidak edit/hapus Summary | tidak ada endpoint + guard | request manual |
| 11 | Role tidak bisa ganti | auth guard + ignore body | request role DOSEN |
| 12 | Star idempoten | PK + transaksi | dobel star |
| 13 | Save list privat | where user_id | akses user lain |
| 14 | Rekomendasi dua grup | service | unvalidated disabled |
| 15 | Library index upsert | service | confirm definition |
| 16 | Relink author only | guard | user lain |
| 17 | Trend agregat | service | tidak ada data individu |
| 18 | Audit transisi | service | cek `audit_logs` |
| 19 | Hidden tidak tampil | query filter | report REMOVED |
| 20 | Asset access | guard + presign | unvalidated/rejected |

**Pola implementasi:**
- Gunakan `Prisma.$transaction` untuk: publish Summary + references + sentences; star + count; approve + audit; reject + audit; relink + audit.
- Jangan mengandalkan `onDelete: Cascade` untuk audit; audit harus tetap ada (FK `SET NULL`).
- Semua service mengembalikan DTO, bukan entity Prisma mentah.


---

## 9. Ingestion Worker (Detail)

### 9.1 Job Model

**Queue:** `ingestion`.
**Job name:** `convert-document`.
**Payload:**
```json
{ "documentId": "SRC-2", "jobRecordId": "uuid", "attempt": 1 }
```
**Job options:**
```ts
{ attempts: 3, backoff: { type: 'exponential', delay: 5000 }, removeOnComplete: 100, removeOnFail: 500 }
```
**State yang ditulis ke `ingestion_jobs`:**
`QUEUED → EXTRACTING → EMBEDDING → READY|FAILED`.
**Progress:** `job.progress(percent)`; API membaca `jobState` + `progress` dari BullMQ.

### 9.2 Pipeline Orchestrator

```
1. load document (jenis, original_object_key, mime)
2. if no file → parse contentMarkdown (already handled by API) → skip to embedding
3. set EXTRACTING; download original from S3
4. detect type by magic bytes (bukan hanya ekstensi)
5. parse:
   - docx → mammoth HTML + images
   - pdf  → pdfjs text + images + tables
   - md   → remark AST
   - txt  → paragraph split
6. upload assets; build blocks in document order
7. compose raw_markdown
8. persist blocks + markdown (transaction)
9. set EMBEDDING; embed text blocks
10. if document is SUMMARY → generate sentence links
11. set READY; audit; job complete
```

**Idempotensi:**
- Sebelum menulis, hapus `source_blocks` + `document_assets` lama untuk `documentId`.
- Hapus objek S3 lama yang tidak lagi direferensikan (best-effort).
- Jangan membuat `documents` baru.
- Jika retry, `attempt` naik; state kembali `EXTRACTING`.

### 9.3 DOCX (Mammoth)

```ts
const result = await mammoth.convertToHtml(
  { buffer },
  {
    styleMap: [
      "p[style-name='Heading 1'] => h1:fresh",
      "p[style-name='Heading 2'] => h2:fresh",
      "p[style-name='Heading 3'] => h3:fresh",
      "table => table"
    ],
    convertImage: mammoth.images.imgElement(async (image) => {
      const buffer = await image.read('base64');
      const asset = await assets.upload(documentId, Buffer.from(buffer, 'base64'), image.contentType);
      return { src: asset.stableUrl };
    })
  }
);
```

**Aturan:**
- `image.read('base64')` mempertahankan byte asli; jangan resize.
- `asset.stableUrl` = `/api/v1/documents/{docId}/assets/{assetId}`.
- HTML → blocks:
  - `h1/h2/h3` → `HEADING`
  - `p` → `PARAGRAPH`
  - `ul/ol` → `LIST`
  - `img` → `IMAGE` (caption dari alt)
  - `table` → `TABLE` (GFM)
  - `pre/code` → `CODE`
- Jangan menyimpan HTML mentah ke `raw_markdown`; konversi ke Markdown.
- Jika Mammoth gagal pada gambar, jangan gagalkan seluruh dokumen; catat warning + lanjut teks.

### 9.4 PDF (pdfjs-dist + pdf-lib)

**Teks:**
- Untuk setiap halaman:
  - `page.getTextContent()` → item `str`, `transform` (x,y), `width`, `height`.
  - Kelompokkan item berdasarkan `y` (toleransi 2–3 px) menjadi baris.
  - Gabungkan baris menjadi paragraf berdasarkan gap vertikal dan heading font size.
- Simpan `pageNumber` di metadata block (opsional) untuk provenance.

**Gambar:**
- `page.getOperatorList()`; untuk `OPS.paintImageXObject`, ambil nama objek.
- `page.objs.get(name)` → `{ data, width, height, kind }`.
- Decode ke PNG/JPEG; jika `kind` JPX/JBIG2 dan browser tidak mendukung, simpan asli + buat PNG turunan.
- Posisi: gunakan `transform`/`bbox` dari operator; urutkan dengan teks berdasarkan Y.
- Jangan mengekstrak logo/header/footer berulang jika ukurannya sangat kecil (<32 px) — opsional, catat di metadata.

**Tabel:**
- Deteksi kolom: clustering x-coordinate dari item teks; jika ≥2 kolom stabil dan ada baris berulang → table.
- Bangun GFM table; jika confidence rendah, simpan sebagai `PARAGRAPH` + `metadata.tableConfidence=low`.
- Jangan menebak merged cell; gunakan teks sel apa adanya.

**PDF scan:**
- Jika total teks < 20 karakter dan tidak ada gambar teks → `FAILED` dengan `conversion_error = "Scanned PDF: paste Markdown manually"`.
- Jangan gunakan OCR (out of scope).

### 9.5 Tabel (Aturan Umum)

- Satu tabel = satu `source_block` bertipe `TABLE`.
- `markdown` = GFM table; `text_content` = gabungan teks sel (untuk embedding).
- `caption` dari teks tepat di atas/bawah tabel jika terdeteksi.
- Jangan memecah tabel menjadi kalimat.
- Escape `|` dalam sel menjadi `\|`; baris baru dalam sel menjadi `<br>`.

### 9.6 Gambar & Storage

**Key S3:**
```
originals/{documentId}/{uuid}-{sanitizedFilename}
documents/{documentId}/assets/{assetId}.{ext}
```
**Metadata `document_assets`:**
- `bucket`, `object_key`, `mime_type`, `size_bytes`, `width`, `height`, `checksum` (SHA-256).
- `checksum` untuk deduplikasi dalam dokumen yang sama.

**Aturan:**
- Jangan menyimpan presigned URL di DB.
- `asset_url` di block = URL stabil API.
- Jika format asli tidak didukung `<img>` (EMF/WMF/JPX), simpan asli + turunan PNG; `metadata.displayDerivative=true`.
- Batas ukuran total aset per dokumen: 100 MB; jika lewat, gagalkan dengan `INGESTION_FAILED` dan minta upload lebih kecil.

### 9.7 Markdown Composition

- Iterasi blocks `order_index`:
  - `HEADING` → `#` sesuai level
  - `PARAGRAPH` → teks + `\n\n`
  - `LIST` → `- item`
  - `IMAGE` → `![caption](stableUrl)`
  - `TABLE` → GFM
  - `CODE` → fenced code
- `raw_markdown` harus deterministik; escape karakter Markdown pada teks biasa.
- Jangan menyertakan `embedding`/`id` internal.

### 9.8 Retry, Failure, dan Batas

| Kondisi | Aksi |
| :--- | :--- |
| File corrupt | `FAILED` permanen; jangan retry 3x sia-sia (detect early) |
| S3 error sementara | retry |
| Parser error pada 1 gambar | warning + lanjut |
| Parser error total | retry; setelah 3x `FAILED` |
| Timeout >5 menit | `FAILED`; job dihentikan |
| PDF terkunci | `FAILED` dengan pesan jelas |
| Ukuran >25 MB | ditolak di API, bukan worker |

**Fallback UI:** `FAILED` → frontend menawarkan paste Markdown lewat `PATCH /documents/:id/content` (ada di master §6.8).
- Body `{contentMarkdown}` (author/dosen), **hanya** jika `conversion_status = FAILED`; selain itu `409 INVALID_STATE`.
- Set `raw_markdown`, parse ke `source_blocks`/`summary_sentences`, embedding async, `conversion_status = READY`; audit `CONTENT_REPLACED`.
- File asli yang gagal **tetap** tersimpan dan tetap bisa diunduh.

### 9.9 Fixtures Wajib

Buat di `apps/worker/test/fixtures/`:

| File | Isi |
| :--- | :--- |
| `simple.docx` | 3 paragraf, 1 heading |
| `image-table.docx` | 2 gambar PNG + 1 tabel 3x3 |
| `simple.pdf` | 1 halaman teks |
| `image-table.pdf` | teks + 1 gambar + 1 tabel |
| `scanned.pdf` | gambar-only (harus FAILED graceful) |
| `sample.md` / `sample.txt` | markdown/plain |

Test harus memverifikasi:
- jumlah `IMAGE`/`TABLE` block;
- `raw_markdown` mengandung `![` dan `|`;
- `asset_url` valid;
- tidak ada duplikasi saat retry.


---

## 10. Embedding & Sentence Linking

### 10.1 Embedding

**Model:** 768 dimensi (`text-embedding-004` atau ekuivalen). Simpan di `source_blocks.embedding vector(768)`.

| Aturan | Detail |
| :--- | :--- |
| Yang di-embed | `HEADING`, `PARAGRAPH`, `LIST`, `TABLE` (pakai `text_content`) |
| Tidak di-embed | `IMAGE` (tidak ada teks) |
| Batch | 64 blok per request |
| Input maksimum | 2000 karakter per blok (potong di batas kata) |
| Retry | 3x dengan backoff; jika gagal total → `EMBEDDING` tetap `FAILED`? **Tidak** — blok tanpa embedding tetap `READY`, hanya tidak ikut vector search |
| Idempotensi | Update `embedding` per `id`; jangan insert ulang |

**Penting:** kegagalan embedding **tidak boleh** menggagalkan seluruh dokumen. Teks tetap bisa dibaca, lexical search tetap jalan.

### 10.2 Sentence Linking (Summary)

Untuk setiap `summary_sentences` bertipe teks:

1. Ambil kandidat blok dari Source rujukan (`summary_source_references`) yang `APPROVED` + `READY`, hanya `HEADING/PARAGRAPH/LIST/TABLE`.
2. Hitung skor:
   - `lexical` = cosine TF-IDF / trigram similarity (0–1)
   - `vector` = `1 - (embedding <=> queryEmbedding)` (0–1)
   - `final = 0.4 * lexical + 0.6 * vector`
3. Ambil top-3 kandidat; simpan yang `final ≥ 0.45`.
4. `is_primary = true` untuk skor tertinggi **per source**; total hanya satu primary per kalimat (unique partial index).
5. Jika tidak ada kandidat ≥ 0.45 → tidak ada link; frontend menampilkan "no source match" dan mengizinkan relink manual.

**Query vector (SQL):**
```sql
SELECT id, document_id,
       1 - (embedding <=> $1::vector) AS vector_score
FROM source_blocks
WHERE document_id = ANY($2::varchar[])
  AND block_type <> 'IMAGE'
  AND embedding IS NOT NULL
ORDER BY embedding <=> $1::vector
LIMIT 20;
```

**Kenapa composite FK penting:** link harus menunjuk blok yang benar-benar milik Source yang dirujuk; FK `(target_block_id, source_document_id)` mencegah link silang.

### 10.3 Relink Manual

- Endpoint `PATCH /documents/:id/sentences/:sentenceId/links`.
- Hapus semua link lama untuk kalimat itu, insert baru.
- `confidence = 1.000` untuk pilihan manual.
- Audit `RELINK` dengan metadata `{ sentenceId, oldLinks, newLinks }`.
- Hanya author Summary; dosen **tidak** boleh.

---

## 11. AI Layer (Detail)

### 11.1 Prinsip

1. **AI bukan sumber kebenaran.** Selalu ada fallback deterministik (lexical).
2. **AI tidak boleh mengarang sumber.** Setiap hasil harus menunjuk `sourceId` + `blockId` yang nyata.
3. **Biaya dijaga.** Cache L0 di DB, cache respons di Redis 10 menit.
4. **Privasi.** Hanya kirim term + excerpt pendek (≤500 char), bukan dokumen penuh.

### 11.2 L0 — Library Index

```
normalize(term) = lowercase, trim, collapse spaces, hapus tanda baca tepi
```

Query:
```sql
SELECT * FROM library_index_terms
WHERE normalized_term = $1
  AND (course_id = $2 OR course_id IS NULL)
  AND (material_id = $3 OR material_id IS NULL)
ORDER BY (course_id IS NOT NULL) DESC, confidence DESC
LIMIT 1;
```

- Hit → `hit_count = hit_count + 1` (async, jangan blokir response).
- `definition` dikembalikan apa adanya; **jangan** panggil LLM lagi.
- Target latency ≤50 ms.

### 11.3 L1/L2/L3 — Hybrid Search

| Level | Scope | Query |
| :--- | :--- | :--- |
| L1 | `material_id` sama | source APPROVED + READY |
| L2 | `course_id` sama | source APPROVED + READY |
| L3 | `course_id` pilihan user | source APPROVED + READY |

**Skor gabungan:**
```
lexical = GREATEST(
  similarity(text_content, $term),           -- pg_trgm
  ts_rank(search_vector, plainto_tsquery($term))
)
vector = 1 - (embedding <=> $emb)
score  = 0.4 * lexical + 0.6 * vector
```

**Threshold:** `score ≥ 0.62` untuk dianggap hit.
**Alternatives:** maksimal 3 blok berikutnya (score ≥ 0.5).
**Definition:** jika `AI_API_KEY` ada, minta LLM merangkum excerpt ≤ 40 kata; jika gagal/timeout (2s), kembalikan excerpt mentah.

### 11.4 Recommendation Scoring

```
score = base (sameCourse ? 58 : 42)
      + min(38, lexicalMatches * 6)     // jumlah term unik yang cocok di judul+excerpt
      + min(20, round(vectorScore * 20))
clamp 0..99
```

- `matchedTerms` = maksimal 8 term yang cocok.
- `validated` harus `APPROVED` + `READY`; `unvalidated` cukup `UNVALIDATED`.
- **Jangan pernah** masukkan `REJECTED`/hidden.
- Batas: 20 validated + 10 unvalidated.

### 11.5 Auto-Tag

```ts
const terms = await libraryIndex.findForCourse(documentId);
const sorted = terms.sort((a, b) => b.term.length - a.term.length); // terpanjang dulu
```

- Regex: `\b(term)\b` case-insensitive, escape regex.
- Lewati posisi yang sudah berada di dalam `[[...]]`.
- Maksimal 50 penggantian; sisanya dilaporkan di `truncated: true`.
- Tidak memanggil LLM → deterministik, bisa di-unit-test.

### 11.6 Trend & Problem Detection

Deterministik, **tanpa** LLM:

| Output | Algoritma |
| :--- | :--- |
| `keywords` | Tokenisasi → stopword removal (ID+EN) → TF-IDF → top 10 |
| `crucialSentences` | Kalimat dengan jumlah link Source terbanyak, tie-break `confidence` rata-rata → top 5 |
| `problems` | Regex pola kesulitan + kalimat dengan rata-rata `confidence < 0.5` → top 5 |

- Scope: `general` (semua), `course`, `material`.
- Hanya Summary `PUBLISHED` + `is_hidden=false`.
- Cache Redis 1 jam, key `trend:{scope}:{id}`.
- **Tidak** memakai data perilaku user (klik, waktu baca) — hanya konten.

### 11.7 Timeout & Circuit Breaker

| Operasi | Timeout | Fallback |
| :--- | :--- | :--- |
| LLM definition | 2 s | excerpt mentah |
| Embedding query | 1.5 s | lexical saja |
| Embedding batch (worker) | 30 s | tandai blok tanpa embedding |

Jika 5 kegagalan LLM berturut-turut → buka circuit 60 detik, langsung fallback.

---

## 12. Keamanan (Detail Implementasi)

### 12.1 Auth Flow

```
POST /auth/login
  → verifikasi user + role cocok
  → accessToken (15m, JWT HS256)
  → refreshToken (opaque 32-byte, disimpan hash SHA-256)
POST /auth/refresh
  → cek hash + expiry + revoked
  → revoke lama, terbitkan pasangan baru (rotasi)
POST /auth/logout
  → revoke refresh token
```

**Jangan** menyimpan access token di DB. **Jangan** menaruh `password_hash` di response.

### 12.2 Guards

```ts
@UseGuards(JwtAuthGuard)                  // semua endpoint privat
@UseGuards(JwtAuthGuard, RolesGuard)
@Roles('DOSEN')                           // approval, materials POST, library-index write, reports
```

- `RolesGuard` membaca `request.user.role` dari JWT, **bukan** dari body/query.
- `@Public()` untuk login, refresh, health, `/documents` GET publik (opsional auth untuk `starred`).

### 12.3 Upload Security

1. Cek `Content-Length` ≤ 25 MB sebelum buffering.
2. Cek ekstensi allowlist.
3. Cek **magic bytes**:
   - PDF: `25 50 44 46` (`%PDF`)
   - DOCX: `50 4B 03 04` (ZIP) + `[Content_Types].xml`
   - MD/TXT: tidak ada magic; batasi MIME `text/*`.
4. Tolak PDF terenkripsi (`pdfjs` `getDocument` gagal password).
5. Simpan nama file asli yang sudah disanitasi (`[^a-zA-Z0-9._-]` → `_`).
6. Jangan pernah mengeksekusi konten; tidak ada `eval`/shell.

### 12.4 Sanitasi Markdown

- Simpan Markdown **mentah** dari user (agar bisa diedit), tetapi:
  - Saat render di server (jika ada) dan di klien, gunakan `rehype-sanitize`.
  - Tolak `javascript:`, `data:text/html`, `<script>`, `on*=` pada link/gambar.
  - Hanya izinkan skema `http`, `https`, dan path relatif `/api/v1/...`.
- Backend **wajib** memvalidasi URL gambar: hanya boleh URL internal `/api/v1/documents/.../assets/...` atau `https://` (untuk seed).
- Untuk endpoint yang mengembalikan `rawMarkdown`, set header `Content-Type: text/markdown` (bukan HTML) agar tidak dieksekusi browser.

### 12.5 Rate Limit

| Endpoint | Limit |
| :--- | :--- |
| `/auth/login` | 5/menit/IP + 20/jam/IP |
| `/ai/*` | 30/menit/user |
| `/documents` POST | 10/jam/user |
| `/reports` POST | 5/jam/user |
| `/documents/:id/star` | 60/menit/user |

Implementasi: `@nestjs/throttler` + Redis storage agar konsisten antar instance.

### 12.6 Assets & Presigned URL

- Bucket **private**; tidak ada public read policy.
- `GET /documents/:id/assets/:assetId` → cek akses → `302` ke presigned (TTL 600 s).
- Presigned dibuat **on demand**, tidak disimpan.
- `Cache-Control: private, max-age=60` pada 302 (agar browser tidak request berulang tapi tetap cepat kedaluwarsa).

### 12.7 Audit

Wajib dicatat:

| Action | Entity |
| :--- | :--- |
| `LOGIN`, `LOGOUT` | USER |
| `DOCUMENT_CREATE`, `CONTENT_REPLACED` | DOCUMENT |
| `SOURCE_APPROVE`, `SOURCE_REJECT` | DOCUMENT |
| `RELINK` | SENTENCE |
| `REPORT_CREATE`, `REPORT_RESOLVE`, `REPORT_REMOVE` | REPORT |
| `MATERIAL_CREATE` | MATERIAL |
| `LIBRARY_INDEX_CREATE/UPDATE/DELETE` | LIBRARY_INDEX |

`audit_logs.metadata` menyimpan detail (alasan reject, link lama/baru), **bukan** token/password.

---

## 13. Testing (Backend & Worker)

### 13.1 Unit

| Modul | Kasus |
| :--- | :--- |
| Auth | login sukses, role mismatch, token expired, refresh rotasi, logout idempoten |
| Hierarchy | mismatch fakultas/jurusan/matkul/tag |
| Documents | summary tanpa source, source tanpa kategori, jenis immutable |
| Approval | approve idempoten, reject wajib alasan, mahasiswa ditolak |
| Stars | dobel star, unstar di 0 |
| Save list | isolasi antar user |
| AI | L0 hit, threshold, fallback lexical, auto-tag tidak menimpa `[[..]]` |
| Trend | stopword, top-N, cache key |

### 13.2 Integration (Testcontainers)

- PostgreSQL 16 + pgvector, Redis 7, MinIO.
- Skenario: migrate dari kosong → seed → login → upload `.docx` bergambar → job → `READY` → reader-context memuat `IMAGE` + `TABLE`.
- Skenario: upload Source mahasiswa → `UNVALIDATED` → approve dosen → Summary bisa merujuk.
- Skenario: Summary publish dengan Source `UNVALIDATED` → `422`.
- Skenario: report → REMOVED → dokumen hilang dari list & leaderboard.

### 13.3 Contract Test

- Generate OpenAPI dari Nest; bandingkan dengan `packages/shared` (zio/tsd atau snapshot).
- Setiap DTO punya test validasi (`class-validator`).

### 13.4 Security Test

- XSS payload di `contentMarkdown` → tersimpan tapi tidak tereksekusi (sanitize di render).
- Upload file `.exe` dengan MIME `application/pdf` → `415`.
- Akses `assetId` dokumen `REJECTED` → `404`.
- Mahasiswa memanggil `/approval/queue` → `403`.

### 13.5 Performance

- `EXPLAIN ANALYZE` untuk: list dokumen dengan filter, vector search top-10, reader-context.
- Target: vector search ≤200 ms pada 10k blok; reader-context ≤300 ms.


---

## 14. Konteks Silang: Apa yang Frontend Lakukan dengan API Ini

Bagian ini mencegah kesalahpahaman. Untuk setiap endpoint penting, ini **persis** yang dilakukan frontend.

| Endpoint | Frontend memakai untuk | Yang tidak boleh backend lakukan |
| :--- | :--- | :--- |
| `POST /auth/login` | Simpan access token di memori, refresh token di storage aman; tampilkan error per `code` | Jangan kirim `password_hash`, jangan izinkan role berbeda |
| `GET /hierarchy/tree` | Render tree 4 tingkat + badge count | Jangan kirim node kosong tanpa `children` (pakai `[]`) |
| `GET /documents` | Grid + filter + pagination + sort | Jangan kembalikan `REJECTED/hidden` ke publik |
| `POST /documents` | Multipart; lalu polling status | Jangan balas `200` untuk upload file (harus `202`) |
| `GET /documents/:id/reader-context` | **Satu-satunya** sumber data reader | Jangan pecah jadi banyak request; jangan presigned di `assetUrl` |
| `GET /documents/:id/status` | Polling 1.5–2 s | Jangan cache/stale; jangan error saat `FAILED` (kembalikan state) |
| `GET /documents/:id/assets/:assetId` | `<img src>` langsung | Jangan 302 ke URL yang butuh header auth |
| `PATCH /.../links` | Koreksi link dari reader | Jangan izinkan user lain |
| `GET /ai/search` | Popover definisi | Jangan `500` saat AI down; fallback lexical |
| `POST /ai/search/confirm` | Tombol “Use this definition” | Jangan buat duplikat term per course |
| `GET /ai/recommend` | Panel upload dua grup | Jangan campur unvalidated ke validated |
| `POST /ai/auto-tag` | Tombol auto-tag editor | Jangan panggil LLM (harus cepat & deterministik) |
| `GET /trends` | Panel trend dashboard | Jangan kirim data per user |
| `GET /library-index` | Modal browse | Jangan bocorkan definisi Source `REJECTED` |
| `GET /leaderboards` | Dua panel leaderboard | Jangan hitung ulang tiap request (pakai `stars_count`) |
| `POST/DELETE /save-list` | Save list + tag | Jangan bocorkan item user lain |
| `GET /reports` | Halaman dosen | Jangan tampilkan ke mahasiswa |

### 14.1 Bentuk Data yang Harus Stabil

Frontend akan mengandalkan field berikut; **jangan rename** tanpa memperbarui master §8 + `packages/shared`:

- `DocumentCardDto`: `id, jenis, status, judul, author{id,nama,role}, hierarchy{...8 field...}, starsCount, starred, tags, preview, conversionStatus`
- `BlockDto`: `id, clientBlockId, blockType, heading, markdown, text, assetUrl, caption, orderIndex`
- `SentenceDto`: `id, clientSentenceId, blockType, orderIndex, text, markdown, imageUrl, caption, links[]`
- `ReaderContextDto`: `document, sentences[], sources[{id, judul, status, unavailable, blocks[]}]`
- `AiSearchResult`: `term, level, hit, confidence, definition, excerpt, source{...}, blockId, alternatives[], canEscalate, cached`
- `RecommendationDto`: `scope, validated[], unvalidated[]`

### 14.2 Perilaku yang Diuji Bersama

1. Upload `.docx` bergambar → frontend menampilkan `<figure>` pada posisi yang sama seperti dokumen asli.
2. Source `UNVALIDATED` **muncul** di list (dengan badge) tetapi **tidak muncul** di picker rujukan.
3. Setelah dosen approve di tab lain, refresh picker menampilkan Source tersebut sebagai selectable.
4. `FAILED` → tombol paste Markdown memanggil `PATCH /documents/:id/content` dan berhasil.
5. Star dua kali tidak menaikkan `starsCount` dua kali.

---

## 15. Urutan Implementasi & Checklist Backend

### 15.1 Hari 1–2: Fondasi

- [ ] `docker-compose.yml`: postgres+pgvector, redis, minio.
- [ ] Init NestJS + Prisma; `schema.prisma` + migrasi raw SQL (extensions, enum, tabel, index, CHECK).
- [ ] `prisma migrate deploy` bersih dari kosong.
- [ ] `seed.ts` idempoten.
- [ ] `packages/shared`: enum, DTO, error codes.
- [ ] Health check.
- [ ] Global exception filter + `requestId`.

### 15.2 Hari 2–3: Auth & Hierarchy

- [ ] Login/refresh/logout/me; Argon2id opsional.
- [ ] Role mismatch check.
- [ ] `RolesGuard` + test.
- [ ] Tree + list endpoints + count.
- [ ] `POST /materials` (dosen).

### 15.3 Hari 3–4: Documents & Upload

- [ ] `GET /documents` dengan semua filter + pagination + `starred`.
- [ ] `POST /documents` multipart + validasi berurutan.
- [ ] Upload original ke S3.
- [ ] `ingestion_jobs` + enqueue BullMQ.
- [ ] `GET /documents/:id`, `/status`, `/assets/:assetId`.
- [ ] Star/unstar idempoten.

### 15.4 Hari 4–6: Worker (paling berisiko — kerjakan awal)

- [ ] Queue consumer + state transitions.
- [ ] DOCX parser + image extraction + table → GFM.
- [ ] PDF parser + text grouping + image XObject + table heuristic.
- [ ] MD/TXT parser.
- [ ] Upload aset + `document_assets`.
- [ ] Compose `raw_markdown`.
- [ ] Idempotensi retry.
- [ ] Fixtures + test jumlah `IMAGE`/`TABLE`.

### 15.5 Hari 6–7: Reader & Links

- [ ] `reader-context` (Summary + Source blocks dalam satu call).
- [ ] Embedding batch.
- [ ] Sentence linking + top-3 + primary.
- [ ] `PATCH /links` (relink) + audit.

### 15.6 Hari 7–8: AI & Library Index

- [ ] L0 lookup + `hit_count`.
- [ ] L1/L2 hybrid search + threshold.
- [ ] L3 other-course.
- [ ] `POST /ai/search/confirm` upsert.
- [ ] `GET /ai/recommend` dua grup.
- [ ] `POST /ai/auto-tag`.
- [ ] `GET /trends` + cache.
- [ ] Library index CRUD (dosen).

### 15.7 Hari 8–9: Approval, Leaderboard, Save List, Report

- [ ] Queue + approve/reject + audit + idempoten.
- [ ] Leaderboard general/context.
- [ ] Save list + personal tags.
- [ ] Reports + resolve + hide.
- [ ] Download original/markdown.
- [ ] `PATCH /documents/:id/content` fallback.

### 15.8 Hari 9–10: Stabilisasi

- [ ] Semua test hijau.
- [ ] Swagger lengkap.
- [ ] `EXPLAIN ANALYZE` untuk query berat.
- [ ] Rate limit + helmet + CORS.
- [ ] Seed final + 30 labelled pairs.
- [ ] Evaluasi Top-1/Top-3.

---

## 16. Definition of Done Backend (Detail)

### 16.1 Wajib Lulus

```bash
docker compose up -d
pnpm prisma migrate deploy
pnpm prisma db seed
pnpm --filter api test
pnpm --filter worker test
pnpm --filter api lint
pnpm --filter api build
```

### 16.2 Bukti Fungsional yang Harus Ada

| # | Bukti |
| :--- | :--- |
| 1 | `GET /health` → semua `ok` |
| 2 | Login mahasiswa & dosen; role mismatch ditolak |
| 3 | Upload `image-table.docx` → `READY`; `reader-context` memuat 2 `IMAGE` + 1 `TABLE` |
| 4 | `raw_markdown` memuat `![` dan `|` |
| 5 | Retry job tidak menduplikasi blok |
| 6 | Source mahasiswa `UNVALIDATED`; approve dosen → `APPROVED` |
| 7 | Summary tanpa Source approved → `422 SUMMARY_REQUIRES_SOURCE` |
| 8 | Summary dengan Source `PENDING` → `422 SOURCE_NOT_READY` |
| 9 | Star dobel → `starsCount` tidak naik dua kali |
| 10 | Leaderboard general vs context berbeda dan benar |
| 11 | L0 hit ≤50 ms; L1 dengan threshold; fallback lexical saat AI dimatikan |
| 12 | Auto-tag tidak menimpa `[[...]]` |
| 13 | Report REMOVED → dokumen hilang dari list, detail, asset, leaderboard |
| 14 | `PATCH /documents/:id/content` hanya saat `FAILED` |
| 15 | Akses asset `REJECTED` → `404` |
| 16 | `audit_logs` memuat approve/reject/relink/report |

### 16.3 Larangan

- Jangan commit `.env` atau secret.
- Jangan `prisma db push` ke DB bersama.
- Jangan mengubah `packages/shared` tanpa persetujuan frontend.
- Jangan menambah endpoint di luar master tanpa memperbarui master §6.8 dan §8.
- Jangan menonaktifkan test agar CI hijau.

---

## 17. Ringkasan Kontrak dengan Frontend (Satu Halaman)

```
AUTH
  POST /auth/login            → { accessToken, expiresIn, refreshToken, user }
  POST /auth/refresh          → { accessToken, expiresIn, refreshToken }
  POST /auth/logout           → 204
  GET  /auth/me               → User

HIERARCHY
  GET /hierarchy/tree?includeCounts=true
  GET /faculties | /departments?facultyId | /courses?departmentId | /materials?courseId
  POST /materials             (DOSEN)

DOCUMENTS
  GET  /documents             (q, jenis, status, validation, facultyId..., tag, sort, page, limit)
  POST /documents             (multipart) → 202 file / 201 markdown
  GET  /documents/:id
  GET  /documents/:id/reader-context
  GET  /documents/:id/status
  POST|DELETE /documents/:id/star
  GET  /documents/:id/download/original
  GET  /documents/:id/download/markdown
  GET  /documents/:id/assets/:assetId     → 302
  PATCH /documents/:id/sentences/:sentenceId/links
  PATCH /documents/:id/content            (FAILED only)
  POST /reports

APPROVAL (DOSEN)
  GET  /approval/queue
  POST /approval/:id/approve
  POST /approval/:id/reject

AI
  GET  /ai/search
  POST /ai/search/other-course
  POST /ai/search/confirm
  GET  /ai/recommend
  POST /ai/auto-tag
  GET  /trends

LIBRARY INDEX
  GET  /library-index | /library-index/:id
  POST /library-index (DOSEN) | PATCH | DELETE

STARS / LEADERBOARD
  GET  /leaderboards?scope=general|context

SAVE LIST
  GET|POST /save-list ; DELETE /save-list/:documentId
  GET|POST /save-list/tags ; DELETE /save-list/tags/:tagId
  POST|DELETE /save-list/:documentId/tags

REPORTS (DOSEN untuk GET/resolve)
  POST /reports ; GET /reports ; POST /reports/:id/resolve

HEALTH
  GET /health
```

**Setiap endpoint di atas wajib ada di Swagger, punya DTO tervalidasi, dan punya test. Tidak ada endpoint “bonus” tanpa update master.**
