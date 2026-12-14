<script>
  // @ts-nocheck
  import { onMount } from 'svelte';
  import { supabase } from '../../lib/supabase.js';

  // [kolom, label, jenis, pilihan]
  const MENU = {
    banner: { nama: 'Banner', judul: 'judul', f: [['judul','Judul'],['isi','Isi','area'],['tombol','Teks tombol'],['tujuan','Tujuan tombol','pilih',['#beranda','#berita','#khutbah','#tentang','#program','#pengurus','#salat','#galeri','#regulasi','#datamasjid','#kontak']],['label','Label'],['gambar','Gambar','file']] },
    artikel: { nama: 'Berita & Khutbah', judul: 'judul', atas: true, f: [['jenis','Jenis','pilih',['berita','khutbah']],['judul','Judul'],['tanggal','Tanggal'],['kategori','Kategori (DMI, Tausiah, Khutbah Jumat, dst.)'],['penulis','Penulis'],['foto','Foto','file'],['isi','Isi (## subjudul, - daftar, > kutipan, AR: teks Arab)','area']] },
    program: { nama: 'Program', judul: 'judul', f: [['judul','Judul'],['ikon','Nama ikon Material Symbols'],['isi','Keterangan','area']] },
    pimpinan: { nama: 'Pimpinan', judul: 'nama', tetap: true, f: [['jabatan','Jabatan'],['nama','Nama'],['foto','Foto','file']] },
    pengurus: { nama: 'Pengurus', judul: 'nama', f: [['bagian','Bagian'],['sub','Sub bagian (boleh kosong)'],['jabatan','Jabatan'],['nama','Nama'],['ikon','Ikon bagian']] },
    galeri: { nama: 'Galeri', judul: 'judul', f: [['judul','Keterangan'],['foto','Foto','file']] },
    dokumen: { nama: 'Regulasi', judul: 'judul', atas: true, f: [['jenis','Jenis','pilih',['Surat','Laporan','Peraturan']],['judul','Judul'],['nomor','Nomor'],['tanggal','Tanggal'],['file','File PDF','file']] },
    masjid: { nama: 'Masjid', judul: 'nama', f: [['nama','Nama masjid'],['keterangan','Keterangan'],['wilayah','Kabupaten/kota','pilih',['Batam','Tanjungpinang','Bintan','Karimun','Lingga','Natuna','Kepulauan Anambas']],['lat','Latitude','angka'],['lng','Longitude','angka']] },
    kontak: { nama: 'Kontak', judul: 'gmail', tetap: true, f: [['ig','Instagram'],['tt','TikTok'],['yt','YouTube'],['gmail','Email'],['tel','Nomor untuk ditelepon (+62...)'],['telTampil','Nomor yang ditampilkan']] },
    pesan: { nama: 'Pesan masuk', judul: 'nama', baca: true, f: [['nama','Nama'],['email','Email'],['isi','Pesan','area']] }
  };
  const PER = 20;

  let siap = $state(false), tab = $state('artikel'), data = $state([]), cari = $state(''), hal = $state(0);
  let form = $state(null), sibuk = $state(false), info = $state(''), salah = $state('');
  let m = $derived(MENU[tab]);
  let saring = $derived(data.filter(r => Object.values(r).join(' ').toLowerCase().includes(cari.toLowerCase())));
  let maks = $derived(Math.max(1, Math.ceil(saring.length / PER)));
  let tampil = $derived(saring.slice(Math.min(hal, maks - 1) * PER, (Math.min(hal, maks - 1) + 1) * PER));

  onMount(async () => {
    const { data: s } = await supabase.auth.getSession();
    if (!s.session) return (location.href = '/');
    const { data: admin, error } = await supabase.rpc('dmi_is_admin');
    if (error || !admin) { salah = 'Akun ini belum terdaftar sebagai admin DMI. Jalankan dmi-admin.sql dengan email Anda.'; return; }
    siap = true;
    muat();
  });

  async function muat() {
    const t = tab; data = []; salah = ''; sibuk = true;
    const hasil = [];
    for (let i = 0; ; i += 1000) {
      let q = supabase.from('dmi_' + t).select('*');
      q = t === 'pesan' ? q.order('id', { ascending: false }) : q.order('urutan').order('id');
      const { data: d, error } = await q.range(i, i + 999);
      if (t !== tab) return;
      if (error) { salah = 'Gagal memuat: ' + error.message; break; }
      hasil.push(...d);
      if (d.length < 1000) break;
    }
    data = hasil; sibuk = false;
  }
  function buka(t) { tab = t; cari = ''; hal = 0; form = null; info = ''; muat(); }
  function tambah() {
    form = { urutan: m.atas ? 0 : Math.max(0, ...data.map(r => r.urutan)) + 1 };
    for (const [k, , j, p] of m.f) form[k] = j === 'pilih' ? p[0] : '';
  }
  const edit = r => (form = { ...r });

  async function unggah(e, k) {
    const f = e.target.files[0];
    if (!f) return;
    sibuk = true; salah = '';
    const path = Date.now() + '-' + f.name.replace(/[^\w.-]/g, '_');
    const { error } = await supabase.storage.from('dmi').upload(path, f);
    if (error) salah = 'Unggah gagal: ' + error.message;
    else if (form) form[k] = supabase.storage.from('dmi').getPublicUrl(path).data.publicUrl;
    sibuk = false;
  }

  async function simpan(e) {
    e.preventDefault();
    sibuk = true; salah = '';
    const row = { urutan: Number(form.urutan) || 0 };
    for (const [k, , j] of m.f) row[k] = j === 'angka' ? (String(form[k] ?? '').trim() === '' ? null : Number(form[k])) : (form[k] ?? '');
    const q = supabase.from('dmi_' + tab);
    const { data: d, error } = await (form.id ? q.update(row).eq('id', form.id) : q.insert(row)).select();
    sibuk = false;
    if (error || !d?.length) { salah = 'Gagal menyimpan: ' + (error?.message ?? 'tidak ada izin.'); return; }
    form = null; info = 'Data tersimpan.'; muat();
  }

  async function hapus(r) {
    if (!confirm(`Hapus "${r[m.judul]}"? Data tidak bisa dikembalikan.`)) return;
    const { data: d, error } = await supabase.from('dmi_' + tab).delete().eq('id', r.id).select();
    if (error || !d?.length) { salah = 'Gagal menghapus: ' + (error?.message ?? 'tidak ada izin.'); return; }
    info = 'Data dihapus.'; muat();
  }
  async function keluar() { await supabase.auth.signOut(); location.href = '/'; }
