# calculadora-precios
calculadora precios alojamiento Coquimbo
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Calculadora Alojamiento</title>
<style>
*{box-sizing:border-box;font-family:system-ui,sans-serif}
body{background:linear-gradient(135deg,#667eea,#764ba2);min-height:100vh;margin:0;padding:20px;display:flex;justify-content:center;align-items:center}
.c{max-width:500px;width:100%;background:#fff;border-radius:20px;padding:25px;box-shadow:0 20px 40px rgba(0,0,0,.3)}
h1{text-align:center;color:#333;font-size:24px;margin:0 0 5px}
.s{text-align:center;color:#666;font-size:14px;border-bottom:1px solid #ddd;padding-bottom:15px;margin-bottom:20px}
.g{margin-bottom:20px}
label{display:block;margin-bottom:8px;color:#555;font-weight:600;font-size:14px}
input,select{width:100%;padding:12px;border:2px solid #e0e0e0;border-radius:10px;font-size:16px}
input:focus,select:focus{outline:0;border-color:#667eea}
.p{background:linear-gradient(135deg,#667eea,#764ba2);color:#fff;padding:20px;border-radius:15px;text-align:center;margin:20px 0;position:relative;overflow:hidden}
.p::after{content:"SIN DESCUENTO";position:absolute;top:8px;right:-35px;background:rgba(255,255,255,.2);padding:4px 40px;font-size:11px;font-weight:700;transform:rotate(45deg)}
.v{font-size:42px;font-weight:700;margin:5px 0}
.n{font-size:12px;opacity:.9}
.a{background:#fff3cd;color:#856404;padding:12px;border-radius:8px;margin:15px 0;font-size:13px;display:flex;align-items:center;gap:8px}
.a::before{content:"⚠️"}
.b{display:flex;gap:10px}
button{flex:1;padding:12px;border:0;border-radius:10px;font-weight:600;cursor:pointer;transition:.2s}
.b1{background:linear-gradient(135deg,#667eea,#764ba2);color:#fff}
.b2{background:#f0f0f0;color:#333}
button:hover{transform:translateY(-2px)}
.i{background:#f8f9fa;border-radius:10px;padding:15px;margin-top:20px;font-size:13px;border-left:4px solid #667ea}
.i h3{margin:0 0 8px;color:#333}
.i ul{margin:0;padding-left:20px}
.f{text-align:center;margin-top:15px;font-size:12px;color:#999}
</style>
</head>
<body>
<div class="c">
<h1>🏠 Calculadora</h1>
<div class="s">Días y personas</div>
<div class="g"><label>📅 Días (1-30):</label><input type="number" id="d" min="1" max="30" value="1"></div>
<div class="g"><label>👥 Personas:</label><select id="p"><option value="1">1</option><option value="2">2</option><option value="3">3</option><option value="4">4</option><option value="5">5</option><option value="6">6</option></select></div>
<div class="p"><div class="v">$<span id="t">60,000</span></div><div class="n" id="dt">1 día • 1 pers • Sin dto</div></div>
<div class="a"><strong>Importante:</strong> Precio base SIN descuento</div>
<div class="b"><button class="b1" onclick="c()">Calcular</button><button class="b2" onclick="r()">Reiniciar</button></div>
<div class="i"><h3>📋 Info:</h3><ul><li>1d/1p=$60k</li><li>30d/6p=$1.75M</li><li>Capacidad:1-6p</li><li>Días:1-30</li></ul></div>
<div class="f">*Contactar descuentos</div>
</div>
<script>
const precios={1:[60000,65000,69000,73000,77000,80000],2:[120000,130000,138000,146000,154000,160000],3:[180000,195000,207000,219000,231000,240000],4:[240000,260000,276000,292000,308000,320000],5:[270000,292500,310500,328500,346500,360000],6:[324000,351000,372600,394200,415800,432000],7:[357000,386750,410550,434350,458150,476000],8:[408000,448000,480000,512000,544000,568000],9:[459000,497250,527850,558450,589050,612000],10:[480000,520000,552000,584000,616000,640000],11:[528000,572000,607200,642400,677600,704000],12:[576000,624000,662400,700800,739200,768000],13:[624000,676000,717600,759200,800800,832000],14:[655200,709800,753480,797160,840840,873600],15:[702000,760500,807300,854100,900900,936000],16:[748800,811200,861120,911040,960960,998400],17:[795600,861900,914940,967980,1021020,1060800],18:[842400,912600,968760,1024920,1081080,1123200],19:[889200,963300,1022580,1081860,1141140,1185600],20:[936000,1014000,1076400,1138800,1201200,1248000],21:[945000,1023750,1086750,1218000,1218000,1260000],22:[990000,1072500,1138500,1204500,1270500,1320000],23:[1035000,1121250,1190250,1259250,1328250,1380000],30:[1314000,1423500,1511100,1598700,1686300,1752000]};
function f(n){return n.toString().replace(/\B(?=(\d{3})+(?!\d))/g,",")}
function c(){let d=parseInt(document.getElementById('d').value),p=parseInt(document.getElementById('p').value);if(d<1||d>30||p<1||p>6)return alert('Valores inválidos');let pr;if(d>=24&&d<=29){let p23=precios[23][p-1],p30=precios[30][p-1];pr=Math.round(p23+((p30-p23)/7)*(d-23))}else if(precios[d])pr=precios[d][p-1];else return alert('No disponible');document.getElementById('t').innerText=f(pr);document.getElementById('dt').innerText=d+' día'+(d!=1?'s':'')+' • '+p+' pers'+(p!=1?'s':'')+' • Sin dto'}
function r(){document.getElementById('d').value=1;document.getElementById('p').value='1';c()}
window.onload=c;document.getElementById('d').addEventListener('input',c);document.getElementById('p').addEventListener('change',c);
</script>
</body>
</html>
