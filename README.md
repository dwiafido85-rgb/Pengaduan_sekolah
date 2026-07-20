<!DOCTYPE html>
<html lang="id">
<head>

<meta charset="UTF-8">

<title>Pengaduan Sekolah</title>

<style>

body{
font-family:Arial;
background:#f4f4f4;
}

.container{

width:700px;
margin:auto;
margin-top:30px;
background:white;
padding:30px;
border-radius:10px;
box-shadow:0 0 10px gray;

}

input,textarea,select{

width:100%;
padding:10px;
margin-top:8px;
margin-bottom:15px;

}

button{

padding:12px;
background:#2d89ef;
color:white;
border:none;
cursor:pointer;

}

button:hover{

background:#005bbb;

}

</style>

</head>

<body>

<div class="container">

<h2>Form Pengaduan Sekolah</h2>

<input id="nama" placeholder="Nama Pelapor">

<input id="kelas" placeholder="Kelas">

<input id="nis" placeholder="NIS">

<select id="jenis">

<option>Bullying</option>

<option>Kedisiplinan</option>

<option>Kekerasan</option>

<option>Fasilitas</option>

<option>Lainnya</option>

</select>

<textarea id="uraian" rows="6" placeholder="Uraian Pengaduan"></textarea>

<input type="file" id="bukti">

<input id="wa" placeholder="Nomor WhatsApp">

<button onclick="kirim()">Kirim Pengaduan</button>

<p id="hasil"></p>

</div>

<script>

const URL="ISI_URL_APPS_SCRIPT";

async function uploadFake(){

const file=document.getElementById("bukti").files[0];

if(!file) return "";

return file.name;

}

async function kirim(){

let bukti=await uploadFake();

const data={

nama:nama.value,
kelas:kelas.value,
nis:nis.value,
jenis:jenis.value,
uraian:uraian.value,
bukti:bukti,
wa:wa.value

};

const res=await fetch(URL,{

method:"POST",

body:JSON.stringify(data)

});

const hasil=await res.json();

document.getElementById("hasil").innerHTML=

"Pengaduan berhasil.<br>Kode Pengaduan : <b>"+hasil.kode+"</b>";

}

</script>

</body>

</html>
