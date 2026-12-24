<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Te quiero mucho, en todos los idiomas</title>
<style>
  :root {
    --fondo: #1a0b14;
    --texto: #f6e9ee;
    --apagado: #b79aa6;
  }
  * { box-sizing: border-box; }
  html, body { margin: 0; background: var(--fondo); color: var(--texto); }
  body {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 24px 16px 32px;
    font-family: "Noto Sans", "Segoe UI", system-ui, "Arial Unicode MS", sans-serif;
  }
  h1 {
    font-family: Georgia, "Times New Roman", serif;
    font-weight: 400;
    font-size: clamp(1.3rem, 3.5vw, 2rem);
    margin: 0 0 4px;
    text-align: center;
  }
  p.nota {
    margin: 0 0 18px;
    color: var(--apagado);
    font-size: .85rem;
    text-align: center;
    max-width: 60ch;
  }
  #corazon {
    position: relative;
    animation: latido 2.4s ease-in-out infinite;
    transform-origin: 50% 55%;
  }
  .linea {
    position: absolute;
    display: flex;
    align-items: center;
    white-space: nowrap;
    line-height: 1;
  }
  .linea span {
    cursor: default;
    transition: color .15s ease, text-shadow .15s ease, transform .15s ease;
  }
  .linea span:hover {
    color: #fff !important;
    text-shadow: 0 0 4px #fff, 0 0 10px #fff, 0 0 20px #ff9ebd, 0 0 36px #ff4d7d;
    transform: scale(1.15);
    position: relative;
    z-index: 2;
  }
  @keyframes latido {
    0%, 60%, 100% { transform: scale(1); }
    12%  { transform: scale(1.025); }
    24%  { transform: scale(1); }
    36%  { transform: scale(1.025); }
  }
  @media (prefers-reduced-motion: reduce) {
    #corazon { animation: none; }
  }
</style>
</head>
<body>
  <h1>Te quiero mucho</h1>
  <p class="nota">Pasa el ratón por una frase para ver en qué idioma está. Cada frase es un idioma distinto, y todas juntas forman un corazón.</p>
  <div id="corazon" aria-label="Corazón formado por frases de «te quiero mucho» en muchos idiomas"></div>

