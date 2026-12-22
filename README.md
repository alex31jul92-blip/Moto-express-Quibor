<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Moto Express Quíbor | Tu Moto Taxi de Confianza</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
    <!-- Tailwind Custom Configuration -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            yellow: '#FACC15',
                            yellowHover: '#EAB308',
                            dark: '#111827',
                            card: '#1F2937',
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-[#111827] text-gray-100 font-sans antialiased selection:bg-[#FACC15] selection:text-[#111827]">

    <!-- 1. BARRA DE NAVEGACIÓN FIJA -->
    <header class="fixed top-0 left-0 right-0 z-50 bg-[#111827]/95 backdrop-blur-md border-b border-gray-800">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16">
                <!-- Logo / Nombre -->
                <a href="#inicio" class="flex items-center gap-2.5 group">
                    <div class="w-9 h-9 rounded-xl bg-[#FACC15] flex items-center justify-center text-[#111827] shadow-lg shadow-yellow-500/20 group-hover:scale-105 transition-transform">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z"></path>
                        </svg>
                    </div>
                    <span class="font-extrabold text-lg tracking-tight text-white">
                        Moto <span class="text-[#FACC15]">Express</span>
                        <span class="hidden sm:inline text-gray-400 font-medium text-sm ml-1">Quíbor</span>
                    </span>
                </a>

                <!-- Enlaces de navegación (Escritorio) -->
                <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-300">
                    <a href="#servicios" class="hover:text-[#FACC15] transition-colors">Servicios</a>
                    <a href="#tarifas" class="hover:text-[#FACC15] transition-colors">Tarifas</a>
                    <a href="#pedir" class="hover:text-[#FACC15] transition-colors">Pedir Moto</a>
                    <a href="#seguridad" class="hover:text-[#FACC15] transition-colors">Seguridad</a>
                </nav>

                <!-- Botón rápido de WhatsApp en Navbar -->
                <div class="flex items-center gap-3">
                    <a href="#" data-wa-direct="Hola Moto Express Quíbor (0424-5598203), quiero pedir un servicio." 
                       class="inline-flex items-center gap-2 bg-[#FACC15] hover:bg-yellow-400 text-[#111827] font-bold text-xs sm:text-sm px-3.5 py-2 rounded-xl transition-all shadow-md shadow-yellow-500/10 active:scale-95">
                        <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24">
                            <path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824zm-3.423-14.416c-6.627 0-12 5.373-12 12s5.373 12 12 12 12-5.373 12-12-5.373-12-12-12zm.029 18.88c-1.161 0-2.305-.292-3.318-.844l-3.677.964.984-3.595c-.607-1.052-.927-2.246-.926-3.468.001-3.825 3.113-6.937 6.937-6.937 1.856.001 3.598.723 4.907 2.034 1.31 1.311 2.031 3.054 2.03 4.908-.001 3.825-3.113 6.938-6.937 6.938z"/>
                        </svg>
                        <span>0424-5598203</span>
                    </a>
                </div>
            </div>
        </div>
    </header>

    <!-- 2. SECCIÓN HERO (ENCABEZADO) -->
    <section id="inicio" class="pt-28 pb-16 sm:pt-36 sm:pb-24 px-4 sm:px-6 lg:px-8 relative overflow-hidden">
        <!-- Elemento decorativo de fondo -->
        <div class="absolute top-0 right-0 -mr-24 -mt-24 w-80 h-80 rounded-full bg-[#FACC15]/10 blur-3xl pointer-events-none"></div>
        <div class="absolute bottom-0 left-0 -ml-24 -mb-24 w-80 h-80 rounded-full bg-[#FACC15]/5 blur-3xl pointer-events-none"></div>

        <div class="max-w-4xl mx-auto text-center relative z-10">
            <!-- Etiqueta de ubicación -->
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-[#1F2937] border border-gray-700 text-[#FACC15] text-xs sm:text-sm font-semibold mb-6">
                <span class="w-2 h-2 rounded-full bg-[#FACC15] animate-pulse"></span>
                Servicio activo en Quíbor, Estado Lara
            </div>

            <h1 class="text-4xl sm:text-5xl md:text-6xl font-black text-white tracking-tight leading-tight mb-6">
                Tu moto taxi de confianza en <span class="text-[#FACC15]">Quíbor</span>
            </h1>

            <p class="text-lg sm:text-xl text-gray-300 max-w-2xl mx-auto mb-10 leading-relaxed">
                Llega rápido, seguro y puntual a tu destino. Traslados urbanos, encomiendas y viajes hacia Tintorero, Barquisimeto y El Tocuyo a un toque de WhatsApp.
            </p>

            <!-- Botones principales -->
            <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
                <a href="#" data-wa-direct="Hola Moto Express Quíbor, necesito una moto taxi ahora mismo." 
                   class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 bg-[#FACC15] hover:bg-yellow-400 text-[#111827] font-extrabold text-base px-8 py-4 rounded-2xl shadow-lg shadow-yellow-500/20 transition-all active:scale-95">
                    <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24">
                        <path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824zm-3.423-14.416c-6.627 0-12 5.373-12 12s5.373 12 12 12 12-5.373 12-12-5.373-12-12-12zm.029 18.88c-1.161 0-2.305-.292-3.318-.844l-3.677.964.984-3.595c-.607-1.052-.927-2.246-.926-3.468.001-3.825 3.113-6.937 6.937-6.937 1.856.001 3.598.723 4.907 2.034 1.31 1.311 2.031 3.054 2.03 4.908-.001 3.825-3.113 6.938-6.937 6.938z"/>
                    </svg>
                    Pedir Moto por WhatsApp
                </a>

                <a href="#tarifas" 
                   class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-[#1F2937] hover:bg-gray-700 border border-gray-700 text-white font-bold text-base px-8 py-4 rounded-2xl transition-all active:scale-95">
                    Ver Tarifas
                </a>
            </div>
        </div>
    </section>

    <!-- 3. SECCIÓN DE SERVICIOS -->
    <section id="servicios" class="py-16 sm:py-20 px-4 sm:px-6 lg:px-8 bg-[#1F2937]/40 border-y border-gray-800/80">
        <div class="max-w-6xl mx-auto">
            <div class="text-center max-w-2xl mx-auto mb-12">
                <h2 class="text-3xl sm:text-4xl font-extrabold text-white mb-3">Nuestros Servicios</h2>
                <p class="text-gray-400 text-base sm:text-lg">Soluciones rápidas de movilidad y envíos adaptadas a tu día a día.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <!-- Tarjeta 1: Traslados Urbanos -->
                <div class="bg-[#1F2937] border border-gray-700/80 rounded-2xl p-6 sm:p-8 hover:border-[#FACC15]/50 transition-all group">
                    <div class="w-12 h-12 rounded-xl bg-[#FACC15]/10 text-[#FACC15] flex items-center justify-center mb-5 group-hover:scale-110 transition-transform">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path>
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path>
                        </svg>
                    </div>
                    <h3 class="text-xl font-bold text-white mb-2">Traslados Urbanos</h3>
                    <p class="text-gray-400 leading-relaxed text-sm sm:text-base">
                        Carreras rápidas y seguras dentro de Quíbor. Te recogemos en tu casa, trabajo o comercio en pocos minutos.
                    </p>
                </div>

                <!-- Tarjeta 2: Encomiendas y Mandados -->
                <div class="bg-[#1F2937] border border-gray-700/80 rounded-2xl p-6 sm:p-8 hover:border-[#FACC15]/50 transition-all group">
                    <div class="w-12 h-12 rounded-xl bg-[#FACC15]/10 text-[#FACC15] flex items-center justify-center mb-5 group-hover:scale-110 transition-transform">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4"></path>
                        </svg>
                    </div>
                    <h3 class="text-xl font-bold text-white mb-2">Encomiendas y Mandados</h3>
                    <p class="text-gray-400 leading-relaxed text-sm sm:text-base">
                        ¿No puedes salir? Vamos por ti a la farmacia, buscamos tu comida, entregamos paquetes pequeños y hacemos diligencias.
                    </p>
                </div>

                <!-- Tarjeta 3: Viajes Interurbanos -->
                <div class="bg-[#1F2937] border border-gray-700/80 rounded-2xl p-6 sm:p-8 hover:border-[#FACC15]/50 transition-all group">
                    <div class="w-12 h-12 rounded-xl bg-[#FACC15]/10 text-[#FACC15] flex items-center justify-center mb-5 group-hover:scale-110 transition-transform">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M9 20l-5.447-2.724A1 1 0 013 16.382V5.618a1 1 0 011.447-.894L9 7m0 13l6-3m-6 3V7m6 10l4.553 2.276A1 1 0 0021 18.382V7.618a1 1 0 00-.553-.894L15 4m0 13V4m0 0L9 7"></path>
                        </svg>
                    </div>
                    <h3 class="text-xl font-bold text-white mb-2">Viajes Interurbanos</h3>
                    <p class="text-gray-400 leading-relaxed text-sm sm:text-base">
                        Traslados seguros hacia Tintorero, Barquisimeto, El Tocuyo y zonas cercanas. Consulta disponibilidad y acuerda tu viaje.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- 4. SECCIÓN DE ZONAS Y TARIFAS REFERENCIALES -->
    <section id="tarifas" class="py-16 sm:py-20 px-4 sm:px-6 lg:px-8">
        <div class="max-w-4xl mx-auto">
            <div class="text-center mb-10">
                <h2 class="text-3xl sm:text-4xl font-extrabold text-white mb-3">Zonas y Tarifas Referenciales</h2>
                <p class="text-gray-400 text-base sm:text-lg">Precios claros en dólares (o al cambio del día en Bs).</p>
            </div>

            <div class="bg-[#1F2937] border border-gray-700/80 rounded-2xl overflow-hidden shadow-xl">
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse">
                        <thead>
                            <tr class="bg-[#111827]/70 border-b border-gray-700 text-xs uppercase tracking-wider text-gray-400">
                                <th class="py-4 px-5 sm:px-6 font-semibold">Ruta / Destino</th>
                                <th class="py-4 px-5 sm:px-6 font-semibold">Tipo</th>
                                <th class="py-4 px-5 sm:px-6 font-semibold text-right">Precio Ref.</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-gray-700/60 text-sm sm:text-base">
                            <tr class="hover:bg-gray-800/40 transition-colors">
                                <td class="py-4 px-5 sm:px-6 font-medium text-white">San Valentín - La Libertad</td>
                                <td class="py-4 px-5 sm:px-6 text-gray-400">Urbano</td>
                                <td class="py-4 px-5 sm:px-6 text-right font-bold text-[#FACC15]">$1.00</td>
                            </tr>
                            <tr class="hover:bg-gray-800/40 transition-colors">
                                <td class="py-4 px-5 sm:px-6 font-medium text-white">Quíbor - Tintorero</td>
                                <td class="py-4 px-5 sm:px-6 text-gray-400">Interurbano</td>
                                <td class="py-4 px-5 sm:px-6 text-right font-bold text-[#FACC15]">$3.00</td>
                            </tr>
                            <tr class="hover:bg-gray-800/40 transition-colors">
                                <td class="py-4 px-5 sm:px-6 font-medium text-white">Quíbor - La Vigía (ruta extendida)</td>
                                <td class="py-4 px-5 sm:px-6 text-gray-400">Urbano extendido</td>
                                <td class="py-4 px-5 sm:px-6 text-right font-bold text-[#FACC15]">$3.00</td>
                            </tr>
                            <tr class="hover:bg-gray-800/40 transition-colors">
                                <td class="py-4 px-5 sm:px-6 font-medium text-white">Quíbor - El Tocuyo</td>
                                <td class="py-4 px-5 sm:px-6 text-gray-400">Interurbano</td>
                                <td class="py-4 px-5 sm:px-6 text-right font-bold text-[#FACC15]">$5.00</td>
                            </tr>
                            <tr class="hover:bg-gray-800/40 transition-colors">
                                <td class="py-4 px-5 sm:px-6 font-medium text-white">Barquisimeto - Quíbor</td>
                                <td class="py-4 px-5 sm:px-6 text-gray-400">Interurbano</td>
                                <td class="py-4 px-5 sm:px-6 text-right font-bold text-[#FACC15]">$6.00</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                <div class="bg-[#111827]/60 px-5 sm:px-6 py-4 border-t border-gray-700/80 text-xs sm:text-sm text-gray-400 flex items-start sm:items-center gap-2">
                    <svg class="w-4 h-4 text-[#FACC15] shrink-0 mt-0.5 sm:mt-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                    </svg>
                    <span>Tarifas referenciales. Los precios pueden variar ligeramente según la distancia exacta o el horario nocturno. Consulta el precio exacto por WhatsApp.</span>
                </div>
            </div>
        </div>
    </section>

    <!-- 5. FORMULARIO INTERACTIVO "PIDE TU CARRERA EN SEGUNDOS" -->
    <section id="pedir" class="py-16 sm:py-20 px-4 sm:px-6 lg:px-8 bg-[#1F2937]/40 border-y border-gray-800/80">
        <div class="max-w-xl mx-auto">
            <div class="text-center mb-8">
                <h2 class="text-3xl sm:text-4xl font-extrabold text-white mb-3">Pide tu carrera en segundos</h2>
                <p class="text-gray-400 text-sm sm:text-base">Llena los datos y te enviaremos directo a nuestro WhatsApp con tu solicitud lista.</p>
            </div>

            <form id="rideForm" class="bg-[#1F2937] border border-gray-700/80 rounded-2xl p-6 sm:p-8 shadow-2xl space-y-5">
                <!-- Nombre -->
                <div>
                    <label for="nombre" class="block text-sm font-semibold text-gray-200 mb-1.5">Tu nombre</label>
                    <input type="text" id="nombre" required placeholder="Ej. Carlos Pérez"
                           class="w-full px-4 py-3 rounded-xl bg-[#111827] border border-gray-700 text-white placeholder-gray-500 focus:outline-none focus:ring-2 focus:ring-[#FACC15] focus:border-transparent transition-all">
                </div>

                <!-- Tipo de servicio -->
                <div>
                    <label for="servicio" class="block text-sm font-semibold text-gray-200 mb-1.5">Tipo de servicio</label>
                    <select id="servicio" 
                            class="w-full px-4 py-3 rounded-xl bg-[#111827] border border-gray-700 text-white focus:outline-none focus:ring-2 focus:ring-[#FACC15] focus:border-transparent transition-all">
                        <option value="Traslado urbano">Traslado urbano (dentro de Quíbor)</option>
                        <option value="Encomienda / Mandado">Encomienda / Mandado</option>
                        <option value="Viaje fuera de Quíbor">Viaje fuera de Quíbor (Tintorero, Bqto, etc.)</option>
                    </select>
                </div>

                <!-- Punto de recogida -->
                <div>
                    <label for="recogida" class="block text-sm font-semibold text-gray-200 mb-1.5">Punto de recogida</label>
                    <input type="text" id="recogida" list="lugaresQuibor" required placeholder="Ej. Plaza Bolívar, Centro"
                           class="w-full px-4 py-3 rounded-xl bg-[#111827] border border-gray-700 text-white placeholder-gray-500 focus:outline-none focus:ring-2 focus:ring-[#FACC15] focus:border-transparent transition-all">
                    <datalist id="lugaresQuibor">
                        <option value="Centro de Quíbor">
                        <option value="El Rodeo">
                        <option value="La Vigía">
                        <option value="San Valentín">
                        <option value="La Libertad">
                        <option value="Hospital Baudilio Lara">
                        <option value="Mercado Municipal">
                    </datalist>
                </div>

                <!-- Destino -->
                <div>
                    <label for="destino" class="block text-sm font-semibold text-gray-200 mb-1.5">Destino</label>
                    <input type="text" id="destino" list="destinosQuibor" requi
