<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>EduNilai — Portal Nilai &amp; Hasil Belajar Murid</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js"></script>
  <script src="https://apis.google.com/js/api.js"></script>
  <script src="https://accounts.google.com/gsi/client"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    body {
      font-family: 'Inter', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    }
    .table-scroll::-webkit-scrollbar {
      height: 8px;
      width: 8px;
    }
    .table-scroll::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
    .table-scroll::-webkit-scrollbar-track {
      background: #f1f5f9;
      border-radius: 9999px;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased min-h-screen flex flex-col">
  <!-- Notifikasi Toast / Message Box -->
  <div id="toastContainer" class="fixed top-4 right-4 z-50 flex flex-col gap-2 max-w-sm w-full px-4 sm:px-0 pointer-events-none"></div>

  <!-- Modal Konfirmasi Kustom (Pengganti confirm()) -->
  <div id="confirmModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/50 backdrop-blur-xs p-4">
    <div class="bg-white rounded-2xl shadow-xl border border-slate-200 max-w-md w-full p-6">
      <h3 id="confirmModalTitle" class="text-lg font-bold text-slate-900">Konfirmasi Tindakan</h3>
      <p id="confirmModalMessage" class="text-sm text-slate-600 mt-2 leading-relaxed"></p>
      <div class="mt-6 flex items-center justify-end gap-3">
        <button id="confirmCancelBtn" type="button" class="px-4 py-2.5 rounded-xl border border-slate-300 text-slate-700 text-sm font-semibold hover:bg-slate-50 transition">
          Batal
        </button>
        <button id="confirmOkBtn" type="button" class="px-4 py-2.5 rounded-xl bg-rose-600 text-white text-sm font-semibold hover:bg-rose-700 transition shadow-sm">
          Ya, Lanjutkan
        </button>
      </div>
    </div>
  </div>

  <!-- Navbar Utama -->
  <header class="bg-white border-b border-slate-200 sticky top-0 z-30 shadow-2xs">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-3">
      <div class="flex items-center gap-3 min-w-0">
        <div class="w-10 h-10 rounded-xl bg-indigo-600 text-white flex items-center justify-center font-extrabold text-lg shadow-sm shrink-0">
          EN
        </div>
        <div class="min-w-0">
          <div class="flex items-center gap-2">
            <span class="font-bold text-slate-900 text-base sm:text-lg truncate">EduNilai</span>
            <span id="cloudSyncBadge" class="hidden sm:inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-medium bg-emerald-50 text-emerald-700 border border-emerald-200">
              <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
              Siap Digunakan
            </span>
          </div>
          <p class="text-xs text-slate-500 truncate">Portal Nilai &amp; Hasil Belajar Murid</p>
        </div>
      </div>

      <!-- Navigasi Mode -->
      <nav class="flex items-center gap-1.5 sm:gap-2 shrink-0" aria-label="Navigasi Utama">
        <button
          id="navStudentBtn"
          type="button"
          onclick="switchView('student')"
          class="px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold transition flex items-center gap-1.5 bg-indigo-600 text-white shadow-xs"
        >
          <span>Portal Murid</span>
        </button>
        <button
          id="navTeacherBtn"
          type="button"
          onclick="switchView('teacher')"
          class="px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold transition flex items-center gap-1.5 bg-slate-100 text-slate-700 hover:bg-slate-200"
        >
          <span>Panel Guru</span>
        </button>
        <button
          id="navAdminBtn"
          type="button"
          onclick="switchView('admin')"
          class="px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold transition flex items-center gap-1.5 bg-slate-100 text-slate-700 hover:bg-slate-200"
        >
          <span>Admin</span>
        </button>
      </nav>
    </div>
  </header>

  <!-- Konten Utama -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8">
    <!-- ==================== VIEW 1: PORTAL MURID ==================== -->
    <section id="studentView" class="space-y-6">
      <div class="bg-gradient-to-br from-indigo-600 via-indigo-700 to-slate-900 text-white rounded-2xl p-6 sm:p-8 shadow-md">
        <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-6">
          <div class="space-y-2 max-w-2xl">
            <span class="inline-flex items-center px-3 py-1 rounded-full text-xs font-semibold bg-white/15 text-indigo-100">
              Akses Terbuka Hasil Belajar
            </span>
            <h1 class="text-2xl sm:text-3xl font-extrabold tracking-tight">
              Portal Nilai &amp; Hasil Belajar Murid
            </h1>
            <p class="text-sm sm:text-base text-indigo-100/90 leading-relaxed">
              Pilih nama murid atau cari berdasarkan NISN untuk melihat rekap Nilai Harian (H1–H5), ASTSGs, ASASGs, nilai akhir, predikat, dan capaian tiap elemen pembelajaran.
            </p>
          </div>

          <div class="bg-white/10 backdrop-blur-xs border border-white/15 rounded-2xl p-4 sm:p-5 w-full lg:w-96 space-y-3">
            <div>
              <label for="studentSelect" class="block text-xs font-semibold uppercase tracking-wider text-indigo-100 mb-1.5">
                Pilih Murid
              </label>
              <select
                id="studentSelect"
                onchange="handleStudentSelectChange()"
                class="w-full rounded-xl bg-white text-slate-900 px-3.5 py-2.5 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-amber-300"
              ></select>
            </div>
            <div>
              <label for="studentNisnSearch" class="block text-xs font-semibold uppercase tracking-wider text-indigo-100 mb-1.5">
                Cari Cepat NISN / Nama
              </label>
              <div class="flex gap-2">
                <input
                  id="studentNisnSearch"
                  type="text"
                  placeholder="Contoh: 2026001 atau Aulia"
                  onkeydown="if(event.key==='Enter'){event.preventDefault();searchStudentByNisnOrName();}"
                  class="flex-1 rounded-xl bg-white text-slate-900 px-3.5 py-2 text-sm placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-amber-300"
                />
                <button
                  type="button"
                  onclick="searchStudentByNisnOrName()"
                  class="px-3.5 py-2 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-semibold text-sm transition shrink-0"
                >
                  Cari
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Ringkasan Profil & Nilai Murid -->
      <div id="studentReportContainer" class="space-y-6"></div>
    </section>

    <!-- ==================== VIEW 2: LOGIN GURU & PANEL GURU ==================== -->
    <section id="teacherView" class="hidden space-y-6">
      <!-- Form Login Guru (Hanya Username & Kata Sandi) -->
      <div id="teacherLoginCard" class="max-w-md mx-auto bg-white rounded-2xl border border-slate-200 shadow-sm p-6 sm:p-8">
        <div class="text-center mb-6">
          <div class="w-12 h-12 rounded-2xl bg-indigo-50 text-indigo-600 flex items-center justify-center mx-auto mb-3 font-bold text-xl">
            PG
          </div>
          <h2 class="text-xl font-bold text-slate-900">Login Panel Guru</h2>
          <p class="text-sm text-slate-500 mt-1">
            Masuk menggunakan akun guru untuk mengaktifkan elemen pembelajaran dan mengelola nilai murid.
          </p>
        </div>

        <form id="teacherLoginForm" onsubmit="handleTeacherLogin(event)" class="space-y-4">
          <div>
            <label for="teacherUsernameInput" class="block text-sm font-semibold text-slate-700 mb-1">
              Username Guru
            </label>
            <input
              id="teacherUsernameInput"
              type="text"
              required
              placeholder="Contoh: guru.sari"
              class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
            />
          </div>
          <div>
            <label for="teacherPasswordInput" class="block text-sm font-semibold text-slate-700 mb-1">
              Kata Sandi
            </label>
            <input
              id="teacherPasswordInput"
              type="password"
              required
              placeholder="Masukkan kata sandi"
              class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
            />
          </div>
          <button
            type="submit"
            class="w-full py-2.5 px-4 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-semibold text-sm transition shadow-xs"
          >
            Masuk ke Panel Guru
          </button>
        </form>

        <div class="mt-5 pt-4 border-t border-slate-100 text-xs text-slate-500 space-y-1">
          <p class="font-semibold text-slate-600">Akun Contoh:</p>
          <p>Username: <span class="font-mono text-slate-700">guru.sari</span> &bull; Sandi: <span class="font-mono text-slate-700">guru123</span></p>
          <p>Username: <span class="font-mono text-slate-700">guru.budi</span> &bull; Sandi: <span class="font-mono text-slate-700">guru123</span></p>
        </div>
      </div>

      <!-- Workspace Panel Guru Setelah Login -->
      <div id="teacherWorkspace" class="hidden space-y-6">
        <!-- Header Guru & Elemen Pembelajaran Aktif -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs space-y-4">
          <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
            <div>
              <div class="flex items-center gap-2 flex-wrap">
                <span class="px-2.5 py-1 rounded-full text-xs font-semibold bg-indigo-50 text-indigo-700 border border-indigo-200">
                  Guru Aktif
                </span>
                <span id="teacherActiveNameBadge" class="text-lg font-bold text-slate-900">-</span>
              </div>
              <p id="teacherActiveMetaText" class="text-xs sm:text-sm text-slate-500 mt-1"></p>
            </div>
            <button
              type="button"
              onclick="handleTeacherLogout()"
              class="px-4 py-2 rounded-xl border border-slate-300 hover:bg-slate-50 text-slate-700 text-sm font-semibold transition self-start sm:self-auto"
            >
              Keluar
            </button>
          </div>

          <!-- Bar Elemen Pembelajaran Aktif -->
          <div class="bg-indigo-50/70 border border-indigo-200/80 rounded-2xl p-4 space-y-3">
            <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3">
              <div>
                <span class="text-xs font-semibold uppercase tracking-wider text-indigo-700">Elemen Pembelajaran Aktif</span>
                <p id="activeElementDisplay" class="text-base font-bold text-slate-900 mt-0.5">-</p>
              </div>
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-2">
                <select
                  id="activeElementSelect"
                  onchange="setActiveLearningElement(this.value)"
                  class="rounded-xl border border-indigo-200 bg-white px-3 py-2 text-sm font-medium text-slate-800 focus:outline-none focus:ring-2 focus:ring-indigo-500"
                ></select>
                <button
                  type="button"
                  onclick="syncActiveElementToInputs()"
                  class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs sm:text-sm font-semibold transition shrink-0"
                >
                  Terapkan ke Form &amp; Filter
                </button>
              </div>
            </div>
            <div id="activeElementChips" class="flex flex-wrap gap-2"></div>
          </div>
        </div>

        <!-- Statistik Ringkas Guru -->
        <div id="teacherStatsGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-4"></div>

        <!-- Form Input / Edit Nilai -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
            <div>
              <h3 id="gradeFormTitle" class="text-lg font-bold text-slate-900">Input Nilai Murid</h3>
              <p class="text-xs text-slate-500 mt-0.5">
                Isi Nilai Harian 1–5 serta ASTSGs dan ASASGs (rentang 0–100). Nilai akhir dihitung otomatis.
              </p>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <button
                id="toggleClassGradeViewBtn"
                type="button"
                onclick="toggleClassGradeInputPanel()"
                class="px-3.5 py-1.5 rounded-xl bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 text-xs font-semibold transition"
              >
                Input Nilai Tiap Kelas
              </button>
              <button
                type="button"
                onclick="resetGradeForm()"
                class="px-3.5 py-1.5 rounded-xl border border-slate-200 hover:bg-slate-50 text-xs font-semibold text-slate-600 transition"
              >
                Reset Form
              </button>
            </div>
          </div>

          <!-- Penampil Input Nilai Tiap Kelas -->
          <div id="classGradeInputPanel" class="hidden mb-5 rounded-2xl border border-indigo-200 bg-indigo-50/50 p-4 space-y-4">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
              <div>
                <h4 class="text-sm font-bold text-slate-900">Penampil Input Nilai Tiap Kelas</h4>
                <p id="classGradePanelSubtitle" class="text-xs text-slate-600 mt-0.5">
                  Pilih kelas untuk menampilkan daftar murid dan mengisi nilai secara langsung per kelas.
                </p>
              </div>
              <div class="flex flex-wrap items-center gap-2">
                <select
                  id="classGradeSelect"
                  onchange="handleClassGradeSelectChange(this.value)"
                  class="rounded-xl border border-indigo-200 bg-white px-3 py-1.5 text-xs sm:text-sm font-semibold text-slate-800 focus:outline-none focus:ring-2 focus:ring-indigo-500"
                ></select>
                <button
                  type="button"
                  onclick="saveAllClassGrades()"
                  class="px-3.5 py-1.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold transition shadow-2xs"
                >
                  Simpan Semua Nilai Kelas
                </button>
              </div>
            </div>

            <div id="classGradeQuickButtons" class="flex flex-wrap gap-2"></div>

            <div class="table-scroll overflow-x-auto border border-indigo-200/80 rounded-xl bg-white">
              <table class="min-w-full divide-y divide-slate-200 text-xs sm:text-sm">
                <thead class="bg-slate-50 text-slate-700 font-semibold">
                  <tr>
                    <th class="px-3 py-2.5 text-left">Murid</th>
                    <th class="px-2 py-2.5 text-center">H1</th>
                    <th class="px-2 py-2.5 text-center">H2</th>
                    <th class="px-2 py-2.5 text-center">H3</th>
                    <th class="px-2 py-2.5 text-center">H4</th>
                    <th class="px-2 py-2.5 text-center">H5</th>
                    <th class="px-2 py-2.5 text-center">ASTS</th>
                    <th class="px-2 py-2.5 text-center">ASAS</th>
                    <th class="px-3 py-2.5 text-center">Akhir</th>
                    <th class="px-3 py-2.5 text-right">Aksi</th>
                  </tr>
                </thead>
                <tbody id="classGradeInputTableBody" class="divide-y divide-slate-100 bg-white"></tbody>
              </table>
            </div>
          </div>

          <form id="gradeForm" onsubmit="handleGradeFormSubmit(event)" class="space-y-4">
            <input type="hidden" id="editingGradeId" value="" />

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
              <div>
                <label for="gradeStudentSelect" class="block text-xs font-semibold text-slate-700 mb-1">
                  Murid
                </label>
                <select
                  id="gradeStudentSelect"
                  required
                  onchange="handleGradeStudentChange()"
                  class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
                ></select>
              </div>

              <div>
                <label for="gradeElementInput" class="block text-xs font-semibold text-slate-700 mb-1">
                  Elemen Pembelajaran
                </label>
                <input
                  id="gradeElementInput"
                  type="text"
                  required
                  list="learningElementSuggestions"
                  placeholder="Contoh: Bilangan & Operasi Hitung"
                  class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
                />
                <datalist id="learningElementSuggestions"></datalist>
              </div>

              <div>
                <label for="gradeSemesterSelect" class="block text-xs font-semibold text-slate-700 mb-1">
                  Semester
                </label>
                <select
                  id="gradeSemesterSelect"
                  onchange="updateLiveGradeCalculator()"
                  class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
                >
                  <option value="Ganjil">Ganjil</option>
                  <option value="Genap">Genap</option>
                </select>
              </div>

              <div>
                <label for="gradeNoteInput" class="block text-xs font-semibold text-slate-700 mb-1">
                  Catatan Capaian (Opsional)
                </label>
                <input
                  id="gradeNoteInput"
                  type="text"
                  placeholder="Catatan singkat perkembangan murid"
                  class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
                />
              </div>
            </div>

            <!-- Nilai Harian 1-5 + ASTSGs + ASASGs -->
            <div class="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-7 gap-3 pt-1">
              <div>
                <label for="gradeDaily1Input" class="block text-xs font-semibold text-slate-700 mb-1">Harian 1</label>
                <input id="gradeDaily1Input" type="number" min="0" max="100" step="0.1" value="0" oninput="updateLiveGradeCalculator()" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
              </div>
              <div>
                <label for="gradeDaily2Input" class="block text-xs font-semibold text-slate-700 mb-1">Harian 2</label>
                <input id="gradeDaily2Input" type="number" min="0" max="100" step="0.1" value="0" oninput="updateLiveGradeCalculator()" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
              </div>
              <div>
                <label for="gradeDaily3Input" class="block text-xs font-semibold text-slate-700 mb-1">Harian 3</label>
                <input id="gradeDaily3Input" type="number" min="0" max="100" step="0.1" value="0" oninput="updateLiveGradeCalculator()" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
              </div>
              <div>
                <label for="gradeDaily4Input" class="block text-xs font-semibold text-slate-700 mb-1">Harian 4</label>
                <input id="gradeDaily4Input" type="number" min="0" max="100" step="0.1" value="0" oninput="updateLiveGradeCalculator()" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
              </div>
              <div>
                <label for="gradeDaily5Input" class="block text-xs font-semibold text-slate-700 mb-1">Harian 5</label>
                <input id="gradeDaily5Input" type="number" min="0" max="100" step="0.1" value="0" oninput="updateLiveGradeCalculator()" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
              </div>
              <div>
                <label for="gradeAstsgsInput" class="block text-xs font-semibold text-indigo-700 mb-1">ASTSGs</label>
                <input id="gradeAstsgsInput" type="number" min="0" max="100" step="0.1" value="0" oninput="updateLiveGradeCalculator()" class="w-full rounded-xl border border-indigo-300 bg-indigo-50/40 px-3 py-2 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
              </div>
              <div>
                <label for="gradeAsasgsInput" class="block text-xs font-semibold text-indigo-700 mb-1">ASASGs</label>
                <input id="gradeAsasgsInput" type="number" min="0" max="100" step="0.1" value="0" oninput="updateLiveGradeCalculator()" class="w-full rounded-xl border border-indigo-300 bg-indigo-50/40 px-3 py-2 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
              </div>
            </div>

            <!-- Kalkulator Nilai Akhir Langsung & Tombol Simpan -->
            <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 pt-3 border-t border-slate-100">
              <div class="flex items-center gap-3 flex-wrap">
                <span class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Nilai Akhir:</span>
                <span id="liveFinalScorePreview" class="text-xl font-extrabold text-indigo-700">0.0</span>
                <span id="livePredicatePreview" class="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-semibold bg-rose-100 text-rose-800 border border-rose-200">
                  D &middot; Perlu Bimbingan
                </span>
              </div>

              <div class="flex items-center gap-2.5">
                <button
                  type="submit"
                  class="px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold transition shadow-xs"
                >
                  Simpan Nilai
                </button>
              </div>
            </div>
          </form>
        </div>

        <!-- Impor / Ekspor Nilai Excel & CSV -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs space-y-4">
          <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3">
            <div>
              <h3 class="text-base font-bold text-slate-900">Impor &amp; Ekspor Data Nilai (Excel / CSV)</h3>
              <p id="gradesExcelHintText" class="text-xs text-slate-500 mt-0.5">
                Kolom didukung: NISN / Nama Murid, Elemen Pembelajaran, Semester, Harian 1–5, ASTSGs, ASASGs, Catatan.
              </p>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <button
                type="button"
                onclick="downloadGradesTemplate()"
                class="px-3.5 py-2 rounded-xl border border-slate-300 hover:bg-slate-50 text-xs font-semibold text-slate-700 transition"
              >
                Unduh Template
              </button>
              <button
                type="button"
                onclick="exportFilteredGradesToExcel()"
                class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold transition"
              >
                Ekspor Nilai (.xlsx)
              </button>
              <label class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold transition cursor-pointer">
                <span>Impor File Nilai</span>
                <input
                  id="gradesExcelFileInput"
                  type="file"
                  accept=".xlsx,.xls,.csv"
                  onchange="handleGradesExcelFileSelect(event)"
                  class="hidden"
                />
              </label>
            </div>
          </div>

          <div id="gradesImportPreviewContainer" class="hidden border border-indigo-100 bg-indigo-50/40 rounded-xl p-4 space-y-3"></div>
        </div>

        <!-- Filter & Tabel Rekap Nilai Guru -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs space-y-4">
          <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-3">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 flex-1">
              <div>
                <label for="filterTeacherSearch" class="block text-xs font-semibold text-slate-600 mb-1">Cari Murid / NISN</label>
                <input
                  id="filterTeacherSearch"
                  type="text"
                  placeholder="Ketik nama atau NISN..."
                  oninput="renderTeacherGradesTable()"
                  class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
                />
              </div>
              <div>
                <label for="filterTeacherElement" class="block text-xs font-semibold text-slate-600 mb-1">Elemen Pembelajaran</label>
                <select
                  id="filterTeacherElement"
                  onchange="renderTeacherGradesTable()"
                  class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
                ></select>
              </div>
              <div>
                <label for="filterTeacherSemester" class="block text-xs font-semibold text-slate-600 mb-1">Semester</label>
                <select
                  id="filterTeacherSemester"
                  onchange="updateLiveGradeCalculator(); renderTeacherGradesTable();"
                  class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
                >
                  <option value="ALL">Semua Semester</option>
                  <option value="Ganjil">Ganjil</option>
                  <option value="Genap">Genap</option>
                </select>
              </div>
              <div class="flex items-end">
                <button
                  type="button"
                  onclick="resetTeacherFilters()"
                  class="w-full px-3.5 py-2 rounded-xl border border-slate-300 hover:bg-slate-50 text-xs font-semibold text-slate-700 transition"
                >
                  Reset Filter
                </button>
              </div>
            </div>
          </div>

          <div class="table-scroll overflow-x-auto border border-slate-200 rounded-xl">
            <table class="min-w-full divide-y divide-slate-200 text-xs sm:text-sm">
              <thead class="bg-slate-50 text-slate-700 font-semibold">
                <tr>
                  <th class="px-3 py-3 text-left">Murid</th>
                  <th class="px-3 py-3 text-left">Elemen Pembelajaran</th>
                  <th class="px-3 py-3 text-center">Sem</th>
                  <th class="px-2.5 py-3 text-center">H1</th>
                  <th class="px-2.5 py-3 text-center">H2</th>
                  <th class="px-2.5 py-3 text-center">H3</th>
                  <th class="px-2.5 py-3 text-center">H4</th>
                  <th class="px-2.5 py-3 text-center">H5</th>
                  <th id="teacherHeaderAsts" class="px-2.5 py-3 text-center">ASTSGs</th>
                  <th id="teacherHeaderAsas" class="px-2.5 py-3 text-center">ASASGs</th>
                  <th class="px-3 py-3 text-center">Nilai Akhir</th>
                  <th class="px-3 py-3 text-center">Predikat</th>
                  <th class="px-3 py-3 text-right">Aksi</th>
                </tr>
              </thead>
              <tbody id="teacherGradesTableBody" class="divide-y divide-slate-100 bg-white"></tbody>
            </table>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== VIEW 3: LOGIN & PANEL ADMIN ==================== -->
    <section id="adminView" class="hidden space-y-6">
      <!-- Login Admin -->
      <div id="adminLoginCard" class="max-w-md mx-auto bg-white rounded-2xl border border-slate-200 shadow-sm p-6 sm:p-8">
        <div class="text-center mb-6">
          <div class="w-12 h-12 rounded-2xl bg-slate-900 text-white flex items-center justify-center mx-auto mb-3 font-bold text-xl">
            AD
          </div>
          <h2 class="text-xl font-bold text-slate-900">Login Administrator</h2>
          <p class="text-sm text-slate-500 mt-1">
            Kelola data murid, akun guru, impor/ekspor massal, backup, dan database Google Drive.
          </p>
        </div>

        <form id="adminLoginForm" onsubmit="handleAdminLogin(event)" class="space-y-4">
          <div>
            <label for="adminUsernameInput" class="block text-sm font-semibold text-slate-700 mb-1">
              Username Admin
            </label>
            <input
              id="adminUsernameInput"
              type="text"
              required
              placeholder="admin"
              class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
            />
          </div>
          <div>
            <label for="adminPasswordInput" class="block text-sm font-semibold text-slate-700 mb-1">
              Kata Sandi Admin
            </label>
            <input
              id="adminPasswordInput"
              type="password"
              required
              placeholder="admin123"
              class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
            />
          </div>
          <button
            type="submit"
            class="w-full py-2.5 px-4 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm transition"
          >
            Masuk ke Panel Admin
          </button>
        </form>
      </div>

      <!-- Workspace Panel Admin -->
      <div id="adminWorkspace" class="hidden space-y-6">
        <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
          <div>
            <h2 class="text-xl font-bold text-slate-900">Panel Administrasi Sekolah</h2>
            <p id="adminLastSyncText" class="text-xs text-slate-500 mt-0.5"></p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button
              type="button"
              onclick="exportDatabaseToExcel()"
              class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold transition"
            >
              Ekspor Database (.xlsx)
            </button>
            <button
              type="button"
              onclick="exportFullBackupJson()"
              class="px-3.5 py-2 rounded-xl border border-slate-300 hover:bg-slate-50 text-xs font-semibold text-slate-700 transition"
            >
              Backup JSON
            </button>
            <button
              type="button"
              onclick="confirmResetSampleData()"
              class="px-3.5 py-2 rounded-xl border border-rose-200 bg-rose-50 hover:bg-rose-100 text-xs font-semibold text-rose-700 transition"
            >
              Reset Data Contoh
            </button>
            <button
              type="button"
              onclick="handleAdminLogout()"
              class="px-3.5 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-semibold transition"
            >
              Keluar Admin
            </button>
          </div>
        </div>

        <!-- Statistik Admin -->
        <div id="adminStatsGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-4"></div>

        <!-- Database Google Drive -->
        <div id="googleDrivePanelContainer" class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs space-y-4"></div>

        <!-- Kelola Data Murid -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs space-y-4">
          <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3">
            <div>
              <h3 class="text-lg font-bold text-slate-900">Data Murid</h3>
              <p class="text-xs text-slate-500">Tambah, ubah, hapus, atau impor/ekspor data murid.</p>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <button
                type="button"
                onclick="exportStudentsToExcel()"
                class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold transition"
              >
                Ekspor Murid (.xlsx)
              </button>
              <label class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold transition cursor-pointer">
                <span>Impor Murid</span>
                <input
                  id="studentsExcelFileInput"
                  type="file"
                  accept=".xlsx,.xls,.csv"
                  onchange="handleStudentsExcelFileSelect(event)"
                  class="hidden"
                />
              </label>
            </div>
          </div>

          <form id="studentForm" onsubmit="handleStudentFormSubmit(event)" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-3">
            <input type="hidden" id="editingStudentId" value="" />
            <input id="studentNisnInput" type="text" required placeholder="NISN" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            <input id="studentNameInput" type="text" required placeholder="Nama Lengkap Murid" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            <input id="studentClassInput" type="text" required placeholder="Kelas (Contoh: 5A)" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            <input id="studentHomeroomInput" type="text" placeholder="Wali Kelas (Contoh: Sari Wulandari, S.Pd.)" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            <select id="studentGenderInput" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
              <option value="L">Laki-laki (L)</option>
              <option value="P">Perempuan (P)</option>
            </select>
            <div class="flex items-center gap-2">
              <button type="submit" class="flex-1 px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold transition">
                Simpan Murid
              </button>
              <button type="button" onclick="resetStudentForm()" class="px-3 py-2 rounded-xl border border-slate-300 hover:bg-slate-50 text-xs font-semibold text-slate-600 transition">
                Batal
              </button>
            </div>
          </form>

          <div class="table-scroll overflow-x-auto border border-slate-200 rounded-xl">
            <table class="min-w-full divide-y divide-slate-200 text-xs sm:text-sm">
              <thead class="bg-slate-50 text-slate-700 font-semibold">
                <tr>
                  <th class="px-4 py-3 text-left">NISN</th>
                  <th class="px-4 py-3 text-left">Nama Murid</th>
                  <th class="px-4 py-3 text-center">Kelas</th>
                  <th class="px-4 py-3 text-left">Wali Kelas</th>
                  <th class="px-4 py-3 text-center">L/P</th>
                  <th class="px-4 py-3 text-right">Aksi</th>
                </tr>
              </thead>
              <tbody id="adminStudentsTableBody" class="divide-y divide-slate-100 bg-white"></tbody>
            </table>
          </div>
        </div>

        <!-- Kelola Data Guru -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs space-y-4">
          <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3">
            <div>
              <h3 class="text-lg font-bold text-slate-900">Data Guru &amp; Elemen Pembelajaran</h3>
              <p class="text-xs text-slate-500">Pisahkan beberapa elemen pembelajaran dengan tanda koma (,).</p>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <button
                type="button"
                onclick="exportTeachersToExcel()"
                class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold transition"
              >
                Ekspor Guru (.xlsx)
              </button>
              <label class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold transition cursor-pointer">
                <span>Impor Guru</span>
                <input
                  id="teachersExcelFileInput"
                  type="file"
                  accept=".xlsx,.xls,.csv"
                  onchange="handleTeachersExcelFileSelect(event)"
                  class="hidden"
                />
              </label>
            </div>
          </div>

          <form id="teacherForm" onsubmit="handleTeacherFormSubmit(event)" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-3">
            <input type="hidden" id="editingTeacherId" value="" />
            <input id="teacherNameInput" type="text" required placeholder="Nama Guru" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            <input id="teacherUsernameFormInput" type="text" required placeholder="Username Login" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            <input id="teacherPasswordFormInput" type="text" required placeholder="Kata Sandi" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            <input id="teacherClassFormInput" type="text" required placeholder="Kelas Ampu (5A)" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            <input id="teacherElementsFormInput" type="text" required placeholder="Elemen 1, Elemen 2" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            <div class="flex items-center gap-2">
              <button type="submit" class="flex-1 px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold transition">
                Simpan Guru
              </button>
              <button type="button" onclick="resetTeacherForm()" class="px-3 py-2 rounded-xl border border-slate-300 hover:bg-slate-50 text-xs font-semibold text-slate-600 transition">
                Batal
              </button>
            </div>
          </form>

          <div class="table-scroll overflow-x-auto border border-slate-200 rounded-xl">
            <table class="min-w-full divide-y divide-slate-200 text-xs sm:text-sm">
              <thead class="bg-slate-50 text-slate-700 font-semibold">
                <tr>
                  <th class="px-4 py-3 text-left">Nama Guru</th>
                  <th class="px-4 py-3 text-left">Username</th>
                  <th class="px-4 py-3 text-center">Kelas</th>
                  <th class="px-4 py-3 text-left">Elemen Pembelajaran</th>
                  <th class="px-4 py-3 text-right">Aksi</th>
                </tr>
              </thead>
              <tbody id="adminTeachersTableBody" class="divide-y divide-slate-100 bg-white"></tbody>
            </table>
          </div>
        </div>

        <!-- Pengaturan Kredensial Admin -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs">
          <h3 class="text-base font-bold text-slate-900 mb-3">Pengaturan Akun Administrator</h3>
          <form id="adminCredForm" onsubmit="handleAdminCredentialsSave(event)" class="grid grid-cols-1 sm:grid-cols-3 gap-3 max-w-3xl">
            <input id="adminSettingUsername" type="text" required placeholder="Username Admin" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            <input id="adminSettingPassword" type="text" required placeholder="Password Baru Admin" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            <button type="submit" class="px-4 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-sm font-semibold transition">
              Perbarui Kredensial Admin
            </button>
          </form>
        </div>
      </div>
    </section>
  </main>

  <footer class="bg-white border-t border-slate-200 py-4 text-center text-xs text-slate-500">
    EduNilai &bull; Sistem Penilaian Harian (H1–H5), ASTSGs &amp; ASASGs Berbasis Elemen Pembelajaran
  </footer>

  <script>
    const STORAGE_KEY = 'edunilai_state_v2';
    const DEFAULT_APPS_SCRIPT_URL = 'https://script.google.com/macros/s/AKfycbx8_nAEZqPBw35DdfZwW_aKp-xoY7yf3F3Hi0HUI5pIE_KKUcB0FJ-2U1BJUs_NCVRDxA/exec';
    const DEFAULT_APPS_SCRIPT_DEPLOYMENT_ID = extractDeploymentIdFromUrl(DEFAULT_APPS_SCRIPT_URL);
    const DEFAULT_EDUDRIVE_DB_NAME = 'Database EduDrive Sekolah';
    const GDRIVE_SCOPE = 'https://www.googleapis.com/auth/drive.file';
    const GDRIVE_DISCOVERY_DOC = 'https://www.googleapis.com/discovery/v1/apis/drive/v3/rest';

    function extractDeploymentIdFromUrl(urlStr) {
      const raw = String(urlStr || '').trim();
      if (!raw) return '';
      const match = raw.match(/\/macros\/s\/([^/?#]+)/i);
      return match && match[1] ? match[1].trim() : '';
    }

    function buildAppsScriptUrlFromDeploymentId(deploymentId) {
      const cleanId = String(deploymentId || '').trim();
      if (!cleanId) return '';
      return `https://script.google.com/macros/s/${encodeURIComponent(cleanId)}/exec`;
    }

    function createDefaultState() {
      const nowIso = new Date().toISOString();
      return {
        currentView: 'student',
        selectedStudentId: 'stu-1',
        loggedInTeacherId: null,
        activeLearningElement: 'Bilangan & Operasi Hitung',
        selectedTeacherClass: 'ALL',
        isAdminLoggedIn: false,
        lastUpdatedAt: nowIso,
        lastSyncAt: null,
        adminAccount: {
          username: 'admin',
          password: 'admin123'
        },
        students: [
          { id: 'stu-1', nisn: '2026001', name: 'Aulia Rahmawati', className: '5A', homeroomTeacher: 'Sari Wulandari, S.Pd.', gender: 'P' },
          { id: 'stu-2', nisn: '2026002', name: 'Bima Pratama', className: '5A', homeroomTeacher: 'Sari Wulandari, S.Pd.', gender: 'L' },
          { id: 'stu-3', nisn: '2026003', name: 'Citra Kirana', className: '5A', homeroomTeacher: 'Sari Wulandari, S.Pd.', gender: 'P' },
          { id: 'stu-4', nisn: '2026004', name: 'Dimas Arya', className: '5A', homeroomTeacher: 'Sari Wulandari, S.Pd.', gender: 'L' }
        ],
        teachers: [
          {
            id: 'tch-1',
            name: 'Sari Wulandari, S.Pd.',
            username: 'guru.sari',
            password: 'guru123',
            className: '5A',
            elements: [
              'Bilangan & Operasi Hitung',
              'Aljabar & Pola Bilangan',
              'Pengukuran & Geometri'
            ]
          },
          {
            id: 'tch-2',
            name: 'Budi Santoso, S.Pd.',
            username: 'guru.budi',
            password: 'guru123',
            className: '5A',
            elements: [
              'Analisis Data & Peluang',
              'Pemecahan Masalah Kontekstual'
            ]
          }
        ],
        grades: [
          {
            id: 'grd-1',
            studentId: 'stu-1',
            element: 'Bilangan & Operasi Hitung',
            semester: 'Ganjil',
            daily1: 88,
            daily2: 90,
            daily3: 86,
            daily4: 92,
            daily5: 89,
            astsgs: 90,
            asasgs: 91,
            note: 'Sangat teliti dalam operasi hitung campuran.'
          },
          {
            id: 'grd-2',
            studentId: 'stu-1',
            element: 'Aljabar & Pola Bilangan',
            semester: 'Ganjil',
            daily1: 85,
            daily2: 87,
            daily3: 88,
            daily4: 84,
            daily5: 86,
            astsgs: 86,
            asasgs: 88,
            note: 'Mampu menemukan pola bilangan dengan baik.'
          },
          {
            id: 'grd-3',
            studentId: 'stu-2',
            element: 'Bilangan & Operasi Hitung',
            semester: 'Ganjil',
            daily1: 78,
            daily2: 80,
            daily3: 76,
            daily4: 82,
            daily5: 79,
            astsgs: 80,
            asasgs: 81,
            note: 'Perlu penguatan ketelitian pada soal cerita.'
          },
          {
            id: 'grd-4',
            studentId: 'stu-3',
            element: 'Bilangan & Operasi Hitung',
            semester: 'Ganjil',
            daily1: 92,
            daily2: 94,
            daily3: 91,
            daily4: 95,
            daily5: 93,
            astsgs: 94,
            asasgs: 95,
            note: 'Konsisten memperoleh nilai sangat baik.'
          }
        ],
        gdrive: {
          clientId: '',
          apiKey: '',
          appsScriptUrl: DEFAULT_APPS_SCRIPT_URL,
          deploymentId: DEFAULT_APPS_SCRIPT_DEPLOYMENT_ID,
          syncRoomCode: 'edudrive-sekolah-utama',
          databaseName: DEFAULT_EDUDRIVE_DB_NAME,
          fileName: 'database-edudrive-sekolah.json',
          fileId: '',
          autoSync: true,
          connectedEmail: '',
          lastDriveSyncAt: null
        }
      };
    }

    let state = createDefaultState();
    let gapiInitialized = false;
    let tokenClient = null;
    let gdriveAccessToken = '';
    let gdriveAutoSyncTimer = null;
    let pendingGradesImportRows = [];

    // ---------------- Utilitas UI & Notifikasi ----------------
    function showToast(message, type = 'info') {
      try {
        const container = document.getElementById('toastContainer');
        if (!container) return;
        const colorMap = {
          success: 'bg-emerald-600 text-white border-emerald-700',
          error: 'bg-rose-600 text-white border-rose-700',
          warning: 'bg-amber-500 text-slate-950 border-amber-600',
          info: 'bg-slate-900 text-white border-slate-800'
        };
        const toast = document.createElement('div');
        toast.className = `pointer-events-auto rounded-xl border px-4 py-3 text-xs sm:text-sm font-medium shadow-lg transition-all ${colorMap[type] || colorMap.info}`;
        toast.textContent = message;
        container.appendChild(toast);
        setTimeout(() => {
          toast.classList.add('opacity-0', 'translate-y-1');
          setTimeout(() => toast.remove(), 250);
        }, 3200);
      } catch (err) {
        console.error('Gagal menampilkan notifikasi:', err);
      }
    }

    function openConfirmModal({ title = 'Konfirmasi', message = 'Lanjutkan tindakan ini?', okLabel = 'Ya, Lanjutkan' }) {
      return new Promise((resolve) => {
        const modal = document.getElementById('confirmModal');
        const titleEl = document.getElementById('confirmModalTitle');
        const msgEl = document.getElementById('confirmModalMessage');
        const okBtn = document.getElementById('confirmOkBtn');
        const cancelBtn = document.getElementById('confirmCancelBtn');

        if (!modal || !titleEl || !msgEl || !okBtn || !cancelBtn) {
          resolve(true);
          return;
        }

        titleEl.textContent = title;
        msgEl.textContent = message;
        okBtn.textContent = okLabel;

        modal.classList.remove('hidden');
        modal.classList.add('flex');

        const cleanup = (result) => {
          modal.classList.add('hidden');
          modal.classList.remove('flex');
          okBtn.removeEventListener('click', onOk);
          cancelBtn.removeEventListener('click', onCancel);
          resolve(result);
        };

        const onOk = () => cleanup(true);
        const onCancel = () => cleanup(false);

        okBtn.addEventListener('click', onOk);
        cancelBtn.addEventListener('click', onCancel);
      });
    }

    function escapeHtml(value) {
      return String(value ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function clampScore(value) {
      const num = Number(value);
      if (!Number.isFinite(num)) return 0;
      return Math.min(100, Math.max(0, Number(num.toFixed(1))));
    }

    function formatDateTimeId(isoStr) {
      if (!isoStr) return 'Belum pernah';
      const d = new Date(isoStr);
      if (Number.isNaN(d.getTime())) return String(isoStr);
      return d.toLocaleString('id-ID', {
        day: '2-digit',
        month: 'short',
        year: 'numeric',
        hour: '2-digit',
        minute: '2-digit'
      });
    }

    // ---------------- Perhitungan Nilai & Predikat ----------------
    function extractDailyScores(gradeOrScores) {
      if (Array.isArray(gradeOrScores)) {
        return [0, 1, 2, 3, 4].map((idx) => {
          const n = Number(gradeOrScores[idx]);
          return Number.isFinite(n) ? clampScore(n) : 0;
        });
      }
      const g = gradeOrScores && typeof gradeOrScores === 'object' ? gradeOrScores : {};
      return [
        Number.isFinite(Number(g.daily1)) ? clampScore(g.daily1) : 0,
        Number.isFinite(Number(g.daily2)) ? clampScore(g.daily2) : 0,
        Number.isFinite(Number(g.daily3)) ? clampScore(g.daily3) : 0,
        Number.isFinite(Number(g.daily4)) ? clampScore(g.daily4) : 0,
        Number.isFinite(Number(g.daily5)) ? clampScore(g.daily5) : 0
      ];
    }

    function extractAssessmentExtras(gradeOrObj) {
      const g = gradeOrObj && typeof gradeOrObj === 'object' ? gradeOrObj : {};
      const astsgs = Number.isFinite(Number(g.astsgs)) ? clampScore(g.astsgs) : 0;
      const asasgs = Number.isFinite(Number(g.asasgs)) ? clampScore(g.asasgs) : 0;
      return { astsgs, asasgs };
    }

    function getAssessmentLabelsBySemester(semester) {
      const isGenap = String(semester || '').trim().toLowerCase() === 'genap';
      return {
        isGenap,
        astsLabel: isGenap ? 'ASTSGn' : 'ASTSGs',
        asasLabel: isGenap ? 'ASASGn' : 'ASASGs'
      };
    }

    function computeFinalScore(gradeOrScores, extrasOverride) {
      const scores = extractDailyScores(gradeOrScores);
      const baseExtras = Array.isArray(gradeOrScores)
        ? { astsgs: 0, asasgs: 0 }
        : extractAssessmentExtras(gradeOrScores);

      const extras = extrasOverride && typeof extrasOverride === 'object'
        ? {
            astsgs: Number.isFinite(Number(extrasOverride.astsgs))
              ? clampScore(extrasOverride.astsgs)
              : baseExtras.astsgs,
            asasgs: Number.isFinite(Number(extrasOverride.asasgs))
              ? clampScore(extrasOverride.asasgs)
              : baseExtras.asasgs
          }
        : baseExtras;

      const dailySum = scores.reduce((acc, v) => acc + (Number.isFinite(v) ? v : 0), 0);
      const total = dailySum + extras.astsgs + extras.asasgs;
      return Number((total / 7).toFixed(1));
    }

    function getPredicateInfo(score) {
      const val = Number(score) || 0;
      if (val >= 90) {
        return {
          code: 'A',
          label: 'Sangat Baik',
          badgeCls: 'bg-emerald-100 text-emerald-800 border border-emerald-200'
        };
      }
      if (val >= 80) {
        return {
          code: 'B',
          label: 'Baik',
          badgeCls: 'bg-indigo-100 text-indigo-800 border border-indigo-200'
        };
      }
      if (val >= 70) {
        return {
          code: 'C',
          label: 'Cukup',
          badgeCls: 'bg-amber-100 text-amber-800 border border-amber-200'
        };
      }
      return {
        code: 'D',
        label: 'Perlu Bimbingan',
        badgeCls: 'bg-rose-100 text-rose-800 border border-rose-200'
      };
    }

    function updateSyncBadge() {
      const badge = document.getElementById('cloudSyncBadge');
      if (!badge) return;
      const dbName = state.gdrive?.databaseName || DEFAULT_EDUDRIVE_DB_NAME;
      const hasScript = hasAppsScriptEndpoint();
      badge.className = hasScript
        ? 'hidden sm:inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-medium bg-emerald-50 text-emerald-700 border border-emerald-200'
        : 'hidden sm:inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-medium bg-indigo-50 text-indigo-700 border border-indigo-200';
      badge.innerHTML = `<span class="w-2 h-2 rounded-full ${hasScript ? 'bg-emerald-500' : 'bg-indigo-500'}"></span>${escapeHtml(dbName)}`;
    }

    // ---------------- Penyimpanan State & Sinkronisasi ----------------
    function saveState(options = {}) {
      const { touchUpdatedAt = true, syncDrive = true } = options;
      try {
        if (touchUpdatedAt) {
          state.lastUpdatedAt = new Date().toISOString();
        }
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        updateSyncBadge();

        const adminLastSyncEl = document.getElementById('adminLastSyncText');
        if (adminLastSyncEl) {
          adminLastSyncEl.textContent = `Pembaruan terakhir: ${formatDateTimeId(state.lastUpdatedAt)} • Sinkron Drive: ${formatDateTimeId(state.gdrive?.lastDriveSyncAt)}`;
        }

        if (syncDrive && state.gdrive?.autoSync) {
          scheduleGoogleDriveAutoSync();
        }
      } catch (err) {
        console.error('Gagal menyimpan state lokal:', err);
      }
    }

    function loadStateFromStorage() {
      const fallback = createDefaultState();
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) {
          state = fallback;
          return;
        }
        const parsed = JSON.parse(raw);
        state = {
          ...fallback,
          ...parsed,
          adminAccount: {
            ...fallback.adminAccount,
            ...(parsed.adminAccount || {})
          },
          students: Array.isArray(parsed.students) ? parsed.students : fallback.students,
          teachers: Array.isArray(parsed.teachers) ? parsed.teachers : fallback.teachers,
          grades: Array.isArray(parsed.grades) ? parsed.grades : fallback.grades,
          gdrive: {
            ...fallback.gdrive,
            ...(parsed.gdrive || {}),
            appsScriptUrl: (parsed.gdrive && parsed.gdrive.appsScriptUrl) || DEFAULT_APPS_SCRIPT_URL,
            deploymentId: (parsed.gdrive && parsed.gdrive.deploymentId)
              || extractDeploymentIdFromUrl((parsed.gdrive && parsed.gdrive.appsScriptUrl) || DEFAULT_APPS_SCRIPT_URL),
            syncRoomCode: (parsed.gdrive && parsed.gdrive.syncRoomCode) || 'edudrive-sekolah-utama',
            databaseName: (parsed.gdrive && parsed.gdrive.databaseName) || DEFAULT_EDUDRIVE_DB_NAME,
            fileName: (parsed.gdrive && parsed.gdrive.fileName) || 'database-edudrive-sekolah.json'
          }
        };
      } catch (err) {
        console.error('Gagal memuat state dari penyimpanan lokal:', err);
        state = fallback;
      }
    }

    // ---------------- Navigasi Tampilan ----------------
    function switchView(viewName) {
      const target = ['student', 'teacher', 'admin'].includes(viewName) ? viewName : 'student';
      state.currentView = target;
      saveState({ touchUpdatedAt: false, syncDrive: false });

      const views = {
        student: document.getElementById('studentView'),
        teacher: document.getElementById('teacherView'),
        admin: document.getElementById('adminView')
      };

      const navBtns = {
        student: document.getElementById('navStudentBtn'),
        teacher: document.getElementById('navTeacherBtn'),
        admin: document.getElementById('navAdminBtn')
      };

      Object.keys(views).forEach((key) => {
        if (!views[key]) return;
        if (key === target) {
          views[key].classList.remove('hidden');
        } else {
          views[key].classList.add('hidden');
        }
      });

      Object.keys(navBtns).forEach((key) => {
        const btn = navBtns[key];
        if (!btn) return;
        if (key === target) {
          btn.className = 'px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold transition flex items-center gap-1.5 bg-indigo-600 text-white shadow-xs';
        } else {
          btn.className = 'px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold transition flex items-center gap-1.5 bg-slate-100 text-slate-700 hover:bg-slate-200';
        }
      });

      if (target === 'student') {
        populateStudentSelect();
        renderStudentReport();
      } else if (target === 'teacher') {
        renderTeacherSection();
      } else if (target === 'admin') {
        renderAdminSection();
      }
    }

    // ---------------- Portal Murid ----------------
    function populateStudentSelect() {
      const sel = document.getElementById('studentSelect');
      if (!sel) return;

      if (!state.students.length) {
        sel.innerHTML = '<option value="">Belum ada data murid</option>';
        state.selectedStudentId = '';
        return;
      }

      if (!state.students.some((s) => s.id === state.selectedStudentId)) {
        state.selectedStudentId = state.students[0].id;
      }

      sel.innerHTML = state.students
        .map(
          (s) =>
            `<option value="${escapeHtml(s.id)}" ${s.id === state.selectedStudentId ? 'selected' : ''}>${escapeHtml(s.name)} (${escapeHtml(s.nisn)} • ${escapeHtml(s.className)})</option>`
        )
        .join('');
    }

    function handleStudentSelectChange() {
      const sel = document.getElementById('studentSelect');
      if (!sel) return;
      state.selectedStudentId = sel.value;
      saveState({ touchUpdatedAt: false, syncDrive: false });
      renderStudentReport();
    }

    function searchStudentByNisnOrName() {
      const input = document.getElementById('studentNisnSearch');
      const query = (input?.value || '').trim().toLowerCase();
      if (!query) {
        showToast('Masukkan NISN atau nama murid terlebih dahulu.', 'warning');
        return;
      }

      const found = state.students.find(
        (s) =>
          String(s.nisn || '').trim().toLowerCase() === query ||
          String(s.nisn || '').trim().toLowerCase().includes(query) ||
          String(s.name || '').trim().toLowerCase().includes(query)
      );

      if (!found) {
        showToast(`Murid dengan kata kunci "${query}" tidak ditemukan.`, 'warning');
        return;
      }

      state.selectedStudentId = found.id;
      saveState({ touchUpdatedAt: false, syncDrive: false });
      populateStudentSelect();
      renderStudentReport();
      showToast(`Menampilkan hasil belajar ${found.name}.`, 'success');
    }

    function renderStudentReport() {
      const container = document.getElementById('studentReportContainer');
      if (!container) return;

      const student = state.students.find((s) => s.id === state.selectedStudentId) || state.students[0];
      if (!student) {
        container.innerHTML = `
          <div class="bg-white rounded-2xl border border-slate-200 p-8 text-center text-slate-500">
            Belum ada data murid tersedia. Silakan tambahkan data murid melalui Panel Admin.
          </div>
        `;
        return;
      }

      const studentGrades = state.grades.filter((g) => g.studentId === student.id);
      const computedRows = studentGrades.map((g) => {
        const daily = extractDailyScores(g);
        const extras = extractAssessmentExtras(g);
        const finalScore = computeFinalScore(g);
        const pred = getPredicateInfo(finalScore);
        const labels = getAssessmentLabelsBySemester(g.semester);
        return {
          ...g,
          daily,
          extras,
          finalScore,
          pred,
          labels
        };
      });

      const avgScore = computedRows.length
        ? (computedRows.reduce((acc, r) => acc + r.finalScore, 0) / computedRows.length).toFixed(1)
        : '0.0';
      const overallPred = getPredicateInfo(Number(avgScore));

      container.innerHTML = `
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-4">
          <div class="lg:col-span-2 bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs">
            <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 pb-4 border-b border-slate-100">
              <div>
                <span class="text-xs font-semibold uppercase tracking-wider text-indigo-600">Identitas Murid</span>
                <h2 class="text-xl sm:text-2xl font-bold text-slate-900 mt-0.5">${escapeHtml(student.name)}</h2>
              </div>
              <span class="inline-flex items-center px-3 py-1 rounded-full text-xs font-semibold bg-slate-100 text-slate-700 border border-slate-200 self-start sm:self-auto">
                NISN: <span class="font-mono ml-1">${escapeHtml(student.nisn)}</span>
              </span>
            </div>

            <dl class="grid grid-cols-1 sm:grid-cols-3 gap-4 pt-4 text-sm">
              <div>
                <dt class="text-xs font-semibold text-slate-400">Kelas</dt>
                <dd class="font-bold text-slate-800 mt-0.5">${escapeHtml(student.className)}</dd>
              </div>
              <div>
                <dt class="text-xs font-semibold text-slate-400">Wali Kelas</dt>
                <dd class="font-bold text-slate-800 mt-0.5">${escapeHtml(student.homeroomTeacher || '-')}</dd>
              </div>
              <div>
                <dt class="text-xs font-semibold text-slate-400">Jenis Kelamin</dt>
                <dd class="font-bold text-slate-800 mt-0.5">${student.gender === 'P' ? 'Perempuan (P)' : 'Laki-laki (L)'}</dd>
              </div>
            </dl>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs flex flex-col justify-between">
            <div>
              <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Rata-Rata Capaian</span>
              <div class="flex items-baseline gap-3 mt-2">
                <span class="text-3xl font-extrabold text-indigo-700">${avgScore}</span>
                <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold ${overallPred.badgeCls}">
                  ${overallPred.code} &middot; ${overallPred.label}
                </span>
              </div>
            </div>
            <p class="text-xs text-slate-500 mt-4">
              Berdasarkan ${computedRows.length} elemen pembelajaran yang tercatat.
            </p>
          </div>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs space-y-4">
          <div class="flex items-center justify-between gap-2">
            <div>
              <h3 class="text-lg font-bold text-slate-900">Rekap Nilai per Elemen Pembelajaran</h3>
              <p class="text-xs text-slate-500">Rincian Nilai Harian (H1–H5), penilaian tengah/akhir semester, nilai akhir, dan predikat.</p>
            </div>
          </div>

          <div class="table-scroll overflow-x-auto border border-slate-200 rounded-xl">
            <table class="min-w-full divide-y divide-slate-200 text-xs sm:text-sm">
              <thead class="bg-slate-50 text-slate-700 font-semibold">
                <tr>
                  <th class="px-4 py-3 text-left">Elemen Pembelajaran</th>
                  <th class="px-3 py-3 text-center">Semester</th>
                  <th class="px-2.5 py-3 text-center">H1</th>
                  <th class="px-2.5 py-3 text-center">H2</th>
                  <th class="px-2.5 py-3 text-center">H3</th>
                  <th class="px-2.5 py-3 text-center">H4</th>
                  <th class="px-2.5 py-3 text-center">H5</th>
                  <th class="px-3 py-3 text-center">ASTS</th>
                  <th class="px-3 py-3 text-center">ASAS</th>
                  <th class="px-3 py-3 text-center">Nilai Akhir</th>
                  <th class="px-3 py-3 text-center">Predikat</th>
                  <th class="px-4 py-3 text-left">Catatan</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-100 bg-white">
                ${
                  computedRows.length
                    ? computedRows
                        .map(
                          (r) => `
                            <tr class="hover:bg-slate-50/80">
                              <td class="px-4 py-3 font-semibold text-slate-900">${escapeHtml(r.element)}</td>
                              <td class="px-3 py-3 text-center text-slate-600">${escapeHtml(r.semester || 'Ganjil')}</td>
                              <td class="px-2.5 py-3 text-center font-mono">${r.daily[0].toFixed(1)}</td>
                              <td class="px-2.5 py-3 text-center font-mono">${r.daily[1].toFixed(1)}</td>
                              <td class="px-2.5 py-3 text-center font-mono">${r.daily[2].toFixed(1)}</td>
                              <td class="px-2.5 py-3 text-center font-mono">${r.daily[3].toFixed(1)}</td>
                              <td class="px-2.5 py-3 text-center font-mono">${r.daily[4].toFixed(1)}</td>
                              <td class="px-3 py-3 text-center font-mono text-indigo-700" title="${escapeHtml(r.labels.astsLabel)}">${r.extras.astsgs.toFixed(1)}</td>
                              <td class="px-3 py-3 text-center font-mono text-indigo-700" title="${escapeHtml(r.labels.asasLabel)}">${r.extras.asasgs.toFixed(1)}</td>
                              <td class="px-3 py-3 text-center font-extrabold text-slate-900">${r.finalScore.toFixed(1)}</td>
                              <td class="px-3 py-3 text-center">
                                <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold ${r.pred.badgeCls}">
                                  ${r.pred.code} &middot; ${r.pred.label}
                                </span>
                              </td>
                              <td class="px-4 py-3 text-slate-600">${escapeHtml(r.note || '-')}</td>
                            </tr>
                          `
                        )
                        .join('')
                    : `
                      <tr>
                        <td colspan="12" class="px-4 py-8 text-center text-slate-500">
                          Belum ada nilai yang diinput untuk murid ini.
                        </td>
                      </tr>
                    `
                }
              </tbody>
            </table>
          </div>
        </div>
      `;
    }

    // ---------------- Login & Panel Guru ----------------
    function getLoggedInTeacher() {
      if (!state.loggedInTeacherId) return null;
      return state.teachers.find((t) => t.id === state.loggedInTeacherId) || null;
    }

    function getAllLearningElements(teacher = null) {
      const set = new Set();
      if (teacher && Array.isArray(teacher.elements)) {
        teacher.elements.forEach((el) => {
          if (String(el || '').trim()) set.add(String(el).trim());
        });
      }
      state.teachers.forEach((t) => {
        (t.elements || []).forEach((el) => {
          if (String(el || '').trim()) set.add(String(el).trim());
        });
      });
      state.grades.forEach((g) => {
        if (String(g.element || '').trim()) set.add(String(g.element).trim());
      });
      if (!set.size) {
        set.add('Bilangan & Operasi Hitung');
      }
      return Array.from(set);
    }

    function getAvailableClasses(teacher = null) {
      const set = new Set();
      (state.students || []).forEach((s) => {
        if (String(s.className || '').trim()) set.add(String(s.className).trim());
      });
      if (teacher && String(teacher.className || '').trim()) {
        set.add(String(teacher.className).trim());
      }
      (state.teachers || []).forEach((t) => {
        if (String(t.className || '').trim()) set.add(String(t.className).trim());
      });
      if (!set.size) {
        set.add('5A');
      }
      return Array.from(set);
    }

    function toggleClassGradeInputPanel(forceOpen = null) {
      const panel = document.getElementById('classGradeInputPanel');
      const btn = document.getElementById('toggleClassGradeViewBtn');
      if (!panel) return;

      const shouldOpen = typeof forceOpen === 'boolean'
        ? forceOpen
        : panel.classList.contains('hidden');

      if (shouldOpen) {
        panel.classList.remove('hidden');
        if (btn) {
          btn.className = 'px-3.5 py-1.5 rounded-xl bg-indigo-600 text-white border border-indigo-600 text-xs font-semibold transition shadow-2xs';
          btn.textContent = 'Tutup Input Tiap Kelas';
        }
        renderClassGradeInputPanel();
      } else {
        panel.classList.add('hidden');
        if (btn) {
          btn.className = 'px-3.5 py-1.5 rounded-xl bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 text-xs font-semibold transition';
          btn.textContent = 'Input Nilai Tiap Kelas';
        }
      }
    }

    function handleClassGradeSelectChange(className) {
      state.selectedTeacherClass = String(className || 'ALL');
      saveState({ touchUpdatedAt: false, syncDrive: false });
      renderClassGradeInputPanel();
    }

    function getStudentsForSelectedTeacherClass() {
      const selectedClass = state.selectedTeacherClass || 'ALL';
      if (!selectedClass || selectedClass === 'ALL') {
        return state.students || [];
      }
      return (state.students || []).filter(
        (s) => String(s.className || '').trim().toLowerCase() === selectedClass.toLowerCase()
      );
    }

    function recalculateClassRowPreview(studentId) {
      const row = document.querySelector(`tr[data-class-student-id="${CSS.escape(studentId)}"]`);
      if (!row) return;
      const getVal = (field) => clampScore(row.querySelector(`[data-field="${field}"]`)?.value ?? 0);
      const daily = [getVal('daily1'), getVal('daily2'), getVal('daily3'), getVal('daily4'), getVal('daily5')];
      const astsgs = getVal('astsgs');
      const asasgs = getVal('asasgs');
      const finalScore = computeFinalScore(daily, { astsgs, asasgs });
      const cell = row.querySelector('[data-role="classRowFinal"]');
      if (cell) cell.textContent = finalScore.toFixed(1);
    }

    function renderClassGradeInputPanel() {
      const panel = document.getElementById('classGradeInputPanel');
      if (!panel || panel.classList.contains('hidden')) return;

      const teacher = getLoggedInTeacher();
      const classes = getAvailableClasses(teacher);
      const validClassOptions = ['ALL', ...classes];
      if (!validClassOptions.includes(state.selectedTeacherClass)) {
        state.selectedTeacherClass = teacher?.className && classes.includes(teacher.className)
          ? teacher.className
          : 'ALL';
      }

      const classSelect = document.getElementById('classGradeSelect');
      if (classSelect) {
        classSelect.innerHTML = [
          `<option value="ALL" ${state.selectedTeacherClass === 'ALL' ? 'selected' : ''}>Semua Kelas (${state.students.length} Murid)</option>`,
          ...classes.map((cls) => {
            const count = state.students.filter((s) => String(s.className || '').trim() === cls).length;
            return `<option value="${escapeHtml(cls)}" ${state.selectedTeacherClass === cls ? 'selected' : ''}>Kelas ${escapeHtml(cls)} (${count} Murid)</option>`;
          })
        ].join('');
      }

      const quickBtnsEl = document.getElementById('classGradeQuickButtons');
      if (quickBtnsEl) {
        const pills = [
          { value: 'ALL', label: 'Semua Kelas' },
          ...classes.map((cls) => ({ value: cls, label: `Kelas ${cls}` }))
        ];
        quickBtnsEl.innerHTML = pills
          .map((p) => {
            const active = state.selectedTeacherClass === p.value;
            return `
              <button
                type="button"
                onclick="handleClassGradeSelectChange('${escapeHtml(p.value)}')"
                class="px-3 py-1 rounded-xl text-xs font-semibold transition ${
                  active
                    ? 'bg-indigo-600 text-white shadow-2xs'
                    : 'bg-white text-slate-700 border border-indigo-200 hover:bg-indigo-100/60'
                }"
              >
                ${escapeHtml(p.label)}
              </button>
            `;
          })
          .join('');
      }

      const elementName = (document.getElementById('gradeElementInput')?.value || '').trim()
        || state.activeLearningElement
        || getAllLearningElements(teacher)[0];
      const semesterName = document.getElementById('gradeSemesterSelect')?.value || 'Ganjil';

      const subtitleEl = document.getElementById('classGradePanelSubtitle');
      if (subtitleEl) {
        const labelKelas = state.selectedTeacherClass === 'ALL' ? 'Semua Kelas' : `Kelas ${state.selectedTeacherClass}`;
        subtitleEl.textContent = `Menampilkan ${labelKelas} • Elemen: ${elementName} • Semester: ${semesterName}`;
      }

      const tbody = document.getElementById('classGradeInputTableBody');
      if (!tbody) return;

      const studentsInClass = getStudentsForSelectedTeacherClass();
      if (!studentsInClass.length) {
        tbody.innerHTML = `
          <tr>
            <td colspan="10" class="px-4 py-6 text-center text-slate-500">
              Tidak ada murid pada kelas terpilih.
            </td>
          </tr>
        `;
        return;
      }

      tbody.innerHTML = studentsInClass
        .map((stu) => {
          const existing = state.grades.find(
            (g) =>
              g.studentId === stu.id &&
              String(g.element || '').trim().toLowerCase() === elementName.toLowerCase() &&
              (g.semester || 'Ganjil') === semesterName
          );
          const daily = extractDailyScores(existing || {});
          const extras = extractAssessmentExtras(existing || {});
          const finalScore = computeFinalScore(daily, extras);

          return `
            <tr data-class-student-id="${escapeHtml(stu.id)}" class="hover:bg-slate-50/70">
              <td class="px-3 py-2">
                <div class="font-semibold text-slate-900">${escapeHtml(stu.name)}</div>
                <div class="text-[11px] text-slate-500">${escapeHtml(stu.nisn)} &bull; Kelas ${escapeHtml(stu.className)}</div>
              </td>
              <td class="px-1.5 py-2 text-center"><input type="number" min="0" max="100" step="0.1" data-field="daily1" value="${daily[0]}" oninput="recalculateClassRowPreview('${escapeHtml(stu.id)}')" class="w-16 rounded-lg border border-slate-300 px-2 py-1 text-center text-xs font-mono focus:outline-none focus:ring-2 focus:ring-indigo-500" /></td>
              <td class="px-1.5 py-2 text-center"><input type="number" min="0" max="100" step="0.1" data-field="daily2" value="${daily[1]}" oninput="recalculateClassRowPreview('${escapeHtml(stu.id)}')" class="w-16 rounded-lg border border-slate-300 px-2 py-1 text-center text-xs font-mono focus:outline-none focus:ring-2 focus:ring-indigo-500" /></td>
              <td class="px-1.5 py-2 text-center"><input type="number" min="0" max="100" step="0.1" data-field="daily3" value="${daily[2]}" oninput="recalculateClassRowPreview('${escapeHtml(stu.id)}')" class="w-16 rounded-lg border border-slate-300 px-2 py-1 text-center text-xs font-mono focus:outline-none focus:ring-2 focus:ring-indigo-500" /></td>
              <td class="px-1.5 py-2 text-center"><input type="number" min="0" max="100" step="0.1" data-field="daily4" value="${daily[3]}" oninput="recalculateClassRowPreview('${escapeHtml(stu.id)}')" class="w-16 rounded-lg border border-slate-300 px-2 py-1 text-center text-xs font-mono focus:outline-none focus:ring-2 focus:ring-indigo-500" /></td>
              <td class="px-1.5 py-2 text-center"><input type="number" min="0" max="100" step="0.1" data-field="daily5" value="${daily[4]}" oninput="recalculateClassRowPreview('${escapeHtml(stu.id)}')" class="w-16 rounded-lg border border-slate-300 px-2 py-1 text-center text-xs font-mono focus:outline-none focus:ring-2 focus:ring-indigo-500" /></td>
              <td class="px-1.5 py-2 text-center"><input type="number" min="0" max="100" step="0.1" data-field="astsgs" value="${extras.astsgs}" oninput="recalculateClassRowPreview('${escapeHtml(stu.id)}')" class="w-16 rounded-lg border border-indigo-300 bg-indigo-50/40 px-2 py-1 text-center text-xs font-mono font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500" /></td>
              <td class="px-1.5 py-2 text-center"><input type="number" min="0" max="100" step="0.1" data-field="asasgs" value="${extras.asasgs}" oninput="recalculateClassRowPreview('${escapeHtml(stu.id)}')" class="w-16 rounded-lg border border-indigo-300 bg-indigo-50/40 px-2 py-1 text-center text-xs font-mono font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500" /></td>
              <td data-role="classRowFinal" class="px-3 py-2 text-center font-extrabold text-indigo-700">${finalScore.toFixed(1)}</td>
              <td class="px-3 py-2 text-right whitespace-nowrap">
                <button
                  type="button"
                  onclick="saveSingleClassRowGrade('${escapeHtml(stu.id)}')"
                  class="px-2.5 py-1 rounded-lg bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold transition"
                >
                  Simpan
                </button>
              </td>
            </tr>
          `;
        })
        .join('');
    }

    function upsertGradeRecord({ studentId, element, semester, daily, astsgs, asasgs, note = '' }) {
      const recordData = {
        studentId,
        element,
        semester,
        daily1: daily[0],
        daily2: daily[1],
        daily3: daily[2],
        daily4: daily[3],
        daily5: daily[4],
        astsgs,
        asasgs,
        note
      };
      const duplicateIdx = state.grades.findIndex(
        (g) =>
          g.studentId === studentId &&
          String(g.element || '').trim().toLowerCase() === element.toLowerCase() &&
          (g.semester || 'Ganjil') === semester
      );
      if (duplicateIdx !== -1) {
        state.grades[duplicateIdx] = { ...state.grades[duplicateIdx], ...recordData };
      } else {
        state.grades.push({
          id: `grd-${Date.now()}-${Math.random().toString(36).slice(2, 6)}`,
          ...recordData
        });
      }
    }

    function saveSingleClassRowGrade(studentId) {
      const row = document.querySelector(`tr[data-class-student-id="${CSS.escape(studentId)}"]`);
      const stu = state.students.find((s) => s.id === studentId);
      if (!row || !stu) return;

      const element = (document.getElementById('gradeElementInput')?.value || '').trim()
        || state.activeLearningElement
        || 'Bilangan & Operasi Hitung';
      const semester = document.getElementById('gradeSemesterSelect')?.value || 'Ganjil';
      const getVal = (field) => clampScore(row.querySelector(`[data-field="${field}"]`)?.value ?? 0);
      const daily = [getVal('daily1'), getVal('daily2'), getVal('daily3'), getVal('daily4'), getVal('daily5')];
      const astsgs = getVal('astsgs');
      const asasgs = getVal('asasgs');

      upsertGradeRecord({ studentId, element, semester, daily, astsgs, asasgs });
      state.activeLearningElement = element;
      saveState({ touchUpdatedAt: true, syncDrive: true });
      updateTeacherStats();
      renderTeacherGradesTable();
      renderStudentReport();
      showToast(`Nilai ${stu.name} berhasil disimpan.`, 'success');
    }

    function saveAllClassGrades() {
      const rows = Array.from(document.querySelectorAll('#classGradeInputTableBody tr[data-class-student-id]'));
      if (!rows.length) {
        showToast('Tidak ada baris nilai kelas untuk disimpan.', 'warning');
        return;
      }

      const element = (document.getElementById('gradeElementInput')?.value || '').trim()
        || state.activeLearningElement
        || 'Bilangan & Operasi Hitung';
      const semester = document.getElementById('gradeSemesterSelect')?.value || 'Ganjil';

      let savedCount = 0;
      rows.forEach((row) => {
        const studentId = row.getAttribute('data-class-student-id');
        if (!studentId) return;
        const getVal = (field) => clampScore(row.querySelector(`[data-field="${field}"]`)?.value ?? 0);
        const daily = [getVal('daily1'), getVal('daily2'), getVal('daily3'), getVal('daily4'), getVal('daily5')];
        const astsgs = getVal('astsgs');
        const asasgs = getVal('asasgs');
        upsertGradeRecord({ studentId, element, semester, daily, astsgs, asasgs });
        savedCount += 1;
      });

      state.activeLearningElement = element;
      saveState({ touchUpdatedAt: true, syncDrive: true });
      updateTeacherStats();
      renderTeacherGradesTable();
      renderStudentReport();
      showToast(`${savedCount} nilai murid pada kelas terpilih berhasil disimpan.`, 'success');
    }

    function handleTeacherLogin(event) {
      event.preventDefault();
      const userVal = (document.getElementById('teacherUsernameInput')?.value || '').trim().toLowerCase();
      const passVal = (document.getElementById('teacherPasswordInput')?.value || '').trim();

      const matched = state.teachers.find(
        (t) =>
          String(t.username || '').trim().toLowerCase() === userVal &&
          String(t.password || '') === passVal
      );

      if (!matched) {
        showToast('Username atau kata sandi guru tidak sesuai.', 'error');
        return;
      }

      state.loggedInTeacherId = matched.id;
      if (Array.isArray(matched.elements) && matched.elements.length > 0) {
        state.activeLearningElement = matched.elements[0];
      }
      saveState({ touchUpdatedAt: false, syncDrive: false });
      document.getElementById('teacherLoginForm')?.reset();
      renderTeacherSection();
      showToast(`Selamat datang, ${matched.name}.`, 'success');
    }

    function handleTeacherLogout() {
      state.loggedInTeacherId = null;
      saveState({ touchUpdatedAt: false, syncDrive: false });
      renderTeacherSection();
      showToast('Anda telah keluar dari Panel Guru.', 'info');
    }

    function renderTeacherSection() {
      const loginCard = document.getElementById('teacherLoginCard');
      const workspace = document.getElementById('teacherWorkspace');
      const teacher = getLoggedInTeacher();

      if (!teacher) {
        loginCard?.classList.remove('hidden');
        workspace?.classList.add('hidden');
        return;
      }

      loginCard?.classList.add('hidden');
      workspace?.classList.remove('hidden');

      const nameBadge = document.getElementById('teacherActiveNameBadge');
      const metaText = document.getElementById('teacherActiveMetaText');
      if (nameBadge) nameBadge.textContent = teacher.name;
      if (metaText) {
        metaText.textContent = `Username: ${teacher.username} • Kelas Ampu: ${teacher.className} • ${(teacher.elements || []).length} Elemen Pembelajaran`;
      }

      populateGradeStudentSelect();
      populateTeacherFilters();
      renderActiveElementBar();
      renderClassGradeInputPanel();
      resetGradeForm();
      updateTeacherStats();
      renderTeacherGradesTable();
    }

    function populateGradeStudentSelect() {
      const sel = document.getElementById('gradeStudentSelect');
      if (!sel) return;
      if (!state.students.length) {
        sel.innerHTML = '<option value="">Belum ada murid</option>';
        return;
      }
      sel.innerHTML = state.students
        .map(
          (s) =>
            `<option value="${escapeHtml(s.id)}">${escapeHtml(s.name)} (${escapeHtml(s.nisn)} • ${escapeHtml(s.className)})</option>`
        )
        .join('');
    }

    function populateTeacherFilters() {
      const teacher = getLoggedInTeacher();
      const elements = getAllLearningElements(teacher);

      if (!elements.includes(state.activeLearningElement)) {
        state.activeLearningElement = elements[0] || 'Bilangan & Operasi Hitung';
      }

      const activeSelect = document.getElementById('activeElementSelect');
      if (activeSelect) {
        activeSelect.innerHTML = elements
          .map(
            (el) =>
              `<option value="${escapeHtml(el)}" ${el === state.activeLearningElement ? 'selected' : ''}>${escapeHtml(el)}</option>`
          )
          .join('');
      }

      const filterSelect = document.getElementById('filterTeacherElement');
      if (filterSelect) {
        const currentFilter = filterSelect.value || 'ALL';
        filterSelect.innerHTML = [
          '<option value="ALL">Semua Elemen</option>',
          ...elements.map(
            (el) =>
              `<option value="${escapeHtml(el)}" ${el === currentFilter ? 'selected' : ''}>${escapeHtml(el)}</option>`
          )
        ].join('');
      }

      const datalist = document.getElementById('learningElementSuggestions');
      if (datalist) {
        datalist.innerHTML = elements.map((el) => `<option value="${escapeHtml(el)}"></option>`).join('');
      }
    }

    function renderActiveElementBar() {
      const teacher = getLoggedInTeacher();
      const elements = getAllLearningElements(teacher);
      const displayEl = document.getElementById('activeElementDisplay');
      const chipsEl = document.getElementById('activeElementChips');

      if (displayEl) {
        displayEl.textContent = state.activeLearningElement || elements[0] || '-';
      }

      if (chipsEl) {
        chipsEl.innerHTML = elements
          .map((el) => {
            const isActive = el === state.activeLearningElement;
            return `
              <button
                type="button"
                onclick="setActiveLearningElement('${escapeHtml(el)}')"
                class="px-3 py-1.5 rounded-xl text-xs font-semibold transition ${
                  isActive
                    ? 'bg-indigo-600 text-white shadow-2xs'
                    : 'bg-white text-slate-700 border border-indigo-200 hover:bg-indigo-100/60'
                }"
              >
                ${escapeHtml(el)}
              </button>
            `;
          })
          .join('');
      }
    }

    function setActiveLearningElement(elementName) {
      const clean = String(elementName || '').trim();
      if (!clean) return;
      state.activeLearningElement = clean;
      saveState({ touchUpdatedAt: false, syncDrive: false });
      populateTeacherFilters();
      renderActiveElementBar();
      syncActiveElementToInputs();
      updateTeacherStats();
      showToast(`Elemen aktif diubah ke "${clean}".`, 'info');
    }

    function syncActiveElementToInputs() {
      const activeElem = state.activeLearningElement || '';
      const elemInput = document.getElementById('gradeElementInput');
      if (elemInput && activeElem) {
        elemInput.value = activeElem;
      }
      const filterElem = document.getElementById('filterTeacherElement');
      if (filterElem && activeElem) {
        filterElem.value = activeElem;
      }
      renderTeacherGradesTable();
    }

    function resetTeacherFilters() {
      const searchEl = document.getElementById('filterTeacherSearch');
      const elemEl = document.getElementById('filterTeacherElement');
      const semEl = document.getElementById('filterTeacherSemester');
      if (searchEl) searchEl.value = '';
      if (elemEl) elemEl.value = 'ALL';
      if (semEl) semEl.value = 'ALL';
      updateLiveGradeCalculator();
      renderTeacherGradesTable();
    }

    function getDailyFormInputs() {
      return [
        document.getElementById('gradeDaily1Input'),
        document.getElementById('gradeDaily2Input'),
        document.getElementById('gradeDaily3Input'),
        document.getElementById('gradeDaily4Input'),
        document.getElementById('gradeDaily5Input')
      ];
    }

    function getAssessmentExtraInputs() {
      return {
        astsgsInput: document.getElementById('gradeAstsgsInput'),
        asasgsInput: document.getElementById('gradeAsasgsInput')
      };
    }

    function updateLiveGradeCalculator() {
      try {
        const semSelect = document.getElementById('gradeSemesterSelect');
        const filterSem = document.getElementById('filterTeacherSemester');
        const activeSemester = semSelect
          ? semSelect.value
          : (filterSem && filterSem.value !== 'ALL' ? filterSem.value : 'Ganjil');
        const labels = getAssessmentLabelsBySemester(activeSemester);

        const astsLabelEl = document.querySelector('label[for="gradeAstsgsInput"]');
        const asasLabelEl = document.querySelector('label[for="gradeAsasgsInput"]');
        const astsInputEl = document.getElementById('gradeAstsgsInput');
        const asasInputEl = document.getElementById('gradeAsasgsInput');
        const headerAstsEl = document.getElementById('teacherHeaderAsts');
        const headerAsasEl = document.getElementById('teacherHeaderAsas');
        const hintEl = document.getElementById('gradesExcelHintText');

        if (astsLabelEl) astsLabelEl.textContent = labels.astsLabel;
        if (asasLabelEl) asasLabelEl.textContent = labels.asasLabel;
        if (astsInputEl) astsInputEl.setAttribute('aria-label', labels.astsLabel);
        if (asasInputEl) asasInputEl.setAttribute('aria-label', labels.asasLabel);
        if (headerAstsEl) headerAstsEl.textContent = labels.astsLabel;
        if (headerAsasEl) headerAsasEl.textContent = labels.asasLabel;
        if (hintEl) {
          hintEl.textContent = `Kolom didukung: NISN / Nama Murid, Elemen Pembelajaran, Semester, Harian 1–5, ${labels.astsLabel} (ASTSGs), ${labels.asasLabel} (ASASGs), Catatan.`;
        }

        const dailyInputs = getDailyFormInputs();
        const dailyScores = dailyInputs.map((inp) => clampScore(inp ? inp.value : 0));
        const { astsgsInput, asasgsInput } = getAssessmentExtraInputs();
        const astsgs = clampScore(astsgsInput ? astsgsInput.value : 0);
        const asasgs = clampScore(asasgsInput ? asasgsInput.value : 0);

        const finalScore = computeFinalScore(dailyScores, { astsgs, asasgs });
        const pred = getPredicateInfo(finalScore);

        const scoreEl = document.getElementById('liveFinalScorePreview');
        const predEl = document.getElementById('livePredicatePreview');
        if (scoreEl) scoreEl.textContent = finalScore.toFixed(1);
        if (predEl) {
          predEl.className = `inline-flex items-center px-2.5 py-1 rounded-full text-xs font-semibold ${pred.badgeCls}`;
          predEl.textContent = `${pred.code} · ${pred.label}`;
        }
      } catch (err) {
        console.error('Gagal memperbarui kalkulator nilai langsung:', err);
      }
    }

    function handleGradeStudentChange() {
      const editingId = document.getElementById('editingGradeId')?.value;
      if (editingId) return;
      const studentId = document.getElementById('gradeStudentSelect')?.value;
      const elementVal = (document.getElementById('gradeElementInput')?.value || '').trim();
      const semesterVal = document.getElementById('gradeSemesterSelect')?.value || 'Ganjil';

      const existing = state.grades.find(
        (g) => g.studentId === studentId && g.element === elementVal && (g.semester || 'Ganjil') === semesterVal
      );
      if (existing) {
        const daily = extractDailyScores(existing);
        const extras = extractAssessmentExtras(existing);
        const inputs = getDailyFormInputs();
        inputs.forEach((inp, idx) => {
          if (inp) inp.value = daily[idx];
        });
        const { astsgsInput, asasgsInput } = getAssessmentExtraInputs();
        if (astsgsInput) astsgsInput.value = extras.astsgs;
        if (asasgsInput) asasgsInput.value = extras.asasgs;
        const noteEl = document.getElementById('gradeNoteInput');
        if (noteEl) noteEl.value = existing.note || '';
        updateLiveGradeCalculator();
      }
    }

    function resetGradeForm() {
      const editingIdEl = document.getElementById('editingGradeId');
      const titleEl = document.getElementById('gradeFormTitle');
      if (editingIdEl) editingIdEl.value = '';
      if (titleEl) titleEl.textContent = 'Input Nilai Murid';

      const elemInput = document.getElementById('gradeElementInput');
      if (elemInput) {
        elemInput.value = state.activeLearningElement || getAllLearningElements(getLoggedInTeacher())[0];
      }
      const semSelect = document.getElementById('gradeSemesterSelect');
      if (semSelect) semSelect.value = 'Ganjil';
      const noteInput = document.getElementById('gradeNoteInput');
      if (noteInput) noteInput.value = '';

      getDailyFormInputs().forEach((inp) => {
        if (inp) inp.value = '0';
      });
      const { astsgsInput, asasgsInput } = getAssessmentExtraInputs();
      if (astsgsInput) astsgsInput.value = '0';
      if (asasgsInput) asasgsInput.value = '0';

      updateLiveGradeCalculator();
    }

    function handleGradeFormSubmit(event) {
      event.preventDefault();
      const editingId = (document.getElementById('editingGradeId')?.value || '').trim();
      const studentId = (document.getElementById('gradeStudentSelect')?.value || '').trim();
      const element = (document.getElementById('gradeElementInput')?.value || '').trim();
      const semester = document.getElementById('gradeSemesterSelect')?.value || 'Ganjil';
      const note = (document.getElementById('gradeNoteInput')?.value || '').trim();

      if (!studentId) {
        showToast('Pilih murid terlebih dahulu.', 'warning');
        return;
      }
      if (!element) {
        showToast('Isi elemen pembelajaran terlebih dahulu.', 'warning');
        return;
      }

      const dailyInputs = getDailyFormInputs();
      const dailyScores = dailyInputs.map((inp) => clampScore(inp ? inp.value : 0));
      const { astsgsInput, asasgsInput } = getAssessmentExtraInputs();
      const astsgs = clampScore(astsgsInput ? astsgsInput.value : 0);
      const asasgs = clampScore(asasgsInput ? asasgsInput.value : 0);

      const payload = {
        studentId,
        element,
        semester,
        daily1: dailyScores[0],
        daily2: dailyScores[1],
        daily3: dailyScores[2],
        daily4: dailyScores[3],
        daily5: dailyScores[4],
        astsgs,
        asasgs,
        note
      };

      if (editingId) {
        const idx = state.grades.findIndex((g) => g.id === editingId);
        if (idx !== -1) {
          state.grades[idx] = { ...state.grades[idx], ...payload };
          showToast('Nilai berhasil diperbarui.', 'success');
        }
      } else {
        const duplicateIdx = state.grades.findIndex(
          (g) => g.studentId === studentId && g.element.toLowerCase() === element.toLowerCase() && (g.semester || 'Ganjil') === semester
        );
        if (duplicateIdx !== -1) {
          state.grades[duplicateIdx] = { ...state.grades[duplicateIdx], ...payload };
          showToast('Nilai yang sudah ada pada elemen & semester ini diperbarui.', 'success');
        } else {
          state.grades.push({
            id: `grd-${Date.now()}-${Math.random().toString(36).slice(2, 6)}`,
            ...payload
          });
          showToast('Nilai baru berhasil disimpan.', 'success');
        }
      }

      state.activeLearningElement = element;
      saveState({ touchUpdatedAt: true, syncDrive: true });
      populateTeacherFilters();
      renderActiveElementBar();
      updateTeacherStats();
      renderTeacherGradesTable();
      renderStudentReport();
      resetGradeForm();
    }

    function editGradeRecord(gradeId) {
      const record = state.grades.find((g) => g.id === gradeId);
      if (!record) return;

      const editingIdEl = document.getElementById('editingGradeId');
      const titleEl = document.getElementById('gradeFormTitle');
      const studentSelect = document.getElementById('gradeStudentSelect');
      const elementInput = document.getElementById('gradeElementInput');
      const semesterSelect = document.getElementById('gradeSemesterSelect');
      const noteInput = document.getElementById('gradeNoteInput');

      if (editingIdEl) editingIdEl.value = record.id;
      if (titleEl) titleEl.textContent = 'Edit Nilai Murid';
      if (studentSelect) studentSelect.value = record.studentId;
      if (elementInput) elementInput.value = record.element;
      if (semesterSelect) semesterSelect.value = record.semester || 'Ganjil';
      if (noteInput) noteInput.value = record.note || '';

      const daily = extractDailyScores(record);
      getDailyFormInputs().forEach((inp, i) => {
        if (inp) inp.value = daily[i];
      });

      const extras = extractAssessmentExtras(record);
      const { astsgsInput, asasgsInput } = getAssessmentExtraInputs();
      if (astsgsInput) astsgsInput.value = extras.astsgs;
      if (asasgsInput) asasgsInput.value = extras.asasgs;

      updateLiveGradeCalculator();
      document.getElementById('gradeForm')?.scrollIntoView({ behavior: 'smooth', block: 'center' });
    }

    async function deleteGradeRecord(gradeId) {
      const ok = await openConfirmModal({
        title: 'Hapus Data Nilai',
        message: 'Apakah Anda yakin ingin menghapus data nilai ini?',
        okLabel: 'Hapus'
      });
      if (!ok) return;

      state.grades = state.grades.filter((g) => g.id !== gradeId);
      saveState({ touchUpdatedAt: true, syncDrive: true });
      updateTeacherStats();
      renderTeacherGradesTable();
      renderStudentReport();
      showToast('Data nilai telah dihapus.', 'info');
    }

    function getFilteredTeacherGrades() {
      const searchQ = (document.getElementById('filterTeacherSearch')?.value || '').trim().toLowerCase();
      const elemFilter = document.getElementById('filterTeacherElement')?.value || 'ALL';
      const semFilter = document.getElementById('filterTeacherSemester')?.value || 'ALL';

      return state.grades
        .map((g) => {
          const student = state.students.find((s) => s.id === g.studentId);
          const finalScore = computeFinalScore(g);
          const pred = getPredicateInfo(finalScore);
          return {
            ...g,
            studentName: student ? student.name : 'Murid Terhapus',
            studentNisn: student ? student.nisn : '-',
            studentClass: student ? student.className : '-',
            finalScore,
            pred
          };
        })
        .filter((item) => {
          if (elemFilter !== 'ALL' && item.element !== elemFilter) return false;
          if (semFilter !== 'ALL' && (item.semester || 'Ganjil') !== semFilter) return false;
          if (searchQ) {
            const hay = `${item.studentName} ${item.studentNisn} ${item.element}`.toLowerCase();
            if (!hay.includes(searchQ)) return false;
          }
          return true;
        });
    }

    function updateTeacherStats() {
      const grid = document.getElementById('teacherStatsGrid');
      if (!grid) return;

      const activeElem = state.activeLearningElement || '-';
      const activeGrades = state.grades.filter((g) => g.element === activeElem);
      const avgActive = activeGrades.length
        ? (activeGrades.reduce((sum, g) => sum + computeFinalScore(g), 0) / activeGrades.length).toFixed(1)
        : '0.0';
      const passCount = activeGrades.filter((g) => computeFinalScore(g) >= 75).length;

      grid.innerHTML = `
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs">
          <p class="text-xs font-semibold text-slate-400">Total Murid</p>
          <p class="text-2xl font-extrabold text-slate-900 mt-1">${state.students.length}</p>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs">
          <p class="text-xs font-semibold text-slate-400">Nilai pada Elemen Aktif</p>
          <p class="text-2xl font-extrabold text-indigo-700 mt-1">${activeGrades.length}</p>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs">
          <p class="text-xs font-semibold text-slate-400">Rata-Rata Elemen Aktif</p>
          <p class="text-2xl font-extrabold text-slate-900 mt-1">${avgActive}</p>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs">
          <p class="text-xs font-semibold text-slate-400">Tuntas (&ge; 75.0)</p>
          <p class="text-2xl font-extrabold text-emerald-700 mt-1">${passCount}</p>
        </div>
      `;
    }

    function renderTeacherGradesTable() {
      const tbody = document.getElementById('teacherGradesTableBody');
      if (!tbody) return;

      const rows = getFilteredTeacherGrades();
      if (!rows.length) {
        tbody.innerHTML = `
          <tr>
            <td colspan="13" class="px-4 py-8 text-center text-slate-500">
              Tidak ada data nilai yang sesuai dengan filter saat ini.
            </td>
          </tr>
        `;
        return;
      }

      tbody.innerHTML = rows
        .map((item) => {
          const daily = extractDailyScores(item);
          const extras = extractAssessmentExtras(item);
          return `
            <tr class="hover:bg-slate-50/80 transition">
              <td class="px-3 py-3">
                <div class="font-semibold text-slate-900">${escapeHtml(item.studentName)}</div>
                <div class="text-xs text-slate-500">${escapeHtml(item.studentNisn)} &bull; ${escapeHtml(item.studentClass)}</div>
              </td>
              <td class="px-3 py-3 font-medium text-slate-800">${escapeHtml(item.element)}</td>
              <td class="px-3 py-3 text-center text-slate-600">${escapeHtml(item.semester || 'Ganjil')}</td>
              <td class="px-2.5 py-3 text-center font-mono">${daily[0].toFixed(1)}</td>
              <td class="px-2.5 py-3 text-center font-mono">${daily[1].toFixed(1)}</td>
              <td class="px-2.5 py-3 text-center font-mono">${daily[2].toFixed(1)}</td>
              <td class="px-2.5 py-3 text-center font-mono">${daily[3].toFixed(1)}</td>
              <td class="px-2.5 py-3 text-center font-mono">${daily[4].toFixed(1)}</td>
              <td class="px-2.5 py-3 text-center font-mono font-semibold text-indigo-700">${extras.astsgs.toFixed(1)}</td>
              <td class="px-2.5 py-3 text-center font-mono font-semibold text-indigo-700">${extras.asasgs.toFixed(1)}</td>
              <td class="px-3 py-3 text-center font-bold text-slate-900">${item.finalScore.toFixed(1)}</td>
              <td class="px-3 py-3 text-center">
                <span class="inline-flex items-center px-2 py-0.5 rounded-full text-xs font-semibold ${item.pred.badgeCls}">
                  ${item.pred.code}
                </span>
              </td>
              <td class="px-3 py-3 text-right whitespace-nowrap">
                <button
                  type="button"
                  onclick="editGradeRecord('${escapeHtml(item.id)}')"
                  class="px-2.5 py-1 rounded-lg bg-indigo-50 hover:bg-indigo-100 text-indigo-700 text-xs font-semibold transition mr-1"
                >
                  Edit
                </button>
                <button
                  type="button"
                  onclick="deleteGradeRecord('${escapeHtml(item.id)}')"
                  class="px-2.5 py-1 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-semibold transition"
                >
                  Hapus
                </button>
              </td>
            </tr>
          `;
        })
        .join('');
    }

    // ---------------- Impor & Ekspor Excel / CSV ----------------
    function pickRowField(row, candidates) {
      if (!row || typeof row !== 'object') return '';
      const keys = Object.keys(row);
      for (const cand of candidates) {
        const target = cand.toLowerCase().replace(/[^a-z0-9]/g, '');
        const matchedKey = keys.find((k) => k.toLowerCase().replace(/[^a-z0-9]/g, '') === target);
        if (matchedKey !== undefined && row[matchedKey] !== undefined && row[matchedKey] !== null) {
          return row[matchedKey];
        }
      }
      return '';
    }

    function parseScoreCell(val) {
      if (val === '' || val === null || val === undefined) return 0;
      const normalized = String(val).replace(',', '.').trim();
      const num = Number(normalized);
      return Number.isFinite(num) ? clampScore(num) : 0;
    }

    function readSpreadsheetRows(file) {
      return new Promise((resolve, reject) => {
        if (!window.XLSX) {
          reject(new Error('Pustaka pembaca Excel (XLSX) belum termuat.'));
          return;
        }
        const reader = new FileReader();
        reader.onload = (e) => {
          try {
            const data = new Uint8Array(e.target.result);
            const workbook = window.XLSX.read(data, { type: 'array' });
            const firstSheetName = workbook.SheetNames[0];
            const worksheet = workbook.Sheets[firstSheetName];
            const jsonRows = window.XLSX.utils.sheet_to_json(worksheet, { defval: '' });
            resolve(jsonRows);
          } catch (err) {
            reject(err);
          }
        };
        reader.onerror = () => reject(new Error('Gagal membaca file yang dipilih.'));
        reader.readAsArrayBuffer(file);
      });
    }

    function exportRowsToExcel(rows, fileName, sheetName = 'Data') {
      if (!window.XLSX) {
        showToast('Pustaka ekspor Excel belum tersedia.', 'error');
        return;
      }
      const ws = window.XLSX.utils.json_to_sheet(rows);
      const wb = window.XLSX.utils.book_new();
      window.XLSX.utils.book_append_sheet(wb, ws, sheetName);
      window.XLSX.writeFile(wb, fileName);
      showToast(`File ${fileName} berhasil diunduh.`, 'success');
    }

    function downloadGradesTemplate() {
      const sampleRows = [
        {
          NISN: '2026001',
          Nama_Murid: 'Aulia Rahmawati',
          Elemen_Pembelajaran: state.activeLearningElement || 'Bilangan & Operasi Hitung',
          Semester: 'Ganjil',
          Harian_1: 88,
          Harian_2: 90,
          Harian_3: 87,
          Harian_4: 91,
          Harian_5: 89,
          ASTSGs: 90,
          ASASGs: 92,
          Catatan: 'Sangat baik'
        }
      ];
      exportRowsToExcel(sampleRows, 'template-nilai-edunilai.xlsx', 'Nilai');
    }

    function exportFilteredGradesToExcel() {
      const rows = getFilteredTeacherGrades().map((g) => {
        const daily = extractDailyScores(g);
        const extras = extractAssessmentExtras(g);
        return {
          NISN: g.studentNisn,
          Nama_Murid: g.studentName,
          Kelas: g.studentClass,
          Elemen_Pembelajaran: g.element,
          Semester: g.semester || 'Ganjil',
          Harian_1: daily[0],
          Harian_2: daily[1],
          Harian_3: daily[2],
          Harian_4: daily[3],
          Harian_5: daily[4],
          ASTSGs: extras.astsgs,
          ASASGs: extras.asasgs,
          Nilai_Akhir: g.finalScore,
          Predikat: g.pred.code,
          Catatan: g.note || ''
        };
      });
      if (!rows.length) {
        showToast('Tidak ada data nilai untuk diekspor.', 'warning');
        return;
      }
      exportRowsToExcel(rows, 'rekap-nilai-murid.xlsx', 'RekapNilai');
    }

    async function handleGradesExcelFileSelect(event) {
      const file = event?.target?.files?.[0];
      if (!file) return;

      try {
        const rawRows = await readSpreadsheetRows(file);
        if (!rawRows.length) {
          showToast('File kosong atau tidak memiliki baris data.', 'warning');
          return;
        }

        const mapped = [];
        for (const r of rawRows) {
          const nisnRaw = String(pickRowField(r, ['nisn', 'no_induk']) || '').trim();
          const nameRaw = String(pickRowField(r, ['nama_murid', 'nama', 'murid', 'student']) || '').trim();
          const student = state.students.find(
            (s) =>
              (nisnRaw && String(s.nisn).trim() === nisnRaw) ||
              (nameRaw && String(s.name).trim().toLowerCase() === nameRaw.toLowerCase())
          );
          if (!student) continue;

          const element = String(
            pickRowField(r, ['elemen_pembelajaran', 'elemen', 'learning_element']) ||
            state.activeLearningElement ||
            'Bilangan & Operasi Hitung'
          ).trim();
          const semester = String(pickRowField(r, ['semester', 'sem']) || 'Ganjil').trim() || 'Ganjil';
          const daily1 = parseScoreCell(pickRowField(r, ['harian_1', 'h1', 'daily1', 'nh1']));
          const daily2 = parseScoreCell(pickRowField(r, ['harian_2', 'h2', 'daily2', 'nh2']));
          const daily3 = parseScoreCell(pickRowField(r, ['harian_3', 'h3', 'daily3', 'nh3']));
          const daily4 = parseScoreCell(pickRowField(r, ['harian_4', 'h4', 'daily4', 'nh4']));
          const daily5 = parseScoreCell(pickRowField(r, ['harian_5', 'h5', 'daily5', 'nh5']));
          const astsgs = parseScoreCell(pickRowField(r, ['astsgn', 'astsgs', 'asts', 'pts']));
          const asasgs = parseScoreCell(pickRowField(r, ['asasgn', 'asasgs', 'asas', 'pas']));
          const note = String(pickRowField(r, ['catatan', 'note', 'keterangan']) || '').trim();

          mapped.push({
            studentId: student.id,
            studentName: student.name,
            studentNisn: student.nisn,
            element,
            semester,
            daily1,
            daily2,
            daily3,
            daily4,
            daily5,
            astsgs,
            asasgs,
            note
          });
        }

        if (!mapped.length) {
          showToast('Tidak ada baris nilai yang cocok dengan data murid terdaftar.', 'warning');
          return;
        }

        let importedCount = 0;
        for (const item of mapped) {
          const idx = state.grades.findIndex(
            (g) =>
              g.studentId === item.studentId &&
              g.element.toLowerCase() === item.element.toLowerCase() &&
              (g.semester || 'Ganjil').toLowerCase() === item.semester.toLowerCase()
          );
          const recordData = {
            studentId: item.studentId,
            element: item.element,
            semester: item.semester,
            daily1: item.daily1,
            daily2: item.daily2,
            daily3: item.daily3,
            daily4: item.daily4,
            daily5: item.daily5,
            astsgs: item.astsgs,
            asasgs: item.asasgs,
            note: item.note
          };
          if (idx !== -1) {
            state.grades[idx] = { ...state.grades[idx], ...recordData };
          } else {
            state.grades.push({
              id: `grd-${Date.now()}-${Math.random().toString(36).slice(2, 7)}`,
              ...recordData
            });
          }
          importedCount += 1;
        }

        clearGradesImportPreview();
        persistImportedEntitiesToDatabase();
        populateTeacherFilters();
        updateTeacherStats();
        renderTeacherGradesTable();
        renderStudentReport();
        showToast(`${importedCount} data nilai berhasil diimpor dan otomatis tersimpan ke database nilai.`, 'success');
      } catch (err) {
        console.error('Gagal membaca file nilai:', err);
        showToast(err.message || 'Gagal memproses file impor nilai.', 'error');
      } finally {
        if (event?.target) event.target.value = '';
      }
    }

    function commitGradesImport() {
      if (!pendingGradesImportRows.length) return;
      for (const item of pendingGradesImportRows) {
        const idx = state.grades.findIndex(
          (g) =>
            g.studentId === item.studentId &&
            g.element.toLowerCase() === item.element.toLowerCase() &&
            (g.semester || 'Ganjil').toLowerCase() === item.semester.toLowerCase()
        );
        const recordData = {
          studentId: item.studentId,
          element: item.element,
          semester: item.semester,
          daily1: item.daily1,
          daily2: item.daily2,
          daily3: item.daily3,
          daily4: item.daily4,
          daily5: item.daily5,
          astsgs: item.astsgs,
          asasgs: item.asasgs,
          note: item.note
        };
        if (idx !== -1) {
          state.grades[idx] = { ...state.grades[idx], ...recordData };
        } else {
          state.grades.push({
            id: `grd-${Date.now()}-${Math.random().toString(36).slice(2, 7)}`,
            ...recordData
          });
        }
      }

      const count = pendingGradesImportRows.length;
      clearGradesImportPreview();
      saveState({ touchUpdatedAt: true, syncDrive: true });
      populateTeacherFilters();
      updateTeacherStats();
      renderTeacherGradesTable();
      renderStudentReport();
      showToast(`${count} data nilai berhasil disimpan.`, 'success');
    }

    function clearGradesImportPreview() {
      pendingGradesImportRows = [];
      const previewEl = document.getElementById('gradesImportPreviewContainer');
      if (previewEl) {
        previewEl.innerHTML = '';
        previewEl.classList.add('hidden');
      }
    }

    function exportStudentsToExcel() {
      const rows = state.students.map((s) => ({
        NISN: s.nisn,
        Nama_Murid: s.name,
        Kelas: s.className,
        Wali_Kelas: s.homeroomTeacher || '',
        Jenis_Kelamin: s.gender || 'L'
      }));
      exportRowsToExcel(rows, 'data-murid.xlsx', 'Murid');
    }

    function persistImportedStudentsToDatabase() {
      const snapshot = buildDatabaseSnapshotPayload();
      const roomCode = (state.gdrive?.syncRoomCode || '').trim()
        || ((state.gdrive?.fileId || '').startsWith('free-')
          ? state.gdrive.fileId.replace(/^free-/, '')
          : `${(state.gdrive?.databaseName || DEFAULT_EDUDRIVE_DB_NAME).toLowerCase().replace(/[^a-z0-9-_]/g, '-') || 'edudrive-sekolah'}-gratis`);

      saveFreeDriveDatabase(roomCode, snapshot);
      state.gdrive = {
        ...state.gdrive,
        syncRoomCode: roomCode,
        fileId: state.gdrive?.fileId || `free-${roomCode}`
      };
      saveState({ touchUpdatedAt: true, syncDrive: true });
    }

    function persistImportedEntitiesToDatabase() {
      persistImportedStudentsToDatabase();
    }

    async function handleStudentsExcelFileSelect(event) {
      const file = event?.target?.files?.[0];
      if (!file) return;
      try {
        const rawRows = await readSpreadsheetRows(file);
        let importedCount = 0;
        for (const r of rawRows) {
          const nisn = String(pickRowField(r, ['nisn', 'no_induk', 'id']) || '').trim();
          const name = String(pickRowField(r, ['nama_murid', 'nama', 'name', 'murid']) || '').trim();
          const className = String(pickRowField(r, ['kelas', 'class', 'rombel']) || '5A').trim() || '5A';
          const homeroomTeacher = String(pickRowField(r, ['wali_kelas', 'walikelas', 'wali kelas', 'homeroom_teacher', 'homeroom']) || '').trim();
          const genderRaw = String(pickRowField(r, ['jenis_kelamin', 'jk', 'gender', 'lp']) || 'L').trim().toUpperCase();
          const gender = genderRaw.startsWith('P') ? 'P' : 'L';

          if (!nisn || !name) continue;
          const existingIdx = state.students.findIndex((s) => String(s.nisn).trim() === nisn);
          if (existingIdx !== -1) {
            state.students[existingIdx] = { ...state.students[existingIdx], nisn, name, className, homeroomTeacher, gender };
          } else {
            state.students.push({
              id: `stu-${Date.now()}-${Math.random().toString(36).slice(2, 6)}`,
              nisn,
              name,
              className,
              homeroomTeacher,
              gender
            });
          }
          importedCount += 1;
        }

        if (!importedCount) {
          showToast('Tidak ada data murid valid pada file.', 'warning');
          return;
        }

        persistImportedStudentsToDatabase();
        updateAdminStats();
        renderGoogleDrivePanel();
        renderAdminStudentsTable();
        populateStudentSelect();
        populateGradeStudentSelect();
        renderStudentReport();
        showToast(`${importedCount} data murid berhasil diimpor dan otomatis tersimpan ke database.`, 'success');
      } catch (err) {
        console.error('Gagal impor murid:', err);
        showToast(err.message || 'Gagal mengimpor data murid.', 'error');
      } finally {
        if (event?.target) event.target.value = '';
      }
    }

    function exportTeachersToExcel() {
      const rows = state.teachers.map((t) => ({
        Nama_Guru: t.name,
        Username: t.username,
        Password: t.password,
        Kelas: t.className,
        Elemen_Pembelajaran: (t.elements || []).join(', ')
      }));
      exportRowsToExcel(rows, 'data-guru.xlsx', 'Guru');
    }

    async function handleTeachersExcelFileSelect(event) {
      const file = event?.target?.files?.[0];
      if (!file) return;
      try {
        const rawRows = await readSpreadsheetRows(file);
        let importedCount = 0;
        for (const r of rawRows) {
          const name = String(pickRowField(r, ['nama_guru', 'nama', 'name', 'guru']) || '').trim();
          const username = String(pickRowField(r, ['username', 'user']) || '').trim();
          const password = String(pickRowField(r, ['password', 'sandi', 'kata_sandi']) || 'guru123').trim() || 'guru123';
          const className = String(pickRowField(r, ['kelas', 'class', 'rombel']) || '5A').trim() || '5A';
          const elementsRaw = String(pickRowField(r, ['elemen_pembelajaran', 'elemen', 'elements']) || '').trim();
          const elements = elementsRaw
            ? elementsRaw.split(',').map((s) => s.trim()).filter(Boolean)
            : ['Bilangan & Operasi Hitung'];

          if (!name || !username) continue;
          const existingIdx = state.teachers.findIndex(
            (t) => String(t.username).trim().toLowerCase() === username.toLowerCase()
          );
          if (existingIdx !== -1) {
            state.teachers[existingIdx] = { ...state.teachers[existingIdx], name, username, password, className, elements };
          } else {
            state.teachers.push({
              id: `tch-${Date.now()}-${Math.random().toString(36).slice(2, 6)}`,
              name,
              username,
              password,
              className,
              elements
            });
          }
          importedCount += 1;
        }

        if (!importedCount) {
          showToast('Tidak ada data guru valid pada file.', 'warning');
          return;
        }

        persistImportedEntitiesToDatabase();
        updateAdminStats();
        renderGoogleDrivePanel();
        renderAdminTeachersTable();
        populateTeacherFilters();
        renderActiveElementBar();
        showToast(`${importedCount} data guru berhasil diimpor dan otomatis tersimpan ke database.`, 'success');
      } catch (err) {
        console.error('Gagal impor guru:', err);
        showToast(err.message || 'Gagal mengimpor data guru.', 'error');
      } finally {
        if (event?.target) event.target.value = '';
      }
    }

    // ---------------- Login & Panel Admin ----------------
    function handleAdminLogin(event) {
      event.preventDefault();
      const userVal = (document.getElementById('adminUsernameInput')?.value || '').trim();
      const passVal = (document.getElementById('adminPasswordInput')?.value || '').trim();

      if (userVal === state.adminAccount.username && passVal === state.adminAccount.password) {
        state.isAdminLoggedIn = true;
        saveState({ touchUpdatedAt: false, syncDrive: false });
        document.getElementById('adminLoginForm')?.reset();
        renderAdminSection();
        showToast('Berhasil masuk ke Panel Admin.', 'success');
      } else {
        showToast('Username atau kata sandi admin salah.', 'error');
      }
    }

    function handleAdminLogout() {
      state.isAdminLoggedIn = false;
      saveState({ touchUpdatedAt: false, syncDrive: false });
      renderAdminSection();
      showToast('Keluar dari Panel Admin.', 'info');
    }

    function renderAdminSection() {
      const loginCard = document.getElementById('adminLoginCard');
      const workspace = document.getElementById('adminWorkspace');

      if (!state.isAdminLoggedIn) {
        loginCard?.classList.remove('hidden');
        workspace?.classList.add('hidden');
        return;
      }

      loginCard?.classList.add('hidden');
      workspace?.classList.remove('hidden');

      const adminLastSyncEl = document.getElementById('adminLastSyncText');
      if (adminLastSyncEl) {
        adminLastSyncEl.textContent = `Pembaruan terakhir: ${formatDateTimeId(state.lastUpdatedAt)} • Sinkron Drive: ${formatDateTimeId(state.gdrive?.lastDriveSyncAt)}`;
      }

      const setUserEl = document.getElementById('adminSettingUsername');
      const setPassEl = document.getElementById('adminSettingPassword');
      if (setUserEl) setUserEl.value = state.adminAccount.username;
      if (setPassEl) setPassEl.value = state.adminAccount.password;

      updateAdminStats();
      renderGoogleDrivePanel();
      renderAdminStudentsTable();
      renderAdminTeachersTable();
    }

    function updateAdminStats() {
      const grid = document.getElementById('adminStatsGrid');
      if (!grid) return;

      grid.innerHTML = `
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs">
          <p class="text-xs font-semibold text-slate-400">Jumlah Murid</p>
          <p class="text-2xl font-extrabold text-slate-900 mt-1">${state.students.length}</p>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs">
          <p class="text-xs font-semibold text-slate-400">Jumlah Guru</p>
          <p class="text-2xl font-extrabold text-indigo-700 mt-1">${state.teachers.length}</p>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs">
          <p class="text-xs font-semibold text-slate-400">Total Entri Nilai</p>
          <p class="text-2xl font-extrabold text-slate-900 mt-1">${state.grades.length}</p>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs">
          <p class="text-xs font-semibold text-slate-400">Status Google Drive</p>
          <p class="text-sm font-bold text-emerald-700 mt-2 truncate">${state.gdrive?.fileId ? 'Database Terhubung' : 'Belum Terhubung'}</p>
        </div>
      `;
    }

    function resetStudentForm() {
      const editId = document.getElementById('editingStudentId');
      if (editId) editId.value = '';
      document.getElementById('studentForm')?.reset();
    }

    function handleStudentFormSubmit(event) {
      event.preventDefault();
      const editingId = (document.getElementById('editingStudentId')?.value || '').trim();
      const nisn = (document.getElementById('studentNisnInput')?.value || '').trim();
      const name = (document.getElementById('studentNameInput')?.value || '').trim();
      const className = (document.getElementById('studentClassInput')?.value || '').trim() || '5A';
      const homeroomTeacher = (document.getElementById('studentHomeroomInput')?.value || '').trim();
      const gender = document.getElementById('studentGenderInput')?.value || 'L';

      if (!nisn || !name) {
        showToast('NISN dan nama murid wajib diisi.', 'warning');
        return;
      }

      if (editingId) {
        const idx = state.students.findIndex((s) => s.id === editingId);
        if (idx !== -1) {
          state.students[idx] = { ...state.students[idx], nisn, name, className, homeroomTeacher, gender };
          showToast('Data murid diperbarui.', 'success');
        }
      } else {
        state.students.push({
          id: `stu-${Date.now()}-${Math.random().toString(36).slice(2, 6)}`,
          nisn,
          name,
          className,
          homeroomTeacher,
          gender
        });
        showToast('Murid baru ditambahkan.', 'success');
      }

      saveState({ touchUpdatedAt: true, syncDrive: true });
      resetStudentForm();
      updateAdminStats();
      renderAdminStudentsTable();
      populateStudentSelect();
      populateGradeStudentSelect();
      renderStudentReport();
    }

    function editStudentRecord(studentId) {
      const stu = state.students.find((s) => s.id === studentId);
      if (!stu) return;
      document.getElementById('editingStudentId').value = stu.id;
      document.getElementById('studentNisnInput').value = stu.nisn;
      document.getElementById('studentNameInput').value = stu.name;
      document.getElementById('studentClassInput').value = stu.className;
      const homeroomEl = document.getElementById('studentHomeroomInput');
      if (homeroomEl) homeroomEl.value = stu.homeroomTeacher || '';
      document.getElementById('studentGenderInput').value = stu.gender || 'L';
      document.getElementById('studentForm')?.scrollIntoView({ behavior: 'smooth', block: 'center' });
    }

    async function deleteStudentRecord(studentId) {
      const ok = await openConfirmModal({
        title: 'Hapus Data Murid',
        message: 'Menghapus murid juga akan menghapus nilai yang terkait dengan murid ini. Lanjutkan?',
        okLabel: 'Hapus Murid'
      });
      if (!ok) return;

      state.students = state.students.filter((s) => s.id !== studentId);
      state.grades = state.grades.filter((g) => g.studentId !== studentId);
      if (state.selectedStudentId === studentId) {
        state.selectedStudentId = state.students[0]?.id || '';
      }

      saveState({ touchUpdatedAt: true, syncDrive: true });
      updateAdminStats();
      renderAdminStudentsTable();
      populateStudentSelect();
      populateGradeStudentSelect();
      renderStudentReport();
      renderTeacherGradesTable();
      showToast('Data murid telah dihapus.', 'info');
    }

    function renderAdminStudentsTable() {
      const tbody = document.getElementById('adminStudentsTableBody');
      if (!tbody) return;
      if (!state.students.length) {
        tbody.innerHTML = '<tr><td colspan="6" class="px-4 py-6 text-center text-slate-500">Belum ada data murid.</td></tr>';
        return;
      }

      tbody.innerHTML = state.students
        .map(
          (s) => `
            <tr class="hover:bg-slate-50/80">
              <td class="px-4 py-3 font-mono text-slate-700">${escapeHtml(s.nisn)}</td>
              <td class="px-4 py-3 font-semibold text-slate-900">${escapeHtml(s.name)}</td>
              <td class="px-4 py-3 text-center text-slate-700">${escapeHtml(s.className)}</td>
              <td class="px-4 py-3 text-left text-slate-600">${escapeHtml(s.homeroomTeacher || '-')}</td>
              <td class="px-4 py-3 text-center text-slate-600">${escapeHtml(s.gender || 'L')}</td>
              <td class="px-4 py-3 text-right whitespace-nowrap">
                <button type="button" onclick="editStudentRecord('${escapeHtml(s.id)}')" class="px-2.5 py-1 rounded-lg bg-indigo-50 hover:bg-indigo-100 text-indigo-700 text-xs font-semibold mr-1">Edit</button>
                <button type="button" onclick="deleteStudentRecord('${escapeHtml(s.id)}')" class="px-2.5 py-1 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-semibold">Hapus</button>
              </td>
            </tr>
          `
        )
        .join('');
    }

    function resetTeacherForm() {
      const editId = document.getElementById('editingTeacherId');
      if (editId) editId.value = '';
      document.getElementById('teacherForm')?.reset();
    }

    function handleTeacherFormSubmit(event) {
      event.preventDefault();
      const editingId = (document.getElementById('editingTeacherId')?.value || '').trim();
      const name = (document.getElementById('teacherNameInput')?.value || '').trim();
      const username = (document.getElementById('teacherUsernameFormInput')?.value || '').trim();
      const password = (document.getElementById('teacherPasswordFormInput')?.value || '').trim() || 'guru123';
      const className = (document.getElementById('teacherClassFormInput')?.value || '').trim() || '5A';
      const elemRaw = (document.getElementById('teacherElementsFormInput')?.value || '').trim();
      const elements = elemRaw
        ? elemRaw.split(',').map((s) => s.trim()).filter(Boolean)
        : ['Bilangan & Operasi Hitung'];

      if (!name || !username) {
        showToast('Nama dan username guru wajib diisi.', 'warning');
        return;
      }

      if (editingId) {
        const idx = state.teachers.findIndex((t) => t.id === editingId);
        if (idx !== -1) {
          state.teachers[idx] = { ...state.teachers[idx], name, username, password, className, elements };
          showToast('Data guru diperbarui.', 'success');
        }
      } else {
        state.teachers.push({
          id: `tch-${Date.now()}-${Math.random().toString(36).slice(2, 6)}`,
          name,
          username,
          password,
          className,
          elements
        });
        showToast('Guru baru ditambahkan.', 'success');
      }

      saveState({ touchUpdatedAt: true, syncDrive: true });
      resetTeacherForm();
      updateAdminStats();
      renderAdminTeachersTable();
      populateTeacherFilters();
      renderActiveElementBar();
    }

    function editTeacherRecord(teacherId) {
      const tch = state.teachers.find((t) => t.id === teacherId);
      if (!tch) return;
      document.getElementById('editingTeacherId').value = tch.id;
      document.getElementById('teacherNameInput').value = tch.name;
      document.getElementById('teacherUsernameFormInput').value = tch.username;
      document.getElementById('teacherPasswordFormInput').value = tch.password;
      document.getElementById('teacherClassFormInput').value = tch.className;
      document.getElementById('teacherElementsFormInput').value = (tch.elements || []).join(', ');
      document.getElementById('teacherForm')?.scrollIntoView({ behavior: 'smooth', block: 'center' });
    }

    async function deleteTeacherRecord(teacherId) {
      const ok = await openConfirmModal({
        title: 'Hapus Akun Guru',
        message: 'Apakah Anda yakin ingin menghapus data guru ini?',
        okLabel: 'Hapus Guru'
      });
      if (!ok) return;

      state.teachers = state.teachers.filter((t) => t.id !== teacherId);
      if (state.loggedInTeacherId === teacherId) {
        state.loggedInTeacherId = null;
      }

      saveState({ touchUpdatedAt: true, syncDrive: true });
      updateAdminStats();
      renderAdminTeachersTable();
      populateTeacherFilters();
      showToast('Data guru dihapus.', 'info');
    }

    function renderAdminTeachersTable() {
      const tbody = document.getElementById('adminTeachersTableBody');
      if (!tbody) return;
      if (!state.teachers.length) {
        tbody.innerHTML = '<tr><td colspan="5" class="px-4 py-6 text-center text-slate-500">Belum ada data guru.</td></tr>';
        return;
      }

      tbody.innerHTML = state.teachers
        .map(
          (t) => `
            <tr class="hover:bg-slate-50/80">
              <td class="px-4 py-3 font-semibold text-slate-900">${escapeHtml(t.name)}</td>
              <td class="px-4 py-3 font-mono text-slate-700">${escapeHtml(t.username)}</td>
              <td class="px-4 py-3 text-center text-slate-700">${escapeHtml(t.className)}</td>
              <td class="px-4 py-3 text-slate-600 text-xs">${escapeHtml((t.elements || []).join(', '))}</td>
              <td class="px-4 py-3 text-right whitespace-nowrap">
                <button type="button" onclick="editTeacherRecord('${escapeHtml(t.id)}')" class="px-2.5 py-1 rounded-lg bg-indigo-50 hover:bg-indigo-100 text-indigo-700 text-xs font-semibold mr-1">Edit</button>
                <button type="button" onclick="deleteTeacherRecord('${escapeHtml(t.id)}')" class="px-2.5 py-1 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-semibold">Hapus</button>
              </td>
            </tr>
          `
        )
        .join('');
    }

    function handleAdminCredentialsSave(event) {
      event.preventDefault();
      const newUser = (document.getElementById('adminSettingUsername')?.value || '').trim();
      const newPass = (document.getElementById('adminSettingPassword')?.value || '').trim();
      if (!newUser || !newPass) {
        showToast('Username dan kata sandi admin wajib diisi.', 'warning');
        return;
      }
      state.adminAccount = { username: newUser, password: newPass };
      saveState({ touchUpdatedAt: true, syncDrive: true });
      showToast('Kredensial administrator berhasil diperbarui.', 'success');
    }

    function exportDatabaseToExcel() {
      try {
        if (!window.XLSX) {
          showToast('Pustaka ekspor Excel belum tersedia.', 'error');
          return;
        }

        const wb = window.XLSX.utils.book_new();

        const studentRows = (state.students || []).map((s) => ({
          ID: s.id || '',
          NISN: s.nisn || '',
          Nama_Murid: s.name || '',
          Kelas: s.className || '',
          Wali_Kelas: s.homeroomTeacher || '',
          Jenis_Kelamin: s.gender || 'L'
        }));
        window.XLSX.utils.book_append_sheet(
          wb,
          window.XLSX.utils.json_to_sheet(studentRows),
          'Murid'
        );

        const teacherRows = (state.teachers || []).map((t) => ({
          ID: t.id || '',
          Nama_Guru: t.name || '',
          Username: t.username || '',
          Password: t.password || '',
          Kelas: t.className || '',
          Elemen_Pembelajaran: Array.isArray(t.elements) ? t.elements.join(', ') : String(t.elements || '')
        }));
        window.XLSX.utils.book_append_sheet(
          wb,
          window.XLSX.utils.json_to_sheet(teacherRows),
          'Guru'
        );

        const gradeRows = (state.grades || []).map((g) => {
          const student = (state.students || []).find((s) => s.id === g.studentId);
          const daily = extractDailyScores(g);
          const extras = extractAssessmentExtras(g);
          const finalScore = computeFinalScore(g);
          const pred = getPredicateInfo(finalScore);
          return {
            ID: g.id || '',
            NISN: student ? student.nisn : '',
            Nama_Murid: student ? student.name : 'Murid Terhapus',
            Kelas: student ? student.className : '',
            Elemen_Pembelajaran: g.element || '',
            Semester: g.semester || 'Ganjil',
            Harian_1: daily[0],
            Harian_2: daily[1],
            Harian_3: daily[2],
            Harian_4: daily[3],
            Harian_5: daily[4],
            ASTSGs: extras.astsgs,
            ASASGs: extras.asasgs,
            Nilai_Akhir: finalScore,
            Predikat: pred.code,
            Catatan: g.note || ''
          };
        });
        window.XLSX.utils.book_append_sheet(
          wb,
          window.XLSX.utils.json_to_sheet(gradeRows),
          'Nilai'
        );

        const slugBase = (state.gdrive?.databaseName || DEFAULT_EDUDRIVE_DB_NAME)
          .toLowerCase()
          .replace(/[^a-z0-9-_]+/g, '-')
          .replace(/^-+|-+$/g, '') || 'database-edunilai';
        const fileName = `${slugBase}-${new Date().toISOString().slice(0, 10)}.xlsx`;
        window.XLSX.writeFile(wb, fileName);
        showToast(`File database ${fileName} berhasil diekspor.`, 'success');
      } catch (err) {
        console.error('Gagal mengekspor database ke Excel:', err);
        showToast('Gagal mengekspor file database (.xlsx).', 'error');
      }
    }

    function exportFullBackupJson() {
      try {
        const payload = {
          ...buildDatabaseSnapshotPayload(),
          adminAccount: state.adminAccount
        };
        const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = `backup-edunilai-${new Date().toISOString().slice(0, 10)}.json`;
        a.click();
        URL.revokeObjectURL(url);
        showToast('Backup JSON berhasil diunduh.', 'success');
      } catch (err) {
        console.error('Gagal mengunduh backup JSON:', err);
        showToast('Gagal membuat file backup JSON.', 'error');
      }
    }

    async function confirmResetSampleData() {
      const ok = await openConfirmModal({
        title: 'Reset Data Contoh',
        message: 'Semua perubahan data lokal akan dikembalikan ke data awal contoh. Lanjutkan?',
        okLabel: 'Reset Sekarang'
      });
      if (!ok) return;

      const fresh = createDefaultState();
      fresh.gdrive = {
        ...fresh.gdrive,
        fileName: state.gdrive?.fileName || 'database-edudrive-sekolah.json'
      };
      state = fresh;
      saveState({ touchUpdatedAt: true, syncDrive: false });
      populateStudentSelect();
      populateGradeStudentSelect();
      populateTeacherFilters();
      renderActiveElementBar();
      updateTeacherStats();
      renderTeacherGradesTable();
      renderStudentReport();
      renderAdminSection();
      showToast('Data berhasil direset ke data contoh awal.', 'success');
    }

    function getFreeDriveStorageKey(roomCode) {
      const cleanCode = String(roomCode || state.gdrive?.syncRoomCode || 'edunilai-gratis')
        .trim()
        .toLowerCase()
        .replace(/[^a-z0-9-_]/g, '-');
      return `edunilai_free_drive_db_${cleanCode || 'edunilai-gratis'}`;
    }

    function saveFreeDriveDatabase(roomCode, snapshot) {
      const key = getFreeDriveStorageKey(roomCode);
      const record = {
        mode: 'free-drive',
        roomCode,
        fileName: state.gdrive?.fileName || 'database-edudrive-sekolah.json',
        updatedAt: new Date().toISOString(),
        snapshot
      };
      localStorage.setItem(key, JSON.stringify(record));
      return record;
    }

    function loadFreeDriveDatabase(roomCode) {
      const key = getFreeDriveStorageKey(roomCode);
      const raw = localStorage.getItem(key);
      if (!raw) return null;
      try {
        return JSON.parse(raw);
      } catch (err) {
        console.error('Gagal membaca database gratis:', err);
        return null;
      }
    }

    function createFreeGoogleDriveDatabase() {
      try {
        updateGoogleDriveConfigFromInputs();
        const dbName = (state.gdrive?.databaseName || DEFAULT_EDUDRIVE_DB_NAME).trim() || DEFAULT_EDUDRIVE_DB_NAME;
        const fileName = (state.gdrive?.fileName || 'database-edudrive-sekolah.json').trim() || 'database-edudrive-sekolah.json';
        const baseSlug = dbName.toLowerCase().replace(/[^a-z0-9-_]/g, '-') || 'edudrive-sekolah';
        const roomCode = (state.gdrive?.syncRoomCode || '').trim() || `${baseSlug}-${Math.random().toString(36).slice(2, 6)}`;
        const nowIso = new Date().toISOString();

        const snapshot = buildDatabaseSnapshotPayload();
        saveFreeDriveDatabase(roomCode, snapshot);

        state.gdrive = {
          ...state.gdrive,
          syncRoomCode: roomCode,
          databaseName: dbName,
          fileName,
          fileId: `free-${roomCode}`,
          lastDriveSyncAt: nowIso
        };
        saveState({ touchUpdatedAt: true, syncDrive: false });
        renderGoogleDrivePanel();
        updateAdminStats();
        showToast(
          `"${dbName}" (${fileName}) berhasil dibuat (Kode Ruang: ${roomCode}).`,
          'success'
        );
      } catch (err) {
        console.error('Gagal membuat database gratis:', err);
        showToast('Gagal membuat database gratis.', 'error');
      }
    }

    function applyCrossDeviceLinkFromUrl() {
      try {
        const params = new URLSearchParams(window.location.search || '');
        const roomParam = (params.get('room') || params.get('syncRoom') || '').trim();
        const scriptParam = (params.get('scriptUrl') || params.get('appsScriptUrl') || '').trim();
        const dbNameParam = (params.get('dbName') || '').trim();
        const autoPull = params.get('pull') === '1';

        let changed = false;
        if (roomParam) {
          state.gdrive.syncRoomCode = roomParam;
          if (!state.gdrive.fileId || String(state.gdrive.fileId).startsWith('free-')) {
            state.gdrive.fileId = `free-${roomParam}`;
          }
          changed = true;
        }
        if (scriptParam) {
          state.gdrive.appsScriptUrl = scriptParam;
          state.gdrive.deploymentId = extractDeploymentIdFromUrl(scriptParam);
          changed = true;
        }
        if (dbNameParam) {
          state.gdrive.databaseName = dbNameParam;
          changed = true;
        }

        if (changed) {
          saveState({ touchUpdatedAt: false, syncDrive: false });
          if (autoPull && (hasAppsScriptEndpoint() || roomParam)) {
            setTimeout(() => {
              syncDatabaseWithGoogleDrive();
            }, 350);
          }
        }
      } catch (err) {
        console.warn('Gagal membaca parameter tautan perangkat:', err);
      }
    }

    function buildDeviceInviteLink() {
      updateGoogleDriveConfigFromInputs();
      const baseUrl = `${window.location.origin}${window.location.pathname}`;
      const url = new URL(baseUrl);
      const roomCode = (state.gdrive?.syncRoomCode || 'edudrive-sekolah-utama').trim();
      if (roomCode) url.searchParams.set('room', roomCode);
      if (state.gdrive?.databaseName) url.searchParams.set('dbName', state.gdrive.databaseName);
      if (state.gdrive?.appsScriptUrl) url.searchParams.set('scriptUrl', state.gdrive.appsScriptUrl);
      url.searchParams.set('pull', '1');
      return url.toString();
    }

    function copyDeviceInviteLink() {
      try {
        const link = buildDeviceInviteLink();
        const tempInput = document.createElement('input');
        tempInput.value = link;
        document.body.appendChild(tempInput);
        tempInput.select();
        document.execCommand('copy');
        document.body.removeChild(tempInput);
        showToast('Tautan koneksi perangkat lain berhasil disalin ke clipboard.', 'success');
      } catch (err) {
        console.warn('Gagal menyalin tautan perangkat:', err);
        showToast('Gagal menyalin tautan perangkat.', 'warning');
      }
    }

    async function joinDeviceRoomAndSync() {
      try {
        updateGoogleDriveConfigFromInputs();
        const roomCode = (state.gdrive?.syncRoomCode || '').trim();
        if (!roomCode && !hasAppsScriptEndpoint()) {
          showToast('Isi Kode Ruang Sinkronisasi atau URL Google Apps Script terlebih dahulu.', 'warning');
          return;
        }
        if (roomCode && (!state.gdrive.fileId || String(state.gdrive.fileId).startsWith('free-'))) {
          state.gdrive.fileId = `free-${roomCode}`;
          saveState({ touchUpdatedAt: false, syncDrive: false });
        }
        await syncDatabaseWithGoogleDrive();
      } catch (err) {
        console.warn('Gagal menghubungkan perangkat lain:', err);
        showToast('Gagal menghubungkan perangkat lain.', 'warning');
      }
    }

    function renderGoogleDrivePanel() {
      const container = document.getElementById('googleDrivePanelContainer');
      if (!container) return;
      const gd = state.gdrive || createDefaultState().gdrive;
      const dbName = gd.databaseName || DEFAULT_EDUDRIVE_DB_NAME;
      const roomCode = gd.syncRoomCode || 'edudrive-sekolah-utama';

      container.innerHTML = `
        <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3">
          <div>
            <div class="flex items-center gap-2 flex-wrap">
              <h3 class="text-lg font-bold text-slate-900">Database Google Drive &amp; Koneksi Antar Perangkat</h3>
              <span class="px-2.5 py-0.5 rounded-full text-xs font-semibold bg-indigo-50 text-indigo-700 border border-indigo-200">
                ${escapeHtml(dbName)}
              </span>
              ${gd.appsScriptUrl ? '<span class="px-2.5 py-0.5 rounded-full text-xs font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200">Apps Script Aktif</span>' : ''}
            </div>
            <p class="text-xs text-slate-500 mt-0.5">
              Terhubung ke <strong>${escapeHtml(dbName)}</strong> di Google Drive via Google Apps Script atau Google Drive API serta sinkronisasi antar perangkat.
            </p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button
              type="button"
              onclick="testAppsScriptConnection()"
              class="px-3.5 py-2 rounded-xl border border-indigo-200 bg-indigo-50/70 hover:bg-indigo-100 text-xs font-semibold text-indigo-700 transition"
            >
              Tes Script
            </button>
            <button
              type="button"
              onclick="createFreeGoogleDriveDatabase()"
              class="px-3.5 py-2 rounded-xl border border-emerald-300 bg-emerald-50 hover:bg-emerald-100 text-xs font-semibold text-emerald-800 transition"
            >
              Buat Database Gratis
            </button>
            <button
              type="button"
              onclick="createNewGoogleDriveDatabase()"
              class="px-3.5 py-2 rounded-xl border border-slate-300 hover:bg-slate-50 text-xs font-semibold text-slate-700 transition"
            >
              Buat Baru di Drive
            </button>
            <button
              type="button"
              onclick="syncDatabaseWithGoogleDrive()"
              class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-xs font-semibold text-white transition"
            >
              Sinkronkan Database
            </button>
            <button
              type="button"
              onclick="joinDeviceRoomAndSync()"
              class="px-3.5 py-2 rounded-xl bg-sky-600 hover:bg-sky-700 text-xs font-semibold text-white transition"
            >
              Hubungkan Perangkat
            </button>
            <button
              type="button"
              onclick="copyDeviceInviteLink()"
              class="px-3.5 py-2 rounded-xl border border-sky-300 bg-sky-50 hover:bg-sky-100 text-xs font-semibold text-sky-800 transition"
            >
              Salin Tautan Perangkat
            </button>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-6 gap-3 pt-1">
          <div>
            <label for="gdriveSyncRoomCodeInput" class="block text-xs font-semibold text-sky-700 mb-1">Kode Ruang Antar Perangkat</label>
            <input
              id="gdriveSyncRoomCodeInput"
              type="text"
              value="${escapeHtml(roomCode)}"
              onchange="updateGoogleDriveConfigFromInputs()"
              placeholder="edudrive-sekolah-utama"
              class="w-full rounded-xl border border-sky-300 bg-sky-50/30 px-3 py-2 text-xs sm:text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-sky-500"
            />
          </div>
          <div>
            <label for="gdriveDeploymentIdInput" class="block text-xs font-semibold text-indigo-700 mb-1">Deployment ID (Apps Script)</label>
            <input
              id="gdriveDeploymentIdInput"
              type="text"
              value="${escapeHtml(gd.deploymentId || extractDeploymentIdFromUrl(gd.appsScriptUrl || ''))}"
              onchange="handleDeploymentIdInputChange()"
              onkeydown="if(event.key==='Enter'){event.preventDefault();handleDeploymentIdInputChange();}"
              placeholder="AKfycbx..."
              class="w-full rounded-xl border border-indigo-300 bg-indigo-50/30 px-3 py-2 text-xs sm:text-sm font-mono focus:outline-none focus:ring-2 focus:ring-indigo-500"
            />
          </div>
          <div class="lg:col-span-2">
            <label for="gdriveAppsScriptUrlInput" class="block text-xs font-semibold text-indigo-700 mb-1">URL Google Apps Script (Web App)</label>
            <div class="flex gap-2">
              <input
                id="gdriveAppsScriptUrlInput"
                type="url"
                value="${escapeHtml(gd.appsScriptUrl || '')}"
                onchange="handleAppsScriptUrlInputChange()"
                onkeydown="if(event.key==='Enter'){event.preventDefault();saveAppsScriptUrl();}"
                placeholder="https://script.google.com/macros/s/.../exec"
                class="flex-1 min-w-0 rounded-xl border border-indigo-300 bg-indigo-50/30 px-3 py-2 text-xs sm:text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
              />
              <button
                type="button"
                onclick="saveAppsScriptUrl()"
                class="px-3 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold transition shrink-0"
              >
                Simpan URL
              </button>
            </div>
          </div>
          <div>
            <label for="gdriveDatabaseNameInput" class="block text-xs font-semibold text-slate-600 mb-1">Nama Database Sekolah</label>
            <input
              id="gdriveDatabaseNameInput"
              type="text"
              value="${escapeHtml(dbName)}"
              onchange="updateGoogleDriveConfigFromInputs()"
              class="w-full rounded-xl border border-slate-300 px-3 py-2 text-xs sm:text-sm font-semibold text-slate-800 focus:outline-none focus:ring-2 focus:ring-indigo-500"
            />
          </div>
          <div>
            <label for="gdriveFileNameInput" class="block text-xs font-semibold text-slate-600 mb-1">Nama File di Google Drive</label>
            <input
              id="gdriveFileNameInput"
              type="text"
              value="${escapeHtml(gd.fileName || 'database-edudrive-sekolah.json')}"
              onchange="updateGoogleDriveConfigFromInputs()"
              class="w-full rounded-xl border border-slate-300 px-3 py-2 text-xs sm:text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
            />
          </div>
        </div>

        <div class="text-xs text-slate-500">
          Deployment ID: <span class="font-mono font-semibold text-indigo-700">${escapeHtml(gd.deploymentId || extractDeploymentIdFromUrl(gd.appsScriptUrl || '') || '-')}</span> &bull;
          Ruang Perangkat: <strong class="text-sky-700">${escapeHtml(roomCode)}</strong>
        </div>

        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 text-xs text-slate-500 pt-1">
          <label class="inline-flex items-center gap-2 cursor-pointer select-none">
            <input
              id="gdriveAutoSyncCheckbox"
              type="checkbox"
              ${gd.autoSync ? 'checked' : ''}
              onchange="updateGoogleDriveConfigFromInputs()"
              class="rounded border-slate-300 text-indigo-600 focus:ring-indigo-500"
            />
            <span>Sinkronisasi otomatis ke ${escapeHtml(dbName)} saat ada perubahan nilai, murid, atau guru</span>
          </label>
          <span>
            Database: <strong class="text-slate-700">${escapeHtml(dbName)}</strong> &bull;
            File ID: <span class="font-mono text-slate-700">${escapeHtml(gd.fileId || 'Belum dibuat')}</span> &bull;
            Sinkron terakhir: <span class="font-semibold text-slate-700">${formatDateTimeId(gd.lastDriveSyncAt)}</span>
          </span>
        </div>
      `;
    }

    function handleDeploymentIdInputChange() {
      const depEl = document.getElementById('gdriveDeploymentIdInput');
      const urlEl = document.getElementById('gdriveAppsScriptUrlInput');
      const depId = (depEl?.value || '').trim();
      if (depId && urlEl) {
        urlEl.value = buildAppsScriptUrlFromDeploymentId(depId);
      }
      updateGoogleDriveConfigFromInputs();
    }

    function handleAppsScriptUrlInputChange() {
      const depEl = document.getElementById('gdriveDeploymentIdInput');
      const urlEl = document.getElementById('gdriveAppsScriptUrlInput');
      const urlVal = (urlEl?.value || '').trim();
      const extracted = extractDeploymentIdFromUrl(urlVal);
      if (extracted && depEl) {
        depEl.value = extracted;
      }
      updateGoogleDriveConfigFromInputs();
    }

    function saveAppsScriptUrl() {
      const depEl = document.getElementById('gdriveDeploymentIdInput');
      const inputEl = document.getElementById('gdriveAppsScriptUrlInput');
      let urlVal = (inputEl?.value || '').trim();
      let depVal = (depEl?.value || '').trim();

      if (depVal && !urlVal) {
        urlVal = buildAppsScriptUrlFromDeploymentId(depVal);
        if (inputEl) inputEl.value = urlVal;
      } else if (urlVal && !depVal) {
        depVal = extractDeploymentIdFromUrl(urlVal);
        if (depEl) depEl.value = depVal;
      }

      state.gdrive = {
        ...state.gdrive,
        deploymentId: depVal,
        appsScriptUrl: urlVal
      };
      saveState({ touchUpdatedAt: false, syncDrive: false });
      renderGoogleDrivePanel();
      if (urlVal) {
        showToast('Deployment ID & URL Google Apps Script berhasil disimpan.', 'success');
      } else {
        showToast('URL Google Apps Script dikosongkan dan disimpan.', 'info');
      }
    }

    function updateGoogleDriveConfigFromInputs() {
      const roomEl = document.getElementById('gdriveSyncRoomCodeInput');
      const depEl = document.getElementById('gdriveDeploymentIdInput');
      const scriptUrlEl = document.getElementById('gdriveAppsScriptUrlInput');
      const dbNameEl = document.getElementById('gdriveDatabaseNameInput');
      const fileNameEl = document.getElementById('gdriveFileNameInput');

      let resolvedUrl = scriptUrlEl
        ? scriptUrlEl.value.trim()
        : (state.gdrive?.appsScriptUrl || '').trim();
      let resolvedDepId = depEl
        ? depEl.value.trim()
        : (state.gdrive?.deploymentId || '').trim();

      if (resolvedDepId && !resolvedUrl) {
        resolvedUrl = buildAppsScriptUrlFromDeploymentId(resolvedDepId);
        if (scriptUrlEl) scriptUrlEl.value = resolvedUrl;
      } else if (resolvedUrl && !resolvedDepId) {
        resolvedDepId = extractDeploymentIdFromUrl(resolvedUrl);
        if (depEl) depEl.value = resolvedDepId;
      }

      state.gdrive = {
        ...state.gdrive,
        syncRoomCode: roomEl
          ? (roomEl.value.trim() || 'edudrive-sekolah-utama')
          : (state.gdrive?.syncRoomCode || 'edudrive-sekolah-utama'),
        deploymentId: resolvedDepId,
        appsScriptUrl: resolvedUrl,
        databaseName: (dbNameEl ? dbNameEl.value : state.gdrive?.databaseName || DEFAULT_EDUDRIVE_DB_NAME).trim() || DEFAULT_EDUDRIVE_DB_NAME,
        fileName: (fileNameEl ? fileNameEl.value : state.gdrive?.fileName || 'database-edudrive-sekolah.json').trim() || 'database-edudrive-sekolah.json',
        autoSync: Boolean(document.getElementById('gdriveAutoSyncCheckbox')?.checked)
      };
      saveState({ touchUpdatedAt: false, syncDrive: false });
      updateSyncBadge();
    }

    function hasAppsScriptEndpoint() {
      const url = String(state.gdrive?.appsScriptUrl || '').trim();
      return /^https?:\/\/script\.google\.com\/macros\/s\/[^/]+\/exec/i.test(url) || /^https?:\/\//i.test(url);
    }

    async function callAppsScriptAction(action, extraPayload = {}) {
      updateGoogleDriveConfigFromInputs();
      const scriptUrl = String(state.gdrive?.appsScriptUrl || '').trim();
      if (!scriptUrl) {
        throw new Error('URL Google Apps Script belum diisi.');
      }

      const payload = {
        action,
        databaseName: state.gdrive?.databaseName || DEFAULT_EDUDRIVE_DB_NAME,
        fileName: state.gdrive?.fileName || 'database-edudrive-sekolah.json',
        fileId: state.gdrive?.fileId || '',
        ...extraPayload
      };

      const res = await fetch(scriptUrl, {
        method: 'POST',
        headers: {
          'Content-Type': 'text/plain;charset=utf-8'
        },
        body: JSON.stringify(payload)
      });

      if (!res.ok) {
        throw new Error(`Respons Google Apps Script gagal (HTTP ${res.status}).`);
      }

      const data = await res.json();
      if (data && data.ok === false) {
        throw new Error(data.message || 'Google Apps Script mengembalikan status gagal.');
      }
      return data;
    }

    async function testAppsScriptConnection() {
      try {
        if (!hasAppsScriptEndpoint()) {
          showToast('Masukkan URL Web App Google Apps Script terlebih dahulu.', 'warning');
          return;
        }
        const res = await callAppsScriptAction('ping');
        if (res?.fileId) {
          state.gdrive.fileId = String(res.fileId);
          saveState({ touchUpdatedAt: false, syncDrive: false });
          renderGoogleDrivePanel();
          updateAdminStats();
        }
        showToast(res?.message || 'Koneksi ke Google Apps Script berhasil.', 'success');
      } catch (err) {
        console.warn('Tes koneksi Google Apps Script gagal:', err?.message || err);
        showToast(err?.message || 'Gagal menghubungi Google Apps Script.', 'warning');
      }
    }

    function buildDatabaseSnapshotPayload() {
      return {
        app: 'EduNilai',
        databaseName: state.gdrive?.databaseName || DEFAULT_EDUDRIVE_DB_NAME,
        syncRoomCode: state.gdrive?.syncRoomCode || 'edudrive-sekolah-utama',
        version: 2,
        exportedAt: new Date().toISOString(),
        lastUpdatedAt: state.lastUpdatedAt || new Date().toISOString(),
        students: state.students,
        teachers: state.teachers,
        grades: state.grades,
        activeLearningElement: state.activeLearningElement
      };
    }

    async function ensureGoogleDriveAccessToken() {
      const clientId = (state.gdrive?.clientId || '').trim();
      if (!clientId) {
        throw new Error('Google OAuth Client ID tidak digunakan; gunakan URL Google Apps Script atau kode ruang.');
      }
      if (gdriveAccessToken) {
        return gdriveAccessToken;
      }

      if (window.gapi && !gapiInitialized) {
        await new Promise((resolve) => {
          window.gapi.load('client', async () => {
            await window.gapi.client.init({
              discoveryDocs: [GDRIVE_DISCOVERY_DOC]
            });
            gapiInitialized = true;
            resolve();
          });
        });
      }

      if (!window.google?.accounts?.oauth2) {
        throw new Error('Layanan Google Identity belum termuat.');
      }

      return new Promise((resolve, reject) => {
        tokenClient = window.google.accounts.oauth2.initTokenClient({
          client_id: clientId,
          scope: GDRIVE_SCOPE,
          callback: (tokenResponse) => {
            if (tokenResponse?.error) {
              reject(new Error(tokenResponse.error_description || tokenResponse.error));
              return;
            }
            gdriveAccessToken = tokenResponse.access_token || '';
            if (window.gapi?.client) {
              window.gapi.client.setToken({ access_token: gdriveAccessToken });
            }
            resolve(gdriveAccessToken);
          }
        });
        tokenClient.requestAccessToken({ prompt: '' });
      });
    }

    async function findOrCreateDriveFile(forceNew = false) {
      await ensureGoogleDriveAccessToken();
      const fileName = state.gdrive.fileName || 'database-edudrive-sekolah.json';
      const dbName = state.gdrive.databaseName || DEFAULT_EDUDRIVE_DB_NAME;

      if (!forceNew && state.gdrive.fileId) {
        return state.gdrive.fileId;
      }

      if (!forceNew) {
        const listRes = await window.gapi.client.drive.files.list({
          q: `name='${fileName.replace(/'/g, "\\'")}' and mimeType='application/json' and trashed=false`,
          fields: 'files(id, name, modifiedTime)',
          spaces: 'drive'
        });
        const files = listRes.result?.files || [];
        if (files.length > 0) {
          state.gdrive.fileId = files[0].id;
          saveState({ touchUpdatedAt: false, syncDrive: false });
          return state.gdrive.fileId;
        }
      }

      const createRes = await window.gapi.client.drive.files.create({
        resource: {
          name: fileName,
          mimeType: 'application/json',
          description: dbName
        },
        fields: 'id, name'
      });
      const newId = createRes.result?.id;
      if (!newId) {
        throw new Error(`Gagal membuat file "${dbName}" di Google Drive.`);
      }
      state.gdrive.fileId = newId;
      saveState({ touchUpdatedAt: false, syncDrive: false });
      return newId;
    }

    async function uploadSnapshotToDrive(fileId, snapshot) {
      const token = await ensureGoogleDriveAccessToken();
      const bodyContent = JSON.stringify(snapshot, null, 2);
      const res = await fetch(
        `https://www.googleapis.com/upload/drive/v3/files/${encodeURIComponent(fileId)}?uploadType=media`,
        {
          method: 'PATCH',
          headers: {
            Authorization: `Bearer ${token}`,
            'Content-Type': 'application/json'
          },
          body: bodyContent
        }
      );
      if (!res.ok) {
        throw new Error(`Gagal mengunggah database ke Drive (HTTP ${res.status}).`);
      }
      state.gdrive.lastDriveSyncAt = new Date().toISOString();
      saveState({ touchUpdatedAt: false, syncDrive: false });
      renderGoogleDrivePanel();
      updateAdminStats();
      return res.json();
    }

    async function fetchSnapshotFromDrive(fileId) {
      const token = await ensureGoogleDriveAccessToken();
      const res = await fetch(
        `https://www.googleapis.com/drive/v3/files/${encodeURIComponent(fileId)}?alt=media`,
        {
          headers: {
            Authorization: `Bearer ${token}`
          }
        }
      );
      if (!res.ok) {
        throw new Error(`Gagal memuat database dari Drive (HTTP ${res.status}).`);
      }
      return res.json();
    }

    function applyDriveSnapshot(snapshot) {
      if (!snapshot || typeof snapshot !== 'object') return;
      if (snapshot.databaseName) {
        state.gdrive.databaseName = String(snapshot.databaseName);
      }
      if (snapshot.syncRoomCode) {
        state.gdrive.syncRoomCode = String(snapshot.syncRoomCode);
      }
      if (Array.isArray(snapshot.students)) state.students = snapshot.students;
      if (Array.isArray(snapshot.teachers)) state.teachers = snapshot.teachers;
      if (Array.isArray(snapshot.grades)) state.grades = snapshot.grades;
      if (snapshot.activeLearningElement) {
        state.activeLearningElement = snapshot.activeLearningElement;
      }
      if (snapshot.lastUpdatedAt) {
        state.lastUpdatedAt = snapshot.lastUpdatedAt;
      }
      state.gdrive.lastDriveSyncAt = new Date().toISOString();
      saveState({ touchUpdatedAt: false, syncDrive: false });

      populateStudentSelect();
      populateGradeStudentSelect();
      populateTeacherFilters();
      renderActiveElementBar();
      updateTeacherStats();
      renderTeacherGradesTable();
      renderStudentReport();
      updateAdminStats();
      renderAdminStudentsTable();
      renderAdminTeachersTable();
      renderGoogleDrivePanel();
    }

    async function createNewGoogleDriveDatabase() {
      try {
        updateGoogleDriveConfigFromInputs();
        const dbName = state.gdrive?.databaseName || DEFAULT_EDUDRIVE_DB_NAME;
        const snapshot = buildDatabaseSnapshotPayload();

        if (hasAppsScriptEndpoint()) {
          const res = await callAppsScriptAction('createDatabase', { snapshot });
          if (res?.fileId) {
            state.gdrive.fileId = String(res.fileId);
          }
          state.gdrive.lastDriveSyncAt = new Date().toISOString();
          saveState({ touchUpdatedAt: false, syncDrive: false });
          renderGoogleDrivePanel();
          updateAdminStats();
          showToast(`"${dbName}" (${state.gdrive.fileName}) berhasil dibuat di Google Drive via Apps Script.`, 'success');
          return;
        }

        createFreeGoogleDriveDatabase();
      } catch (err) {
        console.warn('Pembuatan database Drive terkendala:', err?.message || err);
        showToast(err?.message || 'Gagal membuat database di Google Drive.', 'warning');
      }
    }

    async function syncDatabaseWithGoogleDrive() {
      try {
        updateGoogleDriveConfigFromInputs();
        const dbName = state.gdrive?.databaseName || DEFAULT_EDUDRIVE_DB_NAME;

        if (hasAppsScriptEndpoint()) {
          let remoteSnapshot = null;
          try {
            const loadRes = await callAppsScriptAction('loadDatabase');
            if (loadRes?.fileId) {
              state.gdrive.fileId = String(loadRes.fileId);
            }
            remoteSnapshot = loadRes?.snapshot || loadRes?.data || null;
          } catch (readErr) {
            remoteSnapshot = null;
          }

          const localTime = Date.parse(state.lastUpdatedAt || 0) || 0;
          const remoteTime = remoteSnapshot
            ? Date.parse(remoteSnapshot.lastUpdatedAt || remoteSnapshot.exportedAt || 0) || 0
            : 0;

          if (remoteSnapshot && remoteTime > localTime && (Array.isArray(remoteSnapshot.students) || Array.isArray(remoteSnapshot.grades))) {
            applyDriveSnapshot(remoteSnapshot);
            showToast(`Data terbaru dari "${dbName}" diselaraskan ke aplikasi via Apps Script.`, 'success');
          } else {
            const snapshot = buildDatabaseSnapshotPayload();
            const saveRes = await callAppsScriptAction('saveDatabase', { snapshot });
            if (saveRes?.fileId) {
              state.gdrive.fileId = String(saveRes.fileId);
            }
            state.gdrive.lastDriveSyncAt = new Date().toISOString();
            saveState({ touchUpdatedAt: false, syncDrive: false });
            renderGoogleDrivePanel();
            updateAdminStats();
            showToast(`Data aplikasi berhasil diselaraskan ke "${dbName}" via Apps Script.`, 'success');
          }
          return;
        }

        const roomCode = (state.gdrive?.syncRoomCode || '').trim()
          || ((state.gdrive?.fileId || '').startsWith('free-')
            ? state.gdrive.fileId.replace(/^free-/, '')
            : `${dbName.toLowerCase().replace(/[^a-z0-9-_]/g, '-') || 'edudrive-sekolah'}-gratis`);
        const freeRecord = loadFreeDriveDatabase(roomCode);
        const localTime = Date.parse(state.lastUpdatedAt || 0) || 0;
        const freeTime = freeRecord?.snapshot
          ? Date.parse(freeRecord.snapshot.lastUpdatedAt || freeRecord.snapshot.exportedAt || freeRecord.updatedAt || 0) || 0
          : 0;

        if (freeRecord?.snapshot && freeTime > localTime) {
          applyDriveSnapshot(freeRecord.snapshot);
          state.gdrive.syncRoomCode = roomCode;
          state.gdrive.fileId = `free-${roomCode}`;
          saveState({ touchUpdatedAt: false, syncDrive: false });
          renderGoogleDrivePanel();
          updateAdminStats();
          showToast(`Data terbaru pada ruang "${roomCode}" diselaraskan ke perangkat ini.`, 'success');
        } else {
          saveFreeDriveDatabase(roomCode, buildDatabaseSnapshotPayload());
          state.gdrive.syncRoomCode = roomCode;
          state.gdrive.fileId = `free-${roomCode}`;
          state.gdrive.lastDriveSyncAt = new Date().toISOString();
          saveState({ touchUpdatedAt: false, syncDrive: false });
          renderGoogleDrivePanel();
          updateAdminStats();
          showToast(`Data diselaraskan ke ruang "${roomCode}" (${dbName}).`, 'success');
        }
      } catch (err) {
        console.warn('Penyelarasan database Drive tertunda:', err?.message || err);
        showToast(err?.message || 'Gagal menyelaraskan database dengan Google Drive.', 'warning');
      }
    }

    function scheduleGoogleDriveAutoSync() {
      if (!state.gdrive?.autoSync) return;
      if (!hasAppsScriptEndpoint()) return;
      if (gdriveAutoSyncTimer) {
        clearTimeout(gdriveAutoSyncTimer);
      }
      gdriveAutoSyncTimer = setTimeout(async () => {
        try {
          const res = await callAppsScriptAction('saveDatabase', {
            snapshot: buildDatabaseSnapshotPayload()
          });
          if (res?.fileId) {
            state.gdrive.fileId = String(res.fileId);
          }
          state.gdrive.lastDriveSyncAt = new Date().toISOString();
          saveState({ touchUpdatedAt: false, syncDrive: false });
        } catch (err) {
          console.warn('Auto-sync Drive tertunda:', err.message);
        }
      }, 1500);
    }

    // ---------------- Inisialisasi Aplikasi ----------------
    function initApp() {
      try {
        loadStateFromStorage();
        applyCrossDeviceLinkFromUrl();
        updateSyncBadge();
        switchView(state.currentView || 'student');
      } catch (err) {
        console.error('Gagal menginisialisasi aplikasi:', err);
        state = createDefaultState();
        switchView('student');
      }
    }

    window.addEventListener('DOMContentLoaded', initApp);
  </script>
</body>
</html>
