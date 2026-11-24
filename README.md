<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>LaporWarga — Portal Aspirasi & Pengaduan Lingkungan RT/RW</title>
  <!-- Menggunakan Tailwind CSS CDN untuk tata letak responsif dan estetika modern -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Menggunakan Font Inter dari Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
          },
        }
      }
    }
  </script>
  <style>
    /* Gaya tambahan minimal untuk animasi halus dan scrollbar bersih */
    body {
      font-family: 'Inter', system-ui, sans-serif;
      background-color: #f8fafc;
      color: #0f172a;
      -webkit-tap-highlight-color: transparent;
    }
    .fade-in {
      animation: fadeIn 0.25s ease-out forwards;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
    /* Custom scrollbar untuk tabel di layar kecil */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #f1f5f9;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-slate-50 text-slate-900">

  <!-- Toast / Notifikasi Pengganti alert() -->
  <div id="toastContainer" class="fixed bottom-4 right-4 left-4 sm:left-auto z-50 flex flex-col gap-2 pointer-events-none"></div>

  <!-- Modal Konfirmasi Custom (Pengganti confirm()) -->
  <div id="confirmModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/50 backdrop-blur-xs p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl border border-slate-200 fade-in">
      <div class="flex items-center gap-3 mb-3">
        <div id="modalIconWrap" class="w-10 h-10 rounded-xl bg-rose-100 text-rose-600 flex items-center justify-center shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v3.75m-9.303 3.376c-.866 1.5.217 3.374 1.948 3.374h14.71c1.73 0 2.813-1.874 1.948-3.374L13.949 3.378c-.866-1.5-3.032-1.5-3.898 0L2.697 16.126zM12 15.75h.007v.008H12v-.008z"/>
          </svg>
        </div>
        <div>
          <h3 id="modalTitle" class="text-base font-bold text-slate-900">Konfirmasi Tindakan</h3>
          <p id="modalSubtitle" class="text-xs text-slate-500">Pastikan keputusan Anda sudah tepat</p>
        </div>
      </div>
      <p id="modalMessage" class="text-sm text-slate-600 mb-6 leading-relaxed">
        Apakah Anda yakin ingin melanjutkan tindakan ini?
      </p>
      <div class="flex items-center justify-end gap-2.5">
        <button id="modalCancelBtn" type="button" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-slate-600 bg-slate-100 hover:bg-slate-200 transition">
          Batal
        </button>
        <button id="modalConfirmBtn" type="button" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-white bg-rose-600 hover:bg-rose-700 transition shadow-sm">
          Ya, Lanjutkan
        </button>
      </div>
    </div>
  </div>

  <!-- Header & Role Switcher (RBAC Simulator) -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-xs">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 py-3.5 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
      <!-- Identitas Aplikasi -->
      <div class="flex items-center justify-between">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-emerald-600 to-teal-700 text-white flex items-center justify-center shadow-sm shrink-0">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M8.25 21v-4.875c0-.621.504-1.125 1.125-1.125h2.25c.621 0 1.125.504 1.125 1.125V21m0 0h4.5V3.545M12.75 21h7.5V10.75M2.25 21h1.5m18 0h-18M2.25 9l4.5-1.636M18.75 3l-1.5.545m0 6.205l3 1m1.5.5l-1.5-.5M6.75 7.364V3h-3v18m3-13.636l10.5-3.819"/>
            </svg>
          </div>
          <div>
            <div class="flex items-center gap-2">
              <h1 class="text-lg font-extrabold tracking-tight text-slate-900">LaporWarga</h1>
              <span class="text-[11px] font-semibold px-2 py-0.5 rounded-full bg-emerald-50 text-emerald-700 border border-emerald-200">
                RW 05 Mekarsari
              </span>
            </div>
            <p class="text-xs text-slate-500">Portal Aspirasi & Pengaduan Lingkungan</p>
          </div>
        </div>
      </div>

      <!-- Kontrol Switcher Peran & Reset Demo -->
      <div class="flex items-center justify-between sm:justify-end gap-2.5 flex-wrap">
        <!-- Segmented Control Role Switcher -->
        <div class="inline-flex p-1 rounded-xl bg-slate-100 border border-slate-200 w-full sm:w-auto" role="tablist" aria-label="Pilih Peran Pengguna">
          <button
            id="btnRoleWarga"
            type="button"
            onclick="switchRole('warga')"
            class="flex-1 sm:flex-initial flex items-center justify-center gap-1.5 px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold transition-all bg-white text-emerald-700 shadow-xs"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15.75 6a3.75 3.75 0 11-7.5 0 3.75 3.75 0 017.5 0zM4.501 20.118a7.5 7.5 0 0114.998 0A17.933 17.933 0 0112 21.75c-2.676 0-5.216-.584-7.499-1.632z"/>
            </svg>
            Mode Warga
          </button>
          <button
            id="btnRolePengurus"
            type="button"
            onclick="switchRole('pengurus')"
            class="flex-1 sm:flex-initial flex items-center justify-center gap-1.5 px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold transition-all text-slate-600 hover:text-slate-900"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75L11.25 15 15 9.75m-3-7.036A11.959 11.959 0 013.598 6 11.99 11.99 0 003 9.749c0 5.592 3.824 10.29 9 11.623 5.176-1.332 9-6.03 9-11.622 0-1.31-.21-2.571-.598-3.751h-.152c-3.196 0-6.1-1.248-8.25-3.285z"/>
            </svg>
            Mode Pengurus RT
          </button>
        </div>

        <!-- Tombol Reset Data Demo -->
        <button
          type="button"
          onclick="confirmResetDemo()"
          title="Kembalikan data contoh awal"
          class="w-full sm:w-auto inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded-xl text-xs font-semibold text-slate-600 bg-white border border-slate-200 hover:bg-slate-100 hover:text-slate-900 transition"
        >
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M16.023 9.348h4.992v-.001M2.985 19.644v-4.992m0 0h4.992m-4.993 0l3.181 3.183a8.25 8.25 0 0013.803-3.7M4.031 9.865a8.25 8.25 0 0113.803-3.7l3.181 3.182m0-4.991v4.99"/>
          </svg>
          Reset Demo
        </button>
      </div>
    </div>
  </header>

  <!-- Banner Info Konteks Peran (RBAC Indicator) -->
  <div id="roleContextBanner" class="bg-emerald-50/80 border-b border-emerald-100">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 py-2.5 flex flex-col sm:flex-row sm:items-center justify-between gap-1 text-xs">
      <div class="flex items-center gap-2 text-emerald-900">
        <span class="inline-block w-2 h-2 rounded-full bg-emerald-500"></span>
        <span id="roleBannerText" class="font-medium">
          Anda masuk sebagai <strong>Warga (Budi Santoso - RT 02)</strong>. Anda dapat membuat laporan baru dan memantau progres tindak lanjut pengurus.
        </span>
      </div>
      <span class="text-emerald-700 font-semibold">Simulasi RBAC Sistem Informasi</span>
    </div>
  </div>

  <!-- Konten Utama -->
  <main class="flex-1 max-w-6xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-8">

    <!-- ========================================================= -->
    <!-- TAMPILAN 1: MODE WARGA                                    -->
    <!-- ========================================================= -->
    <section id="viewWarga" class="space-y-6 fade-in">
      <!-- Ringkasan Statistik Cepat untuk Warga -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4" id="wargaStatsContainer">
        <!-- Diisi otomatis via JS -->
      </div>

      <!-- Layout 2 Kolom: Form Pengaduan (Kiri) & Daftar Tiket Warga (Kanan) -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        
        <!-- Formulir Pengaduan Baru -->
        <div class="lg:col-span-5 bg-white rounded-2xl border border-slate-200 shadow-xs p-5 sm:p-6">
          <div class="flex items-center gap-2.5 mb-1">
            <div class="w-8 h-8 rounded-lg bg-emerald-100 text-emerald-700 flex items-center justify-center font-bold">
              +
            </div>
            <h2 class="text-base sm:text-lg font-bold text-slate-900">Buat Pengaduan Baru</h2>
          </div>
          <p class="text-xs text-slate-500 mb-5">
            Sampaikan keluhan atau aspirasi lingkungan Anda agar segera ditindaklanjuti pengurus RT/RW.
          </p>

          <form id="formPengaduan" class="space-y-4">
            <!-- Nama Pelapor -->
            <div>
              <label for="inputPelapor" class="block text-xs font-semibold text-slate-700 mb-1.5">
                Nama Pelapor <span class="text-rose-500">*</span>
              </label>
              <input
                type="text"
                id="inputPelapor"
                value="Budi Santoso"
                required
                placeholder="Contoh: Siti Aminah"
                class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500/30 focus:border-emerald-600 transition"
              />
            </div>

            <!-- Judul Laporan -->
            <div>
              <label for="inputJudul" class="block text-xs font-semibold text-slate-700 mb-1.5">
                Judul Laporan <span class="text-rose-500">*</span>
              </label>
              <input
                type="text"
                id="inputJudul"
                required
                placeholder="Contoh: Lampu PJU mati di pertigaan Blok C"
                class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500/30 focus:border-emerald-600 transition"
              />
            </div>

            <!-- Kategori & Lokasi RT -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label for="inputKategori" class="block text-xs font-semibold text-slate-700 mb-1.5">
                  Kategori Masalah <span class="text-rose-500">*</span>
                </label>
                <select
                  id="inputKategori"
                  required
                  class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-emerald-500/30 focus:border-emerald-600 transition"
                >
                  <option value="Infrastruktur">🏗️ Infrastruktur</option>
                  <option value="Kebersihan">♻️ Kebersihan</option>
                  <option value="Keamanan">🛡️ Keamanan</option>
                  <option value="Lampu Jalan">💡 Lampu Jalan</option>
                </select>
              </div>

              <div>
                <label for="inputLokasi" class="block text-xs font-semibold text-slate-700 mb-1.5">
                  Lokasi / Wilayah RT <span class="text-rose-500">*</span>
                </label>
                <input
                  type="text"
                  id="inputLokasi"
                  required
                  placeholder="Contoh: RT 02 / Jl. Melati No. 14"
                  class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500/30 focus:border-emerald-600 transition"
                />
              </div>
            </div>

            <!-- Deskripsi Detail -->
            <div>
              <label for="inputDeskripsi" class="block text-xs font-semibold text-slate-700 mb-1.5">
                Deskripsi Kejadian <span class="text-rose-500">*</span>
              </label>
              <textarea
                id="inputDeskripsi"
                rows="3"
                required
                placeholder="Jelaskan kondisi lapangan, sejak kapan terjadi, dan dampaknya bagi warga..."
                class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500/30 focus:border-emerald-600 transition resize-none"
              ></textarea>
            </div>

            <!-- Simulasi Pemilihan Foto / Bukti Visual -->
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1.5">
                Lampiran Bukti Foto (Simulasi Visual)
              </label>
              <div id="photoPickerGrid" class="grid grid-cols-2 sm:grid-cols-4 gap-2">
                <!-- Pilihan preset visual bukti foto di-render oleh JS -->
              </div>
              <input type="hidden" id="inputBukti" value="pju" />
            </div>

            <!-- Tombol Kirim -->
            <button
              type="submit"
              class="w-full py-3 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-700 active:scale-[0.99] text-white font-semibold text-sm shadow-sm transition flex items-center justify-center gap-2"
            >
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M6 12L3.269 3.126A59.768 59.768 0 0121.485 12 59.77 59.77 0 013.27 20.876L5.999 12zm0 0h7.5"/>
              </svg>
              Kirim Laporan Warga
            </button>
          </form>
        </div>

        <!-- Daftar Tiket Pengaduan & Filter (Sisi Warga) -->
        <div class="lg:col-span-7 space-y-4">
          <div class="bg-white rounded-2xl border border-slate-200 shadow-xs p-4 sm:p-5">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
              <div>
                <h2 class="text-base sm:text-lg font-bold text-slate-900">Daftar Aspirasi & Tiket Warga</h2>
                <p class="text-xs text-slate-500">Pantau transparansi penanganan laporan di lingkungan RW 05</p>
              </div>
              <span id="wargaTicketCount" class="self-start sm:self-center text-xs font-semibold px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700">
                0 Laporan
              </span>
            </div>

            <!-- Filter Bar -->
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
              <input
                type="text"
                id="wargaSearchInput"
                oninput="renderWargaTickets()"
                placeholder="Cari judul atau lokasi..."
                class="px-3 py-2 rounded-xl border border-slate-200 text-xs sm:text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500/30 focus:border-emerald-600"
              />
              <select
                id="wargaFilterStatus"
                onchange="renderWargaTickets()"
                class="px-3 py-2 rounded-xl border border-slate-200 text-xs sm:text-sm bg-white focus:outline-none focus:ring-2 focus:ring-emerald-500/30 focus:border-emerald-600"
              >
                <option value="Semua">Semua Status</option>
                <option value="Menunggu">Menunggu</option>
                <option value="Diproses">Diproses</option>
                <option value="Selesai">Selesai</option>
              </select>
              <select
                id="wargaFilterKategori"
                onchange="renderWargaTickets()"
                class="px-3 py-2 rounded-xl border border-slate-200 text-xs sm:text-sm bg-white focus:outline-none focus:ring-2 focus:ring-emerald-500/30 focus:border-emerald-600"
              >
                <option value="Semua">Semua Kategori</option>
                <option value="Infrastruktur">Infrastruktur</option>
                <option value="Kebersihan">Kebersihan</option>
                <option value="Keamanan">Keamanan</option>
                <option value="Lampu Jalan">Lampu Jalan</option>
              </select>
            </div>
          </div>

          <!-- Container Kartu Tiket Warga -->
          <div id="wargaTicketsList" class="space-y-3.5">
            <!-- Diisi otomatis via JS -->
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- TAMPILAN 2: MODE PENGURUS RT                              -->
    <!-- ========================================================= -->
    <section id="viewPengurus" class="hidden space-y-6 fade-in">
      <!-- Dashboard KPI Pengurus RT -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4" id="pengurusKpiContainer">
        <!-- Diisi otomatis via JS -->
      </div>

      <!-- Kontrol Filter & Pencarian Admin -->
      <div class="bg-white rounded-2xl border border-slate-200 shadow-xs p-4 sm:p-5">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-3 mb-4">
          <div>
            <h2 class="text-base sm:text-lg font-bold text-slate-900">Panel Manajemen Tindak Lanjut Pengurus RT</h2>
            <p class="text-xs text-slate-500">Verifikasi laporan masuk, perbarui status pengerjaan, dan berikan catatan resmi untuk warga.</p>
          </div>
          <div class="flex items-center gap-2">
            <span id="pengurusTicketCount" class="text-xs font-semibold px-3 py-1.5 rounded-xl bg-indigo-50 text-indigo-700 border border-indigo-100">
              0 Tiket Aktif
            </span>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
          <input
            type="text"
            id="pengurusSearchInput"
            oninput="renderPengurusTickets()"
            placeholder="Cari kode tiket, pelapor, lokasi..."
            class="px-3.5 py-2.5 rounded-xl border border-slate-200 text-xs sm:text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/30 focus:border-indigo-600"
          />
          <select
            id="pengurusFilterStatus"
            onchange="renderPengurusTickets()"
            class="px-3.5 py-2.5 rounded-xl border border-slate-200 text-xs sm:text-sm bg-white focus:outline-none focus:ring-2 focus:ring-indigo-500/30 focus:border-indigo-600"
          >
            <option value="Semua">Filter Status: Semua</option>
            <option value="Menunggu">Menunggu Verifikasi</option>
            <option value="Diproses">Sedang Diproses</option>
            <option value="Selesai">Selesai Ditangani</option>
          </select>
          <select
            id="pengurusFilterKategori"
            onchange="renderPengurusTickets()"
            class="px-3.5 py-2.5 rounded-xl border border-slate-200 text-xs sm:text-sm bg-white focus:outline-none focus:ring-2 focus:ring-indigo-500/30 focus:border-indigo-600"
          >
            <option value="Semua">Filter Kategori: Semua</option>
            <option value="Infrastruktur">Infrastruktur</option>
            <option value="Kebersihan">Kebersihan</option>
            <option value="Keamanan">Keamanan</option>
            <option value="Lampu Jalan">Lampu Jalan</option>
          </select>
        </div>
      </div>

      <!-- Daftar Manajemen Tiket Pengurus RT (Responsif: Kartu terstruktur rapi di semua ukuran layar) -->
      <div id="pengurusTicketsList" class="space-y-4">
        <!-- Diisi otomatis via JS -->
      </div>
    </section>

  </main>

  <!-- Footer -->
  <footer class="bg-white border-t border-slate-200 mt-12">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 py-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-500">
      <p><strong>LaporWarga</strong> — Prototipe Sistem Informasi Pelayanan Lingkungan RT/RW</p>
      <p>Penyimpanan Lokal Aktif (<code class="text-slate-700 bg-slate-100 px-1.5 py-0.5 rounded">localStorage</code>)</p>
    </div>
  </footer>

  <!-- ========================================================= -->
  <!-- LOGIKA JAVASCRIPT APLIKASI                                -->
  <!-- ========================================================= -->
  <script>
    // Kunci penyimpanan localStorage
    const STORAGE_KEY = 'laporwarga_tickets_v1';

    // Preset simulasi bukti visual agar tanpa file eksternal tetap informatif & menarik
    const PHOTO_PRESETS = [
      {
        id: 'pju',
        label: 'Tiang PJU',
        emoji: '💡',
        bg: 'from-amber-100 to-yellow-50',
        border: 'border-amber-200',
        caption: 'Foto Lampu Jalan / Kelistrikan'
      },
      {
        id: 'jalan',
        label: 'Jalan / Got',
        emoji: '🚧',
        bg: 'from-orange-100 to-stone-100',
        border: 'border-orange-200',
        caption: 'Foto Infrastruktur / Saluran Air'
      },
      {
        id: 'sampah',
        label: 'Sampah',
        emoji: '🗑️',
        bg: 'from-emerald-100 to-teal-50',
        border: 'border-emerald-200',
        caption: 'Foto Titik Tumpukan Sampah'
      },
      {
        id: 'keamanan',
        label: 'Pos / Pagar',
        emoji: '🚨',
        bg: 'from-sky-100 to-indigo-50',
        border: 'border-sky-200',
        caption: 'Foto Area Keamanan / Portal'
      }
    ];

    // Data contoh awal yang realistis untuk langsung mendemonstrasikan alur sistem
    const DEFAULT_TICKETS = [
      {
        id: 'TKT-2026-001',
        judul: 'Lampu PJU mati total di pertigaan Gang Melati',
        kategori: 'Lampu Jalan',
        lokasi: 'RT 02 / Pertigaan Gang Melati',
        deskripsi: 'Sudah 3 malam lampu penerangan jalan utama mati total sehingga kondisi sangat gelap saat warga pulang kerja malam hari.',
        pelapor: 'Budi Santoso',
        buktiId: 'pju',
        status: 'Diproses',
        tanggal: '22 Nov 2026, 19:45',
        catatanPengurus: 'Sudah dicek oleh seksi perlengkapan RT 02. Komponen photocell dan lampu LED pengganti sudah dibeli, dijadwalkan pemasangan besok sore.'
      },
      {
        id: 'TKT-2026-002',
        judul: 'Saluran drainase tersumbat sampah plastik & lumpur',
        kategori: 'Kebersihan',
        lokasi: 'RT 04 / Depan Warung Bu Tini',
        deskripsi: 'Setiap hujan deras air meluap ke badan jalan karena mulut selokan tertutup endapan lumpur dan sampah rumah tangga.',
        pelapor: 'Rina Marlina',
        buktiId: 'sampah',
        status: 'Menunggu',
        tanggal: '24 Nov 2026, 08:15',
        catatanPengurus: ''
      },
      {
        id: 'TKT-2026-003',
        judul: 'Paving block amblas di akses masuk Blok B',
        kategori: 'Infrastruktur',
        lokasi: 'RT 01 / Gerbang Blok B',
        deskripsi: 'Permukaan paving turun sekitar 10 cm akibat dilalui truk material minggu lalu, rawan membuat pengendara motor tergelincir.',
        pelapor: 'Hendra Wijaya',
        buktiId: 'jalan',
        status: 'Selesai',
        tanggal: '18 Nov 2026, 14:20',
        catatanPengurus: 'Perbaikan dan pemadatan pasir ulang telah selesai dikerjakan bersama tukang dan kerja bakti warga pada hari Minggu.'
      },
      {
        id: 'TKT-2026-004',
        judul: 'Gembok portal gang timur rusak dan tidak bisa dikunci',
        kategori: 'Keamanan',
        lokasi: 'RT 03 / Portal Gang Timur',
        deskripsi: 'Saat jadwal ronda malam pukul 23.00 WIB, rumah gembok portal bengkok sehingga portal tidak dapat ditutup penuh.',
        pelapor: 'Agus Setiawan',
        buktiId: 'keamanan',
        status: 'Diproses',
        tanggal: '23 Nov 2026, 23:10',
        catatanPengurus: 'Koordinator keamanan sedang berkoordinasi dengan bengkel las terdekat untuk pengelasan ulang dudukan gembok hari ini.'
      }
    ];

    // State aplikasi
    let tickets = [];
    let currentRole = 'warga'; // 'warga' atau 'pengurus'
    let pendingModalAction = null;

    // =========================================================
    // INISIALISASI & PENYIMPANAN LOCALSTORAGE
    // =========================================================
    function loadTickets() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) {
          tickets = JSON.parse(JSON.stringify(DEFAULT_TICKETS));
          saveTickets();
        } else {
          const parsed = JSON.parse(raw);
          tickets = Array.isArray(parsed) ? parsed : JSON.parse(JSON.stringify(DEFAULT_TICKETS));
        }
      } catch (err) {
        console.error('Gagal membaca localStorage:', err);
        tickets = JSON.parse(JSON.stringify(DEFAULT_TICKETS));
      }
    }

    function saveTickets() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(tickets));
      } catch (err) {
        console.error('Gagal menyimpan ke localStorage:', err);
        showToast('Gagal menyimpan data ke penyimpanan browser.', 'error');
      }
    }

    // =========================================================
    // UTILITAS UI (TOAST, MODAL KONFIRMASI, BADGE STATUS)
    // =========================================================
    function showToast(message, type = 'success') {
      const container = document.getElementById('toastContainer');
      const toast = document.createElement('div');

      const styles = {
        success: 'bg-slate-900 text-white border-slate-700',
        info: 'bg-indigo-900 text-white border-indigo-700',
        warning: 'bg-amber-600 text-white border-amber-500',
        error: 'bg-rose-600 text-white border-rose-500'
      };

      const icons = {
        success: '✅',
        info: 'ℹ️',
        warning: '⚠️',
        error: '❌'
      };

      toast.className = `pointer-events-auto flex items-center gap-2.5 px-4 py-3 rounded-xl border shadow-lg text-xs sm:text-sm font-medium fade-in ${styles[type] || styles.success}`;
      toast.innerHTML = `<span>${icons[type] || '✅'}</span><span>${escapeHTML(message)}</span>`;

      container.appendChild(toast);

      setTimeout(() => {
        toast.style.opacity = '0';
        toast.style.transform = 'translateY(6px)';
        toast.style.transition = 'all 0.2s ease';
        setTimeout(() => toast.remove(), 220);
      }, 3000);
    }

    function openConfirmModal({ title, subtitle, message, confirmText, confirmColor = 'rose', onConfirm }) {
      const modal = document.getElementById('confirmModal');
      const titleEl = document.getElementById('modalTitle');
      const subtitleEl = document.getElementById('modalSubtitle');
      const msgEl = document.getElementById('modalMessage');
      const confirmBtn = document.getElementById('modalConfirmBtn');
      const iconWrap = document.getElementById('modalIconWrap');

      titleEl.textContent = title;
      subtitleEl.textContent = subtitle || 'Konfirmasi sistem';
      msgEl.textContent = message;
      confirmBtn.textContent = confirmText || 'Ya, Lanjutkan';

      if (confirmColor === 'emerald') {
        confirmBtn.className = 'px-4 py-2.5 rounded-xl text-sm font-semibold text-white bg-emerald-600 hover:bg-emerald-700 transition shadow-sm';
        iconWrap.className = 'w-10 h-10 rounded-xl bg-emerald-100 text-emerald-600 flex items-center justify-center shrink-0';
      } else {
        confirmBtn.className = 'px-4 py-2.5 rounded-xl text-sm font-semibold text-white bg-rose-600 hover:bg-rose-700 transition shadow-sm';
        iconWrap.className = 'w-10 h-10 rounded-xl bg-rose-100 text-rose-600 flex items-center justify-center shrink-0';
      }

      pendingModalAction = onConfirm;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeConfirmModal() {
      const modal = document.getElementById('confirmModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      pendingModalAction = null;
    }

    document.getElementById('modalCancelBtn').addEventListener('click', closeConfirmModal);
    document.getElementById('modalConfirmBtn').addEventListener('click', () => {
      if (typeof pendingModalAction === 'function') {
        pendingModalAction();
      }
      closeConfirmModal();
    });

    function confirmResetDemo() {
      openConfirmModal({
        title: 'Reset Data Demo Awal?',
        subtitle: 'Semua perubahan lokal akan dikembalikan',
        message: 'Laporan baru yang Anda buat dan perubahan status oleh Pengurus RT akan dihapus dan diganti kembali dengan 4 data contoh awal.',
        confirmText: 'Reset Data',
        confirmColor: 'rose',
        onConfirm: () => {
          tickets = JSON.parse(JSON.stringify(DEFAULT_TICKETS));
          saveTickets();
          renderAll();
          showToast('Data demo berhasil dikembalikan ke kondisi awal.', 'info');
        }
      });
    }

    function escapeHTML(str) {
      if (!str) return '';
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#039;');
    }

    function getStatusBadge(status) {
      switch (status) {
        case 'Menunggu':
          return `<span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-semibold bg-amber-50 text-amber-800 border border-amber-200">
            <span class="w-1.5 h-1.5 rounded-full bg-amber-500"></span>Menunggu
          </span>`;
        case 'Diproses':
          return `<span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-semibold bg-sky-50 text-sky-800 border border-sky-200">
            <span class="w-1.5 h-1.5 rounded-full bg-sky-500 animate-pulse"></span>Diproses
          </span>`;
        case 'Selesai':
          return `<span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-semibold bg-emerald-50 text-emerald-800 border border-emerald-200">
            <span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>Selesai
          </span>`;
        default:
          return `<span class="px-2.5 py-1 rounded-full text-xs font-semibold bg-slate-100 text-slate-700">${escapeHTML(status)}</span>`;
      }
    }

    function getCategoryBadge(kategori) {
      const map = {
        'Infrastruktur': { icon: '🏗️', cls: 'bg-orange-50 text-orange-700 border-orange-200' },
        'Kebersihan': { icon: '♻️', cls: 'bg-teal-50 text-teal-700 border-teal-200' },
        'Keamanan': { icon: '🛡️', cls: 'bg-indigo-50 text-indigo-700 border-indigo-200' },
        'Lampu Jalan': { icon: '💡', cls: 'bg-yellow-50 text-yellow-800 border-yellow-200' }
      };
      const item = map[kategori] || { icon: '📌', cls: 'bg-slate-100 text-slate-700 border-slate-200' };
      return `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-lg text-[11px] font-semibold border ${item.cls}">
        <span>${item.icon}</span><span>${escapeHTML(kategori)}</span>
      </span>`;
    }

    function getPhotoPreset(id) {
      return PHOTO_PRESETS.find(p => p.id === id) || PHOTO_PRESETS[0];
    }

    function formatTanggalSekarang() {
      const now = new Date();
      const bulan = ['Jan', 'Feb', 'Mar', 'Apr', 'Mei', 'Jun', 'Jul', 'Agu', 'Sep', 'Okt', 'Nov', 'Des'];
      const tgl = String(now.getDate()).padStart(2, '0');
      const bln = bulan[now.getMonth()];
      const thn = now.getFullYear();
      const jam = String(now.getHours()).padStart(2, '0');
      const mnt = String(now.getMinutes()).padStart(2, '0');
      return `${tgl} ${bln} ${thn}, ${jam}:${mnt}`;
    }

    // =========================================================
    // SWITCHER PERAN (ROLE-BASED ACCESS CONTROL SIMULATOR)
    // =========================================================
    function switchRole(role) {
      currentRole = role;

      const btnWarga = document.getElementById('btnRoleWarga');
      const btnPengurus = document.getElementById('btnRolePengurus');
      const viewWarga = document.getElementById('viewWarga');
      const viewPengurus = document.getElementById('viewPengurus');
      const banner = document.getElementById('roleContextBanner');
      const bannerText = document.getElementById('roleBannerText');

      if (role === 'warga') {
        btnWarga.className = 'flex-1 sm:flex-initial flex items-center justify-center gap-1.5 px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold transition-all bg-white text-emerald-700 shadow-xs';
        btnPengurus.className = 'flex-1 sm:flex-initial flex items-center justify-center gap-1.5 px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold transition-all text-slate-600 hover:text-slate-900';

        viewWarga.classList.remove('hidden');
        viewPengurus.classList.add('hidden');

        banner.className = 'bg-emerald-50/90 border-b border-emerald-100 transition-colors';
        bannerText.innerHTML = 'Anda masuk sebagai <strong>Warga (Budi Santoso - RT 02)</strong>. Anda dapat mengajukan pengaduan baru dan memantau transparansi progres tindak lanjut.';
      } else {
        btnPengurus.className = 'flex-1 sm:flex-initial flex items-center justify-center gap-1.5 px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold transition-all bg-indigo-600 text-white shadow-xs';
        btnWarga.className = 'flex-1 sm:flex-initial flex items-center justify-center gap-1.5 px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold transition-all text-slate-600 hover:text-slate-900';

        viewPengurus.classList.remove('hidden');
        viewWarga.classList.add('hidden');

        banner.className = 'bg-indigo-50/90 border-b border-indigo-100 transition-colors';
        bannerText.innerHTML = 'Anda masuk sebagai <strong>Pengurus RT/RW (Admin Lingkungan)</strong>. Anda memiliki hak akses mengubah status tiket, mengisi catatan tindak lanjut, dan moderasi laporan.';
      }

      renderAll();
    }

    // =========================================================
    // RENDER SIMULASI PILIHAN BUKTI FOTO DI FORM WARGA
    // =========================================================
    function renderPhotoPicker() {
      const grid = document.getElementById('photoPickerGrid');
      const selectedId = document.getElementById('inputBukti').value;

      grid.innerHTML = PHOTO_PRESETS.map(preset => {
        const isSelected = preset.id === selectedId;
        return `
          <button
            type="button"
            onclick="selectPhotoPreset('${preset.id}')"
            class="p-2.5 rounded-xl border text-left transition flex flex-col items-center justify-center gap-1 ${
              isSelected
                ? 'border-emerald-600 bg-emerald-50/70 ring-2 ring-emerald-500/20'
                : 'border-slate-200 bg-slate-50/60 hover:bg-slate-100'
            }"
          >
            <span class="text-xl">${preset.emoji}</span>
            <span class="text-[11px] font-semibold ${isSelected ? 'text-emerald-800' : 'text-slate-700'}">${preset.label}</span>
          </button>
        `;
      }).join('');
    }

    function selectPhotoPreset(id) {
      document.getElementById('inputBukti').value = id;
      renderPhotoPicker();
    }

    // =========================================================
    // HANDLER SUBMIT LAPORAN BARU (MODE WARGA)
    // =========================================================
    document.getElementById('formPengaduan').addEventListener('submit', function (e) {
      e.preventDefault();

      const pelapor = document.getElementById('inputPelapor').value.trim();
      const judul = document.getElementById('inputJudul').value.trim();
      const kategori = document.getElementById('inputKategori').value;
      const lokasi = document.getElementById('inputLokasi').value.trim();
      const deskripsi = document.getElementById('inputDeskripsi').value.trim();
      const buktiId = document.getElementById('inputBukti').value;

      if (!pelapor || !judul || !lokasi || !deskripsi) {
        showToast('Harap lengkapi seluruh kolom wajib terlebih dahulu.', 'warning');
        return;
      }

      const nextNumber = String(tickets.length + 1).padStart(3, '0');
      const randomSuffix = Math.floor(10 + Math.random() * 89);
      const newTicket = {
        id: `TKT-2026-${nextNumber}${randomSuffix}`,
        judul,
        kategori,
        lokasi,
        deskripsi,
        pelapor,
        buktiId,
        status: 'Menunggu',
        tanggal: formatTanggalSekarang(),
        catatanPengurus: ''
      };

      tickets.unshift(newTicket);
      saveTickets();

      // Reset sebagian form (nama pelapor dipertahankan agar praktis)
      document.getElementById('inputJudul').value = '';
      document.getElementById('inputLokasi').value = '';
      document.getElementById('inputDeskripsi').value = '';

      renderAll();
      showToast(`Laporan "${judul}" berhasil dikirim dengan kode ${newTicket.id}!`, 'success');
    });

    // =========================================================
    // RENDER STATISTIK / KPI (WARGA & PENGURUS RT)
    // =========================================================
    function calculateStats() {
      const total = tickets.length;
      const menunggu = tickets.filter(t => t.status === 'Menunggu').length;
      const diproses = tickets.filter(t => t.status === 'Diproses').length;
      const selesai = tickets.filter(t => t.status === 'Selesai').length;
      return { total, menunggu, diproses, selesai };
    }

    function renderStatsCards() {
      const { total, menunggu, diproses, selesai } = calculateStats();

      const cardsMarkup = `
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-xs">
          <div class="flex items-center justify-between mb-2">
            <span class="text-xs font-semibold text-slate-500">Total Laporan</span>
            <span class="w-8 h-8 rounded-lg bg-slate-100 text-slate-700 flex items-center justify-center text-sm">📋</span>
          </div>
          <div class="text-2xl font-extrabold text-slate-900">${total}</div>
          <p class="text-[11px] text-slate-500 mt-1">Tercatat di sistem RW 05</p>
        </div>

        <div class="bg-white rounded-2xl border border-amber-200/80 p-4 shadow-xs">
          <div class="flex items-center justify-between mb-2">
            <span class="text-xs font-semibold text-amber-800">Menunggu</span>
            <span class="w-8 h-8 rounded-lg bg-amber-100 text-amber-700 flex items-center justify-center text-sm">⏳</span>
          </div>
          <div class="text-2xl font-extrabold text-amber-700">${menunggu}</div>
          <p class="text-[11px] text-slate-500 mt-1">Belum diverifikasi pengurus</p>
        </div>

        <div class="bg-white rounded-2xl border border-sky-200/80 p-4 shadow-xs">
          <div class="flex items-center justify-between mb-2">
            <span class="text-xs font-semibold text-sky-800">Diproses</span>
            <span class="w-8 h-8 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center text-sm">🛠️</span>
          </div>
          <div class="text-2xl font-extrabold text-sky-700">${diproses}</div>
          <p class="text-[11px] text-slate-500 mt-1">Sedang ditangani di lapangan</p>
        </div>

        <div class="bg-white rounded-2xl border border-emerald-200/80 p-4 shadow-xs">
          <div class="flex items-center justify-between mb-2">
            <span class="text-xs font-semibold text-emerald-800">Selesai</span>
            <span class="w-8 h-8 rounded-lg bg-emerald-100 text-emerald-700 flex items-center justify-center text-sm">✅</span>
          </div>
          <div class="text-2xl font-extrabold text-emerald-700">${selesai}</div>
          <p class="text-[11px] text-slate-500 mt-1">Tuntas ditindaklanjuti</p>
        </div>
      `;

      document.getElementById('wargaStatsContainer').innerHTML = cardsMarkup;
      document.getElementById('pengurusKpiContainer').innerHTML = cardsMarkup;
    }

    // =========================================================
    // RENDER DAFTAR TIKET DI MODE WARGA
    // =========================================================
    function renderWargaTickets() {
      const keyword = document.getElementById('wargaSearchInput').value.toLowerCase().trim();
      const statusFilter = document.getElementById('wargaFilterStatus').value;
      const kategoriFilter = document.getElementById('wargaFilterKategori').value;

      const filtered = tickets.filter(t => {
        const matchKeyword =
          t.judul.toLowerCase().includes(keyword) ||
          t.lokasi.toLowerCase().includes(keyword) ||
          t.pelapor.toLowerCase().includes(keyword) ||
          t.id.toLowerCase().includes(keyword);
        const matchStatus = statusFilter === 'Semua' || t.status === statusFilter;
        const matchKategori = kategoriFilter === 'Semua' || t.kategori === kategoriFilter;
        return matchKeyword && matchStatus && matchKategori;
      });

      document.getElementById('wargaTicketCount').textContent = `${filtered.length} dari ${tickets.length} Laporan`;

      const container = document.getElementById('wargaTicketsList');

      if (filtered.length === 0) {
        container.innerHTML = `
          <div class="bg-white rounded-2xl border border-dashed border-slate-300 p-8 text-center">
            <div class="text-3xl mb-2">🔍</div>
            <h3 class="text-sm font-bold text-slate-800">Tidak ada laporan yang cocok</h3>
            <p class="text-xs text-slate-500 mt-1">Coba ubah kata kunci pencarian atau reset filter status/kategori.</p>
          </div>
        `;
        return;
      }

      container.innerHTML = filtered.map(ticket => {
        const photo = getPhotoPreset(ticket.buktiId);
        return `
          <article class="bg-white rounded-2xl border border-slate-200 p-4 sm:p-5 shadow-xs hover:border-slate-300 transition">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-2.5">
              <div class="flex items-center gap-2 flex-wrap">
                <span class="text-[11px] font-mono font-semibold px-2 py-0.5 rounded-md bg-slate-100 text-slate-600">
                  ${escapeHTML(ticket.id)}
                </span>
                ${getCategoryBadge(ticket.kategori)}
              </div>
              ${getStatusBadge(ticket.status)}
            </div>

            <div class="flex flex-col sm:flex-row gap-3.5">
              <!-- Simulasi Thumbnail Bukti Foto -->
              <div class="sm:w-28 h-24 sm:h-auto rounded-xl bg-gradient-to-br ${photo.bg} border ${photo.border} flex flex-col items-center justify-center p-2 shrink-0 text-center">
                <span class="text-2xl mb-1">${photo.emoji}</span>
                <span class="text-[10px] font-semibold text-slate-700 leading-tight">${escapeHTML(photo.caption)}</span>
              </div>

              <!-- Isi Laporan -->
              <div class="flex-1 min-w-0">
                <h3 class="text-sm sm:text-base font-bold text-slate-900 leading-snug mb-1">
                  ${escapeHTML(ticket.judul)}
                </h3>
                <div class="flex flex-wrap items-center gap-x-3 gap-y-1 text-xs text-slate-500 mb-2">
                  <span>📍 ${escapeHTML(ticket.lokasi)}</span>
                  <span>👤 ${escapeHTML(ticket.pelapor)}</span>
                  <span>🕒 ${escapeHTML(ticket.tanggal)}</span>
                </div>
                <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                  ${escapeHTML(ticket.deskripsi)}
                </p>

                <!-- Tanggapan / Catatan Pengurus RT (Jika sudah ada) -->
                ${
                  ticket.catatanPengurus
                    ? `<div class="mt-3 p-3 rounded-xl bg-indigo-50/70 border border-indigo-100">
                        <div class="flex items-center gap-1.5 text-[11px] font-bold text-indigo-800 mb-1">
                          <span>🛡️ Tindak Lanjut Pengurus RT:</span>
                        </div>
                        <p class="text-xs text-indigo-950 leading-relaxed">${escapeHTML(ticket.catatanPengurus)}</p>
                      </div>`
                    : `<div class="mt-3 text-[11px] text-slate-400 italic">
                        Belum ada catatan tindak lanjut resmi dari Pengurus RT.
                      </div>`
                }
              </div>
            </div>
          </article>
        `;
      }).join('');
    }

    // =========================================================
    // RENDER & AKSI PANEL PENGURUS RT (ADMIN)
    // =========================================================
    function renderPengurusTickets() {
      const keyword = document.getElementById('pengurusSearchInput').value.toLowerCase().trim();
      const statusFilter = document.getElementById('pengurusFilterStatus').value;
      const kategoriFilter = document.getElementById('pengurusFilterKategori').value;

      const filtered = tickets.filter(t => {
        const matchKeyword =
          t.judul.toLowerCase().includes(keyword) ||
          t.lokasi.toLowerCase().includes(keyword) ||
          t.pelapor.toLowerCase().includes(keyword) ||
          t.id.toLowerCase().includes(keyword);
        const matchStatus = statusFilter === 'Semua' || t.status === statusFilter;
        const matchKategori = kategoriFilter === 'Semua' || t.kategori === kategoriFilter;
        return matchKeyword && matchStatus && matchKategori;
      });

      document.getElementById('pengurusTicketCount').textContent = `${filtered.length} Tiket Ditampilkan`;

      const container = document.getElementById('pengurusTicketsList');

      if (filtered.length === 0) {
        container.innerHTML = `
          <div class="bg-white rounded-2xl border border-dashed border-slate-300 p-8 text-center">
            <div class="text-3xl mb-2">📭</div>
            <h3 class="text-sm font-bold text-slate-800">Tidak ada tiket ditemukan</h3>
            <p class="text-xs text-slate-500 mt-1">Sesuaikan kata kunci atau filter status pada panel atas.</p>
          </div>
        `;
        return;
      }

      container.innerHTML = filtered.map(ticket => {
        const photo = getPhotoPreset(ticket.buktiId);
        return `
          <div class="bg-white rounded-2xl border border-slate-200 p-4 sm:p-5 shadow-xs">
            <!-- Header Tiket Admin -->
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 pb-3 mb-3 border-b border-slate-100">
              <div class="flex items-center gap-2 flex-wrap">
                <span class="text-xs font-mono font-bold px-2.5 py-1 rounded-lg bg-slate-900 text-white">
                  ${escapeHTML(ticket.id)}
                </span>
                ${getCategoryBadge(ticket.kategori)}
                <span class="text-xs text-slate-500">• ${escapeHTML(ticket.tanggal)}</span>
              </div>
              <div class="flex items-center gap-2">
                ${getStatusBadge(ticket.status)}
                <button
                  type="button"
                  onclick="confirmDeleteTicket('${ticket.id}')"
                  title="Hapus laporan tidak valid / spam"
                  class="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg text-xs font-semibold text-rose-600 bg-rose-50 hover:bg-rose-100 border border-rose-200 transition"
                >
                  <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M14.74 9l-.346 9m-4.788 0L9.26 9m9.968-3.21c.342.052.682.107 1.022.166m-1.022-.165L18.16 19.673a2.25 2.25 0 01-2.244 2.077H8.084a2.25 2.25 0 01-2.244-2.077L4.772 5.79m14.456 0a48.108 48.108 0 00-3.478-.397m-12 .562c.34-.059.68-.114 1.022-.165m0 0a48.11 48.11 0 013.478-.397m7.5 0v-.916c0-1.18-.91-2.164-2.09-2.201a51.964 51.964 0 00-3.32 0c-1.18.037-2.09 1.022-2.09 2.201v.916m7.5 0a48.667 48.667 0 00-7.5 0"/>
                  </svg>
                  Hapus
                </button>
              </div>
            </div>

            <!-- Grid Detail Laporan & Form Tindak Lanjut -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-4">
              <!-- Detail Laporan Warga -->
              <div class="lg:col-span-6 space-y-2">
                <h3 class="text-sm sm:text-base font-bold text-slate-900">${escapeHTML(ticket.judul)}</h3>
                <div class="flex flex-wrap gap-x-4 gap-y-1 text-xs text-slate-600">
                  <span><strong>Pelapor:</strong> ${escapeHTML(ticket.pelapor)}</span>
                  <span><strong>Lokasi:</strong> ${escapeHTML(ticket.lokasi)}</span>
                </div>
                <p class="text-xs sm:text-sm text-slate-600 bg-slate-50 p-3 rounded-xl border border-slate-100 leading-relaxed">
                  ${escapeHTML(ticket.deskripsi)}
                </p>
                <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-xl bg-gradient-to-r ${photo.bg} border ${photo.border} text-xs font-medium text-slate-800">
                  <span>${photo.emoji}</span>
                  <span>Bukti terlampir: <strong>${escapeHTML(photo.caption)}</strong></span>
                </div>
              </div>

              <!-- Kontrol Pembaruan Status & Catatan Pengurus RT -->
              <div class="lg:col-span-6 bg-indigo-50/40 rounded-xl border border-indigo-100 p-3.5 sm:p-4 flex flex-col justify-between space-y-3">
                <div>
                  <label for="statusSelect-${ticket.id}" class="block text-xs font-bold text-slate-800 mb-1">
                    Ubah Status Penanganan
                  </label>
                  <select
                    id="statusSelect-${ticket.id}"
                    class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs sm:text-sm font-medium focus:outline-none focus:ring-2 focus:ring-indigo-500/30 focus:border-indigo-600"
                  >
                    <option value="Menunggu" ${ticket.status === 'Menunggu' ? 'selected' : ''}>⏳ Menunggu</option>
                    <option value="Diproses" ${ticket.status === 'Diproses' ? 'selected' : ''}>🛠️ Diproses</option>
                    <option value="Selesai" ${ticket.status === 'Selesai' ? 'selected' : ''}>✅ Selesai</option>
                  </select>
                </div>

                <div>
                  <label for="noteInput-${ticket.id}" class="block text-xs font-bold text-slate-800 mb-1">
                    Catatan Tindak Lanjut Resmi (Dilihat Warga)
                  </label>
                  <textarea
                    id="noteInput-${ticket.id}"
                    rows="2"
                    placeholder="Contoh: Petugas kebersihan akan mengangkut sampah besok pagi pukul 07.00..."
                    class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs sm:text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/30 focus:border-indigo-600 resize-none"
                  >${escapeHTML(ticket.catatanPengurus)}</textarea>
                </div>

                <div class="flex justify-end">
                  <button
                    type="button"
                    onclick="updateTicketByAdmin('${ticket.id}')"
                    class="w-full sm:w-auto px-4 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 active:scale-[0.99] text-white text-xs sm:text-sm font-semibold shadow-xs transition inline-flex items-center justify-center gap-1.5"
                  >
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M4.5 12.75l6 6 9-13.5"/>
                    </svg>
                    Simpan Pembaruan Tiket
                  </button>
                </div>
              </div>
            </div>
          </div>
        `;
      }).join('');
    }

    function updateTicketByAdmin(ticketId) {
      const idx = tickets.findIndex(t => t.id === ticketId);
      if (idx === -1) return;

      const newStatus = document.getElementById(`statusSelect-${ticketId}`).value;
      const newNote = document.getElementById(`noteInput-${ticketId}`).value.trim();

      tickets[idx].status = newStatus;
      tickets[idx].catatanPengurus = newNote;

      saveTickets();
      renderAll();
      showToast(`Tiket ${ticketId} diperbarui menjadi "${newStatus}".`, 'info');
    }

    function confirmDeleteTicket(ticketId) {
      const ticket = tickets.find(t => t.id === ticketId);
      if (!ticket) return;

      openConfirmModal({
        title: `Hapus Laporan ${ticket.id}?`,
        subtitle: 'Moderasi laporan tidak valid / duplikat',
        message: `Anda akan menghapus laporan "${ticket.judul}" oleh ${ticket.pelapor}. Tindakan ini tidak dapat dibatalkan.`,
        confirmText: 'Hapus Permanen',
        confirmColor: 'rose',
        onConfirm: () => {
          tickets = tickets.filter(t => t.id !== ticketId);
          saveTickets();
          renderAll();
          showToast(`Laporan ${ticketId} berhasil dihapus.`, 'warning');
        }
      });
    }

    // =========================================================
    // RENDER KESELURUHAN APLIKASI
    // =========================================================
    function renderAll() {
      renderStatsCards();
      renderWargaTickets();
      renderPengurusTickets();
    }

    // Jalankan saat halaman siap
    window.addEventListener('DOMContentLoaded', () => {
      loadTickets();
      renderPhotoPicker();
      renderAll();
    });
  </script>
</body>
</html>