<script>
// [idioma (en español), "te quiero mucho"]
const FRASES = [
  ["Español","Te quiero mucho"],["Andaluz","Te quiero una jartá"],["Inglés","I love you so much"],["Francés","Je t'aime très fort"],
  ["Italiano","Ti voglio tanto bene"],["Portugués","Te amo muito"],["Alemán","Ich hab dich sehr lieb"],
  ["Catalán","T'estimo molt"],["Gallego","Quérote moito"],["Euskera","Asko maite zaitut"],
  ["Asturiano","Quierote muncho"],["Occitano","T'aimi fòrça"],["Neerlandés","Ik hou heel veel van je"],
  ["Sueco","Jag älskar dig så mycket"],["Noruego","Jeg elsker deg så mye"],["Danés","Jeg elsker dig så meget"],
  ["Finés","Rakastan sinua kovasti"],["Islandés","Ég elska þig mjög mikið"],["Polaco","Bardzo cię kocham"],
  ["Checo","Moc tě miluju"],["Eslovaco","Veľmi ťa ľúbim"],["Esloveno","Zelo te imam rad"],
  ["Croata","Jako te volim"],["Serbio","Mnogo te volim"],["Búlgaro","Обичам те много"],
  ["Ruso","Я тебя очень люблю"],["Ucraniano","Я тебе дуже кохаю"],["Bielorruso","Я цябе вельмі кахаю"],
  ["Rumano","Te iubesc mult"],["Húngaro","Nagyon szeretlek"],["Griego","Σε αγαπώ πολύ"],
  ["Turco","Seni çok seviyorum"],["Albanés","Të dua shumë"],["Macedonio","Многу те сакам"],
  ["Lituano","Labai tave myliu"],["Letón","Es tevi ļoti mīlu"],["Estonio","Ma armastan sind väga"],
  ["Irlandés","Tá grá mór agam duit"],["Galés","Dwi'n dy garu di'n fawr"],["Gaélico escocés","Tha gaol mòr agam ort"],
  ["Maltés","Inhobbok ħafna"],["Español","Te quiero mucho"],["Rumano/Catalán","Te iubesc molt"],
  ["Luxemburgués","Ech hunn dech immens gär"],["Frisón","Ik hâld folle fan dy"],
  ["Árabe","أحبك كثيرًا"],["Hebreo","אני אוהב אותך מאוד"],["Persa","خیلی دوستت دارم"],
  ["Urdu","مجھے تم سے بہت محبت ہے"],["Pastún","زه تا ډیر خوښوم"],["Kurdo","زۆر خۆشمدەویت"],
  ["Yidis","איך האב דיך זייער ליב"],
  ["Hindi","मैं तुमसे बहुत प्यार करता हूँ"],["Bengalí","আমি তোমাকে অনেক ভালোবাসি"],
  ["Tamil","நான் உன்னை மிகவும் காதலிக்கிறேன்"],["Telugu","నేను నిన్ను చాలా ప్రేమిస్తున్నాను"],
  ["Malayalam","ഞാൻ നിന്നെ ഒരുപാട് സ്നേഹിക്കുന്നു"],["Canarés","ನಾನು ನಿನ್ನನ್ನು ತುಂಬಾ ಪ್ರೀತಿಸುತ್ತೇನೆ"],
  ["Maratí","मी तुझ्यावर खूप प्रेम करतो"],["Guyaratí","હું તને ખૂબ પ્રેમ કરું છું"],
  ["Panyabí","ਮੈਂ ਤੈਨੂੰ ਬਹੁਤ ਪਿਆਰ ਕਰਦਾ ਹਾਂ"],["Nepalí","म तिमीलाई धेरै माया गर्छु"],
  ["Cingalés","මම ඔබට බොහොම ආදරෙයි"],
  ["Chino","我非常爱你"],["Cantonés","我好鍾意你"],["Japonés","とても愛してる"],["Coreano","정말 많이 사랑해"],
  ["Tailandés","ฉันรักเธอมาก"],["Vietnamita","Anh yêu em rất nhiều"],["Indonesio","Aku sangat mencintaimu"],
  ["Malayo","Saya sangat sayang awak"],["Filipino","Mahal na mahal kita"],["Cebuano","Gihigugma tika kaayo"],
  ["Javanés","Aku tresna banget karo kowé"],["Sundanés","Abdi bogoh pisan ka anjeun"],
  ["Jemer","ខ្ញុំស្រលាញ់អ្នកខ្លាំងណាស់"],["Laosiano","ຂ້ອຍຮັກເຈົ້າຫຼາຍ"],["Birmano","မင်းကို အရမ်းချစ်တယ်"],
  ["Mongol","Би чамд маш их хайртай"],["Georgiano","ძალიან მიყვარხარ"],["Armenio","Շատ եմ սիրում քեզ"],
  ["Azerí","Səni çox sevirəm"],["Kazajo","Мен сені қатты жақсы көремін"],
  ["Uzbeko","Seni juda yaxshi koʻraman"],["Kirguís","Мен сени абдан сүйөм"],["Tayiko","Туро хеле дўст медорам"],
  ["Suajili","Nakupenda sana"],["Zulú","Ngiyakuthanda kakhulu"],["Xhosa","Ndiyakuthanda kakhulu"],
  ["Afrikáans","Ek is baie lief vir jou"],["Amárico","በጣም እወድሃለሁ"],["Hausa","Ina son ka sosai"],
  ["Yoruba","Mo nifẹ rẹ gan-an"],["Igbo","Hụrụ m gị n'anya nke ukwuu"],["Shona","Ndinokuda zvikuru"],
  ["Somalí","Aad baan kuu jeclahay"],["Malgache","Tiako be ianao"],
  ["Maorí","Aroha nui ahau ki a koe"],["Hawaiano","Aloha wau iā ʻoe"],["Samoano","Alofa tele atu ia te oe"],
  ["Tongano","ʻOku ou ʻofa lahi atu kiate koe"],["Tok Pisin","Mi laikim yu tumas"],
  ["Criollo haitiano","Mwen renmen w anpil"],["Quechua","Anchata munayki"]
];

const corazon = document.getElementById("corazon");

// Ecuación implícita del corazón: (x²+y²-1)³ - x²·y³ <= 0 (dentro)
const dentro = (x, y) => Math.pow(x*x + y*y - 1, 3) - x*x*y*y*y <= 0;

