
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#130d24">
<title>StickerMaker AI</title>
<style>
*{box-sizing:border-box}
body{margin:0;padding:22px;background:#100d1b;color:white;font-family:Arial,sans-serif}
header{display:flex;align-items:center;gap:12px;margin-bottom:30px}
.logo{background:#8539d6;padding:13px;border-radius:14px;font-size:25px}
h1{font-size:23px;margin:0}
h1 span{color:#c084fc}
small,.muted{color:#aaa}
.hero{margin-bottom:25px}
.hero h2{font-size:30px;line-height:1.2}
.hero h2 span{color:#c084fc}
.card{background:#1d182b;border:1px solid #39304e;border-radius:18px;padding:18px;margin-bottom:17px}
.card h3{margin-top:0}
.upload{display:block;text-align:center;border:2px dashed #8054bd;border-radius:15px;padding:25px;cursor:pointer;background:#251b38}
.upload strong{display:block;margin:10px}
input[type=file]{display:none}
input[type=text]{width:100%;padding:14px;border-radius:10px;background:#110d1c;border:1px solid #514269;color:white;font-size:16px}
.preview{width:100%;max-height:350px;object-fit:contain;margin-top:15px;border-radius:12px}
audio{width:100%;margin-top:15px}
button{width:100%;padding:15px;border:0;border-radius:12px;font-weight:bold;margin-top:10px}
.primary{background:#8539d6;color:white}
.secondary{background:#332747;color:white}
.status{text-align:center;color:#c4a5fd;font-size:13px}
footer{text-align:center;color:#888;padding:20px}
</style>
</head>
<body>

<header>
<div class="logo">✦</div>
<div>
<h1>StickerMaker <span>AI</span></h1>
<small>Tu creatividad, en stickers</small>
</div>
</header>

<section class="hero">
<p class="muted">CREA · PERSONALIZA · COMPARTE</p>
<h2>Convierte tus momentos<br><span>en stickers únicos.</span></h2>
<p class="muted">Crea desde tus fotos y videos.</p>
</section>

<section class="card">
<h3>① Selecciona tu contenido</h3>
<label class="upload" for="media">
<div style="font-size:35px">＋</div>
<strong>Elegir foto o video</strong>
<small>Desde la galería de tu teléfono</small>
</label>
<input id="media" type="file" accept="image/*,video/*">
<div id="previewArea"></div>
</section>

<section class="card">
<h3>② Personaliza tu sticker</h3>
<input id="caption" type="text" maxlength="40" placeholder="Escribe algo divertido...">
</section>

<section class="card">
<h3>③ Añade sonido</h3>
<label class="upload" for="sound">
<div style="font-size:30px">♫</div>
<strong>Seleccionar audio</strong>
<small>MP3, WAV o M4A</small>
</label>
<input id="sound" type="file" accept="audio/*">
<div id="audioArea"></div>
</section>

<section class="card">
<h3>④ Exportar</h3>
<button class="primary" id="export">Descargar sticker PNG</button>
<button class="secondary" id="saveVideo">Guardar video original</button>
<p class="status" id="status">Tus archivos permanecen en tu dispositivo.</p>
</section>

<canvas id="canvas" width="512" height="512" hidden></canvas>
<footer>StickerMaker AI · Versión inicial</footer>

<script>
const media=document.getElementById('media');
const sound=document.getElementById('sound');
const area=document.getElementById('previewArea');
const audioArea=document.getElementById('audioArea');
const status=document.getElementById('status');
let mediaFile=null,mediaUrl=null;

media.onchange=()=>{
const file=media.files[0];
if(!file)return;
mediaFile=file;
if(mediaUrl)URL.revokeObjectURL(mediaUrl);
mediaUrl=URL.createObjectURL(file);
area.innerHTML='';
const el=document.createElement(file.type.startsWith('video/')?'video':'img');
el.src=mediaUrl;
el.className='preview';
if(el.tagName==='VIDEO'){
el.controls=true;
el.playsInline=true;
}
area.appendChild(el);
status.textContent='Contenido seleccionado correctamente.';
};

sound.onchange=()=>{
const file=sound.files[0];
if(!file)return;
audioArea.innerHTML='';
const player=document.createElement('audio');
player.controls=true;
player.src=URL.createObjectURL(file);
audioArea.appendChild(player);
status.textContent='Audio cargado correctamente.';
};

document.getElementById('export').onclick=()=>{
if(!mediaFile){
status.textContent='Primero selecciona una fotografía.';
return;
}
if(!mediaFile.type.startsWith('image/')){
status.textContent='Para PNG debes seleccionar una fotografía.';
return;
}
const img=new Image();
img.onload=()=>{
const canvas=document.getElementById('canvas');
const ctx=canvas.getContext('2d');
ctx.clearRect(0,0,512,512);
const scale=Math.min(512/img.width,512/img.height);
const w=img.width*scale,h=img.height*scale;
ctx.drawImage(img,(512-w)/2,(512-h)/2,w,h);
const caption=document.getElementById('caption').value;
if(caption){
ctx.font='bold 32px Arial';
ctx.textAlign='center';
ctx.lineWidth=5;
ctx.strokeStyle='#24143a';
ctx.strokeText(caption,256,475,480);
ctx.fillStyle='white';
ctx.fillText(caption,256,475,480);
}
const link=document.createElement('a');
link.download='mi-sticker.png';
link.href=canvas.toDataURL('image/png');
link.click();
status.textContent='¡Sticker descargado!';
};
img.src=mediaUrl;
};

document.getElementById('saveVideo').onclick=()=>{
if(!mediaFile||!mediaFile.type.startsWith('video/')){
status.textContent='Selecciona primero un video.';
return;
}
const link=document.createElement('a');
link.href=mediaUrl;
link.download=mediaFile.name;
link.click();
status.textContent='Descargando video original.';
};
</script>
</body>
</html>