</script>

<svelte:head><title>Dashboard DMI Kepri</title></svelte:head>

<div class="app">
  <header><b>Dashboard DMI Kepri</b><span><a href="/" data-sveltekit-reload>Lihat situs</a><button onclick={keluar}>Keluar</button></span></header>
  {#if siap}
    <nav>{#each Object.entries(MENU) as [k, v]}<button class:on={tab === k} onclick={() => buka(k)}>{v.nama}</button>{/each}</nav>
  {/if}
  <main>
    {#if salah && !form}<p class="err" role="alert">{salah}</p>{/if}
    {#if siap}
      <div class="bar">
        <h1>{m.nama} <small>{saring.length} data</small></h1>
        <input placeholder="Cari..." aria-label="Cari" bind:value={cari} oninput={() => (hal = 0)} />
        {#if !m.tetap && !m.baca}<button class="utama" onclick={tambah}>+ Tambah</button>{/if}
      </div>
      {#if info}<p class="ok" role="status">{info}</p>{/if}
      <ul>
        {#each tampil as r (r.id)}
          <li>
            <div><b>{r[m.judul]}</b><small>{m.f.filter(([k, , j]) => k !== m.judul && j !== 'file').slice(0, 3).map(([k]) => r[k]).filter(Boolean).join(' · ')}</small></div>
            <span>
              {#if m.baca}<a href={'mailto:' + r.email}>Balas</a>{/if}
              <button onclick={() => edit(r)}>{m.baca ? 'Baca' : 'Edit'}</button>
              {#if !m.tetap}<button class="hapus" onclick={() => hapus(r)}>Hapus</button>{/if}
            </span>
          </li>
        {:else}
          <li>{sibuk ? 'Memuat...' : 'Belum ada data.'}</li>
        {/each}
      </ul>
      {#if maks > 1}
        <div class="hal"><button disabled={hal < 1} onclick={() => hal--}>Sebelumnya</button>{Math.min(hal, maks - 1) + 1} / {maks}<button disabled={hal >= maks - 1} onclick={() => hal++}>Berikutnya</button></div>
      {/if}
    {:else if !salah}<p>Memeriksa akun...</p>{/if}
  </main>

  {#if form}
    <div class="modal">
      <form onsubmit={simpan}>
        <h2>{m.baca ? 'Pesan' : form.id ? 'Edit' : 'Tambah'} {m.nama}</h2>
        {#each m.f as [k, label, j, p] (k)}
          <label>{label}
            {#if j === 'area'}<textarea rows="8" bind:value={form[k]} readonly={m.baca}></textarea>
            {:else if j === 'pilih'}<select bind:value={form[k]}>{#each p as o}<option>{o}</option>{/each}</select>
            {:else}<input bind:value={form[k]} readonly={m.baca} inputmode={j === 'angka' ? 'decimal' : 'text'} />{/if}
          </label>
          {#if j === 'file'}<input type="file" aria-label={'Unggah ' + label} accept={k === 'file' ? '.pdf' : 'image/*'} onchange={e => unggah(e, k)} />{/if}
        {/each}
        {#if !m.baca}<label>Urutan tampil (kecil = paling atas)<input type="number" bind:value={form.urutan} /></label>{/if}
        {#if salah}<p class="err" role="alert">{salah}</p>{/if}
        <div class="aksi">
          <button type="button" onclick={() => (form = null)}>{m.baca ? 'Tutup' : 'Batal'}</button>
          {#if !m.baca}<button class="utama" disabled={sibuk}>{sibuk ? 'Tunggu...' : 'Simpan'}</button>{/if}
        </div>
      </form>
    </div>
  {/if}
</div>

<style>
  .app{min-height:100dvh;background:#f5f8f5;color:#1d2b22;font:14px/1.5 system-ui,sans-serif;display:grid;grid-template:auto 1fr/220px minmax(0,1fr)}
  .app :is(*){box-sizing:border-box}
  header{grid-column:1/-1;display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap;padding:12px 16px;background:#0b3d22;color:#fff;border-bottom:3px solid #f5b81c}
  header span{display:flex;gap:12px;align-items:center} header a{color:#fff}
  nav{display:flex;flex-direction:column;gap:4px;padding:12px;background:#fff;border-right:1px solid #e3ebe4}
  nav button{text-align:left;border-color:transparent;white-space:nowrap} nav button.on,.utama{background:#0f6b38;color:#fff;border-color:#0f6b38}
  main{grid-column:2;padding:20px}
  button,input,select,textarea{font:inherit;padding:9px 14px;border:1px solid #cfdcd2;border-radius:10px;background:#fff;color:#1d2b22}
  button{cursor:pointer} button:disabled{opacity:.45} input,select,textarea{width:100%}
  .bar{display:flex;gap:10px;align-items:center;flex-wrap:wrap} h1{font-size:20px;margin:0 auto 0 0} h1 small{font-size:12px;color:#5d6b62} .bar input{width:240px}
  ul{list-style:none;padding:0;display:grid;gap:8px}
  li{display:flex;justify-content:space-between;align-items:center;gap:12px;background:#fff;border:1px solid #e3ebe4;border-radius:12px;padding:12px 14px}
  li div{min-width:0;overflow-wrap:anywhere} li small{display:block;color:#5d6b62} li span{display:flex;gap:6px;align-items:center;flex:none}
  .hapus{color:#b3261e;border-color:#f0c4c1} .err{color:#b3261e} .ok{color:#0f6b38}
  .hal,.aksi{display:flex;gap:12px;justify-content:center;align-items:center}
  .modal{position:fixed;inset:0;z-index:50;background:#0007;display:grid;place-items:center;padding:14px}
  form{background:#fff;border-radius:16px;padding:20px;width:100%;max-width:560px;max-height:92dvh;overflow:auto;display:grid;gap:12px} h2{margin:0;font-size:18px} label{display:grid;gap:4px;font-weight:600} .aksi{justify-content:flex-end}
  @media(max-width:760px){.app{grid-template:auto auto 1fr/minmax(0,1fr)} nav{flex-direction:row;overflow-x:auto;border-right:0;border-bottom:1px solid #e3ebe4} main{grid-column:1;padding:14px} .bar input{width:100%;order:3} li{flex-direction:column;align-items:stretch} input,select,textarea{font-size:16px}}
</style>