function construir() {
  corazon.innerHTML = "";
  const tam = Math.min(window.innerWidth - 32, 780);   // ancho en px
  const s = tam / 2.4;                                  // px por unidad matemática
  const fs = Math.max(6, tam / 66);                     // letra más pequeña = contorno más fino
  const altoFila = fs * 1.3;
  const alto = 2.3 * s;                                 // y va de 1.3 (arriba) a -1 (punta)
  corazon.style.width = tam + "px";
  corazon.style.height = alto + "px";
  corazon.style.fontSize = fs + "px";

  // Medir el ancho real de cada frase
  const medidor = document.createElement("div");
  medidor.style.cssText = "position:absolute;visibility:hidden;white-space:nowrap;left:-9999px";
  corazon.appendChild(medidor);
  const anchos = FRASES.map(([, f]) => {
    const sp = document.createElement("span");
    sp.textContent = f;
    medidor.appendChild(sp);
    return sp.getBoundingClientRect().width;
  });
  medidor.remove();

  const n = FRASES.length;
  const huecoMin = fs * 0.7;
  const minAncho = Math.min(...anchos);
  const usos = new Array(n).fill(0);                    // para que todas las frases salgan por igual
  const filas = Math.floor(alto / altoFila);
  const total = lista => lista.reduce((t, i) => t + anchos[i], 0) + huecoMin * Math.max(0, lista.length - 1);

  for (let r = 0; r < filas; r++) {
    const top = r * altoFila;
    const yArriba = 1.3 - top / s;
    const yMedio  = 1.3 - (top + altoFila / 2) / s;
    const yAbajo  = 1.3 - (top + altoFila) / s;
    // Un punto cuenta como "dentro" solo si lo está en el borde de arriba, el centro y el borde de abajo
    // de la fila: así ninguna frase se sale de la silueta en las zonas inclinadas.
    const dentroFila = x => dentro(x, yArriba) && dentro(x, yMedio) && dentro(x, yAbajo);

    const tramos = [];
    let inicio = null;
    for (let x = -1.3; x <= 1.3; x += 0.0015) {
      if (dentroFila(x)) { if (inicio === null) inicio = x; }
      else if (inicio !== null) { tramos.push([inicio, x]); inicio = null; }
    }
    if (inicio !== null) tramos.push([inicio, 1.3]);

    const t = r / filas;
    const color = `hsl(${350 - t * 8}, ${88 - t * 8}%, ${70 - t * 22}%)`;

    for (const [a, b] of tramos) {
      const izq = (a + 1.2) * s + fs * 0.1;
      const ancho = (b - a) * s - fs * 0.2;
      if (ancho < minAncho) continue;                   // ni la frase más corta cabe

      // Rellenar el tramo eligiendo en cada paso la frase que mejor encaja
      // (primero las que menos han salido y, entre ellas, la más ancha que quepa).
      const elegidas = [];
      while (true) {
        let mejor = -1, mejorPuntos = -Infinity;
        for (let i = 0; i < n; i++) {
          if (elegidas.includes(i)) continue;
          if (total([...elegidas, i]) > ancho) continue;
          const puntos = anchos[i] - usos[i] * 10000;
          if (puntos > mejorPuntos) { mejorPuntos = puntos; mejor = i; }
        }
        if (mejor < 0) break;
        elegidas.push(mejor);
      }
      if (!elegidas.length) continue;
      elegidas.forEach(i => usos[i]++);

      const linea = document.createElement("div");
      linea.className = "linea";
      linea.style.cssText =
        `left:${izq}px;top:${top}px;width:${ancho}px;height:${altoFila}px;color:${color};` +
        `justify-content:${elegidas.length > 1 ? "space-between" : "center"}`;
      for (const i of elegidas) {
        const sp = document.createElement("span");
        sp.textContent = FRASES[i][1];
        sp.title = FRASES[i][0];
        sp.dir = "auto";
        linea.appendChild(sp);
      }
      corazon.appendChild(linea);
    }
  }
}

construir();
let temporizador;
window.addEventListener("resize", () => {
  clearTimeout(temporizador);
  temporizador = setTimeout(construir, 150);
});
</script>
</body>
</html>
