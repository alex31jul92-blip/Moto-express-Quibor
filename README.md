<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Moto Express Quíbor | Tu moto taxi de confianza</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-[#111827] text-gray-100 antialiased">
  <header class="fixed top-0 left-0 right-0 z-50 bg-[#111827]/95 backdrop-blur-md border-b border-gray-800">
    <div class="max-w-6xl mx-auto px-4 h-16 flex items-center justify-between">
      <a href="#inicio" class="font-extrabold text-lg text-white">Moto <span class="text-[#FACC15]">Express</span> Quíbor</a>
      <a href="#" data-wa-direct="Hola Moto Express Quíbor (0424-5598203), quiero pedir un servicio." class="bg-[#FACC15] text-[#111827] font-bold text-xs sm:text-sm px-3.5 py-2 rounded-xl">0424-5598203</a>
    </div>
  </header>

  <main id="inicio" class="pt-28 pb-16 px-4 max-w-4xl mx-auto space-y-12">
    <section class="text-center space-y-4">
      <h1 class="text-4xl font-black text-white">Tu moto taxi de confianza en <span class="text-[#FACC15]">Quíbor</span></h1>
      <p class="text-gray-300">Traslados urbanos, encomiendas y viajes hacia Tintorero, Barquisimeto y El Tocuyo.</p>
      <div class="flex flex-col sm:flex-row justify-center gap-3">
        <a href="#" data-wa-direct="Hola Moto Express Quíbor, necesito una moto taxi ahora mismo." class="bg-[#FACC15] text-[#111827] font-extrabold px-6 py-3.5 rounded-xl">Pedir Moto por WhatsApp</a>
        <a href="#tarifas" class="bg-[#1F2937] border border-gray-700 text-white font-bold px-6 py-3.5 rounded-xl">Ver Tarifas</a>
      </div>
    </section>

    <section id="tarifas" class="bg-[#1F2937] border border-gray-700/80 rounded-2xl overflow-hidden">
      <table class="w-full text-left border-collapse text-sm">
        <thead class="bg-[#111827]/70 text-xs uppercase text-gray-400">
          <tr>
            <th class="py-3 px-4">Ruta / Destino</th>
            <th class="py-3 px-4">Tipo</th>
            <th class="py-3 px-4 text-right">Precio Ref.</th>
          </tr>
        </thead>
        <tbody class="divide-y divide-gray-700/60">
          <tr><td class="py-3 px-4 text-white">San Valentín - La Libertad</td><td class="py-3 px-4 text-gray-400">Urbano</td><td class="py-3 px-4 text-right font-bold text-[#FACC15]">$1.00</td></tr>
          <tr><td class="py-3 px-4 text-white">Quíbor - Tintorero</td><td class="py-3 px-4 text-gray-400">Interurbano</td><td class="py-3 px-4 text-right font-bold text-[#FACC15]">$3.00</td></tr>
          <tr><td class="py-3 px-4 text-white">Quíbor - La Vigía (ruta extendida)</td><td class="py-3 px-4 text-gray-400">Urbano extendido</td><td class="py-3 px-4 text-right font-bold text-[#FACC15]">$3.00</td></tr>
          <tr><td class="py-3 px-4 text-white">Quíbor - El Tocuyo</td><td class="py-3 px-4 text-gray-400">Interurbano</td><td class="py-3 px-4 text-right font-bold text-[#FACC15]">$5.00</td></tr>
          <tr><td class="py-3 px-4 text-white">Barquisimeto - Quíbor</td><td class="py-3 px-4 text-gray-400">Interurbano</td><td class="py-3 px-4 text-right font-bold text-[#FACC15]">$6.00</td></tr>
        </tbody>
      </table>
    </section>

    <section id="pedir" class="bg-[#1F2937] border border-gray-700/80 rounded-2xl p-6 max-w-xl mx-auto">
      <h2 class="text-2xl font-extrabold text-white mb-4">Pide tu carrera en segundos</h2>
      <form id="rideForm" class="space-y-4">
        <input type="text" id="nombre" required placeholder="Tu nombre (Ej. Carlos Pérez)" class="w-full px-4 py-3 rounded-xl bg-[#111827] border border-gray-700 text-white" />
        <select id="servicio" class="w-full px-4 py-3 rounded-xl bg-[#111827] border border-gray-700 text-white">
          <option value="Traslado urbano">Traslado urbano (dentro de Quíbor)</option>
          <option value="Encomienda / Mandado">Encomienda / Mandado</option>
          <option value="Viaje fuera de Quíbor">Viaje fuera de Quíbor</option>
        </select>
        <input type="text" id="recogida" list="lugaresQuibor" required placeholder="Punto de recogida" class="w-full px-4 py-3 rounded-xl bg-[#111827] border border-gray-700 text-white" />
        <input type="text" id="destino" list="destinosQuibor" required placeholder="Destino" class="w-full px-4 py-3 rounded-xl bg-[#111827] border border-gray-700 text-white" />
        <datalist id="lugaresQuibor">
          <option value="Centro de Quíbor">
          <option value="El Rodeo">
          <option value="La Vigía">
          <option value="San Valentín">
          <option value="La Libertad">
        </datalist>
        <datalist id="destinosQuibor">
          <option value="Quíbor - Tintorero">
          <option value="Quíbor - La Vigía">
          <option value="Quíbor - El Tocuyo">
          <option value="Barquisimeto - Quíbor">
        </datalist>
        <button type="submit" class="w-full bg-[#FACC15] text-[#111827] font-extrabold py-3.5 rounded-xl">Enviar solicitud por WhatsApp</button>
      </form>
    </section>
  </main>

  <script>
    const waBase = 'https://wa.me/584245598203?text=';
    document.querySelectorAll('[data-wa-direct]').forEach((el) => {
      el.href = waBase + encodeURIComponent(el.getAttribute('data-wa-direct'));
      el.target = '_blank';
      el.rel = 'noopener noreferrer';
    });

    document.getElementById('rideForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const nombre = document.getElementById('nombre').value.trim();
      const servicio = document.getElementById('servicio').value;
      const recogida = document.getElementById('recogida').value.trim();
      const destino = document.getElementById('destino').value.trim();
      const msg = `Hola Moto Express Quíbor, soy ${nombre}. Servicio: ${servicio}. Recogida: ${recogida}. Destino: ${destino}.`;
      window.open(waBase + encodeURIComponent(msg), '_blank', 'noopener,noreferrer');
    });
  </script>
</body>
</html>
