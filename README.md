<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Aplikasi Laporan Pemeriksaan</title>
<style>
:root{--navy:#12304a;--blue:#1769aa;--bg:#f2f5f8;--line:#d9e1e8}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);font-family:Arial,Helvetica,sans-serif;color:#1d2935}
header{background:var(--navy);color:white;padding:18px 16px;text-align:center}
header h1{font-size:21px;margin:0 0 5px}
header p{font-size:12px;margin:0;opacity:.85}
main{max-width:900px;margin:18px auto;padding:0 12px}
.panel{background:white;border:1px solid var(--line);border-radius:12px;padding:16px;margin-bottom:14px;box-shadow:0 2px 8px #102a430a}
h2{font-size:17px;color:var(--navy);margin:0 0 14px}
label{display:block;font-weight:700;font-size:13px;margin:12px 0 6px}
input[type=text],input[type=date],textarea{width:100%;padding:11px;border:1px solid #bdc9d4;border-radius:7px;font:inherit;background:#fff}
textarea{min-height:75px;resize:vertical}
input[type=file]{width:100%;font-size:13px;margin-top:6px}
.help{font-size:11px;color:#657586;margin-top:5px}
.item{border:1px solid var(--line);border-radius:9px;padding:13px;margin:12px 0;background:#fbfcfd}
.item-head{display:flex;justify-content:space-between;align-items:center;gap:8px}
.item-head strong{color:var(--navy)}
button{border:0;border-radius:7px;padding:11px 14px;font-weight:700;cursor:pointer}
.primary{background:var(--blue);color:white}
.secondary{background:#e7eef5;color:var(--navy)}
.danger{background:#fee8e7;color:#a32620;padding:7px 10px;font-size:12px}
.actions{display:flex;flex-wrap:wrap;gap:9px;margin:16px 0}
#preview{background:white;border:1px solid #cbd5df;border-radius:8px;padding:22px;overflow-wrap:anywhere}
.report-title{text-align:center;border-bottom:2px solid var(--navy);padding-bottom:12px;margin-bottom:16px}
.report-title h2{font-size:20px;margin:0 0 5px}
.meta{width:100%;border-collapse:collapse;margin:10px 0 16px}
.meta td{border:1px solid #cbd5df;padding:8px;font-size:13px;vertical-align:top}
.meta td:first-child{width:30%;font-weight:bold;background:#f4f7fa}
.report-section{margin:15px 0}
.report-section h3{font-size:14px;color:var(--navy);border-bottom:1px solid #cbd5df;padding-bottom:5px}
.photo-grid{display:flex;flex-wrap:wrap;gap:8px;margin-top:8px}
.photo-grid img{width:180px;height:130px;object-fit:cover;border:1px solid #ccd5de;border-radius:4px}
.report-item{border:1px solid #ccd5de;padding:10px;margin:10px 0;break-inside:avoid}
.report-item h4{margin:0 0 7px;color:var(--navy)}
.empty{color:#718096;font-style:italic;font-size:12px}
@media print{
 @page{size:A4 portrait;margin:15mm}
 body{background:white;color:#000}
 header,.form-area,.actions,.no-print{display:none!important}
 main{max-width:none;margin:0;padding:0}
 .panel{border:0;box-shadow:none;padding:0;margin:0}
 #preview{border:0;border-radius:0;padding:0;overflow:visible}
 .photo-grid img{width:48%;height:auto;max-height:90mm;object-fit:contain}
 .report-item{break-inside:avoid}
}
</style>
</head>
<body>
<header>
 <h1>APLIKASI LAPORAN PEMERIKSAAN</h1>
 <p>Formulir dokumentasi kegiatan dan hasil pemeriksaan</p>
</header>
<main>
 <div class="form-area">
  <section class="panel">
   <h2>Data Kegiatan</h2>
   <label>Judul Tim</label>
   <input id="judulTim" type="text" placeholder="Contoh: Tim 1 - Pemeriksaan Jembatan">
   <label>Dokumentasi Briefing</label>
   <input id="fotoBriefing" type="file" accept="image/*" multiple>
   <div class="help">Pilih satu atau beberapa foto briefing. Foto akan tampil di bawah judul tim pada laporan.</div>
   <label>Agenda</label>
   <input id="agenda" type="text" placeholder="Agenda kegiatan pemeriksaan">
   <label>Hari/Tanggal</label>
   <input id="tanggal" type="date">
   <label>Lokasi</label>
   <input id="lokasi" type="text" placeholder="Lokasi pemeriksaan">
   <label>Personil Bertugas</label>
   <textarea id="personil" placeholder="Nama personil, jabatan, atau pembagian tugas"></textarea>
  </section>
  <section class="panel">
   <h2>Item Pemeriksaan</h2>
   <div id="items"></div>
   <button class="secondary" type="button" onclick="tambahItem()">+ Tambah Item Pemeriksaan</button>
   <div class="help">Setiap item memiliki uraian hasil pemeriksaan dan dokumentasi foto tersendiri.</div>
  </section>
  <section class="panel">
   <h2>Catatan</h2>
   <textarea id="catatan" placeholder="Tulis catatan tambahan..."></textarea>
  </section>
 </div>
 <div class="actions">
  <button class="primary" type="button" onclick="buatPreview()">Preview Laporan</button>
  <button class="primary" type="button" onclick="cetakPDF()">Cetak / Simpan sebagai PDF (A4)</button>
  <button class="secondary" type="button" onclick="resetForm()">Reset Form</button>
 </div>
 <section class="panel">
  <h2 class="no-print">Preview Laporan</h2>
  <div id="preview"><p class="empty">Isi formulir, lalu tekan “Preview Laporan”.</p></div>
 </section>
</main>
<script>
let itemCounter=0;
const fotoBriefing=document.getElementById('fotoBriefing');
function esc(s){return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));}
function bacaFoto(file){return new Promise(resolve=>{const r=new FileReader();r.onload=()=>resolve(r.result);r.onerror=()=>resolve('');r.readAsDataURL(file);});}
function tambahItem(){
 const id=++itemCounter, wrap=document.createElement('div');
 wrap.className='item';wrap.id='item-'+id;
 wrap.innerHTML=`<div class="item-head"><strong>Item Pemeriksaan ${id}</strong><button type="button" class="danger" onclick="hapusItem(${id})">Hapus Item</button></div>
 <label>Nama / Objek Item</label><input type="text" class="nama-item" placeholder="Contoh: Kondisi bearing pad">
 <label>Hasil Pemeriksaan</label><textarea class="hasil-item" placeholder="Uraikan hasil pemeriksaan, kondisi, lokasi detail, dan tindak lanjut..."></textarea>
 <label>Dokumentasi Foto Item ${id}</label><input type="file" class="foto-item" accept="image/*" multiple>
 <div class="help">Foto yang dipilih hanya akan ditampilkan pada item pemeriksaan ini.</div>`;
 document.getElementById('items').appendChild(wrap);
}
function hapusItem(id){document.getElementById('item-'+id)?.remove();}
async function fotoHTML(files){
 if(!files||!files.length)return '<p class="empty">Tidak ada dokumentasi foto.</p>';
 const imgs=await Promise.all([...files].map(bacaFoto));
 return '<div class="photo-grid">'+imgs.filter(Boolean).map(src=>`<img src="${src}" alt="Dokumentasi pemeriksaan">`).join('')+'</div>';
}
async function buatPreview(){
 const judul= document.getElementById('judulTim').value.trim();
 const briefing=await fotoHTML(fotoBriefing.files);
 const tanggalRaw=document.getElementById('tanggal').value;
 const tanggal=tanggalRaw?new Date(tanggalRaw+'T00:00:00').toLocaleDateString('id-ID',{day:'2-digit',month:'long',year:'numeric'}):'';
 let out=`<div class="report-title"><h2>LAPORAN KEGIATAN PEMERIKSAAN</h2><strong>${esc(judul||'Judul Tim belum diisi')}</strong></div>
 <div class="report-section"><h3>Dokumentasi Briefing</h3>${briefing}</div>
 <table class="meta">
 <tr><td>Agenda</td><td>${esc(document.getElementById('agenda').value||'-')}</td></tr>
 <tr><td>Hari/Tanggal</td><td>${esc(tanggal||'-')}</td></tr>
 <tr><td>Lokasi</td><td>${esc(document.getElementById('lokasi').value||'-')}</td></tr>
 <tr><td>Personil Bertugas</td><td>${esc(document.getElementById('personil').value||'-').replace(/\n/g,'<br>')}</td></tr>
 </table>
 <div class="report-section"><h3>Item Pemeriksaan dan Hasil Pemeriksaan</h3>`;
 const items=[...document.querySelectorAll('.item')];
 if(!items.length)out+='<p class="empty">Belum ada item pemeriksaan.</p>';
 for(let i=0;i<items.length;i++){
  const el=items[i],nama=el.querySelector('.nama-item').value.trim(),hasil=el.querySelector('.hasil-item').value.trim();
  const photos=await fotoHTML(el.querySelector('.foto-item').files);
  out+=`<div class="report-item"><h4>${i+1}. ${esc(nama||'Item Pemeriksaan')}</h4><div>${esc(hasil||'-').replace(/\n/g,'<br>')}</div><p><strong>Dokumentasi Foto:</strong></p>${photos}</div>`;
 }
 out+=`</div><div class="report-section"><h3>Catatan</h3><div>${esc(document.getElementById('catatan').value||'-').replace(/\n/g,'<br>')}</div></div>`;
 document.getElementById('preview').innerHTML=out;
}
async function cetakPDF(){
 await buatPreview();
 // Beri waktu browser menyelesaikan pemuatan foto sebelum membuka dialog cetak.
 const imgs=[...document.querySelectorAll('#preview img')];
 await Promise.all(imgs.map(img=>img.complete?Promise.resolve():new Promise(resolve=>{img.onload=resolve;img.onerror=resolve;})));
 setTimeout(()=>window.print(),250);
}
function resetForm(){
 if(!confirm('Hapus seluruh data yang sudah diisi?'))return;
 document.querySelectorAll('input[type=text],input[type=date],textarea').forEach(x=>x.value='');
 document.querySelectorAll('input[type=file]').forEach(x=>x.value='');
 document.getElementById('items').innerHTML='';
 itemCounter=0;
 document.getElementById('preview').innerHTML='<p class="empty">Isi formulir, lalu tekan “Preview Laporan”.</p>';
}
tambahItem();
</script>
</body>
</html>
