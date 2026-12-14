<script>
  // @ts-nocheck
  import { onMount } from 'svelte';
  import { supabase } from '../lib/supabase.js';

  let status = $state('Memuat data...');

  // Ambil semua baris satu tabel (per 1000). Kalau tabel belum punya kolom urutan/id, ulangi tanpa order.
  async function ambil(t) {
    const hasil = [];
    for (let i = 0; ; i += 1000) {
      let { data, error } = await supabase.from('dmi_' + t).select('*').order('urutan').order('id').range(i, i + 999);
      if (error) {
        ({ data, error } = await supabase.from('dmi_' + t).select('*').range(i, i + 999));
        if (error) throw error;
      }
      hasil.push(...data);
      if (data.length < 1000) return hasil;
    }
  }

  onMount(() => {
    try { document.documentElement.dataset.theme = localStorage.getItem('dmi-tema') === 'hijau' ? 'hijau' : 'putih'; } catch (e) {}
    const ac = new AbortController();
    const timers = [];
    (async () => {
      try {
        const nama = ["banner","artikel","program","pimpinan","pengurus","galeri","dokumen","masjid","kontak"];
        let gagal = 0;
        const isi = await Promise.all(nama.map(t => ambil(t).catch(e => { console.error('dmi_' + t, e); gagal++; return []; })));
        if (gagal === nama.length) throw new Error('semua tabel gagal dimuat');
        if (ac.signal.aborted) return;
        const d = Object.fromEntries(nama.map((n, i) => [n, isi[i]]));
        d.kontak = d.kontak[0] || {};
        mulai(d, ac.signal, timers);
        status = '';
      } catch (e) {
        console.error(e);
        status = 'Data gagal dimuat. Periksa koneksi Supabase, lalu muat ulang.';
      }
    })();
    return () => { ac.abort(); timers.forEach(clearInterval); document.body.style.overflow = ''; };
  });

  function mulai(d, signal, timers) {
    const on = (t, e, f, o = {}) => t.addEventListener(e, f, { ...o, signal });
    const setInterval = (f, ms) => { const id = window.setInterval(f, ms); timers.push(id); return id; };

const el=i=>document.getElementById(i),pad=n=>String(n).padStart(2,"0"),R=Math.PI/180;
/* ============ KONTAK & MEDIA SOSIAL (diambil dari tabel dmi_kontak) ============ */
const K=Object.assign({ig:"",tt:"",yt:"",gmail:"",tel:"",telTampil:""},d.kontak||{});
K.telTampil=K.telTampil||K.teltampil||K.tel_tampil||K.tel||"";
const IC={ig:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><rect x="3" y="3" width="18" height="18" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.5" cy="6.5" r=".7" fill="currentColor"/></svg>',
tt:'<svg viewBox="0 0 24 24" fill="currentColor"><path d="M16.5 3c.3 2.4 1.8 4 4 4.2v3.1a7.2 7.2 0 0 1-4-1.3V15a6 6 0 1 1-6-6c.3 0 .7 0 1 .1v3.2a2.9 2.9 0 1 0 2 2.7V3z"/></svg>',
yt:'<svg viewBox="0 0 24 24" fill="currentColor"><path d="M21.6 7.2a2.5 2.5 0 0 0-1.8-1.8C18.2 5 12 5 12 5s-6.2 0-7.8.4A2.5 2.5 0 0 0 2.4 7.2C2 8.8 2 12 2 12s0 3.2.4 4.8a2.5 2.5 0 0 0 1.8 1.8C5.8 19 12 19 12 19s6.2 0 7.8-.4a2.5 2.5 0 0 0 1.8-1.8c.4-1.6.4-4.8.4-4.8s0-3.2-.4-4.8zM10 15V9l5.2 3z"/></svg>',
mail:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="m3 7 9 6 9-6"/></svg>',
tel:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 4h4l2 5-2.500 1.500a11 11 0 0 0 5 5L15 13l5 2v4a2 2 0 0 1-2 2A16 16 0 0 1 3 6a2 2 0 0 1 2-2z"/></svg>'};
const SOS=[["ig","Instagram","@"+K.ig,"https://www.instagram.com/"+K.ig,"linear-gradient(45deg,#f9a03f,#e1306c 50%,#5b51d8)",K.ig],["tt","TikTok","@"+K.tt,"https://www.tiktok.com/@"+K.tt,"#161823",K.tt],["yt","YouTube","@"+K.yt,"https://www.youtube.com/@"+K.yt,"#e62117",K.yt],["mail","Gmail",K.gmail,"mailto:"+K.gmail,"#d93025",K.gmail],["tel","Telepon / WA",K.telTampil,"tel:"+K.tel,"#0f6b38",K.tel]].filter(s=>s[5]);
el("soc").innerHTML=SOS.map(s=>`<a class="so" href="${s[3]}"${s[3].startsWith("http")?' target="_blank" rel="noopener"':""}><i style="--c:${s[4]}">${IC[s[0]]}</i><b>${s[1]}</b><small>${s[2]}</small></a>`).join("");
el("fs").innerHTML=SOS.map(s=>`<a href="${s[3]}"${s[3].startsWith("http")?' target="_blank" rel="noopener"':""} aria-label="${s[1]}">${IC[s[0]]}</a>`).join("");
el("socm").innerHTML=SOS.filter(x=>["ig","yt","tt"].includes(x[0])).map(x=>`<a href="${x[3]}" target="_blank" rel="noopener" aria-label="${x[1]}">${IC[x[0]]}</a>`).join("");
el("ki").innerHTML=[K.telTampil&&`☎ ${K.telTampil}`,K.gmail&&`✉ ${K.gmail}`,(K.ig||K.tt||K.yt)&&`📷 @${K.ig} · TikTok @${K.tt} · YouTube @${K.yt}`].filter(Boolean).join("<br>");
/* ============ BANNER (tabel dmi_banner: gambar, judul, isi, tombol, tujuan, label) ============ */
const IKLAN=d.banner.map(x=>x.gambar);
const SL=d.banner.map(x=>[x.judul,x.isi,x.tombol,x.tujuan,x.label]);
el("sds").innerHTML=SL.map((s,i)=>`<div class="sd${i?"":" on"}" style="--im:url('${IKLAN[i]}')"><div class="wrap"><div class="tx"><span class="tg">${s[4]||""}</span><h2>${s[0]||""}</h2><p>${s[1]||""}</p><a class="btn gd" href="${s[3]||"#berita"}">${s[2]||"Selengkapnya"}</a></div></div></div>`).join("");
el("dots").innerHTML=SL.map((_,i)=>`<button aria-label="Slide ${i+1}"${i?"":' class="on"'}></button>`).join("");
let si=0,tmr,tx0;const sds=document.querySelectorAll(".sd"),dts=document.querySelectorAll(".dots button");
function go(n){if(!SL.length)return;si=(n+SL.length)%SL.length;sds.forEach((e,i)=>e.classList.toggle("on",i==si));dts.forEach((e,i)=>e.classList.toggle("on",i==si));clearInterval(tmr);tmr=setInterval(()=>go(si+1),5000)}
dts.forEach((d,i)=>d.onclick=()=>go(i));el("pv").onclick=()=>go(si-1);el("nx").onclick=()=>go(si+1);
el("sl").onmouseenter=()=>clearInterval(tmr);el("sl").onmouseleave=()=>go(si);
el("sl").addEventListener("touchstart",e=>tx0=e.touches[0].clientX,{passive:true});el("sl").addEventListener("touchend",e=>{const d=e.changedTouches[0].clientX-tx0;if(Math.abs(d)>40)go(si+(d<0?1:-1))});go(0);
/* ============ BERITA & KHUTBAH (tabel dmi_artikel: jenis = berita / khutbah) ============
   isi = naskah. Format baris: "## Judul bagian", "- butir daftar", "> kutipan", "AR: teks Arab". */
const BERITA=d.artikel.filter(a=>a.jenis=="berita"),KHUTBAH=d.artikel.filter(a=>a.jenis=="khutbah");
const ART=BERITA.concat(KHUTBAH);
const plain=t=>(t||"").split("\n").find(x=>x.trim()&&!/^(## |- |AR: |> )/.test(x))||"";
const nc=(a,i)=>`<article class="nc rv" data-i="${ART.indexOf(a)}" style="--d:${(i||0)*.08}s"><div class="nh">${a.foto?`<img src="${a.foto}" alt="" loading="lazy" onerror="this.remove()">`:""}<em>${a.kategori||""}</em></div><div class="nb"><small>${a.tanggal||""}</small><h3>${a.judul||""}</h3><p>${plain(a.isi)}</p></div></article>`;
const khc=(a,i)=>`<article class="kc rv" data-i="${ART.indexOf(a)}" style="--d:${(i||0)*.06}s"><div class="kt"><span class="ms">menu_book</span>${a.foto?`<img src="${a.foto}" alt="" loading="lazy" onerror="this.remove()">`:""}</div><div><span class="r">${a.kategori||""}</span><h3 style="margin-top:8px">${a.judul||""}</h3><div class="au"><img src="/logo.png" alt="" onerror="this.remove()">${a.penulis||""}</div><small class="mut">${a.tanggal||""}</small><p>${plain(a.isi)}</p><span class="btn sm">Baca Khutbah</span></div></article>`;
let cat="Semua",kc="Semua";
function news(){el("chips").innerHTML=["Semua",...new Set(BERITA.map(a=>a.kategori))].map(c=>`<button class="${c==cat?"on":""}">${c}</button>`).join("");
document.querySelectorAll("#chips button").forEach(b=>b.onclick=()=>{cat=b.textContent;news()});
const q=el("nq").value.trim().toLowerCase();
el("news").innerHTML=BERITA.filter(a=>(cat=="Semua"||a.kategori==cat)&&(!q||((a.judul||"")+" "+(a.isi||"")).toLowerCase().includes(q))).map(nc).join("")||'<p class="mut" style="text-align:center;padding:20px;grid-column:1/-1">Berita tidak ditemukan.</p>';ob()}
function kh(){el("kchips").innerHTML=["Semua",...new Set(KHUTBAH.map(a=>a.kategori))].map(c=>`<button class="${c==kc?"on":""}">${c}</button>`).join("");
document.querySelectorAll("#kchips button").forEach(b=>b.onclick=()=>{kc=b.textContent;kh()});
const q=el("kq").value.trim().toLowerCase();
el("kl").innerHTML=KHUTBAH.filter(a=>(kc=="Semua"||a.kategori==kc)&&(!q||((a.judul||"")+" "+(a.isi||"")).toLowerCase().includes(q))).map(khc).join("")||'<p class="mut" style="text-align:center;padding:20px">Khutbah tidak ditemukan.</p>';ob()}
el("nq").oninput=news;el("kq").oninput=kh;
el("hn").innerHTML=BERITA.slice(0,3).map(nc).join("");
/* pembaca artikel lengkap */
let fs=17;
function fmt(t){let h="",ul=0;const cu=()=>{if(ul){h+="</ul>";ul=0}};(t||"").split("\n").forEach(l=>{l=l.trim();if(!l)return;if(l.startsWith("- ")){if(!ul){h+="<ul>";ul=1}h+="<li>"+l.slice(2)+"</li>";return}cu();if(l.startsWith("## "))h+="<h2>"+l.slice(3)+"</h2>";else if(l.startsWith("AR: "))h+='<p class="arb" lang="ar">'+l.slice(4)+"</p>";else if(l.startsWith("> "))h+="<blockquote>"+l.slice(2)+"</blockquote>";else h+="<p>"+l+"</p>"});cu();return h}
function art(i){const a=ART[i];if(!a)return;const g=x=>KHUTBAH.includes(x),isi=a.isi||"",w=isi.split(/\s+/).length,rel=ART.filter(x=>x!==a&&g(x)==g(a)).slice(0,3);
el("rdb").innerHTML=`<div class="aw"><span class="r">${a.kategori||""}</span><h1>${a.judul||""}</h1><div class="am"><img src="/logo.png" alt="" onerror="this.remove()"><b>${a.penulis||"DMI Kepri"}</b><span>·</span><span>${a.tanggal||""}</span><span>·</span><span>${Math.max(1,Math.round(w/200))} menit baca</span></div>${a.foto?`<img class="ahero" src="${a.foto}" alt="" onerror="this.remove()">`:""}<div class="abody" id="abd" style="--fs:${fs}px">${fmt(isi)}</div>
<div class="ash"><button class="btn sm" id="cpy"><span class="ms">content_copy</span><span>Salin teks</span></button><a class="btn sm gd" target="_blank" rel="noopener" href="https://wa.me/?text=${encodeURIComponent((a.judul||"")+" - DMI Kepri\n"+location.href.split("#")[0])}"><span class="ms">share</span>WhatsApp</a><button class="btn sm" onclick="print()"><span class="ms">print</span>Cetak</button></div>
${rel.length?`<div class="rel"><div class="hh" style="margin:40px 0 20px"><h2 style="font-size:24px">Baca juga</h2></div><div class="grid g3">${rel.map(nc).join("").replace(/ rv"/g,'"')}</div></div>`:""}</div>`;
el("cpy").onclick=()=>{try{navigator.clipboard.writeText((a.judul||"")+"\n\n"+isi.replace(/^(## |AR: |> |- )/gm,"")).then(()=>{el("cpy").lastChild.textContent="Tersalin"})}catch(e){}};
el("rd").classList.add("on");el("rd").scrollTop=0;document.body.style.overflow="hidden"}
function closeRd(){el("rd").classList.remove("on");document.body.style.overflow=""}
function fsz(d){fs=Math.min(26,Math.max(14,fs+d*2));const b=el("abd");if(b)b.style.setProperty("--fs",fs+"px")}
el("rdc").onclick=closeRd;el("fa1").onclick=()=>fsz(-1);el("fa2").onclick=()=>fsz(1);
on(document,"click",e=>{const c=e.target.closest(".nc,.kc");if(c)art(+c.dataset.i)});
const PRG=d.program.map(p=>[p.ikon||"star",p.judul,p.isi]);
el("prg").innerHTML=PRG.map((p,i)=>`<div class="card rv" style="--d:${(i%4)*.08}s"><div class="ic"><span class="ms">${p[0]}</span></div><h3>${p[1]||""}</h3><p>${p[2]||""}</p></div>`).join("");
/* ============ STRUKTUR PIMPINAN (tabel dmi_pimpinan: jabatan, nama, foto) ============ */
const LD=d.pimpinan.map(p=>({r:p.jabatan||"",n:p.nama||"",f:p.foto||""}));
const ANGGOTA=[];
const ini=n=>(n||"").replace(/^(Dato’|Kombes Pol \(Purn\)|Prof\.|Drs\.|Dra\.|Dr\.|dr\.|Ir\.|KH\.|K\.H\.|H\.|Hj\.|TS\.|\s)+/g,"")[0]||"?";
const lc=(l,i)=>`<div class="nd" style="--i:${i}"><div class="ph">${ini(l.n)}${l.f?`<img src="${l.f}" alt="${l.n}" onerror="this.remove()">`:""}</div><span class="r">${l.r}</span><h3>${l.n}</h3></div>`;
el("org").innerHTML=LD.length?`<div class="ot">${lc(LD[0],0)}</div><div class="rw">${LD.slice(1).map((l,i)=>lc(l,i+1)).join("")}${ANGGOTA.map((g,i)=>`<div class="nd" style="--i:${i+LD.length}"><span class="r">${g.bidang}</span><div class="cp">${g.nama.map(n=>`<span><i>${ini(n)}</i>${n}</span>`).join("")}</div></div>`).join("")}</div>`:'<p class="mut" style="text-align:center">Data pimpinan belum tersedia.</p>';
/* ============ SUSUNAN LENGKAP PENGURUS (tabel dmi_pengurus: bagian, ikon, sub, jabatan, nama) ============ */
const ORG=[];d.pengurus.forEach(p=>{let o=ORG.at(-1);if(!o||o.t!=p.bagian)ORG.push(o={t:p.bagian,i:p.ikon||"groups",g:[]});let g=o.g.at(-1);if(!g||g.t!=p.sub)o.g.push(g={t:p.sub,m:[]});g.m.push([p.jabatan||"",p.nama||""])});
ORG.forEach(o=>o.g=o.g.filter(g=>g.m.length));const OPEN=new Set([4]);
function pen(){const q=el("pq").value.trim().toLowerCase();el("pa").innerHTML=ORG.map((o,k)=>{const gs=o.g.map(g=>({t:g.t,m:g.m.filter(m=>!q||(m[0]+" "+m[1]+" "+(g.t||"")+" "+o.t).toLowerCase().includes(q))})).filter(g=>g.m.length);if(!gs.length)return"";const n=gs.reduce((a,g)=>a+g.m.length,0);return`<div class="ao${q||OPEN.has(k)?" open":""}" data-k="${k}"><button class="ah"><span class="ic"><span class="ms">${o.i}</span></span><div><b>${o.t}</b><small>${n} orang</small></div><span class="ms">expand_more</span></button><div class="ab">${gs.map(g=>`<div class="ag">${g.t?`<h4>${g.t}</h4>`:""}<div class="pl">${g.m.map(m=>`<div class="pr${m[0]=="Ketua"?" top":""}"><i>${ini(m[1])}</i><div><b>${m[1]}</b><small>${m[0]}</small></div></div>`).join("")}</div></div>`).join("")}</div></div>`}).join("")||'<p class="mut" style="text-align:center">Nama tidak ditemukan.</p>'}
el("pa").onclick=e=>{const h=e.target.closest(".ah");if(!h)return;const a=h.parentNode,k=+a.dataset.k;a.classList.toggle("open");a.classList.contains("open")?OPEN.add(k):OPEN.delete(k)};
el("pq").oninput=pen;pen();
/* ============ GALERI (tabel dmi_galeri: foto, judul) ============ */
const GAL=d.galeri.map(g=>[g.foto,g.judul||""]);
const gt=(g,i,dup)=>`<figure class="gi" data-g="${i}" style="--ar:${[.8,1,1.25][Math.floor(i/3)%3]}"${dup?' aria-hidden="true"':""}><span class="ms fb">mosque</span><img src="${g[0]}" alt="${dup?"":g[1]}" loading="lazy" onerror="this.remove()"><figcaption>${g[1]}</figcaption></figure>`;
el("gal").innerHTML=[0,1,2].map(k=>{const it=GAL.map((g,i)=>[g,i]).filter(x=>x[1]%3==k),a=it.map(x=>gt(x[0],x[1])).join(""),b=it.map(x=>gt(x[0],x[1],1)).join("");return`<div class="gc"><div class="gt">${a}${b}</div></div>`}).join("");
on(document,"click",e=>{const c=e.target.closest(".gi");if(!c)return;const g=GAL[+c.dataset.g];if(!g)return;op(`<div class="nm"><img src="${g[0]}" alt="${g[1]}" onerror="this.remove()" style="width:100%;border-radius:14px;max-height:70vh;object-fit:contain"><p class="mut" style="margin-top:10px;font-weight:500">${g[1]}</p></div><button class="btn" id="tp">Tutup</button>`);el("tp").onclick=cl});
/* ============ REGULASI (tabel dmi_dokumen: jenis = Peraturan / Laporan / Surat, judul, nomor, tanggal, file) ============ */
const JN={Peraturan:["gavel","#0f6b38"],Laporan:["summarize","#16a05f"],Surat:["mail","#0b3d22"]};
const DOK=d.dokumen;
let dc="Semua";
function dok(){el("dchips").innerHTML=["Semua",...Object.keys(JN)].map(c=>`<button class="${c==dc?"on":""}">${c}</button>`).join("");
document.querySelectorAll("#dchips button").forEach(b=>b.onclick=()=>{dc=b.textContent;dok()});
const q=el("dq").value.trim().toLowerCase(),r=DOK.filter(d=>(dc=="Semua"||d.jenis==dc)&&(!q||((d.judul||"")+" "+(d.nomor||"")).toLowerCase().includes(q)));
el("dl").innerHTML=r.map((d,i)=>{const j=JN[d.jenis]||["description","#0f6b38"];return`<div class="dk rv" style="--k:${j[1]};--d:${i*.05}s"><div class="di"><span class="ms">${j[0]}</span></div><div><span class="r">${d.jenis||""}</span><h3>${d.judul||""}</h3><small>${d.nomor||""} · ${d.tanggal||""}</small></div>${d.file?`<a class="btn sm" href="${d.file}" target="_blank" rel="noopener"><span class="ms">download</span>Unduh</a>`:""}</div>`}).join("")||'<p class="mut" style="text-align:center;padding:20px">Dokumen tidak ditemukan. Coba kata kunci lain.</p>';ob()}
el("dq").oninput=dok;
/* ============ DATA MASJID (tabel dmi_masjid: nama, keterangan, wilayah, lat, lng) ============ */
const ALL=d.masjid.map(m=>[m.nama||"",m.keterangan||"",m.wilayah||"",m.lat,m.lng]),PER=25;let pg=0;
function mrender(keep){if(keep!==1)pg=0;const p=el("mp").value,q=el("mq").value.trim().toLowerCase(),r=ALL.filter(m=>(!p||m[2]==p)&&(q.length<3||(m[0]+" "+m[1]).toLowerCase().includes(q))),pages=Math.max(1,Math.ceil(r.length/PER));pg=Math.min(pg,pages-1);
el("mt").innerHTML=r.slice(pg*PER,pg*PER+PER).map((m,i)=>`<tr><td data-l="No">${pg*PER+i+1}</td><td data-l="Nama"><b>${m[0]}</b></td><td data-l="Keterangan">${m[1]}</td><td data-l="Wilayah">${m[2]}</td><td data-l="Peta"><a class="lk" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(m[3]&&m[4]?m[3]+","+m[4]:m[0]+" "+m[2]+" Kepulauan Riau")}"><span class="ms">location_on</span> Buka peta</a></td></tr>`).join("")||'<tr><td colspan="5">Masjid tidak ditemukan. Coba kata kunci lain.</td></tr>';
el("mn").textContent=`Menampilkan ${r.length} dari ${ALL.length} masjid.`;el("pgn").innerHTML=pages>1?`<button class="btn" id="pp"${pg?"":" disabled"}>Sebelumnya</button><span>Halaman ${pg+1} dari ${pages}</span><button class="btn" id="pn"${pg<pages-1?"":" disabled"}>Berikutnya</button>`:""}
el("pgn").onclick=e=>{const b=e.target.closest("button");if(!b||b.disabled)return;pg+=b.id=="pn"?1:-1;mrender(1);el("mn").scrollIntoView({behavior:"smooth",block:"center"})};
el("mc").onclick=mrender;el("mq").onkeydown=e=>{if(e.key=="Enter")mrender()};
el("f").onsubmit=async e=>{e.preventDefault();const f=e.target;el("fo").textContent="Mengirim...";
const{error}=await supabase.from("dmi_pesan").insert({nama:el("fn").value,email:el("fe").value,isi:el("fm").value});
el("fo").textContent=error?"Pesan gagal terkirim. Coba lagi.":"Terima kasih, pesan Anda sudah terkirim.";if(!error)f.reset()};
/* modal */
const md=el("md"),op=h=>{el("mb").innerHTML=h;md.classList.add("on")},cl=()=>md.classList.remove("on");
md.onclick=e=>{if(e.target==md)cl()};on(window,"keydown",e=>{if(e.key=="Escape"){cl();closeRd()}});
el("sb").onclick=()=>{op('<h3>Cari masjid</h3><input id="sq" placeholder="Nama masjid" autofocus><button class="btn" id="sg">Cari</button>');const run=()=>{el("mq").value=el("sq").value;cl();location.hash="datamasjid";mrender()};el("sg").onclick=run;el("sq").onkeydown=e=>{if(e.key=="Enter")run()}};
el("lgn").onclick=()=>{op('<h3>Masuk pengurus</h3><input id="le" placeholder="Email" type="email"><input id="lp" placeholder="Kata sandi" type="password"><button class="btn" id="lo">Masuk</button><p class="ok" id="lm"></p>');
el("lo").onclick=async()=>{el("lm").textContent="Memeriksa...";const{error}=await supabase.auth.signInWithPassword({email:el("le").value.trim(),password:el("lp").value});
if(error)el("lm").textContent="Email atau kata sandi salah, atau akun belum aktif.";else window.location.href="/dashboard"}};
/* ============ GANTI LATAR: putih (awal) <-> hijau, tersimpan di browser ============ */
let tema="putih";
try{tema=localStorage.getItem("dmi-tema")=="hijau"?"hijau":"putih"}catch(e){}
function setTema(t){tema=t;document.documentElement.dataset.theme=t;try{localStorage.setItem("dmi-tema",t)}catch(e){}el("th").title=t=="putih"?"Ganti ke latar hijau":"Ganti ke latar putih"}
el("th").onclick=()=>setTema(tema=="putih"?"hijau":"putih");
setTema(tema);
/* navigasi */
const closeNav=()=>{el("menu").classList.remove("open");el("bg").firstElementChild.textContent="menu";document.body.style.overflow="";document.querySelectorAll(".dd.open").forEach(x=>{x.classList.remove("open");x.firstElementChild.setAttribute("aria-expanded","false")})};
el("bg").onclick=()=>{const o=el("menu").classList.toggle("open");el("bg").firstElementChild.textContent=o?"close":"menu";document.body.style.overflow=o?"hidden":""};
document.querySelectorAll(".dt").forEach(b=>b.onclick=e=>{e.stopPropagation();const d=b.parentNode,o=!d.classList.contains("open");document.querySelectorAll(".dd.open").forEach(x=>{x.classList.remove("open");x.firstElementChild.setAttribute("aria-expanded","false")});if(o){d.classList.add("open");b.setAttribute("aria-expanded","true")}});
on(document,"click",e=>{if(!e.target.closest(".dd"))document.querySelectorAll(".dd.open").forEach(x=>x.classList.remove("open"))});
document.querySelectorAll("#menu a").forEach(a=>a.addEventListener("click",closeNav));
const dsr=v=>{el("mq").value=v;closeNav();location.hash="datamasjid";mrender()};
el("msg").onclick=()=>dsr(el("msq").value);el("msq").onkeydown=e=>{if(e.key=="Enter")dsr(el("msq").value)};
el("lgn2").onclick=()=>{closeNav();el("lgn").click()};
const ids=["beranda","berita","khutbah","tentang","program","pengurus","salat","galeri","regulasi","datamasjid","kontak"];
function route(){let h=location.hash.slice(1);if(!ids.includes(h))h="beranda";ids.forEach(i=>el(i).classList.toggle("on",i==h));document.querySelectorAll("#menu a").forEach(a=>a.classList.toggle("act",a.hash=="#"+h));closeNav();document.querySelectorAll(".dd").forEach(d=>d.classList.toggle("act",!!d.querySelector("a.act")));cl();closeRd();scrollTo(0,0)}
on(window,"scroll",()=>{const y=scrollY,h=document.documentElement.scrollHeight-innerHeight;el("pb").style.transform=`scaleX(${h>0?y/h:0})`;el("hd").classList.toggle("sc",y>10);el("up").classList.toggle("on",y>600)},{passive:true});el("up").onclick=()=>scrollTo({top:0});
const io=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){e.target.classList.add("in");io.unobserve(e.target)}}),{threshold:.12});
function ob(){document.querySelectorAll(".rv:not(.in)").forEach(e=>io.observe(e))}
const io2=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){const el=e.target,n=+el.dataset.n;let c=0;const st=Math.ceil(n/40),iv=setInterval(()=>{c=Math.min(n,c+st);el.textContent=c.toLocaleString("id-ID")+"+";if(c>=n)clearInterval(iv)},35);io2.unobserve(el)}}),{threshold:.5});
document.querySelectorAll("[data-n]").forEach(e=>io2.observe(e));
/* ============ JADWAL SALAT ============ */
const P=[["Aceh",5.55,95.32,7],["Sumatera Utara",3.59,98.67,7],["Sumatera Barat",-0.95,100.35,7],["Riau",0.51,101.45,7],["Kepulauan Riau",1.05,104.03,7],["Jambi",-1.61,103.61,7],["Sumatera Selatan",-2.98,104.76,7],["Bengkulu",-3.8,102.26,7],["Lampung",-5.45,105.27,7],["Kep. Bangka Belitung",-2.13,106.11,7],["DKI Jakarta",-6.21,106.85,7],["Banten",-6.12,106.15,7],["Jawa Barat",-6.91,107.61,7],["Jawa Tengah",-6.97,110.42,7],["DI Yogyakarta",-7.8,110.36,7],["Jawa Timur",-7.25,112.75,7],["Kalimantan Barat",-0.03,109.33,7],["Kalimantan Timur",-0.5,117.15,8],["Sulawesi Selatan",-5.15,119.43,8],["Bali",-8.65,115.22,8],["Nusa Tenggara Barat",-8.58,116.12,8],["Nusa Tenggara Timur",-10.18,123.6,8],["Maluku",-3.7,128.18,9],["Papua",-2.53,140.72,9]];
const sel=el("prov");P.forEach((p,i)=>sel.add(new Option(p[0],i)));[...new Set(ALL.map(m=>m[2]))].filter(Boolean).sort().forEach(k=>el("mp").add(new Option(k,k)));sel.value=4;el("mp").onchange=mrender;
const hm=h=>{let m=Math.round((((h%24)+24)%24)*60);return pad(Math.floor(m/60)%24)+":"+pad(m%60)};
function calc(y,mo,d,lat,lng,tz){const D=Date.UTC(y,mo,d,12)/864e5+2440587.5-2451545,g=(357.529+.98560028*D)*R,q=280.459+.98564736*D;
const L=(q+1.915*Math.sin(g)+.02*Math.sin(2*g))*R,e=(23.439-4e-7*D)*R,RA=Math.atan2(Math.cos(e)*Math.sin(L),Math.cos(L))/R/15,dc=Math.asin(Math.sin(e)*Math.sin(L)),eq=((q/15-RA+12)%24+24)%24-12;
const noon=12+tz-lng/15-eq,la=lat*R,k=2/60,T=a=>Math.acos((Math.sin(a*R)-Math.sin(la)*Math.sin(dc))/(Math.cos(la)*Math.cos(dc)))/R/15,asrA=Math.atan(1/(1+Math.tan(Math.abs(la-dc))))/R;
return[["Imsak","bedtime",noon-T(-20)-10/60+k],["Subuh","wb_twilight",noon-T(-20)+k],["Terbit","wb_sunny",noon-T(-.833)-k],["Dzuhur","light_mode",noon+k],["Ashar","partly_cloudy_day",noon+T(asrA)+k],["Maghrib","brightness_6",noon+T(-.833)+k],["Isya","dark_mode",noon+T(-18)+k]]}
let pk="",TT=[];
function render(){const p=P[sel.value],tz=p[3],now=new Date(Date.now()+tz*36e5),y=now.getUTCFullYear(),mo=now.getUTCMonth(),d=now.getUTCDate(),cur=now.getUTCHours()+now.getUTCMinutes()/60+now.getUTCSeconds()/3600,key=sel.value+"-"+d;
if(key!=pk){pk=key;TT=calc(y,mo,d,p[1],p[2],tz);el("pt").innerHTML=TT.map((x,i)=>`<div class="pc" style="--i:${i}"><span class="ms">${x[1]}</span><small>${x[0]}</small><strong>${hm(x[2])}</strong></div>`).join("")}
const pr=TT.filter(x=>x[0]!="Imsak"&&x[0]!="Terbit"),i=pr.findIndex(x=>x[2]>cur);let tgt,nm,prev;
if(i<0){tgt=calc(y,mo,d+1,p[1],p[2],tz)[1][2]+24;nm="Subuh";prev=pr[pr.length-1][2]}else{tgt=pr[i][2];nm=pr[i][0];prev=i?pr[i-1][2]:pr[pr.length-1][2]-24}
document.querySelectorAll(".pc").forEach((c,k)=>{c.classList.toggle("on",TT[k][0]==nm);c.classList.toggle("past",TT[k][2]<cur&&TT[k][0]!=nm)});
const t=n=>TT.find(x=>x[0]==n)[2],ph=cur<t("Subuh")?"malam":cur<t("Terbit")?"subuh":cur<t("Ashar")?"siang":cur<t("Maghrib")?"sore":"malam";
if(el("sk").dataset.p!=ph)el("sk").dataset.p=ph;
el("rf").style.strokeDashoffset=326.7*(1-Math.min(1,Math.max(0,(cur-prev)/(tgt-prev))));
const s=Math.max(0,Math.round((tgt-cur)*3600)),cd=pad(Math.floor(s/3600))+":"+pad(Math.floor(s%3600/60))+":"+pad(s%60);
el("nn").textContent=el("nn2").textContent=nm;el("cd").textContent=el("cd2").textContent=cd}

function clock(){const tz=P[sel.value][3],now=new Date(Date.now()+tz*36e5),o={timeZone:"UTC"},tt=pad(now.getUTCHours())+":"+pad(now.getUTCMinutes())+":"+pad(now.getUTCSeconds()),dd=new Intl.DateTimeFormat("id-ID",{...o,weekday:"long",day:"numeric",month:"long",year:"numeric"}).format(now);
el("tm").textContent=el("tm2").textContent=tt;el("dt").textContent=el("dt2").textContent=dd;
try{el("hj").textContent=el("hj2").textContent=new Intl.DateTimeFormat("id-ID-u-ca-islamic-umalqura",{...o,day:"numeric",month:"long",year:"numeric"}).format(now)}catch(e){}render()}
sel.onchange=clock;el("yr").textContent=new Date().getFullYear();clock();setInterval(clock,1000);
mrender();news();kh();dok();on(window,"hashchange",route);route();ob();

  }
</script>

<svelte:head>
  <title>DMI Kepri – Dewan Masjid Indonesia Provinsi Kepulauan Riau</title>
  <link rel="icon" href="/logo.png">
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&family=Oswald:wght@500;600&family=Amiri:wght@400;700&family=Material+Symbols+Rounded:opsz,wght,FILL,GRAD@24,400,1,0&display=swap" rel="stylesheet">
</svelte:head>

{#if status}<div class="muat" role="status">{status}</div>{/if}

<div id="pb"></div>
<header class="hd" id="hd"><div class="wrap nv">
<a class="lg" href="#beranda"><img class="lgi" src="/logo.png" alt="Logo DMI" onerror={e => { e.currentTarget.style.display = 'none'; e.currentTarget.nextElementSibling.style.display = 'block'; }}><svg style="display:none" viewBox="0 0 100 100"><circle cx="50" cy="50" r="46" fill="#fff" stroke="#0f6b38" stroke-width="7"/><circle cx="50" cy="50" r="36" fill="none" stroke="#3fbf72" stroke-width="4"/><path d="M30 62h40v-8H30zM34 54c0-10 7-14 16-14s16 4 16 14z" fill="#3fbf72" stroke="#222" stroke-width="2"/></svg><div><b>DMI KEPRI</b><small>Provinsi Kepulauan Riau</small></div></a>
<nav><ul class="m" id="menu"><li class="mo"><div class="smm" id="socm"></div></li><li class="mo"><div class="msr"><input id="msq" placeholder="Cari masjid" aria-label="Cari masjid"><button id="msg" aria-label="Cari"><span class="ms">search</span></button></div></li><li class="dd"><button class="dt" aria-expanded="false">Berita DMI<span class="ms">expand_more</span></button><ul class="sub"><li><a href="#berita">Semua Berita</a></li><li><a href="#khutbah">Khutbah</a></li><li><a href="#galeri">Galeri Kegiatan</a></li></ul></li><li class="dd"><button class="dt" aria-expanded="false">Tentang Kami<span class="ms">expand_more</span></button><ul class="sub"><li><a href="#tentang">Profil, Visi dan Misi</a></li><li><a href="#pengurus">Struktur Pengurus</a></li><li><a href="#kontak">Hubungi Kami</a></li></ul></li><li class="dd"><button class="dt" aria-expanded="false">Program<span class="ms">expand_more</span></button><ul class="sub"><li><a href="#program">Program Unggulan</a></li><li><a href="#datamasjid">Pendataan Masjid</a></li></ul></li><li class="dd"><button class="dt" aria-expanded="false">Informasi<span class="ms">expand_more</span></button><ul class="sub"><li><a href="#salat">Jadwal Salat</a></li><li><a href="#regulasi">Regulasi</a></li><li><a href="#kontak">Kontak</a></li></ul></li><li><a href="#datamasjid">Data Masjid</a></li><li class="pgl"><a href="#pengurus"><img src="/logo.png" alt="" onerror={e => e.currentTarget.remove()}>Pengurus</a></li><li class="mo"><button class="btn" id="lgn2" style="width:100%">Login</button></li></ul></nav>
<button class="ib" id="sb" aria-label="Cari masjid"><span class="ms">search</span></button><button class="ib" id="th" aria-label="Ganti latar putih atau hijau"><span class="ms">contrast</span></button><button class="btn" id="lgn">Masuk</button>
<button class="ib bg" id="bg" aria-label="Menu"><span class="ms">menu</span></button></div></header>

<main>
<section id="beranda"><div class="sl" id="sl"><div id="sds"></div>
<button class="ib ar p" id="pv" aria-label="Sebelumnya"><span class="ms">chevron_left</span></button><button class="ib ar n" id="nx" aria-label="Berikutnya"><span class="ms">chevron_right</span></button><div class="dots" id="dots"></div></div>
<div class="wrap strip"><div class="cl rv"><div><div class="tm" id="tm">--:--:--</div><div id="dt" style="font-weight:500"></div><div class="hij" id="hj"></div></div><div class="nx">Menuju salat <span id="nn">—</span><b id="cd">--:--:--</b></div><a class="btn" href="#salat">Jadwal Salat</a></div></div>
<div class="wrap" style="padding-top:70px;padding-bottom:70px"><div class="hh rv"><h2>Berita Terbaru</h2></div><div class="grid g3" id="hn"></div><p style="text-align:center;margin-top:26px"><a class="btn" href="#berita">Lihat semua berita</a></p></div></section>

<section class="sec" id="berita"><div class="wrap"><div class="hh rv"><h2>Berita DMI</h2><p>Kabar terbaru kegiatan dan tausiah dari Dewan Masjid Indonesia Kepri.</p></div><div class="rt"><div class="chips" id="chips"></div><input id="nq" placeholder="Cari berita" aria-label="Cari berita"></div><div class="grid g3" id="news"></div></div></section>

<section class="sec alt" id="khutbah"><div class="wrap narrow"><div class="hh rv"><h2>Khutbah</h2><p>Naskah khutbah Jumat dan hari besar Islam untuk khatib dan jamaah.</p></div>
<div class="rt"><div class="chips" id="kchips"></div><input id="kq" placeholder="Cari khutbah" aria-label="Cari khutbah"></div><div class="dl" id="kl"></div><p class="hint">*Klik kartu untuk membaca naskah lengkap.</p></div></section>

<section class="sec alt" id="tentang"><div class="wrap narrow"><div class="hh rv"><h2>Tentang DMI</h2></div>
<p class="mut rv" style="margin-bottom:22px;text-align:center">Dewan Masjid Indonesia (DMI) berdiri pada 22 Juni 1972 di Jakarta untuk membina dan memakmurkan masjid di seluruh Indonesia. PW DMI Kepri membawahi DMI kabupaten/kota dan kecamatan se-Kepri. Ketua PW terpilih saat ini adalah H. Iman Setiawan, hasil Musyawarah Wilayah V.</p>
<div class="two"><div class="box rv"><h3>Visi</h3><p class="mut">Terwujudnya masjid sebagai pusat ibadah, pembinaan umat, dan pemberdayaan masyarakat yang makmur, mandiri, dan rahmatan lil ’alamin.</p></div>
<div class="box rv" style="--d:.1s"><h3>Misi</h3><ol><li>Meningkatkan tata kelola dan kemakmuran masjid.</li><li>Membina imam, khatib, dan remaja masjid.</li><li>Memberdayakan ekonomi umat berbasis masjid.</li><li>Memperkuat ukhuwah dan sinergi dengan pemerintah.</li></ol></div></div>
<div class="grid" style="margin-top:20px"><div class="card rv"><h3>Idarah</h3><p>Manajemen masjid: organisasi, administrasi, keuangan, dan tata kelola transparan.</p></div><div class="card rv" style="--d:.1s"><h3>Imarah</h3><p>Memakmurkan masjid lewat ibadah, pengajian, pendidikan, dan dakwah.</p></div><div class="card rv" style="--d:.2s"><h3>Ri’ayah</h3><p>Pemeliharaan fisik: kebersihan, kenyamanan, keamanan, dan fasilitas.</p></div></div>
<div class="stats rv"><div><b data-n="7">0</b>Kab/Kota</div><div><b data-n="850">0</b>Masjid Binaan</div><div><b data-n="1200">0</b>Imam &amp; Khatib</div><div><b data-n="45">0</b>Program/Tahun</div></div><p class="hint">*Angka perkiraan, ganti dengan data resmi.</p></div></section>

<section class="sec" id="program"><div class="wrap"><div class="hh rv"><h2>Program Unggulan</h2></div><div class="grid" id="prg"></div></div></section>

<section class="sec alt" id="pengurus"><div class="wrap"><div class="hh"><h2>Struktur Pimpinan Wilayah</h2><p>Susunan pimpinan DMI Provinsi Kepulauan Riau hasil Musyawarah Wilayah V.</p></div><div class="org" id="org"></div>
<div class="hh" style="margin-top:80px"><h2>Susunan Lengkap Pengurus</h2><p>Periode 2021–2026. Klik tiap bagian untuk melihat nama pengurus.</p></div>
<input id="pq" placeholder="Cari nama atau jabatan pengurus" aria-label="Cari pengurus" style="max-width:520px;display:block;margin:0 auto 22px"><div class="pa" id="pa"></div><p class="hint">Sumber: susunan pengurus dan personalia PW DMI Kepri periode 2021–2026.</p></div></section>

<section class="sec" id="salat"><div class="wrap narrow"><div class="hh"><h2>Jadwal Salat</h2><p>Dihitung otomatis sesuai lokasi dan zona waktu.</p></div>
<div class="sk" id="sk" data-p="siang"><div class="gl"></div><svg class="mq" viewBox="0 0 1000 150" preserveAspectRatio="xMidYMax slice" aria-hidden="true"><g class="s"><rect x="0" y="136" width="1000" height="14"/><rect x="270" y="110" width="460" height="40"/><rect x="360" y="104" width="280" height="46"/><path d="M290 110C290 90 312 80 330 80C348 80 370 90 370 110Z"/><path d="M630 110C630 90 652 80 670 80C688 80 710 90 710 110Z"/><path d="M360 104C360 56 420 34 500 34C580 34 640 56 640 104Z"/><rect x="498.5" y="16" width="3" height="18"/><path d="M500 3a8 8 0 1 0 8 8a6.2 6.2 0 1 1-8-8z"/><rect x="210" y="44" width="26" height="106"/><rect x="203" y="70" width="40" height="6" rx="2"/><path d="M207 44Q223 14 239 44Z"/><rect x="222" y="8" width="2" height="12"/><rect x="764" y="44" width="26" height="106"/><rect x="757" y="70" width="40" height="6" rx="2"/><path d="M761 44Q777 14 793 44Z"/><rect x="776" y="8" width="2" height="12"/></g><g class="w"><path d="M380 150v-30a10 10 0 0 1 20 0v30z"/><path d="M435 150v-30a10 10 0 0 1 20 0v30z"/><path d="M490 150v-30a10 10 0 0 1 20 0v30z"/><path d="M545 150v-30a10 10 0 0 1 20 0v30z"/><path d="M600 150v-30a10 10 0 0 1 20 0v30z"/><rect x="219" y="92" width="8" height="16" rx="4"/><rect x="773" y="92" width="8" height="16" rx="4"/></g></svg>
<div><select id="prov" aria-label="Pilih provinsi"></select><div class="big" id="tm2">--:--:--</div><div id="dt2" style="font-weight:500"></div><div class="hij" id="hj2"></div></div>
<div class="ring"><svg viewBox="0 0 120 120"><circle class="rb" cx="60" cy="60" r="52"/><circle class="rf" id="rf" cx="60" cy="60" r="52"/></svg><div class="rc"><small>Menuju salat</small><b id="nn2">—</b><strong id="cd2">--:--:--</strong></div></div></div>
<div class="pt" id="pt"></div><p class="hint">Perhitungan astronomis (Subuh 20°, Isya 18°, Asar mazhab Syafi’i) untuk ibu kota provinsi. Jadwal resmi: Kementerian Agama RI.</p></div></section>

<section class="sec alt" id="galeri"><div class="wrap"><div class="hh rv"><h2>Galeri Kegiatan</h2><p>Dokumentasi kegiatan DMI Kepri. Arahkan kursor untuk menjeda, klik foto untuk memperbesar.</p></div><div class="gal rv" id="gal"></div></div></section>

<section class="sec" id="regulasi"><div class="wrap narrow"><div class="hh rv"><h2>Regulasi</h2><p>Arsip peraturan, laporan, dan surat resmi PW DMI Kepri.</p></div>
<div class="rt"><div class="chips" id="dchips"></div><input id="dq" placeholder="Cari dokumen" aria-label="Cari dokumen"></div>
<div class="dl" id="dl"></div></div></section>

<section class="sec alt" id="datamasjid"><div class="wrap narrow"><div class="hh"><h2>Data Masjid</h2></div>
<div class="filter"><select id="mp" aria-label="Kabupaten/kota"><option value="">Semua kabupaten/kota</option></select><input id="mq" placeholder="Cari nama masjid (min. 3 huruf)"><button class="btn" id="mc">Cari</button></div>
<p class="mut" id="mn" style="margin-top:16px;font-size:13px"></p><div class="tw"><table><thead><tr><th>No</th><th>Nama Masjid</th><th>Keterangan</th><th>Wilayah</th><th>Peta</th></tr></thead><tbody id="mt"></tbody></table></div><div class="pgn" id="pgn"></div></div></section>

<section class="sec" id="kontak"><div class="wrap"><div class="hh rv"><h2>Hubungi Kami</h2><p>Ikuti kegiatan kami di media sosial atau datang langsung ke sekretariat.</p></div>
<div class="soc rv" id="soc"></div>
<div class="ct">
<div class="col"><div class="box"><p><b>Sekretariat PW DMI Provinsi Kepulauan Riau</b><br><span class="mut">Masjid Agung Batam, Batam Center, Kota Batam, Kepulauan Riau</span></p><p class="mut" style="margin-top:10px" id="ki"></p></div>
<form id="f"><input id="fn" placeholder="Nama lengkap" required><input id="fe" type="email" placeholder="Email" required><textarea id="fm" rows="4" placeholder="Tulis pesan Anda" required></textarea><button class="btn">Kirim pesan</button><p class="ok" id="fo"></p></form></div>
<div class="mapbox"><iframe id="mapf" title="Peta lokasi Masjid Agung Batam" loading="lazy" referrerpolicy="no-referrer-when-downgrade" allowfullscreen src="https://www.google.com/maps?q=Masjid+Agung+Batam&amp;hl=id&amp;z=16&amp;output=embed"></iframe>
<div class="mapbar"><p><b>Masjid Agung Batam</b>Batam Center, Kota Batam</p><div><a class="btn sm" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&amp;query=Masjid+Agung+Batam"><span class="ms">location_on</span>Buka peta</a><a class="btn sm gd" target="_blank" rel="noopener" href="https://www.google.com/maps/dir/?api=1&amp;destination=Masjid+Agung+Batam"><span class="ms">directions</span>Rute</a></div></div></div>
</div></div></section>
</main>
<footer><b>Dewan Masjid Indonesia</b> · Pimpinan Wilayah Provinsi Kepulauan Riau<div class="fs" id="fs"></div>© <span id="yr"></span> DMI Kepri. Memakmurkan Masjid, Menyatukan Umat.</footer>
<button class="ib up" id="up" aria-label="Ke atas"><span class="ms">keyboard_arrow_up</span></button>
<div class="md" id="md"><div id="mb"></div></div>

<div class="rd" id="rd"><div class="rtb"><button class="btn sm" id="rdc"><span class="ms">arrow_back</span>Kembali</button><span style="flex:1"></span><button class="ib" id="fa1" aria-label="Perkecil huruf">A−</button><button class="ib" id="fa2" aria-label="Perbesar huruf">A+</button></div><div id="rdb"></div></div>

<style>
:global {

/* Hanya dua warna: hijau dan putih. Latar putih (awal) atau hijau lewat tombol di navbar. Ubah warna di sini. */
:root{--gold:#3fbf72;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
:root,:root[data-theme="putih"]{--bg:#ffffff;--card:#ffffff;--ink:#14281d;--mut:#5a6b61;--g:#0f6b38;--gt:#0f6b38;--gd:#0b3d22;--g2:#16a05f;--line:#dcebe1;--soft:#f1f8f3;--ov:11,61,34}
:root[data-theme="hijau"]{--bg:#0a2f1b;--card:#0f4025;--ink:#ecf8f0;--mut:#a9cdb7;--g:#1f8f4e;--gt:#5fd48c;--gd:#06210f;--g2:#16a05f;--line:#1d5a36;--soft:#0d3820;--ov:6,33,15}
*{box-sizing:border-box;margin:0;min-width:0}html{scroll-behavior:smooth;overflow-x:hidden}
body{font-family:Poppins,system-ui,sans-serif;background:var(--bg);color:var(--ink);line-height:1.65;font-size:15px;overflow-x:hidden;max-width:100vw}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:var(--card);z-index:60}
img{max-width:100%}a{color:inherit;text-decoration:none;cursor:pointer}ul{list-style:none;padding:0}button{font:inherit;cursor:pointer}
:focus-visible{outline:3px solid var(--gold);outline-offset:2px}
.ms{font-family:'Material Symbols Rounded';font-weight:400;font-style:normal;display:inline-block;width:1em;height:1em;overflow:hidden;white-space:nowrap;line-height:1;font-size:22px;font-feature-settings:'liga';vertical-align:middle}
.wrap{max-width:1180px;margin:auto;padding:0 20px}
#pb{position:fixed;top:env(safe-area-inset-top,0px);left:0;height:3px;width:100%;background:var(--gold);transform:scaleX(0);transform-origin:left;z-index:70}
.hd{position:sticky;top:env(safe-area-inset-top,0px);z-index:50;background:var(--card);border-bottom:2px solid var(--gold);transition:box-shadow .3s}.hd.sc{box-shadow:0 8px 26px rgba(15,107,56,.16)}
.nv{display:flex;align-items:center;height:72px;gap:8px}
.lg{display:flex;align-items:center;gap:10px;margin-right:auto}.lg svg,.lgi{width:46px;height:46px;object-fit:contain}.lg b{font:600 20px/1 Oswald;color:var(--gt);display:block}.lg small{font-size:11px;color:var(--mut)}
.m{display:flex;gap:2px;align-items:center}.m a,.dt{display:flex;align-items:center;gap:4px;width:100%;text-align:left;padding:8px 11px;border-radius:10px;font:500 14px Poppins,system-ui,sans-serif;background:none;border:0;color:var(--ink)}
.m a:hover,.m a.act,.dt:hover,.dd.open>.dt,.dd.act>.dt{background:var(--soft);color:var(--gt)}
.dt .ms{font-size:20px;transition:transform .25s}.dd.open>.dt .ms{transform:rotate(180deg)}
.dd{position:relative}
.sub{display:none;position:absolute;top:100%;left:0;min-width:230px;background:var(--card);border:1px solid var(--line);border-top:3px solid var(--gold);border-radius:14px;box-shadow:0 18px 36px rgba(0,0,0,.18);padding:8px;z-index:70;animation:pop .2s}
.dd.open>.sub{display:block}
@media(hover:hover) and (min-width:1141px){.dd:hover>.sub{display:block}.dd:hover>.dt{background:var(--soft);color:var(--gt)}.dd:hover>.dt .ms{transform:rotate(180deg)}}
.sub a{padding:10px 12px;font-size:13.5px;white-space:nowrap}
.pgl img{width:22px;height:22px;object-fit:contain}
.mo{display:none}
.ib{width:42px;height:42px;flex:none;border-radius:12px;border:0;background:var(--soft);color:var(--gt);display:grid;place-items:center}
.btn{display:inline-flex;gap:8px;align-items:center;justify-content:center;background:var(--g);color:#fff;padding:12px 22px;border-radius:12px;font-weight:600;border:0;transition:transform .2s,box-shadow .2s}.btn:hover{transform:translateY(-2px);box-shadow:0 8px 18px rgba(15,107,56,.35)}.btn.gd{background:#fff;color:#0f6b38;border:2px solid #fff}.btn:disabled{opacity:.4;cursor:default;transform:none;box-shadow:none}.btn.sm{padding:9px 16px;font-size:13px}
.bg{display:none}
/* banner */
.sl{position:relative;height:clamp(400px,46vw,520px);overflow:hidden;background:var(--gd);box-shadow:0 22px 40px -20px rgba(15,107,56,.6)}
.sl::after{content:"";position:absolute;left:0;right:0;bottom:0;height:120px;background:linear-gradient(transparent,rgba(var(--ov),.7));pointer-events:none;z-index:2}
.sd{position:absolute;inset:0;display:flex;align-items:center;color:#fff;opacity:0;visibility:hidden;transition:opacity .9s,visibility .9s;background-image:linear-gradient(90deg,rgba(var(--ov),.94),rgba(var(--ov),.62) 52%,rgba(var(--ov),.12)),var(--im),linear-gradient(120deg,var(--gd),#16a05f);background-size:cover;background-position:center 20%}
.sd::before{content:"";position:absolute;inset:0;background:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='64' height='64'%3E%3Cg fill='none' stroke='white' stroke-width='1'%3E%3Crect x='16' y='16' width='32' height='32'/%3E%3Crect x='16' y='16' width='32' height='32' transform='rotate(45 32 32)'/%3E%3C/g%3E%3C/svg%3E");opacity:.09;pointer-events:none}
.sd.on{opacity:1;visibility:visible}.sd .wrap{width:100%;position:relative}.sd .tx{max-width:640px}
.tg{display:inline-block;background:#fff;color:#0f6b38;font-weight:600;font-size:12px;padding:4px 14px;border-radius:20px;margin-bottom:14px}
.sd h2{font:600 clamp(28px,5vw,54px)/1.15 Oswald;color:#fff;text-shadow:0 2px 16px rgba(0,0,0,.3);margin-bottom:12px}.sd p{color:#fff;opacity:.92;margin-bottom:22px;max-width:520px}
.sd .tx>*{opacity:0;transform:translateY(22px);transition:.7s}.sd.on .tx>*{opacity:1;transform:none}.sd.on .tx>:nth-child(2){transition-delay:.15s}.sd.on .tx>:nth-child(3){transition-delay:.3s}.sd.on .tx>:nth-child(4){transition-delay:.45s}
.ar{position:absolute;top:50%;transform:translateY(-50%);z-index:3;background:rgba(255,255,255,.18);color:#fff;backdrop-filter:blur(4px);border:1px solid rgba(255,255,255,.35)}.ar.p{left:14px}.ar.n{right:14px}
.dots{position:absolute;bottom:78px;left:0;right:0;display:flex;justify-content:center;gap:8px;z-index:3}.dots button{width:10px;height:10px;border-radius:10px;border:0;background:rgba(255,255,255,.5);transition:.3s}.dots button.on{width:32px;background:#fff}
.strip{position:relative;z-index:4;margin-top:-62px}
.cl{display:grid;grid-template-columns:auto 1fr auto;gap:26px;align-items:center;background:var(--card);border:1px solid var(--line);border-radius:22px;padding:22px 28px;border-top:4px solid var(--g);box-shadow:0 14px 40px rgba(15,107,56,.18)}
.tm{font:600 46px/1 Oswald;color:var(--gt);font-variant-numeric:tabular-nums}.hij{color:var(--mut);font-size:13px}
.nx{border-left:3px solid var(--gold);padding-left:20px;font-size:13px;color:var(--mut)}.nx b{display:block;font:600 30px/1.2 Oswald;color:var(--ink);font-variant-numeric:tabular-nums}
.sec{padding:76px 0}.sec.alt{background:var(--soft)}
.hh{text-align:center;margin-bottom:38px}.hh h2{font:600 clamp(26px,4vw,40px)/1.2 Oswald;color:var(--gt);display:inline-block;border-bottom:4px solid var(--gold);padding-bottom:6px}.hh p{color:var(--mut);margin:12px auto 0;max-width:560px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,230px),1fr));gap:18px}.g3{grid-template-columns:repeat(auto-fit,minmax(min(100%,290px),1fr))}
.card{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:22px;transition:.25s}.card:hover{border-color:var(--gold);transform:translateY(-4px);box-shadow:0 14px 28px rgba(15,107,56,.16)}
.ic{width:48px;height:48px;border-radius:14px;background:var(--g);color:#fff;display:grid;place-items:center;margin-bottom:12px}
.card h3{font-size:16px;margin-bottom:4px}.card p,.mut{color:var(--mut);font-size:14px}
.chips{display:flex;gap:8px;justify-content:center;flex-wrap:wrap;margin-bottom:26px}.chips button{border:1px solid var(--line);background:var(--card);color:var(--ink);padding:8px 18px;border-radius:30px;font-weight:500}.chips button.on{background:var(--g);color:#fff;border-color:var(--gt)}
.nc{background:var(--card);border:1px solid var(--line);border-radius:20px;overflow:hidden;transition:.25s;cursor:pointer}.nc:hover{transform:translateY(-5px);box-shadow:0 14px 30px rgba(0,0,0,.12)}
.nh{position:relative;height:180px;display:flex;align-items:flex-end;padding:14px 18px;background:linear-gradient(135deg,var(--gd),var(--g2))}.nh img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;object-position:top}.nh em{position:relative;font-style:normal;background:var(--gold);color:#12302a;font-weight:600;font-size:12px;padding:3px 12px;border-radius:20px}
.nb{padding:18px 20px 22px}.nb small{color:var(--gt);font-weight:600}.nb h3{font:600 20px/1.35 Oswald;margin:4px 0 8px}.nb p{color:var(--mut);font-size:14px;display:-webkit-box;-webkit-line-clamp:3;-webkit-box-orient:vertical;overflow:hidden}.nb::after{content:"Baca selengkapnya";display:block;margin-top:10px;color:var(--gt);font-weight:600;font-size:13px}
.two{display:grid;grid-template-columns:1fr 1fr;gap:20px}.box{background:var(--card);border:1px solid var(--line);border-left:5px solid var(--gold);border-radius:16px;padding:22px}.box h3{margin-bottom:6px}.box ol{padding-left:20px;color:var(--mut)}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,130px),1fr));gap:14px;margin-top:24px;text-align:center}.stats b{display:block;font:600 40px/1.2 Oswald;color:var(--gt)}
.hint{font-size:12px;color:var(--mut);text-align:center;margin-top:14px}.narrow{max-width:900px;margin:auto}
select,input,textarea{padding:13px 16px;border-radius:12px;border:1px solid var(--line);background:var(--card);color:var(--ink);font:inherit;font-size:14px;width:100%}
/* jadwal salat */
.sk{position:relative;overflow:hidden;border-radius:28px;color:#fff;padding:34px 34px 170px;display:grid;grid-template-columns:1fr auto;gap:28px;align-items:center;background:var(--sky);box-shadow:0 20px 50px rgba(0,0,0,.2)}
.sk[data-p=subuh]{--sky:linear-gradient(160deg,#0b3d22,#3fbf72);--sil:#06210f;--win:#eafff1;--gl:rgba(180,255,210,.5)}.sk[data-p=siang]{--sky:linear-gradient(160deg,#0f6b38,#8be0aa);--sil:#0b3d22;--win:#ffffff;--gl:rgba(255,255,255,.4)}.sk[data-p=sore]{--sky:linear-gradient(160deg,#0b3d22,#2f9e5f);--sil:#06210f;--win:#eafff1;--gl:rgba(150,240,190,.45)}.sk[data-p=malam]{--sky:linear-gradient(160deg,#04180c,#0f4a2a);--sil:#020c06;--win:#eafff1;--gl:rgba(63,191,114,.3)}
.sk::before{content:"";position:absolute;inset:0;opacity:0;transition:opacity 1s;background-image:radial-gradient(2px 2px at 20% 30%,#fff,transparent),radial-gradient(2px 2px at 70% 20%,#fff,transparent),radial-gradient(1.5px 1.5px at 40% 75%,#fff,transparent),radial-gradient(2px 2px at 85% 60%,#fff,transparent),radial-gradient(1.5px 1.5px at 10% 85%,#fff,transparent),radial-gradient(1.5px 1.5px at 55% 10%,#fff,transparent)}
.sk[data-p=malam]::before,.sk[data-p=subuh]::before{opacity:1;animation:tw 3s ease-in-out infinite alternate}@keyframes -global-tw{from{opacity:.35}}
.gl{position:absolute;left:50%;bottom:-70px;width:min(780px,130%);height:300px;transform:translateX(-50%);background:radial-gradient(closest-side,var(--gl),transparent);pointer-events:none}
.sk>.gl{position:absolute}.sk>.mq{position:absolute;left:0;right:0;bottom:0;width:100%;height:150px;pointer-events:none}
.mq .s{fill:var(--sil);transition:fill 1s}.mq .w{fill:var(--win);transition:fill 1s;filter:drop-shadow(0 0 4px var(--win))}
.sk>*{position:relative}.sk select{background:rgba(255,255,255,.16);color:#fff;border-color:rgba(255,255,255,.35);max-width:260px}.sk option{color:#111}
.big{font:600 clamp(44px,8vw,72px)/1.05 Oswald;font-variant-numeric:tabular-nums;margin-top:14px}.sk .hij{color:#d9f5e3}
.ring{position:relative;width:200px;height:200px}.ring svg{width:100%;transform:rotate(-90deg)}.rb{fill:none;stroke:rgba(255,255,255,.22);stroke-width:8}.rf{fill:none;stroke:var(--gold);stroke-width:8;stroke-linecap:round;stroke-dasharray:326.7;stroke-dashoffset:326.7;transition:stroke-dashoffset 1s linear;filter:drop-shadow(0 0 6px rgba(63,191,114,.8))}
.rc{position:absolute;inset:0;display:grid;place-content:center;text-align:center}.rc small{font-size:12px;opacity:.9}.rc b{font-size:18px;color:var(--gold)}.rc strong{font:600 32px/1.2 Oswald;font-variant-numeric:tabular-nums}
.pt{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,120px),1fr));gap:12px;margin-top:20px}
.pc{position:relative;background:var(--card);border:1px solid var(--line);border-radius:18px;padding:18px 8px;text-align:center;animation:up .6s both;animation-delay:calc(var(--i)*.07s)}@keyframes -global-up{from{opacity:0;transform:translateY(24px)}}
.pc .ms{color:var(--gt);font-size:28px}.pc small{display:block;color:var(--mut)}.pc strong{font-size:24px;font-variant-numeric:tabular-nums}
.pc.past{opacity:.55}.pc.past::after{content:"✓";position:absolute;top:8px;right:12px;color:var(--gt);font-weight:700}
.pc.on{background:var(--g);color:#fff;border-color:var(--gold);animation:up .6s both,gl 2.2s ease-in-out infinite}.pc.on .ms,.pc.on small{color:#d9f5e3}@keyframes -global-gl{50%{box-shadow:0 0 0 8px rgba(63,191,114,.28)}}
/* struktur pengurus */
.org{position:relative;max-width:860px;margin:auto}
.org::before{content:"";position:absolute;left:50%;top:70px;bottom:0;width:3px;margin-left:-1.5px;background:linear-gradient(var(--gold),var(--g));transform-origin:top;animation:dr 1.8s ease-out both}@keyframes -global-dr{from{transform:scaleY(0)}}
.ot{display:flex;justify-content:center;position:relative}
.rw{display:grid;grid-template-columns:1fr 1fr;gap:76px;margin-top:34px;position:relative}
.nd{position:relative;z-index:2;background:var(--card);border:1px solid var(--line);border-radius:20px;padding:20px 16px;text-align:center;box-shadow:0 8px 24px rgba(0,0,0,.08);animation:pp .6s both;animation-delay:calc(var(--i)*.35s + .3s)}@keyframes -global-pp{from{opacity:0;transform:scale(.85)}}
.ot .nd{width:min(100%,280px);border-color:var(--gold)}.nd h3{font-size:16px;margin-top:8px}
.rw .nd::after{content:"";position:absolute;top:50%;width:38px;height:3px;background:var(--gold);animation:sx .5s both;animation-delay:calc(var(--i)*.35s + .8s)}@keyframes -global-sx{from{transform:scaleX(0)}}
.rw .nd:nth-child(odd)::after{left:100%;transform-origin:left}.rw .nd:nth-child(even)::after{right:100%;transform-origin:right}
.ph{position:relative;width:104px;height:104px;border-radius:50%;margin:0 auto 10px;background:var(--g);color:#fff;font:600 40px Oswald;display:grid;place-items:center;overflow:hidden;border:4px solid var(--gold)}.ot .ph{width:136px;height:136px;font-size:52px}
.ph img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;object-position:top}
.r{display:inline-block;background:var(--gold);color:#12302a;font-weight:700;font-size:12px;padding:2px 14px;border-radius:20px}
.cp{display:grid;gap:6px;margin-top:10px}.cp span{display:flex;align-items:center;gap:8px;background:var(--soft);border-radius:30px;padding:4px 14px 4px 4px;font-size:13px;text-align:left}.cp i{width:26px;height:26px;flex:none;border-radius:50%;background:var(--card);color:var(--gt);display:grid;place-items:center;font:600 12px Oswald;font-style:normal}
.nd.dash{margin:34px auto 0;max-width:420px;border-style:dashed}
.pa{display:grid;gap:14px;max-width:960px;margin:auto}
.ao{background:var(--card);border:1px solid var(--line);border-radius:18px;overflow:hidden;transition:border-color .25s}.ao.open{border-color:var(--gold);box-shadow:0 12px 30px rgba(0,0,0,.08)}
.ah{width:100%;display:flex;align-items:center;gap:14px;padding:16px 20px;background:none;border:0;color:var(--ink);text-align:left}.ah .ic{margin:0;flex:none}.ah b{display:block;font-size:16px}.ah small{color:var(--mut)}.ah>div{flex:1}.ah>.ms{transition:transform .3s;color:var(--gt)}.ao.open .ah>.ms{transform:rotate(180deg)}
.ab{display:none;padding:2px 20px 22px}.ao.open .ab{display:block;animation:pg .35s}
.ag{margin-top:16px}.ag h4{font:600 15px Oswald;color:var(--gt);border-bottom:2px solid var(--gold);display:inline-block;margin-bottom:10px;padding-bottom:2px}
.pl{display:grid;grid-template-columns:repeat(auto-fill,minmax(min(100%,270px),1fr));gap:8px}
.pr{display:flex;gap:10px;align-items:center;background:var(--soft);border-radius:14px;padding:8px 12px 8px 8px}.pr i{width:36px;height:36px;flex:none;border-radius:50%;background:var(--g);color:#fff;display:grid;place-items:center;font:600 15px Oswald;font-style:normal}.pr b{display:block;font-size:13.5px;line-height:1.35}.pr small{color:var(--mut);font-size:12px}
.pr.top{background:var(--g);color:#fff}.pr.top i{background:var(--gold);color:#12302a}.pr.top small{color:#d9f5e3}
/* khutbah & pembaca artikel */
.kc{display:grid;grid-template-columns:200px 1fr;gap:22px;background:var(--card);border:1px solid var(--line);border-radius:20px;padding:18px;transition:.25s;cursor:pointer}.kc:hover{border-color:var(--gold);box-shadow:0 14px 30px rgba(0,0,0,.1);transform:translateY(-3px)}
.kt{position:relative;border-radius:14px;min-height:150px;background:linear-gradient(135deg,var(--gd),var(--g2));display:grid;place-items:center;overflow:hidden}.kt .ms{font-size:64px;color:rgba(255,255,255,.35)}.kt img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;object-position:top}
.kc h3{font:600 clamp(20px,2.4vw,26px)/1.3 Oswald;margin-bottom:8px}.au{display:flex;align-items:center;gap:8px;color:var(--gt);font-weight:600;font-size:13px;margin-bottom:2px}.au img{width:28px;height:28px;border-radius:50%;object-fit:contain;background:var(--card);border:2px solid var(--gold)}
.kc p{color:var(--mut);font-size:14px;margin:8px 0 14px;display:-webkit-box;-webkit-line-clamp:3;-webkit-box-orient:vertical;overflow:hidden}
.rd{position:fixed;inset:0;z-index:90;background:var(--bg);overflow:auto;display:none;padding-top:env(safe-area-inset-top,0px)}.rd.on{display:block;animation:pg .3s}
.rtb{position:sticky;top:0;z-index:2;background:var(--card);border-bottom:2px solid var(--gold);display:flex;align-items:center;gap:8px;padding:10px 16px}.rtb .ib{font-weight:700}
.aw{max-width:780px;margin:auto;padding:30px 20px 80px}.aw h1{font:600 clamp(28px,5vw,42px)/1.25 Oswald;margin:12px 0 14px}
.am{display:flex;align-items:center;gap:10px;flex-wrap:wrap;color:var(--mut);font-size:13px;padding-bottom:16px;border-bottom:1px solid var(--line);margin-bottom:22px}.am img{width:36px;height:36px;border-radius:50%;object-fit:contain;background:var(--card);border:2px solid var(--gold)}.am b{color:var(--gt)}
.ahero{width:100%;max-height:380px;object-fit:cover;object-position:top;border-radius:18px;margin-bottom:22px}
.abody{font-size:var(--fs,17px);line-height:1.85}.abody p{margin-bottom:16px}.abody h2{font:600 24px/1.3 Oswald;color:var(--gt);margin:28px 0 10px}.abody ul{list-style:disc;padding-left:22px;margin-bottom:16px}.abody li{margin-bottom:6px}
.abody blockquote{border-left:4px solid var(--gold);background:var(--soft);padding:12px 16px;border-radius:0 12px 12px 0;margin-bottom:16px;font-style:italic;color:var(--mut)}
.abody .arb{direction:rtl;text-align:right;font:400 1.55em/2.1 Amiri,'Noto Naskh Arabic','Traditional Arabic',serif;background:var(--soft);border-radius:14px;padding:12px 18px}
.ash{display:flex;gap:8px;flex-wrap:wrap;margin:28px 0}
@media print{.hd,main,footer,.up,.md,#pb{display:none!important}.rd{position:static;overflow:visible}.rtb,.ash,.rel{display:none!important}}
@media(max-width:700px){.kc{grid-template-columns:1fr}.kt{min-height:110px}}
/* galeri bergulir naik-turun */
.gal{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;height:640px;overflow:hidden;border-radius:26px;-webkit-mask-image:linear-gradient(transparent,#000 9%,#000 91%,transparent);mask-image:linear-gradient(transparent,#000 9%,#000 91%,transparent)}
.gc{overflow:hidden}
.gt{display:flex;flex-direction:column;animation:gu var(--s,40s) linear infinite;will-change:transform}
.gc:nth-child(1){--s:42s}.gc:nth-child(2){--s:48s}.gc:nth-child(3){--s:36s}
.gc:nth-child(2) .gt{animation-direction:reverse}
.gal:hover .gt{animation-play-state:paused}
@keyframes -global-gu{to{transform:translateY(-50%)}}
.gi{position:relative;flex:none;margin-bottom:14px;border-radius:18px;overflow:hidden;background:linear-gradient(135deg,var(--gd),var(--g2));aspect-ratio:var(--ar,1);cursor:pointer;border:2px solid transparent;transition:border-color .25s,box-shadow .25s}
.gi:hover{border-color:var(--gold);box-shadow:0 12px 28px rgba(0,0,0,.25)}
.gi .fb{position:absolute;left:50%;top:50%;margin:-26px 0 0 -26px;font-size:52px;color:rgba(255,255,255,.3)}
.gi img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;object-position:top;transition:transform .6s}.gi:hover img{transform:scale(1.08)}
.gi figcaption{position:absolute;left:0;right:0;bottom:0;padding:30px 14px 12px;color:#fff;font-size:13px;font-weight:500;line-height:1.4;background:linear-gradient(transparent,rgba(0,0,0,.72))}
/* regulasi */
.rt{display:grid;grid-template-columns:1fr minmax(0,300px);gap:14px;align-items:start;margin-bottom:6px}.rt .chips{justify-content:flex-start;margin:0}
.dl{display:grid;gap:12px;margin-top:20px}
.dk{display:grid;grid-template-columns:auto 1fr auto;gap:16px;align-items:center;background:var(--card);border:1px solid var(--line);border-radius:16px;padding:16px 20px;transition:.25s}.dk:hover{border-color:var(--gold);transform:translateX(5px)}
.di{width:52px;height:52px;border-radius:14px;display:grid;place-items:center;color:#fff;background:var(--k,var(--g))}
.dk h3{font-size:15px;line-height:1.4;margin-bottom:2px}.dk small{color:var(--mut);display:block}.dk .r{margin-bottom:4px;font-size:11px;padding:1px 12px;background:var(--k,var(--gold));color:#fff}
/* data & kontak */
.filter{display:grid;grid-template-columns:240px 1fr auto;gap:12px}.lk{color:var(--gt);font-weight:600;white-space:nowrap}.lk .ms{font-size:18px}
.tw{overflow-x:auto}table{width:100%;border-collapse:collapse;margin-top:12px}th{background:var(--g);color:#fff;text-align:left;padding:14px 12px}td{padding:14px 12px;border-bottom:1px solid var(--line);vertical-align:top}
.pgn{display:flex;gap:14px;align-items:center;justify-content:center;margin-top:18px;flex-wrap:wrap}
.soc{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,170px),1fr));gap:14px;margin-bottom:26px}
.so{display:flex;flex-direction:column;align-items:center;gap:6px;text-align:center;background:var(--card);border:1px solid var(--line);border-radius:18px;padding:20px 10px;transition:.25s}.so:hover{transform:translateY(-5px);border-color:var(--gold);box-shadow:0 14px 28px rgba(0,0,0,.12)}
.so i{width:56px;height:56px;border-radius:16px;display:grid;place-items:center;color:#fff;background:var(--g)}.so svg{width:28px;height:28px}.so b{font-size:14px}.so small{color:var(--mut);font-size:12px;word-break:break-all}
.ct{display:grid;grid-template-columns:1fr 1.2fr;gap:24px}.ct form{display:grid;gap:12px}.ok{color:var(--gt);font-weight:600}.col{display:grid;gap:18px;align-content:start}
.mapbox{background:var(--card);border:1px solid var(--line);border-radius:20px;overflow:hidden;display:flex;flex-direction:column;min-height:480px;box-shadow:0 14px 34px rgba(0,0,0,.1)}.mapbox iframe{flex:1;border:0;width:100%;min-height:340px;background:var(--soft)}
.mapbar{padding:16px 18px;display:flex;gap:12px;align-items:center;justify-content:space-between;flex-wrap:wrap;border-top:3px solid var(--gold)}.mapbar p{font-size:13px;color:var(--mut);line-height:1.4}.mapbar b{display:block;color:var(--ink);font-size:15px}.mapbar div{display:flex;gap:8px;flex-wrap:wrap}
footer{background:var(--gd);color:#d4eadc;border-top:3px solid var(--gold);text-align:center;padding:30px 20px;font-size:13px}footer b{color:#fff}
.fs{display:flex;gap:10px;justify-content:center;margin:14px 0}.fs a{width:38px;height:38px;border-radius:50%;background:rgba(255,255,255,.12);display:grid;place-items:center;color:#fff;transition:.25s}.fs a:hover{background:var(--gold);color:#12302a;transform:translateY(-3px)}.fs svg{width:19px;height:19px}
.up{position:fixed;right:16px;bottom:calc(16px + env(safe-area-inset-bottom,0px));z-index:40;background:var(--g);color:#fff;opacity:0;pointer-events:none;transition:.3s}.up.on{opacity:1;pointer-events:auto}
.md{position:fixed;inset:0;background:rgba(0,0,0,.55);display:none;place-items:center;z-index:80;padding:20px}.md.on{display:grid}.md>div{background:var(--card);border-radius:20px;padding:26px;width:100%;max-width:400px;max-height:90vh;overflow:auto;display:grid;gap:12px;animation:pop .25s}.md>div:has(.nm){max-width:640px}@keyframes -global-pop{from{transform:scale(.92);opacity:0}}
main>section{display:none}main>section.on{display:block;animation:pg .45s ease}@keyframes -global-pg{from{opacity:0;transform:translateY(14px)}}
.rv{opacity:0;transform:translateY(36px);transition:opacity .8s ease var(--d,0s),transform .8s ease var(--d,0s)}.rv.in{opacity:1;transform:none}
@media(prefers-reduced-motion:reduce){*{transition:none!important;animation:none!important;scroll-behavior:auto!important}.rv{opacity:1;transform:none}.gal{overflow-y:auto;-webkit-mask-image:none;mask-image:none}.gc{overflow:visible}}
@media(max-width:1140px){.bg{display:grid}.m{display:none;position:fixed;top:calc(74px + env(safe-area-inset-top,0px));left:0;right:0;bottom:0;background:var(--card);flex-direction:column;align-items:stretch;gap:0;padding:14px 22px 60px;overflow:auto;z-index:49}.m.open{display:flex}.m>li{border-bottom:1px solid var(--line)}.m>li.mo{border:0;padding-bottom:12px}
.m a,.dt{padding:15px 4px;font-size:14px;font-weight:600;border-radius:0;justify-content:space-between;background:none!important}.m a:hover,.dt:hover{color:var(--gt)}
.sub{position:static;display:none;min-width:0;box-shadow:none;border:0;border-left:3px solid var(--gold);border-radius:0;padding:0 0 8px 12px;margin:0 0 10px 4px;animation:none}.sub a{padding:11px 6px;font-weight:500;color:var(--mut)}.m .pgl a{justify-content:flex-start;gap:10px}.mo{display:block}.nv>.btn{display:none}
.msr{display:flex;border:1px solid var(--line);border-radius:12px;overflow:hidden}.msr input{border:0;border-radius:0;flex:1}.msr button{border:0;background:var(--card);color:var(--mut);padding:0 16px}
.smm{display:flex;gap:10px}.m .smm a{width:36px;height:36px;padding:0;border-radius:9px;background:var(--g)!important;color:#fff;justify-content:center}.smm svg{width:19px;height:19px}}
@media(max-width:980px){.cl{grid-template-columns:1fr;gap:14px;text-align:center}.nx{border:0;padding:0}.two,.ct,.filter,.rt{grid-template-columns:1fr}.rt .chips{justify-content:center}.ar{display:none}.dots{bottom:76px}.sk{grid-template-columns:1fr;justify-items:center;text-align:center;padding:28px 18px 165px}}
@media(max-width:700px){.sec{padding:52px 0}.sl{height:auto;aspect-ratio:1/1;max-height:640px}.sd{align-items:flex-end;background-image:linear-gradient(0deg,rgba(var(--ov),.97) 0%,rgba(var(--ov),.82) 42%,rgba(var(--ov),0) 72%),var(--im),linear-gradient(120deg,var(--gd),#16a05f)}.sd .wrap{padding:0 18px 82px}.sd .tx{max-width:none}.sd h2{font-size:26px;margin-bottom:8px}.sd p{font-size:13.5px;margin:0 0 14px;display:-webkit-box;-webkit-line-clamp:3;-webkit-box-orient:vertical;overflow:hidden}.dots{bottom:58px}.strip{margin-top:-44px}
.org::before{left:20px;top:0}.ot{justify-content:flex-start;margin-left:46px}.ot .nd{width:100%}.ot .nd::after{content:"";position:absolute;top:50%;right:100%;width:26px;height:3px;background:var(--gold)}.rw{grid-template-columns:1fr;gap:26px;margin-left:46px}.rw .nd::after,.rw .nd:nth-child(n)::after{left:auto;right:100%;width:26px;transform-origin:right}.nd.dash{margin-left:46px}
.gal{grid-template-columns:1fr 1fr;height:480px;gap:10px}.gc:nth-child(3){display:none}.dk{grid-template-columns:auto 1fr}.dk .btn{grid-column:1/-1}
table,tbody,tr,td{display:block}thead{display:none}tr{border:1px solid var(--line);border-radius:14px;margin-bottom:10px;padding:8px 12px;background:var(--card)}td{border:0;padding:3px 0}td::before{content:attr(data-l) ": ";color:var(--mut);font-size:12px}}
@media(max-width:480px){.lg small{display:none}.ring{width:170px;height:170px}.rc strong{font-size:26px}}

.muat{position:fixed;inset:0;z-index:200;display:grid;place-content:center;padding:20px;text-align:center;background:var(--bg);color:var(--gt);font-weight:600}
}
</style>