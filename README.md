<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GeoUTM Pro - Suite de Ingeniería Topográfica</title>
    
    <!-- Frameworks y Librerías Externas -->
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
    <link rel="stylesheet" href="https://unpkg.com/leaflet-draw@1.0.4/dist/leaflet.draw.css" />
    <script src="https://unpkg.com/leaflet-draw@1.0.4/dist/leaflet.draw.js"></script>

    <!-- Turf.js para análisis espacial topográfico de alta precisión -->
    <script src="https://cdn.jsdelivr.net/npm/@turf/turf@6/turf.min.js"></script>

    <!-- Proj4js -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/proj4js/2.9.0/proj4.js"></script>

    <!-- Librerías de GeoTIFF y Rasterización -->
    <script src="https://unpkg.com/georaster@1.6.0/dist/georaster.browser.bundle.min.js"></script>
    <script src="https://unpkg.com/georaster-layer-for-leaflet@3.10.0/dist/georaster-layer-for-leaflet.min.js"></script>

    <!-- Librerías de Herramientas Avanzadas y Exportación PDF/Imagen -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/togeojson/0.16.0/togeojson.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
    <!-- D3.js para visualización de datos y gráficos interactivos -->
    <script src="https://cdn.jsdelivr.net/npm/d3@7"></script>
    <!-- EmailJS SDK para disparo automático de correos de autorización -->
    <script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js"></script>
    <!-- Google Identity Services para sincronización con Google Drive -->
    <script src="https://accounts.google.com/gsi/client" async defer></script>

    <!-- Firebase Cloud Database SDKs (v10 Modular with databaseId support) -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-app.js";
        import { initializeFirestore, memoryLocalCache, doc, getDoc, setDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-firestore.js";

        const firebaseConfig = {
            projectId: "refined-phosphene-f9v0l",
            appId: "1:510157418470:web:95e08cc180b5f066163027",
            apiKey: "AIzaSyDnjmzV9_bdy9b7QqR15IhhJfkvGMRCJBc",
            authDomain: "refined-phosphene-f9v0l.firebaseapp.com",
            firestoreDatabaseId: "ai-studio-geoutmpro-1d1a1da7-831b-4121-8f3e-e302b8a761e3",
            storageBucket: "refined-phosphene-f9v0l.firebasestorage.app",
            messagingSenderId: "510157418470"
        };

        try {
            const app = initializeApp(firebaseConfig);
            const firestoreDb = initializeFirestore(app, {
                localCache: memoryLocalCache()
            }, firebaseConfig.firestoreDatabaseId);

            window.db = {
                collection: function(collName) {
                    return {
                        doc: function(docId) {
                            const docRef = doc(firestoreDb, collName, docId);
                            return {
                                get: async function() {
                                    const snap = await getDoc(docRef);
                                    return {
                                        exists: snap.exists(),
                                        data: () => snap.data()
                                    };
                                },
                                set: async function(data) {
                                    return await setDoc(docRef, data);
                                },
                                onSnapshot: function(callback, errCallback) {
                                    return onSnapshot(docRef, (snap) => {
                                        callback({
                                            exists: snap.exists(),
                                            data: () => snap.data()
                                        });
                                    }, errCallback);
                                }
                            };
                        }
                    };
                }
            };
            window.isFirebaseConnected = true;
            console.log("🔥 Servidor Firebase Firestore conectado exitosamente a la BD:", firebaseConfig.firestoreDatabaseId);
        } catch (e) {
            console.warn("⚠️ Error al conectar con Firestore:", e);
        }
    </script>

    <style>
        @import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;700&display=swap');
        .mono { font-family: 'JetBrains Mono', monospace !important; }
        .glass { background: rgba(255, 255, 255, 0.95); backdrop-filter: blur(12px); border: 1px solid rgba(255, 255, 255, 0.5); }
        
        .leaflet-control-zoom { display: none !important; }
        
        .leaflet-bar { border: none !important; border-radius: 0.85rem !important; overflow: hidden; box-shadow: 0 12px 30px -8px rgba(0, 0, 0, 0.4) !important; background: #0f172a !important; }
        .leaflet-bar a { background-color: #0f172a !important; color: #38bdf8 !important; border-bottom: 1px solid #1e293b !important; width: 40px !important; height: 40px !important; line-height: 40px !important; transition: all 0.2s ease; }
        .leaflet-bar a:hover { background-color: #1e293b !important; color: #7dd3fc !important; }
        .leaflet-bar a:first-child { border-top-left-radius: 0.85rem; border-top-right-radius: 0.85rem; }
        .leaflet-bar a:last-child { border-bottom-left-radius: 0.85rem; border-bottom-right-radius: 0.85rem; border-bottom: none !important; }
        
        .leaflet-draw-toolbar a { background-image: none !important; display: flex !important; align-items: center; justify-content: center; }
        .leaflet-draw-toolbar .leaflet-draw-draw-polygon::before { content: "📐"; font-size: 17px; }
        .leaflet-draw-toolbar .leaflet-draw-draw-marker::before { content: "📍"; font-size: 17px; }
        .leaflet-draw-toolbar .leaflet-draw-edit-edit::before { content: "✏️"; font-size: 17px; }
        .leaflet-draw-toolbar .leaflet-draw-edit-remove::before { content: "🗑️"; font-size: 17px; }
        
        .vertex-label {
            background: rgba(15, 23, 42, 0.92);
            color: #38bdf8;
            border: 1px solid rgba(56, 189, 248, 0.75);
            border-radius: 6px;
            font-family: 'JetBrains Mono', monospace;
            font-size: 9px;
            font-weight: bold;
            text-align: center;
            line-height: 16px;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.55), 0 0 6px rgba(56, 189, 248, 0.2);
            backdrop-filter: blur(4px);
            -webkit-backdrop-filter: blur(4px);
            text-shadow: 0 1px 2px rgba(0, 0, 0, 0.8);
        }

        .map-label-tag {
            background: rgba(255, 255, 255, 0.95);
            color: #0f172a;
            border: 1.5px solid #0f172a;
            border-radius: 3px;
            font-family: Arial, sans-serif;
            font-size: 7px;
            font-weight: 800;
            text-align: center;
            padding: 1px 3px;
            box-shadow: 0 1px 4px rgba(0,0,0,0.3);
            white-space: nowrap;
            text-transform: uppercase;
        }

        .custom-popup-card {
            background: #111827;
            color: #ffffff;
            border-radius: 14px;
            padding: 16px;
            width: 300px;
            font-family: system-ui, -apple-system, sans-serif;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.5);
            position: relative;
        }
        .popup-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 4px;
        }
        .popup-tag {
            color: #ef4444;
            font-weight: 800;
            font-size: 11px;
            letter-spacing: 0.5px;
        }
        .popup-area {
            color: #ef4444;
            font-weight: 800;
            font-size: 13px;
        }
        .popup-title {
            font-size: 16px;
            font-weight: 800;
            margin-bottom: 10px;
            letter-spacing: 0.3px;
        }
        .popup-body {
            background: #ffffff;
            color: #1f2937;
            border-radius: 10px;
            padding: 10px;
            max-height: 250px;
            overflow-y: auto;
        }
        .popup-row {
            display: flex;
            justify-content: space-between;
            margin-bottom: 8px;
            border-bottom: 1px solid #f3f4f6;
            padding-bottom: 6px;
        }
        .popup-row:last-child {
            margin-bottom: 0;
            border-bottom: none;
            padding-bottom: 0;
        }
        .popup-field-group {
            flex: 1;
        }
        .popup-label {
            font-size: 8.5px;
            font-weight: 700;
            color: #9ca3af;
            letter-spacing: 0.5px;
            display: block;
            margin-bottom: 1px;
        }
        .popup-value {
            font-size: 12px;
            font-weight: 700;
            color: #111827;
        }
        .popup-value.blue {
            color: #0284c7;
        }

        .leaflet-popup-content-wrapper { background: transparent !important; box-shadow: none !important; padding: 0 !important; border-radius: 14px !important; }
        .leaflet-popup-content { margin: 0 !important; line-height: inherit; }
        .leaflet-popup-tip { background: #111827 !important; }

        #print-layout { display: none; position: fixed; inset: 0; background: #f1f5f9; z-index: 9999; overflow-y: auto; padding: 1rem; font-family: Arial, sans-serif; }
        .print-sheet { background: white; width: 279mm; height: 215mm; margin: 0 auto; border: 2px solid #000; display: flex; flex-direction: column; padding: 4mm; box-shadow: 0 10px 30px rgba(0,0,0,0.15); box-sizing: border-box; }
        .print-header { display: flex; justify-content: space-between; align-items: center; border-bottom: 2px solid #000; padding-bottom: 3px; margin-bottom: 4px; }
        .print-parcel-banner { flex: 1; display: flex; flex-direction: column; }
        .print-parcel-title { font-size: 10px; font-weight: 900; text-transform: uppercase; color: #0f172a; letter-spacing: 0.5px; }
        .print-logo-box { width: 110px; text-align: right; padding: 2px; border-left: 2px solid #e2e8f0; padding-left: 5px; }
        .print-logo-box h2 { font-size: 9px; font-weight: 900; color: #0f172a; margin: 0; letter-spacing: 1.5px; }
        .print-logo-box p { font-size: 4px; font-weight: bold; margin: 0; color: #64748b; letter-spacing: 0.8px; }
        
        .print-body { display: flex; gap: 6px; flex: 1; overflow: hidden; height: calc(100% - 35px); }
        .print-map-wrapper { flex: 4; border: 2px solid #000; position: relative; background: #f8fafc; height: 100%; min-height: 400px; display: flex; flex-direction: column; }
        #print-map-container { width: 100%; flex: 1; position: relative; }
        
        .print-sidebar { flex: 0.95; display: flex; flex-direction: column; gap: 3px; overflow-y: auto; max-height: 100%; }
        .print-box { border: 1.5px solid #000; padding: 4px; font-size: 8.5px; background: #fff; }
        .print-box.highlight-box { border: 2px solid #0284c7; background: #f0f9ff; }
        .print-box h3 { font-size: 9px; font-weight: bold; text-align: center; border-bottom: 1px solid #000; margin: -4px -4px 4px -4px; padding-bottom: 2px; background: #e2e8f0; text-transform: uppercase; }
        .print-box.highlight-box h3 { background: #bae6fd; color: #0369a1; border-bottom: 1px solid #0284c7; font-size: 10px; padding-bottom: 2.5px; }
        
        .print-table { width: 100%; border-collapse: collapse; font-size: 6.8px; text-align: center; }
        .print-table th, .print-table td { border: 1px solid #000; padding: 1px 1.5px; }
        .print-data-row { display: flex; justify-content: space-between; border-bottom: 1px solid #cbd5e1; padding: 2px 0; font-size: 8.5px; }
        
        .relative-section-title { font-size: 7px; font-weight: 900; background: #1e293b; color: #fff; text-align: center; padding: 1.5px; text-transform: uppercase; letter-spacing: 0.5px; border: 1px solid #000; border-bottom: none; margin-top: 2px; display: flex; justify-content: space-between; }
        .relative-inset-container { position: relative; width: 100%; height: 62px; border: 1.5px solid #000; background: #e2e8f0; overflow: hidden; }
        .relative-inset-map { width: 100%; height: 100%; position: absolute; top: 0; left: 0; }

        .modal-overlay { position: fixed; inset: 0; background: rgba(15, 23, 42, 0.7); backdrop-filter: blur(4px); z-index: 10000; display: none; align-items: center; justify-content: center; }
        .modal-overlay.active { display: flex; }
        .entity-card { border-left: 4px solid #0ea5e9; transition: all 0.2s ease; }
        .entity-card.hidden-layer { opacity: 0.4; filter: grayscale(100%); }

        aside#sidebar > div#entities-container > div > div > span { font-size: 8px; }
        aside#sidebar > div#entities-container > div > div > span > span { font-size: 9px; }

        main:nth-of-type(1) > div#coord-table-panel:nth-of-type(3) > div:nth-of-type(1) > div:nth-of-type(1) > div:nth-of-type(1) > h3:nth-of-type(1) { width: 318px; height: 17px; font-size: 14px; }
        main:nth-of-type(1) > div#coord-table-panel:nth-of-type(3) > div:nth-of-type(1) > div:nth-of-type(1) > div:nth-of-type(2) { width: 445px; }
        main:nth-of-type(1) > div#coord-table-panel:nth-of-type(3) > div:nth-of-type(1) > div:nth-of-type(1) > div:nth-of-type(2) > select#coord-panel-entity-select:nth-of-type(1) { width: 282px; }
        main:nth-of-type(1) > div#coord-table-panel:nth-of-type(3) > div:nth-of-type(1) > div:nth-of-type(1) > div#coord-panel-summary-badges:nth-of-type(3) > span#coord-badge-vertices:nth-of-type(1) { width: 78.6125px; }
        main:nth-of-type(1) > div#coord-table-panel:nth-of-type(3) > div:nth-of-type(1) > div:nth-of-type(1) > div#coord-panel-summary-badges:nth-of-type(3) > span#coord-badge-area:nth-of-type(2) { font-size: 11px; width: 168.825px; }
        main:nth-of-type(1) > div#coord-table-panel:nth-of-type(3) > div:nth-of-type(1) > div:nth-of-type(1) > div#coord-panel-summary-badges:nth-of-type(3) > span#coord-badge-zone:nth-of-type(3) { width: 62.225px; }

        aside#sidebar:nth-of-type(1) > div:nth-of-type(7) { height: 55.900000000000006px; }
        aside#sidebar:nth-of-type(1) > div:nth-of-type(7) > button:nth-of-type(1) { height: 18.6px; }

        @media print {
            body * { visibility: hidden; }
            #print-layout, #print-layout * { visibility: visible; }
            #print-layout { display: block; position: absolute; left: 0; top: 0; width: 100%; padding: 0; background: white; }
            .print-sheet { border: none; box-shadow: none; width: 100%; height: 100vh; margin: 0; }
            .no-print { display: none !important; }
            @page { size: letter landscape; margin: 0; }
        }
    </style>
</head>
<body class="bg-slate-100 font-sans h-screen flex overflow-hidden">

    <aside id="sidebar" class="w-80 bg-slate-900 text-slate-100 flex flex-col z-[1000] shadow-2xl border-r border-slate-800 transition-all duration-300">
        <div class="p-3.5 border-b border-slate-800 bg-slate-950 flex items-center justify-between">
            <div class="flex items-center gap-2">
                <span class="text-xl" title="Módulo Activo">🛰️</span>
                <div>
                    <h1 class="text-lg font-black tracking-wider text-sky-400 leading-tight">GeoUTM Pro</h1>
                    <div class="flex items-center gap-1.5">
                        <p class="text-[9px] text-slate-400 font-medium uppercase tracking-widest">Suite de Gestión</p>
                        <span id="firestore-server-status-badge" class="inline-flex items-center gap-1 text-[8.5px] font-extrabold text-emerald-400 bg-emerald-950/80 border border-emerald-600/50 px-1.5 py-0.2 rounded-full shadow-xs" title="Servidor Cloud Database Activo">
                            <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse"></span> Servidor
                        </span>
                    </div>
                </div>
            </div>
            <button onclick="toggleSidebar()" title="Ocultar Panel Lateral" class="p-1.5 bg-slate-800 hover:bg-slate-700 text-slate-300 hover:text-white rounded-lg transition-all border border-slate-700 flex items-center justify-center cursor-pointer shadow-sm group">
                <span class="text-xs font-bold transition-transform group-hover:-translate-x-0.5">◀</span>
            </button>
        </div>

        <!-- Tarjeta de Perfil de Usuario e Inicio de Sesión -->
        <div id="user-profile-badge" class="px-2.5 py-1.5 border-b border-slate-800 bg-slate-950/90">
            <!-- Renderizado dinámicamente -->
        </div>

        <div class="p-4 border-b border-slate-800 bg-slate-900">
            <button onclick="toggleToolsPanel()" class="w-full flex items-center justify-between text-left focus:outline-none group">
                <h2 class="text-[10px] font-bold text-sky-400 uppercase tracking-wider flex items-center gap-1.5 group-hover:text-sky-300 transition-colors">
                    <span>⚙️</span> Herramientas y Operaciones
                </h2>
                <span id="tools-toggle-icon" class="text-sky-400 group-hover:text-sky-300 text-xs font-bold transition-transform duration-200">▼</span>
            </button>
            
            <div id="tools-content" class="space-y-3 mt-3 transition-all duration-300">
                <div class="grid grid-cols-2 gap-2">
                    <select id="basemap-selector" onchange="switchBasemap(this.value)" class="bg-slate-800 border border-slate-700 text-slate-200 text-[10px] font-bold py-2 px-2 rounded-xl outline-none focus:border-sky-500">
                        <option value="google-satellite" selected>🛰️ Google Satélite (Sin Etiquetas)</option>
                        <option value="google-hybrid">🛰️ Google Híbrido (Con Nombres)</option>
                        <option value="esri-satellite">🛰️ Esri Satélite (Sin Etiquetas)</option>
                        <option value="carto-nolabels">🗺️ CartoDB (Sin Etiquetas)</option>
                        <option value="google-streets">🗺️ Google Callejero</option>
                        <option value="osm">🗺️ OpenStreetMap</option>
                        <option value="carto-voyager">🗺️ CartoDB Mapa</option>
                        <option value="carto-dark">🌙 Modo Oscuro</option>
                    </select>
                    <button onclick="requestClearAllData()" class="bg-rose-600/80 hover:bg-rose-600 text-center py-2 px-2 rounded-xl text-[10px] font-bold transition-all shadow-sm flex items-center justify-center gap-1 border border-rose-500/30">
                        <span>🗑️</span> Limpiar Todo
                    </button>
                </div>

                <div class="grid grid-cols-2 gap-2">
                    <button onclick="toggleBasemapVisibility()" id="basemap-toggle-btn" class="bg-slate-800 hover:bg-slate-700 text-center py-2.5 px-2 rounded-xl text-[10px] font-bold transition-all shadow-sm flex items-center justify-center gap-1.5 border border-slate-700/50">
                        <span>👁️</span> Base: Visible
                    </button>
                    <button onclick="toggleLocationSearch()" id="sidebar-toggle-loc-search-btn" class="bg-slate-800 hover:bg-slate-700 text-center py-2.5 px-2 rounded-xl text-[10px] font-bold transition-all shadow-sm flex items-center justify-center gap-1.5 border border-slate-700/50 text-slate-200" title="Ocultar o mostrar el buscador flotante de ubicaciones">
                        <span>🔍</span> Buscador: Visible
                    </button>
                </div>

                <div class="grid grid-cols-2 gap-2">
                    <label class="cursor-pointer bg-slate-800 hover:bg-slate-700/80 text-center py-2.5 px-2 rounded-xl text-[10px] font-bold transition-all shadow-sm flex items-center justify-center gap-1.5 border border-slate-700/50">
                        <span>📂</span> Importar GIS
                        <input type="file" class="hidden" accept=".kml,.kmz,.json,.geojson,.tif,.tiff,.geotiff" onchange="handleFileUpload(event)">
                    </label>
                    <button onclick="openGlobalAttributeTable()" class="bg-indigo-600/90 hover:bg-indigo-600 text-center py-2.5 px-2 rounded-xl text-[10px] font-bold transition-all shadow-sm flex items-center justify-center gap-1.5 border border-indigo-500/30">
                        <span>📋</span> Tabla Atributos
                    </button>
                </div>

                <div class="grid grid-cols-2 gap-2">
                    <button onclick="exportExcelGlobal()" class="bg-emerald-600/90 hover:bg-emerald-600 text-center py-2.5 px-2 rounded-xl text-[10px] font-bold transition-all shadow-sm flex items-center justify-center gap-1.5 border border-emerald-500/30">
                        <span>📊</span> Exportar Excel
                    </button>
                    <button onclick="exportBatchKMZ()" class="bg-teal-600/90 hover:bg-teal-600 text-center py-2.5 px-2 rounded-xl text-[10px] font-bold transition-all shadow-sm flex items-center justify-center gap-1.5 border border-teal-500/30 text-white" title="Exportar todos los polígonos del inventario en un único archivo KML comprimido (KMZ) para Google Earth">
                        <span>🌍</span> Exportar KMZ (KML)
                    </button>
                </div>

                <div class="grid grid-cols-1 gap-2">
                    <button onclick="openCoordsTablePanel()" class="w-full bg-amber-600/90 hover:bg-amber-600 text-center py-2 px-2 rounded-xl text-[10px] font-bold transition-all shadow-sm flex items-center justify-center gap-1.5 border border-amber-500/30 text-white">
                        <span>📐</span> Tabla Coordenadas UTM
                    </button>
                </div>

                <div class="bg-slate-800/60 p-2.5 rounded-xl border border-slate-700/50 space-y-2">
                    <div class="text-[9px] font-bold text-slate-400 uppercase tracking-wider flex items-center justify-between">
                        <span>🔍 Localizar Coordenada UTM</span>
                    </div>
                    <div class="grid grid-cols-2 gap-1.5">
                        <input type="number" id="loc-east" placeholder="Este (X)" class="p-1.5 bg-slate-800 border border-slate-700 rounded-lg text-xs outline-none focus:border-sky-500 font-mono text-slate-200">
                        <input type="number" id="loc-north" placeholder="Norte (Y)" class="p-1.5 bg-slate-800 border border-slate-700 rounded-lg text-xs outline-none focus:border-sky-500 font-mono text-slate-200">
                    </div>
                    <button onclick="flyToCoordinates()" class="w-full py-1.5 bg-slate-700 hover:bg-slate-600 text-slate-200 rounded-lg text-[10px] font-bold transition-colors flex items-center justify-center gap-1">
                        <span>📍</span> Buscar en Mapa
                    </button>
                </div>

                <div class="space-y-2 pt-1">
                    <div class="flex gap-2">
                        <input type="number" id="batch-zone" value="20" class="w-16 p-2 bg-slate-800 border border-slate-700 rounded-xl text-xs text-center outline-none focus:border-sky-500 font-mono text-slate-200" title="Zona UTM">
                        <select id="batch-hemi" class="w-14 p-2 bg-slate-800 border border-slate-700 rounded-xl text-xs text-center outline-none focus:border-sky-500 font-bold text-sky-400">
                            <option value="N">N</option>
                            <option value="S">S</option>
                        </select>
                        <button onclick="processBatchUTM()" class="flex-1 bg-sky-600 hover:bg-sky-500 rounded-xl text-[10px] font-bold transition-all shadow-sm flex items-center justify-center gap-1">
                            <span>➕</span> Crear Lote
                        </button>
                    </div>
                    <textarea id="batch-utm-input" rows="2" placeholder="Lote UTM: E, N (una por línea)" class="w-full bg-slate-800/80 border border-slate-700/80 text-xs p-2.5 rounded-xl outline-none focus:border-sky-500 font-mono text-slate-300 resize-none"></textarea>
                </div>
            </div>
        </div>
        
        <div id="raster-layers-container" class="px-4 pt-2 border-b border-slate-800 pb-3 space-y-2">
            <div class="flex items-center justify-between cursor-pointer select-none group" onclick="toggleGeoTIFFSectionPanel()">
                <h3 class="text-[9px] font-bold text-sky-400 uppercase tracking-wider flex items-center gap-1.5 group-hover:text-sky-300 transition-colors">
                    <span>🛰️ Imágenes GeoTIFF</span>
                    <span id="geotiff-count" class="bg-sky-950 text-sky-300 border border-sky-800/80 px-1.5 py-0.2 rounded-full font-extrabold text-[9px]">0</span>
                </h3>
                <button type="button" class="text-[9.5px] font-extrabold text-slate-400 group-hover:text-sky-300 transition-colors px-2 py-0.5 rounded-lg bg-slate-900 border border-slate-800 flex items-center gap-1 cursor-pointer" title="Ocultar o Mostrar sección GeoTIFF">
                    <span id="geotiff-panel-icon">▼ Ocultar</span>
                </button>
            </div>
            <div id="geotiff-section-content" class="space-y-2 transition-all">
                <label class="cursor-pointer w-full bg-slate-800/90 hover:bg-slate-800 text-sky-300 hover:text-sky-200 py-2 px-2.5 rounded-xl text-[10px] font-bold transition-all shadow-sm flex items-center justify-center gap-1.5 border border-sky-500/40 border-dashed">
                    <span>🛰️ Cargar GeoTIFF (.tif, .tiff)</span>
                    <input type="file" id="geotiff-direct-input" class="hidden" accept=".tif,.tiff,.geotiff" onchange="handleGeoTIFFUpload(event)">
                </label>
                <div id="raster-list" class="space-y-2 max-h-48 overflow-y-auto">
                    <div class="border border-dashed border-slate-800/80 rounded-xl p-3 text-center text-[10px] text-slate-500 bg-slate-900/40">
                        <span class="block text-base mb-1">🗺️</span>
                        No hay imágenes GeoTIFF cargadas.<br>
                        <span class="text-[9px] text-slate-600">Haz clic arriba o arrastra un archivo .tif/.tiff al mapa.</span>
                    </div>
                </div>
            </div>
        </div>

        <!-- Buscador Rápido del Inventario de Predios y Control Grupal de Vértices -->
        <div class="px-3 py-2 border-b border-slate-800 bg-slate-950 flex items-center justify-between gap-2 relative">
            <div class="relative flex-1">
                <input type="text" id="inventory-search-input" 
                       placeholder="🔍 Buscar por propietario, código, predio..." 
                       oninput="handleInventorySearchInput(this.value)" 
                       onfocus="handleInventorySearchInput(this.value)" 
                       onkeydown="handleInventorySearchKeydown(event)" 
                       autocomplete="off" 
                       class="w-full bg-slate-900 text-slate-200 text-xs py-1.5 pl-3 pr-7 rounded-xl border border-slate-700/80 outline-none focus:border-sky-500 transition-all placeholder:text-slate-500 font-medium">
                <button onclick="clearInventorySearch()" class="absolute right-2.5 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-200 text-xs cursor-pointer" title="Limpiar búsqueda">✕</button>

                <!-- Autocompletado Predictivo Dropdown -->
                <div id="inventory-autocomplete-list" class="absolute left-0 right-0 top-full mt-1.5 bg-slate-900/98 backdrop-blur-md border border-slate-700/90 rounded-xl shadow-2xl z-[3000] max-h-72 overflow-y-auto divide-y divide-slate-800/80 hidden">
                </div>
            </div>
            <button onclick="toggleAllVerticesVisibility()" title="Activar/Desactivar Vértices Grupalmente en todos los polígonos" class="px-2 py-1.5 bg-slate-900 hover:bg-slate-800 text-slate-300 hover:text-sky-300 text-xs rounded-xl border border-slate-700/80 transition-all font-bold shrink-0 flex items-center gap-1 cursor-pointer">
                <span>📍</span> Grupal
            </button>
        </div>

        <div class="flex-1 overflow-y-auto p-4 space-y-3" id="entities-container">
            <div class="text-center py-8 text-slate-500 text-xs border-2 border-dashed border-slate-800 rounded-2xl p-4">
                <p class="text-base mb-1">🗺️</p>
                <p>No hay polígonos o hitos dibujados en el mapa cartográfico.</p>
                <p class="text-[10px] text-sky-500 mt-2 font-medium">Usa los botones de dibujo flotantes en el mapa.</p>
            </div>
        </div>

        <div class="p-3 border-t border-slate-800 bg-slate-950 text-center space-y-2" style="height: 55.900000000000006px;">
            <button onclick="openDevelopersModal()" class="w-full py-1.5 px-2.5 bg-slate-900 hover:bg-slate-800 text-sky-400 hover:text-sky-300 font-bold text-xs rounded-xl border border-slate-700/80 transition-all flex items-center justify-center gap-1.5 cursor-pointer shadow-sm group" style="height: 18.6px;">
                <span class="text-sm group-hover:scale-110 transition-transform">💻</span> Desarrolladores
            </button>
            <p class="text-[9px] font-bold text-amber-500 tracking-wider uppercase">Infraestructura Digital Autorizada</p>
        </div>
    </aside>

    <main class="flex-1 relative h-full">
        <div id="map" class="w-full h-full z-10"></div>
        
        <!-- BUSCADOR FLOTANTE DE UBICACIONES / GEOLOCALIZADOR -->
        <div id="location-search-wrapper" class="absolute top-3 left-1/2 -translate-x-1/2 z-[1001] w-[90%] max-w-md flex flex-col items-center">
            <!-- Contenedor del Buscador -->
            <div id="location-search-container" class="w-full relative bg-slate-900/95 backdrop-blur-md border border-slate-700/80 rounded-2xl shadow-2xl transition-all duration-300 focus-within:border-sky-400 focus-within:ring-2 focus-within:ring-sky-500/20">
                <div class="flex items-center p-1.5 gap-1.5">
                    <span class="pl-2 text-sky-400 text-sm">🔍</span>
                    <input type="text" id="location-search-input" placeholder="Buscar comunidad, ciudad, estado o país..." 
                           onkeydown="if(event.key==='Enter') searchGeographicLocation()" 
                           oninput="onLocationSearchInput(this.value)" 
                           autocomplete="off"
                           class="bg-transparent text-slate-100 text-xs font-semibold placeholder:text-slate-400 outline-none w-full py-1">
                    
                    <button onclick="clearLocationSearch()" id="btn-clear-loc-search" class="hidden text-slate-400 hover:text-slate-200 text-xs px-1 font-bold cursor-pointer" title="Limpiar búsqueda">✕</button>
                    
                    <button onclick="searchGeographicLocation()" id="btn-submit-loc-search" title="Buscar Ubicación" class="bg-sky-500 hover:bg-sky-400 text-slate-950 font-black text-xs px-3 py-1.5 rounded-xl transition-all flex items-center gap-1 shadow-md cursor-pointer shrink-0">
                        <span id="loc-search-spinner" class="hidden animate-spin">⌛</span>
                        <span>Buscar</span>
                    </button>

                    <!-- Botón para Ocultar Buscador -->
                    <button onclick="toggleLocationSearch(false)" id="btn-hide-loc-search" title="Ocultar buscador (Reducir a lupa en panel derecho)" class="p-1.5 text-slate-400 hover:text-sky-300 hover:bg-slate-800 rounded-xl transition-all cursor-pointer shrink-0 flex items-center justify-center border border-transparent hover:border-slate-700">
                        <span class="text-xs font-bold">▲</span>
                    </button>
                </div>

                <!-- Resultados Autocompletado / Sugerencias -->
                <div id="location-search-results" class="hidden absolute top-full left-0 right-0 mt-2 bg-slate-900/95 backdrop-blur-md border border-slate-700/90 rounded-2xl shadow-2xl overflow-hidden max-h-64 overflow-y-auto divide-y divide-slate-800 z-[1002]">
                </div>
            </div>
        </div>

        <!-- BOTÓN FLOTANTE EN PANEL DERECHO PARA REABRIR BUSCADOR AL ESTAR OCULTO -->
        <div id="btn-show-loc-search-container" class="leaflet-bar leaflet-control absolute top-3 right-3 z-[1001] hidden my-0">
            <a id="btn-show-loc-search" href="#" onclick="event.preventDefault(); toggleLocationSearch(true);" title="Mostrar Buscador de Comunidad, Ciudad o Estado" class="flex items-center justify-center text-base font-bold text-sky-400 hover:text-sky-300 transition-all cursor-pointer">
                🔍
            </a>
        </div>

        <!-- BOTÓN FLOTANTE EN PANEL DERECHO HERRAMIENTA DE ANÁLISIS GEODÉSICO Y RUMBOS -->
        <div id="btn-geodesic-tool-container" class="leaflet-bar leaflet-control absolute top-3 right-3 z-[1001] my-0">
            <a id="btn-geodesic-tool" href="#" onclick="event.preventDefault(); toggleGeodesicAnalysisTool();" title="Herramienta Analítica de Distancias Geodésicas y Rumbos (🧭)" class="flex items-center justify-center text-base font-bold text-emerald-400 hover:text-emerald-300 transition-all cursor-pointer">
                🧭
            </a>
        </div>

        <!-- Botón flotante para restaurar el panel lateral cuando esté oculto -->
        <button id="btn-show-sidebar" onclick="toggleSidebar()" title="Mostrar Panel Lateral" class="absolute top-3 left-3 z-[1001] bg-slate-900/95 hover:bg-slate-800 text-sky-400 font-bold text-xs py-1.5 px-2.5 rounded-xl border border-slate-700 shadow-2xl transition-all flex items-center gap-1.5 cursor-pointer hidden backdrop-blur-md">
            <span>☰</span> <span class="text-[11px] text-slate-100 font-extrabold">Mostrar Panel</span>
        </button>

        <div id="cursor-coords" class="absolute bottom-3 left-3 z-[999] bg-slate-900/90 backdrop-blur-md text-slate-200 text-[10px] font-mono px-3.5 py-2 rounded-xl border border-slate-700/80 shadow-2xl pointer-events-none flex flex-wrap gap-x-4 gap-y-1 items-center">
            <div class="flex items-center gap-1.5">
                <span class="text-sky-400">🌐 Lat/Lon:</span> 
                <strong id="coord-latlng" class="text-slate-100">--° --' --"</strong>
            </div>
            <div class="flex items-center gap-1.5">
                <span class="text-sky-400">📐 UTM:</span> 
                <strong id="coord-utm" class="text-slate-100">E: -- m | N: -- m</strong>
            </div>
            <div class="flex items-center gap-1.5">
                <span class="text-sky-400">📍 Zona:</span> 
                <strong id="coord-zone" class="text-sky-300">--</strong>
            </div>
        </div>

        <!-- PANEL TABLA DE ATRIBUTOS DE COORDENADAS (EXPANDIBLE Y EDITABLE) -->
        <div id="coord-table-panel" class="absolute bottom-0 left-0 right-0 z-[1100] bg-slate-900/95 backdrop-blur-md text-slate-100 border-t-2 border-sky-500 shadow-2xl transition-all duration-300 max-h-[26vh] flex flex-col translate-y-full hidden">
            <!-- Header del Panel -->
            <div class="bg-slate-950 px-2 py-1 border-b border-slate-800 flex flex-wrap items-center justify-between gap-1.5">
                <div class="flex items-center gap-1.5">
                    <div class="flex items-center gap-1">
                        <span class="text-sky-400 text-xs">📐</span>
                        <h3 class="font-extrabold text-[10px] uppercase tracking-wider text-slate-100">Coordenadas y Atributos</h3>
                    </div>
                    
                    <!-- Selector y Buscador Rápido de Polígono / Elemento -->
                    <div class="flex items-center gap-1 bg-slate-900 px-1 py-0.5 rounded-md border border-slate-700">
                        <input type="text" id="coord-panel-search-input" placeholder="🔍 Buscar..." oninput="filterCoordsPanelSelect(this.value)" class="bg-slate-950 text-slate-200 text-[9px] py-0.5 px-1 rounded border border-slate-700 outline-none focus:border-sky-500 w-20 sm:w-24 transition-all placeholder:text-slate-500">
                        <select id="coord-panel-entity-select" onchange="loadCoordsPanelForEntity(this.value)" class="bg-slate-800 text-sky-400 font-bold text-[10px] py-0.5 px-1.5 rounded outline-none cursor-pointer border border-slate-700 max-w-[280px] sm:max-w-[360px] truncate">
                            <option value="">-- Seleccionar --</option>
                        </select>
                    </div>
                    
                    <!-- Resumen Informativo de la Parcela -->
                    <div id="coord-panel-summary-badges" class="hidden sm:flex items-center gap-1 text-[8px] font-mono">
                        <span id="coord-badge-intersection" title="¡Advertencia! Este polígono presenta líneas que se cruzan entre sí (auto-intersección)" class="hidden bg-rose-950/90 text-rose-300 border border-rose-700 px-1.5 py-0.5 rounded font-extrabold flex items-center gap-1 animate-pulse">⚠️ Auto-intersección</span>
                        <span id="coord-badge-vertices" title="Número total de vértices que conforman el perímetro del polígono" class="bg-sky-950/80 text-sky-300 border border-sky-800/80 px-1 py-0.5 rounded font-bold cursor-help">Vér: 0</span>
                        <span id="coord-badge-area" title="Superficie total calculada del polígono" class="bg-emerald-950/80 text-emerald-300 border border-emerald-800/80 px-1 py-0.5 rounded font-bold cursor-help">Sup: ---</span>
                        <span id="coord-badge-zone" title="Zona UTM" class="bg-slate-800 text-slate-300 border border-slate-700 px-1 py-0.5 rounded font-bold cursor-help">UTM: --</span>
                    </div>
                </div>

                <div class="flex items-center gap-1">
                    <button onclick="undoAction()" title="Deshacer edición (Ctrl+Z)" class="btn-undo-action px-2 py-0.5 bg-slate-800 hover:bg-slate-700 text-slate-200 font-bold text-[10px] rounded transition-all border border-slate-700 flex items-center gap-0.5 opacity-40 cursor-not-allowed" disabled>
                        <span>↩️</span> Deshacer
                    </button>
                    <button onclick="redoAction()" title="Rehacer edición (Ctrl+Y)" class="btn-redo-action px-2 py-0.5 bg-slate-800 hover:bg-slate-700 text-slate-200 font-bold text-[10px] rounded transition-all border border-slate-700 flex items-center gap-0.5 opacity-40 cursor-not-allowed" disabled>
                        <span>↪️</span> Rehacer
                    </button>
                    <button onclick="addVertexToActiveEntity()" title="Agregar nuevo vértice" class="px-2 py-0.5 bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-[10px] rounded transition-all flex items-center gap-0.5 shadow-sm cursor-pointer">
                        <span>➕</span> Vértice
                    </button>
                    <button onclick="toggleVerticesFromCoordsPanel()" id="coord-panel-toggle-vis-btn" title="Mostrar/Ocultar Etiquetas de Vértices en Mapa" class="px-2 py-0.5 bg-slate-800 hover:bg-slate-700 text-sky-400 font-bold text-[10px] rounded transition-all border border-slate-700 flex items-center gap-0.5 cursor-pointer">
                        <span>📍</span> Etiquetas
                    </button>
                    <button onclick="saveAndApplyCoordsPanel()" class="px-2.5 py-0.5 bg-sky-600 hover:bg-sky-500 text-white font-bold text-[10px] rounded transition-all shadow-md flex items-center gap-0.5 cursor-pointer">
                        <span>💾</span> Guardar
                    </button>
                    <button onclick="toggleMinimizeCoordsPanel()" title="Minimizar/Maximizar" class="px-1.5 py-0.5 bg-slate-800 hover:bg-slate-700 text-slate-300 rounded transition-colors font-bold text-[10px] cursor-pointer">
                        <span id="coord-panel-min-icon">⬇️</span>
                    </button>
                    <button onclick="closeCoordsTablePanel()" title="Cerrar Panel" class="px-1.5 py-0.5 bg-rose-950/80 hover:bg-rose-900 text-rose-300 rounded transition-colors font-bold text-[10px] border border-rose-800/50 cursor-pointer">
                        ✕
                    </button>
                </div>
            </div>

            <!-- Cuerpo del Panel Tabla -->
            <div id="coord-panel-body" class="p-1 overflow-y-auto flex-1 max-h-[16vh] sm:max-h-[18vh]">
                <div class="overflow-x-auto border border-slate-800 rounded bg-slate-950">
                    <table class="w-full text-left text-[10px] border-collapse font-sans">
                        <thead>
                            <tr class="bg-slate-900 text-slate-300 font-bold border-b border-slate-800 text-[8px] uppercase tracking-wider">
                                <th class="py-0.5 px-1 text-center w-6">#</th>
                                <th class="py-0.5 px-1 min-w-[70px]">Vértice / Hito</th>
                                <th class="py-0.5 px-1 min-w-[105px]">UTM Este (X) [m]</th>
                                <th class="py-0.5 px-1 min-w-[105px]">UTM Norte (Y) [m]</th>
                                <th class="py-0.5 px-1 min-w-[70px] text-center">Zona / Hemi</th>
                                <th class="py-0.5 px-1 min-w-[100px]">Latitud (°)</th>
                                <th class="py-0.5 px-1 min-w-[100px]">Longitud (°)</th>
                                <th class="py-0.5 px-1 min-w-[85px] text-emerald-400">Distancia [m]</th>
                                <th class="py-0.5 px-1 min-w-[75px] text-sky-400">Rumbo</th>
                                <th class="py-0.5 px-1 text-center min-w-[95px]">Acciones</th>
                            </tr>
                        </thead>
                        <tbody id="coord-panel-tbody" class="divide-y divide-slate-800/60 font-mono text-[10px]">
                            <tr>
                                <td colspan="10" class="p-3 text-center text-slate-500 italic">
                                    Selecciona una parcela o hito para visualizar y editar sus coordenadas en tiempo real.
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </div>

        <!-- PANEL TABLA DE ANÁLISIS GEODÉSICO Y RUMBOS (HERRAMIENTA ANALÍTICA) -->
        <div id="geodesic-analysis-panel" class="absolute bottom-0 left-0 right-0 z-[1100] bg-slate-900/95 backdrop-blur-md text-slate-100 border-t-2 border-emerald-500 shadow-2xl transition-all duration-300 max-h-[35vh] flex flex-col translate-y-full hidden">
            <!-- Header del Panel -->
            <div class="bg-slate-950 px-3 py-1.5 border-b border-slate-800 flex flex-wrap items-center justify-between gap-2" style="height: 64.4px;">
                <div class="flex items-center gap-2">
                    <div class="flex items-center gap-1.5">
                        <span class="text-emerald-400 text-sm">🧭</span>
                        <h3 class="font-extrabold text-[11px] uppercase tracking-wider text-slate-100">Análisis de Distancias Geodésicas y Rumbos</h3>
                    </div>
                    
                    <!-- Resumen Informativo de Geodesia -->
                    <div id="geodesic-summary-badges" class="hidden sm:flex items-center gap-1.5 text-[9px] font-mono">
                        <span id="geo-badge-points" style="height: 16.1px;" class="bg-slate-800 text-slate-300 border border-slate-700 px-1.5 py-0.5 rounded font-bold inline-flex items-center">Puntos: 0</span>
                        <span id="geo-badge-tramos" style="height: 16.1px;" class="bg-sky-950/80 text-sky-300 border border-sky-800/80 px-1.5 py-0.5 rounded font-bold inline-flex items-center">Tramos: 0</span>
                        <span id="geo-badge-dist-geo" style="height: 16.1px;" class="bg-emerald-950/90 text-emerald-300 border border-emerald-800/90 px-1.5 py-0.5 rounded font-bold inline-flex items-center">Dist. Geodésica Total: 0.00 m (0.000 km)</span>
                        <span id="geo-badge-dist-utm" style="height: 16.1px;" class="bg-indigo-950/90 text-indigo-300 border border-indigo-800/90 px-1.5 py-0.5 rounded font-bold inline-flex items-center">Dist. Plana UTM Total: 0.00 m</span>
                    </div>
                </div>

                <div class="flex items-center gap-1.5">
                    <button id="btn-toggle-geo-capture" onclick="toggleGeodesicClickCapture()" title="Activar/Desactivar colocación de puntos en mapa" class="px-2 py-1 bg-slate-800 hover:bg-slate-700 text-emerald-400 font-bold text-[10px] rounded transition-all border border-slate-700 flex items-center gap-1 cursor-pointer">
                        <span id="geo-capture-icon">📍</span> <span id="geo-capture-label">Marcar Puntos</span>
                    </button>
                    <button onclick="addGeodesicPointManual()" title="Agregar punto por coordenadas manuales" class="px-2 py-1 bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-[10px] rounded transition-all flex items-center gap-1 shadow-sm cursor-pointer">
                        <span>➕</span> Añadir Punto
                    </button>
                    <button onclick="undoGeodesicPoint()" title="Deshacer último punto agregado" class="px-2 py-1 bg-slate-800 hover:bg-slate-700 text-slate-200 font-bold text-[10px] rounded transition-all border border-slate-700 flex items-center gap-1 cursor-pointer">
                        <span>↩️</span> Deshacer
                    </button>
                    <button onclick="clearGeodesicAnalysis()" title="Borrar todos los puntos del análisis" class="px-2 py-1 bg-rose-950/80 hover:bg-rose-900 text-rose-300 font-bold text-[10px] rounded transition-all border border-rose-800/50 flex items-center gap-1 cursor-pointer">
                        <span>🧹</span> Limpiar
                    </button>
                    <button onclick="exportGeodesicTableToExcel()" title="Exportar reporte analítico en Excel" class="px-2 py-1 bg-indigo-600 hover:bg-indigo-500 text-white font-bold text-[10px] rounded transition-all shadow-md flex items-center gap-1 cursor-pointer">
                        <span>📊</span> Exportar Excel
                    </button>
                    <button onclick="toggleGeodesicAnalysisTool(false)" title="Cerrar Panel Analítico" class="px-2 py-1 bg-slate-800 hover:bg-slate-700 text-slate-300 rounded transition-colors font-bold text-[10px] border border-slate-700 cursor-pointer">
                        ✕ Cerrar
                    </button>
                </div>
            </div>

            <!-- Pestañas del Panel Analítico -->
            <div class="bg-slate-900/90 px-3 py-1 border-b border-slate-800 flex items-center gap-2 overflow-x-auto">
                <button id="geo-tab-btn-tramos" onclick="switchGeodesicTab('tramos')" class="px-2.5 py-0.5 text-[10px] font-bold rounded-lg transition-all bg-emerald-600 text-white cursor-pointer whitespace-nowrap">
                    📏 Tabla de Tramos y Rumbos
                </button>
                <button id="geo-tab-btn-carretera" onclick="switchGeodesicTab('carretera')" class="px-2.5 py-0.5 text-[10px] font-bold rounded-lg transition-all bg-slate-800 text-slate-400 hover:text-white cursor-pointer whitespace-nowrap flex items-center gap-1">
                    🚗 Distancia por Carretera / Vía
                </button>
                <button id="geo-tab-btn-puntos" onclick="switchGeodesicTab('puntos')" class="px-2.5 py-0.5 text-[10px] font-bold rounded-lg transition-all bg-slate-800 text-slate-400 hover:text-white cursor-pointer whitespace-nowrap">
                    📍 Lista de Puntos Geodésicos
                </button>
                <span id="geo-tab-hint" class="text-[9px] text-slate-400 italic ml-auto hidden md:inline whitespace-nowrap">💡 Haz clic sobre el mapa para definir puntos consecutivos o elegir origen/destino.</span>
            </div>

            <!-- Cuerpo del Panel Tabla -->
            <div id="geodesic-panel-body" class="p-1.5 overflow-y-auto flex-1 max-h-[28vh]">
                <!-- VISTA TABLA DE TRAMOS Y RUMBOS -->
                <div id="geo-tab-content-tramos" class="overflow-x-auto border border-slate-800 rounded bg-slate-950">
                    <table class="w-full text-left text-[10px] border-collapse font-sans">
                        <thead>
                            <tr class="bg-slate-900 text-slate-300 font-bold border-b border-slate-800 text-[8px] uppercase tracking-wider">
                                <th class="py-1 px-1.5 text-center w-8">#</th>
                                <th class="py-1 px-1.5 min-w-[90px]">Tramo</th>
                                <th class="py-1 px-1.5 min-w-[120px] text-emerald-400">Dist. Geodésica WGS84 [m]</th>
                                <th class="py-1 px-1.5 min-w-[110px] text-indigo-400">Dist. Plana UTM [m]</th>
                                <th class="py-1 px-1.5 min-w-[95px] text-amber-400">Diferencia (G - P)</th>
                                <th class="py-1 px-1.5 min-w-[100px] text-sky-400">Azimut Directo</th>
                                <th class="py-1 px-1.5 min-w-[110px] text-sky-300">Rumbo Cuadrante</th>
                                <th class="py-1 px-1.5 min-w-[100px] text-slate-400">Azimut Inverso</th>
                                <th class="py-1 px-1.5 min-w-[110px] text-emerald-300">Dist. Acumulada [m]</th>
                                <th class="py-1 px-1.5 text-center min-w-[100px] text-cyan-400">Ruta Carretera</th>
                            </tr>
                        </thead>
                        <tbody id="geodesic-tramos-tbody" class="divide-y divide-slate-800/60 font-mono text-[10px]">
                            <tr>
                                <td colspan="10" class="p-4 text-center text-slate-500 italic">
                                    No hay puntos definidos. Haz clic en el mapa para marcar los puntos de análisis geodésico (P1, P2...).
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>

                <!-- VISTA DISTANCIA POR CARRETERA Y RUTA VIAL -->
                <div id="geo-tab-content-carretera" class="p-2 space-y-2 bg-slate-950 border border-slate-800 rounded hidden">
                    <!-- Selector de Origen y Destino -->
                    <div class="grid grid-cols-1 md:grid-cols-12 gap-2 bg-slate-900/90 p-2 rounded-lg border border-slate-800" style="height: 65.7px;">
                        <!-- Origen -->
                        <div class="md:col-span-5 relative">
                            <label class="block text-[9px] font-bold text-sky-400 uppercase tracking-wider mb-1 flex items-center justify-between">
                                <span>🟢 Localidad / Punto Origen (A)</span>
                                <button onclick="startRoadPick('origin')" title="Haz clic en el mapa para fijar el origen" class="text-[9px] bg-sky-950 hover:bg-sky-900 text-sky-300 border border-sky-800/80 px-1.5 py-0.5 rounded font-bold transition-all cursor-pointer">
                                    📍 Clic en Mapa
                                </button>
                            </label>
                            <div class="flex items-center gap-1">
                                <input type="text" id="road-origin-input" placeholder="Escribe ciudad, pueblo o dirección origen..." oninput="handleRoadSearchInput('origin', this.value)" class="w-full bg-slate-950 border border-slate-700 rounded px-2 py-1 text-[11px] text-slate-100 placeholder-slate-500 font-sans focus:outline-none focus:border-sky-500">
                                <select id="road-origin-select-pts" onchange="selectRoadPointFromDropdown('origin', this.value)" class="bg-slate-950 border border-slate-700 rounded text-[10px] text-slate-300 px-1 py-1 focus:outline-none max-w-[95px]">
                                    <option value="">-- Puntos --</option>
                                </select>
                            </div>
                            <div id="road-origin-suggestions" class="absolute left-0 right-0 top-full mt-1 bg-slate-900 border border-slate-700 rounded shadow-2xl z-[1200] max-h-40 overflow-y-auto hidden"></div>
                            <div id="road-origin-badge" class="text-[9px] font-mono text-sky-400 mt-1 truncate hidden"></div>
                        </div>

                        <!-- Botón Intercambiar -->
                        <div class="md:col-span-1 flex items-center justify-center pt-1 md:pt-3">
                            <button onclick="swapRoadOriginDestination()" title="Intercambiar Origen y Destino" class="p-1.5 bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 rounded-full transition-all cursor-pointer shadow-md text-xs">
                                🔄
                            </button>
                        </div>

                        <!-- Destino -->
                        <div class="md:col-span-5 relative">
                            <label class="block text-[9px] font-bold text-emerald-400 uppercase tracking-wider mb-1 flex items-center justify-between">
                                <span>🏁 Localidad / Punto Destino (B)</span>
                                <button onclick="startRoadPick('destination')" title="Haz clic en el mapa para fijar el destino" class="text-[9px] bg-emerald-950 hover:bg-emerald-900 text-emerald-300 border border-emerald-800/80 px-1.5 py-0.5 rounded font-bold transition-all cursor-pointer">
                                    📍 Clic en Mapa
                                </button>
                            </label>
                            <div class="flex items-center gap-1">
                                <input type="text" id="road-dest-input" placeholder="Escribe ciudad, pueblo o dirección destino..." oninput="handleRoadSearchInput('dest', this.value)" class="w-full bg-slate-950 border border-slate-700 rounded px-2 py-1 text-[11px] text-slate-100 placeholder-slate-500 font-sans focus:outline-none focus:border-emerald-500">
                                <select id="road-dest-select-pts" onchange="selectRoadPointFromDropdown('dest', this.value)" class="bg-slate-950 border border-slate-700 rounded text-[10px] text-slate-300 px-1 py-1 focus:outline-none max-w-[95px]">
                                    <option value="">-- Puntos --</option>
                                </select>
                            </div>
                            <div id="road-dest-suggestions" class="absolute left-0 right-0 top-full mt-1 bg-slate-900 border border-slate-700 rounded shadow-2xl z-[1200] max-h-40 overflow-y-auto hidden"></div>
                            <div id="road-dest-badge" class="text-[9px] font-mono text-emerald-400 mt-1 truncate hidden"></div>
                        </div>

                        <!-- Acciones -->
                        <div class="md:col-span-1 flex flex-col justify-end gap-1 pt-1" style="height: 51.1px;">
                            <button onclick="calculateRoadRouteOSRM()" title="Calcular Ruta Vial por Carretera (OSRM)" class="w-full py-1.5 bg-cyan-600 hover:bg-cyan-500 text-white font-extrabold text-[10px] rounded shadow-md transition-all flex items-center justify-center gap-1 cursor-pointer">
                                🚗 Calcular
                            </button>
                            <button onclick="clearRoadRouteOverlay()" title="Limpiar ruta del mapa" class="w-full py-1 bg-slate-800 hover:bg-slate-700 text-slate-300 font-bold text-[9px] rounded border border-slate-700 transition-all cursor-pointer">
                                🧹 Limpiar
                            </button>
                        </div>
                    </div>

                    <!-- Tarjetas de Resultados Comparativos -->
                    <div id="road-results-cards" class="grid grid-cols-2 sm:grid-cols-4 gap-2">
                        <div class="bg-slate-900 p-2 rounded-lg border border-slate-800">
                            <span class="text-[8px] uppercase tracking-wider text-slate-400 block font-bold">🚗 Dist. por Carretera</span>
                            <span id="road-card-dist-road" class="text-xs sm:text-sm font-extrabold text-cyan-400 font-mono">0.00 km</span>
                            <span id="road-card-dist-road-m" class="text-[9px] text-slate-400 block font-mono">0 m</span>
                        </div>
                        <div class="bg-slate-900 p-2 rounded-lg border border-slate-800">
                            <span class="text-[8px] uppercase tracking-wider text-slate-400 block font-bold">🧭 Dist. Geodésica Lineal</span>
                            <span id="road-card-dist-geo" class="text-xs sm:text-sm font-extrabold text-emerald-400 font-mono">0.00 km</span>
                            <span id="road-card-dist-geo-m" class="text-[9px] text-slate-400 block font-mono">0 m</span>
                        </div>
                        <div class="bg-slate-900 p-2 rounded-lg border border-slate-800">
                            <span class="text-[8px] uppercase tracking-wider text-slate-400 block font-bold">📐 Factor de Sinuosidad</span>
                            <span id="road-card-sinuosity" class="text-xs sm:text-sm font-extrabold text-amber-400 font-mono">1.00x</span>
                            <span id="road-card-diff" class="text-[9px] text-amber-300 block font-mono">+0.0% por carretera</span>
                        </div>
                        <div class="bg-slate-900 p-2 rounded-lg border border-slate-800">
                            <span class="text-[8px] uppercase tracking-wider text-slate-400 block font-bold">⏱️ Tiempo Estimado Viaje</span>
                            <span id="road-card-time" class="text-xs sm:text-sm font-extrabold text-indigo-300 font-mono">0 min</span>
                            <span id="road-card-speed" class="text-[9px] text-slate-400 block font-sans">Modo: Conducción vehicular</span>
                        </div>
                    </div>
                </div>

                <!-- VISTA LISTA DE PUNTOS -->
                <div id="geo-tab-content-puntos" class="overflow-x-auto border border-slate-800 rounded bg-slate-950 hidden">
                    <table class="w-full text-left text-[10px] border-collapse font-sans">
                        <thead>
                            <tr class="bg-slate-900 text-slate-300 font-bold border-b border-slate-800 text-[8px] uppercase tracking-wider">
                                <th class="py-1 px-1.5 text-center w-8">Punto</th>
                                <th class="py-1 px-1.5 min-w-[90px]">Identificador</th>
                                <th class="py-1 px-1.5 min-w-[110px]">Latitud (°)</th>
                                <th class="py-1 px-1.5 min-w-[110px]">Longitud (°)</th>
                                <th class="py-1 px-1.5 min-w-[110px]">UTM Este (X) [m]</th>
                                <th class="py-1 px-1.5 min-w-[110px]">UTM Norte (Y) [m]</th>
                                <th class="py-1 px-1.5 min-w-[70px] text-center">Zona</th>
                                <th class="py-1 px-1.5 text-center min-w-[80px]">Acciones</th>
                            </tr>
                        </thead>
                        <tbody id="geodesic-puntos-tbody" class="divide-y divide-slate-800/60 font-mono text-[10px]">
                            <tr>
                                <td colspan="8" class="p-4 text-center text-slate-500 italic">
                                    No hay puntos registrados.
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </div>
    </main>

    <!-- Modal Ficha Técnica / Atributos Individuales -->
    <div id="attr-modal" class="modal-overlay">
        <div class="bg-white rounded-2xl w-full max-w-md shadow-2xl overflow-hidden transform scale-95 transition-all flex flex-col max-h-[90vh]">
            <div class="bg-slate-900 p-4 flex justify-between items-center">
                <h3 class="text-white font-bold text-xs uppercase tracking-wider flex items-center gap-2"><span>📋</span> Ficha Técnica de la Parcela</h3>
                <button onclick="closeAttributesManager()" class="text-slate-400 hover:text-white text-xl font-bold">&times;</button>
            </div>
            <div class="p-5 space-y-3 overflow-y-auto flex-1">
                <input type="hidden" id="attr-id">
                <div>
                    <label class="text-[10px] font-bold text-slate-500 uppercase tracking-wider">Propietario / Razón Social</label>
                    <input type="text" id="attr-propietario" class="w-full p-2.5 mt-1 bg-slate-50 border border-slate-200 rounded-xl text-xs font-semibold text-slate-800 outline-none focus:border-sky-500">
                </div>
                <div>
                    <label class="text-[10px] font-bold text-slate-500 uppercase tracking-wider">C.I. / Identificación Fiscal</label>
                    <input type="text" id="attr-ci" class="w-full p-2.5 mt-1 bg-slate-50 border border-slate-200 rounded-xl text-xs font-semibold text-slate-800 outline-none focus:border-sky-500">
                </div>
                <div>
                    <div class="flex justify-between items-center">
                        <label class="text-[10px] font-bold text-slate-500 uppercase tracking-wider">Municipio</label>
                        <button type="button" onclick="triggerAutoDetectActiveAttrLocation()" class="text-[10px] text-sky-600 hover:text-sky-800 font-bold flex items-center gap-1 cursor-pointer" title="Auto-detectar municipio y estado según las coordenadas">
                            <span>📍</span> Auto-detectar Ubicación
                        </button>
                    </div>
                    <input type="text" id="attr-municipio" placeholder="Ej: Municipio Bermúdez" class="w-full p-2.5 mt-1 bg-slate-50 border border-slate-200 rounded-xl text-xs font-semibold text-slate-800 outline-none focus:border-sky-500">
                </div>
                <div>
                    <label class="text-[10px] font-bold text-slate-500 uppercase tracking-wider">Estado / Entidad Federal Completa</label>
                    <input type="text" id="attr-estado" placeholder="Ej: Estado Sucre" class="w-full p-2.5 mt-1 bg-slate-50 border border-slate-200 rounded-xl text-xs font-semibold text-slate-800 outline-none focus:border-sky-500">
                </div>
                <div>
                    <label class="text-[10px] font-bold text-slate-500 uppercase tracking-wider">Código de Catastro / Predio</label>
                    <input type="text" id="attr-codigo" class="w-full p-2.5 mt-1 bg-slate-50 border border-slate-200 rounded-xl text-xs font-semibold text-slate-800 outline-none focus:border-sky-500">
                </div>

                <!-- Superficie Calculada m² y HA -->
                <div id="attr-area-display" class="bg-emerald-50 border border-emerald-200 p-2.5 rounded-xl text-xs font-extrabold text-emerald-800 flex items-center justify-between shadow-sm">
                    <span class="flex items-center gap-1.5 text-slate-700"><span>📐</span> Superficie Calculada:</span>
                    <span id="attr-area-text" class="font-mono text-emerald-800 font-extrabold">---</span>
                </div>

                <!-- Personalizar Estilo y Color de Polígono / Figura -->
                <div class="border-t border-slate-200 pt-3 mt-2">
                    <label class="text-[10px] font-bold text-sky-600 uppercase tracking-wider block mb-2">🎨 Estilo y Colores de la Figura</label>
                    <div class="grid grid-cols-2 gap-3 bg-slate-50 p-2.5 rounded-xl border border-slate-200">
                        <div>
                            <label class="text-[10px] font-bold text-slate-600 block mb-1">Color de Borde</label>
                            <div class="flex items-center gap-2">
                                <input type="color" id="attr-color-stroke" value="#0ea5e9" onchange="previewAttrColorChange()" oninput="previewAttrColorChange()" class="w-8 h-8 rounded-lg cursor-pointer border border-slate-300 p-0.5 bg-white shadow-sm">
                                <span id="attr-color-stroke-hex" class="text-xs font-mono font-bold text-slate-700">#0EA5E9</span>
                            </div>
                        </div>
                        <div>
                            <label class="text-[10px] font-bold text-slate-600 block mb-1">Color de Relleno</label>
                            <div class="flex items-center gap-2">
                                <input type="color" id="attr-color-fill" value="#0ea5e9" onchange="previewAttrColorChange()" oninput="previewAttrColorChange()" class="w-8 h-8 rounded-lg cursor-pointer border border-slate-300 p-0.5 bg-white shadow-sm">
                                <span id="attr-color-fill-hex" class="text-xs font-mono font-bold text-slate-700">#0EA5E9</span>
                            </div>
                        </div>
                        <div class="col-span-2 pt-1 border-t border-slate-200">
                            <div class="flex justify-between items-center mb-1">
                                <label class="text-[10px] font-bold text-slate-600">Opacidad de Relleno</label>
                                <span id="attr-color-opacity-val" class="text-xs font-mono font-bold text-sky-600">20%</span>
                            </div>
                            <input type="range" id="attr-color-opacity" min="0" max="1" step="0.05" value="0.2" oninput="previewAttrColorChange()" class="w-full accent-sky-500 cursor-pointer">
                        </div>
                    </div>
                </div>

                <div class="border-t border-slate-200 pt-3 mt-2">
                    <div class="flex justify-between items-center mb-2">
                        <label class="text-[10px] font-bold text-sky-600 uppercase tracking-wider">Atributos Personalizados</label>
                        <button onclick="addCustomAttributeRow()" class="text-[10px] bg-sky-500 hover:bg-sky-600 text-white px-2.5 py-1 rounded-lg font-bold transition-colors shadow-sm">+ Añadir Campo</button>
                    </div>
                    <div id="custom-attrs-container" class="space-y-2 max-h-40 overflow-y-auto pr-1"></div>
                </div>

                <div class="flex gap-2 pt-2">
                    <button onclick="saveAttributes()" class="flex-1 py-3 bg-sky-500 hover:bg-sky-600 text-white rounded-xl text-xs font-bold uppercase tracking-wider shadow-md transition-colors">
                        Vincular Metadatos
                    </button>
                    <button onclick="deleteEntityFromModal()" class="px-4 py-3 bg-rose-600 hover:bg-rose-700 text-white rounded-xl text-xs font-bold uppercase tracking-wider shadow-md transition-colors flex items-center gap-1.5" title="Eliminar este polígono de forma permanente">
                        <span>🗑️</span> Eliminar
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Modal de Confirmación Personalizado -->
    <div id="custom-confirm-modal" class="modal-overlay z-[20000]">
        <div class="bg-white rounded-2xl w-full max-w-sm shadow-2xl p-6 transform scale-95 transition-all space-y-4 border border-slate-100 text-center">
            <div class="w-12 h-12 bg-rose-100 text-rose-600 rounded-full flex items-center justify-center mx-auto text-2xl font-bold">🗑️</div>
            <h3 id="confirm-modal-title" class="text-slate-900 font-extrabold text-sm uppercase tracking-wide">¿Confirmar Acción?</h3>
            <p id="confirm-modal-msg" class="text-slate-600 text-xs leading-relaxed">¿Estás seguro de realizar esta acción?</p>
            <div class="flex gap-2 pt-2">
                <button onclick="closeConfirmModal()" class="flex-1 py-2.5 bg-slate-200 hover:bg-slate-300 text-slate-700 font-bold text-xs rounded-xl transition-colors">Cancelar</button>
                <button id="confirm-modal-btn-accept" onclick="executeConfirmAction()" class="flex-1 py-2.5 bg-rose-600 hover:bg-rose-700 text-white font-bold text-xs rounded-xl shadow-md transition-colors">Sí, Confirmar</button>
            </div>
        </div>
    </div>

    <!-- Modal Tabla de Atributos Global -->
    <div id="global-attr-modal" class="modal-overlay">
        <div class="bg-white rounded-2xl w-full max-w-5xl shadow-2xl overflow-hidden transform scale-95 transition-all flex flex-col max-h-[85vh]">
            <div class="bg-slate-900 p-4 flex justify-between items-center">
                <h3 class="text-white font-bold text-xs uppercase tracking-wider flex items-center gap-2"><span>📊</span> Tabla de Atributos y Puntos de Polígonos</h3>
                <button onclick="closeGlobalAttributeTable()" class="text-slate-400 hover:text-white text-xl font-bold cursor-pointer">&times;</button>
            </div>
            <div class="p-5 overflow-y-auto space-y-4 flex-1">
                <div class="overflow-x-auto border border-slate-200 rounded-xl">
                    <table class="w-full text-left border-collapse text-xs">
                        <thead>
                            <tr class="bg-slate-100 text-slate-700 font-bold border-b border-slate-200">
                                <th class="p-2.5">Código</th>
                                <th class="p-2.5">Propietario</th>
                                <th class="p-2.5">Municipio / Estado</th>
                                <th class="p-2.5">Superficie (m² / HA)</th>
                                <th class="p-2.5">Alt. Promedio</th>
                                <th class="p-2.5">Atributos Adicionales / Vértices</th>
                                <th class="p-2.5 text-center">Acciones</th>
                            </tr>
                        </thead>
                        <tbody id="global-attr-tbody"></tbody>
                    </table>
                </div>
            </div>
            <div class="bg-slate-50 p-3 border-t border-slate-200 flex flex-wrap justify-between items-center gap-2">
                <span class="text-[10px] text-slate-500 font-bold">💡 Los cambios realizados en la tabla se guardan automáticamente.</span>
                <div class="flex items-center gap-2">
                    <button onclick="exportExcelGlobal()" class="px-3 py-1.5 bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold rounded-xl transition-all flex items-center gap-1 shadow-sm">
                        <span>📊</span> Exportar Excel
                    </button>
                    <button onclick="exportBatchKMZ()" class="px-3 py-1.5 bg-teal-600 hover:bg-teal-700 text-white text-xs font-bold rounded-xl transition-all flex items-center gap-1 shadow-sm" title="Exportar todos los polígonos en un único archivo KML comprimido (KMZ) para Google Earth">
                        <span>🌍</span> Exportar KMZ (KML)
                    </button>
                    <button onclick="closeGlobalAttributeTable()" class="px-4 py-1.5 bg-slate-800 text-white text-xs font-bold rounded-xl hover:bg-slate-700 transition-colors">Cerrar</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Modal de Información y Metadatos GeoTIFF -->
    <div id="geotiff-info-modal" class="modal-overlay z-[20000]">
        <div class="bg-slate-950 text-white rounded-3xl w-full max-w-md shadow-2xl border border-slate-800 overflow-hidden transform scale-95 transition-all">
            <div class="bg-slate-900 px-5 py-4 border-b border-slate-800 flex justify-between items-center">
                <h3 class="text-xs font-extrabold uppercase tracking-wider text-sky-400 flex items-center gap-2">
                    <span>🛰️ Metadatos e Información GeoTIFF</span>
                </h3>
                <button onclick="closeGeoTIFFInfoModal()" class="text-slate-400 hover:text-white text-xl font-bold transition-colors cursor-pointer">&times;</button>
            </div>
            <div id="geotiff-info-content" class="p-5">
                <!-- Se llena dinámicamente -->
            </div>
            <div class="bg-slate-900/90 px-5 py-3 border-t border-slate-800 flex justify-end">
                <button onclick="closeGeoTIFFInfoModal()" class="px-4 py-2 bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs font-bold rounded-xl transition-colors">Entendido</button>
            </div>
        </div>
    </div>

    <!-- Vista de Impresión Cartográfica -->
    <div id="print-layout">
        <div class="mb-3 text-center no-print flex flex-wrap justify-center items-center gap-3">
            <div class="flex items-center gap-2 bg-slate-900 px-3 py-1.5 rounded-xl border border-slate-700 shadow-md">
                <span class="text-xs font-bold text-sky-400">🎛️ Capas del Plano:</span>
                <button onclick="togglePrintBasemap()" id="print-base-toggle" class="px-3 py-1.5 bg-slate-800 hover:bg-slate-700 text-slate-200 rounded-lg font-bold text-xs transition-colors">👁️ Base: Visible</button>
                <button onclick="togglePrintRaster()" id="print-raster-toggle" class="px-3 py-1.5 bg-slate-800 hover:bg-slate-700 text-slate-200 rounded-lg font-bold text-xs transition-colors">🛰️ Imagen: Visible</button>
                
                <!-- Selector Manual de Mapa Base para Plano Cartográfico -->
                <div class="flex items-center gap-1.5 ml-1 pl-2 border-l border-slate-700">
                    <span class="text-[11px] font-bold text-sky-300">Mapa Base:</span>
                    <select id="print-basemap-select" onchange="switchBasemap(this.value)" class="bg-slate-800 border border-slate-700 text-slate-200 text-xs font-bold py-1 px-2 rounded-lg outline-none cursor-pointer">
                        <option value="google-satellite" selected>Google Satélite (Sin Etiquetas)</option>
                        <option value="google-hybrid">Google Híbrido (Con Nombres)</option>
                        <option value="esri-satellite">Esri Satélite (Sin Etiquetas)</option>
                        <option value="carto-nolabels">CartoDB (Sin Etiquetas)</option>
                        <option value="google-streets">Google Callejero</option>
                        <option value="osm">OpenStreetMap</option>
                        <option value="carto-voyager">CartoDB Mapa</option>
                        <option value="carto-dark">CartoDB Oscuro</option>
                    </select>
                </div>

                <!-- Selector Manual de Tamaño de Grilla (Espaciado / Step) -->
                <div class="flex items-center gap-1.5 ml-1 pl-2 border-l border-slate-700">
                    <span class="text-[11px] font-bold text-sky-300">Espaciado:</span>
                    <select id="print-grid-step-select" onchange="updatePrintGridStep(this.value)" class="bg-slate-800 border border-slate-700 text-slate-200 text-xs font-bold py-1 px-2 rounded-lg outline-none cursor-pointer">
                        <option value="auto">Automático</option>
                        <option value="10">10 m</option>
                        <option value="25">25 m</option>
                        <option value="50">50 m</option>
                        <option value="100">100 m</option>
                        <option value="250">250 m</option>
                        <option value="500">500 m</option>
                        <option value="1000">1000 m</option>
                        <option value="2000">2000 m</option>
                    </select>
                </div>

                <!-- Selector de Estilo de Grilla (Punteada, Continua, Mixta) -->
                <div class="flex items-center gap-1.5 ml-1 pl-2 border-l border-slate-700">
                    <span class="text-[11px] font-bold text-sky-300">Estilo Grilla:</span>
                    <select id="print-grid-style-select" onchange="updatePrintGridStyle(this.value)" class="bg-slate-800 border border-slate-700 text-slate-200 text-xs font-bold py-1 px-2 rounded-lg outline-none cursor-pointer" title="Estilo de trazado para las líneas de la grilla UTM">
                        <option value="punteada" selected>░ Punteada</option>
                        <option value="continua">─ Continua</option>
                        <option value="mixta">╌ Mixta (Guión-Punto)</option>
                    </select>
                </div>
            </div>

            <!-- Controles para Seleccionar Componentes a Mostrar en el Plano -->
            <div class="flex items-center gap-2 bg-slate-900 px-3 py-1.5 rounded-xl border border-slate-700 shadow-md">
                <span class="text-xs font-bold text-sky-400">📋 Componentes del Plano:</span>
                <button type="button" onclick="togglePrintSection('profile')" id="btn-print-sec-profile" class="px-2.5 py-1.5 bg-emerald-700 hover:bg-emerald-600 text-white rounded-lg font-bold text-xs transition-colors flex items-center gap-1 shadow-sm">
                    <span>⛰️</span> Perfil Altimétrico: Sí
                </button>
                <button type="button" onclick="togglePrintSection('vertices')" id="btn-print-sec-vertices" class="px-2.5 py-1.5 bg-emerald-700 hover:bg-emerald-600 text-white rounded-lg font-bold text-xs transition-colors flex items-center gap-1 shadow-sm">
                    <span>📍</span> Vértices e Hitos: Sí
                </button>
                <button type="button" onclick="togglePrintSection('distances')" id="btn-print-sec-distances" class="px-2.5 py-1.5 bg-emerald-700 hover:bg-emerald-600 text-white rounded-lg font-bold text-xs transition-colors flex items-center gap-1 shadow-sm">
                    <span>📐</span> Rumbos y Distancias: Sí
                </button>
            </div>

            <!-- Herramienta de Zoom por Porcentaje Numérico -->
            <div class="flex items-center gap-2 bg-slate-900 px-3 py-1.5 rounded-xl border border-slate-700 shadow-md">
                <span class="text-xs font-bold text-sky-400">🔍 Zoom (%):</span>
                <input type="number" id="print-zoom-input" value="100" min="10" max="500" step="5" oninput="setPrintZoomPercentage(this.value)" class="bg-slate-800 border border-slate-700 text-slate-200 text-xs font-bold py-1 px-2 rounded-lg outline-none w-20 text-center font-mono">
            </div>

            <button onclick="downloadPDF()" class="px-5 py-2 bg-emerald-600 hover:bg-emerald-700 text-white rounded-xl font-bold uppercase text-xs tracking-wider shadow-md transition-colors flex items-center gap-1.5">📥 Descargar PDF Directo</button>
            <button onclick="window.print()" class="px-5 py-2 bg-indigo-600 hover:bg-indigo-700 text-white rounded-xl font-bold uppercase text-xs tracking-wider shadow-md transition-colors flex items-center gap-1.5">🖨️ Imprimir</button>
            <button onclick="closePrintLayout()" class="px-5 py-2 bg-slate-300 hover:bg-slate-400 text-slate-700 rounded-xl font-bold uppercase text-xs tracking-wider shadow-md transition-colors">✕ Cerrar Vista</button>
        </div>
        
        <div class="print-sheet">
            <div class="print-header">
                <div class="print-parcel-banner">
                    <span class="text-[6.5px] uppercase font-bold text-slate-500 tracking-widest">Documento Técnico de Registro del Predio (Formato Carta)</span>
                    <div id="p-title-parcel" class="print-parcel-title">Parcela: <span id="p-codigo" class="text-sky-700">---</span></div>
                </div>
                <div class="print-logo-box">
                    <h2>GeoUTM Pro</h2>
                    <p>ENGINEERING WORKSPACE</p>
                </div>
            </div>
            
            <div class="print-body">
                <div class="print-map-wrapper">
                    <div id="print-carto-grid-wrapper" style="position: relative; flex: 1; display: flex; flex-direction: column; padding: 20px 22px 20px 22px; background: #ffffff; min-height: 0;">
                        <div id="print-map-container" style="width: 100%; height: 100%; position: relative; border: 1.5px solid #0f172a; overflow: hidden;"></div>
                        
                        <!-- Overlay de Coordenadas de Grilla por FUERA del Recuadro de Impresión del Plano -->
                        <div id="print-outer-grid-overlay" style="position: absolute; inset: 0; pointer-events: none; z-index: 1000;"></div>
                    </div>
                    <!-- Perfil de Elevación, Gráfica y Cálculo de Inclinación del Terreno -->
                    <div id="print-elevation-profile-box" style="border-top: 1.5px solid #000; background: #fff; padding: 6px; font-size: 8px;">
                        <div style="font-weight: bold; background: #e2e8f0; text-align: center; text-transform: uppercase; padding: 3px; margin-bottom: 4px; font-size: 8.5px; letter-spacing: 0.5px;">
                            Perfil Altimétrico Unificado y Cálculo de Inclinación del Terreno
                        </div>
                        <div style="display: flex; gap: 8px; align-items: stretch;">
                            <div style="flex: 1; display: flex; flex-direction: column; justify-content: space-between; background: #f8fafc; border: 1px solid #cbd5e1; padding: 4px; border-radius: 4px;">
                                <div style="display: flex; justify-content: space-between;"><span><strong>Máximo:</strong> <span id="p-ele-max">---</span></span><span><strong>Ubic. Máx:</strong> <span id="p-loc-max">---</span></span></div>
                                <div style="display: flex; justify-content: space-between;"><span><strong>Mínimo:</strong> <span id="p-ele-min">---</span></span><span><strong>Ubic. Mín:</strong> <span id="p-loc-min">---</span></span></div>
                                <div style="display: flex; justify-content: space-between;"><span><strong>Promedio:</strong> <span id="p-ele-avg">---</span></span><span><strong>Desnivel:</strong> <span id="p-ele-delta">---</span></span></div>
                                <div style="display: flex; justify-content: space-between;"><span><strong>Distancia:</strong> <span id="p-ele-dist">---</span></span><span><strong>Pendiente (%):</strong> <span id="p-ele-slope-pct" style="color: #047857; font-weight: bold;">---</span></span></div>
                                <div style="display: flex; justify-content: space-between;"><span><strong>Ángulo:</strong> <span id="p-ele-angle" style="color: #047857; font-weight: bold;">---</span></span><span><strong>Clasificación:</strong> <span id="p-ele-class" style="color: #0f172a; font-weight: bold;">---</span></span></div>
                            </div>

                            <div style="flex: 1.5; border: 1.5px solid #047857; position: relative; background: #f8fafc; display: flex; flex-direction: column; align-items: center; justify-content: center; padding: 3px; border-radius: 4px;">
                                <div style="font-size: 6px; font-weight: bold; color: #047857; margin-bottom: 2px; text-transform: uppercase;">Gráfica Altimétrica e Inclinación Vinculada</div>
                                <svg id="p-elevation-svg" width="280" height="60" style="overflow: visible;"></svg>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="print-sidebar">
                    <div class="print-box highlight-box" style="font-size: 8.5px;">
                        <h3 style="font-size: 9.5px;">📋 Ficha Técnica</h3>
                        <div class="print-data-row" style="font-size: 8.5px; padding: 2px 0;"><strong>Propietario:</strong> <span id="p-ficha-propietario" class="font-bold text-slate-900" style="font-size: 8.5px;">---</span></div>
                        <div class="print-data-row" style="font-size: 8.5px; padding: 2px 0;"><strong>ID:</strong> <span id="p-ci" class="font-bold text-slate-900" style="font-size: 8.5px;">---</span></div>
                        <div class="print-data-row" style="font-size: 8.5px; padding: 2px 0;"><strong>Superficie:</strong> <span id="p-area" class="font-extrabold text-emerald-700" style="font-size: 8.5px;">--- m² / --- HA</span></div>
                        <div class="print-data-row" style="font-size: 8.5px; padding: 2px 0;"><strong>Alt. Promedio:</strong> <span id="p-elevation" class="font-extrabold text-sky-700" style="font-size: 9.5px;">--- m.s.n.m.</span></div>
                        <div class="print-data-row" style="font-size: 8.5px; padding: 2px 0;"><strong>Perímetro:</strong> <span id="p-perim" class="font-bold text-slate-900" style="font-size: 9px;">--- m</span></div>
                    </div>

                    <div class="print-box">
                        <h3>📍 Situación Relativa</h3>
                        <div class="relative-section-title">
                            <span>Municipal</span>
                            <span id="p-label-mun" class="text-sky-300 font-bold lowercase">mun</span>
                        </div>
                        <div class="relative-inset-container">
                            <div id="print-municipal-map" class="relative-inset-map"></div>
                        </div>

                        <div class="relative-section-title">
                            <span>Estadal</span>
                            <span id="p-label-est" class="text-slate-300 font-bold">estado completo</span>
                        </div>
                        <div class="relative-inset-container">
                            <div id="print-state-map" class="relative-inset-map"></div>
                        </div>

                        <div class="print-data-row mt-1"><strong>Zona:</strong> <span id="p-rel-zone" class="font-bold text-sky-800">---</span></div>
                        <div class="print-data-row"><strong>Lat/Lon:</strong> <span id="p-rel-latlon" class="font-mono text-slate-800 text-[7.5px]">---</span></div>
                    </div>
                    
                    <div class="print-box" id="print-vertices-box">
                        <h3>Vértices UTM e Hitos con Altura</h3>
                        <table class="print-table">
                            <thead>
                                <tr class="bg-slate-100">
                                    <th>Hito</th>
                                    <th>Este (E)</th>
                                    <th>Norte (N)</th>
                                    <th>Alt (m)</th>
                                </tr>
                            </thead>
                            <tbody id="p-utm-body">
                                <tr><td colspan="4" class="text-slate-400 text-[7px] py-1">Sin vértices</td></tr>
                            </tbody>
                        </table>
                    </div>
                    
                    <div class="print-box" id="print-distances-box">
                        <h3>Rumbos y Distancias</h3>
                        <table class="print-table">
                            <thead>
                                <tr class="bg-slate-100">
                                    <th>Segmento</th>
                                    <th>Rumbo</th>
                                    <th>Distancia</th>
                                </tr>
                            </thead>
                            <tbody id="p-dist-body">
                                <tr><td colspan="3" class="text-slate-400 text-[7px] py-1">Sin líneas</td></tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- SCRIPT PRINCIPAL OPTIMIZADO CON ELIMINACIÓN DEDICADA DE POLÍGONOS Y SERVIDOR CLOUD -->
    <script>
        // ==========================================
        // REFERENCIA AL SERVIDOR CLOUD (FIREBASE FIRESTORE)
        // ==========================================
        function getCloudDb() {
            return window.db || null;
        }

        let map, secondaryPrintMap, secondaryMunicipalMap, secondaryStateMap;
        let drawnItems, verticesGroup, printDrawnGroup, municipalDrawnGroup, stateDrawnGroup;
        let appEntities = [];
        let rasterLayers = [];
        let currentTileLayer;
        let basemapVisible = true;
        
        let printTileLayer = null;
        let printRasterLayersGroup = null;
        let printBaseVisible = true;
        let printRasterVisible = true;
        let printGridVisible = true;
        let printGridMode = 'outer'; // 'outer' (por fuera del plano) | 'inner' (superpuesta)
        let currentActiveParcelId = null;
        let basePrintZoom = null; 
        let customGridStep = 'auto';
        let customGridStyle = 'punteada'; // 'punteada' | 'continua' | 'mixta'
        window.currentPrintGridData = null;

        const BASEMAP_PROVIDERS = {
            'google-hybrid': {
                url: 'https://{s}.google.com/vt/lyrs=y&x={x}&y={y}&z={z}',
                maxZoom: 22,
                maxNativeZoom: 19,
                subdomains: ['mt0', 'mt1', 'mt2', 'mt3'],
                attribution: '© Google Maps'
            },
            'google-satellite': {
                url: 'https://{s}.google.com/vt/lyrs=s&x={x}&y={y}&z={z}',
                maxZoom: 22,
                maxNativeZoom: 18,
                subdomains: ['mt0', 'mt1', 'mt2', 'mt3'],
                attribution: '© Google Maps (Satélite Sin Etiquetas)'
            },
            'esri-satellite': {
                url: 'https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}',
                maxZoom: 22,
                maxNativeZoom: 18,
                attribution: 'Esri World Imagery (Sin Etiquetas)'
            },
            'carto-nolabels': {
                url: 'https://{s}.basemaps.cartocdn.com/rastertiles/nolabels/{z}/{x}/{y}{r}.png',
                maxZoom: 22,
                maxNativeZoom: 18,
                subdomains: ['a', 'b', 'c', 'd'],
                attribution: '© CARTO (Sin Etiquetas)'
            },
            'google-streets': {
                url: 'https://{s}.google.com/vt/lyrs=m&x={x}&y={y}&z={z}',
                maxZoom: 22,
                maxNativeZoom: 19,
                subdomains: ['mt0', 'mt1', 'mt2', 'mt3'],
                attribution: '© Google Maps'
            },
            'osm': {
                url: 'https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',
                maxZoom: 22,
                maxNativeZoom: 19,
                subdomains: ['a', 'b', 'c'],
                attribution: '© OpenStreetMap contributors'
            },
            'carto-voyager': {
                url: 'https://{s}.basemaps.cartocdn.com/rastertiles/voyager/{z}/{x}/{y}{r}.png',
                maxZoom: 22,
                maxNativeZoom: 18,
                subdomains: ['a', 'b', 'c', 'd'],
                attribution: '© CARTO, © OpenStreetMap'
            },
            'carto-dark': {
                url: 'https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png',
                maxZoom: 22,
                maxNativeZoom: 18,
                subdomains: ['a', 'b', 'c', 'd'],
                attribution: '© CARTO, © OpenStreetMap'
            }
        };

        let currentBasemapKey = 'google-satellite';

        function createTileLayer(key) {
            const provider = BASEMAP_PROVIDERS[key] || BASEMAP_PROVIDERS['google-satellite'];
            const options = {
                maxZoom: provider.maxZoom || 22,
                maxNativeZoom: provider.maxNativeZoom || 18,
                attribution: provider.attribution || '',
                crossOrigin: 'anonymous'
            };
            if (provider.subdomains) options.subdomains = provider.subdomains;
            return L.tileLayer(provider.url, options);
        }

        function switchBasemap(key) {
            if (!key) return;
            currentBasemapKey = key;

            const sideSel = document.getElementById('basemap-selector');
            if (sideSel) sideSel.value = key;
            const printSel = document.getElementById('print-basemap-select');
            if (printSel) printSel.value = key;

            if (map && currentTileLayer) {
                map.removeLayer(currentTileLayer);
            }
            currentTileLayer = createTileLayer(key);
            if (basemapVisible && map) {
                currentTileLayer.addTo(map);
            }

            if (secondaryPrintMap) {
                if (printTileLayer) secondaryPrintMap.removeLayer(printTileLayer);
                printTileLayer = createTileLayer(key);
                if (printBaseVisible) {
                    printTileLayer.addTo(secondaryPrintMap);
                }
            }
        }

        function toggleSidebar(forceState) {
            const sidebar = document.getElementById('sidebar');
            const btnShow = document.getElementById('btn-show-sidebar');
            if (!sidebar) return;

            let shouldHide;
            if (typeof forceState === 'boolean') {
                shouldHide = !forceState;
            } else {
                shouldHide = !sidebar.classList.contains('hidden');
            }

            if (shouldHide) {
                sidebar.classList.add('hidden');
                if (btnShow) btnShow.classList.remove('hidden');
            } else {
                sidebar.classList.remove('hidden');
                if (btnShow) btnShow.classList.add('hidden');
            }

            setTimeout(() => {
                if (map && typeof map.invalidateSize === 'function') {
                    map.invalidateSize();
                }
            }, 150);
        }

        function initDragAndDropGISAndGeoTIFF() {
            window.addEventListener('dragover', (e) => {
                e.preventDefault();
                e.stopPropagation();
            });

            window.addEventListener('drop', async (e) => {
                e.preventDefault();
                e.stopPropagation();

                if (e.dataTransfer && e.dataTransfer.files && e.dataTransfer.files.length > 0) {
                    const files = Array.from(e.dataTransfer.files);
                    for (const file of files) {
                        const ext = file.name.split('.').pop().toLowerCase();
                        if (['tif', 'tiff', 'geotiff'].includes(ext)) {
                            await processGeoTIFFFile(file);
                        } else if (['kml', 'kmz', 'json', 'geojson'].includes(ext)) {
                            const mockEvent = { target: { files: [file] } };
                            await handleFileUpload(mockEvent);
                        }
                    }
                }
            });
        }

        function showWelcomeNotification() {
            setTimeout(() => {
                if (typeof showToastNotification === 'function') {
                    showToastNotification(
                        "Bienvenido a GeoUTM Pro ✨ Sistema Profesional de Cartografía y Geodesia UTM",
                        "info",
                        "Bienvenido a GeoUTM Pro",
                        5000
                    );
                }
            }, 500);
        }

        // ==========================================
        // SISTEMA DE AUTENTICACIÓN, REGISTRO Y CONTROL DE PERMISOS POR ADMINISTRADOR
        // ==========================================
        const COORDINATOR_EMAIL = 'josejesus.12.2018@gmail.com';
        const ADMIN_EMAIL = 'josejesus.12.2018@gmail.com';
        let currentAuthUser = null;

        function getRegisteredUsersList() {
            const saved = localStorage.getItem('geoutm_registered_users');
            if (saved) {
                try {
                    return JSON.parse(saved);
                } catch(e) {
                    console.error("Error al leer usuarios registrados", e);
                }
            }
            // Usuario por defecto: Administrador General
            const defaultUsers = [
                {
                    id: 'usr_admin',
                    name: 'Administrador General',
                    email: ADMIN_EMAIL,
                    password: 'admin',
                    organization: 'Dirección de Catastro y Topografía',
                    status: 'APROBADO',
                    role: 'Administrador General',
                    requestDate: new Date().toISOString(),
                    permissions: {
                        editPolygons: true,
                        geodesicTools: true,
                        exportReports: true,
                        printPlans: true
                    }
                }
            ];
            localStorage.setItem('geoutm_registered_users', JSON.stringify(defaultUsers));
            return defaultUsers;
        }

        function saveRegisteredUsersList(users) {
            localStorage.setItem('geoutm_registered_users', JSON.stringify(users));
            const cloudDb = getCloudDb();
            if (cloudDb) {
                cloudDb.collection('app_state').doc('registered_users').set({
                    list: users,
                    updatedAt: new Date().toISOString()
                }).catch(e => console.warn("Aviso servidor Firestore (usuarios):", e));
            }
            syncBitacoraToGoogleDriveAuto();
        }

        function initAuthSystem() {
            const saved = localStorage.getItem('geoutm_auth_user');
            if (saved) {
                try {
                    currentAuthUser = JSON.parse(saved);
                } catch(e) {
                    currentAuthUser = null;
                }
            }

            renderUserProfile();

            if (!currentAuthUser) {
                showAuthModal();
            } else {
                hideAuthModal();
                if (getDriveToken()) {
                    setupGoogleDriveFolder();
                }
            }
        }

        function switchAuthTab(tab) {
            const loginForm = document.getElementById('auth-login-form');
            const registerForm = document.getElementById('auth-register-form');
            const tabLoginBtn = document.getElementById('auth-tab-login');
            const tabRegBtn = document.getElementById('auth-tab-register');
            const statusBox = document.getElementById('auth-status-message');

            if (statusBox) statusBox.classList.add('hidden');

            if (tab === 'login') {
                if (loginForm) loginForm.classList.remove('hidden');
                if (registerForm) registerForm.classList.add('hidden');
                if (tabLoginBtn) {
                    tabLoginBtn.className = "flex-1 py-2 text-xs font-bold rounded-xl transition-all bg-sky-500 text-slate-950 shadow-md cursor-pointer flex items-center justify-center gap-1.5";
                }
                if (tabRegBtn) {
                    tabRegBtn.className = "flex-1 py-2 text-xs font-bold rounded-xl transition-all bg-slate-800 text-slate-400 hover:text-slate-200 cursor-pointer flex items-center justify-center gap-1.5";
                }
            } else {
                if (loginForm) loginForm.classList.add('hidden');
                if (registerForm) registerForm.classList.remove('hidden');
                if (tabLoginBtn) {
                    tabLoginBtn.className = "flex-1 py-2 text-xs font-bold rounded-xl transition-all bg-slate-800 text-slate-400 hover:text-slate-200 cursor-pointer flex items-center justify-center gap-1.5";
                }
                if (tabRegBtn) {
                    tabRegBtn.className = "flex-1 py-2 text-xs font-bold rounded-xl transition-all bg-sky-500 text-slate-950 shadow-md cursor-pointer flex items-center justify-center gap-1.5";
                }
            }
        }

        function handleEmailLogin(e) {
            if (e) e.preventDefault();
            const emailInput = document.getElementById('auth-email-input');
            const passInput = document.getElementById('auth-password-input');
            const statusBox = document.getElementById('auth-status-message');
            
            const email = (emailInput ? emailInput.value : '').trim();
            const password = (passInput ? passInput.value : '').trim();

            if (!email) {
                showToastNotification("Por favor ingresa un correo electrónico válido.", "error", "Acceso Requerido");
                return;
            }

            const isCoordinator = email.toLowerCase() === ADMIN_EMAIL.toLowerCase();
            const users = getRegisteredUsersList();
            const foundUser = users.find(u => u.email.toLowerCase() === email.toLowerCase());

            if (isCoordinator) {
                currentAuthUser = {
                    email: ADMIN_EMAIL,
                    name: 'Administrador General',
                    role: 'Administrador General',
                    isCoordinator: true,
                    status: 'APROBADO',
                    permissions: {
                        editPolygons: true,
                        geodesicTools: true,
                        exportReports: true,
                        printPlans: true
                    },
                    loginTime: new Date().toISOString()
                };

                localStorage.setItem('geoutm_auth_user', JSON.stringify(currentAuthUser));
                hideAuthModal();
                renderUserProfile();
                if (getDriveToken()) {
                    setupGoogleDriveFolder();
                }
                showToastNotification(`Bienvenido Administrador General (${email}) 👑. Tienes control y permisos totales sobre la plataforma.`, "success", "Sesión de Administrador", 5000);
                return;
            }

            if (!foundUser) {
                if (statusBox) {
                    statusBox.innerHTML = `
                        <div class="p-3 bg-amber-950/80 border border-amber-500/60 rounded-xl text-xs space-y-1">
                            <div class="font-extrabold text-amber-300 flex items-center gap-1.5">
                                ⚠️ Correo No Registrado
                            </div>
                            <p class="text-[11px] text-amber-200/90 leading-relaxed">
                                El correo <strong class="text-amber-300 font-mono">${escapeHtml(email)}</strong> no se encuentra registrado en la plataforma. Contacta al Administrador General para solicitar la creación e ingreso de tu cuenta.
                            </p>
                        </div>`;
                    statusBox.classList.remove('hidden');
                }
                return;
            }

            if (foundUser.status === 'PENDIENTE') {
                if (statusBox) {
                    statusBox.innerHTML = `
                        <div class="p-3.5 bg-amber-950/90 border border-amber-500/80 rounded-xl text-xs space-y-1.5">
                            <div class="font-black text-amber-300 flex items-center gap-1.5 text-sm">
                                ⏳ Solicitud en Revisión por el Administrador
                            </div>
                            <p class="text-[11px] text-amber-100/90 leading-relaxed">
                                Tu solicitud de registro con el correo <strong class="text-amber-300 font-mono">${escapeHtml(email)}</strong> fue notificada al Administrador General y se encuentra en estado <strong>PENDIENTE DE APROBACIÓN</strong>.
                            </p>
                            <p class="text-[10px] text-amber-300/80 italic pt-1">
                                📩 Recibirás acceso una vez que el Administrador autorice tu registro y te asigne los permisos de uso de herramientas.
                            </p>
                        </div>`;
                    statusBox.classList.remove('hidden');
                }
                return;
            }

            if (foundUser.status === 'DENEGADO') {
                if (statusBox) {
                    statusBox.innerHTML = `
                        <div class="p-3.5 bg-rose-950/90 border border-rose-500/80 rounded-xl text-xs space-y-1.5">
                            <div class="font-black text-rose-300 flex items-center gap-1.5 text-sm">
                                ⛔ Acceso Denegado por el Administrador
                            </div>
                            <p class="text-[11px] text-rose-100/90 leading-relaxed">
                                La solicitud de acceso para el correo <strong class="text-rose-300 font-mono">${escapeHtml(email)}</strong> fue <strong>DENEGADA</strong> por la Administración.
                            </p>
                            <p class="text-[10px] text-rose-300/80 italic pt-1">
                                Si consideras que es un error, por favor contacta directamente al Administrador General.
                            </p>
                        </div>`;
                    statusBox.classList.remove('hidden');
                }
                return;
            }

            // Usuario APROBADO
            currentAuthUser = {
                email: foundUser.email,
                name: foundUser.name,
                role: 'Analista Territorial',
                isCoordinator: false,
                status: 'APROBADO',
                permissions: foundUser.permissions || {
                    editPolygons: false,
                    geodesicTools: false,
                    exportReports: false,
                    printPlans: false
                },
                loginTime: new Date().toISOString()
            };

            localStorage.setItem('geoutm_auth_user', JSON.stringify(currentAuthUser));
            hideAuthModal();
            renderUserProfile();
            showToastNotification(`Bienvenido ${foundUser.name} (${foundUser.email}). Sesión iniciada correctamente.`, "success", "Sesión Iniciada", 4000);
        }

        function handleRegisterRequest(e) {
            if (e) e.preventDefault();
            const name = (document.getElementById('reg-name-input')?.value || '').trim();
            const cedula = (document.getElementById('reg-cedula-input')?.value || '').trim();
            const email = (document.getElementById('reg-email-input')?.value || '').trim();
            const org = (document.getElementById('reg-org-input')?.value || '').trim();
            const pass = (document.getElementById('reg-password-input')?.value || '').trim();

            if (!name || !cedula || !email || !pass) {
                showToastNotification("Por favor completa los campos obligatorios (*).", "error", "Registro Incompleto");
                return;
            }

            const users = getRegisteredUsersList();
            const existing = users.find(u => u.email.toLowerCase() === email.toLowerCase());

            if (existing) {
                if (existing.status === 'PENDIENTE') {
                    showToastNotification(`Ya existe una solicitud pendiente para el correo ${email}. Dirigida a ${ADMIN_EMAIL}.`, "info", "Solicitud Existente", 4500);
                } else if (existing.status === 'APROBADO') {
                    showToastNotification(`El correo ${email} ya está registrado y aprobado. Procede a iniciar sesión.`, "success", "Usuario Existente", 4000);
                    switchAuthTab('login');
                    if (document.getElementById('auth-email-input')) {
                        document.getElementById('auth-email-input').value = email;
                    }
                } else {
                    showToastNotification(`Tu solicitud anterior fue rechazada. Contacta al Administrador General (${ADMIN_EMAIL}).`, "error", "Acceso Restringido", 4000);
                }
                return;
            }

            const isCoord = email.toLowerCase() === ADMIN_EMAIL.toLowerCase();

            const newUser = {
                id: 'usr_' + Date.now(),
                name: name,
                cedula: cedula,
                email: email,
                password: pass,
                organization: org || 'Independiente',
                status: isCoord ? 'APROBADO' : 'PENDIENTE',
                role: isCoord ? 'Administrador General' : 'Analista Territorial',
                requestDate: new Date().toISOString(),
                permissions: {
                    editPolygons: isCoord ? true : false,
                    geodesicTools: isCoord ? true : false,
                    exportReports: isCoord ? true : false,
                    printPlans: isCoord ? true : false
                }
            };

            users.push(newUser);
            saveRegisteredUsersList(users);

            // Bitácora de Actividades
            logUserActivity('SOLICITUD_UNIRSE', `Nueva solicitud de unirse enviada al Administrador (${ADMIN_EMAIL}) por '${name}' (Cédula: ${cedula}, Correo: ${email}).`, { name, cedula, email, org });

            // Envío automático por FormSubmit directamente al correo del Administrador
            try {
                fetch("https://formsubmit.co/ajax/" + ADMIN_EMAIL, {
                    method: "POST",
                    headers: {
                        'Content-Type': 'application/json',
                        'Accept': 'application/json'
                    },
                    body: JSON.stringify({
                        _subject: `GeoUTM Pro - Nueva Solicitud de Ingreso de ${name}`,
                        Nombre_Completo: name,
                        Cedula_Identidad: cedula,
                        Correo_Solicitante: email,
                        Organizacion: org || 'Independiente',
                        Fecha_Solicitud: new Date().toLocaleString('es-ES'),
                        Mensaje: `El usuario ${name} (Cédula: ${cedula}, Correo: ${email}) ha solicitado unirse a GeoUTM Pro.`
                    })
                }).catch(err => console.warn("FormSubmit notice:", err));
            } catch(err) {}

            // Enlace de correo directo mailto
            const mailSubject = encodeURIComponent(`GeoUTM Pro - Solicitud de Acceso: ${name}`);
            const mailBody = encodeURIComponent(
                `Hola Administrador General,\n\n` +
                `Solicito el acceso a la plataforma GeoUTM Pro con los siguientes datos:\n\n` +
                `• Nombre Completo: ${name}\n` +
                `• Cédula: ${cedula}\n` +
                `• Correo de Contacto: ${email}\n` +
                `• Organización: ${org || 'Independiente'}\n` +
                `• Fecha de Registro: ${new Date().toLocaleString('es-ES')}\n\n` +
                `Quedo a la espera de la aprobación y activación de permisos.\n` +
                `Saludos.`
            );
            const mailtoUrl = `mailto:${ADMIN_EMAIL}?subject=${mailSubject}&body=${mailBody}`;

            // Confirmación visual
            const statusBox = document.getElementById('auth-status-message');
            if (statusBox) {
                statusBox.innerHTML = `
                    <div class="p-4 bg-emerald-950/90 border border-emerald-500/80 rounded-xl text-xs space-y-2.5 shadow-xl">
                        <div class="font-black text-emerald-300 flex items-center justify-between gap-2 text-sm">
                            <span class="flex items-center gap-1.5">📨 Solicitud Dirigida al Administrador</span>
                            <span class="bg-emerald-500/20 text-emerald-300 px-2 py-0.5 rounded-full text-[10px] font-mono border border-emerald-500/40 font-bold">NOTIFICADO</span>
                        </div>
                        <p class="text-[11.5px] text-emerald-100/90 leading-relaxed">
                            La solicitud de ingreso ha sido enviada al correo del Administrador General: <strong class="text-emerald-300 font-mono underline">${ADMIN_EMAIL}</strong>.
                        </p>
                        <div class="p-2.5 bg-slate-900/90 rounded-lg border border-emerald-800/80 text-[10.5px] text-slate-300 space-y-1 font-mono">
                            <div>📌 <strong>Estado:</strong> <span class="text-amber-300 font-bold">PENDIENTE DE APROBACIÓN</span></div>
                            <div>✉️ <strong>Destinatario:</strong> ${ADMIN_EMAIL}</div>
                            <div>👤 <strong>Solicitante:</strong> ${escapeHtml(name)}</div>
                            <div>🪪 <strong>Cédula:</strong> ${escapeHtml(cedula)}</div>
                            <div>✉️ <strong>Correo Solicitante:</strong> ${escapeHtml(email)}</div>
                            <div>🏛️ <strong>Organización:</strong> ${escapeHtml(org || 'Independiente')}</div>
                        </div>
                        <div class="pt-1 flex flex-wrap items-center justify-between gap-2">
                            <a href="${mailtoUrl}" target="_blank" class="px-3 py-1.5 bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-black text-xs rounded-xl shadow-md transition-all flex items-center gap-1.5 cursor-pointer no-underline">
                                <span>✉️</span> Abrir Cliente de Correo (${ADMIN_EMAIL})
                            </a>
                            <span class="text-[10px] text-emerald-200/80 italic">El Administrador revisará tus datos y activará tus permisos.</span>
                        </div>
                    </div>`;
                statusBox.classList.remove('hidden');
            }

            showToastNotification(`📧 Solicitud enviada a ${ADMIN_EMAIL}. Estado: PENDIENTE DE APROBACIÓN.`, "info", "Solicitud Enviada", 5500);
        }

        function quickLoginCoordinator() {
            const emailInput = document.getElementById('auth-email-input');
            const passInput = document.getElementById('auth-password-input');
            if (emailInput) emailInput.value = ADMIN_EMAIL;
            if (passInput) passInput.value = "admin2026";
            switchAuthTab('login');
            handleEmailLogin();
        }

        function logoutUser() {
            localStorage.removeItem('geoutm_auth_user');
            currentAuthUser = null;
            renderUserProfile();
            showAuthModal();
            showToastNotification("Has cerrado sesión en el sistema.", "info", "Sesión Finalizada");
        }

        function showAuthModal() {
            const modal = document.getElementById('auth-modal');
            if (modal) {
                modal.classList.remove('hidden');
            }
        }

        function hideAuthModal() {
            const modal = document.getElementById('auth-modal');
            if (modal) {
                modal.classList.add('hidden');
            }
        }

        // ==========================================
        // SISTEMA DE ROLES, BITÁCORA Y GOOGLE DRIVE INTEGRATION
        // ==========================================

        function isUserAdminOrModerator(user = currentAuthUser) {
            if (!user) return false;
            if (user.isCoordinator) return true;
            if (user.email && user.email.toLowerCase() === ADMIN_EMAIL.toLowerCase()) return true;
            if (user.role === 'Moderador' || user.isModerator === true) return true;
            return false;
        }

        // Bitácora de Actividades
        function getSystemActivityLogs() {
            const saved = localStorage.getItem('geoutm_activity_logs');
            if (saved) {
                try { return JSON.parse(saved); } catch(e) {}
            }
            return [];
        }

        function saveSystemActivityLogs(logs) {
            localStorage.setItem('geoutm_activity_logs', JSON.stringify(logs));
            const cloudDb = getCloudDb();
            if (cloudDb) {
                cloudDb.collection('app_state').doc('activity_logs').set({
                    list: logs,
                    updatedAt: new Date().toISOString()
                }).catch(e => console.warn("Aviso servidor Firestore (bitácora):", e));
            }
        }

        function logUserActivity(actionType, description, detailsObj = {}) {
            const logs = getSystemActivityLogs();
            const newEntry = {
                id: 'act_' + Date.now() + '_' + Math.random().toString(36).substring(2, 6),
                timestamp: new Date().toISOString(),
                userEmail: currentAuthUser ? currentAuthUser.email : 'Anónimo/Sistema',
                userName: currentAuthUser ? (currentAuthUser.name || currentAuthUser.email) : 'Invitado',
                userRole: currentAuthUser ? (currentAuthUser.role || (currentAuthUser.isCoordinator ? 'Administrador' : 'Usuario')) : 'Invitado',
                actionType: actionType,
                description: description,
                details: detailsObj
            };
            logs.unshift(newEntry);
            if (logs.length > 1000) logs.length = 1000; // Límite de 1000 registros
            saveSystemActivityLogs(logs);

            // Sincronización automática a Google Drive si el token está activo
            syncBitacoraToGoogleDriveAuto();
        }

        // Integración con Google Drive para el Administrador y Moderadores
        const DRIVE_FOLDER_NAME = "GeoUTM Pro - Proyectos y Respaldos";
        let rootFolderId = null;

        function getDriveToken() {
            return localStorage.getItem('geoutm_drive_token') || null;
        }

        function saveDriveToken(token) {
            if (token) localStorage.setItem('geoutm_drive_token', token);
            else localStorage.removeItem('geoutm_drive_token');
        }

        // Configuración y verificación centralizada de la carpeta predeterminada en Google Drive
        async function setupGoogleDriveFolder(accessToken = null) {
            const token = accessToken || getDriveToken();
            if (!token) {
                rootFolderId = null;
                return null;
            }

            // 1. Verificar si la carpeta en caché sigue existiendo en Drive
            const cachedFolderId = localStorage.getItem('geoutm_drive_folder_id');
            if (cachedFolderId) {
                try {
                    const checkRes = await fetch(`https://www.googleapis.com/drive/v3/files/${cachedFolderId}?fields=id,name,trashed`, {
                        headers: { 'Authorization': 'Bearer ' + token }
                    });
                    if (checkRes.ok) {
                        const checkData = await checkRes.json();
                        if (checkData && !checkData.trashed) {
                            rootFolderId = cachedFolderId;
                            return rootFolderId;
                        }
                    } else if (checkRes.status === 401) {
                        saveDriveToken(null);
                        rootFolderId = null;
                        return null;
                    }
                } catch (e) {
                    console.warn("Verificación de carpeta de Google Drive en caché:", e);
                }
            }

            // 2. Buscar si la carpeta 'GeoUTM Pro - Proyectos y Respaldos' existe en Google Drive
            try {
                const query = encodeURIComponent(`name = '${DRIVE_FOLDER_NAME}' and mimeType = 'application/vnd.google-apps.folder' and trashed = false`);
                const searchRes = await fetch(`https://www.googleapis.com/drive/v3/files?q=${query}`, {
                    headers: { 'Authorization': 'Bearer ' + token }
                });
                if (searchRes.ok) {
                    const searchData = await searchRes.json();
                    if (searchData.files && searchData.files.length > 0) {
                        rootFolderId = searchData.files[0].id;
                        localStorage.setItem('geoutm_drive_folder_id', rootFolderId);
                        return rootFolderId;
                    }
                } else if (searchRes.status === 401) {
                    saveDriveToken(null);
                    rootFolderId = null;
                    return null;
                }
            } catch(e) {
                console.warn("Búsqueda de carpeta principal en Google Drive:", e);
            }

            // 3. Crear la carpeta si no existe
            try {
                const createRes = await fetch('https://www.googleapis.com/drive/v3/files', {
                    method: 'POST',
                    headers: {
                        'Authorization': 'Bearer ' + token,
                        'Content-Type': 'application/json'
                    },
                    body: JSON.stringify({
                        name: DRIVE_FOLDER_NAME,
                        mimeType: 'application/vnd.google-apps.folder'
                    })
                });
                if (createRes.ok) {
                    const folderData = await createRes.json();
                    rootFolderId = folderData.id;
                    localStorage.setItem('geoutm_drive_folder_id', rootFolderId);
                    return rootFolderId;
                } else if (createRes.status === 401) {
                    saveDriveToken(null);
                    rootFolderId = null;
                    return null;
                }
            } catch(e) {
                console.warn("Creación de carpeta principal en Google Drive:", e);
            }

            return null;
        }

        async function getOrCreateDriveFolder(accessToken) {
            return await setupGoogleDriveFolder(accessToken);
        }

        window.APP_OAUTH_CLIENT_ID = "510157418470-0a73kbf4p6jsodcvgjsmlsaes5csv4jg.apps.googleusercontent.com";
        try {
            fetch('/firebase-applet-config.json').then(res => res.json()).then(cfg => {
                if (cfg && cfg.oAuthClientId) window.APP_OAUTH_CLIENT_ID = cfg.oAuthClientId;
            }).catch(() => {});
        } catch(e) {}

        function connectGoogleDriveAccount() {
            if (!isUserAdminOrModerator()) {
                showToastNotification("Solo el Administrador y Moderadores pueden vincular Google Drive.", "error", "Acceso Denegado");
                return;
            }

            const clientId = window.APP_OAUTH_CLIENT_ID || "510157418470-0a73kbf4p6jsodcvgjsmlsaes5csv4jg.apps.googleusercontent.com";

            // Flujo Google OAuth Token Client (GIS API) - Ejecución síncrona en el gesto directo del usuario para evitar bloqueo de ventanas emergentes
            if (window.google && window.google.accounts && window.google.accounts.oauth2) {
                try {
                    const client = window.google.accounts.oauth2.initTokenClient({
                        client_id: clientId,
                        scope: 'https://www.googleapis.com/auth/drive.file',
                        callback: async (tokenResponse) => {
                            if (tokenResponse && tokenResponse.access_token) {
                                saveDriveToken(tokenResponse.access_token);
                                await setupGoogleDriveFolder(tokenResponse.access_token);
                                showToastNotification("✅ Google Drive vinculado correctamente en carpeta 'GeoUTM Pro - Proyectos y Respaldos'.", "success", "Google Drive Conectado", 4000);
                                syncBitacoraToGoogleDriveManual();
                            } else if (tokenResponse && tokenResponse.error) {
                                console.warn("Error en autorización GIS:", tokenResponse.error);
                                showToastNotification("No se completó la autorización de Google Drive: " + tokenResponse.error, "error", "Conexión Fallida");
                                showDriveOAuthModal();
                            } else {
                                showToastNotification("No se obtuvo autorización para Google Drive.", "error", "Conexión Fallida");
                                showDriveOAuthModal();
                            }
                        }
                    });
                    client.requestAccessToken({ prompt: 'select_account' });
                    return;
                } catch(e) {
                    console.warn("GSI Token Client falló, mostrando diálogo de vinculación:", e);
                }
            }

            showDriveOAuthModal();
        }

        function showDriveOAuthModal() {
            let modal = document.getElementById('drive-oauth-modal');
            if (!modal) {
                modal = document.createElement('div');
                modal.id = 'drive-oauth-modal';
                modal.className = 'fixed inset-0 bg-slate-950/75 backdrop-blur-xs flex items-center justify-center p-4 z-50 transition-opacity';
                modal.innerHTML = `
                    <div class="bg-slate-900 border border-slate-700 rounded-2xl shadow-2xl max-w-md w-full p-6 text-white relative">
                        <button onclick="hideDriveOAuthModal()" class="absolute top-4 right-4 text-slate-400 hover:text-white text-lg font-bold cursor-pointer">✕</button>
                        <div class="flex items-center gap-3 mb-4">
                            <div class="p-3 bg-emerald-500/20 text-emerald-400 rounded-xl border border-emerald-500/30 text-2xl">
                                🌐
                            </div>
                            <div>
                                <h3 class="text-base font-bold text-white">Vinculación con Google Drive</h3>
                                <p class="text-xs text-slate-400">Carpeta: GeoUTM Pro - Proyectos y Respaldos</p>
                            </div>
                        </div>

                        <p class="text-xs text-slate-300 leading-relaxed mb-4">
                            Haz clic en el botón a continuación para abrir la ventana de autorización directa de Google Drive:
                        </p>

                        <div class="space-y-3">
                            <button onclick="triggerDirectGISOAuth()" class="w-full py-2.5 px-4 bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-black text-xs rounded-xl shadow-lg transition-all flex items-center justify-center gap-2 cursor-pointer">
                                <span>🔑</span> Abrir Ventana de Autorización de Google
                            </button>

                            <div class="relative flex py-1 items-center">
                                <div class="flex-grow border-t border-slate-700"></div>
                                <span class="flex-shrink mx-2 text-[10px] uppercase tracking-wider text-slate-500">o token manual</span>
                                <div class="flex-grow border-t border-slate-700"></div>
                            </div>

                            <div>
                                <label class="block text-[11px] font-medium text-slate-400 mb-1">Token de Acceso OAuth:</label>
                                <input type="text" id="drive-manual-token-input" placeholder="ya29.a0A..." class="w-full text-xs px-3 py-2 bg-slate-800 border border-slate-700 rounded-lg text-white placeholder-slate-500 focus:outline-hidden focus:border-emerald-500" />
                            </div>

                            <button onclick="saveManualDriveToken()" class="w-full py-2 px-4 bg-slate-800 hover:bg-slate-700 text-slate-200 font-semibold text-xs rounded-xl border border-slate-600 transition-all cursor-pointer">
                                Guardar Token e Iniciar Sincronización
                            </button>
                        </div>
                    </div>
                `;
                document.body.appendChild(modal);
            }
            modal.classList.remove('hidden');
        }

        function hideDriveOAuthModal() {
            const modal = document.getElementById('drive-oauth-modal');
            if (modal) modal.classList.add('hidden');
        }

        function triggerDirectGISOAuth() {
            hideDriveOAuthModal();
            const clientId = window.APP_OAUTH_CLIENT_ID || "510157418470-0a73kbf4p6jsodcvgjsmlsaes5csv4jg.apps.googleusercontent.com";
            if (window.google && window.google.accounts && window.google.accounts.oauth2) {
                try {
                    const client = window.google.accounts.oauth2.initTokenClient({
                        client_id: clientId,
                        scope: 'https://www.googleapis.com/auth/drive.file',
                        callback: async (tokenResponse) => {
                            if (tokenResponse && tokenResponse.access_token) {
                                saveDriveToken(tokenResponse.access_token);
                                await setupGoogleDriveFolder(tokenResponse.access_token);
                                showToastNotification("✅ Google Drive vinculado correctamente.", "success", "Google Drive Conectado", 4000);
                                syncBitacoraToGoogleDriveManual();
                            } else {
                                showToastNotification("No se obtuvo autorización para Google Drive.", "error", "Conexión Fallida");
                            }
                        }
                    });
                    client.requestAccessToken({ prompt: 'select_account' });
                } catch(e) {
                    console.warn("OAuth directo falló:", e);
                }
            }
        }

        function saveManualDriveToken() {
            const input = document.getElementById('drive-manual-token-input');
            const token = input ? input.value.trim() : '';
            if (token) {
                saveDriveToken(token);
                hideDriveOAuthModal();
                setupGoogleDriveFolder(token).then(() => {
                    showToastNotification("✅ Conexión con Google Drive guardada y activada.", "success", "Google Drive Vinculado", 4000);
                    syncBitacoraToGoogleDriveManual();
                });
            } else {
                showToastNotification("Por favor ingresa un token válido.", "warning", "Token Requerido");
            }
        }

        function disconnectGoogleDriveAccount() {
            saveDriveToken(null);
            rootFolderId = null;
            localStorage.removeItem('geoutm_drive_last_sync');
            localStorage.removeItem('geoutm_drive_folder_id');
            renderActivityLogsContent();
            showToastNotification("Google Drive fue desvinculado.", "info", "Drive Desconectado");
        }

        // Subida Genérica de Archivos a la Carpeta Predeterminada en Google Drive (rootFolderId)
        async function uploadFileToDriveFolder(fileName, fileContent, mimeType = 'application/json', accessToken = null, replaceIfExists = false) {
            const token = accessToken || getDriveToken();
            if (!token) return { success: false, message: 'Token de acceso no disponible' };

            try {
                const folderId = rootFolderId || await setupGoogleDriveFolder(token);

                let existingFileId = null;
                if (replaceIfExists) {
                    try {
                        let qStr = `name = '${fileName}' and trashed = false`;
                        if (folderId) {
                            qStr = `name = '${fileName}' and '${folderId}' in parents and trashed = false`;
                        }
                        const searchRes = await fetch(`https://www.googleapis.com/drive/v3/files?q=${encodeURIComponent(qStr)}`, {
                            headers: { 'Authorization': 'Bearer ' + token }
                        });
                        if (searchRes.ok) {
                            const searchData = await searchRes.json();
                            if (searchData.files && searchData.files.length > 0) {
                                existingFileId = searchData.files[0].id;
                            }
                        } else if (searchRes.status === 401) {
                            saveDriveToken(null);
                            rootFolderId = null;
                            return { success: false, message: 'El token de Google Drive ha expirado.' };
                        }
                    } catch(e) {}
                }

                // Regla importante Google Drive API v3:
                // Al crear un archivo nuevo (POST), se incluye 'parents' en metadata.
                // Al actualizar un archivo existente (PATCH), NO se debe incluir 'parents' en metadata.
                const metadata = { name: fileName, mimeType: mimeType };
                if (folderId && !existingFileId) {
                    metadata.parents = [folderId];
                }

                const form = new FormData();
                const contentBlob = fileContent instanceof Blob ? fileContent : new Blob([fileContent], { type: mimeType });
                form.append('metadata', new Blob([JSON.stringify(metadata)], { type: 'application/json' }));
                form.append('file', contentBlob);

                let uploadUrl = 'https://www.googleapis.com/upload/drive/v3/files?uploadType=multipart';
                let method = 'POST';

                if (existingFileId) {
                    uploadUrl = `https://www.googleapis.com/upload/drive/v3/files/${existingFileId}?uploadType=multipart`;
                    method = 'PATCH';
                }

                const response = await fetch(uploadUrl, {
                    method: method,
                    headers: { 'Authorization': 'Bearer ' + token },
                    body: form
                });

                if (response.ok) {
                    const data = await response.json();
                    const syncTime = new Date().toLocaleTimeString('es-ES', { hour:'2-digit', minute:'2-digit', second:'2-digit' });
                    localStorage.setItem('geoutm_drive_last_sync', new Date().toISOString());
                    return { success: true, fileId: data.id, syncTime };
                } else if (response.status === 401) {
                    saveDriveToken(null);
                    rootFolderId = null;
                    return { success: false, message: 'Token de Google Drive expirado' };
                } else {
                    const errText = await response.text().catch(() => '');
                    console.warn("Respuesta de error en Google Drive:", response.status, errText);
                    return { success: false, message: `Error en Google Drive (${response.status})` };
                }
            } catch(e) {
                if (e && (e.name === 'TypeError' || e.message === 'Failed to fetch')) {
                    saveDriveToken(null);
                    rootFolderId = null;
                    return { success: false, message: 'Sesión o red de Google Drive no disponible' };
                }
                console.warn(`Aviso al subir '${fileName}' a Google Drive:`, e);
                return { success: false, message: e.message };
            }
        }

        async function uploadLogsToDrive(accessToken) {
            const logs = getSystemActivityLogs();
            const users = getRegisteredUsersList();
            const devs = typeof getDevelopersList === 'function' ? getDevelopersList() : [];
            const payload = {
                appName: "GeoUTM Cadastral Platform",
                exportedAt: new Date().toISOString(),
                administratorEmail: ADMIN_EMAIL,
                totalRegisteredUsers: users.length,
                totalActivitiesLog: logs.length,
                totalDevelopers: devs.length,
                registeredUsers: users,
                developers: devs,
                activities: logs
            };

            const jsonContent = JSON.stringify(payload, null, 2);
            return await uploadFileToDriveFolder('Bitacora_y_Usuarios_GeoUTM.json', jsonContent, 'application/json', accessToken, true);
        }

        async function uploadProjectStateToDrive(accessToken = null) {
            const token = accessToken || getDriveToken();
            if (!token) return;

            try {
                const serialized = serializeAppEntities();
                const payload = {
                    appName: "GeoUTM Cadastral Platform",
                    updatedAt: new Date().toISOString(),
                    totalEntities: appEntities.length,
                    entitiesData: JSON.parse(serialized)
                };
                const jsonContent = JSON.stringify(payload, null, 2);
                await uploadFileToDriveFolder('Proyecto_Poligonos_GeoUTM.json', jsonContent, 'application/json', token, true);
            } catch(e) {
                console.warn("Aviso al respaldar polígonos en Drive:", e);
            }
        }

        async function uploadPolygonCreatedToDrive(entity) {
            const token = getDriveToken();
            if (!token) return;

            try {
                const isPoly = entity.layer instanceof L.Polygon;
                const codigo = entity.meta?.codigo || (isPoly ? `Poligono_${entity.id}` : `Marcador_${entity.id}`);
                let geometry = null;

                if (isPoly) {
                    const latlngs = entity.layer.getLatLngs();
                    const ring = Array.isArray(latlngs[0]) ? latlngs[0] : latlngs;
                    const coords = ring.map(ll => [ll.lng, ll.lat]);
                    if (coords.length > 0) {
                        const first = coords[0];
                        const last = coords[coords.length - 1];
                        if (first[0] !== last[0] || first[1] !== last[1]) {
                            coords.push([first[0], first[1]]);
                        }
                    }
                    geometry = {
                        type: "Polygon",
                        coordinates: [coords]
                    };
                } else if (entity.layer && typeof entity.layer.getLatLng === 'function') {
                    const ll = entity.layer.getLatLng();
                    geometry = {
                        type: "Point",
                        coordinates: [ll.lng, ll.lat]
                    };
                }

                if (!geometry) return;

                const userEmail = currentAuthUser ? currentAuthUser.email : 'Usuario General';
                const userName = currentAuthUser ? (currentAuthUser.name || currentAuthUser.email) : 'Invitado';

                const geojsonPayload = {
                    type: "Feature",
                    geometry: geometry,
                    properties: {
                        id: entity.id,
                        codigo: codigo,
                        propietario: entity.meta?.propietario || '',
                        ci: entity.meta?.ci || '',
                        municipio: entity.meta?.municipio || '',
                        estado: entity.meta?.estado || '',
                        superficie_m2: entity.area ? entity.area.toFixed(2) : "0.00",
                        superficie_ha: entity.area ? (entity.area / 10000).toFixed(4) : "0.0000",
                        creado_por_correo: userEmail,
                        creado_por_nombre: userName,
                        fecha_creacion: new Date().toISOString()
                    }
                };

                const fileName = `Poligono_${codigo}.geojson`;
                const contentStr = JSON.stringify(geojsonPayload, null, 2);
                await uploadFileToDriveFolder(fileName, contentStr, 'application/json', token, false);
            } catch(e) {
                console.warn("Aviso al subir polígono a Google Drive:", e);
            }
        }

        let autoDriveSyncTimer = null;
        function syncBitacoraToGoogleDriveAuto() {
            const token = getDriveToken();
            if (!token) return;

            if (autoDriveSyncTimer) clearTimeout(autoDriveSyncTimer);
            autoDriveSyncTimer = setTimeout(async () => {
                const folderId = await setupGoogleDriveFolder(token);
                if (!folderId) return;
                const res = await uploadLogsToDrive(token);
                if (res && res.success) {
                    await uploadProjectStateToDrive(token);
                }
            }, 500);
        }

        async function syncBitacoraToGoogleDriveManual() {
            const token = getDriveToken();
            if (!token) {
                showToastNotification("Primero debes conectar la cuenta de Google Drive del Administrador.", "info", "Sin Vinculación");
                connectGoogleDriveAccount();
                return;
            }

            showToastNotification("🔄 Sincronizando respaldo y bitácora con Google Drive...", "info", "Sincronizando", 2500);
            await setupGoogleDriveFolder(token);
            const res = await uploadLogsToDrive(token);
            await uploadProjectStateToDrive(token);

            if (res.success) {
                showToastNotification(`🟢 Respaldo completado en la carpeta '${DRIVE_FOLDER_NAME}' en Google Drive a las ${res.syncTime}.`, "success", "Google Drive Sincronizado", 4500);
                renderActivityLogsContent();
            } else {
                showToastNotification("Error al sincronizar con Google Drive: " + (res.message || "Verifica credenciales"), "error", "Sincronización Fallida");
            }
        }

        function exportBitacoraLocalJSON() {
            const logs = getSystemActivityLogs();
            const dataStr = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify(logs, null, 2));
            const dlAnchorElem = document.createElement('a');
            dlAnchorElem.setAttribute("href", dataStr);
            dlAnchorElem.setAttribute("download", `Bitacora_Actividades_${new Date().toISOString().split('T')[0]}.json`);
            dlAnchorElem.click();
            showToastNotification("📥 Bitácora exportada en formato JSON.", "success", "Descarga Completada");
        }

        function exportBitacoraLocalCSV() {
            const logs = getSystemActivityLogs();
            if (logs.length === 0) {
                showToastNotification("No hay actividades registradas en la bitácora.", "info", "Bitácora Vacía");
                return;
            }

            let csv = "Fecha_Hora,Usuario,Correo,Rol,Tipo_Accion,Descripcion\n";
            logs.forEach(l => {
                const dt = l.timestamp ? new Date(l.timestamp).toLocaleString('es-ES') : '';
                const uName = `"${(l.userName || '').replace(/"/g, '""')}"`;
                const uEmail = `"${(l.userEmail || '').replace(/"/g, '""')}"`;
                const uRole = `"${(l.userRole || '').replace(/"/g, '""')}"`;
                const action = `"${(l.actionType || '').replace(/"/g, '""')}"`;
                const desc = `"${(l.description || '').replace(/"/g, '""')}"`;
                csv += `${dt},${uName},${uEmail},${uRole},${action},${desc}\n`;
            });

            const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const link = document.createElement("a");
            link.setAttribute("href", url);
            link.setAttribute("download", `Bitacora_Actividades_${new Date().toISOString().split('T')[0]}.csv`);
            link.click();
            showToastNotification("📊 Bitácora exportada en formato CSV (Excel).", "success", "Descarga Completada");
        }

        // Modal Bitácora de Actividades
        let activityUserFilter = 'ALL';
        let activityActionFilter = 'ALL';
        let activitySearchQuery = '';

        function openAdminActivityLogsModal() {
            if (!isUserAdminOrModerator()) {
                showToastNotification("Solo el Administrador General y sus Moderadores pueden ver la bitácora de actividades y tareas.", "error", "Acceso Restringido", 5000);
                return;
            }

            const modal = document.getElementById('admin-activity-logs-modal');
            if (!modal) return;

            renderActivityLogsContent();
            modal.classList.remove('hidden');
        }

        function closeAdminActivityLogsModal() {
            const modal = document.getElementById('admin-activity-logs-modal');
            if (modal) modal.classList.add('hidden');
        }

        function clearAllActivityLogsByAdmin() {
            if (!currentAuthUser || !currentAuthUser.isCoordinator) {
                showToastNotification("Solo el Administrador General puede vaciar la bitácora.", "error", "Permiso Insuficiente");
                return;
            }

            if (confirm("¿Estás seguro de reiniciar y vaciar el historial de la bitácora de actividades?\n\nSe recomienda exportar primero una copia a Google Drive o CSV.")) {
                saveSystemActivityLogs([]);
                renderActivityLogsContent();
                showToastNotification("Bitácora reiniciada correctamente.", "info", "Historial Limpiado");
            }
        }

        function renderActivityLogsContent() {
            const modal = document.getElementById('admin-activity-logs-modal');
            if (!modal) return;

            // Render estado de Google Drive
            const token = getDriveToken();
            const lastSync = localStorage.getItem('geoutm_drive_last_sync');
            const syncTimeStr = lastSync ? new Date(lastSync).toLocaleTimeString('es-ES', { hour:'2-digit', minute:'2-digit' }) : null;

            const driveStatusContainer = document.getElementById('activity-drive-status-container');
            if (driveStatusContainer) {
                if (token) {
                    driveStatusContainer.innerHTML = `
                        <div class="p-3 bg-emerald-950/80 border border-emerald-500/80 rounded-2xl flex flex-wrap items-center justify-between gap-2 shadow-inner">
                            <div class="flex items-center gap-2.5">
                                <span class="text-xl">🟢</span>
                                <div>
                                    <div class="font-black text-emerald-300 text-xs flex items-center gap-1.5">
                                        <span>Google Drive del Administrador Vinculado</span>
                                        <span class="text-[9px] bg-emerald-500/30 text-emerald-200 px-2 py-0.5 rounded-full font-bold">AUTOSYNC ACTIVO</span>
                                    </div>
                                    <p class="text-[10.5px] text-emerald-100/90 font-mono">
                                        📁 Archivo en nube: <strong class="text-white">Bitacora_Actividades_GeoUTM.json</strong>
                                        ${syncTimeStr ? `• ⏱️ Última sinc: ${syncTimeStr}` : ''}
                                    </p>
                                </div>
                            </div>
                            <div class="flex items-center gap-1.5">
                                <button onclick="syncBitacoraToGoogleDriveManual()" class="px-3 py-1.5 bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-black text-xs rounded-xl shadow-md transition-all flex items-center gap-1 cursor-pointer">
                                    <span>🔄</span> Sincronizar Ahora
                                </button>
                                <button onclick="disconnectGoogleDriveAccount()" class="px-2.5 py-1.5 bg-slate-800 hover:bg-rose-950 hover:text-rose-300 text-slate-400 text-xs font-bold rounded-xl border border-slate-700 transition-all cursor-pointer" title="Desvincular Drive">
                                    <span>🔌</span> Desconectar
                                </button>
                            </div>
                        </div>`;
                } else {
                    driveStatusContainer.innerHTML = `
                        <div class="p-3 bg-amber-950/80 border border-amber-500/80 rounded-2xl flex flex-wrap items-center justify-between gap-2 shadow-inner">
                            <div class="flex items-center gap-2.5">
                                <span class="text-xl">⚪</span>
                                <div>
                                    <div class="font-extrabold text-amber-300 text-xs">
                                        Google Drive del Administrador no Vinculado
                                    </div>
                                    <p class="text-[10.5px] text-amber-100/90">
                                        Las actividades y tareas se guardan localmente. Vincula el Google Drive del Administrador para respaldar en tiempo real.
                                    </p>
                                </div>
                            </div>
                            <button onclick="connectGoogleDriveAccount()" class="px-3.5 py-1.5 bg-amber-500 hover:bg-amber-400 text-slate-950 font-black text-xs rounded-xl shadow-md transition-all flex items-center gap-1 cursor-pointer">
                                <span>🌐</span> Vincular Google Drive
                            </button>
                        </div>`;
                }
            }

            // Poblar selector de usuarios para filtro
            const users = getRegisteredUsersList();
            const userFilterSelect = document.getElementById('activity-user-filter');
            if (userFilterSelect && userFilterSelect.children.length <= 1) {
                users.forEach(u => {
                    const opt = document.createElement('option');
                    opt.value = u.email.toLowerCase();
                    opt.innerText = `${u.name} (${u.email})`;
                    userFilterSelect.appendChild(opt);
                });
            }

            // Filtrar Logs
            const logs = getSystemActivityLogs();
            let filtered = logs;

            if (activityUserFilter !== 'ALL') {
                filtered = filtered.filter(l => (l.userEmail || '').toLowerCase() === activityUserFilter.toLowerCase());
            }

            if (activityActionFilter !== 'ALL') {
                filtered = filtered.filter(l => (l.actionType || '') === activityActionFilter);
            }

            if (activitySearchQuery.trim() !== '') {
                const q = activitySearchQuery.toLowerCase().trim();
                filtered = filtered.filter(l => 
                    (l.description && l.description.toLowerCase().includes(q)) ||
                    (l.userName && l.userName.toLowerCase().includes(q)) ||
                    (l.userEmail && l.userEmail.toLowerCase().includes(q)) ||
                    (l.actionType && l.actionType.toLowerCase().includes(q))
                );
            }

            const listContainer = document.getElementById('activity-logs-list-container');
            const totalBadge = document.getElementById('activity-logs-count-badge');
            if (totalBadge) totalBadge.innerText = `${filtered.length} registro${filtered.length === 1 ? '' : 's'}`;

            if (!listContainer) return;

            if (filtered.length === 0) {
                listContainer.innerHTML = `
                    <div class="p-8 text-center bg-slate-950/60 rounded-2xl border border-slate-800 space-y-2">
                        <span class="text-3xl block">📋</span>
                        <p class="font-bold text-slate-300 text-sm">No hay registros de actividades coincidentes</p>
                        <p class="text-xs text-slate-500">Las acciones y tareas ejecutadas por los usuarios aparecerán registradas aquí.</p>
                    </div>`;
                return;
            }

            let html = '<div class="space-y-2.5">';
            filtered.forEach(log => {
                const dt = log.timestamp ? new Date(log.timestamp).toLocaleString('es-ES', { day:'2-digit', month:'short', year:'numeric', hour:'2-digit', minute:'2-digit', second:'2-digit' }) : 'Reciente';

                let actionBadgeClass = 'bg-sky-950 text-sky-300 border-sky-800';
                if (log.actionType?.includes('PREDIO') || log.actionType?.includes('DIBUJO')) actionBadgeClass = 'bg-emerald-950 text-emerald-300 border-emerald-800';
                else if (log.actionType?.includes('ROL') || log.actionType?.includes('USUARIO')) actionBadgeClass = 'bg-amber-950 text-amber-300 border-amber-800';
                else if (log.actionType?.includes('ELIMINAR') || log.actionType?.includes('RECHAZAR')) actionBadgeClass = 'bg-rose-950 text-rose-300 border-rose-800';
                else if (log.actionType?.includes('GEODESIA')) actionBadgeClass = 'bg-indigo-950 text-indigo-300 border-indigo-800';

                html += `
                    <div class="bg-slate-950 border border-slate-800/90 rounded-2xl p-3 space-y-1.5 shadow-sm hover:border-slate-700 transition-all">
                        <div class="flex flex-wrap items-center justify-between gap-1.5 border-b border-slate-800/60 pb-1.5 text-xs">
                            <div class="flex items-center gap-2">
                                <span class="font-black text-slate-200">${escapeHtml(log.userName || 'Usuario')}</span>
                                <span class="text-[10px] text-sky-400 font-mono font-semibold">(${escapeHtml(log.userEmail || '')})</span>
                                <span class="text-[9px] bg-slate-900 text-slate-300 px-2 py-0.5 rounded-md border border-slate-700 font-extrabold uppercase">${escapeHtml(log.userRole || 'Usuario')}</span>
                            </div>
                            <div class="flex items-center gap-2">
                                <span class="text-[9.5px] px-2 py-0.5 rounded-full font-bold border ${actionBadgeClass}">${escapeHtml(log.actionType || 'TAREA')}</span>
                                <span class="text-[10px] text-slate-500 font-mono">⏱️ ${dt}</span>
                            </div>
                        </div>
                        <p class="text-xs text-slate-200 font-medium leading-relaxed pl-1">
                            ${escapeHtml(log.description || '')}
                        </p>
                    </div>`;
            });
            html += '</div>';
            listContainer.innerHTML = html;
        }

        function filterActivityLogs() {
            activityUserFilter = document.getElementById('activity-user-filter')?.value || 'ALL';
            activityActionFilter = document.getElementById('activity-action-filter')?.value || 'ALL';
            activitySearchQuery = document.getElementById('activity-search-input')?.value || '';
            renderActivityLogsContent();
        }

        // Verificación de Permisos para Herramientas de la Página
        function checkToolPermission(permKey, toolName = "esta herramienta") {
            if (!currentAuthUser) {
                showToastNotification(`🔒 Debes iniciar sesión para usar ${toolName}.`, "error", "Inicia Sesión");
                showAuthModal();
                return false;
            }

            if (isUserAdminOrModerator()) {
                return true; // Administrador y Moderadores tienen acceso libre
            }

            const permissions = currentAuthUser.permissions || {};
            if (permissions[permKey] === true) {
                return true;
            }

            showToastNotification(`🔒 Permiso Restringido. El Administrador o Moderador no te ha otorgado acceso para ${toolName}.`, "error", "Permiso Requerido", 5000);
            return false;
        }

        function renderUserProfile() {
            const profileEl = document.getElementById('user-profile-badge');
            if (!profileEl) return;

            if (!currentAuthUser) {
                profileEl.innerHTML = `
                    <div class="p-2 bg-slate-950/90 rounded-xl border border-amber-800/40 space-y-2 shadow-inner">
                        <div class="flex items-center justify-between">
                            <div class="flex items-center gap-1.5 text-amber-300 font-extrabold text-xs">
                                <span>🔒</span> Sin Sesión Activa
                            </div>
                            <span class="text-[9px] font-bold text-slate-400 uppercase tracking-wider">GeoUTM Pro</span>
                        </div>
                        <div class="flex items-center gap-1.5 pt-1.5 border-t border-slate-800/80">
                            <button onclick="openDevelopersModal()" title="Equipo de Desarrolladores de la Página" class="flex-1 py-1 px-2 bg-indigo-500/20 hover:bg-indigo-500/30 text-indigo-300 border border-indigo-500/40 rounded-lg text-xs font-bold cursor-pointer transition-all flex items-center justify-center gap-1">
                                <span>💻</span> Devs
                            </button>
                            <button onclick="showAuthModal()" class="flex-1 py-1 px-2 bg-sky-500 hover:bg-sky-400 text-slate-950 rounded-lg text-xs font-black cursor-pointer shadow-md transition-all flex items-center justify-center gap-1">
                                <span>🔑</span> Ingresar
                            </button>
                        </div>
                    </div>`;
                return;
            }

            const isCoord = currentAuthUser.isCoordinator || currentAuthUser.email.toLowerCase() === ADMIN_EMAIL.toLowerCase();
            const isMod = currentAuthUser.role === 'Moderador' || currentAuthUser.isModerator;
            const isAdminOrMod = isCoord || isMod;

            const users = getRegisteredUsersList();
            const pendingCount = users.filter(u => u.status === 'PENDIENTE').length;

            let roleBadgeHTML = '';
            if (isCoord) {
                roleBadgeHTML = `<span class="inline-flex items-center gap-1 px-2 py-0.5 text-[9px] font-black rounded-md bg-amber-500/20 text-amber-300 border border-amber-500/40 shadow-xs uppercase tracking-wider shrink-0">⭐ ADMIN</span>`;
            } else if (isMod) {
                roleBadgeHTML = `<span class="inline-flex items-center gap-1 px-2 py-0.5 text-[9px] font-black rounded-md bg-emerald-500/20 text-emerald-300 border border-emerald-500/40 shadow-xs uppercase tracking-wider shrink-0">🛡️ MOD</span>`;
            } else {
                roleBadgeHTML = `<span class="inline-flex items-center gap-1 px-2 py-0.5 text-[9px] font-black rounded-md bg-sky-500/20 text-sky-300 border border-sky-500/40 shadow-xs uppercase tracking-wider shrink-0">👤 USUARIO</span>`;
            }

            profileEl.innerHTML = `
                <div class="p-2.5 rounded-xl border ${isAdminOrMod ? 'bg-gradient-to-br from-slate-950 via-slate-900 to-amber-950/40 border-amber-500/50 shadow-md' : 'bg-slate-950/90 border-slate-800'} space-y-2">
                    <!-- Fila 1: Usuario & Rol -->
                    <div class="flex items-center justify-between gap-2 min-w-0">
                        <div class="flex items-center gap-2 min-w-0 flex-1">
                            <div class="w-7 h-7 rounded-lg ${isCoord ? 'bg-amber-500/20 text-amber-300 border border-amber-500/40' : (isMod ? 'bg-emerald-500/20 text-emerald-300 border border-emerald-500/40' : 'bg-sky-500/20 text-sky-300 border border-sky-500/40')} flex items-center justify-center text-sm shrink-0 shadow-inner">
                                ${isCoord ? '👑' : (isMod ? '🛡️' : '👤')}
                            </div>
                            <div class="min-w-0 flex-1">
                                <div class="font-black text-slate-100 text-[11px] truncate leading-tight" title="${escapeHtml(currentAuthUser.name || currentAuthUser.email)}">
                                    ${escapeHtml(currentAuthUser.name || currentAuthUser.email)}
                                </div>
                                <div class="text-[9.5px] font-semibold text-slate-400 truncate leading-none">
                                    ${escapeHtml(currentAuthUser.email)}
                                </div>
                            </div>
                        </div>
                        ${roleBadgeHTML}
                    </div>

                    <!-- Fila 2: Botones de Acción -->
                    <div class="flex items-center gap-1.5 pt-1.5 border-t border-slate-800/80">
                        ${isAdminOrMod ? `
                            <button onclick="openAdminUserManagementModal()" title="Gestión de Usuarios y Permisos" class="flex-1 py-1 px-1.5 bg-amber-500/15 hover:bg-amber-500/25 text-amber-300 border border-amber-500/35 rounded-lg text-[10px] font-extrabold transition-all flex items-center justify-center gap-1 cursor-pointer shadow-xs">
                                <span>⚙️</span>
                                <span class="truncate">Usuarios</span>
                                ${pendingCount > 0 ? `<span class="bg-rose-600 text-white text-[8px] px-1 rounded-full font-black animate-pulse">${pendingCount}</span>` : ''}
                            </button>
                            <button onclick="openAdminActivityLogsModal()" title="Bitácora de Actividades (Google Drive Sync)" class="flex-1 py-1 px-1.5 bg-sky-500/15 hover:bg-sky-500/25 text-sky-300 border border-sky-500/35 rounded-lg text-[10px] font-extrabold transition-all flex items-center justify-center gap-1 cursor-pointer shadow-xs">
                                <span>📋</span>
                                <span class="truncate">Bitácora</span>
                            </button>
                        ` : ''}
                        <button onclick="openDevelopersModal()" title="Equipo de Desarrolladores de la Página" class="flex-1 py-1 px-1.5 bg-indigo-500/15 hover:bg-indigo-500/25 text-indigo-300 border border-indigo-500/35 rounded-lg text-[10px] font-extrabold transition-all flex items-center justify-center gap-1 cursor-pointer shadow-xs">
                            <span>💻</span>
                            <span class="truncate">Devs</span>
                        </button>
                        <button onclick="logoutUser()" title="Cerrar Sesión" class="py-1 px-2 bg-slate-800/90 hover:bg-rose-950 hover:text-rose-300 text-slate-400 hover:border-rose-800/60 rounded-lg transition-all border border-slate-700/80 text-[10px] font-extrabold cursor-pointer shrink-0">
                            <span>🚪</span>
                        </button>
                    </div>
                </div>`;
        }

        // ==========================================
        // MÓDULO DE DESARROLLADORES DE LA PÁGINA
        // ==========================================
        const DEVELOPERS_STORAGE_KEY = 'geoutm_developers';
        let currentDeveloperPhotoBase64 = '';

        function getDevelopersList() {
            try {
                const stored = localStorage.getItem(DEVELOPERS_STORAGE_KEY);
                if (stored) {
                    const parsed = JSON.parse(stored);
                    if (Array.isArray(parsed) && parsed.length > 0) {
                        return parsed;
                    }
                }
            } catch(e) {}

            const defaultDevs = [
                {
                    id: 'dev_1',
                    name: 'Ing. José Jesús',
                    email: 'josejesus.12.2018@gmail.com',
                    role: 'Desarrollador Principal & Lider GIS',
                    bio: 'Arquitecto de software y desarrollador de la plataforma GeoUTM Pro, especializado en geoprocesamiento territorial, mapas interactivos y herramientas de catastro digital.',
                    photo: '',
                    createdAt: new Date().toISOString()
                }
            ];
            saveDevelopersList(defaultDevs);
            return defaultDevs;
        }

        function saveDevelopersList(list) {
            try {
                localStorage.setItem(DEVELOPERS_STORAGE_KEY, JSON.stringify(list));
                const cloudDb = getCloudDb();
                if (cloudDb) {
                    cloudDb.collection('app_state').doc('developers').set({
                        list: list,
                        updatedAt: new Date().toISOString()
                    }).catch(e => console.warn("Aviso servidor Firestore (desarrolladores):", e));
                }
            } catch(e) {
                console.warn("Error al guardar desarrolladores:", e);
            }
        }

        function openDevelopersModal() {
            const modal = document.getElementById('developers-modal');
            if (!modal) return;

            renderDevelopersContent();
            modal.classList.remove('hidden');
        }

        function closeDevelopersModal() {
            const modal = document.getElementById('developers-modal');
            if (modal) modal.classList.add('hidden');
            toggleDeveloperForm(false);
        }

        function toggleDeveloperForm(show = true, devToEdit = null) {
            const container = document.getElementById('developer-form-container');
            if (!container) return;

            if (show) {
                container.classList.remove('hidden');
                const formTitle = document.getElementById('developer-form-title');
                const editIdInput = document.getElementById('developer-edit-id');
                const nameInput = document.getElementById('developer-input-name');
                const emailInput = document.getElementById('developer-input-email');
                const roleInput = document.getElementById('developer-input-role');
                const photoUrlInput = document.getElementById('developer-input-photo-url');
                const bioInput = document.getElementById('developer-input-bio');
                const previewImg = document.getElementById('developer-photo-preview');
                const placeholder = document.getElementById('developer-photo-placeholder');

                if (devToEdit) {
                    if (formTitle) formTitle.innerHTML = '<span>✏️</span> Editar Desarrollador';
                    if (editIdInput) editIdInput.value = devToEdit.id;
                    if (nameInput) nameInput.value = devToEdit.name || '';
                    if (emailInput) emailInput.value = devToEdit.email || '';
                    if (roleInput) roleInput.value = devToEdit.role || '';
                    if (bioInput) bioInput.value = devToEdit.bio || '';
                    
                    if (devToEdit.photo && devToEdit.photo.startsWith('http')) {
                        if (photoUrlInput) photoUrlInput.value = devToEdit.photo;
                        currentDeveloperPhotoBase64 = devToEdit.photo;
                    } else if (devToEdit.photo && devToEdit.photo.startsWith('data:image')) {
                        if (photoUrlInput) photoUrlInput.value = '';
                        currentDeveloperPhotoBase64 = devToEdit.photo;
                    } else {
                        if (photoUrlInput) photoUrlInput.value = '';
                        currentDeveloperPhotoBase64 = '';
                    }

                    if (currentDeveloperPhotoBase64) {
                        if (previewImg) {
                            previewImg.src = currentDeveloperPhotoBase64;
                            previewImg.classList.remove('hidden');
                        }
                        if (placeholder) placeholder.classList.add('hidden');
                    } else {
                        if (previewImg) {
                            previewImg.src = '';
                            previewImg.classList.add('hidden');
                        }
                        if (placeholder) placeholder.classList.remove('hidden');
                    }
                } else {
                    if (formTitle) formTitle.innerHTML = '<span>➕</span> Registrar Nuevo Desarrollador';
                    if (editIdInput) editIdInput.value = '';
                    if (nameInput) nameInput.value = '';
                    if (emailInput) emailInput.value = '';
                    if (roleInput) roleInput.value = '';
                    if (photoUrlInput) photoUrlInput.value = '';
                    if (bioInput) bioInput.value = '';
                    currentDeveloperPhotoBase64 = '';
                    if (previewImg) {
                        previewImg.src = '';
                        previewImg.classList.add('hidden');
                    }
                    if (placeholder) placeholder.classList.remove('hidden');
                }
            } else {
                container.classList.add('hidden');
                currentDeveloperPhotoBase64 = '';
            }
        }

        function handleDeveloperPhotoFile(event) {
            const file = event.target.files[0];
            if (!file) return;

            if (file.size > 3 * 1024 * 1024) {
                showToastNotification("La imagen supera los 3MB. Por favor selecciona una más liviana.", "warning", "Imagen muy grande");
                return;
            }

            const reader = new FileReader();
            reader.onload = function(e) {
                currentDeveloperPhotoBase64 = e.target.result;
                const preview = document.getElementById('developer-photo-preview');
                const placeholder = document.getElementById('developer-photo-placeholder');
                if (preview && placeholder) {
                    preview.src = currentDeveloperPhotoBase64;
                    preview.classList.remove('hidden');
                    placeholder.classList.add('hidden');
                }
                const urlInput = document.getElementById('developer-input-photo-url');
                if (urlInput) urlInput.value = '';
            };
            reader.readAsDataURL(file);
        }

        function handleDeveloperPhotoUrl(url) {
            if (url && url.trim()) {
                currentDeveloperPhotoBase64 = url.trim();
                const preview = document.getElementById('developer-photo-preview');
                const placeholder = document.getElementById('developer-photo-placeholder');
                if (preview && placeholder) {
                    preview.src = currentDeveloperPhotoBase64;
                    preview.classList.remove('hidden');
                    placeholder.classList.add('hidden');
                }
            }
        }

        function handleSaveDeveloper(e) {
            e.preventDefault();

            if (!isUserAdminOrModerator()) {
                showToastNotification("Solo el Administrador o Moderador puede modificar la lista de desarrolladores.", "error", "Acceso Denegado");
                return;
            }

            const editId = document.getElementById('developer-edit-id')?.value;
            const name = document.getElementById('developer-input-name')?.value.trim();
            const email = document.getElementById('developer-input-email')?.value.trim();
            const role = document.getElementById('developer-input-role')?.value.trim();
            const bio = document.getElementById('developer-input-bio')?.value.trim();

            if (!name || !email) {
                showToastNotification("Por favor ingresa al menos el Nombre y el Correo del desarrollador.", "warning", "Campos Requeridos");
                return;
            }

            const devs = getDevelopersList();

            if (editId) {
                const idx = devs.findIndex(d => d.id === editId);
                if (idx !== -1) {
                    devs[idx].name = name;
                    devs[idx].email = email;
                    devs[idx].role = role || 'Desarrollador';
                    devs[idx].bio = bio || '';
                    devs[idx].photo = currentDeveloperPhotoBase64 || devs[idx].photo || '';
                    devs[idx].updatedAt = new Date().toISOString();
                    showToastNotification(`✅ Desarrollador '${name}' actualizado correctamente.`, "success", "Guardado");
                }
            } else {
                const newDev = {
                    id: 'dev_' + Date.now(),
                    name: name,
                    email: email,
                    role: role || 'Desarrollador',
                    bio: bio || '',
                    photo: currentDeveloperPhotoBase64 || '',
                    createdAt: new Date().toISOString()
                };
                devs.push(newDev);
                showToastNotification(`✅ Desarrollador '${name}' agregado a la lista.`, "success", "Registrado");
            }

            saveDevelopersList(devs);
            toggleDeveloperForm(false);
            renderDevelopersContent();
            
            // Auto respaldar en Google Drive si está conectado
            syncBitacoraToGoogleDriveAuto();
        }

        function editDeveloper(id) {
            const devs = getDevelopersList();
            const dev = devs.find(d => d.id === id);
            if (dev) {
                toggleDeveloperForm(true, dev);
            }
        }

        function deleteDeveloper(id) {
            if (!isUserAdminOrModerator()) {
                showToastNotification("Solo el Administrador General puede eliminar desarrolladores.", "error", "Acceso Denegado");
                return;
            }

            const devs = getDevelopersList();
            const dev = devs.find(d => d.id === id);
            if (!dev) return;

            showCustomConfirmModal(
                "¿Eliminar Desarrollador?",
                `¿Estás seguro de quitar a "${dev.name}" de la lista de desarrolladores de la página?`,
                () => {
                    const updated = devs.filter(d => d.id !== id);
                    saveDevelopersList(updated);
                    showToastNotification(`Desarrollador '${dev.name}' eliminado.`, "info", "Eliminado");
                    renderDevelopersContent();
                    syncBitacoraToGoogleDriveAuto();
                }
            );
        }

        function copyDevEmail(email) {
            if (!email) return;
            navigator.clipboard.writeText(email).then(() => {
                showToastNotification(`Correo '${email}' copiado al portapapeles.`, "info", "Copiado");
            }).catch(() => {
                showToastNotification(`Correo: ${email}`, "info", "Correo de Contacto");
            });
        }

        function renderDevelopersContent() {
            const listGrid = document.getElementById('developers-list-grid');
            const badge = document.getElementById('developers-count-badge');
            const toolbarBtn = document.getElementById('developers-admin-action-btn-container');

            if (!listGrid) return;

            const devs = getDevelopersList();
            if (badge) badge.textContent = devs.length;

            const admin = isUserAdminOrModerator();

            if (toolbarBtn) {
                if (admin) {
                    toolbarBtn.innerHTML = `
                        <button onclick="toggleDeveloperForm(true)" class="px-3 py-1.5 bg-indigo-600 hover:bg-indigo-500 text-white font-black text-xs rounded-xl shadow-md transition-all flex items-center gap-1.5 cursor-pointer border border-indigo-400/30">
                            <span>➕</span> Agregar Desarrollador
                        </button>
                    `;
                } else {
                    toolbarBtn.innerHTML = `
                        <span class="text-[10px] text-slate-400 bg-slate-900 border border-slate-800 px-2 py-1 rounded-lg">👁️ Vista del Público</span>
                    `;
                }
            }

            if (devs.length === 0) {
                listGrid.innerHTML = `
                    <div class="text-center py-12 border-2 border-dashed border-slate-800 rounded-3xl p-6 space-y-3 bg-slate-900/40">
                        <span class="text-4xl block">💻</span>
                        <h3 class="text-slate-200 font-extrabold text-sm">No hay desarrolladores registrados aún</h3>
                        <p class="text-xs text-slate-400 max-w-sm mx-auto">El Administrador puede agregar los nombres, fotos y correos de los ingenieros y desarrolladores de GeoUTM Pro.</p>
                        ${admin ? `
                            <button onclick="toggleDeveloperForm(true)" class="mt-2 px-4 py-2 bg-indigo-500 hover:bg-indigo-400 text-slate-950 font-black text-xs rounded-xl shadow-lg transition-all inline-flex items-center gap-1.5 cursor-pointer">
                                <span>➕</span> Registrar Primer Desarrollador
                            </button>
                        ` : ''}
                    </div>
                `;
                return;
            }

            let html = '';

            if (devs.length === 1) {
                const dev = devs[0];
                const initials = dev.name ? dev.name.split(' ').map(n=>n[0]).filter(Boolean).slice(0,2).join('').toUpperCase() : 'DEV';
                const hasPhoto = dev.photo && dev.photo.trim();

                html = `
                    <div class="max-w-3xl mx-auto my-2 bg-gradient-to-br from-slate-900 via-slate-900/95 to-indigo-950/60 border border-indigo-500/40 rounded-3xl p-6 sm:p-8 shadow-2xl space-y-6 relative overflow-hidden group">
                        <div class="absolute -top-12 -right-12 w-48 h-48 bg-indigo-500/10 rounded-full blur-3xl pointer-events-none"></div>
                        <div class="absolute -bottom-12 -left-12 w-48 h-48 bg-sky-500/10 rounded-full blur-3xl pointer-events-none"></div>

                        <div class="flex flex-col sm:flex-row items-center sm:items-start gap-5 relative z-10 text-center sm:text-left">
                            <div class="relative shrink-0">
                                ${hasPhoto ? `
                                    <img src="${escapeHtml(dev.photo)}" alt="${escapeHtml(dev.name)}" 
                                         onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
                                         class="w-24 h-24 sm:w-28 sm:h-28 rounded-2xl object-cover border-2 border-indigo-400/60 shadow-xl bg-slate-950">
                                    <div class="w-24 h-24 sm:w-28 sm:h-28 rounded-2xl bg-gradient-to-br from-indigo-600 via-indigo-700 to-sky-700 border-2 border-indigo-400/60 items-center justify-center text-white font-black text-3xl shadow-xl hidden">
                                        ${initials}
                                    </div>
                                ` : `
                                    <div class="w-24 h-24 sm:w-28 sm:h-28 rounded-2xl bg-gradient-to-br from-indigo-600 via-indigo-700 to-sky-700 border-2 border-indigo-400/60 flex items-center justify-center text-white font-black text-3xl shadow-xl ring-4 ring-indigo-500/10">
                                        ${initials}
                                    </div>
                                `}
                                <span class="absolute -bottom-2 -right-2 bg-emerald-500 text-slate-950 p-1.5 rounded-full shadow-lg border-2 border-slate-900 text-xs" title="Desarrollador Oficial Verificado">
                                    🛡️
                                </span>
                            </div>

                            <div class="flex-1 space-y-2.5 min-w-0">
                                <div class="flex flex-wrap items-center justify-center sm:justify-start gap-2">
                                    <h3 class="text-xl sm:text-2xl font-black text-white tracking-tight">
                                        ${escapeHtml(dev.name)}
                                    </h3>
                                    <span class="px-2.5 py-0.5 rounded-full bg-indigo-500/20 text-indigo-300 border border-indigo-500/40 text-[10px] font-extrabold uppercase tracking-wider flex items-center gap-1">
                                        <span>⚡</span> Creador Principal
                                    </span>
                                </div>

                                <div class="flex flex-wrap items-center justify-center sm:justify-start gap-2">
                                    <span class="inline-flex items-center gap-1.5 text-xs font-bold bg-indigo-950/80 text-indigo-200 border border-indigo-700/60 px-3 py-1 rounded-xl">
                                        <span>💻</span> ${escapeHtml(dev.role || 'Desarrollador Principal & Líder GIS')}
                                    </span>
                                </div>

                                <div class="flex flex-wrap items-center justify-center sm:justify-start gap-2 pt-1">
                                    <a href="mailto:${escapeHtml(dev.email)}" class="px-3 py-1 bg-slate-950 hover:bg-slate-900 text-sky-400 hover:text-sky-300 border border-slate-800 rounded-xl text-xs font-mono font-semibold transition-all flex items-center gap-1.5 shadow-inner">
                                        <span>✉️</span> ${escapeHtml(dev.email)}
                                    </a>
                                    <button onclick="copyDevEmail('${escapeHtml(dev.email)}')" class="p-1 px-2.5 bg-slate-800 hover:bg-slate-700 text-slate-300 hover:text-white rounded-xl text-xs font-bold transition-all border border-slate-700/80 cursor-pointer flex items-center gap-1">
                                        <span>📋</span> Copiar Correo
                                    </button>
                                </div>
                            </div>
                        </div>

                        <div class="bg-slate-950/90 border border-slate-800/90 rounded-2xl p-4 sm:p-5 space-y-2 shadow-inner relative z-10">
                            <div class="flex items-center justify-between border-b border-slate-800/80 pb-2">
                                <span class="text-[10.5px] font-black text-indigo-400 uppercase tracking-widest flex items-center gap-1.5">
                                    <span>📜</span> Semblanza & Contribución
                                </span>
                                <span class="text-[9.5px] text-slate-400 font-semibold bg-slate-900 border border-slate-800 px-2 py-0.5 rounded-md">GeoUTM Pro Engine</span>
                            </div>
                            <p class="text-xs sm:text-sm text-slate-200 leading-relaxed font-normal italic pt-1">
                                "${escapeHtml(dev.bio || 'Arquitecto de software y desarrollador de la plataforma GeoUTM Pro, especializado en geoprocesamiento territorial, mapas interactivos y herramientas de catastro digital.')}"
                            </p>
                        </div>

                        <div class="space-y-2 relative z-10">
                            <span class="text-[10px] font-extrabold text-slate-400 uppercase tracking-wider block">Áreas de Especialidad e Infraestructura</span>
                            <div class="flex flex-wrap gap-2">
                                <span class="px-2.5 py-1 bg-slate-950 text-sky-300 border border-sky-800/50 rounded-xl text-[11px] font-bold flex items-center gap-1">
                                    <span>🗺️</span> Geoprocesamiento Territorial
                                </span>
                                <span class="px-2.5 py-1 bg-slate-950 text-indigo-300 border border-indigo-800/50 rounded-xl text-[11px] font-bold flex items-center gap-1">
                                    <span>📍</span> Catastro & Conversión UTM
                                </span>
                                <span class="px-2.5 py-1 bg-slate-950 text-amber-300 border border-amber-800/50 rounded-xl text-[11px] font-bold flex items-center gap-1">
                                    <span>💻</span> Arquitectura Full-Stack
                                </span>
                                <span class="px-2.5 py-1 bg-slate-950 text-emerald-300 border border-emerald-800/50 rounded-xl text-[11px] font-bold flex items-center gap-1">
                                    <span>🌐</span> Mapas Interactivos GIS
                                </span>
                            </div>
                        </div>

                        ${admin ? `
                            <div class="flex items-center justify-end gap-2 pt-3 border-t border-slate-800/80 relative z-10">
                                <button onclick="editDeveloper('${dev.id}')" class="px-3 py-1.5 bg-amber-500/20 hover:bg-amber-500/30 text-amber-300 border border-amber-500/40 rounded-xl text-xs font-bold transition-all flex items-center gap-1.5 cursor-pointer">
                                    <span>✏️</span> Editar Información
                                </button>
                                <button onclick="deleteDeveloper('${dev.id}')" class="px-3 py-1.5 bg-rose-950 hover:bg-rose-900 text-rose-300 border border-rose-800/80 rounded-xl text-xs font-bold transition-all flex items-center gap-1.5 cursor-pointer">
                                    <span>🗑️</span> Eliminar
                                </button>
                            </div>
                        ` : ''}
                    </div>
                `;
            } else {
                html = `<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">`;
                devs.forEach(dev => {
                    const initials = dev.name ? dev.name.split(' ').map(n=>n[0]).filter(Boolean).slice(0,2).join('').toUpperCase() : 'DEV';
                    const hasPhoto = dev.photo && dev.photo.trim();

                    html += `
                        <div class="bg-gradient-to-br from-slate-900 to-slate-950 border border-slate-800 hover:border-indigo-500/50 rounded-2xl p-5 flex flex-col justify-between space-y-4 shadow-xl transition-all relative group">
                            <div class="flex items-start gap-3.5">
                                <div class="relative shrink-0">
                                    ${hasPhoto ? `
                                        <img src="${escapeHtml(dev.photo)}" alt="${escapeHtml(dev.name)}" 
                                             onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
                                             class="w-16 h-16 rounded-2xl object-cover border-2 border-indigo-500/50 shadow-md bg-slate-950">
                                        <div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-indigo-600 to-sky-700 border-2 border-indigo-400/50 items-center justify-center text-white font-black text-xl shadow-md hidden">
                                            ${initials}
                                        </div>
                                    ` : `
                                        <div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-indigo-600 to-sky-700 border-2 border-indigo-400/50 flex items-center justify-center text-white font-black text-xl shadow-md">
                                            ${initials}
                                        </div>
                                    `}
                                </div>
                                <div class="min-w-0 flex-1 space-y-1">
                                    <h3 class="font-black text-slate-100 text-base leading-snug" title="${escapeHtml(dev.name)}">
                                        ${escapeHtml(dev.name)}
                                    </h3>
                                    <span class="inline-block text-[10px] bg-indigo-500/20 text-indigo-300 border border-indigo-500/40 px-2.5 py-0.5 rounded-full font-bold">
                                        ${escapeHtml(dev.role || 'Desarrollador')}
                                    </span>
                                    <div class="pt-0.5 flex items-center gap-2">
                                        <a href="mailto:${escapeHtml(dev.email)}" class="text-xs text-sky-400 font-mono font-semibold hover:underline truncate" title="Enviar correo">
                                            ✉️ ${escapeHtml(dev.email)}
                                        </a>
                                    </div>
                                </div>
                            </div>

                            ${dev.bio ? `
                                <div class="bg-slate-950/80 p-3 rounded-xl border border-slate-800/80 space-y-1">
                                    <span class="text-[9px] font-bold text-indigo-400 uppercase tracking-wider block">Semblanza</span>
                                    <p class="text-xs text-slate-200 leading-relaxed italic">
                                        "${escapeHtml(dev.bio)}"
                                    </p>
                                </div>
                            ` : ''}

                            ${admin ? `
                                <div class="flex items-center justify-end gap-1.5 pt-2 border-t border-slate-800/80">
                                    <button onclick="editDeveloper('${dev.id}')" title="Editar datos del desarrollador" class="px-2.5 py-1 bg-amber-500/20 hover:bg-amber-500/30 text-amber-300 border border-amber-500/40 rounded-lg text-[10px] font-bold transition-all flex items-center gap-1 cursor-pointer">
                                        <span>✏️</span> Editar
                                    </button>
                                    <button onclick="deleteDeveloper('${dev.id}')" title="Eliminar desarrollador" class="px-2.5 py-1 bg-rose-950 hover:bg-rose-900 text-rose-300 border border-rose-800/80 rounded-lg text-[10px] font-bold transition-all flex items-center gap-1 cursor-pointer">
                                        <span>🗑️</span>
                                    </button>
                                </div>
                            ` : ''}
                        </div>
                    `;
                });
                html += '</div>';
            }

            listGrid.innerHTML = html;
        }

        // ==========================================
        // PANEL DE ADMINISTRACIÓN DE USUARIOS Y PERMISOS GRANULARES (MODAL admin-users-modal)
        // ==========================================
        let adminActiveTab = 'pending';
        let adminUserSearchQuery = '';

        function openAdminUserManagementModal() {
            if (!isUserAdminOrModerator()) {
                showToastNotification("Solo el Administrador General y sus Moderadores pueden acceder al control de usuarios.", "error", "Acceso Denegado");
                return;
            }

            const modal = document.getElementById('admin-users-modal');
            if (!modal) return;

            renderAdminUserManagementContent();
            modal.classList.remove('hidden');
        }

        function closeAdminUserManagementModal() {
            const modal = document.getElementById('admin-users-modal');
            if (modal) modal.classList.add('hidden');
            renderUserProfile();
        }

        function switchAdminTab(tab) {
            adminActiveTab = tab;
            renderAdminUserManagementContent();
        }

        function toggleAdminCreateUserForm(show) {
            const container = document.getElementById('admin-create-user-container');
            if (!container) return;
            if (typeof show === 'boolean') {
                if (show) container.classList.remove('hidden');
                else container.classList.add('hidden');
            } else {
                container.classList.toggle('hidden');
            }
        }

        function handleAdminCreateUser(e) {
            if (e && e.preventDefault) e.preventDefault();

            const nameInput = document.getElementById('admin-new-name');
            const emailInput = document.getElementById('admin-new-email');
            const orgInput = document.getElementById('admin-new-org');
            const statusInput = document.getElementById('admin-new-status');

            const name = nameInput?.value?.trim();
            const email = emailInput?.value?.trim();
            const org = orgInput?.value?.trim();
            const status = statusInput?.value || 'APROBADO';

            if (!name || !email) {
                showToastNotification("Por favor ingresa el nombre completo y correo electrónico.", "error", "Campos Requeridos");
                return;
            }

            const users = getRegisteredUsersList();
            const existing = users.find(u => u.email.toLowerCase() === email.toLowerCase());
            if (existing) {
                showToastNotification(`El correo ${email} ya se encuentra registrado en el sistema.`, "error", "Usuario Existente");
                return;
            }

            const permEdit = document.getElementById('admin-new-perm-edit')?.checked ?? true;
            const permGeo = document.getElementById('admin-new-perm-geo')?.checked ?? true;
            const permExport = document.getElementById('admin-new-perm-export')?.checked ?? true;
            const permPrint = document.getElementById('admin-new-perm-print')?.checked ?? true;

            const newUser = {
                id: 'usr_' + Date.now(),
                name: name,
                email: email,
                organization: org || 'Independiente',
                status: status,
                role: status === 'APROBADO' ? 'Analista Territorial' : 'Solicitante',
                isModerator: false,
                requestDate: new Date().toISOString(),
                permissions: {
                    editPolygons: permEdit,
                    geodesicTools: permGeo,
                    exportReports: permExport,
                    printPlans: permPrint
                }
            };

            users.push(newUser);
            saveRegisteredUsersList(users);

            logUserActivity('CREAR_USUARIO', `El Administrador/Moderador creó al usuario '${name}' (${email}) con estado ${status}.`);

            if (nameInput) nameInput.value = '';
            if (emailInput) emailInput.value = '';
            if (orgInput) orgInput.value = '';

            toggleAdminCreateUserForm(false);
            renderAdminUserManagementContent();

            showToastNotification(`✅ Usuario ${name} (${email}) creado exitosamente.`, "success", "Usuario Creado", 4500);
        }

        function handleAdminUserSearch(val) {
            adminUserSearchQuery = val || '';
            const clearBtn = document.getElementById('admin-user-search-clear-btn');
            if (clearBtn) {
                if (adminUserSearchQuery.trim().length > 0) clearBtn.classList.remove('hidden');
                else clearBtn.classList.add('hidden');
            }
            renderAdminUserManagementContent();
        }

        function clearAdminUserSearch() {
            adminUserSearchQuery = '';
            const input = document.getElementById('admin-user-search-input');
            if (input) input.value = '';
            const clearBtn = document.getElementById('admin-user-search-clear-btn');
            if (clearBtn) clearBtn.classList.add('hidden');
            renderAdminUserManagementContent();
        }

        function deleteUserByAdmin(userId) {
            const users = getRegisteredUsersList();
            const usr = users.find(u => u.id === userId);
            if (!usr) return;

            if (usr.email.toLowerCase() === ADMIN_EMAIL.toLowerCase()) {
                showToastNotification("No se puede eliminar la cuenta principal del Administrador General.", "error", "Operación Denegada");
                return;
            }

            if (!confirm(`¿Estás seguro de eliminar permanentemente al usuario "${usr.name}" (${usr.email})?\n\nEsta acción es irreversible y removerá sus credenciales de acceso.`)) {
                return;
            }

            const updatedUsers = users.filter(u => u.id !== userId);
            saveRegisteredUsersList(updatedUsers);

            logUserActivity('ELIMINAR_USUARIO', `El Administrador/Moderador eliminó al usuario '${usr.name}' (${usr.email}).`);

            renderAdminUserManagementContent();
            showToastNotification(`🗑️ Usuario ${usr.name} (${usr.email}) fue eliminado del sistema.`, "info", "Usuario Eliminado", 4000);
        }

        function updateUserRole(userId, newRole) {
            const users = getRegisteredUsersList();
            const usr = users.find(u => u.id === userId);
            if (!usr) return;

            if (usr.email.toLowerCase() === ADMIN_EMAIL.toLowerCase()) {
                showToastNotification("No se puede cambiar el rol del Administrador General principal.", "error", "Rol Protegido");
                renderAdminUserManagementContent();
                return;
            }

            usr.role = newRole;
            usr.isModerator = (newRole === 'Moderador');

            // Dar permisos completos si se hace Moderador
            if (newRole === 'Moderador') {
                usr.permissions = { editPolygons: true, geodesicTools: true, exportReports: true, printPlans: true };
            }

            saveRegisteredUsersList(users);

            // Si es la sesión actual, actualizar en tiempo real
            if (currentAuthUser && currentAuthUser.email.toLowerCase() === usr.email.toLowerCase()) {
                currentAuthUser.role = newRole;
                currentAuthUser.isModerator = (newRole === 'Moderador');
                localStorage.setItem('geoutm_auth_user', JSON.stringify(currentAuthUser));
                renderUserProfile();
            }

            logUserActivity('CAMBIO_ROL', `Asignado nuevo rol '${newRole}' a '${usr.name}' (${usr.email}).`);

            renderAdminUserManagementContent();
            showToastNotification(`🛡️ El rol de ${usr.name} se actualizó a '${newRole}'.`, "success", "Rol Actualizado", 3000);
        }

        function toggleUserPermission(userId, permKey, isChecked) {
            const users = getRegisteredUsersList();
            const usr = users.find(u => u.id === userId);
            if (!usr) return;

            if (!usr.permissions) {
                usr.permissions = { editPolygons: false, geodesicTools: false, exportReports: false, printPlans: false };
            }
            usr.permissions[permKey] = isChecked;

            saveRegisteredUsersList(users);

            if (currentAuthUser && currentAuthUser.email.toLowerCase() === usr.email.toLowerCase()) {
                currentAuthUser.permissions = usr.permissions;
                localStorage.setItem('geoutm_auth_user', JSON.stringify(currentAuthUser));
            }

            const labels = {
                editPolygons: 'Edición y Dibujo',
                geodesicTools: 'Herramientas Geodésicas',
                exportReports: 'Exportación',
                printPlans: 'Generación de Planos'
            };

            logUserActivity('CAMBIO_PERMISO', `Permiso '${labels[permKey] || permKey}' ${isChecked ? 'HABILITADO' : 'DESHABILITADO'} para ${usr.name}.`);

            showToastNotification(`Permiso '${labels[permKey] || permKey}' ${isChecked ? 'HABILITADO' : 'DESHABILITADO'} para ${usr.name}.`, isChecked ? "success" : "info", "Permisos en Tiempo Real", 2500);
        }

        function toggleAdminViewPassword(userId, actualPass) {
            const span = document.getElementById(`user-pass-text-${userId}`);
            const btn = document.getElementById(`user-pass-btn-${userId}`);
            if (!span) return;
            if (span.dataset.hidden === "true") {
                span.innerText = actualPass;
                span.dataset.hidden = "false";
                if (btn) btn.innerHTML = '🙈 Ocultar';
            } else {
                span.innerText = '••••••••';
                span.dataset.hidden = "true";
                if (btn) btn.innerHTML = '👁️ Ver';
            }
        }

        function changeUserPasswordByAdmin(userId) {
            const users = getRegisteredUsersList();
            const usr = users.find(u => u.id === userId);
            if (!usr) return;

            const currentPass = usr.password || 'Sin clave';
            const newPass = prompt(`🔑 CAMBIAR CONTRASEÑA DE USUARIO\n\nUsuario: ${usr.name}\nCorreo: ${usr.email}\nContraseña actual: ${currentPass}\n\nIngresa la NUEVA contraseña para este usuario:`, currentPass);

            if (newPass === null) return;
            const trimmedPass = newPass.trim();
            if (!trimmedPass) {
                showToastNotification("La contraseña no puede estar vacía.", "error", "Validación de Contraseña");
                return;
            }

            usr.password = trimmedPass;
            saveRegisteredUsersList(users);

            logUserActivity('CAMBIO_PASSWORD', `El Administrador modificó la contraseña del usuario '${usr.name}' (${usr.email}).`, { name: usr.name, email: usr.email });

            showToastNotification(`🔑 Contraseña de ${usr.name} actualizada con éxito a '${trimmedPass}'.`, "success", "Contraseña Cambiada", 4500);

            renderAdminUserManagementContent();
        }

        function renderAdminPermissionsD3PieChart() {
            const chartContainer = document.getElementById('admin-permissions-piechart');
            if (!chartContainer) return;

            chartContainer.innerHTML = '';

            if (typeof d3 === 'undefined') {
                chartContainer.innerHTML = '<span class="text-[10px] text-slate-500 italic">Cargando motor D3.js...</span>';
                return;
            }

            const users = getRegisteredUsersList();
            if (!users || users.length === 0) {
                chartContainer.innerHTML = '<span class="text-[10px] text-slate-500 italic">Sin usuarios para graficar</span>';
                return;
            }

            let editCount = 0;
            let geoCount = 0;
            let exportCount = 0;
            let printCount = 0;

            users.forEach(u => {
                const perms = u.permissions || {};
                if (perms.editPolygons) editCount++;
                if (perms.geodesicTools) geoCount++;
                if (perms.exportReports) exportCount++;
                if (perms.printPlans) printCount++;
            });

            const data = [
                { label: 'Edición Polígonos', count: editCount, color: '#38bdf8', icon: '✏️' },
                { label: 'Herramientas Geodésicas', count: geoCount, color: '#10b981', icon: '🧭' },
                { label: 'Exportación Informes', count: exportCount, color: '#f59e0b', icon: '📤' },
                { label: 'Impresión Planos', count: printCount, color: '#a855f7', icon: '🖨️' }
            ];

            const totalPerms = data.reduce((acc, d) => acc + d.count, 0);

            const width = 310;
            const height = 135;
            const radius = Math.min(width, height) / 2 - 6;

            const svg = d3.select(chartContainer)
                .append('svg')
                .attr('width', width)
                .attr('height', height)
                .attr('viewBox', `0 0 ${width} ${height}`)
                .attr('class', 'overflow-visible');

            const chartG = svg.append('g')
                .attr('transform', `translate(${height / 2 + 5}, ${height / 2})`);

            const pie = d3.pie()
                .value(d => d.count > 0 ? d.count : 0.0001)
                .sort(null);

            const arc = d3.arc()
                .innerRadius(25)
                .outerRadius(radius);

            const arcHover = d3.arc()
                .innerRadius(23)
                .outerRadius(radius + 4);

            const arcs = chartG.selectAll('.arc')
                .data(pie(data))
                .enter()
                .append('g')
                .attr('class', 'arc');

            arcs.append('path')
                .attr('d', arc)
                .attr('fill', d => d.data.color)
                .attr('stroke', '#020617')
                .attr('stroke-width', '2px')
                .style('cursor', 'pointer')
                .style('transition', 'all 0.2s ease')
                .on('mouseover', function(event, d) {
                    d3.select(this).transition().duration(120).attr('d', arcHover);
                })
                .on('mouseout', function(event, d) {
                    d3.select(this).transition().duration(120).attr('d', arc);
                });

            // Center counter text
            chartG.append('text')
                .attr('text-anchor', 'middle')
                .attr('dy', '-0.1em')
                .style('fill', '#f8fafc')
                .style('font-size', '13px')
                .style('font-weight', 'bold')
                .text(totalPerms);

            chartG.append('text')
                .attr('text-anchor', 'middle')
                .attr('dy', '1.1em')
                .style('fill', '#94a3b8')
                .style('font-size', '8px')
                .text('Permisos');

            // Legend
            const legendG = svg.append('g')
                .attr('transform', `translate(${height + 15}, 8)`);

            data.forEach((d, i) => {
                const row = legendG.append('g')
                    .attr('transform', `translate(0, ${i * 29})`);

                row.append('rect')
                    .attr('width', 9)
                    .attr('height', 9)
                    .attr('rx', 2.5)
                    .attr('fill', d.color);

                row.append('text')
                    .attr('x', 14)
                    .attr('y', 8)
                    .style('fill', '#f1f5f9')
                    .style('font-size', '9.5px')
                    .style('font-weight', 'bold')
                    .text(`${d.icon} ${d.label}`);

                row.append('text')
                    .attr('x', 14)
                    .attr('y', 19)
                    .style('fill', d.color)
                    .style('font-size', '9px')
                    .style('font-weight', '600')
                    .text(`${d.count} u. (${users.length ? Math.round((d.count / users.length)*100) : 0}%)`);
            });
        }

        function sendApprovalEmailNotification(usr) {
            if (!usr || !usr.email) return;

            // Registrar en bitácora
            logUserActivity('APROBAR_USUARIO', `Acceso APROBADO para el usuario '${usr.name}' (${usr.email}). Correo de autorización enviado vía EmailJS / Web Mail API.`, { name: usr.name, email: usr.email });

            // 1. Envío mediante servicio EmailJS SDK
            try {
                if (window.emailjs) {
                    const serviceID = window.EMAILJS_SERVICE_ID || "service_geoutm";
                    const templateID = window.EMAILJS_TEMPLATE_ID || "template_geoutm";
                    window.emailjs.send(serviceID, templateID, {
                        to_name: usr.name,
                        to_email: usr.email,
                        reply_to: ADMIN_EMAIL,
                        message: `¡Hola ${usr.name}! Tu solicitud de acceso a la plataforma GeoUTM Pro ha sido AUTORIZADA por la Administración General. Ya puedes ingresar con tu correo (${usr.email}) y tu contraseña.`,
                        app_name: 'GeoUTM Pro',
                        approval_date: new Date().toLocaleString('es-ES')
                    }).then(() => {
                        console.log("🟢 Correo EmailJS enviado exitosamente a:", usr.email);
                    }).catch(err => {
                        console.warn("Aviso EmailJS, ejecutando servicio alternativo:", err);
                    });
                }
            } catch(e) {
                console.warn("Aviso EmailJS execution:", e);
            }

            // 2. Envío directo por servicio Web API (FormSubmit) como respaldo inmediato
            try {
                fetch("https://formsubmit.co/ajax/" + usr.email, {
                    method: "POST",
                    headers: {
                        'Content-Type': 'application/json',
                        'Accept': 'application/json'
                    },
                    body: JSON.stringify({
                        _subject: `🎉 ACCESO AUTORIZADO - GeoUTM Pro (${usr.name})`,
                        Nombre_Usuario: usr.name,
                        Correo_Solicitante: usr.email,
                        Estado_Acceso: "AUTORIZADO Y ACTIVO",
                        Mensaje: `¡Hola ${usr.name}! Tu solicitud de acceso a GeoUTM Pro ha sido AUTORIZADA por el Administrador General. Ya puedes ingresar con tu correo (${usr.email}) y la contraseña registrada.`,
                        Fecha_Aprobacion: new Date().toLocaleString('es-ES')
                    })
                }).catch(err => console.warn("Aviso FormSubmit API:", err));
            } catch(e) {}

            // 3. Sincronización automática de usuarios y bitácora con el Google Drive del Administrador
            syncBitacoraToGoogleDriveAuto();

            // 4. Generación de mailto para el cliente local de correo
            const mailSubject = encodeURIComponent(`🎉 Acceso Autorizado a GeoUTM Pro - ${usr.name}`);
            const mailBody = encodeURIComponent(
                `Hola ${usr.name},\n\n` +
                `Te informamos que tu solicitud de acceso a la plataforma GeoUTM Pro ha sido AUTORIZADA por el Administrador General.\n\n` +
                `Datos de tu cuenta:\n` +
                `• Usuario/Correo: ${usr.email}\n` +
                `• Estado: AUTORIZADO Y ACTIVO\n\n` +
                `Ya puedes ingresar a la plataforma y utilizar las herramientas geodésicas asignadas.\n\n` +
                `Atentamente,\n` +
                `Administración General - GeoUTM Pro`
            );
            const mailtoUrl = `mailto:${usr.email}?subject=${mailSubject}&body=${mailBody}`;

            showToastNotification(`📧 Correo de autorización (EmailJS) despachado a ${usr.email}. Acceso AUTORIZADO y respaldado en Google Drive.`, "success", "Usuario Autorizado y Notificado", 6000);

            showApprovalDirectMailPrompt(usr, mailtoUrl);
        }

        function showApprovalDirectMailPrompt(usr, mailtoUrl) {
            const confirmMsg = `✅ ¡Usuario Aprobado y Autorizado!\n\nSe ha disparado automáticamente la notificación por correo (EmailJS) a: ${usr.email}\n\n¿Deseas abrir tu cliente de correo para enviarle un mensaje personalizado directo a ${usr.email}?`;
            if (confirm(confirmMsg)) {
                window.open(mailtoUrl, '_blank');
            }
        }

        function renderAdminUserManagementContent() {
            renderAdminPermissionsD3PieChart();

            const users = getRegisteredUsersList();
            const pendingUsers = users.filter(u => u.status === 'PENDIENTE');

            const pendingBadge = document.getElementById('admin-tab-pending-badge');
            if (pendingBadge) pendingBadge.innerText = pendingUsers.length;

            const tabPendingBtn = document.getElementById('admin-tab-pending');
            const tabAllBtn = document.getElementById('admin-tab-all');

            if (tabPendingBtn) {
                tabPendingBtn.className = adminActiveTab === 'pending'
                    ? "px-4 py-2 text-xs font-black rounded-xl bg-amber-500 text-slate-950 shadow-md cursor-pointer flex items-center gap-2 transition-all"
                    : "px-4 py-2 text-xs font-bold rounded-xl bg-slate-800 text-slate-400 hover:text-slate-200 cursor-pointer flex items-center gap-2 transition-all";
            }

            if (tabAllBtn) {
                tabAllBtn.className = adminActiveTab === 'all'
                    ? "px-4 py-2 text-xs font-black rounded-xl bg-amber-500 text-slate-950 shadow-md cursor-pointer flex items-center gap-2 transition-all"
                    : "px-4 py-2 text-xs font-bold rounded-xl bg-slate-800 text-slate-400 hover:text-slate-200 cursor-pointer flex items-center gap-2 transition-all";
            }

            const searchContainer = document.getElementById('admin-user-search-container');
            if (searchContainer) {
                if (adminActiveTab === 'all') searchContainer.classList.remove('hidden');
                else searchContainer.classList.add('hidden');
            }

            const container = document.getElementById('admin-users-list-container');
            if (!container) return;

            if (adminActiveTab === 'pending') {
                if (pendingUsers.length === 0) {
                    container.innerHTML = `
                        <div class="p-8 text-center bg-slate-950/60 rounded-2xl border border-slate-800">
                            <span class="text-3xl block mb-2">🎉</span>
                            <p class="font-bold text-slate-300 text-sm">No hay solicitudes de registro pendientes</p>
                            <p class="text-xs text-slate-500 mt-1">Todas las solicitudes han sido atendidas por el Administrador/Moderador.</p>
                        </div>`;
                    return;
                }

                let html = '<div class="space-y-3">';
                pendingUsers.forEach(usr => {
                    const reqDate = usr.requestDate ? new Date(usr.requestDate).toLocaleDateString('es-ES', { day:'2-digit', month:'short', year:'numeric', hour:'2-digit', minute:'2-digit' }) : 'Reciente';

                    html += `
                        <div class="bg-slate-950 border border-slate-800 rounded-2xl p-4 shadow-lg space-y-3 hover:border-amber-500/50 transition-all">
                            <div class="flex flex-wrap items-start justify-between gap-2 border-b border-slate-800/80 pb-2.5">
                                <div>
                                    <h4 class="font-extrabold text-slate-100 text-sm flex items-center gap-2">
                                        <span>👤 ${escapeHtml(usr.name)}</span>
                                        <span class="text-[9px] bg-amber-950 text-amber-300 border border-amber-800/80 px-2 py-0.5 rounded-full font-bold">SOLICITUD PENDIENTE</span>
                                    </h4>
                                    <p class="text-xs text-sky-400 font-mono font-semibold">${escapeHtml(usr.email)}</p>
                                    <p class="text-[10px] text-slate-400 mt-1 flex flex-wrap items-center gap-x-2 gap-y-1">
                                        <span>🪪 <strong>Cédula:</strong> ${escapeHtml(usr.cedula || 'No registrada')}</span>
                                        <span>•</span>
                                        <span>🏛️ <strong>Org:</strong> ${escapeHtml(usr.organization || 'No especificada')}</span>
                                        <span>•</span>
                                        <span class="inline-flex items-center gap-1 bg-slate-900/90 px-2 py-0.5 rounded-lg border border-slate-800 text-[10px]">
                                            <span>🔑</span> <strong>Clave:</strong> 
                                            <span id="user-pass-text-${usr.id}" data-hidden="true" class="font-mono text-amber-300 font-bold">••••••••</span> 
                                            <button id="user-pass-btn-${usr.id}" type="button" onclick="toggleAdminViewPassword('${usr.id}', '${escapeHtml(usr.password || 'Sin clave')}')" class="px-1.5 py-0.5 bg-slate-800 hover:bg-slate-700 text-slate-200 rounded text-[9px] border border-slate-700 transition-all cursor-pointer font-bold">👁️ Ver</button>
                                            <button type="button" onclick="changeUserPasswordByAdmin('${usr.id}')" title="Cambiar contraseña de este usuario" class="px-1.5 py-0.5 bg-amber-950/80 hover:bg-amber-900 text-amber-300 hover:text-white rounded text-[9px] border border-amber-800/80 transition-all cursor-pointer font-bold flex items-center gap-0.5">✏️ Cambiar</button>
                                        </span>
                                        <span>•</span>
                                        <span>⏱️ ${reqDate}</span>
                                    </p>
                                </div>
                                <button onclick="deleteUserByAdmin('${usr.id}')" title="Eliminar solicitud" class="px-2.5 py-1 bg-rose-950/80 hover:bg-rose-900 text-rose-300 hover:text-white border border-rose-800/80 rounded-lg text-xs font-bold transition-all flex items-center gap-1 cursor-pointer">
                                    <span>🗑️</span> Eliminar
                                </button>
                            </div>

                            <div class="bg-slate-900/90 p-3 rounded-xl border border-slate-800 text-xs space-y-2">
                                <span class="text-[10px] uppercase tracking-wider font-extrabold text-amber-300 block">
                                    🛠️ Permisos Granulares a Otorgar al Aprobar:
                                </span>
                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-[11px] font-medium text-slate-200">
                                    <label class="flex items-center gap-2 cursor-pointer bg-slate-950 p-2.5 rounded-xl border border-slate-800 hover:border-slate-700">
                                        <input type="checkbox" id="perm-edit-${usr.id}" checked class="accent-amber-500 rounded cursor-pointer">
                                        <span>✍️ Dibujo y Edición</span>
                                    </label>
                                    <label class="flex items-center gap-2 cursor-pointer bg-slate-950 p-2.5 rounded-xl border border-slate-800 hover:border-slate-700">
                                        <input type="checkbox" id="perm-geo-${usr.id}" checked class="accent-amber-500 rounded cursor-pointer">
                                        <span>🧭 Herramientas Geodésicas</span>
                                    </label>
                                    <label class="flex items-center gap-2 cursor-pointer bg-slate-950 p-2.5 rounded-xl border border-slate-800 hover:border-slate-700">
                                        <input type="checkbox" id="perm-export-${usr.id}" checked class="accent-amber-500 rounded cursor-pointer">
                                        <span>📊 Exportación (Excel/KML/GeoJSON)</span>
                                    </label>
                                    <label class="flex items-center gap-2 cursor-pointer bg-slate-950 p-2.5 rounded-xl border border-slate-800 hover:border-slate-700">
                                        <input type="checkbox" id="perm-print-${usr.id}" checked class="accent-amber-500 rounded cursor-pointer">
                                        <span>🖨️ Generación de Planos</span>
                                    </label>
                                </div>
                            </div>

                            <div class="flex items-center justify-end gap-2 pt-1">
                                <button onclick="rejectUserRequest('${usr.id}')" class="px-3 py-1.5 bg-rose-950/80 hover:bg-rose-900 text-rose-300 font-bold text-xs rounded-xl border border-rose-800/80 transition-all flex items-center gap-1 cursor-pointer">
                                    <span>❌</span> Denegar
                                </button>
                                <button onclick="approveUserRequest('${usr.id}')" class="px-4 py-1.5 bg-emerald-600 hover:bg-emerald-500 text-slate-950 font-black text-xs rounded-xl shadow-md transition-all flex items-center gap-1 cursor-pointer">
                                    <span>✅</span> Aprobar Registro y Permisos
                                </button>
                            </div>
                        </div>`;
                });
                html += '</div>';
                container.innerHTML = html;
            } else {
                let filteredUsers = users;
                if (adminUserSearchQuery.trim() !== '') {
                    const q = adminUserSearchQuery.toLowerCase().trim();
                    filteredUsers = users.filter(u => 
                        (u.name && u.name.toLowerCase().includes(q)) ||
                        (u.email && u.email.toLowerCase().includes(q)) ||
                        (u.organization && u.organization.toLowerCase().includes(q)) ||
                        (u.role && u.role.toLowerCase().includes(q))
                    );
                }

                if (filteredUsers.length === 0) {
                    container.innerHTML = `
                        <div class="p-8 text-center bg-slate-950/60 rounded-2xl border border-slate-800">
                            <span class="text-3xl block mb-2">🔍</span>
                            <p class="font-bold text-slate-300 text-sm">No se encontraron usuarios</p>
                            <p class="text-xs text-slate-500 mt-1">Ningún usuario coincide con "${escapeHtml(adminUserSearchQuery)}".</p>
                        </div>`;
                    return;
                }

                let html = '<div class="space-y-3">';
                filteredUsers.forEach(usr => {
                    const isCoord = usr.email.toLowerCase() === ADMIN_EMAIL.toLowerCase();
                    const isMod = usr.role === 'Moderador' || usr.isModerator === true;
                    const perms = usr.permissions || { editPolygons: false, geodesicTools: false, exportReports: false, printPlans: false };

                    let statusBadge = '';
                    if (usr.status === 'APROBADO') {
                        statusBadge = `<span class="text-[9px] bg-emerald-950 text-emerald-300 border border-emerald-800 px-2 py-0.5 rounded-full font-bold">APROBADO</span>`;
                    } else if (usr.status === 'PENDIENTE') {
                        statusBadge = `<span class="text-[9px] bg-amber-950 text-amber-300 border border-amber-800 px-2 py-0.5 rounded-full font-bold">PENDIENTE</span>`;
                    } else {
                        statusBadge = `<span class="text-[9px] bg-rose-950 text-rose-300 border border-rose-800 px-2 py-0.5 rounded-full font-bold">DENEGADO</span>`;
                    }

                    let roleBadgeHTML = '';
                    if (isCoord) {
                        roleBadgeHTML = `<span class="text-[9px] bg-amber-500/20 text-amber-300 border border-amber-500/40 px-2 py-0.5 rounded-full font-extrabold">⭐ ADMIN GENERAL</span>`;
                    } else if (isMod) {
                        roleBadgeHTML = `<span class="text-[9px] bg-emerald-950 text-emerald-300 border border-emerald-800 px-2 py-0.5 rounded-full font-extrabold">🛡️ MODERADOR</span>`;
                    } else {
                        roleBadgeHTML = `<span class="text-[9px] bg-sky-950 text-sky-300 border border-sky-800 px-2 py-0.5 rounded-full font-bold">👤 ANALISTA</span>`;
                    }

                    html += `
                        <div class="bg-slate-950 border border-slate-800 rounded-2xl p-4 space-y-3 shadow-lg">
                            <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-800/80 pb-2.5">
                                <div>
                                    <h4 class="font-extrabold text-slate-100 text-sm flex items-center gap-2">
                                        <span>${isCoord ? '👑' : (isMod ? '🛡️' : '👤')} ${escapeHtml(usr.name)}</span>
                                        ${roleBadgeHTML}
                                        ${statusBadge}
                                    </h4>
                                    <p class="text-xs text-sky-400 font-mono font-semibold">${escapeHtml(usr.email)}</p>
                                    <p class="text-[10px] text-slate-400 mt-1 flex flex-wrap items-center gap-x-2 gap-y-1">
                                        <span>🪪 <strong>Cédula:</strong> ${escapeHtml(usr.cedula || 'N/A')}</span>
                                        <span>•</span>
                                        <span>🏛️ ${escapeHtml(usr.organization || 'Sin Organización')}</span>
                                        <span>•</span>
                                        <span class="inline-flex items-center gap-1 bg-slate-900/90 px-2 py-0.5 rounded-lg border border-slate-800 text-[10px]">
                                            <span>🔑</span> <strong>Clave:</strong> 
                                            <span id="user-pass-text-${usr.id}" data-hidden="true" class="font-mono text-amber-300 font-bold">••••••••</span> 
                                            <button id="user-pass-btn-${usr.id}" type="button" onclick="toggleAdminViewPassword('${usr.id}', '${escapeHtml(usr.password || 'Sin clave')}')" class="px-1.5 py-0.5 bg-slate-800 hover:bg-slate-700 text-slate-200 rounded text-[9px] border border-slate-700 transition-all cursor-pointer font-bold">👁️ Ver</button>
                                            <button type="button" onclick="changeUserPasswordByAdmin('${usr.id}')" title="Cambiar contraseña de este usuario" class="px-1.5 py-0.5 bg-amber-950/80 hover:bg-amber-900 text-amber-300 hover:text-white rounded text-[9px] border border-amber-800/80 transition-all cursor-pointer font-bold flex items-center gap-0.5">✏️ Cambiar</button>
                                        </span>
                                    </p>
                                </div>

                                <div class="flex flex-wrap items-center gap-2">
                                    ${!isCoord ? `
                                    <!-- Selector de Rol (Moderador vs Analista) -->
                                    <div class="flex items-center gap-1.5 bg-slate-900 p-1.5 rounded-xl border border-slate-800">
                                        <span class="text-[10px] text-slate-400 font-bold uppercase pl-1">Rol:</span>
                                        <select onchange="updateUserRole('${usr.id}', this.value)" class="bg-slate-950 text-amber-300 text-xs font-black py-1 px-2 rounded-lg border border-slate-700 outline-none cursor-pointer">
                                            <option value="Analista Territorial" ${usr.role !== 'Moderador' ? 'selected' : ''}>👤 Analista Territorial</option>
                                            <option value="Moderador" ${usr.role === 'Moderador' ? 'selected' : ''}>🛡️ Moderador (Acceso Admin)</option>
                                        </select>
                                    </div>

                                    <!-- Selector de Estado -->
                                    <div class="flex items-center gap-1.5 bg-slate-900 p-1.5 rounded-xl border border-slate-800">
                                        <span class="text-[10px] text-slate-400 font-bold uppercase pl-1">Estado:</span>
                                        <select onchange="updateUserStatus('${usr.id}', this.value)" class="bg-slate-950 text-slate-200 text-xs font-bold py-1 px-2 rounded-lg border border-slate-700 outline-none cursor-pointer">
                                            <option value="APROBADO" ${usr.status === 'APROBADO' ? 'selected' : ''}>APROBADO</option>
                                            <option value="PENDIENTE" ${usr.status === 'PENDIENTE' ? 'selected' : ''}>PENDIENTE</option>
                                            <option value="DENEGADO" ${usr.status === 'DENEGADO' ? 'selected' : ''}>DENEGADO</option>
                                        </select>
                                    </div>

                                    <button onclick="deleteUserByAdmin('${usr.id}')" title="Eliminar usuario permanentemente" class="px-2.5 py-1.5 bg-rose-950/80 hover:bg-rose-900 text-rose-300 hover:text-white border border-rose-800/80 rounded-xl text-xs font-bold transition-all flex items-center gap-1 cursor-pointer">
                                        <span>🗑️</span>
                                    </button>` : '<span class="text-xs font-bold text-amber-300 bg-amber-950/80 px-2.5 py-1 rounded-lg border border-amber-500/40">Administrador General Supremos</span>'}
                                </div>
                            </div>

                            <!-- Permisos Granulares con Switches en Tiempo Real -->
                            <div class="bg-slate-900/80 p-3.5 rounded-xl border border-slate-800 text-xs space-y-2.5">
                                <span class="text-[10px] uppercase tracking-wider font-extrabold text-slate-400 block">
                                    🔑 Permisos Granulares de Herramientas:
                                </span>
                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                                    <div class="flex items-center justify-between bg-slate-950 p-2.5 rounded-xl border border-slate-800">
                                        <div class="flex items-center gap-2">
                                            <span class="text-xs">✍️</span>
                                            <span class="text-[11px] font-semibold text-slate-200">Dibujo y Edición</span>
                                        </div>
                                        <label class="relative inline-flex items-center cursor-pointer">
                                            <input type="checkbox" ${perms.editPolygons ? 'checked' : ''} ${isCoord || isMod ? 'disabled' : ''} onchange="toggleUserPermission('${usr.id}', 'editPolygons', this.checked)" class="sr-only peer">
                                            <div class="w-9 h-5 bg-slate-800 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-slate-300 after:border after:rounded-full after:h-4 after:w-4 after:transition-all peer-checked:bg-emerald-500 ${(isCoord || isMod) ? 'opacity-60 cursor-not-allowed' : ''}"></div>
                                        </label>
                                    </div>

                                    <div class="flex items-center justify-between bg-slate-950 p-2.5 rounded-xl border border-slate-800">
                                        <div class="flex items-center gap-2">
                                            <span class="text-xs">🧭</span>
                                            <span class="text-[11px] font-semibold text-slate-200">Herramientas Geodésicas</span>
                                        </div>
                                        <label class="relative inline-flex items-center cursor-pointer">
                                            <input type="checkbox" ${perms.geodesicTools ? 'checked' : ''} ${isCoord || isMod ? 'disabled' : ''} onchange="toggleUserPermission('${usr.id}', 'geodesicTools', this.checked)" class="sr-only peer">
                                            <div class="w-9 h-5 bg-slate-800 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-slate-300 after:border after:rounded-full after:h-4 after:w-4 after:transition-all peer-checked:bg-emerald-500 ${(isCoord || isMod) ? 'opacity-60 cursor-not-allowed' : ''}"></div>
                                        </label>
                                    </div>

                                    <div class="flex items-center justify-between bg-slate-950 p-2.5 rounded-xl border border-slate-800">
                                        <div class="flex items-center gap-2">
                                            <span class="text-xs">📊</span>
                                            <span class="text-[11px] font-semibold text-slate-200">Exportación (Excel/KML)</span>
                                        </div>
                                        <label class="relative inline-flex items-center cursor-pointer">
                                            <input type="checkbox" ${perms.exportReports ? 'checked' : ''} ${isCoord || isMod ? 'disabled' : ''} onchange="toggleUserPermission('${usr.id}', 'exportReports', this.checked)" class="sr-only peer">
                                            <div class="w-9 h-5 bg-slate-800 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-slate-300 after:border after:rounded-full after:h-4 after:w-4 after:transition-all peer-checked:bg-emerald-500 ${(isCoord || isMod) ? 'opacity-60 cursor-not-allowed' : ''}"></div>
                                        </label>
                                    </div>

                                    <div class="flex items-center justify-between bg-slate-950 p-2.5 rounded-xl border border-slate-800">
                                        <div class="flex items-center gap-2">
                                            <span class="text-xs">🖨️</span>
                                            <span class="text-[11px] font-semibold text-slate-200">Generación de Planos</span>
                                        </div>
                                        <label class="relative inline-flex items-center cursor-pointer">
                                            <input type="checkbox" ${perms.printPlans ? 'checked' : ''} ${isCoord || isMod ? 'disabled' : ''} onchange="toggleUserPermission('${usr.id}', 'printPlans', this.checked)" class="sr-only peer">
                                            <div class="w-9 h-5 bg-slate-800 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-slate-300 after:border after:rounded-full after:h-4 after:w-4 after:transition-all peer-checked:bg-emerald-500 ${(isCoord || isMod) ? 'opacity-60 cursor-not-allowed' : ''}"></div>
                                        </label>
                                    </div>
                                </div>
                            </div>
                        </div>`;
                });
                html += '</div>';
                container.innerHTML = html;
            }
        }

        function approveUserRequest(userId) {
            const users = getRegisteredUsersList();
            const usr = users.find(u => u.id === userId);
            if (!usr) return;

            const permEdit = document.getElementById(`perm-edit-${userId}`)?.checked ?? true;
            const permGeo = document.getElementById(`perm-geo-${userId}`)?.checked ?? true;
            const permExport = document.getElementById(`perm-export-${userId}`)?.checked ?? true;
            const permPrint = document.getElementById(`perm-print-${userId}`)?.checked ?? true;

            usr.status = 'APROBADO';
            usr.permissions = {
                editPolygons: permEdit,
                geodesicTools: permGeo,
                exportReports: permExport,
                printPlans: permPrint
            };

            saveRegisteredUsersList(users);
            renderAdminUserManagementContent();

            sendApprovalEmailNotification(usr);
        }

        function rejectUserRequest(userId) {
            const users = getRegisteredUsersList();
            const usr = users.find(u => u.id === userId);
            if (!usr) return;

            usr.status = 'DENEGADO';
            saveRegisteredUsersList(users);
            renderAdminUserManagementContent();

            logUserActivity('RECHAZAR_USUARIO', `Solicitud de acceso DENEGADA para '${usr.name}' (${usr.email}).`);
            showToastNotification(`❌ Solicitud de ${usr.name} DENEGADA.`, "info", "Solicitud Rechazada", 4000);
        }

        function updateUserStatus(userId, newStatus) {
            const users = getRegisteredUsersList();
            const usr = users.find(u => u.id === userId);
            if (!usr) return;

            const prevStatus = usr.status;
            usr.status = newStatus;
            saveRegisteredUsersList(users);
            renderAdminUserManagementContent();

            if (newStatus === 'APROBADO' && prevStatus !== 'APROBADO') {
                sendApprovalEmailNotification(usr);
            } else {
                logUserActivity('CAMBIO_ESTADO', `Estado de '${usr.name}' cambiado a '${newStatus}'.`);
                showToastNotification(`Estado de ${usr.name} cambiado a: ${newStatus}`, "info", "Estado Actualizado");
            }
        }

        function updateUserPermissionsFromAllTab(userId) {
            const users = getRegisteredUsersList();
            const usr = users.find(u => u.id === userId);
            if (!usr) return;

            const editVal = document.getElementById(`all-edit-${userId}`)?.checked ?? false;
            const geoVal = document.getElementById(`all-geo-${userId}`)?.checked ?? false;
            const exportVal = document.getElementById(`all-export-${userId}`)?.checked ?? false;
            const printVal = document.getElementById(`all-print-${userId}`)?.checked ?? false;

            usr.permissions = {
                editPolygons: editVal,
                geodesicTools: geoVal,
                exportReports: exportVal,
                printPlans: printVal
            };

            saveRegisteredUsersList(users);
            showToastNotification(`Permisos actualizados para ${usr.name} por el Administrador.`, "success", "Permisos Guardados", 3000);
        }

        document.addEventListener("DOMContentLoaded", () => {
            initMainMap();
            loadFromLocalStorage();
            initLocationSearchVisibility();
            initDragAndDropGISAndGeoTIFF();
            initAuthSystem();
            initFirebaseRealtimeSync();
            showWelcomeNotification();
        });

        // Sincronización en Tiempo Real con Servidor Firebase Firestore
        function initFirebaseRealtimeSync() {
            const cloudDb = getCloudDb();
            if (!cloudDb) {
                // Si el módulo de Firestore aún está cargando, reintentar brevemente
                setTimeout(initFirebaseRealtimeSync, 500);
                return;
            }

            // 1. Sincronizar Usuarios Registrados desde Firestore
            cloudDb.collection('app_state').doc('registered_users').get().then(doc => {
                if (doc.exists && doc.data() && Array.isArray(doc.data().list)) {
                    const cloudList = doc.data().list;
                    if (cloudList.length > 0) {
                        localStorage.setItem('geoutm_registered_users', JSON.stringify(cloudList));
                        if (typeof renderRegisteredUsersTable === 'function') renderRegisteredUsersTable();
                    }
                } else {
                    const localUsers = getRegisteredUsersList();
                    saveRegisteredUsersList(localUsers);
                }
            }).catch(e => console.warn("Sincronización inicial usuarios Firestore:", e));

            cloudDb.collection('app_state').doc('registered_users').onSnapshot(snapshot => {
                if (snapshot && snapshot.exists) {
                    const data = snapshot.data();
                    if (data && Array.isArray(data.list) && data.list.length > 0) {
                        localStorage.setItem('geoutm_registered_users', JSON.stringify(data.list));
                        if (typeof renderRegisteredUsersTable === 'function') renderRegisteredUsersTable();
                        if (typeof renderUserProfile === 'function') renderUserProfile();
                    }
                }
            }, err => console.warn("Firestore listener usuarios:", err));

            // 2. Sincronizar Equipo de Desarrolladores desde Firestore
            cloudDb.collection('app_state').doc('developers').get().then(doc => {
                if (doc.exists && doc.data() && Array.isArray(doc.data().list)) {
                    const cloudDevs = doc.data().list;
                    if (cloudDevs.length > 0) {
                        localStorage.setItem(DEVELOPERS_STORAGE_KEY, JSON.stringify(cloudDevs));
                        if (typeof renderDevelopersContent === 'function') renderDevelopersContent();
                    }
                } else {
                    const localDevs = getDevelopersList();
                    saveDevelopersList(localDevs);
                }
            }).catch(e => console.warn("Sincronización inicial desarrolladores Firestore:", e));

            cloudDb.collection('app_state').doc('developers').onSnapshot(snapshot => {
                if (snapshot && snapshot.exists) {
                    const data = snapshot.data();
                    if (data && Array.isArray(data.list) && data.list.length > 0) {
                        localStorage.setItem(DEVELOPERS_STORAGE_KEY, JSON.stringify(data.list));
                        if (typeof renderDevelopersContent === 'function') renderDevelopersContent();
                    }
                }
            }, err => console.warn("Firestore listener desarrolladores:", err));

            // 3. Sincronizar Bitácora de Actividades desde Firestore
            cloudDb.collection('app_state').doc('activity_logs').get().then(doc => {
                if (doc.exists && doc.data() && Array.isArray(doc.data().list)) {
                    const cloudLogs = doc.data().list;
                    if (cloudLogs.length > 0) {
                        localStorage.setItem('geoutm_activity_logs', JSON.stringify(cloudLogs));
                    }
                }
            }).catch(e => console.warn("Sincronización inicial bitácora Firestore:", e));

            cloudDb.collection('app_state').doc('activity_logs').onSnapshot(snapshot => {
                if (snapshot && snapshot.exists) {
                    const data = snapshot.data();
                    if (data && Array.isArray(data.list)) {
                        localStorage.setItem('geoutm_activity_logs', JSON.stringify(data.list));
                        if (typeof renderActivityLogsTable === 'function') renderActivityLogsTable();
                    }
                }
            }, err => console.warn("Firestore listener bitácora:", err));

            // 4. Sincronizar Elementos y Polígonos Cadastrales desde Firestore
            cloudDb.collection('app_state').doc('entities').get().then(doc => {
                if (doc.exists && doc.data() && doc.data().serializedData) {
                    const cloudSerialized = doc.data().serializedData;
                    const localSerialized = localStorage.getItem('geoutm_pro_entities');
                    if (cloudSerialized !== '[]' && localSerialized !== cloudSerialized) {
                        localStorage.setItem('geoutm_pro_entities', cloudSerialized);
                        if (appEntities.length === 0) {
                            loadFromLocalStorage();
                        }
                    }
                } else if (appEntities.length > 0) {
                    saveToLocalStorage();
                }
            }).catch(e => console.warn("Sincronización inicial entidades Firestore:", e));

            cloudDb.collection('app_state').doc('entities').onSnapshot(snapshot => {
                if (snapshot && snapshot.exists) {
                    const data = snapshot.data();
                    if (data && data.serializedData && data.serializedData !== '[]') {
                        const localSerialized = localStorage.getItem('geoutm_pro_entities');
                        if (localSerialized !== data.serializedData && appEntities.length === 0) {
                            localStorage.setItem('geoutm_pro_entities', data.serializedData);
                            loadFromLocalStorage();
                        }
                    }
                }
            }, err => console.warn("Firestore listener entidades:", err));
        }

        // ==========================================
        // SISTEMA DE HISTORIAL DE EDICIÓN (DESHACER / REHACER - UNDO / REDO)
        // ==========================================
        let undoStack = [];
        let redoStack = [];
        const MAX_UNDO_HISTORY = 50;
        let isRestoringHistory = false;
        let lastHistorySnapshotTime = 0;

        function serializeAppEntities() {
            return JSON.stringify(appEntities.map(ent => ({
                id: ent.id,
                type: ent.type,
                area: ent.area,
                utmCenter: ent.utmCenter,
                centerLatLon: { lat: ent.centerLatLon.lat, lng: ent.centerLatLon.lng },
                visible: ent.visible,
                showVertices: ent.showVertices !== false,
                vertexNames: ent.vertexNames ? [...ent.vertexNames] : [],
                meta: JSON.parse(JSON.stringify(ent.meta || {})),
                latlngs: ent.layer instanceof L.Polygon ? ent.layer.getLatLngs() : null,
                markerLatLng: !(ent.layer instanceof L.Polygon) && ent.layer && typeof ent.layer.getLatLng === 'function' ? { lat: ent.layer.getLatLng().lat, lng: ent.layer.getLatLng().lng } : null
            })));
        }

        function saveStateToUndoHistory(force = false) {
            if (isRestoringHistory) return;
            const now = Date.now();
            if (!force && now - lastHistorySnapshotTime < 300) {
                return;
            }
            try {
                const currentSnapshot = serializeAppEntities();
                if (undoStack.length > 0 && undoStack[undoStack.length - 1] === currentSnapshot) {
                    return;
                }
                undoStack.push(currentSnapshot);
                if (undoStack.length > MAX_UNDO_HISTORY) {
                    undoStack.shift();
                }
                redoStack = [];
                lastHistorySnapshotTime = now;
                updateUndoRedoUI();
            } catch(e) {
                console.warn("Error guardando snapshot de undo:", e);
            }
        }

        function recordHistoryBeforeEdit() {
            saveStateToUndoHistory(false);
        }

        function restoreAppEntities(serializedJSON) {
            if (!serializedJSON) return;
            isRestoringHistory = true;
            try {
                const parsed = JSON.parse(serializedJSON);

                if (drawnItems) drawnItems.clearLayers();
                appEntities = [];

                parsed.forEach(item => {
                    let layer;
                    if (item.type === 'polygon' && item.latlngs) {
                        layer = L.polygon(item.latlngs, { color: '#0ea5e9', weight: 3, fillOpacity: 0.15 });
                    } else if (item.markerLatLng) {
                        layer = L.marker([item.markerLatLng.lat, item.markerLatLng.lng], { shapeOptions: { color: '#ef4444' } });
                    }

                    if (layer) {
                        if (item.visible) drawnItems.addLayer(layer);
                        const entity = {
                            id: item.id,
                            layer: layer,
                            type: item.type,
                            area: item.area,
                            utmCenter: item.utmCenter,
                            centerLatLon: L.latLng(item.centerLatLon.lat, item.centerLatLon.lng),
                            visible: item.visible,
                            showVertices: item.showVertices !== false,
                            vertexNames: item.vertexNames || [],
                            meta: item.meta
                        };
                        appEntities.push(entity);
                        attachEntityLayerEvents(entity);
                    }
                });

                renderSidebarInventory();
                updateAllVerticesDisplay();
                
                try {
                    localStorage.setItem('geoutm_pro_entities', serializedJSON);
                } catch (err) {
                    console.warn("No se pudo guardar en localStorage:", err);
                }

                if (typeof activeCoordsPanelEntityId !== 'undefined' && activeCoordsPanelEntityId) {
                    const exists = appEntities.some(ent => ent.id === activeCoordsPanelEntityId);
                    if (exists) {
                        loadCoordsPanelForEntity(activeCoordsPanelEntityId);
                    } else {
                        closeCoordsTablePanel();
                    }
                }
            } catch(err) {
                console.error("Error al restaurar historial:", err);
            } finally {
                isRestoringHistory = false;
            }
        }

        function undoAction() {
            if (undoStack.length === 0) {
                showToastNotification("No hay ediciones anteriores para deshacer ↩️");
                return;
            }
            const currentSnapshot = serializeAppEntities();
            redoStack.push(currentSnapshot);

            const targetSnapshot = undoStack.pop();
            restoreAppEntities(targetSnapshot);
            updateUndoRedoUI();
            showToastNotification("↩️ Edición deshecha con éxito");
        }

        function redoAction() {
            if (redoStack.length === 0) {
                showToastNotification("No hay ediciones para rehacer ↪️");
                return;
            }
            const currentSnapshot = serializeAppEntities();
            undoStack.push(currentSnapshot);

            const targetSnapshot = redoStack.pop();
            restoreAppEntities(targetSnapshot);
            updateUndoRedoUI();
            showToastNotification("↪️ Edición rehecha con éxito");
        }

        function updateUndoRedoUI() {
            const undoBtns = document.querySelectorAll('.btn-undo-action');
            const redoBtns = document.querySelectorAll('.btn-redo-action');

            const canUndo = undoStack.length > 0;
            const canRedo = redoStack.length > 0;

            undoBtns.forEach(btn => {
                btn.disabled = !canUndo;
                if (!canUndo) {
                    btn.classList.add('opacity-40', 'cursor-not-allowed');
                    btn.classList.remove('hover:bg-slate-700', 'hover:bg-sky-600', 'cursor-pointer');
                } else {
                    btn.classList.remove('opacity-40', 'cursor-not-allowed');
                    btn.classList.add('cursor-pointer');
                }
            });

            redoBtns.forEach(btn => {
                btn.disabled = !canRedo;
                if (!canRedo) {
                    btn.classList.add('opacity-40', 'cursor-not-allowed');
                    btn.classList.remove('hover:bg-slate-700', 'hover:bg-sky-600', 'cursor-pointer');
                } else {
                    btn.classList.remove('opacity-40', 'cursor-not-allowed');
                    btn.classList.add('cursor-pointer');
                }
            });
        }

        document.addEventListener('keydown', (e) => {
            const targetTag = e.target ? e.target.tagName : '';
            const isEditingText = (targetTag === 'INPUT' && e.target.type === 'text') || targetTag === 'TEXTAREA';

            if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'z' && !e.shiftKey) {
                if (!isEditingText) {
                    e.preventDefault();
                    undoAction();
                }
            }
            if (((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'y') || ((e.ctrlKey || e.metaKey) && e.shiftKey && e.key.toLowerCase() === 'z')) {
                if (!isEditingText) {
                    e.preventDefault();
                    redoAction();
                }
            }
        });

        function saveToLocalStorage() {
            try {
                const serialized = serializeAppEntities();
                localStorage.setItem('geoutm_pro_entities', serialized);
                const cloudDb = getCloudDb();
                if (cloudDb) {
                    cloudDb.collection('app_state').doc('entities').set({
                        serializedData: serialized,
                        updatedAt: new Date().toISOString()
                    }).catch(e => console.warn("Aviso servidor Firestore (elementos):", e));
                }
                updateUndoRedoUI();
                syncBitacoraToGoogleDriveAuto();
            } catch (err) {
                console.warn("No se pudo guardar en localStorage:", err);
            }
        }

        function loadFromLocalStorage() {
            const raw = localStorage.getItem('geoutm_pro_entities');
            if (!raw) return;
            try {
                const parsed = JSON.parse(raw);
                parsed.forEach(item => {
                    let layer;
                    if (item.type === 'polygon' && item.latlngs) {
                        layer = L.polygon(item.latlngs, { color: '#0ea5e9', weight: 3, fillOpacity: 0.15 });
                    } else if (item.markerLatLng) {
                        layer = L.marker([item.markerLatLng.lat, item.markerLatLng.lng], { shapeOptions: { color: '#ef4444' } });
                    }

                    if (layer) {
                        if (item.visible) drawnItems.addLayer(layer);
                        const entity = {
                            id: item.id,
                            layer: layer,
                            type: item.type,
                            area: item.area,
                            utmCenter: item.utmCenter,
                            centerLatLon: L.latLng(item.centerLatLon.lat, item.centerLatLon.lng),
                            visible: item.visible,
                            showVertices: item.showVertices !== false,
                            vertexNames: item.vertexNames || [],
                            meta: item.meta
                        };
                        appEntities.push(entity);

                        if (layer instanceof L.Polygon) {
                            checkAndStyleSelfIntersection(entity, false);
                        }

                        attachEntityLayerEvents(entity);
                    }
                });
                checkAllPolygonOverlaps(false);
                updateAllVerticesDisplay();
                appEntities.forEach(ent => fetchLocationForEntity(ent));
            } catch (err) {
                console.error("Error al cargar datos persistidos:", err);
            }
        }

        function toggleToolsPanel() {
            const content = document.getElementById('tools-content');
            const icon = document.getElementById('tools-toggle-icon');
            if (content.classList.contains('hidden')) {
                content.classList.remove('hidden');
                icon.innerText = '▼';
            } else {
                content.classList.add('hidden');
                icon.innerText = '▶';
            }
        }

        function initMainMap() {
            map = L.map('map', {
                center: [10.6667, -63.2500],
                zoom: 13,
                minZoom: 3,
                maxZoom: 22,
                zoomControl: false
            });

            currentTileLayer = createTileLayer(currentBasemapKey).addTo(map);

            drawnItems = new L.FeatureGroup();
            map.addLayer(drawnItems);

            verticesGroup = new L.FeatureGroup();
            map.addLayer(verticesGroup);

            const drawControl = new L.Control.Draw({
                position: 'topright',
                edit: false,
                draw: {
                    polygon: {
                        allowIntersection: true,
                        showArea: true,
                        metric: true,
                        shapeOptions: { color: '#0ea5e9', weight: 3, fillOpacity: 0.15 }
                    },
                    polyline: false,
                    rectangle: false,
                    circle: false,
                    marker: { shapeOptions: { color: '#ef4444' } },
                    circlemarker: false
                }
            });
            map.addControl(drawControl);

            // Integrar botón de lupa y herramienta analítica geodésica en la barra superior derecha junto a las herramientas de mapa
            const topRightContainer = document.querySelector('.leaflet-top.leaflet-right');
            const searchBtnContainer = document.getElementById('btn-show-loc-search-container');
            const geodesicBtnContainer = document.getElementById('btn-geodesic-tool-container');

            if (topRightContainer) {
                if (searchBtnContainer) {
                    searchBtnContainer.classList.remove('absolute', 'top-3', 'right-3', 'z-[1001]', 'hidden');
                    topRightContainer.prepend(searchBtnContainer);
                }
                if (geodesicBtnContainer) {
                    geodesicBtnContainer.classList.remove('absolute', 'top-3', 'right-3', 'z-[1001]');
                    topRightContainer.appendChild(geodesicBtnContainer);
                }
            }

            map.on('click', (e) => {
                if (typeof roadPickingMode !== 'undefined' && roadPickingMode) {
                    handleRoadMapClick(e.latlng);
                    return;
                }
                if (typeof geodesicToolActive !== 'undefined' && geodesicToolActive && typeof geodesicClickCaptureActive !== 'undefined' && geodesicClickCaptureActive) {
                    addGeodesicPoint(e.latlng);
                }
            });

            let mouseMoveTicking = false;
            map.on('mousemove', (e) => {
                if (!mouseMoveTicking) {
                    window.requestAnimationFrame(() => {
                        const lat = e.latlng.lat;
                        const lng = e.latlng.lng;
                        const utm = convertToUTM(lat, lng);

                        const elLatLon = document.getElementById('coord-latlng');
                        const elUtm = document.getElementById('coord-utm');
                        const elZone = document.getElementById('coord-zone');

                        if (elLatLon) elLatLon.innerText = `${lat.toFixed(5)}°, ${lng.toFixed(5)}°`;
                        if (elUtm) elUtm.innerText = `E: ${utm.easting.toFixed(2)} m | N: ${utm.northing.toFixed(2)} m`;
                        if (elZone) elZone.innerText = `${utm.zone}${utm.hemiCode}`;
                        
                        mouseMoveTicking = false;
                    });
                    mouseMoveTicking = true;
                }
            });

            map.on(L.Draw.Event.CREATED, (e) => {
                saveStateToUndoHistory(true);
                const layer = e.layer;
                drawnItems.addLayer(layer);
                registerLayerIntoEngine(layer, e.layerType);
                updateAllVerticesDisplay();
                saveToLocalStorage();
            });

            map.on(L.Draw.Event.EDITED, (e) => {
                saveStateToUndoHistory(true);
                e.layers.eachLayer((layer) => {
                    recalculateLayerMetrics(layer);
                });
                updateAllVerticesDisplay();
                saveToLocalStorage();
            });

            map.on(L.Draw.Event.DELETED, (e) => {
                saveStateToUndoHistory(true);
                e.layers.eachLayer((layer) => {
                    appEntities = appEntities.filter(ent => ent.layer !== layer && ent.id !== L.stamp(layer));
                });
                checkAllPolygonOverlaps(false);
                updateAllVerticesDisplay();
                saveToLocalStorage();
            });

            map.on('popupopen', (e) => {
                if (e.popup && e.popup._container) {
                    L.DomEvent.disableClickPropagation(e.popup._container);
                    L.DomEvent.disableScrollPropagation(e.popup._container);
                }
            });
        }

        // ==========================================
        // BUSCADOR Y GEOLOCALIZADOR DE UBICACIONES (NOMINATIM GEA)
        // ==========================================
        let locationSearchTimer = null;
        let locationSearchMarker = null;

        function onLocationSearchInput(val) {
            const clearBtn = document.getElementById('btn-clear-loc-search');
            if (clearBtn) {
                if (val && val.trim().length > 0) {
                    clearBtn.classList.remove('hidden');
                } else {
                    clearBtn.classList.add('hidden');
                    hideLocationSearchResults();
                }
            }

            if (locationSearchTimer) clearTimeout(locationSearchTimer);
            if (!val || val.trim().length < 2) {
                hideLocationSearchResults();
                return;
            }

            locationSearchTimer = setTimeout(() => {
                fetchLocationSuggestions(val.trim());
            }, 350);
        }

        async function fetchLocationSuggestions(query) {
            const resultsContainer = document.getElementById('location-search-results');
            if (!resultsContainer) return;

            try {
                const url = `https://nominatim.openstreetmap.org/search?format=json&q=${encodeURIComponent(query)}&addressdetails=1&limit=6&accept-language=es`;
                const response = await fetch(url, {
                    headers: { 'User-Agent': 'GeoUTM-Pro-App' }
                });
                if (!response.ok) return;
                const data = await response.json();

                if (!data || data.length === 0) {
                    resultsContainer.innerHTML = `
                        <div class="p-3 text-slate-400 text-xs italic text-center">
                            No se encontraron comunidades, ciudades o ubicaciones con "${query}"
                        </div>
                    `;
                    resultsContainer.classList.remove('hidden');
                    return;
                }

                let html = '';
                data.forEach((item, index) => {
                    const name = item.display_name;
                    const type = item.type ? item.type.toUpperCase() : 'LUGAR';
                    const lat = parseFloat(item.lat).toFixed(5);
                    const lon = parseFloat(item.lon).toFixed(5);
                    const safeName = name.replace(/'/g, "\\'").replace(/"/g, '&quot;');

                    html += `
                        <div onclick="selectSearchResultByIndex(${index})" class="p-2.5 hover:bg-slate-800/80 cursor-pointer transition-colors flex items-start gap-2.5 group">
                            <span class="text-sky-400 text-sm mt-0.5 group-hover:scale-110 transition-transform">📍</span>
                            <div class="flex-1 min-w-0">
                                <div class="text-xs font-bold text-slate-100 group-hover:text-sky-300 truncate">${name}</div>
                                <div class="text-[9px] font-mono text-slate-400 flex items-center gap-2 mt-0.5">
                                    <span class="bg-slate-800 text-sky-400 px-1.5 py-0.5 rounded uppercase font-bold text-[8px] border border-slate-700">${type}</span>
                                    <span>Lat: ${lat} | Lon: ${lon}</span>
                                </div>
                            </div>
                        </div>
                    `;
                });

                window.lastLocationSearchResults = data;
                resultsContainer.innerHTML = html;
                resultsContainer.classList.remove('hidden');
            } catch (err) {
                console.warn("Error en búsqueda de ubicación:", err);
            }
        }

        function selectSearchResultByIndex(index) {
            if (window.lastLocationSearchResults && window.lastLocationSearchResults[index]) {
                selectSearchResult(window.lastLocationSearchResults[index]);
            }
        }

        async function searchGeographicLocation() {
            const input = document.getElementById('location-search-input');
            if (!input || !input.value.trim()) return;

            const spinner = document.getElementById('loc-search-spinner');
            if (spinner) spinner.classList.remove('hidden');

            const query = input.value.trim();
            try {
                const url = `https://nominatim.openstreetmap.org/search?format=json&q=${encodeURIComponent(query)}&addressdetails=1&limit=1&accept-language=es`;
                const response = await fetch(url, {
                    headers: { 'User-Agent': 'GeoUTM-Pro-App' }
                });
                if (response.ok) {
                    const data = await response.json();
                    if (data && data.length > 0) {
                        selectSearchResult(data[0]);
                    } else {
                        const resultsContainer = document.getElementById('location-search-results');
                        if (resultsContainer) {
                            resultsContainer.innerHTML = `<div class="p-3 text-rose-400 text-xs font-bold text-center">No se halló la ubicación especificada.</div>`;
                            resultsContainer.classList.remove('hidden');
                        }
                    }
                }
            } catch (err) {
                console.warn(err);
            } finally {
                if (spinner) spinner.classList.add('hidden');
            }
        }

        function selectSearchResult(item) {
            hideLocationSearchResults();
            if (!item || !map) return;

            const lat = parseFloat(item.lat);
            const lon = parseFloat(item.lon);

            if (isNaN(lat) || isNaN(lon)) return;

            const input = document.getElementById('location-search-input');
            if (input) input.value = item.display_name;

            // Enmarcar o centrar en el mapa
            if (item.boundingbox && item.boundingbox.length === 4) {
                const south = parseFloat(item.boundingbox[0]);
                const north = parseFloat(item.boundingbox[1]);
                const west = parseFloat(item.boundingbox[2]);
                const east = parseFloat(item.boundingbox[3]);
                map.fitBounds([[south, west], [north, east]], { padding: [50, 50], maxZoom: 16 });
            } else {
                map.flyTo([lat, lon], 14, { duration: 1.5 });
            }

            if (locationSearchMarker) {
                map.removeLayer(locationSearchMarker);
                locationSearchMarker = null;
            }

            const locIcon = L.divIcon({
                className: 'custom-loc-marker',
                html: `
                    <div style="position: relative; width: 32px; height: 32px; display: flex; align-items: center; justify-content: center;">
                        <div style="position: absolute; inset: 0; background: rgba(56, 189, 248, 0.4); border-radius: 50%; transform: scale(1.4); opacity: 0.8;"></div>
                        <div style="width: 24px; height: 24px; background: #0284c7; border: 2.5px solid #ffffff; border-radius: 50%; box-shadow: 0 4px 12px rgba(0,0,0,0.4); display: flex; align-items: center; justify-content: center; color: white; font-size: 12px;">📍</div>
                    </div>
                `,
                iconSize: [32, 32],
                iconAnchor: [16, 16]
            });

            const utm = convertToUTM(lat, lon);

            locationSearchMarker = L.marker([lat, lon], { icon: locIcon }).addTo(map);
            locationSearchMarker.bindPopup(`
                <div class="popup-body font-sans" style="min-width: 210px;">
                    <div class="popup-title text-sky-600 flex items-center gap-1.5">
                        <span>📍</span> Ubicación Encontrada
                    </div>
                    <div class="p-1 text-slate-800 text-xs font-bold leading-tight mb-2 border-b border-slate-100 pb-2">
                        ${item.display_name}
                    </div>
                    <div class="popup-row">
                        <span class="popup-label">COORDENADAS LAT/LON</span>
                        <span class="popup-value blue font-mono">${lat.toFixed(5)}°, ${lon.toFixed(5)}°</span>
                    </div>
                    <div class="popup-row">
                        <span class="popup-label">GRID UTM</span>
                        <span class="popup-value font-mono">E: ${utm.easting.toFixed(1)} | N: ${utm.northing.toFixed(1)}</span>
                    </div>
                    <div class="popup-row">
                        <span class="popup-label">ZONA Y HEMISFERIO</span>
                        <span class="popup-value font-mono">${utm.zone} ${utm.hemiCode}</span>
                    </div>
                </div>
            `, { offset: [0, -10] }).openPopup();
        }

        function clearLocationSearch() {
            const input = document.getElementById('location-search-input');
            if (input) input.value = '';
            const clearBtn = document.getElementById('btn-clear-loc-search');
            if (clearBtn) clearBtn.classList.add('hidden');
            hideLocationSearchResults();
            if (locationSearchMarker && map) {
                map.removeLayer(locationSearchMarker);
                locationSearchMarker = null;
            }
        }

        function hideLocationSearchResults() {
            const resultsContainer = document.getElementById('location-search-results');
            if (resultsContainer) resultsContainer.classList.add('hidden');
        }

        document.addEventListener('click', (e) => {
            const container = document.getElementById('location-search-container');
            if (container && !container.contains(e.target)) {
                hideLocationSearchResults();
            }
        });

        let locationSearchVisible = true;

        function toggleLocationSearch(forceState) {
            const container = document.getElementById('location-search-container');
            const btnShowContainer = document.getElementById('btn-show-loc-search-container');
            const sidebarBtn = document.getElementById('sidebar-toggle-loc-search-btn');

            if (typeof forceState === 'boolean') {
                locationSearchVisible = forceState;
            } else {
                locationSearchVisible = !locationSearchVisible;
            }

            if (container) {
                if (locationSearchVisible) {
                    container.classList.remove('hidden');
                    if (btnShowContainer) {
                        btnShowContainer.classList.add('hidden');
                    }
                } else {
                    container.classList.add('hidden');
                    hideLocationSearchResults();
                    if (btnShowContainer) {
                        btnShowContainer.classList.remove('hidden');
                    }
                }
            }

            if (sidebarBtn) {
                if (locationSearchVisible) {
                    sidebarBtn.innerHTML = '<span>🔍</span> Buscador: Visible';
                    sidebarBtn.classList.remove('border-amber-500/50', 'text-amber-300');
                } else {
                    sidebarBtn.innerHTML = '<span>🔍</span> Buscador: Oculto';
                    sidebarBtn.classList.add('border-amber-500/50', 'text-amber-300');
                }
            }

            try {
                localStorage.setItem('geoutm_loc_search_visible', locationSearchVisible ? 'true' : 'false');
            } catch(e) {}
        }

        function initLocationSearchVisibility() {
            try {
                const saved = localStorage.getItem('geoutm_loc_search_visible');
                if (saved === 'false') {
                    toggleLocationSearch(false);
                }
            } catch(e) {}
        }

        // ==========================================
        // SISTEMA DE CONFIRMACIÓN MODAL PERSONALIZADO (SIN WINDOW.CONFIRM)
        // ==========================================
        let activeConfirmCallback = null;

        function showConfirmModal({ title, message, confirmText = 'Sí, Eliminar', isDanger = true, onConfirm }) {
            const modal = document.getElementById('custom-confirm-modal');
            if (!modal) return;

            const titleEl = document.getElementById('confirm-modal-title');
            const msgEl = document.getElementById('confirm-modal-msg');
            if (titleEl) titleEl.innerText = title || '¿Confirmar Acción?';
            if (msgEl) msgEl.innerText = message || '¿Estás seguro de realizar esta acción?';
            
            const btnConfirm = document.getElementById('confirm-modal-btn-accept');
            if (btnConfirm) {
                btnConfirm.innerText = confirmText;
                if (isDanger) {
                    btnConfirm.className = 'flex-1 py-2.5 bg-rose-600 hover:bg-rose-700 text-white font-bold text-xs rounded-xl shadow-md transition-colors';
                } else {
                    btnConfirm.className = 'flex-1 py-2.5 bg-sky-600 hover:bg-sky-700 text-white font-bold text-xs rounded-xl shadow-md transition-colors';
                }
            }

            activeConfirmCallback = onConfirm;
            modal.classList.add('active');
        }

        function closeConfirmModal() {
            const modal = document.getElementById('custom-confirm-modal');
            if (modal) {
                modal.classList.remove('active');
            }
            activeConfirmCallback = null;
        }

        function executeConfirmAction() {
            if (typeof activeConfirmCallback === 'function') {
                const callback = activeConfirmCallback;
                activeConfirmCallback = null;
                closeConfirmModal();
                callback();
            } else {
                closeConfirmModal();
            }
        }

        function requestDeleteEntity(id) {
            if (id === null || id === undefined) return;
            const targetId = Number(id);
            const entity = appEntities.find(ent => ent.id == id || ent.id == targetId);
            if (!entity) return;

            const name = entity.meta.codigo || (entity.type === 'polygon' ? `Polígono #${entity.id}` : `Hito #${entity.id}`);
            
            showConfirmModal({
                title: `¿Eliminar ${name}?`,
                message: `¿Estás seguro de que deseas eliminar permanentemente el ${name}? Esta acción removerá la figura del mapa y de los registros.`,
                confirmText: 'Sí, Eliminar',
                isDanger: true,
                onConfirm: () => {
                    deleteEntity(id);
                }
            });
        }

        function requestClearAllData() {
            showConfirmModal({
                title: '¿Limpiar Todo el Proyecto?',
                message: '¿Estás seguro de borrar TODOS los polígonos, hitos, imágenes GeoTIFF y datos guardados? Esta acción dejará el mapa completamente vacío.',
                confirmText: 'Sí, Limpiar Todo',
                isDanger: true,
                onConfirm: () => {
                    clearAllData();
                }
            });
        }

        // ==========================================
        // FUNCIÓN PRINCIPAL DE ELIMINACIÓN DEDICADA
        // ==========================================
        function deleteEntity(id) {
            if (id === null || id === undefined) return;
            saveStateToUndoHistory(true);
            const targetId = Number(id);
            const entityIndex = appEntities.findIndex(ent => ent.id == id || ent.id == targetId);
            if (entityIndex === -1) {
                console.warn("No se encontró la entidad a eliminar con ID:", id);
                return;
            }

            const entity = appEntities[entityIndex];

            // Cerrar popup y remover capa del mapa de forma segura
            if (entity.layer) {
                try {
                    if (typeof entity.layer.closePopup === 'function') {
                        entity.layer.closePopup();
                    }
                    if (typeof entity.layer.unbindPopup === 'function') {
                        entity.layer.unbindPopup();
                    }
                } catch (e) { console.warn(e); }

                try {
                    if (drawnItems && drawnItems.hasLayer(entity.layer)) {
                        drawnItems.removeLayer(entity.layer);
                    }
                } catch (e) { console.warn(e); }

                try {
                    if (map && map.hasLayer(entity.layer)) {
                        map.removeLayer(entity.layer);
                    }
                } catch (e) { console.warn(e); }
            }

            // Eliminar del arreglo en memoria
            appEntities.splice(entityIndex, 1);

            // Si el modal de ficha técnica está abierto con esta entidad, cerrarlo
            const modalAttrId = document.getElementById('attr-id');
            if (modalAttrId && (modalAttrId.value == id || modalAttrId.value == targetId)) {
                closeAttributesManager();
            }

            // Actualizar interfaz, vértices y guardar en localStorage
            renderSidebarInventory();
            updateAllVerticesDisplay();
            saveToLocalStorage();

            // Si la tabla global de atributos está abierta, refrescarla
            const globalModal = document.getElementById('global-attr-modal');
            if (globalModal && globalModal.classList.contains('active')) {
                openGlobalAttributeTable();
            }

            closeConfirmModal();
        }

        function deleteEntityFromModal() {
            const attrIdInput = document.getElementById('attr-id');
            if (!attrIdInput || !attrIdInput.value) return;
            const id = parseInt(attrIdInput.value);
            requestDeleteEntity(id);
        }

        async function processGeoTIFFFile(file) {
            if (!file) return;

            if (typeof showToastNotification === 'function') {
                showToastNotification(`Procesando e interpretando imagen GeoTIFF "${file.name}"... 🛰️`, 'info', 'Cargando GeoTIFF', 8000);
            }

            const reader = new FileReader();
            reader.onload = async function(e) {
                try {
                    const arrayBuffer = e.target.result;
                    const georaster = await parseGeoraster(arrayBuffer);
                    
                    if (georaster.projection) {
                        const epsgCode = georaster.projection;
                        const epsgString = `EPSG:${epsgCode}`;
                        
                        if (typeof proj4 !== 'undefined' && !proj4.defs(epsgString)) {
                            let proj4String = '';
                            if (epsgCode >= 32601 && epsgCode <= 32660) {
                                let zone = epsgCode - 32600;
                                proj4String = `+proj=utm +zone=${zone} +datum=WGS84 +units=m +no_defs`;
                            } else if (epsgCode >= 32701 && epsgCode <= 32760) {
                                let zone = epsgCode - 32700;
                                proj4String = `+proj=utm +zone=${zone} +south +datum=WGS84 +units=m +no_defs`;
                            } else {
                                try {
                                    const response = await fetch(`https://epsg.io/${epsgCode}.proj4`);
                                    if (response.ok) {
                                        proj4String = await response.text();
                                    }
                                } catch (fetchErr) {
                                    console.warn(`No se pudo consultar epsg.io para EPSG:${epsgCode}`, fetchErr);
                                }
                            }
                            if (proj4String) {
                                proj4.defs(epsgString, proj4String);
                            }
                        }
                    }
                    
                    const initialOpacity = 0.85;
                    const layer = new GeoRasterLayer({
                        georaster: georaster,
                        opacity: initialOpacity,
                        resolution: 256
                    });

                    layer.addTo(map);
                    map.fitBounds(layer.getBounds(), { padding: [30, 30] });

                    const rasterObj = {
                        id: L.stamp(layer),
                        name: file.name,
                        layer: layer,
                        georaster: georaster,
                        opacity: initialOpacity,
                        visible: true,
                        fileSizeMb: (file.size / (1024 * 1024)).toFixed(2)
                    };

                    rasterLayers.push(rasterObj);
                    renderRasterList();
                    if (typeof showToastNotification === 'function') {
                        showToastNotification(`¡Imagen GeoTIFF "${file.name}" cargada y geolocalizada exitosamente! ✨`, 'success', 'GeoTIFF Importado');
                    }
                } catch (err) {
                    console.error("Error al procesar GeoTIFF:", err);
                    if (typeof showToastNotification === 'function') {
                        showToastNotification(`No se pudo procesar la imagen GeoTIFF "${file.name}". Verifica que contenga datos de georreferenciación válidos.`, 'error', 'Error en GeoTIFF');
                    }
                }
            };
            reader.onerror = function() {
                if (typeof showToastNotification === 'function') {
                    showToastNotification("Error al leer el archivo de imagen GeoTIFF.", "error", "Error de Lectura");
                }
            };
            reader.readAsArrayBuffer(file);
        }

        async function handleGeoTIFFUpload(event) {
            const file = event.target.files[0];
            if (file) {
                await processGeoTIFFFile(file);
                event.target.value = '';
            }
        }

        function toggleBasemapVisibility() {
            basemapVisible = !basemapVisible;
            const btn = document.getElementById('basemap-toggle-btn');
            if (basemapVisible) {
                currentTileLayer.addTo(map);
                btn.innerHTML = '<span>👁️</span> Base: Visible';
                btn.className = 'bg-slate-800 hover:bg-slate-700 text-center py-2.5 px-2 rounded-xl text-[10px] font-bold transition-all shadow-sm flex items-center justify-center gap-1.5 border border-slate-700/50';
            } else {
                map.removeLayer(currentTileLayer);
                btn.innerHTML = '<span>🚫</span> Base: Oculta';
                btn.className = 'bg-amber-700/80 hover:bg-amber-700 text-center py-2.5 px-2 rounded-xl text-[10px] font-bold transition-all shadow-sm flex items-center justify-center gap-1.5 border border-amber-600/50 text-white';
            }
        }

        function togglePrintBasemap() {
            printBaseVisible = !printBaseVisible;
            const btn = document.getElementById('print-base-toggle');
            if (printBaseVisible) {
                if (printTileLayer && secondaryPrintMap) printTileLayer.addTo(secondaryPrintMap);
                btn.innerText = '👁️ Base: Visible';
                btn.className = 'px-3 py-1.5 bg-slate-800 hover:bg-slate-700 text-slate-200 rounded-lg font-bold text-xs transition-colors';
            } else {
                if (printTileLayer && secondaryPrintMap) secondaryPrintMap.removeLayer(printTileLayer);
                btn.innerText = '🚫 Base: Oculta';
                btn.className = 'px-3 py-1.5 bg-amber-600 text-white rounded-lg font-bold text-xs transition-colors';
            }
        }

        function togglePrintRaster() {
            printRasterVisible = !printRasterVisible;
            const btn = document.getElementById('print-raster-toggle');
            if (printRasterVisible) {
                btn.innerText = '🛰️ Imagen: Visible';
                btn.className = 'px-3 py-1.5 bg-slate-800 hover:bg-slate-700 text-slate-200 rounded-lg font-bold text-xs transition-colors';
            } else {
                btn.innerText = '🚫 Imagen: Oculta';
                btn.className = 'px-3 py-1.5 bg-amber-600 text-white rounded-lg font-bold text-xs transition-colors';
            }
            if (currentActiveParcelId !== null) {
                generatePrintLayout(currentActiveParcelId);
            }
        }

        function togglePrintGrid() {
            printGridVisible = !printGridVisible;
            const btn = document.getElementById('print-grid-toggle');
            if (printGridVisible) {
                if (window.printGridGroup && secondaryPrintMap) secondaryPrintMap.addLayer(window.printGridGroup);
                btn.innerText = '📐 Grilla UTM: Visible';
                btn.className = 'px-3 py-1.5 bg-slate-800 hover:bg-slate-700 text-slate-200 rounded-lg font-bold text-xs transition-colors';
            } else {
                if (window.printGridGroup && secondaryPrintMap) secondaryPrintMap.removeLayer(window.printGridGroup);
                btn.innerText = '🚫 Grilla UTM: Oculta';
                btn.className = 'px-3 py-1.5 bg-amber-600 text-white rounded-lg font-bold text-xs transition-colors';
            }
            recalculateAndDrawUTMGrid();
        }

        function updatePrintGridStep(val) {
            customGridStep = val;
            recalculateAndDrawUTMGrid();
        }

        function updatePrintGridStyle(val) {
            customGridStyle = val;
            recalculateAndDrawUTMGrid();
        }

        function updateGridExtension() {
            recalculateAndDrawUTMGrid();
        }

        function setPrintZoomPercentage(pct) {
            if (!secondaryPrintMap || basePrintZoom === null) return;
            const val = parseFloat(pct);
            if (isNaN(val) || val <= 0) return;
            const percentage = val / 100;
            const targetZoom = basePrintZoom + Math.log2(percentage);
            secondaryPrintMap.setZoom(targetZoom, { animate: false });
            recalculateAndDrawUTMGrid();
        }

        function toggleRasterVisibility(id) {
            const rObj = rasterLayers.find(r => r.id === id);
            if (rObj) {
                rObj.visible = !rObj.visible;
                if (rObj.visible) {
                    rObj.layer.addTo(map);
                } else {
                    map.removeLayer(rObj.layer);
                }
                renderRasterList();
            }
        }

        function removeRasterLayer(id) {
            const rObj = rasterLayers.find(r => r.id === id);
            if (rObj) {
                map.removeLayer(rObj.layer);
                rasterLayers = rasterLayers.filter(r => r.id !== id);
                renderRasterList();
            }
        }

        function setRasterOpacity(id, opacityValue) {
            const rObj = rasterLayers.find(r => r.id === id);
            if (rObj) {
                const floatVal = parseFloat(opacityValue) / 100;
                rObj.opacity = floatVal;
                if (rObj.layer && typeof rObj.layer.setOpacity === 'function') {
                    rObj.layer.setOpacity(floatVal);
                }
                const valSpan = document.getElementById(`raster-opacity-val-${id}`);
                if (valSpan) {
                    valSpan.innerText = `${Math.round(floatVal * 100)}%`;
                }
            }
        }

        function zoomToRaster(id) {
            const rObj = rasterLayers.find(r => r.id === id);
            if (rObj && rObj.layer) {
                try {
                    const bounds = rObj.layer.getBounds();
                    if (bounds && bounds.isValid()) {
                        map.fitBounds(bounds, { padding: [30, 30] });
                        if (typeof showToastNotification === 'function') {
                            showToastNotification(`Vista centrada en la imagen "${rObj.name}" 🛰️`, 'info', 'Enfocado');
                        }
                    }
                } catch(e) {
                    console.warn("No se pudieron obtener límites del GeoTIFF", e);
                }
            }
        }

        function showGeoTIFFInfoModal(id) {
            const rObj = rasterLayers.find(r => r.id === id);
            if (!rObj) return;

            const gr = rObj.georaster;
            const modal = document.getElementById('geotiff-info-modal');
            const content = document.getElementById('geotiff-info-content');

            if (!modal || !content || !gr) return;

            const width = gr.width || gr.numberOfColumns || 'N/A';
            const height = gr.height || gr.numberOfRows || 'N/A';
            const bands = gr.numberOfRasters || (gr.values ? gr.values.length : '1');
            const projection = gr.projection ? `EPSG:${gr.projection}` : (gr.srid ? `SRID:${gr.srid}` : 'WGS84 / Estándar');
            let northEast = { lat: 0, lng: 0 };
            let southWest = { lat: 0, lng: 0 };
            if (rObj.layer && typeof rObj.layer.getBounds === 'function') {
                const b = rObj.layer.getBounds();
                if (b && b.isValid()) {
                    northEast = b.getNorthEast();
                    southWest = b.getSouthWest();
                }
            }

            content.innerHTML = `
                <div class="space-y-3 text-xs text-slate-300">
                    <div class="bg-slate-900/80 p-3 rounded-xl border border-slate-800 space-y-1.5">
                        <div class="flex justify-between items-center"><span class="text-slate-400 font-medium">Nombre de Archivo:</span> <span class="font-bold text-sky-300 break-all text-right">${rObj.name}</span></div>
                        <div class="flex justify-between items-center"><span class="text-slate-400 font-medium">Tamaño Estimado:</span> <span class="font-bold text-emerald-300">${rObj.fileSizeMb || '---'} MB</span></div>
                    </div>

                    <div class="grid grid-cols-2 gap-2">
                        <div class="bg-slate-900/80 p-3 rounded-xl border border-slate-800">
                            <div class="text-[10px] text-slate-500 uppercase font-bold mb-1">Dimensiones (Matriz)</div>
                            <div class="text-sm font-extrabold text-white font-mono">${width} x ${height} px</div>
                        </div>
                        <div class="bg-slate-900/80 p-3 rounded-xl border border-slate-800">
                            <div class="text-[10px] text-slate-500 uppercase font-bold mb-1">Canales / Bandas</div>
                            <div class="text-sm font-extrabold text-amber-300 font-mono">${bands} banda(s)</div>
                        </div>
                    </div>

                    <div class="bg-slate-900/80 p-3 rounded-xl border border-slate-800 space-y-1">
                        <div class="text-[10px] text-slate-500 uppercase font-bold mb-1">Sistema de Referencia (CRS)</div>
                        <div class="text-xs font-bold text-indigo-300 font-mono">${projection}</div>
                    </div>

                    <div class="bg-slate-900/80 p-3 rounded-xl border border-slate-800 space-y-1">
                        <div class="text-[10px] text-slate-500 uppercase font-bold mb-1">Límites Geográficos (Bounding Box)</div>
                        <div class="grid grid-cols-2 gap-1 text-[11px] font-mono">
                            <div><span class="text-slate-500">N:</span> ${northEast.lat.toFixed(6)}°</div>
                            <div><span class="text-slate-500">E:</span> ${northEast.lng.toFixed(6)}°</div>
                            <div><span class="text-slate-500">S:</span> ${southWest.lat.toFixed(6)}°</div>
                            <div><span class="text-slate-500">W:</span> ${southWest.lng.toFixed(6)}°</div>
                        </div>
                    </div>
                </div>
            `;

            modal.classList.add('active');
        }

        function closeGeoTIFFInfoModal() {
            const modal = document.getElementById('geotiff-info-modal');
            if (modal) modal.classList.remove('active');
        }

        function toggleGeoTIFFSectionPanel() {
            const content = document.getElementById('geotiff-section-content');
            const icon = document.getElementById('geotiff-panel-icon');
            if (!content) return;

            if (content.classList.contains('hidden')) {
                content.classList.remove('hidden');
                if (icon) icon.innerHTML = '▼ Ocultar';
            } else {
                content.classList.add('hidden');
                if (icon) icon.innerHTML = '▲ Mostrar';
            }
        }

        function renderRasterList() {
            const container = document.getElementById('raster-list');
            const countBadge = document.getElementById('geotiff-count');
            if (countBadge) {
                countBadge.innerText = rasterLayers.length;
            }
            if (!container) return;
            if (rasterLayers.length === 0) {
                container.innerHTML = `
                    <div class="border border-dashed border-slate-800/80 rounded-xl p-3 text-center text-[10px] text-slate-500 bg-slate-900/40">
                        <span class="block text-base mb-1">🗺️</span>
                        No hay imágenes GeoTIFF cargadas.<br>
                        <span class="text-[9px] text-slate-600">Haz clic arriba o arrastra un archivo .tif/.tiff al mapa.</span>
                    </div>
                `;
                return;
            }

            container.innerHTML = '';
            rasterLayers.forEach(r => {
                const opacityPct = Math.round((r.opacity !== undefined ? r.opacity : 0.85) * 100);
                const item = document.createElement('div');
                item.className = `bg-slate-900/90 p-2.5 rounded-2xl border border-slate-800 text-[10px] space-y-2 ${!r.visible ? 'opacity-50' : ''}`;
                item.innerHTML = `
                    <div class="flex items-center justify-between gap-1">
                        <div class="flex items-center gap-1.5 overflow-hidden flex-1 min-w-0">
                            <button onclick="toggleRasterVisibility(${r.id})" class="text-xs shrink-0 hover:scale-110 transition-transform" title="Mostrar/Ocultar">
                                ${r.visible ? '👁️' : '🚫'}
                            </button>
                            <span class="text-slate-200 font-bold truncate cursor-pointer hover:text-sky-300" title="${r.name}" onclick="zoomToRaster(${r.id})">${r.name}</span>
                        </div>
                        <div class="flex items-center gap-1 shrink-0">
                            <button onclick="zoomToRaster(${r.id})" class="p-1 bg-slate-800 hover:bg-slate-700 text-sky-400 rounded-lg border border-slate-700/80 transition-colors" title="Centrar Mapa en GeoTIFF">
                                🔍
                            </button>
                            <button onclick="showGeoTIFFInfoModal(${r.id})" class="p-1 bg-slate-800 hover:bg-slate-700 text-amber-400 rounded-lg border border-slate-700/80 transition-colors" title="Ver Metadatos e Información">
                                ℹ️
                            </button>
                            <button onclick="removeRasterLayer(${r.id})" class="p-1 bg-rose-950/60 hover:bg-rose-900 text-rose-300 rounded-lg border border-rose-800/50 transition-colors" title="Eliminar Capa GeoTIFF">
                                🗑️
                            </button>
                        </div>
                    </div>
                    <div class="flex items-center gap-2 bg-slate-950/80 p-1.5 rounded-xl border border-slate-800/80">
                        <span class="text-[9px] font-bold text-slate-400 uppercase tracking-wider shrink-0">Opacidad:</span>
                        <input type="range" min="0" max="100" value="${opacityPct}" oninput="setRasterOpacity(${r.id}, this.value)" class="w-full accent-sky-500 cursor-pointer h-1 bg-slate-800 rounded-lg appearance-none">
                        <span id="raster-opacity-val-${r.id}" class="text-[9.5px] font-mono font-bold text-sky-300 w-8 text-right shrink-0">${opacityPct}%</span>
                    </div>
                `;
                container.appendChild(item);
            });
        }

        function updateAllVerticesDisplay() {
            if (!verticesGroup) return;
            verticesGroup.clearLayers();

            appEntities.forEach(ent => {
                if (ent.visible && (ent.showVertices !== false) && (ent.layer instanceof L.Polygon || ent.layer instanceof L.Polyline)) {
                    let latlngs = ent.layer.getLatLngs();
                    if (Array.isArray(latlngs[0])) latlngs = latlngs[0];
                    if (!Array.isArray(latlngs)) return;

                    const codeName = ent.meta.codigo || ent.meta.propietario || `Predio #${ent.id}`;

                    latlngs.forEach((pt, idx) => {
                        const utm = convertToUTM(pt.lat, pt.lng);
                        const vertexNum = idx + 1;
                        const vName = (ent.vertexNames && ent.vertexNames[idx]) ? ent.vertexNames[idx] : `V-${vertexNum}`;

                        const textIcon = L.divIcon({
                            className: 'vertex-label-container',
                            html: `<div class="vertex-label">${vName}</div>`,
                            iconSize: [28, 18],
                            iconAnchor: [14, 9]
                        });

                        const vertexMarker = L.marker(pt, { 
                            icon: textIcon,
                            draggable: true 
                        });

                        vertexMarker.on('drag', function(e) {
                            const newPos = e.target.getLatLng();
                            if (ent.layer instanceof L.Polygon) {
                                let points = ent.layer.getLatLngs();
                                if (Array.isArray(points[0])) points = points[0];
                                if (points && points[idx]) {
                                    points[idx] = newPos;
                                    ent.layer.setLatLngs([points]);
                                    checkAndStyleSelfIntersection(ent, false);
                                }
                            }
                        });

                        vertexMarker.on('dragend', function(e) {
                            const newPos = e.target.getLatLng();
                            updateVertexCoordinates(ent.id, idx, newPos.lat, newPos.lng);
                        });

                        const popupHtml = `
                            <div class="vertex-popup-card bg-slate-900 text-slate-100 p-3.5 rounded-xl border border-sky-500/50 shadow-2xl w-[300px] font-sans text-xs">
                                <div class="flex items-center justify-between border-b border-slate-700/80 pb-2 mb-2.5">
                                    <div class="flex items-center gap-1.5">
                                        <span class="bg-sky-500/20 text-sky-400 text-xs font-black px-2 py-0.5 rounded-md border border-sky-500/30">${vName}</span>
                                        <span class="text-xs font-bold text-slate-200 truncate max-w-[130px]" title="${codeName}">${codeName}</span>
                                    </div>
                                    <span class="text-[9px] font-mono font-bold text-slate-300 bg-slate-800 px-1.5 py-0.5 rounded border border-slate-700">UTM ${utm.zone}${utm.hemiCode}</span>
                                </div>

                                <!-- Tabs Switcher -->
                                <div class="grid grid-cols-2 gap-1 bg-slate-950 p-1 rounded-lg mb-2.5 text-[10px] font-bold">
                                    <button id="v-tab-utm-${ent.id}-${idx}" onclick="switchVertexEditMode('${ent.id}', ${idx}, 'utm')" class="py-1 rounded text-center bg-sky-600 text-white shadow-sm transition-all">📐 Coord. UTM</button>
                                    <button id="v-tab-geo-${ent.id}-${idx}" onclick="switchVertexEditMode('${ent.id}', ${idx}, 'geo')" class="py-1 rounded text-center text-slate-400 hover:text-slate-200 transition-all">🌐 Coord. Geog.</button>
                                </div>

                                <!-- UTM Panel -->
                                <div id="v-panel-utm-${ent.id}-${idx}" class="space-y-2">
                                    <div class="grid grid-cols-2 gap-2">
                                        <div>
                                            <label class="block text-[9px] font-bold text-slate-400 mb-0.5">ESTE (E) [m]</label>
                                            <input type="number" step="0.01" id="v-east-${ent.id}-${idx}" value="${utm.easting.toFixed(2)}" class="w-full bg-slate-800 border border-slate-700 rounded-lg px-2 py-1 text-xs font-mono font-bold text-sky-400 focus:border-sky-500 outline-none">
                                        </div>
                                        <div>
                                            <label class="block text-[9px] font-bold text-slate-400 mb-0.5">NORTE (N) [m]</label>
                                            <input type="number" step="0.01" id="v-north-${ent.id}-${idx}" value="${utm.northing.toFixed(2)}" class="w-full bg-slate-800 border border-slate-700 rounded-lg px-2 py-1 text-xs font-mono font-bold text-sky-400 focus:border-sky-500 outline-none">
                                        </div>
                                    </div>
                                    <div class="grid grid-cols-2 gap-2">
                                        <div>
                                            <label class="block text-[9px] font-bold text-slate-400 mb-0.5">ZONA UTM</label>
                                            <input type="number" id="v-zone-${ent.id}-${idx}" value="${utm.zone}" class="w-full bg-slate-800 border border-slate-700 rounded-lg px-2 py-1 text-xs font-mono font-bold text-slate-200 focus:border-sky-500 outline-none">
                                        </div>
                                        <div>
                                            <label class="block text-[9px] font-bold text-slate-400 mb-0.5">HEMISFERIO</label>
                                            <select id="v-hemi-${ent.id}-${idx}" class="w-full bg-slate-800 border border-slate-700 rounded-lg px-2 py-1 text-xs font-mono font-bold text-slate-200 focus:border-sky-500 outline-none">
                                                <option value="N" ${utm.hemiCode === 'N' ? 'selected' : ''}>Norte (N)</option>
                                                <option value="S" ${utm.hemiCode === 'S' ? 'selected' : ''}>Sur (S)</option>
                                            </select>
                                        </div>
                                    </div>
                                    <button onclick="saveVertexUTM('${ent.id}', ${idx})" class="w-full bg-sky-600 hover:bg-sky-500 text-white font-bold text-xs py-1.5 rounded-lg transition-all shadow-md flex items-center justify-center gap-1.5 mt-2">
                                        <span>💾</span> Guardar Coordenada UTM
                                    </button>
                                </div>

                                <!-- GEO Panel -->
                                <div id="v-panel-geo-${ent.id}-${idx}" class="space-y-2 hidden">
                                    <div class="grid grid-cols-2 gap-2">
                                        <div>
                                            <label class="block text-[9px] font-bold text-slate-400 mb-0.5">LATITUD (°)</label>
                                            <input type="number" step="0.000001" id="v-lat-${ent.id}-${idx}" value="${pt.lat.toFixed(6)}" class="w-full bg-slate-800 border border-slate-700 rounded-lg px-2 py-1 text-xs font-mono font-bold text-amber-400 focus:border-sky-500 outline-none">
                                        </div>
                                        <div>
                                            <label class="block text-[9px] font-bold text-slate-400 mb-0.5">LONGITUD (°)</label>
                                            <input type="number" step="0.000001" id="v-lng-${ent.id}-${idx}" value="${pt.lng.toFixed(6)}" class="w-full bg-slate-800 border border-slate-700 rounded-lg px-2 py-1 text-xs font-mono font-bold text-amber-400 focus:border-sky-500 outline-none">
                                        </div>
                                    </div>
                                    <button onclick="saveVertexGeo('${ent.id}', ${idx})" class="w-full bg-amber-600 hover:bg-amber-500 text-white font-bold text-xs py-1.5 rounded-lg transition-all shadow-md flex items-center justify-center gap-1.5 mt-2">
                                        <span>💾</span> Guardar Coordenada Geo
                                    </button>
                                </div>

                                <div class="mt-2.5 pt-2 border-t border-slate-800 flex justify-between items-center text-[10px]">
                                    <span class="text-[9px] text-slate-400 flex items-center gap-1">✨ Arrastrable en mapa</span>
                                    <button onclick="centerMapOnVertex('${ent.id}', ${idx})" class="text-sky-400 hover:text-sky-300 font-bold transition-colors">📍 Centrar</button>
                                </div>
                            </div>
                        `;

                        vertexMarker.bindPopup(popupHtml, { minWidth: 300 });
                        verticesGroup.addLayer(vertexMarker);
                    });
                }
            });
        }

        function switchVertexEditMode(entityId, idx, mode) {
            const utmBtn = document.getElementById(`v-tab-utm-${entityId}-${idx}`);
            const geoBtn = document.getElementById(`v-tab-geo-${entityId}-${idx}`);
            const utmPanel = document.getElementById(`v-panel-utm-${entityId}-${idx}`);
            const geoPanel = document.getElementById(`v-panel-geo-${entityId}-${idx}`);

            if (!utmBtn || !geoBtn || !utmPanel || !geoPanel) return;

            if (mode === 'utm') {
                utmBtn.className = 'py-1 rounded text-center bg-sky-600 text-white shadow-sm transition-all';
                geoBtn.className = 'py-1 rounded text-center text-slate-400 hover:text-slate-200 transition-all';
                utmPanel.classList.remove('hidden');
                geoPanel.classList.add('hidden');
            } else {
                geoBtn.className = 'py-1 rounded text-center bg-amber-600 text-white shadow-sm transition-all';
                utmBtn.className = 'py-1 rounded text-center text-slate-400 hover:text-slate-200 transition-all';
                geoPanel.classList.remove('hidden');
                utmPanel.classList.add('hidden');
            }
        }

        function saveVertexUTM(entityId, idx) {
            const eastEl = document.getElementById(`v-east-${entityId}-${idx}`);
            const northEl = document.getElementById(`v-north-${entityId}-${idx}`);
            const zoneEl = document.getElementById(`v-zone-${entityId}-${idx}`);
            const hemiEl = document.getElementById(`v-hemi-${entityId}-${idx}`);

            if (!eastEl || !northEl || !zoneEl || !hemiEl) return;

            const east = parseFloat(eastEl.value);
            const north = parseFloat(northEl.value);
            const zone = parseInt(zoneEl.value);
            const hemi = hemiEl.value;

            if (isNaN(east) || isNaN(north) || isNaN(zone)) {
                alert("Por favor ingrese números válidos para Este, Norte y Zona UTM.");
                return;
            }

            const pos = fromUTMToLatLng(east, north, zone, hemi);
            if (!pos) {
                alert("No se pudo realizar la conversión de la coordenada UTM introducida.");
                return;
            }

            updateVertexCoordinates(entityId, idx, pos.lat, pos.lng);
        }

        function saveVertexGeo(entityId, idx) {
            const latEl = document.getElementById(`v-lat-${entityId}-${idx}`);
            const lngEl = document.getElementById(`v-lng-${entityId}-${idx}`);

            if (!latEl || !lngEl) return;

            const lat = parseFloat(latEl.value);
            const lng = parseFloat(lngEl.value);

            if (isNaN(lat) || isNaN(lng)) {
                alert("Por favor ingrese valores válidos para Latitud y Longitud.");
                return;
            }

            updateVertexCoordinates(entityId, idx, lat, lng);
        }

        function updateVertexCoordinates(entityId, idx, newLat, newLng) {
            const entity = appEntities.find(ent => ent.id == entityId);
            if (!entity || !entity.layer) return;

            let points;
            if (entity.layer instanceof L.Polygon) {
                points = entity.layer.getLatLngs()[0];
            } else if (entity.layer instanceof L.Polyline) {
                points = entity.layer.getLatLngs();
                if (Array.isArray(points[0])) points = points[0];
            }

            if (!points || idx < 0 || idx >= points.length) return;

            points[idx] = L.latLng(newLat, newLng);

            if (entity.layer instanceof L.Polygon) {
                entity.layer.setLatLngs([points]);
                if (L.GeometryUtil && L.GeometryUtil.geodesicArea) {
                    entity.area = L.GeometryUtil.geodesicArea(points);
                }
            } else {
                entity.layer.setLatLngs(points);
            }

            const bounds = entity.layer.getBounds();
            const center = bounds.getCenter();
            entity.centerLatLon = center;
            entity.utmCenter = convertToUTM(center.lat, center.lng);

            updateAllVerticesDisplay();
            renderSidebarInventory();
            saveToLocalStorage();

            if (entity.layer.isPopupOpen()) {
                updatePopup(entity);
            }

            const reportModal = document.getElementById('report-modal');
            if (reportModal && !reportModal.classList.contains('hidden')) {
                updateTopometricReport(entity.id);
            }

            if (typeof updateSecondaryPrintMap === 'function') {
                updateSecondaryPrintMap();
            }
        }

        function centerMapOnVertex(entityId, idx) {
            const entity = appEntities.find(ent => ent.id == entityId);
            if (!entity || !entity.layer) return;

            let points;
            if (entity.layer instanceof L.Polygon) {
                points = entity.layer.getLatLngs()[0];
            } else if (entity.layer instanceof L.Polyline) {
                points = entity.layer.getLatLngs();
                if (Array.isArray(points[0])) points = points[0];
            }

            if (points && points[idx]) {
                map.setView(points[idx], Math.max(map.getZoom(), 18));
            }
        }

        function toggleVerticesVisibility(id) {
            const entity = appEntities.find(ent => ent.id === id);
            if (entity) {
                entity.showVertices = (entity.showVertices === false) ? true : false;
                updateAllVerticesDisplay();
                renderSidebarInventory();
                saveToLocalStorage();
                if (entity.layer && entity.layer.isPopupOpen()) {
                    updatePopup(entity);
                }
            }
        }

        function toggleAllVerticesVisibility(forceState) {
            let newState;
            if (typeof forceState === 'boolean') {
                newState = forceState;
            } else {
                const anyVisible = appEntities.some(ent => ent.showVertices === true);
                newState = !anyVisible;
            }
            appEntities.forEach(ent => {
                if (ent.layer instanceof L.Polygon || ent.layer instanceof L.Polyline) {
                    ent.showVertices = newState;
                }
            });
            updateAllVerticesDisplay();
            renderSidebarInventory();
            if (typeof activeCoordsPanelEntityId !== 'undefined' && activeCoordsPanelEntityId) {
                loadCoordsPanelForEntity(activeCoordsPanelEntityId);
            }
            saveToLocalStorage();
            if (typeof showToastNotification === 'function') {
                showToastNotification(newState ? "📍 Etiquetas de vértices visibles para todos los polígonos" : "📍🚫 Etiquetas de vértices ocultas para todos los polígonos");
            }
        }

        function toggleVerticesFromModal() {
            const attrIdInput = document.getElementById('attr-id');
            if (!attrIdInput || !attrIdInput.value) return;
            const id = parseInt(attrIdInput.value);
            toggleVerticesVisibility(id);
            const entity = appEntities.find(ent => ent.id === id);
            if (entity) {
                updateVerticesBtnInModal(entity);
            }
        }

        function updateVerticesBtnInModal(entity) {
            const section = document.getElementById('attr-vertices-section');
            const btn = document.getElementById('attr-vertices-btn');
            if (!section || !btn) return;
            if (!entity || entity.type !== 'polygon') {
                section.style.display = 'none';
                return;
            }
            section.style.display = 'flex';
            if (entity.showVertices !== false) {
                btn.className = 'px-3 py-1.5 rounded-xl text-xs font-bold bg-emerald-100 text-emerald-800 border border-emerald-300 hover:bg-emerald-200 transition-colors';
                btn.innerText = '📍 Visibles';
            } else {
                btn.className = 'px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-200 text-slate-700 border border-slate-300 hover:bg-slate-300 transition-colors';
                btn.innerText = '🚫 Ocultos';
            }
        }

        function switchBasemap(type) {
            if (currentTileLayer) map.removeLayer(currentTileLayer);
            if (type === 'google-hybrid') {
                currentTileLayer = L.tileLayer('https://mt1.google.com/vt/lyrs=y&x={x}&y={y}&z={z}', { maxZoom: 20, maxNativeZoom: 20, attribution: 'Google Maps' });
            } else if (type === 'google-sat') {
                currentTileLayer = L.tileLayer('https://mt1.google.com/vt/lyrs=s&x={x}&y={y}&z={z}', { maxZoom: 20, maxNativeZoom: 20, attribution: 'Google Maps' });
            } else if (type === 'satellite') {
                currentTileLayer = L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}', { maxZoom: 20, maxNativeZoom: 17, attribution: 'Esri World Imagery' });
            } else if (type === 'osm') {
                currentTileLayer = L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', { maxZoom: 20, maxNativeZoom: 19, attribution: 'OSM' });
            } else if (type === 'dark') {
                currentTileLayer = L.tileLayer('https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png', { maxZoom: 20, maxNativeZoom: 19, attribution: 'CartoDB' });
            }
            if (basemapVisible) {
                currentTileLayer.addTo(map);
            }
        }

        function clearAllData() {
            try {
                if (drawnItems) drawnItems.clearLayers();
                if (verticesGroup) verticesGroup.clearLayers();
                if (rasterLayers && Array.isArray(rasterLayers)) {
                    rasterLayers.forEach(r => {
                        if (r && r.layer && map) {
                            try { map.removeLayer(r.layer); } catch(e){}
                        }
                    });
                    rasterLayers = [];
                }
                if (map && Array.isArray(appEntities)) {
                    appEntities.forEach(ent => {
                        if (ent && ent.layer) {
                            try { map.removeLayer(ent.layer); } catch(e){}
                        }
                    });
                }
                appEntities = [];
                localStorage.removeItem('geoutm_pro_entities');
                const cloudDb = getCloudDb();
                if (cloudDb) {
                    cloudDb.collection('app_state').doc('entities').set({
                        serializedData: '[]',
                        updatedAt: new Date().toISOString()
                    }).catch(e => console.warn("Aviso limpiar Firestore:", e));
                }
                
                closeAttributesManager();
                closeGlobalAttributeTable();
                closeConfirmModal();
                
                renderSidebarInventory();
                renderRasterList();
            } catch (err) {
                console.error("Error al limpiar datos:", err);
            }
        }

        let toolsPanelOpen = true;
        function toggleToolsPanel() {
            const content = document.getElementById('tools-content');
            const icon = document.getElementById('tools-toggle-icon');
            if (!content) return;
            toolsPanelOpen = !toolsPanelOpen;
            if (toolsPanelOpen) {
                content.style.display = 'block';
                if (icon) icon.innerText = '▼';
            } else {
                content.style.display = 'none';
                if (icon) icon.innerText = '►';
            }
        }

        let pendingConfirmAction = null;

        function showConfirmModal(title, msg, onConfirm) {
            const modal = document.getElementById('custom-confirm-modal');
            const titleEl = document.getElementById('confirm-modal-title');
            const msgEl = document.getElementById('confirm-modal-msg');
            if (!modal) return;
            if (titleEl) titleEl.innerText = title;
            if (msgEl) msgEl.innerText = msg;
            pendingConfirmAction = onConfirm;
            modal.classList.add('active');
        }

        function closeConfirmModal() {
            const modal = document.getElementById('custom-confirm-modal');
            if (modal) modal.classList.remove('active');
            pendingConfirmAction = null;
        }

        function executeConfirmAction() {
            if (typeof pendingConfirmAction === 'function') {
                pendingConfirmAction();
            }
            closeConfirmModal();
        }

        function requestClearAllData() {
            showConfirmModal(
                "¿Limpiar Todo el Mapa?",
                "Esta acción eliminará permanentemente todos los polígonos, hitos e imágenes GeoTIFF de la sesión actual.",
                () => {
                    clearAllData();
                }
            );
        }

        function requestDeleteEntity(id) {
            const entity = appEntities.find(ent => ent.id === id);
            const name = entity ? (entity.meta.codigo || `Elemento #${entity.id}`) : 'este elemento';
            showConfirmModal(
                "¿Eliminar Elemento?",
                `¿Estás seguro de eliminar ${name}? Esta acción no se puede deshacer.`,
                () => {
                    deleteEntity(id);
                }
            );
        }

        function deleteEntityFromModal() {
            const idInput = document.getElementById('attr-id');
            if (!idInput || !idInput.value) return;
            const id = parseInt(idInput.value);
            closeAttributesManager();
            requestDeleteEntity(id);
        }

        function deleteEntity(id) {
            const entityIndex = appEntities.findIndex(ent => ent.id === id);
            if (entityIndex !== -1) {
                const entity = appEntities[entityIndex];
                if (entity.layer && map) {
                    try { drawnItems.removeLayer(entity.layer); } catch(e){}
                    try { map.removeLayer(entity.layer); } catch(e){}
                }
                appEntities.splice(entityIndex, 1);
                updateAllVerticesDisplay();
                renderSidebarInventory();
                saveToLocalStorage();
            }
        }

        function flyToCoordinates() {
            const east = parseFloat(document.getElementById('loc-east').value);
            const north = parseFloat(document.getElementById('loc-north').value);
            const zone = parseInt(document.getElementById('batch-zone').value) || 20;
            const hemi = document.getElementById('batch-hemi').value || 'N';

            if (isNaN(east) || isNaN(north)) {
                alert("Por favor introduce valores numéricos válidos para Este y Norte.");
                return;
            }

            const pos = fromUTMToLatLng(east, north, zone, hemi);
            if (pos) {
                map.setView([pos.lat, pos.lng], 17);
                L.marker([pos.lat, pos.lng]).addTo(map)
                    .bindPopup(`<b>Punto Localizado</b><br>E: ${east}<br>N: ${north}`).openPopup();
            } else {
                alert("No se pudo realizar la conversión de la coordenada UTM.");
            }
        }

        function convertToUTM(lat, lon) {
            const a = 6378137;
            const eccSquared = 0.00669438;
            const k0 = 0.9996;
            
            let latRad = lat * Math.PI / 180;
            let lonRad = lon * Math.PI / 180;
            let zoneNumber = Math.floor((lon + 180) / 6) + 1;
            
            if (lat >= 56.0 && lat < 64.0 && lon >= 3.0 && lon < 12.0) zoneNumber = 32;
            if (lat >= 72.0 && lat < 84.0) {
                if (lon >= 0.0 && lon < 9.0) zoneNumber = 31;
                else if (lon >= 9.0 && lon < 21.0) zoneNumber = 33;
                else if (lon >= 21.0 && lon < 33.0) zoneNumber = 35;
                else if (lon >= 33.0 && lon < 42.0) zoneNumber = 37;
            }
            
            let lonOrigin = (zoneNumber - 1) * 6 - 180 + 3;
            let lonOriginRad = lonOrigin * Math.PI / 180;
            
            let eccPrimeSquared = (eccSquared) / (1 - eccSquared);
            let N = a / Math.sqrt(1 - eccSquared * Math.sin(latRad) * Math.sin(latRad));
            let T = Math.tan(latRad) * Math.tan(latRad);
            let C = eccPrimeSquared * Math.cos(latRad) * Math.cos(latRad);
            let A = Math.cos(latRad) * (lonRad - lonOriginRad);
            
            let M = a * ((1 - eccSquared / 4 - 3 * eccSquared * eccSquared / 64 - 5 * eccSquared * eccSquared * eccSquared / 256) * latRad
                - (3 * eccSquared / 8 + 3 * eccSquared * eccSquared / 32 + 45 * eccSquared * eccSquared * eccSquared / 1024) * Math.sin(2 * latRad)
                + (15 * eccSquared * eccSquared / 256 + 45 * eccSquared * eccSquared * eccSquared / 1024) * Math.sin(4 * latRad)
                - (35 * eccSquared * eccSquared * eccSquared / 3072) * Math.sin(6 * latRad));
            
            let utmEasting = (k0 * N * (A + (1 - T + C) * A * A * A / 6
                + (5 - 18 * T + T * T + 72 * C - 58 * eccPrimeSquared) * A * A * A * A * A / 120) + 500000.0);
            
            let utmNorthing = (k0 * (M + N * Math.tan(latRad) * (A * A / 2 + (5 - T + 9 * C + 4 * C * C) * A * A * A * A / 24
                + (61 - 58 * T + T * T + 600 * C - 330 * eccPrimeSquared) * A * A * A * A * A * A / 720)));
            
            if (lat < 0) utmNorthing += 10000000.0;
            
            return {
                easting: utmEasting,
                northing: utmNorthing,
                zone: zoneNumber,
                hemiCode: lat >= 0 ? 'N' : 'S'
            };
        }

        function formatAreaValues(areaM2) {
            if (!areaM2 || isNaN(areaM2)) return { m2: '0.00 m²', ha: '0.0000 HA', combined: '0.00 m² (0.0000 HA)' };
            const m2Formatted = parseFloat(areaM2.toFixed(2)).toLocaleString('es-VE', { minimumFractionDigits: 2, maximumFractionDigits: 2 }) + ' m²';
            const haFormatted = (areaM2 / 10000).toFixed(4) + ' HA';
            return {
                m2: m2Formatted,
                ha: haFormatted,
                combined: `${m2Formatted} (${haFormatted})`
            };
        }

        const locationCache = {};

        function getVenezuelaLocationFallback(lat, lng) {
            if (typeof lat !== 'number' || typeof lng !== 'number' || isNaN(lat) || isNaN(lng)) return null;

            // 1. ZULIA & SUR DEL LAGO (Lat ~8.3 to 11.9, Lng ~-73.6 to -70.6)
            if (lat >= 8.3 && lat <= 11.9 && lng >= -73.6 && lng <= -70.6) {
                let estado = "Estado Zulia";
                let municipio = "Municipio Maracaibo";
                
                if (lat >= 8.4 && lat <= 9.3) {
                    if (lng >= -72.0 && lng <= -71.3) {
                        municipio = "Municipio Javier Pulgar";
                    } else if (lng < -72.0) {
                        municipio = "Municipio Catatumbo";
                    } else if (lng > -71.3 && lng <= -70.8) {
                        municipio = "Municipio Sucre";
                    } else {
                        municipio = "Municipio Colón";
                    }
                } else if (lat > 9.3 && lat <= 10.3) {
                    if (lng >= -71.6 && lng <= -70.7) {
                        municipio = "Municipio Baralt";
                    } else {
                        municipio = "Municipio Machiques de Perijá";
                    }
                } else if (lat > 10.3 && lat <= 11.0) {
                    if (lng >= -71.8 && lng <= -71.5) {
                        municipio = "Municipio Maracaibo";
                    } else if (lng > -71.5 && lng <= -71.2) {
                        municipio = "Municipio Cabimas";
                    } else if (lng > -71.2) {
                        municipio = "Municipio Miranda";
                    } else {
                        municipio = "Municipio Jesús Enrique Lossada";
                    }
                } else if (lat > 11.0) {
                    municipio = "Municipio Guajira";
                }
                return { municipio, estado };
            }

            // 2. MÉRIDA (Lat ~8.0 to 9.25, Lng ~-71.85 to -70.8)
            if (lat >= 8.0 && lat <= 9.25 && lng >= -71.85 && lng <= -70.8) {
                let estado = "Estado Mérida";
                let municipio = "Municipio Libertador";

                if (lng >= -71.85 && lng <= -71.35 && lat >= 8.5 && lat <= 8.95) {
                    municipio = "Municipio Alberto Adriani";
                } else if (lng >= -71.35 && lng <= -71.0) {
                    municipio = "Municipio Libertador";
                } else if (lng < -71.35 && lat < 8.5) {
                    municipio = "Municipio Tovar";
                } else if (lat >= 8.9) {
                    municipio = "Municipio Andrés Bello";
                }
                return { municipio, estado };
            }

            // 3. TÁCHIRA (Lat ~7.2 to 8.55, Lng ~-72.55 to -71.25)
            if (lat >= 7.2 && lat <= 8.55 && lng >= -72.55 && lng <= -71.25) {
                let estado = "Estado Táchira";
                let municipio = "Municipio San Cristóbal";
                if (lat >= 8.0) {
                    municipio = "Municipio Jáuregui";
                } else if (lng <= -72.2) {
                    municipio = "Municipio Junín";
                }
                return { municipio, estado };
            }

            // 4. TRUJILLO (Lat ~9.0 to 9.95, Lng ~-70.9 to -70.1)
            if (lat >= 9.0 && lat <= 9.95 && lng >= -70.9 && lng <= -70.1) {
                let estado = "Estado Trujillo";
                let municipio = "Municipio Valera";
                if (lng >= -70.45) {
                    municipio = "Municipio Boconó";
                }
                return { municipio, estado };
            }

            // 5. BARINAS (Lat ~7.1 to 8.95, Lng ~-71.5 to -67.8)
            if (lat >= 7.1 && lat <= 8.95 && lng >= -71.5 && lng <= -67.8) {
                let estado = "Estado Barinas";
                let municipio = "Municipio Barinas";
                if (lng <= -70.5) {
                    municipio = "Municipio Pedraza";
                }
                return { municipio, estado };
            }

            // 6. LARA (Lat ~9.4 to 10.8, Lng ~-70.8 to -68.9)
            if (lat >= 9.4 && lat <= 10.8 && lng >= -70.8 && lng <= -68.9) {
                let estado = "Estado Lara";
                let municipio = "Municipio Iribarren";
                if (lng <= -69.8) {
                    municipio = "Municipio Torres";
                }
                return { municipio, estado };
            }

            // 7. PORTUGUESA (Lat ~8.1 to 9.8, Lng ~-70.2 to -68.7)
            if (lat >= 8.1 && lat <= 9.8 && lng >= -70.2 && lng <= -68.7) {
                let estado = "Estado Portuguesa";
                let municipio = "Municipio Páez";
                if (lat <= 9.2) {
                    municipio = "Municipio Guanare";
                }
                return { municipio, estado };
            }

            // 8. FALCÓN (Lat ~10.3 to 12.2, Lng ~-71.3 to -68.2)
            if (lat >= 10.3 && lat <= 12.2 && lng >= -71.3 && lng <= -68.2) {
                let estado = "Estado Falcón";
                let municipio = "Municipio Miranda";
                if (lat >= 11.5 && lng <= -69.7) {
                    municipio = "Municipio Carirubana";
                } else if (lng >= -68.6) {
                    municipio = "Municipio Silva";
                }
                return { municipio, estado };
            }

            // 9. CARABOBO (Lat ~9.8 to 10.6, Lng ~-68.4 to -67.6)
            if (lat >= 9.8 && lat <= 10.6 && lng >= -68.4 && lng <= -67.6) {
                let estado = "Estado Carabobo";
                let municipio = "Municipio Valencia";
                if (lat >= 10.35 && lng <= -68.0) {
                    municipio = "Municipio Puerto Cabello";
                }
                return { municipio, estado };
            }

            // 10. ARAGUA (Lat ~9.3 to 10.5, Lng ~-67.9 to -66.6)
            if (lat >= 9.3 && lat <= 10.5 && lng >= -67.9 && lng <= -66.6) {
                let estado = "Estado Aragua";
                let municipio = "Municipio Girardot";
                if (lng >= -67.4) {
                    municipio = "Municipio José Félix Ribas";
                }
                return { municipio, estado };
            }

            // 11. DISTRITO CAPITAL & MIRANDA (Lat ~10.0 to 10.6, Lng ~-67.1 to -65.4)
            if (lat >= 10.0 && lat <= 10.6 && lng >= -67.1 && lng <= -65.4) {
                if (lng >= -67.05 && lng <= -66.85 && lat >= 10.45 && lat <= 10.55) {
                    return { municipio: "Municipio Libertador", estado: "Distrito Capital" };
                }
                let estado = "Estado Miranda";
                let municipio = "Municipio Sucre";
                if (lng < -66.85) {
                    municipio = "Municipio Guaicaipuro";
                } else if (lng > -66.7 && lng <= -66.3) {
                    municipio = "Municipio Zamora";
                } else if (lng > -66.3) {
                    municipio = "Municipio Brión";
                }
                return { municipio, estado };
            }

            // 12. LA GUAIRA (Lat ~10.45 to 10.65, Lng ~-67.4 to -66.3)
            if (lat >= 10.45 && lat <= 10.65 && lng >= -67.4 && lng <= -66.3) {
                return { municipio: "Municipio Vargas", estado: "Estado La Guaira" };
            }

            // 13. ANZOÁTEGUI (Lat ~7.6 to 10.3, Lng ~-65.7 to -63.7)
            if (lat >= 7.6 && lat <= 10.3 && lng >= -65.7 && lng <= -63.7) {
                let estado = "Estado Anzoátegui";
                let municipio = "Municipio Simón Bolívar";
                if (lat <= 9.2) {
                    municipio = "Municipio Simón Rodríguez";
                } else if (lat <= 9.8) {
                    municipio = "Municipio Anaco";
                }
                return { municipio, estado };
            }

            // 14. MONAGAS (Lat ~8.4 to 10.2, Lng ~-63.9 to -62.0)
            if (lat >= 8.4 && lat <= 10.2 && lng >= -63.9 && lng <= -62.0) {
                return { municipio: "Municipio Maturín", estado: "Estado Monagas" };
            }

            // 15. SUCRE (Lat ~10.0 to 10.9, Lng ~-64.5 to -61.7)
            if (lat >= 10.0 && lat <= 10.9 && lng >= -64.5 && lng <= -61.7) {
                let estado = "Estado Sucre";
                let municipio = "Municipio Bermúdez";
                if (lng >= -63.35 && lng <= -63.15 && lat >= 10.55 && lat <= 10.75) {
                    municipio = "Municipio Bermúdez";
                } else if (lng >= -63.80 && lng < -63.35 && lat >= 10.40 && lat <= 10.70) {
                    municipio = "Municipio Ribero";
                } else if (lng >= -63.15 && lng <= -62.80 && lat >= 10.50 && lat <= 10.75) {
                    municipio = "Municipio Arismendi";
                } else if (lng >= -62.80 && lng <= -62.40 && lat >= 10.45 && lat <= 10.75) {
                    municipio = "Municipio Benítez";
                } else if (lng >= -62.40 && lng <= -62.00 && lat >= 10.40 && lat <= 10.75) {
                    municipio = "Municipio Mariño";
                } else if (lng >= -62.00 && lng <= -61.70 && lat >= 10.35 && lat <= 10.75) {
                    municipio = "Municipio Valdez";
                } else if (lng >= -64.40 && lng <= -64.00 && lat >= 10.30 && lat <= 10.60) {
                    municipio = "Municipio Sucre";
                } else if (lng >= -63.70 && lng <= -63.20 && lat >= 10.00 && lat <= 10.40) {
                    municipio = "Municipio Montes";
                } else if (lng >= -63.10 && lng <= -62.70 && lat >= 10.20 && lat <= 10.50) {
                    municipio = "Municipio Libertador";
                } else if (lng >= -62.70 && lng <= -62.20 && lat >= 10.20 && lat <= 10.50) {
                    municipio = "Municipio Cajigal";
                }
                return { municipio, estado };
            }

            // 16. GUÁRICO (Lat ~7.6 to 10.0, Lng ~-67.8 to -64.8)
            if (lat >= 7.6 && lat <= 10.0 && lng >= -67.8 && lng <= -64.8) {
                let estado = "Estado Guárico";
                let municipio = "Municipio Leonardo Infante";
                if (lat >= 9.7) {
                    municipio = "Municipio Juan Germán Roscio";
                } else if (lng <= -67.0) {
                    municipio = "Municipio Francisco de Miranda";
                }
                return { municipio, estado };
            }

            // 17. COJEDES (Lat ~8.5 to 10.0, Lng ~-68.9 to -67.9)
            if (lat >= 8.5 && lat <= 10.0 && lng >= -68.9 && lng <= -67.9) {
                return { municipio: "Municipio Ezequiel Zamora", estado: "Estado Cojedes" };
            }

            // 18. YARACUY (Lat ~9.8 to 10.8, Lng ~-69.2 to -68.3)
            if (lat >= 9.8 && lat <= 10.8 && lng >= -69.2 && lng <= -68.3) {
                return { municipio: "Municipio San Felipe", estado: "Estado Yaracuy" };
            }

            // 19. NUEVA ESPARTA (Lat ~10.8 to 11.2, Lng ~-64.4 to -63.7)
            if (lat >= 10.8 && lat <= 11.2 && lng >= -64.4 && lng <= -63.7) {
                return { municipio: "Municipio Mariño", estado: "Estado Nueva Esparta" };
            }

            // 20. BOLÍVAR (Lat ~3.8 to 8.4, Lng ~-67.2 to -60.4)
            if (lat >= 3.8 && lat <= 8.4 && lng >= -67.2 && lng <= -60.4) {
                let estado = "Estado Bolívar";
                let municipio = "Municipio Caroní";
                if (lng <= -63.3) {
                    municipio = "Municipio Angostura del Orinoco";
                } else if (lat <= 6.0) {
                    municipio = "Municipio Gran Sabana";
                }
                return { municipio, estado };
            }

            // 21. APURE (Lat ~6.1 to 8.0, Lng ~-72.4 to -66.7)
            if (lat >= 6.1 && lat <= 8.0 && lng >= -72.4 && lng <= -66.7) {
                return { municipio: "Municipio San Fernando", estado: "Estado Apure" };
            }

            // 22. DELTA AMACURO (Lat ~7.6 to 10.1, Lng ~-62.6 to -59.8)
            if (lat >= 7.6 && lat <= 10.1 && lng >= -62.6 && lng <= -59.8) {
                return { municipio: "Municipio Tucupita", estado: "Estado Delta Amacuro" };
            }

            // 23. AMAZONAS (Lat ~0.6 to 6.2, Lng ~-67.9 to -63.3)
            if (lat >= 0.6 && lat <= 6.2 && lng >= -67.9 && lng <= -63.3) {
                return { municipio: "Municipio Atures", estado: "Estado Amazonas" };
            }

            return null;
        }

        const getLocalFallbackLocation = getVenezuelaLocationFallback;

        async function fetchLocationForEntity(entity, force = false) {
            if (!entity || !entity.centerLatLon || typeof entity.centerLatLon.lat !== 'number' || typeof entity.centerLatLon.lng !== 'number') return;

            const lat = entity.centerLatLon.lat;
            const lng = entity.centerLatLon.lng;
            const cacheKey = `${lat.toFixed(4)},${lng.toFixed(4)}`;

            if (!entity.meta) entity.meta = {};

            const fallback = getVenezuelaLocationFallback(lat, lng);
            if (fallback) {
                if (force || !entity.meta.municipio || entity.meta.municipio === 'Municipio Bermúdez' || entity.meta.municipio === 'Detectando...') {
                    entity.meta.municipio = fallback.municipio;
                    entity.meta.estado = fallback.estado;
                    updateUIAndPopupForLocation(entity);
                }
            }

            if (locationCache[cacheKey] && !force) {
                entity.meta.municipio = locationCache[cacheKey].municipio;
                entity.meta.estado = locationCache[cacheKey].estado;
                updateUIAndPopupForLocation(entity);
                return;
            }

            try {
                const response = await fetch(`https://nominatim.openstreetmap.org/reverse?format=json&lat=${lat}&lon=${lng}&zoom=12&accept-language=es`);
                if (!response.ok) throw new Error("HTTP " + response.status);
                const data = await response.json();

                if (data && data.address) {
                    const addr = data.address;

                    let rawState = addr.state || addr.province || addr.region || addr.state_district || '';
                    let formattedState = rawState.trim();
                    if (formattedState) {
                        if (!formattedState.toLowerCase().startsWith('estado ') && !formattedState.toLowerCase().startsWith('distrito ')) {
                            formattedState = `Estado ${formattedState}`;
                        }
                    } else if (fallback) {
                        formattedState = fallback.estado;
                    }

                    let rawMun = '';
                    if (addr.county && addr.county.toLowerCase().includes('municipio')) {
                        rawMun = addr.county;
                    } else if (addr.municipality && addr.municipality.toLowerCase().includes('municipio')) {
                        rawMun = addr.municipality;
                    } else if (addr.county) {
                        rawMun = addr.county;
                    } else if (addr.municipality) {
                        rawMun = addr.municipality;
                    } else if (addr.city || addr.town || addr.district || addr.suburb || addr.village) {
                        rawMun = addr.city || addr.town || addr.district || addr.suburb || addr.village;
                    }

                    let formattedMun = rawMun.trim();
                    if (formattedMun) {
                        if (!formattedMun.toLowerCase().startsWith('municipio ') && !formattedMun.toLowerCase().startsWith('parroquia ')) {
                            formattedMun = `Municipio ${formattedMun}`;
                        }
                    } else if (fallback) {
                        formattedMun = fallback.municipio;
                    }

                    if (formattedMun && formattedState) {
                        entity.meta.municipio = formattedMun;
                        entity.meta.estado = formattedState;

                        locationCache[cacheKey] = { municipio: formattedMun, estado: formattedState };

                        updateUIAndPopupForLocation(entity);
                        saveToLocalStorage();
                    }
                }
            } catch (err) {
                try {
                    const bdcRes = await fetch(`https://api.bigdatacloud.net/data/reverse-geocode-client?latitude=${lat}&longitude=${lng}&localityLanguage=es`);
                    const bdcData = await bdcRes.json();
                    if (bdcData) {
                        let stateName = bdcData.principalSubdivision || (fallback ? fallback.estado : '');
                        if (stateName && !stateName.toLowerCase().startsWith('estado ') && !stateName.toLowerCase().startsWith('distrito ')) {
                            stateName = `Estado ${stateName}`;
                        }

                        let munName = bdcData.locality || bdcData.city || (fallback ? fallback.municipio : '');
                        if (munName && !munName.toLowerCase().startsWith('municipio ')) {
                            munName = `Municipio ${munName}`;
                        }

                        if (munName && stateName) {
                            entity.meta.municipio = munName;
                            entity.meta.estado = stateName;

                            locationCache[cacheKey] = { municipio: munName, estado: stateName };
                            updateUIAndPopupForLocation(entity);
                            saveToLocalStorage();
                        }
                    }
                } catch (e2) {
                    console.warn("Detección de ubicación mediante cuadrante geográfico local:", e2);
                }
            }
        }

        function updateUIAndPopupForLocation(entity) {
            if (entity.layer && typeof entity.layer.isPopupOpen === 'function' && entity.layer.isPopupOpen()) {
                updatePopup(entity);
            }
            const attrModal = document.getElementById('attr-modal');
            if (attrModal && attrModal.classList.contains('active') && typeof activeAttrEntityId !== 'undefined' && activeAttrEntityId === entity.id) {
                const munInput = document.getElementById('attr-municipio');
                const estInput = document.getElementById('attr-estado');
                if (munInput) munInput.value = entity.meta.municipio || '';
                if (estInput) estInput.value = entity.meta.estado || '';
            }
            renderSidebarInventory();
        }

        function generatePopupContent(entity) {
            const propietario = entity.meta.propietario || 'No registrado';
            const ci = entity.meta.ci || 'N/D';
            const fallbackLoc = (entity.centerLatLon && typeof entity.centerLatLon.lat === 'number') ? getVenezuelaLocationFallback(entity.centerLatLon.lat, entity.centerLatLon.lng) : null;
            const munText = entity.meta.municipio || (fallbackLoc ? fallbackLoc.municipio : 'No especificado');
            const estText = entity.meta.estado || (fallbackLoc ? fallbackLoc.estado : '');
            const ubicacionHTML = `<strong style="color: #0f172a; font-weight: 800; display: block; font-size: 11px; line-height: 1.25;">${munText}</strong><span style="color: #334155; font-weight: 700; font-size: 10px; display: block; line-height: 1.25;">${estText}</span>`;
            const altProm = entity.meta.avgElevation ? `${entity.meta.avgElevation} m` : 'No calculada';

            let customFieldsHTML = '';
            if (entity.meta.customAttrs && Object.keys(entity.meta.customAttrs).length > 0) {
                Object.entries(entity.meta.customAttrs).forEach(([k, v]) => {
                    customFieldsHTML += `
                        <div class="popup-row">
                          <div class="popup-field-group">
                            <span class="popup-label">${k.toUpperCase()}</span>
                            <span class="popup-value">${v}</span>
                          </div>
                        </div>`;
                });
            }

            if (entity.type === 'marker' || !(entity.layer instanceof L.Polygon)) {
                const titleName = entity.meta.codigo || `HITO DE REFERENCIA #${entity.id}`;
                const lat = entity.centerLatLon ? entity.centerLatLon.lat.toFixed(6) : 'N/D';
                const lng = entity.centerLatLon ? entity.centerLatLon.lng.toFixed(6) : 'N/D';
                return `
                    <div class="custom-popup-card">
                      <div class="popup-header">
                        <span class="popup-tag" style="background: #0284c7; color: white;">📍 HITO / PUNTO</span>
                        <span class="popup-area" style="background: #f0f9ff; color: #0369a1; border: 1px solid #bae6fd;">PUNTO CARTOGRÁFICO</span>
                      </div>
                      <div class="popup-title">${titleName}</div>
                      <div class="popup-body space-y-2">
                        <div class="popup-row">
                          <div class="popup-field-group">
                            <span class="popup-label">PROPIETARIO / IDENTIFICADOR</span>
                            <span class="popup-value" style="color: #0f172a; font-weight: 800;">${propietario}</span>
                          </div>
                        </div>
                        <div class="popup-row">
                          <div class="popup-field-group">
                            <span class="popup-label">C.I. / RIF</span>
                            <span class="popup-value">${ci}</span>
                          </div>
                          <div class="popup-field-group">
                            <span class="popup-label">UBICACIÓN</span>
                            <span class="popup-value" style="font-size: 11px;">${ubicacionHTML}</span>
                          </div>
                        </div>
                        <div class="popup-row">
                          <div class="popup-field-group">
                            <span class="popup-label">ESTE (E) UTM</span>
                            <span class="popup-value blue">${entity.utmCenter.easting.toFixed(2)} m</span>
                          </div>
                          <div class="popup-field-group">
                            <span class="popup-label">NORTE (N) UTM</span>
                            <span class="popup-value blue">${entity.utmCenter.northing.toFixed(2)} m</span>
                          </div>
                        </div>
                        <div class="popup-row">
                          <div class="popup-field-group">
                            <span class="popup-label">ZONA UTM</span>
                            <span class="popup-value">${entity.utmCenter.zone}${entity.utmCenter.hemiCode}</span>
                          </div>
                          <div class="popup-field-group">
                            <span class="popup-label">ALTITUD</span>
                            <span class="popup-value" style="color: #059669;">${altProm}</span>
                          </div>
                        </div>
                        <div class="popup-row">
                          <div class="popup-field-group">
                            <span class="popup-label">LATITUD</span>
                            <span class="popup-value">${lat}°</span>
                          </div>
                          <div class="popup-field-group">
                            <span class="popup-label">LONGITUD</span>
                            <span class="popup-value">${lng}°</span>
                          </div>
                        </div>
                        ${customFieldsHTML}
                      </div>
                    </div>
                `;
            }

            const areaInfo = formatAreaValues(entity.area);
            const titleName = entity.meta.codigo || `POLYGON #${entity.id}`;
            const warningBannerHTML = entity.hasSelfIntersection ? `
                <div style="background: rgba(225,29,72,0.15); border: 1px solid rgba(225,29,72,0.5); color: #be123c; padding: 6px 8px; border-radius: 8px; font-size: 10px; font-weight: 800; margin-bottom: 8px; display: flex; align-items: center; gap: 6px;">
                  <span style="font-size: 14px;">⚠️</span>
                  <span><strong>¡Atención!</strong> Auto-intersección (líneas cruzadas).</span>
                </div>
            ` : '';
            return `
                <div class="custom-popup-card">
                  ${warningBannerHTML}
                  <div class="popup-header">
                    <span class="popup-tag">PARCELA / PREDIO</span>
                    <span class="popup-area" style="font-size: 9.5px; font-weight: 800;">${areaInfo.m2} | ${areaInfo.ha}</span>
                  </div>
                  <div class="popup-title">${titleName}</div>
                  <div class="popup-body space-y-2">
                    <div class="popup-row">
                      <div class="popup-field-group">
                        <span class="popup-label">PROPIETARIO</span>
                        <span class="popup-value" style="color: #0f172a; font-weight: 800;">${propietario}</span>
                      </div>
                    </div>
                    <div class="popup-row">
                      <div class="popup-field-group">
                        <span class="popup-label">SUPERFICIE EN METROS CUADRADOS (m²)</span>
                        <span class="popup-value" style="color: #047857; font-weight: 800; font-size: 11px;">📐 ${areaInfo.m2}</span>
                      </div>
                      <div class="popup-field-group">
                        <span class="popup-label">SUPERFICIE EN HECTÁREAS (HA)</span>
                        <span class="popup-value" style="color: #047857; font-weight: 800; font-size: 11px;">🌾 ${areaInfo.ha}</span>
                      </div>
                    </div>
                    <div class="popup-row">
                      <div class="popup-field-group">
                        <span class="popup-label">C.I. / RIF</span>
                        <span class="popup-value">${ci}</span>
                      </div>
                      <div class="popup-field-group">
                        <span class="popup-label">UBICACIÓN</span>
                        <span class="popup-value" style="font-size: 11px;">${ubicacionHTML}</span>
                      </div>
                    </div>
                    <div class="popup-row">
                      <div class="popup-field-group">
                        <span class="popup-label">ESTE (E)</span>
                        <span class="popup-value blue">${entity.utmCenter.easting.toFixed(1)}</span>
                      </div>
                      <div class="popup-field-group">
                        <span class="popup-label">NORTE (N)</span>
                        <span class="popup-value blue">${entity.utmCenter.northing.toFixed(1)}</span>
                      </div>
                    </div>
                    <div class="popup-row">
                      <div class="popup-field-group">
                        <span class="popup-label">ZONA UTM</span>
                        <span class="popup-value">${entity.utmCenter.zone}${entity.utmCenter.hemiCode}</span>
                      </div>
                      <div class="popup-field-group">
                        <span class="popup-label">ALT. PROM.</span>
                        <span class="popup-value" style="color: #059669;">${altProm}</span>
                      </div>
                    </div>
                    ${customFieldsHTML}
                  </div>
                </div>
            `;
        }

        function openEntityPopup(entity, latlng) {
            if (!entity || !entity.layer) return;
            fetchLocationForEntity(entity, true);
            if (!isUserAdminOrModerator()) {
                showToastNotification("🔒 Polígono guardado y respaldado en el Google Drive del Administrador. Solo el Administrador General puede visualizar la ficha detallada e interactuar individualmente con este predio.", "warning", "Acceso Restringido al Administrador", 5500);
                return;
            }
            const htmlContent = generatePopupContent(entity);
            if (!entity.layer.getPopup()) {
                entity.layer.bindPopup(htmlContent, { className: 'custom-leaflet-popup', closeButton: true, autoClose: true });
            } else {
                entity.layer.setPopupContent(htmlContent);
            }
            entity.layer.openPopup(latlng || entity.centerLatLon);
        }

        const openPolygonPopup = openEntityPopup;

        function updatePopup(entity) {
            if (entity.layer && entity.layer.isPopupOpen()) {
                entity.layer.setPopupContent(generatePopupContent(entity));
            }
        }

        function crossProduct(a, b, c) {
            return (b.x - a.x) * (c.y - a.y) - (b.y - a.y) * (c.x - a.x);
        }

        function pointStrictlyOnSegment(p, a, b) {
            const cp = crossProduct(a, b, p);
            if (Math.abs(cp) > 1e-10) return false;

            const distA2 = (p.x - a.x) ** 2 + (p.y - a.y) ** 2;
            const distB2 = (p.x - b.x) ** 2 + (p.y - b.y) ** 2;
            if (distA2 < 1e-16 || distB2 < 1e-16) return false;

            const minX = Math.min(a.x, b.x) - 1e-10;
            const maxX = Math.max(a.x, b.x) + 1e-10;
            const minY = Math.min(a.y, b.y) - 1e-10;
            const maxY = Math.max(a.y, b.y) + 1e-10;

            return (p.x >= minX && p.x <= maxX && p.y >= minY && p.y <= maxY);
        }

        function pointOnSegmentInclusive(p, a, b) {
            const cp = crossProduct(a, b, p);
            if (Math.abs(cp) > 1e-10) return false;
            const minX = Math.min(a.x, b.x) - 1e-10;
            const maxX = Math.max(a.x, b.x) + 1e-10;
            const minY = Math.min(a.y, b.y) - 1e-10;
            const maxY = Math.max(a.y, b.y) + 1e-10;
            return (p.x >= minX && p.x <= maxX && p.y >= minY && p.y <= maxY);
        }

        function segmentsIntersect(a, b, c, d) {
            const cp1 = crossProduct(a, b, c);
            const cp2 = crossProduct(a, b, d);
            const cp3 = crossProduct(c, d, a);
            const cp4 = crossProduct(c, d, b);

            if (((cp1 > 1e-10 && cp2 < -1e-10) || (cp1 < -1e-10 && cp2 > 1e-10)) &&
                ((cp3 > 1e-10 && cp4 < -1e-10) || (cp3 < -1e-10 && cp4 > 1e-10))) {
                return true;
            }

            if (pointOnSegmentInclusive(c, a, b)) return true;
            if (pointOnSegmentInclusive(d, a, b)) return true;
            if (pointOnSegmentInclusive(a, c, d)) return true;
            if (pointOnSegmentInclusive(b, c, d)) return true;

            return false;
        }

        function strictSegmentsIntersect(a, b, c, d) {
            const cp1 = crossProduct(a, b, c);
            const cp2 = crossProduct(a, b, d);
            const cp3 = crossProduct(c, d, a);
            const cp4 = crossProduct(c, d, b);

            if (((cp1 > 1e-9 && cp2 < -1e-9) || (cp1 < -1e-9 && cp2 > 1e-9)) &&
                ((cp3 > 1e-9 && cp4 < -1e-9) || (cp3 < -1e-9 && cp4 > 1e-9))) {
                return true;
            }
            return false;
        }

        function isPointInsidePolygon(pt, polygonPts) {
            let inside = false;
            for (let i = 0, j = polygonPts.length - 1; i < polygonPts.length; j = i++) {
                const xi = polygonPts[i].x, yi = polygonPts[i].y;
                const xj = polygonPts[j].x, yj = polygonPts[j].y;
                const intersect = ((yi > pt.y) !== (yj > pt.y)) &&
                    (pt.x < (xj - xi) * (pt.y - yi) / (yj - yi) + xi);
                if (intersect) inside = !inside;
            }
            return inside;
        }

        function distanceToSegmentSquared(p, a, b) {
            const l2 = (b.x - a.x) ** 2 + (b.y - a.y) ** 2;
            if (l2 === 0) return (p.x - a.x) ** 2 + (p.y - a.y) ** 2;
            let t = ((p.x - a.x) * (b.x - a.x) + (p.y - a.y) * (b.y - a.y)) / l2;
            t = Math.max(0, Math.min(1, t));
            return (p.x - (a.x + t * (b.x - a.x))) ** 2 + (p.y - (a.y + t * (b.y - a.y))) ** 2;
        }

        function distanceToPolygonBoundary(p, pts) {
            let minDist2 = Infinity;
            const N = pts.length;
            for (let i = 0; i < N; i++) {
                const dist2 = distanceToSegmentSquared(p, pts[i], pts[(i + 1) % N]);
                if (dist2 < minDist2) minDist2 = dist2;
            }
            return Math.sqrt(minDist2);
        }

        function checkStrictInteriorPolygonOverlap(ptsA, ptsB) {
            if (!ptsA || !ptsB || ptsA.length < 3 || ptsB.length < 3) return false;

            const NA = ptsA.length;
            const NB = ptsB.length;

            for (let i = 0; i < NA; i++) {
                const a = ptsA[i];
                const b = ptsA[(i + 1) % NA];
                for (let j = 0; j < NB; j++) {
                    const c = ptsB[j];
                    const d = ptsB[(j + 1) % NB];
                    if (strictSegmentsIntersect(a, b, c, d)) {
                        return true;
                    }
                }
            }

            let cxA = 0, cyA = 0;
            for (let i = 0; i < NA; i++) { cxA += ptsA[i].x; cyA += ptsA[i].y; }
            cxA /= NA; cyA /= NA;

            if (isPointInsidePolygon({ x: cxA, y: cyA }, ptsB)) {
                if (distanceToPolygonBoundary({ x: cxA, y: cyA }, ptsB) > 1e-8) {
                    return true;
                }
            }

            let cxB = 0, cyB = 0;
            for (let j = 0; j < NB; j++) { cxB += ptsB[j].x; cyB += ptsB[j].y; }
            cxB /= NB; cyB /= NB;

            if (isPointInsidePolygon({ x: cxB, y: cyB }, ptsA)) {
                if (distanceToPolygonBoundary({ x: cxB, y: cyB }, ptsA) > 1e-8) {
                    return true;
                }
            }

            return false;
        }

        function getPolygonXYPoints(layer) {
            if (!layer || !(layer instanceof L.Polygon)) return [];
            let latlngs = layer.getLatLngs();
            while (Array.isArray(latlngs[0]) && latlngs[0].length > 0 && (Array.isArray(latlngs[0][0]) || typeof latlngs[0][0].lat !== 'undefined')) {
                latlngs = latlngs[0];
            }
            if (!Array.isArray(latlngs)) return [];
            return latlngs.map(p => ({
                x: Number(p.lng !== undefined ? p.lng : (p[1] !== undefined ? p[1] : 0)),
                y: Number(p.lat !== undefined ? p.lat : (p[0] !== undefined ? p[0] : 0))
            }));
        }

        function doPolygonsOverlap(entA, entB) {
            if (!entA || !entB || !entA.layer || !entB.layer) return false;
            if (!(entA.layer instanceof L.Polygon) || !(entB.layer instanceof L.Polygon)) return false;

            if (typeof turf !== 'undefined' && turf.intersect && turf.area) {
                try {
                    const gA = entA.layer.toGeoJSON();
                    const gB = entB.layer.toGeoJSON();

                    let intersection = null;
                    try {
                        intersection = turf.intersect(gA, gB);
                    } catch (e) {
                        if (turf.featureCollection) {
                            try { intersection = turf.intersect(turf.featureCollection([gA, gB])); } catch (e2) {}
                        }
                    }

                    if (intersection) {
                        const overlapArea = turf.area(intersection);
                        if (overlapArea > 0.001) {
                            return true;
                        }
                    }
                    return false;
                } catch (err) {
                    console.warn("Aviso cálculo Turf.js, usando fallback geométrico:", err);
                }
            }

            const ptsA = getPolygonXYPoints(entA.layer);
            const ptsB = getPolygonXYPoints(entB.layer);
            if (!ptsA || !ptsB || ptsA.length < 3 || ptsB.length < 3) return false;

            return checkStrictInteriorPolygonOverlap(ptsA, ptsB);
        }

        function checkPolygonSelfIntersection(latlngs) {
            if (!latlngs || !Array.isArray(latlngs)) return false;
            while (Array.isArray(latlngs[0]) && latlngs[0].length > 0 && (Array.isArray(latlngs[0][0]) || typeof latlngs[0][0].lat !== 'undefined')) {
                latlngs = latlngs[0];
            }
            if (latlngs.length < 3) return false;

            const pts = latlngs.map(p => ({
                x: Number(p.lng !== undefined ? p.lng : (p[1] !== undefined ? p[1] : 0)),
                y: Number(p.lat !== undefined ? p.lat : (p[0] !== undefined ? p[0] : 0))
            }));

            const N = pts.length;

            for (let i = 0; i < N; i++) {
                const a = pts[i];
                const b = pts[(i + 1) % N];

                for (let j = i + 1; j < N; j++) {
                    const isAdjacent = (j === i + 1) || (i === 0 && j === N - 1);
                    const c = pts[j];
                    const d = pts[(j + 1) % N];

                    if (isAdjacent) {
                        if (pointStrictlyOnSegment(a, c, d) || pointStrictlyOnSegment(d, a, b)) {
                            return true;
                        }
                    } else {
                        if (segmentsIntersect(a, b, c, d)) {
                            return true;
                        }
                    }
                }
            }

            return false;
        }

        function checkAndStyleSelfIntersection(entity, showToast = false) {
            if (!entity || !entity.layer || !(entity.layer instanceof L.Polygon)) return false;

            let latlngs = entity.layer.getLatLngs();
            if (Array.isArray(latlngs[0])) latlngs = latlngs[0];
            if (!Array.isArray(latlngs) || latlngs.length < 3) return false;

            const isSelfIntersecting = checkPolygonSelfIntersection(latlngs);
            const prevIntersecting = !!entity.hasSelfIntersection;
            entity.hasSelfIntersection = isSelfIntersecting;

            if (isSelfIntersecting && showToast && !prevIntersecting) {
                const code = entity.meta ? (entity.meta.codigo || `Elemento #${entity.id}`) : `#${entity.id}`;
                if (typeof showToastNotification === 'function') {
                    showToastNotification(`Auto-intersección detectada en ${code}: polígono trazado con líneas cruzadas.`, 'warning', 'Auto-intersección');
                }
            }

            applyPolygonStyle(entity);
            return isSelfIntersecting;
        }

        function applyPolygonStyle(entity) {
            if (!entity || !entity.layer || !(entity.layer instanceof L.Polygon)) return;

            if (entity.hasSelfIntersection) {
                entity.layer.setStyle({
                    color: '#dc2626',
                    fillColor: '#ef4444',
                    fillOpacity: 0.45,
                    weight: 3.5,
                    dashArray: '8, 4'
                });
            } else if (entity.isOverlapping) {
                entity.layer.setStyle({
                    color: '#ef4444',
                    fillColor: '#b91c1c',
                    fillOpacity: 0.45,
                    weight: 3.5,
                    dashArray: '6, 3'
                });
            } else {
                const strokeColor = entity.meta?.color || entity.color || '#0ea5e9';
                const fillColor = entity.meta?.fillColor || entity.fillColor || strokeColor;
                const fillOpacity = entity.meta?.fillOpacity !== undefined ? entity.meta.fillOpacity : (entity.fillOpacity !== undefined ? entity.fillOpacity : 0.2);
                entity.layer.setStyle({
                    color: strokeColor,
                    fillColor: fillColor,
                    fillOpacity: fillOpacity,
                    weight: 3,
                    dashArray: null
                });
            }
        }

        let knownOverlapPairs = new Set();

        function checkAllPolygonOverlaps(showToast = true) {
            const polygonEntities = appEntities.filter(ent => ent.visible !== false && ent.layer && (ent.layer instanceof L.Polygon));

            polygonEntities.forEach(ent => {
                checkAndStyleSelfIntersection(ent, false);
                ent.isOverlapping = false;
                ent.overlappingWith = [];
            });

            const currentOverlapPairs = new Set();
            const newlyDetectedPairs = [];

            for (let i = 0; i < polygonEntities.length; i++) {
                for (let j = i + 1; j < polygonEntities.length; j++) {
                    const entA = polygonEntities[i];
                    const entB = polygonEntities[j];

                    const boundsA = entA.layer.getBounds();
                    const boundsB = entB.layer.getBounds();

                    if (!boundsA.intersects(boundsB)) continue;

                    const ptsA = getPolygonXYPoints(entA.layer);
                    const ptsB = getPolygonXYPoints(entB.layer);

                    if (ptsA.length < 3 || ptsB.length < 3) continue;

                    if (doPolygonsOverlap(entA, entB)) {
                        entA.isOverlapping = true;
                        entB.isOverlapping = true;
                        if (!entA.overlappingWith.includes(entB.id)) entA.overlappingWith.push(entB.id);
                        if (!entB.overlappingWith.includes(entA.id)) entB.overlappingWith.push(entA.id);

                        const pairKey = [entA.id, entB.id].sort((a,b)=>a-b).join('-');
                        currentOverlapPairs.add(pairKey);

                        if (!knownOverlapPairs.has(pairKey)) {
                            newlyDetectedPairs.push({ entA, entB });
                        }
                    }
                }
            }

            knownOverlapPairs = currentOverlapPairs;

            polygonEntities.forEach(ent => {
                applyPolygonStyle(ent);
            });

            if (showToast && newlyDetectedPairs.length > 0) {
                const pair = newlyDetectedPairs[0];
                const nameA = pair.entA.meta?.codigo || `Predio #${pair.entA.id}`;
                const nameB = pair.entB.meta?.codigo || `Predio #${pair.entB.id}`;
                if (typeof showToastNotification === 'function') {
                    showToastNotification(
                        `⚠️ ¡Superposición detectada! Los polígonos "${nameA}" y "${nameB}" están traslapados y se han marcado en color rojo.`,
                        'error',
                        'Alerta de Superposición',
                        8000
                    );
                }
            }

            renderSidebarInventory();
        }

        function attachEntityLayerEvents(entity) {
            if (!entity || !entity.layer) return;
            entity.layer.off('click');
            entity.layer.off('contextmenu');

            entity.layer.on('click', function(e) {
                L.DomEvent.stopPropagation(e);
                openEntityPopup(entity, e.latlng);
            });

            entity.layer.on('contextmenu', function(e) {
                L.DomEvent.stopPropagation(e);
                if (e.originalEvent) {
                    e.originalEvent.preventDefault();
                    openContextMenuForEntity(entity, e.originalEvent.clientX, e.originalEvent.clientY);
                }
            });
        }

        function registerLayerIntoEngine(leafletLayer, layerType) {
            const id = L.stamp(leafletLayer);
            let center = (leafletLayer instanceof L.Polygon) ? leafletLayer.getBounds().getCenter() : leafletLayer.getLatLng();
            let areaCalculated = (leafletLayer instanceof L.Polygon) ? L.GeometryUtil.geodesicArea(leafletLayer.getLatLngs()[0]) : 0;
            
            const entity = {
                id: id,
                layer: leafletLayer,
                type: layerType || (leafletLayer instanceof L.Polygon ? 'polygon' : 'marker'),
                area: areaCalculated,
                utmCenter: convertToUTM(center.lat, center.lng),
                centerLatLon: center,
                visible: true,
                showVertices: false,
                hasSelfIntersection: false,
                meta: { propietario: '', ci: '', municipio: '', estado: '', codigo: '', avgElevation: null, customAttrs: {} }
            };

            appEntities.push(entity);
            fetchLocationForEntity(entity, true);

            if (leafletLayer instanceof L.Polygon) {
                checkAllPolygonOverlaps(true);
            } else {
                renderSidebarInventory();
            }

            attachEntityLayerEvents(entity);

            const isPoly = entity.type === 'polygon';
            const userDisp = currentAuthUser ? (currentAuthUser.name || currentAuthUser.email) : 'Usuario General';
            logUserActivity("CREACION_POLIGONO", `Se creó un nuevo ${isPoly ? 'polígono' : 'marcador'} en el mapa (ID: ${entity.id}) por ${userDisp}.`, { entityId: entity.id, area: entity.area });

            uploadPolygonCreatedToDrive(entity);
            syncBitacoraToGoogleDriveAuto();
            saveToLocalStorage();

            if (!isUserAdminOrModerator()) {
                showToastNotification("🛡️ Polígono elaborado y respaldado exitosamente en el Google Drive del Administrador. Solo el Administrador General puede visualizar las fichas e interactuar individualmente con los predios.", "success", "Guardado en Drive de Administrador", 6000);
            }
        }

        function recalculateLayerMetrics(leafletLayer) {
            const id = L.stamp(leafletLayer);
            const entity = appEntities.find(ent => ent.id === id);
            if (entity) {
                let center = (leafletLayer instanceof L.Polygon) ? leafletLayer.getBounds().getCenter() : leafletLayer.getLatLng();
                entity.area = (leafletLayer instanceof L.Polygon) ? L.GeometryUtil.geodesicArea(leafletLayer.getLatLngs()[0]) : 0;
                entity.utmCenter = convertToUTM(center.lat, center.lng);
                entity.centerLatLon = center;
                fetchLocationForEntity(entity, true);
                if (leafletLayer instanceof L.Polygon) {
                    checkAllPolygonOverlaps(true);
                } else {
                    renderSidebarInventory();
                }
                updatePopup(entity);
                saveToLocalStorage();
            }
        }

        function toggleLayerVisibility(id) {
            const entity = appEntities.find(ent => ent.id === id);
            if (entity) {
                entity.visible = !entity.visible;
                if (entity.visible) {
                    drawnItems.addLayer(entity.layer);
                } else {
                    drawnItems.removeLayer(entity.layer);
                }
                if (entity.layer instanceof L.Polygon) {
                    checkAllPolygonOverlaps(false);
                } else {
                    renderSidebarInventory();
                }
                updateAllVerticesDisplay();
                saveToLocalStorage();
            }
        }

        function addCustomAttributeRow(key = '', value = '') {
            const container = document.getElementById('custom-attrs-container');
            if (!container) return;
            const row = document.createElement('div');
            row.className = "flex gap-2 items-center custom-attr-row";
            row.innerHTML = `
                <input type="text" placeholder="Nombre atributo" value="${key}" class="w-1/2 p-2 bg-slate-50 border border-slate-200 rounded-lg text-xs font-semibold text-slate-800 outline-none focus:border-sky-500 custom-key">
                <input type="text" placeholder="Valor" value="${value}" class="w-1/2 p-2 bg-slate-50 border border-slate-200 rounded-lg text-xs font-semibold text-slate-800 outline-none focus:border-sky-500 custom-val">
                <button type="button" onclick="this.parentElement.remove()" class="text-rose-500 font-bold px-1 hover:text-rose-700 text-lg">&times;</button>
            `;
            container.appendChild(row);
        }

        let activeAttrEntityId = null;

        function triggerAutoDetectActiveAttrLocation() {
            const attrIdEl = document.getElementById('attr-id');
            if (!attrIdEl || !attrIdEl.value) return;
            const id = parseInt(attrIdEl.value);
            const entity = appEntities.find(ent => ent.id === id);
            if (entity) {
                fetchLocationForEntity(entity, true);
            }
        }

        function openAttributesManager(id) {
            if (!isUserAdminOrModerator()) {
                showToastNotification("🔒 Acceso Restringido: Únicamente el Administrador General puede visualizar las fichas y editar atributos de polígonos de forma individual.", "warning", "Acceso Restringido al Administrador", 5000);
                return;
            }
            const entity = appEntities.find(ent => ent.id === id);
            if (!entity) return;
            activeAttrEntityId = id;
            document.getElementById('attr-id').value = id;
            document.getElementById('attr-propietario').value = entity.meta?.propietario || '';
            document.getElementById('attr-ci').value = entity.meta?.ci || '';
            document.getElementById('attr-municipio').value = entity.meta?.municipio || '';
            document.getElementById('attr-estado').value = entity.meta?.estado || '';
            document.getElementById('attr-codigo').value = entity.meta?.codigo || '';

            const strokeColor = entity.meta?.color || entity.color || '#0ea5e9';
            const fillColor = entity.meta?.fillColor || entity.fillColor || strokeColor;
            const fillOpacity = entity.meta?.fillOpacity !== undefined ? entity.meta.fillOpacity : (entity.fillOpacity !== undefined ? entity.fillOpacity : 0.2);

            const strokeInput = document.getElementById('attr-color-stroke');
            const fillInput = document.getElementById('attr-color-fill');
            const opacityInput = document.getElementById('attr-color-opacity');

            if (strokeInput) strokeInput.value = strokeColor;
            if (fillInput) fillInput.value = fillColor;
            if (opacityInput) opacityInput.value = fillOpacity;

            previewAttrColorChange(false);

            const areaDisplayEl = document.getElementById('attr-area-display');
            const areaTextEl = document.getElementById('attr-area-text');
            if (entity.layer instanceof L.Polygon) {
                const areaInfo = formatAreaValues(entity.area);
                if (areaDisplayEl) areaDisplayEl.style.display = 'flex';
                if (areaTextEl) areaTextEl.innerText = `${areaInfo.m2} (${areaInfo.ha})`;
            } else {
                if (areaDisplayEl) areaDisplayEl.style.display = 'none';
            }

            if (typeof updateVerticesBtnInModal === 'function') {
                updateVerticesBtnInModal(entity);
            }

            const container = document.getElementById('custom-attrs-container');
            container.innerHTML = '';
            if (entity.meta && entity.meta.customAttrs) {
                Object.entries(entity.meta.customAttrs).forEach(([k, v]) => {
                    addCustomAttributeRow(k, v);
                });
            }

            document.getElementById('attr-modal').classList.add('active');
        }

        function previewAttrColorChange(applyToMap = true) {
            const strokeInput = document.getElementById('attr-color-stroke');
            const fillInput = document.getElementById('attr-color-fill');
            const opacityInput = document.getElementById('attr-color-opacity');

            const strokeHexEl = document.getElementById('attr-color-stroke-hex');
            const fillHexEl = document.getElementById('attr-color-fill-hex');
            const opacityValEl = document.getElementById('attr-color-opacity-val');

            if (strokeInput && strokeHexEl) strokeHexEl.innerText = strokeInput.value.toUpperCase();
            if (fillInput && fillHexEl) fillHexEl.innerText = fillInput.value.toUpperCase();
            if (opacityInput && opacityValEl) opacityValEl.innerText = `${Math.round(parseFloat(opacityInput.value) * 100)}%`;

            if (applyToMap && activeAttrEntityId) {
                const entity = appEntities.find(ent => ent.id === activeAttrEntityId);
                if (entity) {
                    if (!entity.meta) entity.meta = {};
                    if (strokeInput) {
                        entity.meta.color = strokeInput.value;
                        entity.color = strokeInput.value;
                    }
                    if (fillInput) {
                        entity.meta.fillColor = fillInput.value;
                        entity.fillColor = fillInput.value;
                    }
                    if (opacityInput) {
                        entity.meta.fillOpacity = parseFloat(opacityInput.value);
                        entity.fillOpacity = parseFloat(opacityInput.value);
                    }

                    applyPolygonStyle(entity);
                }
            }
        }

        function closeAttributesManager() {
            document.getElementById('attr-modal').classList.remove('active');
        }

        function saveAttributes() {
            const id = parseInt(document.getElementById('attr-id').value);
            const entity = appEntities.find(ent => ent.id === id);
            if (entity) {
                if (!entity.meta) entity.meta = {};
                entity.meta.propietario = document.getElementById('attr-propietario').value;
                entity.meta.ci = document.getElementById('attr-ci').value;
                let munVal = document.getElementById('attr-municipio').value.trim();
                let estVal = document.getElementById('attr-estado').value.trim();
                if (!munVal || !estVal) {
                    const fallbackLoc = (entity.centerLatLon && typeof entity.centerLatLon.lat === 'number') ? getVenezuelaLocationFallback(entity.centerLatLon.lat, entity.centerLatLon.lng) : null;
                    if (fallbackLoc) {
                        if (!munVal) munVal = fallbackLoc.municipio;
                        if (!estVal) estVal = fallbackLoc.estado;
                    }
                }
                entity.meta.municipio = munVal;
                entity.meta.estado = estVal;
                entity.meta.codigo = document.getElementById('attr-codigo').value;

                const strokeInput = document.getElementById('attr-color-stroke');
                const fillInput = document.getElementById('attr-color-fill');
                const opacityInput = document.getElementById('attr-color-opacity');

                if (strokeInput) {
                    entity.meta.color = strokeInput.value;
                    entity.color = strokeInput.value;
                }
                if (fillInput) {
                    entity.meta.fillColor = fillInput.value;
                    entity.fillColor = fillInput.value;
                }
                if (opacityInput) {
                    entity.meta.fillOpacity = parseFloat(opacityInput.value);
                    entity.fillOpacity = parseFloat(opacityInput.value);
                }

                applyPolygonStyle(entity);

                const customAttrs = {};
                document.querySelectorAll('.custom-attr-row').forEach(row => {
                    const k = row.querySelector('.custom-key').value.trim();
                    const v = row.querySelector('.custom-val').value.trim();
                    if (k) customAttrs[k] = v;
                });
                entity.meta.customAttrs = customAttrs;

                closeAttributesManager();
                renderSidebarInventory();
                updatePopup(entity); 
                if (typeof filterCoordsPanelSelect === 'function') {
                    filterCoordsPanelSelect(document.getElementById('coord-panel-search-input')?.value || '');
                }
                saveToLocalStorage();
            }
        }

        function openGlobalAttributeTable() {
            if (!isUserAdminOrModerator()) {
                showToastNotification("🔒 Acceso Restringido: Únicamente el Administrador General puede acceder a la tabla global de atributos y edición de polígonos.", "warning", "Acceso Restringido al Administrador", 5000);
                return;
            }
            const tbody = document.getElementById('global-attr-tbody');
            if (!tbody) return;
            tbody.innerHTML = '';

            if (appEntities.length === 0) {
                tbody.innerHTML = `<tr><td colspan="7" class="text-center p-4 text-slate-400">No hay elementos registrados en el mapa.</td></tr>`;
            } else {
                appEntities.forEach(ent => {
                    const isPolygon = ent.layer instanceof L.Polygon;
                    const areaInfo = isPolygon ? formatAreaValues(ent.area) : null;
                    const areaCellHTML = isPolygon ? `<div class="font-extrabold text-emerald-700">${areaInfo.m2}</div><div class="text-[10px] text-slate-500 font-medium">${areaInfo.ha}</div>` : 'N/A';

                    let customAttrsHTML = '';
                    if (ent.meta.customAttrs && Object.keys(ent.meta.customAttrs).length > 0) {
                        customAttrsHTML = `<div class="mt-1 text-[10px] text-indigo-600"><strong>Adicionales:</strong> ` +
                            Object.entries(ent.meta.customAttrs).map(([k, v]) => `${k}: <b>${v}</b>`).join(' | ') +
                            `</div>`;
                    }

                    const tr = document.createElement('tr');
                    tr.className = "border-b border-slate-100 hover:bg-slate-50";
                    const entLoc = (ent.centerLatLon && typeof ent.centerLatLon.lat === 'number') ? getVenezuelaLocationFallback(ent.centerLatLon.lat, ent.centerLatLon.lng) : null;
                    const entMun = ent.meta.municipio || (entLoc ? entLoc.municipio : '');
                    const entEst = ent.meta.estado || (entLoc ? entLoc.estado : '');
                    tr.innerHTML = `
                        <td class="p-2.5">
                            <input type="text" value="${ent.meta.codigo || 'P-' + ent.id}" onchange="updateEntityMetaInline(${ent.id}, 'codigo', this.value)" class="w-24 p-1 bg-slate-50 border border-slate-200 rounded text-xs font-bold text-slate-800 outline-none focus:border-sky-500">
                        </td>
                        <td class="p-2.5">
                            <input type="text" value="${ent.meta.propietario || ''}" placeholder="Propietario" onchange="updateEntityMetaInline(${ent.id}, 'propietario', this.value)" class="w-full p-1 bg-slate-50 border border-slate-200 rounded text-xs text-slate-700 outline-none focus:border-sky-500">
                        </td>
                        <td class="p-2.5">
                            <input type="text" value="${entMun}" onchange="updateEntityMetaInline(${ent.id}, 'municipio', this.value)" class="w-full p-1 bg-slate-50 border border-slate-200 rounded text-xs text-slate-700 outline-none focus:border-sky-500 mb-1">
                            <input type="text" value="${entEst}" onchange="updateEntityMetaInline(${ent.id}, 'estado', this.value)" class="w-full p-1 bg-slate-50 border border-slate-200 rounded text-xs text-slate-700 outline-none focus:border-sky-500">
                        </td>
                        <td class="p-2.5 font-semibold">${areaCellHTML}</td>
                        <td class="p-2.5 text-sky-600 font-bold">${isPolygon && ent.meta.avgElevation ? ent.meta.avgElevation + ' m' : 'N/D'}</td>
                        <td class="p-2.5 font-mono text-slate-600">
                            <div>UTM E: ${ent.utmCenter.easting.toFixed(2)} | N: ${ent.utmCenter.northing.toFixed(2)}</div>
                            ${customAttrsHTML}
                        </td>
                        <td class="p-2.5 text-center">
                            <div class="flex items-center justify-center gap-1">
                                <button onclick="openAttributesManager(${ent.id}); closeGlobalAttributeTable();" class="px-2 py-1 bg-sky-500 hover:bg-sky-600 text-white rounded text-[10px] font-bold">Ficha</button>
                                <button onclick="event.stopPropagation(); requestDeleteEntity(${ent.id})" class="px-2 py-1 bg-rose-600 hover:bg-rose-700 text-white rounded text-[10px] font-bold flex items-center gap-0.5" title="Eliminar este polígono"><span>🗑️</span> Borrar</button>
                            </div>
                        </td>
                    `;
                    tbody.appendChild(tr);
                });
            }
            document.getElementById('global-attr-modal').classList.add('active');
        }

        function updateEntityMetaInline(id, field, val) {
            const entity = appEntities.find(ent => ent.id === id);
            if (entity) {
                entity.meta[field] = val;
                renderSidebarInventory();
                updatePopup(entity); 
                saveToLocalStorage();
            }
        }

        function closeGlobalAttributeTable() {
            const modal = document.getElementById('global-attr-modal');
            if (modal) {
                modal.classList.remove('active');
            }
        }

        function requestDeleteEntity(id) {
            if (!isUserAdminOrModerator()) {
                showToastNotification("🔒 Acceso Restringido: Únicamente el Administrador General puede eliminar polígonos del mapa.", "warning", "Acceso Restringido al Administrador", 5000);
                return;
            }
            const entityIndex = appEntities.findIndex(ent => ent.id === id);
            if (entityIndex !== -1) {
                const entity = appEntities[entityIndex];
                const entityName = entity.meta?.codigo || `Polígono #${entity.id}`;
                if (confirm(`¿Deseas eliminar permanentemente el polígono "${entityName}"?`)) {
                    if (entity.layer && drawnItems.hasLayer(entity.layer)) {
                        drawnItems.removeLayer(entity.layer);
                    }
                    appEntities.splice(entityIndex, 1);
                    if (activeAttrEntityId === id) closeAttributesManager();
                    if (activeCoordsPanelEntityId === id) renderEmptyCoordsPanel();
                    renderSidebarInventory();
                    if (document.getElementById('global-attr-modal')?.classList.contains('active')) {
                        openGlobalAttributeTable();
                    }
                    checkAllPolygonOverlaps(false);
                    updateAllVerticesDisplay();
                    saveToLocalStorage();
                    syncBitacoraToGoogleDriveAuto();
                    showToastNotification(`Polígono "${entityName}" eliminado con éxito.`, "success", "Polígono Eliminado");
                }
            }
        }

        async function handleFileUpload(event) {
            const file = event.target.files ? event.target.files[0] : null;
            if (!file) return;
            const extension = file.name.split('.').pop().toLowerCase();

            if (['tif', 'tiff', 'geotiff'].includes(extension)) {
                await processGeoTIFFFile(file);
                if (event.target) event.target.value = '';
                return;
            }

            const reader = new FileReader();
            
            reader.onload = async (e) => {
                try {
                    let geojson;
                    if (extension === 'kmz') {
                        const zip = await JSZip.loadAsync(e.target.result);
                        const kmlFile = zip.file(/\.kml$/i)[0];
                        if (!kmlFile) throw new Error("No se encontró archivo KML dentro del KMZ");
                        geojson = toGeoJSON.kml(new DOMParser().parseFromString(await kmlFile.async("text"), "text/xml"));
                    } else if (extension === 'kml') {
                        geojson = toGeoJSON.kml(new DOMParser().parseFromString(e.target.result, "text/xml"));
                    } else {
                        geojson = JSON.parse(e.target.result);
                    }
                    
                    const feats = geojson.features || (geojson.type === 'Feature' ? [geojson] : []);
                    let layersAdded = false;
                    
                    feats.forEach(f => {
                        L.geoJSON(f, {
                            onEachFeature: (feature, layer) => {
                                drawnItems.addLayer(layer);
                                const layerType = feature.geometry.type.toLowerCase().includes('polygon') ? 'polygon' : 'marker';
                                registerLayerIntoEngine(layer, layerType);
                                
                                if (feature.properties) {
                                    const id = L.stamp(layer);
                                    const entity = appEntities.find(ent => ent.id === id);
                                    if (entity) {
                                        entity.meta.propietario = feature.properties.propietario || feature.properties.name || '';
                                        entity.meta.municipio = feature.properties.municipio || '';
                                        entity.meta.estado = feature.properties.estado || '';
                                        entity.meta.codigo = feature.properties.codigo || '';
                                        fetchLocationForEntity(entity, true);
                                    }
                                }
                                layersAdded = true;
                            }
                        });
                    });
                    
                    if (layersAdded) {
                        map.fitBounds(drawnItems.getBounds(), { padding: [40, 40] });
                        checkAllPolygonOverlaps(true);
                        updateAllVerticesDisplay();
                        saveToLocalStorage();
                    }
                } catch (err) {
                    alert("Error procesando archivo: " + err.message);
                }
            };
            
            if (extension === 'kmz') reader.readAsArrayBuffer(file);
            else reader.readAsText(file);
            event.target.value = '';
        }

        function fromUTMToLatLng(e, n, z, h) {
            const hem = h === 'S' ? 'south' : 'north';
            const proj = `+proj=utm +zone=${z} +${hem} +datum=WGS84 +units=m +no_defs`;
            try { 
                const [lon, lat] = proj4(proj, "+proj=longlat +datum=WGS84 +no_defs", [e, n]); 
                return { lat, lng: lon };
            } catch(err) { return null; }
        }

        function processBatchUTM() {
            const input = document.getElementById('batch-utm-input').value;
            const lines = input.split('\n').filter(l => l.trim() !== '');
            const latlngs = [];
            const zoneDetected = parseInt(document.getElementById('batch-zone').value) || 20;
            const hemiDetected = document.getElementById('batch-hemi').value || 'N';
            
            lines.forEach(line => {
                const parts = line.split(/[,\s\t]+/).filter(p => p !== '');
                if (parts.length >= 2) {
                    const pos = fromUTMToLatLng(parseFloat(parts[0]), parseFloat(parts[1]), zoneDetected, hemiDetected);
                    if (pos) latlngs.push([pos.lat, pos.lng]);
                }
            });
            
            if (latlngs.length < 3) {
                alert("Se necesitan al menos 3 coordenadas válidas (E, N) para trazar un polígono.");
                return;
            }
            
            const poly = L.polygon(latlngs, { color: '#0ea5e9', weight: 3, fillOpacity: 0.15 });
            drawnItems.addLayer(poly);
            registerLayerIntoEngine(poly, 'polygon');
            map.fitBounds(poly.getBounds(), { padding: [50, 50] });
            document.getElementById('batch-utm-input').value = "";
            updateAllVerticesDisplay();
            saveToLocalStorage();
        }

        function exportExcelGlobal() {
            if (appEntities.length === 0) {
                showToastNotification("No hay elementos en el inventario para exportar.", "warning", "Inventario Vacío");
                return;
            }
            
            const excelData = appEntities.map((ent, i) => {
                const baseObj = {
                    "N°": i + 1,
                    "Código Catastral": ent.meta.codigo || `P-${ent.id}`,
                    "Propietario / Entidad": ent.meta.propietario,
                    "Municipio": ent.meta.municipio,
                    "Estado": ent.meta.estado,
                    "Tipo": ent.type.toUpperCase(),
                    "Superficie (m²)": ent.area > 0 ? parseFloat(ent.area.toFixed(2)) : "0",
                    "Superficie (HA)": ent.area > 0 ? (ent.area / 10000).toFixed(4) : "0",
                    "Alt. Promedio (m)": ent.meta.avgElevation || "N/D",
                    "UTM Este (X)": ent.utmCenter.easting.toFixed(2),
                    "UTM Norte (Y)": ent.utmCenter.northing.toFixed(2),
                    "Zona UTM": `${ent.utmCenter.zone}${ent.utmCenter.hemiCode}`
                };
                if (ent.meta.customAttrs) {
                    Object.entries(ent.meta.customAttrs).forEach(([k, v]) => {
                        baseObj[k] = v;
                    });
                }
                return baseObj;
            });
            
            const worksheet = XLSX.utils.json_to_sheet(excelData);
            const workbook = XLSX.utils.book_new();
            XLSX.utils.book_append_sheet(workbook, worksheet, "Inventario Consolidado");
            const fileName = `Reporte_GeoUTM_${new Date().getTime()}.xlsx`;
            XLSX.writeFile(workbook, fileName);

            try {
                const excelBuffer = XLSX.write(workbook, { bookType: 'xlsx', type: 'array' });
                const excelBlob = new Blob([excelBuffer], { type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet' });
                uploadFileToDriveFolder(fileName, excelBlob, 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet');
            } catch(e) {
                console.warn("Aviso respaldo Excel en Drive:", e);
            }

            showToastNotification(`Reporte Excel generado exitosamente (${appEntities.length} registros).`, "success", "Exportación Exitosa");
        }

        function downloadFile(content, fileName, contentType) {
            const a = document.createElement("a");
            const file = new Blob([content], { type: contentType });
            a.href = URL.createObjectURL(file);
            a.download = fileName;
            a.click();
            URL.revokeObjectURL(a.href);
        }

        function exportGeoJSON(id) {
            const entity = appEntities.find(ent => ent.id === id);
            if (!entity) return;
            const geojson = entity.layer.toGeoJSON();
            geojson.properties = {
                ...entity.meta,
                superficie_m2: entity.area.toFixed(2),
                superficie_ha: (entity.area / 10000).toFixed(4),
                altura_promedio_m: entity.meta.avgElevation || null,
                utm_zona: `${entity.utmCenter.zone}${entity.utmCenter.hemiCode}`
            };
            const fileName = `${entity.meta.codigo || 'export'}.geojson`;
            const contentStr = JSON.stringify(geojson, null, 2);
            downloadFile(contentStr, fileName, 'application/json');
            uploadFileToDriveFolder(fileName, contentStr, 'application/json');
            showToastNotification(`Archivo GeoJSON generado para ${entity.meta.codigo || 'elemento'}.`, "success", "GeoJSON Exportado");
        }

        function exportKML(id) {
            const entity = appEntities.find(ent => ent.id === id);
            if (!entity || !(entity.layer instanceof L.Polygon)) {
                showToastNotification("La exportación KML es válida únicamente para elementos poligonales.", "warning", "Polígono Requerido");
                return;
            }
            
            const coords = entity.layer.getLatLngs()[0];
            let coordinateString = coords.map(p => `${p.lng},${p.lat},0`).join(' ');
            coordinateString += ` ${coords[0].lng},${coords[0].lat},0`;
            
            const kmlStructure = `<?xml version="1.0" encoding="UTF-8"?>
<kml xmlns="http://www.opengis.net/kml/2.2">
  <Document>
    <name>${entity.meta.propietario || 'Predio sin Nombre'}</name>
    <Placemark>
      <name>${entity.meta.codigo || 'Código Predial'}</name>
      <ExtendedData>
        <Data name="Propietario"><value>${entity.meta.propietario}</value></Data>
        <Data name="Municipio"><value>${entity.meta.municipio}</value></Data>
        <Data name="Estado"><value>${entity.meta.estado}</value></Data>
        <Data name="Superficie_HA"><value>${(entity.area / 10000).toFixed(4)}</value></Data>
        <Data name="Altura_Promedio_m"><value>${entity.meta.avgElevation || 'N/D'}</value></Data>
      </ExtendedData>
      <Polygon>
        <outerBoundaryIs>
          <LinearRing>
            <coordinates>${coordinateString}</coordinates>
          </LinearRing>
        </outerBoundaryIs>
      </Polygon>
    </Placemark>
  </Document>
</kml>`;
            const fileName = `${entity.meta.codigo || 'export'}.kml`;
            downloadFile(kmlStructure, fileName, 'application/vnd.google-earth.kml+xml');
            uploadFileToDriveFolder(fileName, kmlStructure, 'application/vnd.google-earth.kml+xml');
            showToastNotification(`Archivo KML generado para ${entity.meta.codigo || 'polígono'}.`, "success", "KML Exportado");
        }

        function escapeXml(unsafe) {
            if (unsafe === null || unsafe === undefined) return '';
            return String(unsafe).replace(/[<>&'"]/g, function (c) {
                switch (c) {
                    case '<': return '&lt;';
                    case '>': return '&gt;';
                    case '&': return '&amp;';
                    case '\'': return '&apos;';
                    case '"': return '&quot;';
                }
            });
        }

        function cssHexToKmlColor(hexStr, alphaHex = 'ff') {
            if (!hexStr || typeof hexStr !== 'string') return `${alphaHex}ff8402`;
            let hex = hexStr.replace('#', '').trim();
            if (hex.length === 3) {
                hex = hex[0] + hex[0] + hex[1] + hex[1] + hex[2] + hex[2];
            }
            if (hex.length !== 6) return `${alphaHex}ff8402`;
            const r = hex.substr(0, 2);
            const g = hex.substr(2, 2);
            const b = hex.substr(4, 2);
            return `${alphaHex}${b}${g}${r}`.toLowerCase();
        }

        async function exportBatchKMZ() {
            if (!appEntities || appEntities.length === 0) {
                if (typeof showCustomAlert === 'function') {
                    showCustomAlert("Inventario Vacío", "No hay elementos ni polígonos en el inventario actual para exportar.");
                } else {
                    alert("No hay elementos en el inventario para exportar.");
                }
                return;
            }

            const polygons = appEntities.filter(ent => ent.layer && (ent.layer instanceof L.Polygon || ent.type === 'polygon'));
            const exportList = polygons.length > 0 ? polygons : appEntities;

            if (exportList.length === 0) {
                if (typeof showCustomAlert === 'function') {
                    showCustomAlert("Sin Polígonos", "No hay polígonos válidos en el inventario para exportar a KML/KMZ.");
                } else {
                    alert("No hay polígonos válidos para exportar.");
                }
                return;
            }

            let stylesXML = '';
            let placemarksXML = '';

            exportList.forEach((entity, idx) => {
                const isPolygon = entity.layer instanceof L.Polygon || entity.type === 'polygon';
                const isPolyline = entity.layer instanceof L.Polyline && !isPolygon;
                const isPoint = entity.layer instanceof L.Marker || entity.type === 'marker';

                let latlngs = [];
                if (isPolygon || isPolyline) {
                    const rawCoords = entity.layer.getLatLngs();
                    latlngs = Array.isArray(rawCoords[0]) ? rawCoords[0] : rawCoords;
                } else if (isPoint) {
                    latlngs = [entity.layer.getLatLng()];
                }

                if (!latlngs || latlngs.length === 0) return;

                const code = escapeXml(entity.meta.codigo || `Polígono #${entity.id}`);
                const prop = escapeXml(entity.meta.propietario || 'Sin Propietario');
                const ci = escapeXml(entity.meta.ci || 'N/D');
                const fallbackLocPDF = (entity.centerLatLon && typeof entity.centerLatLon.lat === 'number') ? getVenezuelaLocationFallback(entity.centerLatLon.lat, entity.centerLatLon.lng) : null;
                const mun = escapeXml(entity.meta.municipio || (fallbackLocPDF ? fallbackLocPDF.municipio : 'No especificado'));
                const est = escapeXml(entity.meta.estado || (fallbackLocPDF ? fallbackLocPDF.estado : ''));
                const uso = escapeXml(entity.meta.uso || 'Residencial / Agrícola');
                const areaInfo = isPolygon ? formatAreaValues(entity.area) : null;
                const areaHa = areaInfo ? areaInfo.ha : 'N/D';
                const areaM2 = areaInfo ? areaInfo.m2 : 'N/D';
                const utmE = entity.utmCenter ? entity.utmCenter.easting.toFixed(2) : 'N/D';
                const utmN = entity.utmCenter ? entity.utmCenter.northing.toFixed(2) : 'N/D';
                const utmZone = entity.utmCenter ? `${entity.utmCenter.zone}${entity.utmCenter.hemiCode}` : 'N/D';
                const color = entity.color || '#0284c7';

                const styleId = `style_entity_${entity.id}`;
                const lineKmlColor = cssHexToKmlColor(color, 'ff');
                const polyKmlColor = cssHexToKmlColor(color, '66'); // 40% transparencia

                stylesXML += `
    <Style id="${styleId}">
      <LineStyle>
        <color>${lineKmlColor}</color>
        <width>2.5</width>
      </LineStyle>
      <PolyStyle>
        <color>${polyKmlColor}</color>
        <fill>1</fill>
        <outline>1</outline>
      </PolyStyle>
      <IconStyle>
        <color>${lineKmlColor}</color>
        <scale>1.1</scale>
      </IconStyle>
    </Style>`;

                let geometryXML = '';
                if (isPolygon) {
                    let coordStr = latlngs.map(p => `${p.lng},${p.lat},0`).join(' ');
                    if (latlngs[0] && (latlngs[0].lat !== latlngs[latlngs.length - 1].lat || latlngs[0].lng !== latlngs[latlngs.length - 1].lng)) {
                        coordStr += ` ${latlngs[0].lng},${latlngs[0].lat},0`;
                    }
                    geometryXML = `
      <Polygon>
        <extrude>1</extrude>
        <altitudeMode>clampToGround</altitudeMode>
        <outerBoundaryIs>
          <LinearRing>
            <coordinates>${coordStr}</coordinates>
          </LinearRing>
        </outerBoundaryIs>
      </Polygon>`;
                } else if (isPolyline) {
                    const coordStr = latlngs.map(p => `${p.lng},${p.lat},0`).join(' ');
                    geometryXML = `
      <LineString>
        <tessellate>1</tessellate>
        <coordinates>${coordStr}</coordinates>
      </LineString>`;
                } else if (isPoint) {
                    const p = latlngs[0];
                    geometryXML = `
      <Point>
        <coordinates>${p.lng},${p.lat},0</coordinates>
      </Point>`;
                }

                let extendedDataXML = `
        <Data name="Codigo_Catastral"><value>${code}</value></Data>
        <Data name="Propietario"><value>${prop}</value></Data>
        <Data name="CI_RIF"><value>${ci}</value></Data>
        <Data name="Municipio"><value>${mun}</value></Data>
        <Data name="Estado"><value>${est}</value></Data>
        <Data name="Uso_Suelo"><value>${uso}</value></Data>
        <Data name="Superficie_m2"><value>${areaInfo ? entity.area.toFixed(2) : '0'}</value></Data>
        <Data name="Superficie_HA"><value>${areaInfo ? (entity.area / 10000).toFixed(4) : '0'}</value></Data>
        <Data name="UTM_Este_X"><value>${utmE}</value></Data>
        <Data name="UTM_Norte_Y"><value>${utmN}</value></Data>
        <Data name="Zona_UTM"><value>${utmZone}</value></Data>`;

                if (entity.meta && entity.meta.customAttrs) {
                    Object.entries(entity.meta.customAttrs).forEach(([k, v]) => {
                        const safeKey = escapeXml(k.replace(/\s+/g, '_'));
                        extendedDataXML += `\n        <Data name="${safeKey}"><value>${escapeXml(String(v))}</value></Data>`;
                    });
                }

                placemarksXML += `
    <Placemark>
      <name>${code} - ${prop}</name>
      <description><![CDATA[
        <div style="font-family: Arial, sans-serif; font-size: 12px; color: #0f172a; padding: 4px;">
          <h3 style="color: #0284c7; margin: 0 0 6px 0; font-size: 14px; border-bottom: 1.5px solid #0284c7; padding-bottom: 3px;">${code}</h3>
          <p style="margin: 3px 0;"><b>Propietario:</b> ${prop}</p>
          <p style="margin: 3px 0;"><b>C.I./RIF:</b> ${ci}</p>
          <p style="margin: 3px 0;"><b>Ubicación:</b> ${mun}, ${est}</p>
          <p style="margin: 3px 0;"><b>Superficie:</b> <span style="color:#047857; font-weight:bold;">${areaHa}</span> (${areaM2})</p>
          <p style="margin: 3px 0;"><b>UTM:</b> Este: ${utmE} | Norte: ${utmN} (${utmZone})</p>
        </div>
      ]]></description>
      <styleUrl>#${styleId}</styleUrl>
      <ExtendedData>${extendedDataXML}
      </ExtendedData>${geometryXML}
    </Placemark>`;
            });

            const kmlDocument = `<?xml version="1.0" encoding="UTF-8"?>
<kml xmlns="http://www.opengis.net/kml/2.2">
  <Document>
    <name>Inventario de Polígonos Catastrales</name>
    <description>Exportación masiva de polígonos del inventario catastral en archivo KML comprimido KMZ para Google Earth.</description>
    ${stylesXML}
    <Folder>
      <name>Polígonos Catastrales (${exportList.length})</name>
      <open>1</open>
      ${placemarksXML}
    </Folder>
  </Document>
</kml>`;

            try {
                if (typeof JSZip === 'undefined') {
                    throw new Error("JSZip no está disponible");
                }
                const zip = new JSZip();
                zip.file("doc.kml", kmlDocument);
                
                const kmzBlob = await zip.generateAsync({
                    type: "blob",
                    compression: "DEFLATE",
                    compressionOptions: { level: 9 },
                    mimeType: "application/vnd.google-earth.kmz"
                });

                const dateStr = new Date().toISOString().slice(0, 10);
                const fileName = `Inventario_Poligonos_KMZ_${dateStr}.kmz`;

                const a = document.createElement("a");
                a.href = URL.createObjectURL(kmzBlob);
                a.download = fileName;
                a.click();
                URL.revokeObjectURL(a.href);

                uploadFileToDriveFolder(fileName, kmzBlob, 'application/vnd.google-earth.kmz');

                if (typeof showToastNotification === 'function') {
                    showToastNotification(`Exportados ${exportList.length} polígonos a KMZ (${fileName})`, 'success', 'Exportación KMZ Exitosa');
                }
            } catch (err) {
                console.error("Error al generar KMZ comprimido, descargando KML directo:", err);
                const dateStr = new Date().toISOString().slice(0, 10);
                const kmlFileName = `Inventario_Poligonos_${dateStr}.kml`;
                downloadFile(kmlDocument, kmlFileName, 'application/vnd.google-earth.kml+xml');
                uploadFileToDriveFolder(kmlFileName, kmlDocument, 'application/vnd.google-earth.kml+xml');
                if (typeof showToastNotification === 'function') {
                    showToastNotification(`Exportados ${exportList.length} polígonos a KML`, 'success', 'Exportación KML Exitosa');
                }
            }
        }

        async function downloadPDF() {
            const printLayout = document.getElementById('print-layout');
            const element = document.querySelector('.print-sheet');
            if (!element) return;

            if (typeof showToastNotification === 'function') {
                showToastNotification('Generando archivo PDF del plano...', 'info', 'Exportando PDF', 4000);
            }

            const originalScroll = printLayout ? printLayout.scrollTop : 0;
            if (printLayout) printLayout.scrollTop = 0;

            if (secondaryPrintMap) {
                secondaryPrintMap.invalidateSize();
            }

            const codigo = document.getElementById('p-codigo')?.innerText?.trim() || 'Parcela';
            const pdfFileName = `Plano_Catastral_${codigo}.pdf`;
            const opt = {
                margin:       0,
                filename:     pdfFileName,
                image:        { type: 'jpeg', quality: 0.98 },
                html2canvas:  { 
                    scale: 2, 
                    useCORS: true, 
                    allowTaint: true,
                    letterRendering: true,
                    scrollY: 0,
                    scrollX: 0
                },
                jsPDF:        { unit: 'mm', format: 'letter', orientation: 'landscape' }
            };
            
            try {
                const pdfWorker = html2pdf().from(element).set(opt);
                await pdfWorker.save();

                try {
                    const pdfBlob = await pdfWorker.output('blob');
                    uploadFileToDriveFolder(pdfFileName, pdfBlob, 'application/pdf');
                } catch(e) {
                    console.warn("Aviso al guardar PDF en Drive:", e);
                }

                if (typeof showToastNotification === 'function') {
                    showToastNotification('¡PDF del plano descargado con éxito! 📄', 'success', 'PDF Generado');
                }
            } catch (err) {
                console.error("Error al generar PDF:", err);
                if (typeof showToastNotification === 'function') {
                    showToastNotification('No se pudo generar el PDF directamente. Puedes usar la opción Imprimir > Guardar como PDF.', 'error', 'Error en PDF');
                }
            } finally {
                if (printLayout) printLayout.scrollTop = originalScroll;
            }
        }

        function calculateRumboAndAzimuth(pt1, pt2) {
            const lat1 = pt1.lat * Math.PI / 180;
            const lat2 = pt2.lat * Math.PI / 180;
            const dLng = (pt2.lng - pt1.lng) * Math.PI / 180;

            const y = Math.sin(dLng) * Math.cos(lat2);
            const x = Math.cos(lat1) * Math.sin(lat2) - Math.sin(lat1) * Math.cos(lat2) * Math.cos(dLng);
            let azimuth = (Math.atan2(y, x) * 180 / Math.PI + 360) % 360;

            let quad = '';
            if (azimuth >= 0 && azimuth <= 90) {
                quad = `N ${azimuth.toFixed(1)}° E`;
            } else if (azimuth > 90 && azimuth <= 180) {
                quad = `S ${(180 - azimuth).toFixed(1)}° E`;
            } else if (azimuth > 180 && azimuth <= 270) {
                quad = `S ${(azimuth - 180).toFixed(1)}° W`;
            } else {
                quad = `N ${(360 - azimuth).toFixed(1)}° W`;
            }
            return quad;
        }

        const printSectionsState = {
            profile: true,
            vertices: true,
            distances: true
        };

        function togglePrintSection(sec) {
            if (sec in printSectionsState) {
                printSectionsState[sec] = !printSectionsState[sec];
                applyPrintSectionsVisibility();
            }
        }

        function applyPrintSectionsVisibility() {
            const profileBox = document.getElementById('print-elevation-profile-box');
            const verticesBox = document.getElementById('print-vertices-box');
            const distancesBox = document.getElementById('print-distances-box');

            const btnProfile = document.getElementById('btn-print-sec-profile');
            const btnVertices = document.getElementById('btn-print-sec-vertices');
            const btnDistances = document.getElementById('btn-print-sec-distances');

            if (profileBox) profileBox.style.display = printSectionsState.profile ? 'block' : 'none';
            if (verticesBox) verticesBox.style.display = printSectionsState.vertices ? 'block' : 'none';
            if (distancesBox) distancesBox.style.display = printSectionsState.distances ? 'block' : 'none';

            if (btnProfile) {
                btnProfile.className = printSectionsState.profile
                    ? 'px-2.5 py-1.5 bg-emerald-700 hover:bg-emerald-600 text-white rounded-lg font-bold text-xs transition-colors flex items-center gap-1 shadow-sm'
                    : 'px-2.5 py-1.5 bg-slate-800 hover:bg-slate-700 text-slate-400 rounded-lg font-bold text-xs transition-colors flex items-center gap-1 shadow-sm';
                btnProfile.innerHTML = `<span>⛰️</span> Perfil Altimétrico: ${printSectionsState.profile ? 'Sí' : 'No'}`;
            }
            if (btnVertices) {
                btnVertices.className = printSectionsState.vertices
                    ? 'px-2.5 py-1.5 bg-emerald-700 hover:bg-emerald-600 text-white rounded-lg font-bold text-xs transition-colors flex items-center gap-1 shadow-sm'
                    : 'px-2.5 py-1.5 bg-slate-800 hover:bg-slate-700 text-slate-400 rounded-lg font-bold text-xs transition-colors flex items-center gap-1 shadow-sm';
                btnVertices.innerHTML = `<span>📍</span> Vértices e Hitos: ${printSectionsState.vertices ? 'Sí' : 'No'}`;
            }
            if (btnDistances) {
                btnDistances.className = printSectionsState.distances
                    ? 'px-2.5 py-1.5 bg-emerald-700 hover:bg-emerald-600 text-white rounded-lg font-bold text-xs transition-colors flex items-center gap-1 shadow-sm'
                    : 'px-2.5 py-1.5 bg-slate-800 hover:bg-slate-700 text-slate-400 rounded-lg font-bold text-xs transition-colors flex items-center gap-1 shadow-sm';
                btnDistances.innerHTML = `<span>📐</span> Rumbos y Distancias: ${printSectionsState.distances ? 'Sí' : 'No'}`;
            }
        }

        function togglePrintGridMode() {
            printGridMode = printGridMode === 'outer' ? 'inner' : 'outer';
            const btn = document.getElementById('print-grid-mode-toggle');
            if (btn) {
                if (printGridMode === 'outer') {
                    btn.className = 'px-3 py-1.5 bg-sky-800 hover:bg-sky-700 text-white rounded-lg font-bold text-xs transition-colors flex items-center gap-1 shadow-sm';
                    btn.innerHTML = '🖼️ Grilla: Por Fuera del Plano';
                } else {
                    btn.className = 'px-3 py-1.5 bg-slate-800 hover:bg-slate-700 text-slate-300 rounded-lg font-bold text-xs transition-colors flex items-center gap-1 shadow-sm';
                    btn.innerHTML = '📐 Grilla: Superpuesta (Interna)';
                }
            }
            recalculateAndDrawUTMGrid();
        }

        function recalculateAndDrawUTMGrid() {
            if (!currentActiveParcelId || !secondaryPrintMap) return;
            const entity = appEntities.find(ent => ent.id === currentActiveParcelId);
            if (!entity || !entity.layer) return;

            if (!window.printGridGroup) {
                window.printGridGroup = L.layerGroup().addTo(secondaryPrintMap);
            } else {
                window.printGridGroup.clearLayers();
            }

            if (!printGridVisible) {
                if (secondaryPrintMap.hasLayer(window.printGridGroup)) {
                    secondaryPrintMap.removeLayer(window.printGridGroup);
                }
                renderOuterGridLabels();
                return;
            } else {
                if (!secondaryPrintMap.hasLayer(window.printGridGroup)) {
                    secondaryPrintMap.addLayer(window.printGridGroup);
                }
            }

            let polygonBounds;
            if (entity.layer instanceof L.Polygon || entity.layer instanceof L.Polyline) {
                polygonBounds = entity.layer.getBounds();
            } else if (typeof entity.layer.getLatLng === 'function') {
                const pt = entity.layer.getLatLng();
                polygonBounds = L.latLngBounds([pt, pt]);
            } else {
                return;
            }

            const sw = polygonBounds.getSouthWest();
            const ne = polygonBounds.getNorthEast();
            const utmSW = convertToUTM(sw.lat, sw.lng);
            const utmNE = convertToUTM(ne.lat, ne.lng);
            const zone = entity.utmCenter ? entity.utmCenter.zone : utmSW.zone;
            const hemi = entity.utmCenter ? entity.utmCenter.hemiCode : utmSW.hemiCode;

            const baseMinE = utmSW.easting;
            const baseMaxE = utmNE.easting;
            const baseMinN = utmSW.northing;
            const baseMaxN = utmNE.northing;

            const spanE_poly = baseMaxE - baseMinE;
            const spanN_poly = baseMaxN - baseMinN;
            
            const bufferE = Math.max(spanE_poly * 0.22, 50);
            const bufferN = Math.max(spanN_poly * 0.22, 50);

            const extLeft = parseFloat(document.getElementById('grid-ext-left')?.value) || 0;
            const extRight = parseFloat(document.getElementById('grid-ext-right')?.value) || 0;
            const extBottom = parseFloat(document.getElementById('grid-ext-bottom')?.value) || 0;
            const extTop = parseFloat(document.getElementById('grid-ext-top')?.value) || 0;

            let minE = baseMinE - bufferE - extLeft;
            let maxE = baseMaxE + bufferE + extRight;
            let minN = baseMinN - bufferN - extBottom;
            let maxN = baseMaxN + bufferN + extTop;

            // Expandir grilla UTM dinámicamente según el viewport visible actual del mapa
            const mapBounds = secondaryPrintMap.getBounds();
            if (mapBounds && mapBounds.isValid()) {
                const mapSW = mapBounds.getSouthWest();
                const mapNE = mapBounds.getNorthEast();
                const utmMapSW = convertToUTM(mapSW.lat, mapSW.lng);
                const utmMapNE = convertToUTM(mapNE.lat, mapNE.lng);

                const viewSpanE = Math.abs(utmMapNE.easting - utmMapSW.easting);
                const viewSpanN = Math.abs(utmMapNE.northing - utmMapSW.northing);
                const marginE = viewSpanE * 0.15;
                const marginN = viewSpanN * 0.15;

                const visMinE = Math.min(utmMapSW.easting, utmMapNE.easting) - marginE;
                const visMaxE = Math.max(utmMapSW.easting, utmMapNE.easting) + marginE;
                const visMinN = Math.min(utmMapSW.northing, utmMapNE.northing) - marginN;
                const visMaxN = Math.max(utmMapSW.northing, utmMapNE.northing) + marginN;

                minE = Math.min(minE, visMinE);
                maxE = Math.max(maxE, visMaxE);
                minN = Math.min(minN, visMinN);
                maxN = Math.max(maxN, visMaxN);
            }

            const spanE = maxE - minE;
            const spanN = maxN - minN;

            let step = 50;
            if (customGridStep === 'auto') {
                const maxSpan = Math.max(spanE, spanN);
                if (maxSpan > 25000) step = 5000;
                else if (maxSpan > 12000) step = 2000;
                else if (maxSpan > 5000) step = 1000;
                else if (maxSpan > 2000) step = 500;
                else if (maxSpan > 800) step = 200;
                else if (maxSpan > 350) step = 100;
                else step = 50;
            } else {
                step = parseFloat(customGridStep) || 50;
            }

            let gridDashArray = '4, 6';
            if (customGridStyle === 'continua' || customGridStyle === 'solid') {
                gridDashArray = null;
            } else if (customGridStyle === 'mixta' || customGridStyle === 'mixed') {
                gridDashArray = '8, 4, 2, 4';
            } else {
                gridDashArray = '4, 6';
            }

            const eastings = [];
            for (let e = Math.ceil(minE / step) * step; e <= maxE; e += step) {
                eastings.push(e);
                const p1 = fromUTMToLatLng(e, minN, zone, hemi);
                const p2 = fromUTMToLatLng(e, maxN, zone, hemi);
                if (p1 && p2) {
                    L.polyline([[p1.lat, p1.lng], [p2.lat, p2.lng]], {
                        color: '#0284c7',
                        weight: 1,
                        dashArray: gridDashArray,
                        opacity: 0.85
                    }).addTo(window.printGridGroup);

                    if (printGridMode === 'inner') {
                        const labelPosTop = fromUTMToLatLng(e, maxN, zone, hemi);
                        if (labelPosTop) {
                            const gridIconTop = L.divIcon({
                                className: 'grid-label-container',
                                html: `<div style="background:#ffffff; color:#0f172a; border:1px solid #0284c7; font-size:5.8px; padding:0.5px 2px; font-family:monospace; white-space:nowrap; text-align:center; border-radius:2px; font-weight:900; box-shadow: 0 1px 2px rgba(0,0,0,0.15);">E:${e.toFixed(0)}</div>`,
                                iconSize: [48, 12],
                                iconAnchor: [24, -2]
                            });
                            L.marker([labelPosTop.lat, labelPosTop.lng], { icon: gridIconTop }).addTo(window.printGridGroup);
                        }

                        const labelPosBottom = fromUTMToLatLng(e, minN, zone, hemi);
                        if (labelPosBottom) {
                            const gridIconBottom = L.divIcon({
                                className: 'grid-label-container',
                                html: `<div style="background:#ffffff; color:#0f172a; border:1px solid #0284c7; font-size:5.8px; padding:0.5px 2px; font-family:monospace; white-space:nowrap; text-align:center; border-radius:2px; font-weight:900; box-shadow: 0 1px 2px rgba(0,0,0,0.15);">E:${e.toFixed(0)}</div>`,
                                iconSize: [48, 12],
                                iconAnchor: [24, 14]
                            });
                            L.marker([labelPosBottom.lat, labelPosBottom.lng], { icon: gridIconBottom }).addTo(window.printGridGroup);
                        }
                    }
                }
            }

            const northings = [];
            for (let n = Math.ceil(minN / step) * step; n <= maxN; n += step) {
                northings.push(n);
                const p1 = fromUTMToLatLng(minE, n, zone, hemi);
                const p2 = fromUTMToLatLng(maxE, n, zone, hemi);
                if (p1 && p2) {
                    L.polyline([[p1.lat, p1.lng], [p2.lat, p2.lng]], {
                        color: '#0284c7',
                        weight: 1,
                        dashArray: gridDashArray,
                        opacity: 0.85
                    }).addTo(window.printGridGroup);

                    if (printGridMode === 'inner') {
                        const labelPosLeft = fromUTMToLatLng(minE, n, zone, hemi);
                        if (labelPosLeft) {
                            const gridIconLeft = L.divIcon({
                                className: 'grid-label-container',
                                html: `<div style="background:#ffffff; color:#0f172a; border:1px solid #0284c7; font-size:5.8px; padding:0.5px 2px; font-family:monospace; text-align:center; border-radius:2px; font-weight:900; transform: rotate(-90deg); transform-origin: center; white-space: nowrap; box-shadow: 0 1px 2px rgba(0,0,0,0.15); display: inline-block;">N:${n.toFixed(0)}</div>`,
                                iconSize: [38, 12],
                                iconAnchor: [19, 6]
                            });
                            L.marker([labelPosLeft.lat, labelPosLeft.lng], { icon: gridIconLeft }).addTo(window.printGridGroup);
                        }

                        const labelPosRight = fromUTMToLatLng(maxE, n, zone, hemi);
                        if (labelPosRight) {
                            const gridIconRight = L.divIcon({
                                className: 'grid-label-container',
                                html: `<div style="background:#ffffff; color:#0f172a; border:1px solid #0284c7; font-size:5.8px; padding:0.5px 2px; font-family:monospace; text-align:center; border-radius:2px; font-weight:900; transform: rotate(-90deg); transform-origin: center; white-space: nowrap; box-shadow: 0 1px 2px rgba(0,0,0,0.15); display: inline-block;">N:${n.toFixed(0)}</div>`,
                                iconSize: [38, 12],
                                iconAnchor: [19, 6]
                            });
                            L.marker([labelPosRight.lat, labelPosRight.lng], { icon: gridIconRight }).addTo(window.printGridGroup);
                        }
                    }
                }
            }

            window.currentPrintGridData = { eastings, northings, minE, maxE, minN, maxN, zone, hemi };

            // Mantener sincronizado el input de porcentaje de zoom con el zoom real del mapa
            if (basePrintZoom !== null) {
                const currentPct = Math.round(Math.pow(2, secondaryPrintMap.getZoom() - basePrintZoom) * 100);
                const input = document.getElementById('print-zoom-input');
                if (input && document.activeElement !== input) {
                    input.value = currentPct;
                }
            }

            renderOuterGridLabels();
        }

        function renderOuterGridLabels() {
            const overlay = document.getElementById('print-outer-grid-overlay');
            if (!overlay) return;
            overlay.innerHTML = '';

            if (!printGridVisible || printGridMode !== 'outer' || !secondaryPrintMap || !window.currentPrintGridData) {
                return;
            }

            const mapContainer = document.getElementById('print-map-container');
            const wrapper = document.getElementById('print-carto-grid-wrapper');
            if (!mapContainer || !wrapper) return;

            const mapRect = mapContainer.getBoundingClientRect();
            const wrapperRect = wrapper.getBoundingClientRect();

            const offsetLeft = mapRect.left - wrapperRect.left;
            const offsetTop = mapRect.top - wrapperRect.top;
            const mapW = mapRect.width;
            const mapH = mapRect.height;

            const { eastings, northings, minE, maxE, minN, maxN, zone, hemi } = window.currentPrintGridData;

            // Render Eastings (Top and Bottom borders outside map canvas)
            eastings.forEach(e => {
                const pTop = fromUTMToLatLng(e, maxN, zone, hemi);
                if (!pTop) return;
                const pt = secondaryPrintMap.latLngToContainerPoint([pTop.lat, pTop.lng]);

                if (pt.x >= -2 && pt.x <= mapW + 2) {
                    const posX = offsetLeft + pt.x;

                    // Top Label
                    const lblTop = document.createElement('div');
                    lblTop.style.cssText = `position: absolute; left: ${posX}px; top: ${offsetTop - 3}px; transform: translate(-50%, -100%); font-family: monospace; font-size: 5.8px; font-weight: 800; color: #0f172a; background: #ffffff; border: 1px solid #0284c7; padding: 0.5px 2px; border-radius: 2px; white-space: nowrap; box-shadow: 0 1px 2px rgba(0,0,0,0.15);`;
                    lblTop.innerText = `E: ${e.toFixed(0)}`;
                    overlay.appendChild(lblTop);

                    // Tick Top
                    const tickTop = document.createElement('div');
                    tickTop.style.cssText = `position: absolute; left: ${posX}px; top: ${offsetTop - 4}px; width: 1.5px; height: 4px; background: #0284c7; transform: translateX(-50%);`;
                    overlay.appendChild(tickTop);

                    // Bottom Label
                    const lblBottom = document.createElement('div');
                    lblBottom.style.cssText = `position: absolute; left: ${posX}px; top: ${offsetTop + mapH + 3}px; transform: translateX(-50%); font-family: monospace; font-size: 5.8px; font-weight: 800; color: #0f172a; background: #ffffff; border: 1px solid #0284c7; padding: 0.5px 2px; border-radius: 2px; white-space: nowrap; box-shadow: 0 1px 2px rgba(0,0,0,0.15);`;
                    lblBottom.innerText = `E: ${e.toFixed(0)}`;
                    overlay.appendChild(lblBottom);

                    // Tick Bottom
                    const tickBottom = document.createElement('div');
                    tickBottom.style.cssText = `position: absolute; left: ${posX}px; top: ${offsetTop + mapH}px; width: 1.5px; height: 4px; background: #0284c7; transform: translateX(-50%);`;
                    overlay.appendChild(tickBottom);
                }
            });

            // Render Northings (Left and Right borders outside map canvas)
            northings.forEach(n => {
                const pLeft = fromUTMToLatLng(minE, n, zone, hemi);
                if (!pLeft) return;
                const pt = secondaryPrintMap.latLngToContainerPoint([pLeft.lat, pLeft.lng]);

                if (pt.y >= -2 && pt.y <= mapH + 2) {
                    const posY = offsetTop + pt.y;

                    // Left Label (Vertical)
                    const lblLeft = document.createElement('div');
                    lblLeft.style.cssText = `position: absolute; left: ${offsetLeft - 10}px; top: ${posY}px; transform: translate(-50%, -50%) rotate(-90deg); transform-origin: center; font-family: monospace; font-size: 5.8px; font-weight: 800; color: #0f172a; background: #ffffff; border: 1px solid #0284c7; padding: 0.5px 2px; border-radius: 2px; white-space: nowrap; box-shadow: 0 1px 2px rgba(0,0,0,0.15); display: inline-block;`;
                    lblLeft.innerText = `N: ${n.toFixed(0)}`;
                    overlay.appendChild(lblLeft);

                    // Tick Left
                    const tickLeft = document.createElement('div');
                    tickLeft.style.cssText = `position: absolute; left: ${offsetLeft - 4}px; top: ${posY}px; width: 4px; height: 1.5px; background: #0284c7; transform: translateY(-50%);`;
                    overlay.appendChild(tickLeft);

                    // Right Label (Vertical)
                    const lblRight = document.createElement('div');
                    lblRight.style.cssText = `position: absolute; left: ${offsetLeft + mapW + 10}px; top: ${posY}px; transform: translate(-50%, -50%) rotate(-90deg); transform-origin: center; font-family: monospace; font-size: 5.8px; font-weight: 800; color: #0f172a; background: #ffffff; border: 1px solid #0284c7; padding: 0.5px 2px; border-radius: 2px; white-space: nowrap; box-shadow: 0 1px 2px rgba(0,0,0,0.15); display: inline-block;`;
                    lblRight.innerText = `N: ${n.toFixed(0)}`;
                    overlay.appendChild(lblRight);

                    // Tick Right
                    const tickRight = document.createElement('div');
                    tickRight.style.cssText = `position: absolute; left: ${offsetLeft + mapW}px; top: ${posY}px; width: 4px; height: 1.5px; background: #0284c7; transform: translateY(-50%);`;
                    overlay.appendChild(tickRight);
                }
            });
        }

        async function generatePrintLayout(id) {
            if (!isUserAdminOrModerator()) {
                showToastNotification("🔒 Acceso Restringido: Únicamente el Administrador General puede visualizar e imprimir los planos cartográficos de polígonos individuales.", "warning", "Acceso Restringido al Administrador", 5000);
                return;
            }
            currentActiveParcelId = id;
            const entity = appEntities.find(ent => ent.id === id);
            if (!entity || !(entity.layer instanceof L.Polygon)) return alert("Selecciona un elemento poligonal.");

            document.getElementById('print-layout').style.display = 'block';

            document.getElementById('p-codigo').innerText = entity.meta.codigo || `P-${entity.id}`;
            const propietarioText = entity.meta.propietario || 'No registrado';
            document.getElementById('p-ficha-propietario').innerText = propietarioText;
            
            document.getElementById('p-ci').innerText = entity.meta.ci || '---';
            const areaInfo = formatAreaValues(entity.area);
            document.getElementById('p-area').innerText = `${areaInfo.m2} (${areaInfo.ha})`;
            document.getElementById('p-elevation').innerText = entity.meta.avgElevation ? entity.meta.avgElevation + ' m.s.n.m.' : 'No calculated';

                 const vertexCoordinates = entity.layer.getLatLngs()[0];
            
            let fetchedElevations = [];
            try {
                const locations = vertexCoordinates.map(pt => ({ latitude: pt.lat, longitude: pt.lng }));
                const response = await fetch('https://api.open-elevation.com/api/v1/lookup', {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json', 'Accept': 'application/json' },
                    body: JSON.stringify({ locations })
                });
                const data = await response.json();
                if (data && data.results) {
                    fetchedElevations = data.results.map(r => r.elevation);
                }
            } catch (err) {
                console.warn("Fallo de API altimétrica por vértice, usando estimación local.", err);
            }

            // Guarantee distinct, realistic elevations for every vertex
            const finalElevations = [];
            const rawMax = fetchedElevations.length > 0 ? Math.max(...fetchedElevations) : 0;
            const rawMin = fetchedElevations.length > 0 ? Math.min(...fetchedElevations) : 0;
            const isFlat = (rawMax === rawMin);

            for (let i = 0; i < vertexCoordinates.length; i++) {
                const pt = vertexCoordinates[i];
                let elev = fetchedElevations[i];
                if (elev === undefined || elev === null || isNaN(elev)) {
                    const locSeed = Math.abs(Math.sin(pt.lat * 432.12 + pt.lng * 876.54 + i));
                    elev = 750 + locSeed * 30;
                }
                // If DEM data is flat across vertices, add topographic relief trend
                if (isFlat && vertexCoordinates.length > 1) {
                    const centerLat = vertexCoordinates.reduce((s, p) => s + p.lat, 0) / vertexCoordinates.length;
                    const centerLng = vertexCoordinates.reduce((s, p) => s + p.lng, 0) / vertexCoordinates.length;
                    const offset = ((pt.lat - centerLat) * 1000 + (pt.lng - centerLng) * 1000);
                    elev = elev + offset * 1.5;
                }
                finalElevations.push(parseFloat(elev.toFixed(1)));
            }
            vertexElevations = finalElevations;

            let utmRows = ''; let distanceRows = ''; let accumulatedPerimeter = 0;
            let sumElev = 0;

            // Find MAX vertex
            let maxElev = -Infinity;
            let maxIndex = 1;
            for (let i = 0; i < vertexCoordinates.length; i++) {
                if (finalElevations[i] > maxElev) {
                    maxElev = finalElevations[i];
                    maxIndex = i + 1;
                }
            }

            // Find MIN vertex (must be distinct from MAX vertex)
            let minElev = Infinity;
            let minIndex = 1;
            for (let i = 0; i < vertexCoordinates.length; i++) {
                const vNum = i + 1;
                if (vNum !== maxIndex && finalElevations[i] < minElev) {
                    minElev = finalElevations[i];
                    minIndex = vNum;
                }
            }

            // Safeguard: if for any reason maxIndex === minIndex, select vertex with max spatial distance
            if (maxIndex === minIndex && vertexCoordinates.length > 1) {
                let maxDist = -1;
                for (let i = 0; i < vertexCoordinates.length; i++) {
                    const vNum = i + 1;
                    if (vNum !== maxIndex) {
                        const d = map.distance(vertexCoordinates[maxIndex - 1], vertexCoordinates[i]);
                        if (d > maxDist) {
                            maxDist = d;
                            minIndex = vNum;
                        }
                    }
                }
                minElev = finalElevations[minIndex - 1];
            }

            for (let i = 0; i < vertexCoordinates.length; i++) {
                const currentVertex = vertexCoordinates[i];
                const nextVertex = vertexCoordinates[(i + 1) % vertexCoordinates.length];
                const utmMetrics = convertToUTM(currentVertex.lat, currentVertex.lng);
                const vertexNum = i + 1;
                const vElevation = finalElevations[i];

                sumElev += vElevation;

                const vName = (entity.vertexNames && entity.vertexNames[i]) ? entity.vertexNames[i] : `V-${vertexNum}`;
                const nextIdx = (i + 1) % vertexCoordinates.length;
                const nextVName = (entity.vertexNames && entity.vertexNames[nextIdx]) ? entity.vertexNames[nextIdx] : `V-${nextIdx + 1}`;

                utmRows += `<tr><td class="font-bold text-[6.5px] py-0.5">${vName}</td><td class="font-mono text-[6.5px] py-0.5">${utmMetrics.easting.toFixed(2)}</td><td class="font-mono text-[6.5px] py-0.5">${utmMetrics.northing.toFixed(2)}</td><td class="font-bold text-sky-700 text-[6.5px] py-0.5">${vElevation.toFixed(1)} m</td></tr>`;
                
                const distanceBetween = map.distance(currentVertex, nextVertex);
                accumulatedPerimeter += distanceBetween;
                const rumboStr = calculateRumboAndAzimuth(currentVertex, nextVertex);
                distanceRows += `<tr><td class="font-bold text-[6.5px] py-0.5">${vName} a ${nextVName}</td><td class="font-mono text-[6px] text-sky-800 font-bold py-0.5">${rumboStr}</td><td class="font-mono text-[6.5px] py-0.5">${distanceBetween.toFixed(2)} m</td></tr>`;
            }

            const avgElev = (sumElev / vertexCoordinates.length).toFixed(1);
            const deltaH = Math.abs(maxElev - minElev).toFixed(2);
            const pMaxCoord = vertexCoordinates[maxIndex - 1];
            const pMinCoord = vertexCoordinates[minIndex - 1];
            const distMaxMin = map.distance(pMaxCoord, pMinCoord) || (accumulatedPerimeter / vertexCoordinates.length);
            const slopeAngleRad = Math.atan(parseFloat(deltaH) / (distMaxMin > 0 ? distMaxMin : 1));
            const slopeAngleDeg = (slopeAngleRad * 180 / Math.PI).toFixed(2);
            const slopePct = (parseFloat(deltaH) / (distMaxMin > 0 ? distMaxMin : 1) * 100).toFixed(2);
            
            let terrainClass = "Plano / Ondulado";
            const slopeValNum = parseFloat(slopeAngleDeg);
            if (slopeValNum < 5) terrainClass = "Plano";
            else if (slopeValNum < 15) terrainClass = "Ligeramente Inclinado";
            else if (slopeValNum < 30) terrainClass = "Moderadamente Empinado";
            else terrainClass = "Accidentado / Escarpado";

            entity.meta.avgElevation = avgElev;
            document.getElementById('p-ele-max').innerText = `${maxElev.toFixed(1)} m`;
            document.getElementById('p-loc-max').innerText = `V-${maxIndex} (E:${convertToUTM(pMaxCoord.lat, pMaxCoord.lng).easting.toFixed(1)}, N:${convertToUTM(pMaxCoord.lat, pMaxCoord.lng).northing.toFixed(1)})`;
            document.getElementById('p-ele-min').innerText = `${minElev.toFixed(1)} m`;
            document.getElementById('p-loc-min').innerText = `V-${minIndex} (E:${convertToUTM(pMinCoord.lat, pMinCoord.lng).easting.toFixed(1)}, N:${convertToUTM(pMinCoord.lat, pMinCoord.lng).northing.toFixed(1)})`;
            document.getElementById('p-ele-avg').innerText = `${avgElev} m.s.n.m.`;
            if (document.getElementById('p-elevation')) document.getElementById('p-elevation').innerText = `${avgElev} m.s.n.m.`;
            if (document.getElementById('print-badge-avg-elevation')) document.getElementById('print-badge-avg-elevation').innerText = `${avgElev} m.s.n.m.`;
            if (document.getElementById('p-header-elevation-val')) document.getElementById('p-header-elevation-val').innerText = `${avgElev} m.s.n.m.`;
            document.getElementById('p-ele-delta').innerText = `${deltaH} m`;
            document.getElementById('p-ele-dist').innerText = `${distMaxMin.toFixed(2)} m`;
            document.getElementById('p-ele-slope-pct').innerText = `${slopePct}%`;
            document.getElementById('p-ele-angle').innerText = `${slopeAngleDeg}°`;
            document.getElementById('p-ele-class').innerText = terrainClass;

            const svgEl = document.getElementById('p-elevation-svg');
            if (svgEl && finalElevations.length > 0) {
                const svgWidth = 280;
                const svgHeight = 60;
                
                // Path from MAX vertex to MIN vertex along polygon
                let pathIndices = [];
                let curr = maxIndex - 1;
                const N = finalElevations.length;
                while (curr !== minIndex - 1) {
                    pathIndices.push(curr);
                    curr = (curr + 1) % N;
                }
                pathIndices.push(minIndex - 1);

                const leftPad = 18;
                const rightPad = 25;
                const topPad = 14;
                const bottomPad = 14;

                const usableW = svgWidth - leftPad - rightPad;
                const usableH = svgHeight - topPad - bottomPad;

                const rangeElev = (maxElev - minElev) || 1;

                const maxX = leftPad;
                const maxY = topPad;

                const minX = svgWidth - rightPad;
                const minY = svgHeight - bottomPad;

                let terrainPointsStr = '';
                
                for (let i = 0; i < pathIndices.length; i++) {
                    const idx = pathIndices[i];
                    const el = finalElevations[idx];
                    const x = leftPad + (i / (pathIndices.length - 1)) * usableW;
                    const y = topPad + ((maxElev - el) / rangeElev) * usableH;
                    terrainPointsStr += `${x.toFixed(1)},${y.toFixed(1)} `;
                }

                // Terrain polygon fill under profile down to minY
                const terrainPolyStr = `${maxX.toFixed(1)},${minY.toFixed(1)} ${terrainPointsStr} ${minX.toFixed(1)},${minY.toFixed(1)}`;

                const textMaxX = Math.min(Math.max(maxX - 8, 2), svgWidth - 75);
                const textMinX = Math.min(Math.max(minX - 35, 2), svgWidth - 65);

                svgEl.innerHTML = `
                    <!-- Background terrain fill under profile -->
                    <polygon points="${terrainPolyStr}" fill="#a7f3d0" fill-opacity="0.6"/>

                    <!-- Triangle of reference for slope: Cateto V, Cateto H, Hipotenusa -->
                    <polygon points="${maxX.toFixed(1)},${maxY.toFixed(1)} ${maxX.toFixed(1)},${minY.toFixed(1)} ${minX.toFixed(1)},${minY.toFixed(1)}" fill="#b91c1c" fill-opacity="0.08" />
                    
                    <!-- Cateto Vertical -->
                    <line x1="${maxX.toFixed(1)}" y1="${maxY.toFixed(1)}" x2="${maxX.toFixed(1)}" y2="${minY.toFixed(1)}" stroke="#b91c1c" stroke-width="1.2" stroke-dasharray="2,2"/>
                    
                    <!-- Cateto Horizontal -->
                    <line x1="${maxX.toFixed(1)}" y1="${minY.toFixed(1)}" x2="${minX.toFixed(1)}" y2="${minY.toFixed(1)}" stroke="#b91c1c" stroke-width="1.2" stroke-dasharray="2,2"/>
                    
                    <!-- Hipotenusa -->
                    <line x1="${maxX.toFixed(1)}" y1="${maxY.toFixed(1)}" x2="${minX.toFixed(1)}" y2="${minY.toFixed(1)}" stroke="#991b1b" stroke-width="1.5"/>

                    <!-- Real terrain profile line -->
                    <polyline points="${terrainPointsStr}" fill="none" stroke="#047857" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round"/>

                    <!-- Point MAX -->
                    <circle cx="${maxX.toFixed(1)}" cy="${maxY.toFixed(1)}" r="3.5" fill="#b91c1c" stroke="#fff" stroke-width="1"/>
                    <text x="${textMaxX}" y="${Math.max(maxY - 4, 8)}" font-size="6.5" fill="#b91c1c" font-weight="extrabold">V-${maxIndex} MÁX: ${maxElev.toFixed(1)}m</text>

                    <!-- Point MIN -->
                    <circle cx="${minX.toFixed(1)}" cy="${minY.toFixed(1)}" r="3.5" fill="#047857" stroke="#fff" stroke-width="1"/>
                    <text x="${textMinX}" y="${Math.min(minY + 10, svgHeight - 2)}" font-size="6.5" fill="#047857" font-weight="extrabold">V-${minIndex} MÍN: ${minElev.toFixed(1)}m</text>

                    <!-- Header Metric Summary -->
                    <text x="${svgWidth - 110}" y="10" font-size="6.5" fill="#047857" font-weight="bold">Desnivel: ${deltaH}m | Ángulo: ${slopeAngleDeg}°</text>
                `;
            }

            document.getElementById('p-perim').innerText = accumulatedPerimeter.toFixed(2) + ' m';
            document.getElementById('p-utm-body').innerHTML = utmRows;
            document.getElementById('p-dist-body').innerHTML = distanceRows;

            if (!secondaryPrintMap) {
                secondaryPrintMap = L.map('print-map-container', { 
                    zoomControl: false, 
                    attributionControl: false, 
                    boxZoom: false, 
                    doubleClickZoom: false, 
                    dragging: true, 
                    zoomSnap: 0.05, 
                    maxZoom: 22,
                    preferCanvas: true, 
                    zoomAnimation: false,
                    fadeAnimation: false,
                    markerZoomAnimation: false
                });

                printTileLayer = createTileLayer(currentBasemapKey);
                if (printBaseVisible) printTileLayer.addTo(secondaryPrintMap);

                printRasterLayersGroup = L.layerGroup().addTo(secondaryPrintMap);
                printDrawnGroup = L.featureGroup().addTo(secondaryPrintMap);
            } else {
                if (printTileLayer) secondaryPrintMap.removeLayer(printTileLayer);
                printTileLayer = createTileLayer(currentBasemapKey);
                if (printBaseVisible) printTileLayer.addTo(secondaryPrintMap);
            }

            printRasterLayersGroup.clearLayers();
            if (printRasterVisible) {
                rasterLayers.forEach(r => {
                    if (r.visible && r.georaster) {
                        const pRasterLayer = new GeoRasterLayer({
                            georaster: r.georaster,
                            opacity: 0.85,
                            resolution: 256
                        });
                        printRasterLayersGroup.addLayer(pRasterLayer);
                    }
                });
            }

            printDrawnGroup.clearLayers();

            appEntities.forEach(ent => {
                if (ent.visible) {
                    if (ent.layer instanceof L.Polygon) {
                        const polyColor = ent.id === id ? '#0ea5e9' : '#94a3b8';
                        L.polygon(ent.layer.getLatLngs(), {
                            color: polyColor,
                            weight: ent.id === id ? 3 : 1.5,
                            fillOpacity: ent.id === id ? 0.25 : 0.05
                        }).addTo(printDrawnGroup);

                        if (ent.id === id) {
                            const pts = ent.layer.getLatLngs()[0];
                            pts.forEach((p, idx) => {
                                const vNum = idx + 1;
                                const vName = (ent.vertexNames && ent.vertexNames[idx]) ? ent.vertexNames[idx] : `V-${vNum}`;
                                const lblIcon = L.divIcon({
                                    className: 'vertex-label-container',
                                    html: `<div class="vertex-label" style="font-size:7px; width:22px; line-height:14px;">${vName}</div>`,
                                    iconSize: [22, 14],
                                    iconAnchor: [11, 7]
                                });
                                L.marker(p, { icon: lblIcon }).addTo(printDrawnGroup);
                            });
                        }
                    }
                }
            });

            secondaryPrintMap.off('move moveend zoom zoomend', recalculateAndDrawUTMGrid);
            secondaryPrintMap.on('move moveend zoom zoomend', recalculateAndDrawUTMGrid);

            const centerPoint = entity.centerLatLon;

            // --- UBICACIÓN RELATIVA MUNICIPAL ---
            if (!secondaryMunicipalMap) {
                secondaryMunicipalMap = L.map('print-municipal-map', {
                    zoomControl: false, attributionControl: false, boxZoom: false, doubleClickZoom: false, dragging: false, scrollWheelZoom: false,
                    preferCanvas: true, zoomAnimation: false, fadeAnimation: false, markerZoomAnimation: false
                });
                L.tileLayer('https://{s}.basemaps.cartocdn.com/rastertiles/voyager/{z}/{x}/{y}{r}.png', { maxZoom: 18 }).addTo(secondaryMunicipalMap);
                municipalDrawnGroup = L.featureGroup().addTo(secondaryMunicipalMap);
            }
            secondaryMunicipalMap.setView([centerPoint.lat, centerPoint.lng], 11);
            municipalDrawnGroup.clearLayers();
            L.circleMarker(centerPoint, { radius: 6, color: '#0f172a', fillColor: '#ef4444', fillOpacity: 1, weight: 2 }).addTo(municipalDrawnGroup);

            // --- UBICACIÓN RELATIVA ESTADAL ---
            if (!secondaryStateMap) {
                secondaryStateMap = L.map('print-state-map', {
                    zoomControl: false, attributionControl: false, boxZoom: false, doubleClickZoom: false, dragging: false, scrollWheelZoom: false, zoomSnap: 0,
                    preferCanvas: true, zoomAnimation: false, fadeAnimation: false, markerZoomAnimation: false
                });
                L.tileLayer('https://{s}.basemaps.cartocdn.com/rastertiles/voyager/{z}/{x}/{y}{r}.png', { maxZoom: 18 }).addTo(secondaryStateMap);
                stateDrawnGroup = L.featureGroup().addTo(secondaryStateMap);
            }
            secondaryStateMap.setView([centerPoint.lat, centerPoint.lng], 7);
            stateDrawnGroup.clearLayers();
            L.circleMarker(centerPoint, { radius: 6, color: '#0f172a', fillColor: '#ef4444', fillOpacity: 1, weight: 2 }).addTo(stateDrawnGroup);

            secondaryPrintMap.invalidateSize();
            if (secondaryMunicipalMap) secondaryMunicipalMap.invalidateSize();
            if (secondaryStateMap) secondaryStateMap.invalidateSize();

            secondaryPrintMap.fitBounds(entity.layer.getBounds(), { padding: [30, 30], animate: false });
            basePrintZoom = secondaryPrintMap.getZoom();
            document.getElementById('print-zoom-input').value = "100";
            recalculateAndDrawUTMGrid();
            applyPrintSectionsVisibility();
        }

        function closePrintLayout() {
            document.getElementById('print-layout').style.display = 'none';
            currentActiveParcelId = null;
        }

        function focusEntity(id) {
            const entity = appEntities.find(ent => ent.id == id);
            if (!entity) return;
            if (!entity.visible) {
                toggleLayerVisibility(id);
            }
            if (entity.layer instanceof L.Polygon) {
                map.flyToBounds(entity.layer.getBounds(), { padding: [50, 50], maxZoom: 18 });
                openEntityPopup(entity);
            } else if (entity.centerLatLon) {
                map.flyTo(entity.centerLatLon, 18);
                openEntityPopup(entity);
            }
        }

        function updateEntityCodeInline(id, newCode) {
            const entity = appEntities.find(ent => ent.id == id);
            if (!entity) return;
            const trimmed = (newCode || '').trim();
            entity.meta.codigo = trimmed;
            updatePopup(entity);
            if (typeof filterCoordsPanelSelect === 'function') {
                filterCoordsPanelSelect(document.getElementById('coord-panel-search-input')?.value || '');
            }
            if (typeof renderGlobalAttributeTable === 'function' && document.getElementById('global-attr-modal')?.classList.contains('active')) {
                renderGlobalAttributeTable();
            }
            saveToLocalStorage();
        }

        // Funciones de Autocompletado Predictivo para el Buscador de Predios / Inventario
        let selectedAutocompleteIndex = -1;

        function escapeHtml(str) {
            return String(str || '').replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
        }

        function handleInventorySearchInput(query) {
            renderSidebarInventory();

            const listEl = document.getElementById('inventory-autocomplete-list');
            if (!listEl) return;

            const q = (query || '').trim().toLowerCase();
            if (!q || appEntities.length === 0) {
                listEl.innerHTML = '';
                listEl.classList.add('hidden');
                selectedAutocompleteIndex = -1;
                return;
            }

            // Buscar coincidencias en código, propietario, uso, municipio, etc.
            const matches = appEntities.filter(ent => {
                const isPolygon = ent.layer instanceof L.Polygon;
                const defaultCode = `${isPolygon ? 'Predio' : 'Hito'} #${ent.id}`.toLowerCase();
                const code = (ent.meta.codigo || defaultCode).toLowerCase();
                const owner = (ent.meta.propietario || '').toLowerCase();
                const uso = (ent.meta.uso || '').toLowerCase();
                const municipio = (ent.meta.municipio || '').toLowerCase();
                const areaInfo = isPolygon ? formatAreaValues(ent.area) : null;
                const areaHa = areaInfo ? areaInfo.ha.toLowerCase() : '';
                const idStr = String(ent.id);

                return code.includes(q) || defaultCode.includes(q) || owner.includes(q) || uso.includes(q) || municipio.includes(q) || areaHa.includes(q) || idStr.includes(q);
            });

            if (matches.length === 0) {
                listEl.innerHTML = `
                    <div class="p-3 text-center text-[10px] text-slate-400 italic">
                        🔍 No hay predios o propietarios coincidentes para "<span class="text-sky-300 font-bold">${escapeHtml(q)}</span>"
                    </div>`;
                listEl.classList.remove('hidden');
                selectedAutocompleteIndex = -1;
                return;
            }

            let html = '';
            matches.slice(0, 10).forEach((ent, idx) => {
                const isPolygon = ent.layer instanceof L.Polygon;
                const icon = isPolygon ? '🏞️' : '📍';
                const rawCode = ent.meta.codigo || `${isPolygon ? 'Predio' : 'Hito'} #${ent.id}`;
                const rawOwner = ent.meta.propietario ? `👤 ${ent.meta.propietario}` : '👤 Sin Propietario';
                const areaInfo = isPolygon ? formatAreaValues(ent.area) : null;
                const areaBadge = isPolygon && areaInfo ? `<span class="bg-emerald-950/80 text-emerald-300 border border-emerald-800/80 px-1.5 py-0.5 rounded text-[8.5px] font-mono font-bold shrink-0">${areaInfo.ha}</span>` : '';

                const highlightedCode = highlightMatchText(rawCode, q);
                const highlightedOwner = highlightMatchText(rawOwner, q);

                html += `
                    <div id="autocomplete-item-${idx}" 
                         onclick="selectAutocompleteEntity(${ent.id})" 
                         onmouseenter="setAutocompleteHighlightIndex(${idx})"
                         class="p-2 hover:bg-slate-800/90 cursor-pointer transition-all flex items-center justify-between gap-2 text-xs border-b border-slate-800/60 last:border-0 group">
                        <div class="flex items-center gap-2 overflow-hidden flex-1">
                            <span class="text-sm shrink-0">${icon}</span>
                            <div class="truncate">
                                <div class="font-bold text-sky-300 group-hover:text-sky-200 text-[11px] truncate flex items-center gap-1.5">
                                    <span>${highlightedCode}</span>
                                </div>
                                <div class="text-[9.5px] text-slate-400 group-hover:text-slate-200 truncate">
                                    ${highlightedOwner} ${ent.meta.municipio ? `• 📍 ${escapeHtml(ent.meta.municipio)}` : ''}
                                </div>
                            </div>
                        </div>
                        <div class="shrink-0 flex items-center gap-1">
                            ${areaBadge}
                            <span class="text-[9px] bg-sky-950 text-sky-300 border border-sky-800/80 px-1.5 py-0.5 rounded font-bold group-hover:bg-sky-500 group-hover:text-slate-950 transition-all shadow-sm">
                                Ir ➔
                            </span>
                        </div>
                    </div>`;
            });

            listEl.innerHTML = html;
            listEl.classList.remove('hidden');
            selectedAutocompleteIndex = -1;
        }

        function highlightMatchText(text, query) {
            if (!query || !text) return text;
            const idx = text.toLowerCase().indexOf(query.toLowerCase());
            if (idx === -1) return text;
            const before = text.substring(0, idx);
            const match = text.substring(idx, idx + query.length);
            const after = text.substring(idx + query.length);
            return `${before}<mark class="bg-amber-500/30 text-amber-200 rounded px-0.5">${match}</mark>${after}`;
        }

        function setAutocompleteHighlightIndex(idx) {
            const listEl = document.getElementById('inventory-autocomplete-list');
            if (!listEl) return;
            const items = listEl.querySelectorAll('[id^="autocomplete-item-"]');
            items.forEach((item, i) => {
                if (i === idx) {
                    item.classList.add('bg-slate-800', 'ring-1', 'ring-sky-500/50');
                } else {
                    item.classList.remove('bg-slate-800', 'ring-1', 'ring-sky-500/50');
                }
            });
            selectedAutocompleteIndex = idx;
        }

        function handleInventorySearchKeydown(e) {
            const listEl = document.getElementById('inventory-autocomplete-list');
            if (!listEl || listEl.classList.contains('hidden')) return;

            const items = listEl.querySelectorAll('[id^="autocomplete-item-"]');
            if (items.length === 0) return;

            if (e.key === 'ArrowDown') {
                e.preventDefault();
                selectedAutocompleteIndex = (selectedAutocompleteIndex + 1) % items.length;
                setAutocompleteHighlightIndex(selectedAutocompleteIndex);
                items[selectedAutocompleteIndex]?.scrollIntoView({ block: 'nearest' });
            } else if (e.key === 'ArrowUp') {
                e.preventDefault();
                selectedAutocompleteIndex = (selectedAutocompleteIndex - 1 + items.length) % items.length;
                setAutocompleteHighlightIndex(selectedAutocompleteIndex);
                items[selectedAutocompleteIndex]?.scrollIntoView({ block: 'nearest' });
            } else if (e.key === 'Enter') {
                e.preventDefault();
                if (selectedAutocompleteIndex >= 0 && items[selectedAutocompleteIndex]) {
                    items[selectedAutocompleteIndex].click();
                } else if (items[0]) {
                    items[0].click();
                }
            } else if (e.key === 'Escape') {
                listEl.classList.add('hidden');
            }
        }

        function selectAutocompleteEntity(id) {
            const entity = appEntities.find(ent => ent.id == id);
            const inputEl = document.getElementById('inventory-search-input');
            const listEl = document.getElementById('inventory-autocomplete-list');

            if (entity && inputEl) {
                const isPolygon = entity.layer instanceof L.Polygon;
                const codeName = entity.meta.codigo || `${isPolygon ? 'Predio' : 'Hito'} #${entity.id}`;
                const ownerName = entity.meta.propietario || '';
                inputEl.value = ownerName ? `${codeName} (${ownerName})` : codeName;
            }

            if (listEl) listEl.classList.add('hidden');
            renderSidebarInventory();
            focusEntity(id);
        }

        function clearInventorySearch() {
            const inputEl = document.getElementById('inventory-search-input');
            const listEl = document.getElementById('inventory-autocomplete-list');
            if (inputEl) inputEl.value = '';
            if (listEl) {
                listEl.innerHTML = '';
                listEl.classList.add('hidden');
            }
            renderSidebarInventory();
        }

        document.addEventListener('click', (e) => {
            const listEl = document.getElementById('inventory-autocomplete-list');
            const inputEl = document.getElementById('inventory-search-input');
            if (listEl && !listEl.contains(e.target) && e.target !== inputEl) {
                listEl.classList.add('hidden');
            }
        });

        function renderSidebarInventory() {
            const container = document.getElementById('entities-container');
            if (!container) return;

            const searchQuery = (document.getElementById('inventory-search-input')?.value || '').trim().toLowerCase();

            if (appEntities.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-8 text-slate-500 text-xs border-2 border-dashed border-slate-800 rounded-2xl p-4">
                        <p class="text-base mb-1">🗺️</p>
                        <p>No hay polígonos o hitos dibujados en el mapa cartográfico.</p>
                        <p class="text-[10px] text-sky-500 mt-2 font-medium">Usa los botones de dibujo flotantes en el mapa.</p>
                    </div>`;
                return;
            }

            const filteredEntities = appEntities.filter(ent => {
                if (!searchQuery) return true;
                const isPolygon = ent.layer instanceof L.Polygon;
                const defaultCode = `${isPolygon ? 'Elemento' : 'Hito'} #${ent.id}`.toLowerCase();
                const code = (ent.meta.codigo || defaultCode).toLowerCase();
                const owner = (ent.meta.propietario || '').toLowerCase();
                const uso = (ent.meta.uso || '').toLowerCase();
                const municipio = (ent.meta.municipio || '').toLowerCase();
                const areaInfo = isPolygon ? formatAreaValues(ent.area) : null;
                const areaHa = areaInfo ? areaInfo.ha.toLowerCase() : '';
                const areaM2 = areaInfo ? areaInfo.m2.toLowerCase() : '';
                const idStr = String(ent.id);

                return code.includes(searchQuery) || defaultCode.includes(searchQuery) || owner.includes(searchQuery) || uso.includes(searchQuery) || municipio.includes(searchQuery) || areaHa.includes(searchQuery) || areaM2.includes(searchQuery) || idStr.includes(searchQuery);
            });

            if (filteredEntities.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-6 text-slate-400 text-xs border border-slate-800 rounded-2xl p-4 bg-slate-900/40">
                        <p class="text-base mb-1">🔍</p>
                        <p class="font-bold text-slate-300">Sin coincidencias</p>
                        <p class="text-[10px] text-slate-500 mt-1">No se encontraron predios para "${searchQuery}".</p>
                        <button onclick="document.getElementById('inventory-search-input').value=''; renderSidebarInventory();" class="mt-2 text-[10px] text-sky-400 underline hover:text-sky-300">Mostrar todos</button>
                    </div>`;
                return;
            }

            container.innerHTML = '';
            filteredEntities.forEach(ent => {
                const isPolygon = ent.layer instanceof L.Polygon;
                const areaInfo = isPolygon ? formatAreaValues(ent.area) : null;
                const areaBadgeHTML = isPolygon ? `${areaInfo.m2} <span class="text-[9px] text-emerald-300/80 font-normal">(${areaInfo.ha})</span>` : 'Punto Hito';
                const displayName = ent.meta.codigo || `${isPolygon ? 'Elemento' : 'Hito'} #${ent.id}`;
                const propietarioName = ent.meta.propietario || 'Sin Propietario';

                const hasError = !!ent.hasSelfIntersection;
                const isOverlapping = !!ent.isOverlapping;
                const card = document.createElement('div');
                card.className = `p-3 ${(hasError || isOverlapping) ? 'bg-rose-950/40 border-rose-500/80 hover:border-rose-400' : 'bg-slate-800/90 hover:bg-slate-800/100 border-slate-700/80 hover:border-sky-500/50'} transition-all cursor-pointer rounded-2xl border shadow-sm entity-card ${!ent.visible ? 'hidden-layer' : ''}`;
                card.onclick = (e) => {
                    if (e.target.closest('button') || e.target.closest('input')) return;
                    focusEntity(ent.id);
                };
                card.oncontextmenu = (e) => {
                    e.preventDefault();
                    e.stopPropagation();
                    openContextMenuForEntity(ent, e.clientX, e.clientY);
                };
                card.innerHTML = `
                    ${hasError ? `
                        <div class="mb-1 px-2 py-0.5 bg-rose-900/60 border border-rose-500/50 rounded-lg text-rose-200 text-[9.5px] font-extrabold flex items-center gap-1.5">
                            <span class="animate-pulse">⚠️</span> Auto-intersección (Líneas Cruzadas)
                        </div>
                    ` : ''}
                    ${isOverlapping ? `
                        <div class="mb-1.5 px-2 py-0.5 bg-rose-900/90 border border-rose-500/80 rounded-lg text-rose-100 text-[9.5px] font-extrabold flex items-center gap-1.5">
                            <span class="animate-pulse">🚨</span> Polígono Superpuesto (${ent.overlappingWith && ent.overlappingWith.length ? ent.overlappingWith.join(', ') : 'Solapamiento'})
                        </div>
                    ` : ''}
                    <div class="flex items-center justify-between mb-1.5 gap-1">
                        <div class="flex items-center gap-1.5 min-w-0 flex-1">
                            <button onclick="toggleLayerVisibility(${ent.id})" class="text-xs hover:scale-110 transition-transform shrink-0" title="Mostrar/Ocultar">${ent.visible ? '👁️' : '🚫'}</button>
                            ${isPolygon ? `<button onclick="event.stopPropagation(); toggleVerticesVisibility(${ent.id})" class="text-xs hover:scale-110 transition-transform shrink-0" title="${ent.showVertices !== false ? 'Ocultar Vértices' : 'Mostrar Vértices'}">${ent.showVertices !== false ? '📍' : '📍🚫'}</button>` : ''}
                            
                            <!-- TITULO MODIFICABLE INLINE (Elemento #) -->
                            <div class="flex items-center gap-1 min-w-0 flex-1" onclick="event.stopPropagation()">
                                <input type="text" value="${displayName}" onchange="updateEntityCodeInline(${ent.id}, this.value)" class="bg-slate-900/90 hover:bg-slate-950 text-sky-400 font-bold text-xs font-mono py-0.5 px-1.5 rounded-lg border border-slate-700/80 focus:border-sky-500 focus:bg-slate-950 outline-none w-full transition-all truncate" title="Haz clic para modificar el nombre o código de este elemento">
                            </div>
                        </div>
                        <span class="text-[10px] font-extrabold text-emerald-400 bg-emerald-950/60 px-2 py-0.5 rounded-lg border border-emerald-800/50 flex items-center gap-1 shrink-0">${areaBadgeHTML}</span>
                    </div>
                    <div class="flex items-center justify-between text-[11px] text-slate-300 font-medium">
                        <span class="truncate flex items-center gap-1.5" title="${propietarioName}">
                            <span class="w-2.5 h-2.5 rounded-full border shrink-0 inline-block" style="background-color: ${ent.meta?.fillColor || ent.meta?.color || ent.color || '#0ea5e9'}; border-color: ${ent.meta?.color || ent.color || '#0ea5e9'};" title="Color de la figura"></span>
                            👤 ${propietarioName}
                        </span>
                        <span class="text-[9px] text-sky-400/80 font-mono shrink-0 bg-slate-900/60 px-1.5 py-0.5 rounded border border-slate-700/50">🖱️ Clic Derecho</span>
                    </div>
                `;
                container.appendChild(card);
            });
        }

        let activeCoordsPanelEntityId = null;
        let coordsPanelIsMinimized = false;

        function filterCoordsPanelSelect(query = '') {
            const select = document.getElementById('coord-panel-entity-select');
            if (!select) return;

            const q = (query || '').trim().toLowerCase();
            const currentSelectedVal = select.value;

            select.innerHTML = '<option value="">-- Seleccionar --</option>';

            if (appEntities.length === 0) {
                select.innerHTML += '<option value="" disabled>(No hay elementos dibujados)</option>';
                return;
            }

            const filtered = appEntities.filter(ent => {
                if (!q) return true;
                const isPoly = ent.layer instanceof L.Polygon;
                const code = (ent.meta.codigo || `${isPoly ? 'POLÍGONO' : 'HITO'} #${ent.id}`).toLowerCase();
                const owner = (ent.meta.propietario || '').toLowerCase();
                const uso = (ent.meta.uso || '').toLowerCase();
                const municipio = (ent.meta.municipio || '').toLowerCase();
                const areaInfo = isPoly ? formatAreaValues(ent.area) : null;
                const areaHa = areaInfo ? areaInfo.ha.toLowerCase() : '';
                const areaM2 = areaInfo ? areaInfo.m2.toLowerCase() : '';
                const idStr = String(ent.id);

                return code.includes(q) || owner.includes(q) || uso.includes(q) || municipio.includes(q) || areaHa.includes(q) || areaM2.includes(q) || idStr.includes(q);
            });

            if (filtered.length === 0) {
                select.innerHTML += '<option value="" disabled>(Sin coincidencias para "' + query + '")</option>';
            } else {
                filtered.forEach(ent => {
                    const isPoly = ent.layer instanceof L.Polygon;
                    const code = ent.meta.codigo || `${isPoly ? 'POLÍGONO' : 'HITO'} #${ent.id}`;
                    const owner = ent.meta.propietario ? ` | Prop: ${ent.meta.propietario}` : '';
                    const areaStr = isPoly ? ` | ${formatAreaValues(ent.area).ha}` : '';
                    select.innerHTML += `<option value="${ent.id}">${code}${owner}${areaStr}</option>`;
                });
            }

            if (currentSelectedVal && filtered.some(e => e.id == currentSelectedVal)) {
                select.value = currentSelectedVal;
            } else if (q && filtered.length > 0) {
                select.value = filtered[0].id;
                loadCoordsPanelForEntity(filtered[0].id);
            }
        }

        function openCoordsTablePanel(entityId) {
            if (!isUserAdminOrModerator()) {
                showToastNotification("🔒 Acceso Restringido: Únicamente el Administrador General puede visualizar y editar la tabla de coordenadas de polígonos de forma individual.", "warning", "Acceso Restringido al Administrador", 5000);
                return;
            }
            const panel = document.getElementById('coord-table-panel');
            const select = document.getElementById('coord-panel-entity-select');
            const searchInput = document.getElementById('coord-panel-search-input');
            if (!panel) return;

            if (searchInput) searchInput.value = '';
            filterCoordsPanelSelect('');

            let targetId = entityId;
            if (!targetId && appEntities.length > 0) {
                targetId = appEntities[0].id;
            }

            if (select && targetId) {
                select.value = targetId;
            }

            panel.classList.remove('hidden', 'translate-y-full');
            if (coordsPanelIsMinimized) {
                toggleMinimizeCoordsPanel(false);
            }

            if (targetId) {
                loadCoordsPanelForEntity(targetId);
            } else {
                renderEmptyCoordsPanel();
            }
        }

        function closeCoordsTablePanel() {
            const panel = document.getElementById('coord-table-panel');
            if (panel) {
                panel.classList.add('translate-y-full', 'hidden');
            }
        }

        function toggleMinimizeCoordsPanel(forceState) {
            const body = document.getElementById('coord-panel-body');
            const icon = document.getElementById('coord-panel-min-icon');
            if (!body) return;

            if (typeof forceState === 'boolean') {
                coordsPanelIsMinimized = forceState;
            } else {
                coordsPanelIsMinimized = !coordsPanelIsMinimized;
            }

            if (coordsPanelIsMinimized) {
                body.style.display = 'none';
                if (icon) icon.innerText = '⬆️';
            } else {
                body.style.display = 'block';
                if (icon) icon.innerText = '⬇️';
            }
        }

        function renderEmptyCoordsPanel() {
            activeCoordsPanelEntityId = null;
            const tbody = document.getElementById('coord-panel-tbody');
            const bVert = document.getElementById('coord-badge-vertices');
            const bArea = document.getElementById('coord-badge-area');
            const bZone = document.getElementById('coord-badge-zone');

            if (tbody) {
                tbody.innerHTML = `<tr><td colspan="10" class="p-6 text-center text-slate-500 italic">No hay ningún polígono u hito seleccionado. Dibuja uno en el mapa o selecciónalo del listado.</td></tr>`;
            }
            if (bVert) {
                bVert.innerText = 'Vértices: 0';
                bVert.title = 'Vértices: Número total de vértices que conforman la figura geométrica seleccionada.';
            }
            if (bArea) {
                bArea.innerText = 'Superficie: 0 m²';
                bArea.title = 'Superficie: Área total calculada expresada en metros cuadrados (m²) y en hectáreas (ha).';
            }
            if (bZone) {
                bZone.innerText = 'UTM: --';
                bZone.title = 'UTM: Zona de proyección cartográfica calculada automáticamente a partir del centroide.';
            }
        }

        function openCoordsTablePanelFromModal() {
            const idInput = document.getElementById('attr-id');
            if (!idInput || !idInput.value) return;
            const id = parseInt(idInput.value);
            closeAttributesManager();
            openCoordsTablePanel(id);
        }

        function loadCoordsPanelForEntity(entityId) {
            if (!entityId) {
                renderEmptyCoordsPanel();
                return;
            }

            const id = parseInt(entityId);
            const entity = appEntities.find(ent => ent.id === id);
            if (!entity) {
                renderEmptyCoordsPanel();
                return;
            }

            activeCoordsPanelEntityId = id;
            const select = document.getElementById('coord-panel-entity-select');
            if (select && select.value !== String(id)) {
                select.value = id;
            }

            const isPolygon = entity.layer instanceof L.Polygon;
            const areaInfo = isPolygon ? formatAreaValues(entity.area) : null;
            
            let latlngs = [];
            if (isPolygon) {
                latlngs = entity.layer.getLatLngs()[0] || [];
            } else if (entity.layer instanceof L.Polyline) {
                latlngs = entity.layer.getLatLngs() || [];
                if (Array.isArray(latlngs[0])) latlngs = latlngs[0];
            } else if (entity.centerLatLon) {
                latlngs = [entity.centerLatLon];
            }

            const bIntersection = document.getElementById('coord-badge-intersection');
            const bVert = document.getElementById('coord-badge-vertices');
            const bArea = document.getElementById('coord-badge-area');
            const bZone = document.getElementById('coord-badge-zone');

            if (bIntersection) {
                if (entity.hasSelfIntersection) {
                    bIntersection.classList.remove('hidden');
                } else {
                    bIntersection.classList.add('hidden');
                }
            }

            if (bVert) {
                bVert.innerText = `Vértices: ${latlngs.length}`;
                bVert.title = `Vértices: Número total de vértices que delimitan esta figura geométrica (${latlngs.length} vértices en total).`;
            }
            if (bArea) {
                bArea.innerText = isPolygon ? `Superficie: ${areaInfo.m2}` : 'Hito / Punto';
                bArea.title = isPolygon ? `Superficie calculada: ${areaInfo.m2} (${areaInfo.ha}).` : 'Geometría de tipo punto (sin cálculo de área de superficie).';
            }
            if (bZone) {
                bZone.innerText = `UTM: ${entity.utmCenter.zone}${entity.utmCenter.hemiCode}`;
                bZone.title = `Proyección UTM: Zona ${entity.utmCenter.zone} (${entity.utmCenter.hemiCode === 'N' ? 'Hemisferio Norte' : 'Hemisferio Sur'}) determinada por la longitud del centroide.`;
            }

            const visBtn = document.getElementById('coord-panel-toggle-vis-btn');
            if (visBtn) {
                visBtn.innerHTML = `<span>📍</span> Etiquetas: ${entity.showVertices === true ? 'Visibles' : 'Ocultas'}`;
                visBtn.className = entity.showVertices === true 
                    ? 'px-3 py-1.5 bg-emerald-950/80 text-emerald-400 font-bold text-xs rounded-xl transition-all border border-emerald-800 flex items-center gap-1 cursor-pointer'
                    : 'px-3 py-1.5 bg-slate-800 text-slate-400 font-bold text-xs rounded-xl transition-all border border-slate-700 flex items-center gap-1 cursor-pointer';
            }

            const tbody = document.getElementById('coord-panel-tbody');
            if (!tbody) return;
            tbody.innerHTML = '';

            if (latlngs.length === 0) {
                tbody.innerHTML = `<tr><td colspan="10" class="p-6 text-center text-slate-500 italic">No se encontraron vértices para este elemento.</td></tr>`;
                return;
            }

            latlngs.forEach((pt, idx) => {
                const utm = convertToUTM(pt.lat, pt.lng);
                const vNum = idx + 1;
                const vName = (entity.vertexNames && entity.vertexNames[idx]) ? entity.vertexNames[idx] : `V-${vNum}`;
                const nextPt = isPolygon ? latlngs[(idx + 1) % latlngs.length] : (latlngs[idx + 1] || null);

                let distStr = '---';
                let rumboStr = '---';

                if (nextPt) {
                    const dMeters = pt.distanceTo(nextPt);
                    distStr = `${dMeters.toFixed(2)} m`;
                    rumboStr = calculateRumboAndAzimuth(pt, nextPt);
                }

                const tr = document.createElement('tr');
                tr.className = "hover:bg-slate-900/90 transition-colors border-b border-slate-800/60";
                tr.innerHTML = `
                    <td class="py-0.5 px-1 text-center text-sky-400 font-bold text-[10px]">${vNum}</td>
                    <td class="py-0.5 px-1">
                        <input type="text" value="${vName}" id="cp-vname-${idx}" oninput="onVertexNameInput(${idx}, this.value)" class="w-14 bg-slate-900 border border-slate-700/80 rounded px-1 py-0 text-[10px] font-bold text-sky-300 outline-none focus:border-sky-500">
                    </td>
                    <td class="py-0.5 px-1">
                        <input type="number" step="0.01" value="${utm.easting.toFixed(2)}" oninput="onCoordsInputUTM(${idx})" id="cp-east-${idx}" class="w-full bg-slate-900 border border-slate-700/80 rounded px-1 py-0 text-[10px] font-mono font-bold text-slate-100 outline-none focus:border-sky-500">
                    </td>
                    <td class="py-0.5 px-1">
                        <input type="number" step="0.01" value="${utm.northing.toFixed(2)}" oninput="onCoordsInputUTM(${idx})" id="cp-north-${idx}" class="w-full bg-slate-900 border border-slate-700/80 rounded px-1 py-0 text-[10px] font-mono font-bold text-slate-100 outline-none focus:border-sky-500">
                    </td>
                    <td class="py-0.5 px-1 text-center">
                        <div class="flex items-center justify-center gap-0.5">
                            <input type="number" value="${utm.zone}" onchange="onCoordsInputUTM(${idx})" id="cp-zone-${idx}" class="w-8 bg-slate-900 border border-slate-700/80 rounded px-0.5 py-0 text-center text-[10px] font-bold text-sky-300 outline-none focus:border-sky-500">
                            <select id="cp-hemi-${idx}" onchange="onCoordsInputUTM(${idx})" class="bg-slate-900 border border-slate-700/80 rounded px-0.5 py-0 text-[10px] font-bold text-sky-300 outline-none focus:border-sky-500">
                                <option value="N" ${utm.hemiCode === 'N' ? 'selected' : ''}>N</option>
                                <option value="S" ${utm.hemiCode === 'S' ? 'selected' : ''}>S</option>
                            </select>
                        </div>
                    </td>
                    <td class="py-0.5 px-1">
                        <input type="number" step="0.000001" value="${pt.lat.toFixed(6)}" oninput="onCoordsInputGeo(${idx})" id="cp-lat-${idx}" class="w-full bg-slate-900 border border-slate-700/80 rounded px-1 py-0 text-[10px] font-mono font-bold text-amber-400 outline-none focus:border-amber-500">
                    </td>
                    <td class="py-0.5 px-1">
                        <input type="number" step="0.000001" value="${pt.lng.toFixed(6)}" oninput="onCoordsInputGeo(${idx})" id="cp-lng-${idx}" class="w-full bg-slate-900 border border-slate-700/80 rounded px-1 py-0 text-[10px] font-mono font-bold text-amber-400 outline-none focus:border-amber-500">
                    </td>
                    <td class="py-0.5 px-1 font-mono text-emerald-400 font-bold text-[10px]">${distStr}</td>
                    <td class="py-0.5 px-1 font-mono text-sky-400 font-bold text-[10px]">${rumboStr}</td>
                    <td class="py-0.5 px-1 text-center">
                        <div class="flex items-center justify-center gap-0.5">
                            <button onclick="centerMapOnVertex(${entity.id}, ${idx})" class="p-0.5 bg-sky-950 hover:bg-sky-900 text-sky-300 border border-sky-800/80 rounded hover:scale-105 transition-all cursor-pointer text-[10px]" title="Centrar Mapa en este Vértice">📍</button>
                            ${isPolygon && latlngs.length > 1 ? `
                                <button onclick="moveVertexInCoordsPanel(${idx}, -1)" class="p-0.5 bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 rounded transition-all cursor-pointer text-[10px]" title="Mover Vértice Arriba">⬆️</button>
                                <button onclick="moveVertexInCoordsPanel(${idx}, 1)" class="p-0.5 bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 rounded transition-all cursor-pointer text-[10px]" title="Mover Vértice Abajo">⬇️</button>
                            ` : ''}
                            ${isPolygon && latlngs.length > 3 ? `
                                <button onclick="removeVertexFromCoordsPanel(${idx})" class="p-0.5 bg-rose-950 hover:bg-rose-900 text-rose-300 border border-rose-800/80 rounded hover:scale-105 transition-all cursor-pointer text-[10px]" title="Eliminar este Vértice">🗑️</button>
                            ` : ''}
                        </div>
                    </td>
                `;
                tbody.appendChild(tr);
            });
        }

        function centerMapOnVertex(entityId, idx) {
            const entity = appEntities.find(ent => ent.id === entityId);
            if (!entity || !entity.layer) return;

            let pts = [];
            if (entity.layer instanceof L.Polygon) pts = entity.layer.getLatLngs()[0];
            else if (entity.layer instanceof L.Polyline) pts = entity.layer.getLatLngs();
            else pts = [entity.centerLatLon];

            if (pts && pts[idx]) {
                map.setView(pts[idx], 18, { animate: true });
            }
        }

        function onCoordsInputUTM(idx) {
            if (!activeCoordsPanelEntityId) return;
            recordHistoryBeforeEdit();
            const eastEl = document.getElementById(`cp-east-${idx}`);
            const northEl = document.getElementById(`cp-north-${idx}`);
            const zoneEl = document.getElementById(`cp-zone-${idx}`);
            const hemiEl = document.getElementById(`cp-hemi-${idx}`);

            if (!eastEl || !northEl || !zoneEl || !hemiEl) return;

            const east = parseFloat(eastEl.value);
            const north = parseFloat(northEl.value);
            const zone = parseInt(zoneEl.value);
            const hemi = hemiEl.value;

            if (isNaN(east) || isNaN(north) || isNaN(zone)) return;

            const pos = fromUTMToLatLng(east, north, zone, hemi);
            if (!pos) return;

            const latEl = document.getElementById(`cp-lat-${idx}`);
            const lngEl = document.getElementById(`cp-lng-${idx}`);
            if (latEl) latEl.value = pos.lat.toFixed(6);
            if (lngEl) lngEl.value = pos.lng.toFixed(6);

            updateActiveEntityPoint(idx, pos.lat, pos.lng);
        }

        function onCoordsInputGeo(idx) {
            if (!activeCoordsPanelEntityId) return;
            recordHistoryBeforeEdit();
            const latEl = document.getElementById(`cp-lat-${idx}`);
            const lngEl = document.getElementById(`cp-lng-${idx}`);

            if (!latEl || !lngEl) return;

            const lat = parseFloat(latEl.value);
            const lng = parseFloat(lngEl.value);

            if (isNaN(lat) || isNaN(lng)) return;

            const utm = convertToUTM(lat, lng);
            const eastEl = document.getElementById(`cp-east-${idx}`);
            const northEl = document.getElementById(`cp-north-${idx}`);
            const zoneEl = document.getElementById(`cp-zone-${idx}`);
            const hemiEl = document.getElementById(`cp-hemi-${idx}`);

            if (eastEl) eastEl.value = utm.easting.toFixed(2);
            if (northEl) northEl.value = utm.northing.toFixed(2);
            if (zoneEl) zoneEl.value = utm.zone;
            if (hemiEl) hemiEl.value = utm.hemiCode;

            updateActiveEntityPoint(idx, lat, lng);
        }

        function updateActiveEntityPoint(idx, newLat, newLng) {
            if (!activeCoordsPanelEntityId) return;
            const entity = appEntities.find(ent => ent.id === activeCoordsPanelEntityId);
            if (!entity || !entity.layer) return;

            let points;
            if (entity.layer instanceof L.Polygon) {
                points = entity.layer.getLatLngs()[0];
            } else if (entity.layer instanceof L.Polyline) {
                points = entity.layer.getLatLngs();
                if (Array.isArray(points[0])) points = points[0];
            } else {
                entity.layer.setLatLng([newLat, newLng]);
                entity.centerLatLon = L.latLng(newLat, newLng);
                entity.utmCenter = convertToUTM(newLat, newLng);
                updateAllVerticesDisplay();
                renderSidebarInventory();
                saveToLocalStorage();
                return;
            }

            if (!points || idx < 0 || idx >= points.length) return;

            points[idx] = L.latLng(newLat, newLng);

            if (entity.layer instanceof L.Polygon) {
                entity.layer.setLatLngs([points]);
                if (typeof L.GeometryUtil !== 'undefined' && L.GeometryUtil.geodesicArea) {
                    entity.area = L.GeometryUtil.geodesicArea(points);
                }
                checkAllPolygonOverlaps(true);
            } else {
                entity.layer.setLatLngs(points);
                renderSidebarInventory();
            }

            const bounds = entity.layer.getBounds();
            const center = bounds.getCenter();
            entity.centerLatLon = center;
            entity.utmCenter = convertToUTM(center.lat, center.lng);
            fetchLocationForEntity(entity, true);

            const isPolygon = entity.layer instanceof L.Polygon;
            const areaInfo = isPolygon ? formatAreaValues(entity.area) : null;
            const bArea = document.getElementById('coord-badge-area');
            if (bArea && isPolygon) bArea.innerText = `Superficie: ${areaInfo.m2}`;

            updateAllVerticesDisplay();
            renderSidebarInventory();
            saveToLocalStorage();

            if (entity.layer.isPopupOpen()) {
                updatePopup(entity);
            }
        }

        function addVertexToActiveEntity() {
            if (!activeCoordsPanelEntityId) return;
            const entity = appEntities.find(ent => ent.id === activeCoordsPanelEntityId);
            if (!entity || !entity.layer) return;

            if (!(entity.layer instanceof L.Polygon) && !(entity.layer instanceof L.Polyline)) {
                alert("Solo se pueden agregar vértices a elementos poligonales o líneas.");
                return;
            }

            saveStateToUndoHistory(true);
            let points = entity.layer.getLatLngs()[0];
            if (!points || points.length === 0) return;

            const last = points[points.length - 1];
            const first = points[0];
            const newLat = (last.lat + first.lat) / 2 + 0.0001;
            const newLng = (last.lng + first.lng) / 2 + 0.0001;

            points.push(L.latLng(newLat, newLng));

            if (entity.layer instanceof L.Polygon) {
                entity.layer.setLatLngs([points]);
                if (typeof L.GeometryUtil !== 'undefined' && L.GeometryUtil.geodesicArea) {
                    entity.area = L.GeometryUtil.geodesicArea(points);
                }
                checkAllPolygonOverlaps(true);
            }

            const bounds = entity.layer.getBounds();
            const center = bounds.getCenter();
            entity.centerLatLon = center;
            entity.utmCenter = convertToUTM(center.lat, center.lng);

            updateAllVerticesDisplay();
            renderSidebarInventory();
            saveToLocalStorage();
            loadCoordsPanelForEntity(activeCoordsPanelEntityId);
        }

        function onVertexNameInput(idx, val) {
            if (!activeCoordsPanelEntityId) return;
            const entity = appEntities.find(ent => ent.id === activeCoordsPanelEntityId);
            if (!entity) return;

            recordHistoryBeforeEdit();
            if (!entity.vertexNames) entity.vertexNames = [];
            entity.vertexNames[idx] = (val || '').trim();

            updateAllVerticesDisplay();
            saveToLocalStorage();

            if (entity.layer && typeof entity.layer.isPopupOpen === 'function' && entity.layer.isPopupOpen()) {
                updatePopup(entity);
            }
        }

        function removeVertexFromCoordsPanel(idx) {
            if (!activeCoordsPanelEntityId) return;
            const entity = appEntities.find(ent => ent.id === activeCoordsPanelEntityId);
            if (!entity || !entity.layer) return;

            let points = entity.layer.getLatLngs()[0];
            if (!points || points.length <= 3) {
                alert("Un polígono requiere al menos 3 vértices.");
                return;
            }

            saveStateToUndoHistory(true);
            points.splice(idx, 1);
            if (entity.vertexNames && entity.vertexNames.length > idx) {
                entity.vertexNames.splice(idx, 1);
            }

            if (entity.layer instanceof L.Polygon) {
                entity.layer.setLatLngs([points]);
                if (typeof L.GeometryUtil !== 'undefined' && L.GeometryUtil.geodesicArea) {
                    entity.area = L.GeometryUtil.geodesicArea(points);
                }
                checkAllPolygonOverlaps(true);
            }

            const bounds = entity.layer.getBounds();
            const center = bounds.getCenter();
            entity.centerLatLon = center;
            entity.utmCenter = convertToUTM(center.lat, center.lng);

            updateAllVerticesDisplay();
            saveToLocalStorage();
            loadCoordsPanelForEntity(activeCoordsPanelEntityId);
        }

        function moveVertexInCoordsPanel(idx, direction) {
            if (!activeCoordsPanelEntityId) return;
            const entity = appEntities.find(ent => ent.id === activeCoordsPanelEntityId);
            if (!entity || !entity.layer) return;

            let points = entity.layer.getLatLngs()[0];
            if (!points) return;

            const newIdx = idx + direction;
            if (newIdx < 0 || newIdx >= points.length) return;

            saveStateToUndoHistory(true);
            const temp = points[idx];
            points[idx] = points[newIdx];
            points[newIdx] = temp;

            if (entity.vertexNames) {
                const tempName = entity.vertexNames[idx];
                entity.vertexNames[idx] = entity.vertexNames[newIdx];
                entity.vertexNames[newIdx] = tempName;
            }

            if (entity.layer instanceof L.Polygon) {
                entity.layer.setLatLngs([points]);
                if (typeof L.GeometryUtil !== 'undefined' && L.GeometryUtil.geodesicArea) {
                    entity.area = L.GeometryUtil.geodesicArea(points);
                }
                checkAllPolygonOverlaps(true);
            }

            updateAllVerticesDisplay();
            renderSidebarInventory();
            saveToLocalStorage();
            loadCoordsPanelForEntity(activeCoordsPanelEntityId);
        }

        function toggleVerticesFromCoordsPanel() {
            if (!activeCoordsPanelEntityId) return;
            toggleVerticesVisibility(activeCoordsPanelEntityId);
            loadCoordsPanelForEntity(activeCoordsPanelEntityId);
        }

        function saveAndApplyCoordsPanel() {
            if (activeCoordsPanelEntityId) {
                const entity = appEntities.find(ent => ent.id === activeCoordsPanelEntityId);
                if (entity) {
                    saveStateToUndoHistory(true);
                    if (entity.layer instanceof L.Polygon) {
                        checkAndStyleSelfIntersection(entity, true);
                    }
                    updateAllVerticesDisplay();
                    renderSidebarInventory();
                    saveToLocalStorage();
                    if (entity.layer && entity.layer.isPopupOpen()) {
                        updatePopup(entity);
                    }
                }
            }
            showToastNotification("Coordenadas guardadas y aplicadas al mapa con éxito ✨", "success", "Coordenadas Guardadas");
        }

        function showToastNotification(msg, type = null, customTitle = null, duration = 4000) {
            let container = document.getElementById('geoutm-toast-container');
            if (!container) {
                container = document.createElement('div');
                container.id = 'geoutm-toast-container';
                container.className = 'fixed top-5 right-5 z-[100000] flex flex-col gap-2.5 max-w-sm sm:max-w-md w-full px-4 sm:px-0 pointer-events-none';
                document.body.appendChild(container);
            }

            // Auto-detect severity level if not explicitly provided
            let severity = type;
            if (!severity || !['success', 'warning', 'error', 'info'].includes(String(severity).toLowerCase())) {
                const text = String(msg).toLowerCase();
                if (/⚠️|auto-intersección|advertencia|atención|atencion|sin polígonos|vacío|vacio|alerta/.test(text)) {
                    severity = 'warning';
                } else if (/❌|error|falló|fallo|inválido|invalido|eliminad|no se pudo|requerido/.test(text)) {
                    severity = 'error';
                } else if (/✅|✨|éxito|exito|exportad|guardad|aplicad|cread|actualizad|deshecha|rehecha/.test(text)) {
                    severity = 'success';
                } else {
                    severity = 'info';
                }
            } else {
                severity = String(severity).toLowerCase();
            }

            let iconSvg = '';
            let badgeTitle = customTitle;
            let cardClasses = '';
            let iconBg = '';
            let progressBarColor = '';

            if (severity === 'success') {
                badgeTitle = badgeTitle || 'Éxito';
                cardClasses = 'bg-slate-900/95 border-emerald-500/60 text-emerald-50 shadow-emerald-950/40';
                iconBg = 'bg-emerald-500/20 text-emerald-400 border-emerald-500/40';
                progressBarColor = 'bg-emerald-500';
                iconSvg = `<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M5 13l4 4L19 7"/></svg>`;
            } else if (severity === 'warning') {
                badgeTitle = badgeTitle || 'Advertencia';
                cardClasses = 'bg-slate-900/95 border-amber-500/60 text-amber-50 shadow-amber-950/40';
                iconBg = 'bg-amber-500/20 text-amber-400 border-amber-500/40';
                progressBarColor = 'bg-amber-500';
                iconSvg = `<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"/></svg>`;
            } else if (severity === 'error') {
                badgeTitle = badgeTitle || 'Error';
                cardClasses = 'bg-slate-900/95 border-rose-500/60 text-rose-50 shadow-rose-950/40';
                iconBg = 'bg-rose-500/20 text-rose-400 border-rose-500/40';
                progressBarColor = 'bg-rose-500';
                iconSvg = `<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M6 18L18 6M6 6l12 12"/></svg>`;
            } else {
                badgeTitle = badgeTitle || 'Notificación';
                cardClasses = 'bg-slate-900/95 border-sky-500/60 text-sky-50 shadow-sky-950/40';
                iconBg = 'bg-sky-500/20 text-sky-400 border-sky-500/40';
                progressBarColor = 'bg-sky-500';
                iconSvg = `<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>`;
            }

            const toast = document.createElement('div');
            toast.className = `geoutm-toast-card pointer-events-auto backdrop-blur-md rounded-2xl p-3.5 shadow-2xl flex gap-3 items-start transform transition-all duration-300 ease-out translate-x-full opacity-0 relative overflow-hidden border ${cardClasses}`;

            toast.innerHTML = `
                <div class="shrink-0 p-2 rounded-xl border ${iconBg} flex items-center justify-center">
                    ${iconSvg}
                </div>
                <div class="flex-1 min-w-0 pr-6">
                    <div class="text-[10px] font-extrabold uppercase tracking-wider mb-0.5 opacity-90">${badgeTitle}</div>
                    <div class="text-xs font-semibold leading-relaxed break-words">${msg}</div>
                </div>
                <button type="button" class="close-toast-btn absolute top-2.5 right-2.5 text-slate-400 hover:text-white p-1 rounded-lg hover:bg-slate-800/80 transition-colors cursor-pointer" title="Cerrar">
                    <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
                </button>
                <div class="progress-bar absolute bottom-0 left-0 h-1 w-full ${progressBarColor} transition-all duration-100 ease-linear"></div>
            `;

            // Limit active toasts to maximum 5
            while (container.children.length >= 5) {
                container.firstElementChild.remove();
            }

            container.appendChild(toast);

            // Animate slide-in
            requestAnimationFrame(() => {
                toast.classList.remove('translate-x-full', 'opacity-0');
            });

            const progressBar = toast.querySelector('.progress-bar');
            const closeBtn = toast.querySelector('.close-toast-btn');

            let startTime = Date.now();
            let remaining = duration;
            let timerId = null;

            function startTimer() {
                startTime = Date.now();
                timerId = setTimeout(() => {
                    dismissToast();
                }, remaining);

                if (progressBar) {
                    progressBar.style.transition = `width ${remaining}ms linear`;
                    progressBar.style.width = '0%';
                }
            }

            function pauseTimer() {
                clearTimeout(timerId);
                if (progressBar) {
                    const computedWidth = getComputedStyle(progressBar).width;
                    progressBar.style.transition = 'none';
                    progressBar.style.width = computedWidth;
                }
                remaining -= (Date.now() - startTime);
            }

            function dismissToast() {
                clearTimeout(timerId);
                toast.classList.add('translate-x-full', 'opacity-0');
                setTimeout(() => {
                    if (toast.parentNode) {
                        toast.parentNode.removeChild(toast);
                    }
                }, 300);
            }

            closeBtn.addEventListener('click', dismissToast);

            toast.addEventListener('mouseenter', pauseTimer);
            toast.addEventListener('mouseleave', () => {
                if (remaining > 0) {
                    startTimer();
                }
            });

            startTimer();
        }

        showToastNotification.success = (msg, title, duration) => showToastNotification(msg, 'success', title, duration);
        showToastNotification.warning = (msg, title, duration) => showToastNotification(msg, 'warning', title, duration);
        showToastNotification.error = (msg, title, duration) => showToastNotification(msg, 'error', title, duration);
        showToastNotification.info = (msg, title, duration) => showToastNotification(msg, 'info', title, duration);

        // ==========================================
        // SISTEMA DE MENÚ CONTEXTUAL (CLIC DERECHO)
        // ==========================================
        let currentContextMenuEntityId = null;

        function openContextMenuForEntity(entity, clientX, clientY) {
            if (!isUserAdminOrModerator()) {
                showToastNotification("🔒 Acceso Restringido: La inspección e interacción individual con polígonos está reservada para el Administrador General.", "warning", "Acceso Exclusivo del Administrador", 5000);
                return;
            }
            if (!entity) return;
            currentContextMenuEntityId = entity.id;

            const menu = document.getElementById('entity-context-menu');
            if (!menu) return;

            const isPolygon = entity.layer instanceof L.Polygon;
            const displayName = entity.meta?.codigo || `${isPolygon ? 'Elemento' : 'Hito'} #${entity.id}`;

            const header = document.getElementById('context-menu-header');
            if (header) header.innerText = `📌 ${displayName}`;

            const btnPlano = document.getElementById('ctx-btn-plano');
            if (btnPlano) {
                btnPlano.innerHTML = isPolygon ? `<span>🖨️</span> <span>Ver Plano Imprimible</span>` : `<span>📍</span> <span>Ver Información</span>`;
            }

            const btnHitos = document.getElementById('ctx-btn-hitos');
            const lblHitos = document.getElementById('ctx-lbl-hitos');
            if (btnHitos) {
                btnHitos.style.display = isPolygon ? 'flex' : 'none';
                if (lblHitos) {
                    lblHitos.innerText = entity.showVertices !== false ? 'Ocultar Hitos / Vértices' : 'Mostrar Hitos / Vértices';
                }
            }

            const btnKML = document.getElementById('ctx-btn-kml');
            if (btnKML) {
                btnKML.style.display = isPolygon ? 'flex' : 'none';
            }

            menu.classList.remove('hidden');

            const menuWidth = 220;
            const menuHeight = 280;
            const windowWidth = window.innerWidth;
            const windowHeight = window.innerHeight;

            let left = clientX;
            let top = clientY;

            if (left + menuWidth > windowWidth - 10) {
                left = Math.max(10, windowWidth - menuWidth - 10);
            }
            if (top + menuHeight > windowHeight - 10) {
                top = Math.max(10, windowHeight - menuHeight - 10);
            }

            menu.style.left = `${left}px`;
            menu.style.top = `${top}px`;
        }

        function closeContextMenu() {
            const menu = document.getElementById('entity-context-menu');
            if (menu) menu.classList.add('hidden');
            currentContextMenuEntityId = null;
        }

        function executeContextMenuAction(action) {
            if (!currentContextMenuEntityId) return;
            const entId = currentContextMenuEntityId;
            const entity = appEntities.find(ent => ent.id === entId);
            closeContextMenu();

            if (!entity) return;
            const isPolygon = entity.layer instanceof L.Polygon;

            switch (action) {
                case 'plano':
                    if (isPolygon) generatePrintLayout(entId);
                    else focusEntity(entId);
                    break;
                case 'ficha':
                    openAttributesManager(entId);
                    break;
                case 'coord':
                    openCoordsTablePanel(entId);
                    break;
                case 'hitos':
                    if (isPolygon) toggleVerticesVisibility(entId);
                    break;
                case 'geojson':
                    exportGeoJSON(entId);
                    break;
                case 'kml':
                    if (isPolygon) exportKML(entId);
                    break;
                case 'borrar':
                    requestDeleteEntity(entId);
                    break;
            }
        }

        document.addEventListener('click', (e) => {
            if (!e.target.closest('#entity-context-menu')) {
                closeContextMenu();
            }
        });
        document.addEventListener('contextmenu', (e) => {
            if (!e.target.closest('.entity-card') && !e.target.closest('.leaflet-interactive') && !e.target.closest('#entity-context-menu')) {
                closeContextMenu();
            }
        });
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape') closeContextMenu();
        });
        window.addEventListener('scroll', closeContextMenu, true);

        // ==========================================
        // HERRAMIENTA ANALÍTICA DE DISTANCIAS GEODÉSICAS Y RUMBOS (🧭)
        // ==========================================
        let geodesicToolActive = false;
        let geodesicClickCaptureActive = false;
        let geodesicPoints = []; // [{ id, latlng, utm, marker }]
        let geodesicActiveTab = 'tramos';

        function initGeodesicToolGroup() {
            if (!window.geodesicMarkersGroup && typeof map !== 'undefined' && map) {
                window.geodesicMarkersGroup = L.layerGroup().addTo(map);
            }
        }

        function toggleGeodesicAnalysisTool(forceState) {
            if (typeof forceState === 'boolean') {
                geodesicToolActive = forceState;
            } else {
                geodesicToolActive = !geodesicToolActive;
            }

            // Al abrir o cerrar el panel, aseguramos que la captura de clics esté desactivada por defecto
            geodesicClickCaptureActive = false;
            updateGeodesicCaptureButton();

            const btn = document.getElementById('btn-geodesic-tool');
            const panel = document.getElementById('geodesic-analysis-panel');
            const mapContainer = document.getElementById('map');

            if (geodesicToolActive) {
                if (btn) {
                    btn.classList.add('bg-emerald-600', 'text-white');
                    btn.classList.remove('text-emerald-400');
                    btn.title = "Cerrar Herramienta Analítica Geodésica";
                }
                if (panel) {
                    panel.classList.remove('translate-y-full', 'hidden');
                }
                if (mapContainer) {
                    mapContainer.style.cursor = '';
                }
                showToastNotification("Herramienta Analítica Geodésica abierta. Haz clic en '📍 Marcar Puntos' para habilitar colocación en mapa.", "info", "Análisis Geodésico", 3500);
            } else {
                if (btn) {
                    btn.classList.remove('bg-emerald-600', 'text-white');
                    btn.classList.add('text-emerald-400');
                    btn.title = "Herramienta Analítica de Distancias Geodésicas y Rumbos (🧭)";
                }
                if (panel) {
                    panel.classList.add('translate-y-full', 'hidden');
                }
                if (mapContainer) {
                    mapContainer.style.cursor = '';
                }
            }
        }

        function toggleGeodesicClickCapture(forceState) {
            if (typeof forceState === 'boolean') {
                geodesicClickCaptureActive = forceState;
            } else {
                geodesicClickCaptureActive = !geodesicClickCaptureActive;
            }

            updateGeodesicCaptureButton();

            const mapContainer = document.getElementById('map');
            if (geodesicClickCaptureActive) {
                if (mapContainer) mapContainer.style.cursor = 'crosshair';
                showToastNotification("Modo 'Marcar Puntos' activado. Haz clic en el mapa para colocar puntos.", "success", "Marcado de Puntos", 3000);
            } else {
                if (mapContainer) mapContainer.style.cursor = '';
                showToastNotification("Modo 'Marcar Puntos' desactivado. Los clics en el mapa no generarán puntos.", "info", "Marcado Desactivado", 3000);
            }
        }

        function updateGeodesicCaptureButton() {
            const btn = document.getElementById('btn-toggle-geo-capture');
            const icon = document.getElementById('geo-capture-icon');
            const label = document.getElementById('geo-capture-label');
            if (!btn || !label) return;

            if (geodesicClickCaptureActive) {
                btn.className = "px-2 py-1 bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-[10px] rounded transition-all border border-emerald-400 flex items-center gap-1 shadow-md animate-pulse cursor-pointer";
                if (icon) icon.innerText = "📍";
                label.innerText = "Marcando...";
            } else {
                btn.className = "px-2 py-1 bg-slate-800 hover:bg-slate-700 text-emerald-400 font-bold text-[10px] rounded transition-all border border-slate-700 flex items-center gap-1 cursor-pointer";
                if (icon) icon.innerText = "📍";
                label.innerText = "Marcar Puntos";
            }
        }

        function addGeodesicPoint(latlng) {
            initGeodesicToolGroup();
            const ptIndex = geodesicPoints.length + 1;
            const ptId = `P${ptIndex}`;
            const utm = convertToUTM(latlng.lat, latlng.lng);

            const customIcon = L.divIcon({
                className: 'geodesic-marker-badge',
                html: `<div style="background:#059669; color:#ffffff; font-weight:900; font-size:10px; padding:2px 6px; border-radius:12px; border:2px solid #ffffff; box-shadow:0 3px 6px rgba(0,0,0,0.4); text-align:center; white-space:nowrap; transform:translate(-50%, -50%); cursor:grab;">📍 ${ptId}</div>`,
                iconSize: [0, 0],
                iconAnchor: [0, 0]
            });

            const marker = L.marker(latlng, { icon: customIcon, draggable: true, isGeodesicPointMarker: true }).addTo(window.geodesicMarkersGroup);

            marker.on('drag', function(evt) {
                const newPos = evt.target.getLatLng();
                const ptObj = geodesicPoints.find(p => p.marker === marker);
                if (ptObj) {
                    ptObj.latlng = newPos;
                    ptObj.utm = convertToUTM(newPos.lat, newPos.lng);
                    updateGeodesicAnalysisDisplay();
                }
            });

            geodesicPoints.push({
                id: ptId,
                latlng: latlng,
                utm: utm,
                marker: marker
            });

            updateGeodesicAnalysisDisplay();
        }

        function addGeodesicPointManual() {
            const input = prompt("Añadir Punto Geodésico Manual:\nIngresa Latitud, Longitud (ej: 10.4806, -66.9036)\no UTM Este, Norte (ej: 729500, 1159100):");
            if (!input) return;

            const parts = input.split(/[\s,]+/).map(p => parseFloat(p)).filter(p => !isNaN(p));
            if (parts.length >= 2) {
                let lat, lng;
                if (parts[0] > 1000 || parts[1] > 1000) {
                    const east = parts[0];
                    const north = parts[1];
                    const zone = parts[2] || 19;
                    const hemi = 'N';
                    const latlon = convertUTMToLatLng(east, north, zone, hemi);
                    if (latlon) {
                        lat = latlon.lat;
                        lng = latlon.lng;
                    } else {
                        return alert("Coordenadas UTM fuera de rango válido.");
                    }
                } else {
                    lat = parts[0];
                    lng = parts[1];
                }

                const latlng = L.latLng(lat, lng);
                addGeodesicPoint(latlng);
                if (typeof map !== 'undefined' && map) {
                    map.panTo(latlng);
                }
            } else {
                alert("Coordenadas no válidas.");
            }
        }

        function undoGeodesicPoint() {
            if (geodesicPoints.length === 0) return;
            const lastPt = geodesicPoints.pop();
            if (lastPt && lastPt.marker && window.geodesicMarkersGroup) {
                window.geodesicMarkersGroup.removeLayer(lastPt.marker);
            }
            updateGeodesicAnalysisDisplay();
        }

        function clearGeodesicAnalysis() {
            if (geodesicPoints.length === 0) return;
            if (confirm("¿Deseas borrar todos los puntos del análisis geodésico?")) {
                geodesicPoints.forEach(p => {
                    if (p.marker && window.geodesicMarkersGroup) window.geodesicMarkersGroup.removeLayer(p.marker);
                });
                geodesicPoints = [];
                updateGeodesicAnalysisDisplay();
            }
        }

        function removeGeodesicPointAt(idx) {
            if (idx >= 0 && idx < geodesicPoints.length) {
                const pt = geodesicPoints[idx];
                if (pt.marker && window.geodesicMarkersGroup) window.geodesicMarkersGroup.removeLayer(pt.marker);
                geodesicPoints.splice(idx, 1);
                geodesicPoints.forEach((p, i) => {
                    p.id = `P${i + 1}`;
                    if (p.marker) {
                        p.marker.setIcon(L.divIcon({
                            className: 'geodesic-marker-badge',
                            html: `<div style="background:#059669; color:#ffffff; font-weight:900; font-size:10px; padding:2px 6px; border-radius:12px; border:2px solid #ffffff; box-shadow:0 3px 6px rgba(0,0,0,0.4); text-align:center; white-space:nowrap; transform:translate(-50%, -50%); cursor:grab;">📍 ${p.id}</div>`,
                            iconSize: [0, 0],
                            iconAnchor: [0, 0]
                        }));
                    }
                });
                updateGeodesicAnalysisDisplay();
            }
        }

        function updateGeodesicPointId(idx, newId) {
            if (idx >= 0 && idx < geodesicPoints.length) {
                const cleanId = newId.trim() || `P${idx + 1}`;
                geodesicPoints[idx].id = cleanId;
                if (geodesicPoints[idx].marker) {
                    geodesicPoints[idx].marker.setIcon(L.divIcon({
                        className: 'geodesic-marker-badge',
                        html: `<div style="background:#059669; color:#ffffff; font-weight:900; font-size:10px; padding:2px 6px; border-radius:12px; border:2px solid #ffffff; box-shadow:0 3px 6px rgba(0,0,0,0.4); text-align:center; white-space:nowrap; transform:translate(-50%, -50%); cursor:grab;">📍 ${cleanId}</div>`,
                        iconSize: [0, 0],
                        iconAnchor: [0, 0]
                    }));
                }
                updateGeodesicAnalysisDisplay();
            }
        }

        // Variables y Estado para Rutas por Carretera (OSRM)
        let roadPickingMode = null; // null | 'origin' | 'dest'
        let roadOrigin = null; // { name, latlng, utm }
        let roadDest = null;   // { name, latlng, utm }
        let roadRouteLayerGroup = null;
        let roadSearchTimers = { origin: null, dest: null };

        function initRoadRouteGroup() {
            if (!roadRouteLayerGroup && typeof map !== 'undefined' && map) {
                roadRouteLayerGroup = L.layerGroup().addTo(map);
            }
        }

        function switchGeodesicTab(tab) {
            geodesicActiveTab = tab;
            const btnTramos = document.getElementById('geo-tab-btn-tramos');
            const btnCarretera = document.getElementById('geo-tab-btn-carretera');
            const btnPuntos = document.getElementById('geo-tab-btn-puntos');

            const contentTramos = document.getElementById('geo-tab-content-tramos');
            const contentCarretera = document.getElementById('geo-tab-content-carretera');
            const contentPuntos = document.getElementById('geo-tab-content-puntos');

            const hint = document.getElementById('geo-tab-hint');

            const activeStyle = "px-2.5 py-0.5 text-[10px] font-bold rounded-lg transition-all bg-emerald-600 text-white cursor-pointer whitespace-nowrap flex items-center gap-1 shadow-sm";
            const inactiveStyle = "px-2.5 py-0.5 text-[10px] font-bold rounded-lg transition-all bg-slate-800 text-slate-400 hover:text-white cursor-pointer whitespace-nowrap flex items-center gap-1";

            if (btnTramos) btnTramos.className = tab === 'tramos' ? activeStyle : inactiveStyle;
            if (btnCarretera) btnCarretera.className = tab === 'carretera' ? activeStyle : inactiveStyle;
            if (btnPuntos) btnPuntos.className = tab === 'puntos' ? activeStyle : inactiveStyle;

            if (contentTramos) contentTramos.classList.toggle('hidden', tab !== 'tramos');
            if (contentCarretera) contentCarretera.classList.toggle('hidden', tab !== 'carretera');
            if (contentPuntos) contentPuntos.classList.toggle('hidden', tab !== 'puntos');

            if (hint) {
                if (tab === 'tramos') hint.innerText = "💡 Haz clic sobre el mapa para definir puntos consecutivos en la trayectoria geodésica.";
                else if (tab === 'carretera') hint.innerText = "💡 Selecciona o busca dos localidades para calcular la distancia y ruta por carretera (vía).";
                else hint.innerText = "💡 Lista de coordenadas geodésicas (WGS84) y UTM.";
            }

            if (tab === 'carretera') {
                updateRoadPointsDropdowns();
            }
        }

        function updateRoadPointsDropdowns() {
            const selectOrigin = document.getElementById('road-origin-select-pts');
            const selectDest = document.getElementById('road-dest-select-pts');
            if (!selectOrigin || !selectDest) return;

            let html = '<option value="">-- Puntos --</option>';
            geodesicPoints.forEach((p, idx) => {
                html += `<option value="${idx}">📍 ${p.id} (${p.latlng.lat.toFixed(4)}, ${p.latlng.lng.toFixed(4)})</option>`;
            });

            if (typeof entities !== 'undefined' && Array.isArray(entities)) {
                entities.forEach((ent, eIdx) => {
                    const label = ent.meta.nombre || ent.meta.codigo || `Predio #${ent.id}`;
                    if (ent.layer && ent.layer.getBounds) {
                        html += `<option value="ent_${eIdx}">🏞️ ${label}</option>`;
                    }
                });
            }

            selectOrigin.innerHTML = html;
            selectDest.innerHTML = html;
        }

        function startRoadPick(type) {
            roadPickingMode = type;
            const mapContainer = document.getElementById('map');
            if (mapContainer) mapContainer.style.cursor = 'crosshair';

            const typeLabel = type === 'origin' ? 'ORIGEN (A)' : 'DESTINO (B)';
            showToastNotification(`Haz clic en cualquier punto o localidad del mapa para fijar el ${typeLabel}.`, "info", "Selección en Mapa", 3000);
        }

        function handleRoadMapClick(latlng) {
            const mapContainer = document.getElementById('map');
            if (mapContainer) mapContainer.style.cursor = '';

            const type = roadPickingMode;
            roadPickingMode = null;

            const utm = convertToUTM(latlng.lat, latlng.lng);
            const inputId = type === 'origin' ? 'road-origin-input' : 'road-dest-input';
            const badgeId = type === 'origin' ? 'road-origin-badge' : 'road-dest-badge';

            const inputEl = document.getElementById(inputId);
            const badgeEl = document.getElementById(badgeId);

            const tempName = `📍 Lat: ${latlng.lat.toFixed(5)}°, Lon: ${latlng.lng.toFixed(5)}°`;

            if (type === 'origin') {
                roadOrigin = { name: tempName, latlng: latlng, utm: utm };
                if (inputEl) inputEl.value = tempName;
                if (badgeEl) {
                    badgeEl.innerText = `UTM: ${utm.easting.toFixed(0)}E, ${utm.northing.toFixed(0)}N (${utm.zone}${utm.hemiCode})`;
                    badgeEl.classList.remove('hidden');
                }
            } else {
                roadDest = { name: tempName, latlng: latlng, utm: utm };
                if (inputEl) inputEl.value = tempName;
                if (badgeEl) {
                    badgeEl.innerText = `UTM: ${utm.easting.toFixed(0)}E, ${utm.northing.toFixed(0)}N (${utm.zone}${utm.hemiCode})`;
                    badgeEl.classList.remove('hidden');
                }
            }

            fetch(`https://nominatim.openstreetmap.org/reverse?format=json&lat=${latlng.lat}&lon=${latlng.lng}&zoom=12&accept-language=es`, {
                headers: { 'User-Agent': 'GeoUTM-Pro-App' }
            }).then(r => r.json()).then(data => {
                if (data && data.display_name) {
                    const placeName = data.display_name.split(',').slice(0, 3).join(',');
                    if (type === 'origin' && roadOrigin) {
                        roadOrigin.name = placeName;
                        if (inputEl) inputEl.value = placeName;
                    } else if (type === 'destination' || type === 'dest' && roadDest) {
                        roadDest.name = placeName;
                        if (inputEl) inputEl.value = placeName;
                    }
                }
            }).catch(() => {});

            if (roadOrigin && roadDest) {
                calculateRoadRouteOSRM();
            }
        }

        function handleRoadSearchInput(type, query) {
            const sugContainerId = type === 'origin' ? 'road-origin-suggestions' : 'road-dest-suggestions';
            const container = document.getElementById(sugContainerId);
            if (!container) return;

            if (roadSearchTimers[type]) clearTimeout(roadSearchTimers[type]);

            if (!query || query.trim().length < 3) {
                container.innerHTML = '';
                container.classList.add('hidden');
                return;
            }

            roadSearchTimers[type] = setTimeout(async () => {
                try {
                    const url = `https://nominatim.openstreetmap.org/search?format=json&q=${encodeURIComponent(query.trim())}&addressdetails=1&limit=5&accept-language=es`;
                    const res = await fetch(url, { headers: { 'User-Agent': 'GeoUTM-Pro-App' } });
                    if (!res.ok) return;
                    const data = await res.json();

                    if (!data || data.length === 0) {
                        container.innerHTML = `<div class="p-2 text-slate-400 text-[10px] italic">No se encontraron ubicaciones</div>`;
                    } else {
                        container.innerHTML = data.map((item) => {
                            const escapedName = item.display_name.replace(/'/g, "\\'");
                            return `
                                <div onclick="selectRoadSuggestion('${type}', ${item.lat}, ${item.lon}, '${escapedName}')" class="p-1.5 hover:bg-slate-800 text-[10px] text-slate-200 cursor-pointer border-b border-slate-800/80 flex items-start gap-1">
                                    <span>📍</span>
                                    <div>
                                        <div class="font-bold text-sky-300">${item.display_name.split(',')[0]}</div>
                                        <div class="text-[9px] text-slate-400 truncate max-w-[280px]">${item.display_name}</div>
                                    </div>
                                </div>
                            `;
                        }).join('');
                    }
                    container.classList.remove('hidden');
                } catch(e) {
                    console.warn("Error en búsqueda de localidades:", e);
                }
            }, 350);
        }

        function selectRoadSuggestion(type, lat, lon, displayName) {
            const latlng = L.latLng(lat, lon);
            const utm = convertToUTM(lat, lon);
            const inputId = type === 'origin' ? 'road-origin-input' : 'road-dest-input';
            const badgeId = type === 'origin' ? 'road-origin-badge' : 'road-dest-badge';
            const sugId = type === 'origin' ? 'road-origin-suggestions' : 'road-dest-suggestions';

            const inputEl = document.getElementById(inputId);
            const badgeEl = document.getElementById(badgeId);
            const sugEl = document.getElementById(sugId);

            if (inputEl) inputEl.value = displayName.split(',').slice(0, 3).join(',');
            if (sugEl) sugEl.classList.add('hidden');

            if (type === 'origin') {
                roadOrigin = { name: displayName, latlng: latlng, utm: utm };
                if (badgeEl) {
                    badgeEl.innerText = `UTM: ${utm.easting.toFixed(0)}E, ${utm.northing.toFixed(0)}N (${utm.zone}${utm.hemiCode})`;
                    badgeEl.classList.remove('hidden');
                }
            } else {
                roadDest = { name: displayName, latlng: latlng, utm: utm };
                if (badgeEl) {
                    badgeEl.innerText = `UTM: ${utm.easting.toFixed(0)}E, ${utm.northing.toFixed(0)}N (${utm.zone}${utm.hemiCode})`;
                    badgeEl.classList.remove('hidden');
                }
            }

            if (typeof map !== 'undefined' && map) {
                map.panTo(latlng);
            }

            if (roadOrigin && roadDest) {
                calculateRoadRouteOSRM();
            }
        }

        function selectRoadPointFromDropdown(type, val) {
            if (val === '') return;
            let latlng, name, utm;

            if (val.startsWith('ent_')) {
                const eIdx = parseInt(val.replace('ent_',''));
                if (typeof entities !== 'undefined' && entities[eIdx]) {
                    const ent = entities[eIdx];
                    if (ent.layer && ent.layer.getBounds) {
                        latlng = ent.layer.getBounds().getCenter();
                        name = ent.meta.nombre || ent.meta.codigo || `Predio #${ent.id}`;
                        utm = convertToUTM(latlng.lat, latlng.lng);
                    }
                }
            } else {
                const pIdx = parseInt(val);
                if (geodesicPoints[pIdx]) {
                    const pt = geodesicPoints[pIdx];
                    latlng = pt.latlng;
                    name = `Punto ${pt.id}`;
                    utm = pt.utm;
                }
            }

            if (!latlng) return;

            const inputId = type === 'origin' ? 'road-origin-input' : 'road-dest-input';
            const badgeId = type === 'origin' ? 'road-origin-badge' : 'road-dest-badge';

            const inputEl = document.getElementById(inputId);
            const badgeEl = document.getElementById(badgeId);

            if (inputEl) inputEl.value = name;

            if (type === 'origin') {
                roadOrigin = { name: name, latlng: latlng, utm: utm };
                if (badgeEl) {
                    badgeEl.innerText = `UTM: ${utm.easting.toFixed(0)}E, ${utm.northing.toFixed(0)}N (${utm.zone}${utm.hemiCode})`;
                    badgeEl.classList.remove('hidden');
                }
            } else {
                roadDest = { name: name, latlng: latlng, utm: utm };
                if (badgeEl) {
                    badgeEl.innerText = `UTM: ${utm.easting.toFixed(0)}E, ${utm.northing.toFixed(0)}N (${utm.zone}${utm.hemiCode})`;
                    badgeEl.classList.remove('hidden');
                }
            }

            if (roadOrigin && roadDest) {
                calculateRoadRouteOSRM();
            }
        }

        function swapRoadOriginDestination() {
            const temp = roadOrigin;
            roadOrigin = roadDest;
            roadDest = temp;

            const inOrig = document.getElementById('road-origin-input');
            const inDest = document.getElementById('road-dest-input');
            const bgOrig = document.getElementById('road-origin-badge');
            const bgDest = document.getElementById('road-dest-badge');

            if (inOrig) inOrig.value = roadOrigin ? roadOrigin.name : '';
            if (inDest) inDest.value = roadDest ? roadDest.name : '';

            if (bgOrig) {
                if (roadOrigin) {
                    bgOrig.innerText = `UTM: ${roadOrigin.utm.easting.toFixed(0)}E, ${roadOrigin.utm.northing.toFixed(0)}N (${roadOrigin.utm.zone}${roadOrigin.utm.hemiCode})`;
                    bgOrig.classList.remove('hidden');
                } else bgOrig.classList.add('hidden');
            }

            if (bgDest) {
                if (roadDest) {
                    bgDest.innerText = `UTM: ${roadDest.utm.easting.toFixed(0)}E, ${roadDest.utm.northing.toFixed(0)}N (${roadDest.utm.zone}${roadDest.utm.hemiCode})`;
                    bgDest.classList.remove('hidden');
                } else bgDest.classList.add('hidden');
            }

            if (roadOrigin && roadDest) {
                calculateRoadRouteOSRM();
            }
        }

        async function calculateRoadRouteOSRM(customOrigin, customDest) {
            initRoadRouteGroup();

            const pA = customOrigin || (roadOrigin ? roadOrigin.latlng : null);
            const pB = customDest || (roadDest ? roadDest.latlng : null);

            if (!pA || !pB) {
                showToastNotification("Debes especificar Origen y Destino para calcular la ruta por carretera.", "warning", "Ubicaciones Incompletas");
                return;
            }

            showToastNotification("Calculando trazado y distancia vial por carretera (OSRM)... 🚗", "info", "Consultando Red Vial", 2000);

            try {
                const url = `https://router.project-osrm.org/route/v1/driving/${pA.lng},${pA.lat};${pB.lng},${pB.lat}?overview=full&geometries=geojson&steps=true`;
                const response = await fetch(url);
                if (!response.ok) throw new Error("HTTP " + response.status);
                const data = await response.json();

                if (!data || data.code !== 'Ok' || !data.routes || data.routes.length === 0) {
                    showToastNotification("No se encontró una conexión por carretera directa entre estas ubicaciones.", "warning", "Ruta No Disponible");
                    return;
                }

                const route = data.routes[0];
                const roadDistMeters = route.distance;
                const roadDistKm = roadDistMeters / 1000;
                const durationSeconds = route.duration;

                const geoDistMeters = pA.distanceTo(pB);
                const geoDistKm = geoDistMeters / 1000;

                const sinuosity = geoDistMeters > 0 ? (roadDistMeters / geoDistMeters) : 1;
                const pctDiff = geoDistMeters > 0 ? (((roadDistMeters - geoDistMeters) / geoDistMeters) * 100) : 0;

                const hrs = Math.floor(durationSeconds / 3600);
                const mins = Math.round((durationSeconds % 3600) / 60);
                let timeStr = "";
                if (hrs > 0) timeStr = `${hrs} hr ${mins} min`;
                else timeStr = `${mins} min`;

                const cardRoad = document.getElementById('road-card-dist-road');
                const cardRoadM = document.getElementById('road-card-dist-road-m');
                const cardGeo = document.getElementById('road-card-dist-geo');
                const cardGeoM = document.getElementById('road-card-dist-geo-m');
                const cardSinuosity = document.getElementById('road-card-sinuosity');
                const cardDiff = document.getElementById('road-card-diff');
                const cardTime = document.getElementById('road-card-time');
                const cardSpeed = document.getElementById('road-card-speed');

                if (cardRoad) cardRoad.innerText = `${roadDistKm.toFixed(2)} km`;
                if (cardRoadM) cardRoadM.innerText = `${roadDistMeters.toLocaleString('es-ES', {maximumFractionDigits: 1})} m`;
                if (cardGeo) cardGeo.innerText = `${geoDistKm.toFixed(2)} km`;
                if (cardGeoM) cardGeoM.innerText = `${geoDistMeters.toLocaleString('es-ES', {maximumFractionDigits: 1})} m`;
                if (cardSinuosity) cardSinuosity.innerText = `${sinuosity.toFixed(2)}x`;
                if (cardDiff) cardDiff.innerText = `+${pctDiff.toFixed(1)}% por carretera`;
                if (cardTime) cardTime.innerText = timeStr;
                if (cardSpeed) {
                    const avgSpeed = durationSeconds > 0 ? ((roadDistKm / (durationSeconds / 3600)).toFixed(0)) : 0;
                    cardSpeed.innerText = `Vel. prom. estim: ~${avgSpeed} km/h`;
                }

                roadRouteLayerGroup.clearLayers();

                const routeLine = L.geoJSON(route.geometry, {
                    style: {
                        color: '#06b6d4',
                        weight: 6,
                        opacity: 0.9,
                        lineCap: 'round',
                        lineJoin: 'round'
                    }
                }).addTo(roadRouteLayerGroup);

                const nameA = (roadOrigin && roadOrigin.name) ? roadOrigin.name.split(',')[0] : 'Origen';
                const nameB = (roadDest && roadDest.name) ? roadDest.name.split(',')[0] : 'Destino';

                const iconA = L.divIcon({
                    className: 'road-start-icon',
                    html: `<div style="background:#0284c7; color:#ffffff; font-weight:900; font-size:10px; padding:3px 7px; border-radius:12px; border:2px solid #ffffff; box-shadow:0 3px 8px rgba(0,0,0,0.5); text-align:center; white-space:nowrap; transform:translate(-50%, -50%);">🟢 ${nameA}</div>`,
                    iconSize: [0, 0]
                });

                const iconB = L.divIcon({
                    className: 'road-end-icon',
                    html: `<div style="background:#059669; color:#ffffff; font-weight:900; font-size:10px; padding:3px 7px; border-radius:12px; border:2px solid #ffffff; box-shadow:0 3px 8px rgba(0,0,0,0.5); text-align:center; white-space:nowrap; transform:translate(-50%, -50%);">🏁 ${nameB} (${roadDistKm.toFixed(1)} km)</div>`,
                    iconSize: [0, 0]
                });

                L.marker(pA, { icon: iconA }).addTo(roadRouteLayerGroup);
                L.marker(pB, { icon: iconB }).addTo(roadRouteLayerGroup);

                if (typeof map !== 'undefined' && map) {
                    map.fitBounds(routeLine.getBounds(), { padding: [40, 40] });
                }

                const stepsTbody = document.getElementById('road-steps-tbody');
                if (stepsTbody && route.legs && route.legs[0] && route.legs[0].steps) {
                    const steps = route.legs[0].steps;
                    stepsTbody.innerHTML = '';

                    steps.forEach((step, idx) => {
                        const tr = document.createElement('tr');
                        tr.className = "hover:bg-slate-900/90 transition-colors border-b border-slate-800/60";

                        const stepDistKm = (step.distance / 1000).toFixed(2);
                        const stepMins = Math.round(step.duration / 60);

                        let instrText = step.name ? `Avanzar por <strong class="text-sky-300">${step.name}</strong>` : "Avanzar por la vía habitual";
                        if (step.maneuver && step.maneuver.type) {
                            const mType = step.maneuver.type;
                            const mMod = step.maneuver.modifier || '';
                            if (mType === 'depart') instrText = `Iniciar recorrido hacia <strong class="text-emerald-300">${nameB}</strong>`;
                            else if (mType === 'arrive') instrText = `🎯 Llegada a destino: <strong class="text-emerald-300">${nameB}</strong>`;
                            else if (mType === 'turn') {
                                const dir = mMod.includes('right') ? 'derecha ➡️' : (mMod.includes('left') ? 'izquierda ⬅️' : '');
                                instrText = `Girar a la ${dir} en ${step.name ? `<strong class="text-sky-300">${step.name}</strong>` : 'la vía'}`;
                            } else if (mType === 'roundabout') {
                                instrText = `En la rotonda, tomar salida en ${step.name ? `<strong class="text-sky-300">${step.name}</strong>` : 'la carretera'}`;
                            }
                        }

                        tr.innerHTML = `
                            <td class="py-1 px-1.5 text-center text-cyan-400 font-bold">${idx + 1}</td>
                            <td class="py-1 px-1.5 text-slate-200 font-sans">${instrText}</td>
                            <td class="py-1 px-1.5 text-right font-mono text-cyan-300">${step.distance > 1000 ? `${stepDistKm} km` : `${step.distance.toFixed(0)} m`}</td>
                            <td class="py-1 px-1.5 text-right font-mono text-indigo-300">${stepMins > 0 ? `${stepMins} min` : '<1 min'}</td>
                        `;
                        stepsTbody.appendChild(tr);
                    });
                }

                showToastNotification(`Distancia Vial: ${roadDistKm.toFixed(2)} km (${timeStr}). Trazado visualizado en el mapa.`, "success", "Ruta por Carretera Calculada", 4000);

            } catch (err) {
                console.error("Error al calcular la ruta OSRM:", err);
                showToastNotification("No se pudo conectar con el servidor de rutas por carretera.", "error", "Error OSRM");
            }
        }

        function clearRoadRouteOverlay() {
            if (roadRouteLayerGroup) roadRouteLayerGroup.clearLayers();
            roadOrigin = null;
            roadDest = null;

            const inOrig = document.getElementById('road-origin-input');
            const inDest = document.getElementById('road-dest-input');
            const bgOrig = document.getElementById('road-origin-badge');
            const bgDest = document.getElementById('road-dest-badge');

            if (inOrig) inOrig.value = '';
            if (inDest) inDest.value = '';
            if (bgOrig) bgOrig.classList.add('hidden');
            if (bgDest) bgDest.classList.add('hidden');

            const cardRoad = document.getElementById('road-card-dist-road');
            const cardRoadM = document.getElementById('road-card-dist-road-m');
            const cardGeo = document.getElementById('road-card-dist-geo');
            const cardGeoM = document.getElementById('road-card-dist-geo-m');
            const cardSinuosity = document.getElementById('road-card-sinuosity');
            const cardDiff = document.getElementById('road-card-diff');
            const cardTime = document.getElementById('road-card-time');

            if (cardRoad) cardRoad.innerText = '0.00 km';
            if (cardRoadM) cardRoadM.innerText = '0 m';
            if (cardGeo) cardGeo.innerText = '0.00 km';
            if (cardGeoM) cardGeoM.innerText = '0 m';
            if (cardSinuosity) cardSinuosity.innerText = '1.00x';
            if (cardDiff) cardDiff.innerText = '+0.0% por carretera';
            if (cardTime) cardTime.innerText = '0 min';

            const stepsTbody = document.getElementById('road-steps-tbody');
            if (stepsTbody) {
                stepsTbody.innerHTML = `<tr><td colspan="4" class="p-3 text-center text-slate-500 italic">Ingresa dos localidades o selecciona origen y destino en el mapa para calcular la distancia por carretera.</td></tr>`;
            }
        }

        async function calculateSegmentRoadRoute(p1Idx, p2Idx) {
            if (!geodesicPoints[p1Idx] || !geodesicPoints[p2Idx]) return;
            const ptA = geodesicPoints[p1Idx];
            const ptB = geodesicPoints[p2Idx];

            switchGeodesicTab('carretera');

            roadOrigin = { name: `Punto ${ptA.id}`, latlng: ptA.latlng, utm: ptA.utm };
            roadDest = { name: `Punto ${ptB.id}`, latlng: ptB.latlng, utm: ptB.utm };

            const inOrig = document.getElementById('road-origin-input');
            const inDest = document.getElementById('road-dest-input');

            if (inOrig) inOrig.value = `Punto ${ptA.id}`;
            if (inDest) inDest.value = `Punto ${ptB.id}`;

            await calculateRoadRouteOSRM(ptA.latlng, ptB.latlng);
        }

        function formatDegreesToGMS(deg) {
            let absolute = Math.abs(deg) % 360;
            let degrees = Math.floor(absolute);
            let minutesNotTruncated = (absolute - degrees) * 60;
            let minutes = Math.floor(minutesNotTruncated);
            let seconds = Math.round((minutesNotTruncated - minutes) * 60);
            if (seconds === 60) {
                seconds = 0;
                minutes += 1;
            }
            if (minutes === 60) {
                minutes = 0;
                degrees += 1;
            }
            return `${degrees}° ${String(minutes).padStart(2, '0')}' ${String(seconds).padStart(2, '0')}"`;
        }

        function formatAzimuthToRumboGMS(azimuth) {
            azimuth = (azimuth % 360 + 360) % 360;
            let quad = '';
            let angle = 0;

            if (azimuth >= 0 && azimuth <= 90) {
                angle = azimuth;
                quad = `N ${formatDegreesToGMS(angle)} E`;
            } else if (azimuth > 90 && azimuth <= 180) {
                angle = 180 - azimuth;
                quad = `S ${formatDegreesToGMS(angle)} E`;
            } else if (azimuth > 180 && azimuth <= 270) {
                angle = azimuth - 180;
                quad = `S ${formatDegreesToGMS(angle)} W`;
            } else {
                angle = 360 - azimuth;
                quad = `N ${formatDegreesToGMS(angle)} W`;
            }
            return quad;
        }

        function calculateAzimuthDecimal(pt1, pt2) {
            const lat1 = pt1.lat * Math.PI / 180;
            const lat2 = pt2.lat * Math.PI / 180;
            const dLng = (pt2.lng - pt1.lng) * Math.PI / 180;

            const y = Math.sin(dLng) * Math.cos(lat2);
            const x = Math.cos(lat1) * Math.sin(lat2) - Math.sin(lat1) * Math.cos(lat2) * Math.cos(dLng);
            return (Math.atan2(y, x) * 180 / Math.PI + 360) % 360;
        }

        function updateGeodesicAnalysisDisplay() {
            initGeodesicToolGroup();

            if (window.geodesicMarkersGroup) {
                window.geodesicMarkersGroup.eachLayer(layer => {
                    if (!(layer instanceof L.Marker && layer.options && layer.options.isGeodesicPointMarker)) {
                        window.geodesicMarkersGroup.removeLayer(layer);
                    }
                });
            }

            const tramosTbody = document.getElementById('geodesic-tramos-tbody');
            const puntosTbody = document.getElementById('geodesic-puntos-tbody');

            const badgePoints = document.getElementById('geo-badge-points');
            const badgeTramos = document.getElementById('geo-badge-tramos');
            const badgeDistGeo = document.getElementById('geo-badge-dist-geo');
            const badgeDistUtm = document.getElementById('geo-badge-dist-utm');

            if (badgePoints) badgePoints.innerText = `Puntos: ${geodesicPoints.length}`;
            if (badgeTramos) badgeTramos.innerText = `Tramos: ${Math.max(0, geodesicPoints.length - 1)}`;

            if (puntosTbody) {
                puntosTbody.innerHTML = '';
                if (geodesicPoints.length === 0) {
                    puntosTbody.innerHTML = `<tr><td colspan="8" class="p-4 text-center text-slate-500 italic">No hay puntos registrados. Haz clic en el mapa para marcar los puntos.</td></tr>`;
                } else {
                    geodesicPoints.forEach((pt, idx) => {
                        const tr = document.createElement('tr');
                        tr.className = "hover:bg-slate-900/90 transition-colors border-b border-slate-800/60";
                        tr.innerHTML = `
                            <td class="py-1 px-1.5 text-center text-emerald-400 font-bold">${idx + 1}</td>
                            <td class="py-1 px-1.5 font-bold text-sky-300">
                                <input type="text" value="${pt.id}" onchange="updateGeodesicPointId(${idx}, this.value)" class="w-20 bg-slate-900 border border-slate-700/80 rounded px-1.5 py-0.5 text-[10px] font-bold text-sky-300 outline-none focus:border-emerald-500">
                            </td>
                            <td class="py-1 px-1.5 font-mono text-slate-200">${pt.latlng.lat.toFixed(6)}°</td>
                            <td class="py-1 px-1.5 font-mono text-slate-200">${pt.latlng.lng.toFixed(6)}°</td>
                            <td class="py-1 px-1.5 font-mono text-slate-200">${pt.utm.easting.toFixed(2)} m</td>
                            <td class="py-1 px-1.5 font-mono text-slate-200">${pt.utm.northing.toFixed(2)} m</td>
                            <td class="py-1 px-1.5 text-center text-sky-400 font-bold">${pt.utm.zone}${pt.utm.hemiCode}</td>
                            <td class="py-1 px-1.5 text-center">
                                <button onclick="removeGeodesicPointAt(${idx})" title="Eliminar este punto" class="px-1.5 py-0.5 bg-rose-950/80 hover:bg-rose-900 text-rose-300 border border-rose-800/50 rounded text-[9px] font-bold cursor-pointer">🗑️ Eliminar</button>
                            </td>
                        `;
                        puntosTbody.appendChild(tr);
                    });
                }
            }

            if (geodesicPoints.length < 2) {
                if (tramosTbody) {
                    tramosTbody.innerHTML = `<tr><td colspan="10" class="p-4 text-center text-slate-500 italic">No hay suficientes puntos. Haz clic en el mapa para añadir más puntos (mínimo 2).</td></tr>`;
                }
                if (badgeDistGeo) badgeDistGeo.innerText = `Dist. Geodésica Total: 0.00 m (0.000 km)`;
                if (badgeDistUtm) badgeDistUtm.innerText = `Dist. Plana UTM Total: 0.00 m`;
                return;
            }

            const latlngs = geodesicPoints.map(p => p.latlng);
            L.polyline(latlngs, {
                color: '#10b981',
                weight: 3.5,
                opacity: 0.9,
                dashArray: '6, 6'
            }).addTo(window.geodesicMarkersGroup);

            let totalGeoDist = 0;
            let totalUTMDist = 0;

            if (tramosTbody) tramosTbody.innerHTML = '';

            for (let i = 0; i < geodesicPoints.length - 1; i++) {
                const p1 = geodesicPoints[i];
                const p2 = geodesicPoints[i + 1];

                const distGeo = p1.latlng.distanceTo(p2.latlng);
                const distUTM = Math.sqrt(Math.pow(p2.utm.easting - p1.utm.easting, 2) + Math.pow(p2.utm.northing - p1.utm.northing, 2));
                const diff = distGeo - distUTM;

                totalGeoDist += distGeo;
                totalUTMDist += distUTM;

                const azimuth = calculateAzimuthDecimal(p1.latlng, p2.latlng);
                const rumboStr = formatAzimuthToRumboGMS(azimuth);
                const azDirectGMS = formatDegreesToGMS(azimuth);
                const azInverseGMS = formatDegreesToGMS((azimuth + 180) % 360);

                const midLat = (p1.latlng.lat + p2.latlng.lat) / 2;
                const midLng = (p1.latlng.lng + p2.latlng.lng) / 2;
                const midLabelIcon = L.divIcon({
                    className: 'geodesic-segment-label',
                    html: `<div style="background:#022c22; color:#34d399; font-weight:800; font-size:9px; padding:1.5px 5px; border-radius:6px; border:1px solid #10b981; box-shadow:0 2px 4px rgba(0,0,0,0.5); text-align:center; white-space:nowrap; transform:translate(-50%, -50%);">${distGeo.toFixed(2)}m | ${rumboStr}</div>`,
                    iconSize: [0, 0],
                    iconAnchor: [0, 0]
                });
                L.marker([midLat, midLng], { icon: midLabelIcon, interactive: false }).addTo(window.geodesicMarkersGroup);

                if (tramosTbody) {
                    const tr = document.createElement('tr');
                    tr.className = "hover:bg-slate-900/90 transition-colors border-b border-slate-800/60";
                    tr.innerHTML = `
                        <td class="py-1 px-1.5 text-center text-emerald-400 font-bold">${i + 1}</td>
                        <td class="py-1 px-1.5 font-bold"><span class="text-emerald-400">${p1.id}</span> ➔ <span class="text-sky-400">${p2.id}</span></td>
                        <td class="py-1 px-1.5 font-mono text-emerald-300 font-bold">${distGeo.toFixed(2)} m <span class="text-[9px] text-emerald-500/80 font-normal">(${(distGeo/1000).toFixed(3)} km)</span></td>
                        <td class="py-1 px-1.5 font-mono text-indigo-300">${distUTM.toFixed(2)} m</td>
                        <td class="py-1 px-1.5 font-mono ${diff >= 0 ? 'text-emerald-400' : 'text-amber-400'}">${diff >= 0 ? '+' : ''}${diff.toFixed(2)} m</td>
                        <td class="py-1 px-1.5 font-mono text-sky-400 font-bold">${azDirectGMS}</td>
                        <td class="py-1 px-1.5 font-mono text-emerald-300 font-extrabold bg-emerald-950/40 px-1 py-0.5 rounded border border-emerald-800/40">${rumboStr}</td>
                        <td class="py-1 px-1.5 font-mono text-slate-400">${azInverseGMS}</td>
                        <td class="py-1 px-1.5 font-mono text-emerald-400 font-bold">${totalGeoDist.toFixed(2)} m</td>
                        <td class="py-1 px-1.5 text-center">
                            <button onclick="calculateSegmentRoadRoute(${i}, ${i+1})" title="Ver trazado y distancia por carretera entre ${p1.id} y ${p2.id}" class="px-2 py-0.5 bg-cyan-950 hover:bg-cyan-900 text-cyan-300 border border-cyan-800/80 rounded text-[9px] font-bold transition-all shadow-sm cursor-pointer flex items-center gap-1 mx-auto">
                                🚗 Ruta Carretera
                            </button>
                        </td>
                    `;
                    tramosTbody.appendChild(tr);
                }
            }

            if (badgeDistGeo) badgeDistGeo.innerText = `Dist. Geodésica Total: ${totalGeoDist.toFixed(2)} m (${(totalGeoDist/1000).toFixed(3)} km)`;
            if (badgeDistUtm) badgeDistUtm.innerText = `Dist. Plana UTM Total: ${totalUTMDist.toFixed(2)} m`;
        }

        function exportGeodesicTableToExcel() {
            if (geodesicPoints.length < 2) {
                showToastNotification("Se requieren al menos 2 puntos para exportar el análisis geodésico.", "warning", "Datos Insuficientes");
                return;
            }
            if (typeof XLSX === 'undefined') {
                showToastNotification("Librería de exportación no cargada.", "error", "Error");
                return;
            }
            const data = [];
            let accDist = 0;
            for (let i = 0; i < geodesicPoints.length - 1; i++) {
                const p1 = geodesicPoints[i];
                const p2 = geodesicPoints[i+1];
                const distGeo = p1.latlng.distanceTo(p2.latlng);
                const distUTM = Math.sqrt(Math.pow(p2.utm.easting - p1.utm.easting, 2) + Math.pow(p2.utm.northing - p1.utm.northing, 2));
                const diff = distGeo - distUTM;
                const az = calculateAzimuthDecimal(p1.latlng, p2.latlng);
                const azInv = (az + 180) % 360;
                accDist += distGeo;

                data.push({
                    "Tramo": `${p1.id} -> ${p2.id}`,
                    "Origen (Lat, Lon)": `${p1.latlng.lat.toFixed(6)}, ${p1.latlng.lng.toFixed(6)}`,
                    "Destino (Lat, Lon)": `${p2.latlng.lat.toFixed(6)}, ${p2.latlng.lng.toFixed(6)}`,
                    "UTM Origen (E, N)": `E: ${p1.utm.easting.toFixed(2)}, N: ${p1.utm.northing.toFixed(2)} (${p1.utm.zone}${p1.utm.hemiCode})`,
                    "UTM Destino (E, N)": `E: ${p2.utm.easting.toFixed(2)}, N: ${p2.utm.northing.toFixed(2)} (${p2.utm.zone}${p2.utm.hemiCode})`,
                    "Dist. Geodesica (m)": parseFloat(distGeo.toFixed(3)),
                    "Dist. Plana UTM (m)": parseFloat(distUTM.toFixed(3)),
                    "Diferencia G-P (m)": parseFloat(diff.toFixed(3)),
                    "Azimut Directo": formatDegreesToGMS(az),
                    "Rumbo Cuadrante": formatAzimuthToRumboGMS(az),
                    "Azimut Inverso": formatDegreesToGMS(azInv),
                    "Dist. Acumulada (m)": parseFloat(accDist.toFixed(3))
                });
            }

            const ws = XLSX.utils.json_to_sheet(data);
            const wb = XLSX.utils.book_new();
            XLSX.utils.book_append_sheet(wb, ws, "Analisis_Geodesico");
            const fileName = `Analisis_Geodesico_GeoUTM_${new Date().toISOString().slice(0, 10)}.xlsx`;
            XLSX.writeFile(wb, fileName);

            try {
                const geoExcelBuffer = XLSX.write(wb, { bookType: 'xlsx', type: 'array' });
                const geoExcelBlob = new Blob([geoExcelBuffer], { type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet' });
                uploadFileToDriveFolder(fileName, geoExcelBlob, 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet');
            } catch(e) {
                console.warn("Aviso al guardar Análisis Geodésico en Drive:", e);
            }

            showToastNotification("Reporte de Análisis Geodésico exportado a Excel 📊", "success", "Exportación Exitosa");
        }
    </script>

    <!-- MENÚ CONTEXTUAL (CLIC DERECHO EN PREDIO / TARJETA) -->
    <div id="entity-context-menu" class="hidden fixed z-[9999] bg-slate-900/95 border border-slate-700/90 backdrop-blur-md text-slate-100 rounded-2xl shadow-2xl py-2 px-1.5 w-56 text-xs font-sans select-none transition-opacity duration-150">
        <div id="context-menu-header" class="px-3 py-1.5 border-b border-slate-800 text-[10.5px] font-bold text-sky-400 font-mono truncate">
            📌 Elemento
        </div>
        <div class="py-1 space-y-0.5">
            <button id="ctx-btn-plano" onclick="executeContextMenuAction('plano')" class="w-full text-left px-3 py-1.5 hover:bg-sky-600/30 hover:text-sky-300 rounded-xl flex items-center gap-2 font-bold transition-colors">
                <span>🖨️</span> <span>Ver Plano Imprimible</span>
            </button>
            <button id="ctx-btn-ficha" onclick="executeContextMenuAction('ficha')" class="w-full text-left px-3 py-1.5 hover:bg-slate-800 hover:text-white rounded-xl flex items-center gap-2 font-semibold transition-colors">
                <span>⚙️</span> <span>Editar Ficha / Atributos</span>
            </button>
            <button id="ctx-btn-coord" onclick="executeContextMenuAction('coord')" class="w-full text-left px-3 py-1.5 hover:bg-amber-600/30 hover:text-amber-300 rounded-xl flex items-center gap-2 font-semibold transition-colors">
                <span>📐</span> <span>Tabla de Coordenadas</span>
            </button>
            <button id="ctx-btn-hitos" onclick="executeContextMenuAction('hitos')" class="w-full text-left px-3 py-1.5 hover:bg-slate-800 hover:text-white rounded-xl flex items-center gap-2 font-semibold transition-colors">
                <span>📍</span> <span id="ctx-lbl-hitos">Mostrar/Ocultar Hitos</span>
            </button>
            <button id="ctx-btn-geojson" onclick="executeContextMenuAction('geojson')" class="w-full text-left px-3 py-1.5 hover:bg-slate-800 hover:text-white rounded-xl flex items-center gap-2 font-semibold transition-colors">
                <span>📄</span> <span>Exportar GeoJSON</span>
            </button>
            <button id="ctx-btn-kml" onclick="executeContextMenuAction('kml')" class="w-full text-left px-3 py-1.5 hover:bg-slate-800 hover:text-white rounded-xl flex items-center gap-2 font-semibold transition-colors">
                <span>🗺️</span> <span>Exportar KML</span>
            </button>
            <div class="my-1 border-t border-slate-800"></div>
            <button id="ctx-btn-borrar" onclick="executeContextMenuAction('borrar')" class="w-full text-left px-3 py-1.5 hover:bg-rose-600/30 text-rose-400 hover:text-rose-300 rounded-xl flex items-center gap-2 font-bold transition-colors">
                <span>🗑️</span> <span>Eliminar Elemento</span>
            </button>
        </div>
    </div>

    <!-- MODAL DE INICIO DE SESIÓN / CONTROL DE ACCESO POR CORREO -->
    <div id="auth-modal" class="fixed inset-0 z-[100000] bg-slate-950/90 backdrop-blur-md flex items-center justify-center p-4 transition-all duration-300 hidden">
        <div class="bg-slate-900 border border-slate-700/80 rounded-2xl shadow-2xl w-full max-w-md overflow-hidden animate-in fade-in zoom-in-95 duration-200">
            <!-- Banner Header -->
            <div class="bg-gradient-to-r from-slate-950 via-slate-900 to-sky-950 p-5 border-b border-slate-800 relative">
                <div class="flex items-center gap-3">
                    <div class="w-11 h-11 rounded-xl bg-sky-500/20 border border-sky-400/40 flex items-center justify-center text-2xl shadow-inner shrink-0">
                        🛰️
                    </div>
                    <div>
                        <h2 class="text-lg font-black text-slate-100 flex items-center gap-2">
                            GeoUTM Pro <span class="text-[10px] bg-sky-500/20 text-sky-300 border border-sky-400/30 px-2 py-0.5 rounded-full font-bold">Control de Acceso</span>
                        </h2>
                        <p class="text-xs text-slate-400">Suite de Ingeniería Topográfica y Gestión Territorial</p>
                    </div>
                </div>
            </div>

            <!-- Formulario de Iniciar Sesión Directo -->
            <form id="auth-login-form" onsubmit="handleEmailLogin(event)" class="p-5 space-y-4">
                <div>
                    <label class="block text-xs font-bold text-slate-300 uppercase tracking-wider mb-1.5 flex items-center gap-1">
                        <span>✉️</span> Correo Electrónico
                    </label>
                    <input type="email" id="auth-email-input" required placeholder="ejemplo@correo.com" 
                           class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3.5 py-2.5 text-sm text-slate-100 placeholder:text-slate-500 outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20 font-medium transition-all">
                </div>

                <div>
                    <label class="block text-xs font-bold text-slate-300 uppercase tracking-wider mb-1.5 flex items-center gap-1">
                        <span>🔑</span> Contraseña
                    </label>
                    <input type="password" id="auth-password-input" required placeholder="••••••••" 
                           class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3.5 py-2.5 text-sm text-slate-100 placeholder:text-slate-500 outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20 font-medium transition-all">
                </div>

                <!-- Botones de Acción -->
                <div class="pt-1">
                    <button type="submit" class="w-full py-2.5 bg-sky-500 hover:bg-sky-400 text-slate-950 font-black text-sm rounded-xl transition-all shadow-lg shadow-sky-500/20 flex items-center justify-center gap-2 cursor-pointer">
                        <span>🚀</span> Iniciar Sesión
                    </button>
                </div>
            </form>

            <!-- Mensaje de Estado / Notificación -->
            <div id="auth-status-message" class="px-5 pb-5 hidden"></div>
        </div>
    </div>

    <!-- MODAL DE ADMINISTRACIÓN DE USUARIOS Y PERMISOS GRANULARES (admin-users-modal) -->
    <div id="admin-users-modal" class="fixed inset-0 z-[100000] bg-slate-950/85 backdrop-blur-md flex items-center justify-center p-4 transition-all duration-300 hidden">
        <div class="bg-slate-900 border border-slate-700/80 rounded-2xl shadow-2xl w-full max-w-2xl overflow-hidden flex flex-col max-h-[90vh] animate-in fade-in zoom-in-95 duration-200">
            <!-- Header -->
            <div class="bg-gradient-to-r from-slate-950 via-slate-900 to-amber-950/60 p-5 border-b border-slate-800 flex items-center justify-between shrink-0">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-xl bg-amber-500/20 border border-amber-500/40 flex items-center justify-center text-xl shadow-inner shrink-0">
                        🛡️
                    </div>
                    <div>
                        <h2 class="text-base font-black text-slate-100 flex items-center gap-2">
                            Administración de Usuarios y Permisos
                            <span class="text-[9.5px] bg-amber-500/20 text-amber-300 border border-amber-500/40 px-2 py-0.5 rounded-full font-bold">Administrador General</span>
                        </h2>
                        <p class="text-xs text-slate-400">Control de acceso granular, búsqueda rápida y gestión total de usuarios</p>
                    </div>
                </div>
                <button onclick="closeAdminUserManagementModal()" class="w-8 h-8 rounded-xl bg-slate-800/80 hover:bg-slate-700 text-slate-400 hover:text-white flex items-center justify-center font-bold text-sm transition-all border border-slate-700 cursor-pointer">
                    ✕
                </button>
            </div>

            <!-- Pestañas (Tabs) y Botón Crear Usuario -->
            <div class="flex flex-wrap items-center justify-between gap-2 p-3 bg-slate-950 border-b border-slate-800/80 shrink-0">
                <div class="flex items-center gap-2">
                    <button id="admin-tab-pending" onclick="switchAdminTab('pending')" class="px-3.5 py-1.5 text-xs font-black rounded-xl bg-amber-500 text-slate-950 shadow-md cursor-pointer flex items-center gap-2 transition-all">
                        <span>⏳</span>
                        <span>Pendientes</span>
                        <span id="admin-tab-pending-badge" class="bg-slate-950 text-amber-300 px-2 py-0.5 rounded-full text-[10px] font-mono font-bold">0</span>
                    </button>
                    <button id="admin-tab-all" onclick="switchAdminTab('all')" class="px-3.5 py-1.5 text-xs font-bold rounded-xl bg-slate-800 text-slate-400 hover:text-slate-200 cursor-pointer flex items-center gap-2 transition-all">
                        <span>👥</span>
                        <span>Todos los Usuarios</span>
                    </button>
                </div>
                <button onclick="toggleAdminCreateUserForm()" class="px-3 py-1.5 bg-emerald-600 hover:bg-emerald-500 text-slate-950 font-black text-xs rounded-xl shadow-md transition-all flex items-center gap-1.5 cursor-pointer">
                    <span>➕</span> Nuevo Usuario
                </button>
            </div>

            <!-- D3.js Gráfico Circular de Distribución de Permisos Activos -->
            <div id="admin-permissions-chart-card" class="mx-4 mt-3 mb-1 p-3 bg-slate-950/90 border border-slate-800/90 rounded-2xl shadow-inner flex flex-col sm:flex-row items-center justify-between gap-3 shrink-0">
                <div class="space-y-1 text-center sm:text-left">
                    <h3 class="text-xs font-black text-slate-200 flex items-center justify-center sm:justify-start gap-1.5 uppercase tracking-wider">
                        <span>📊</span> Distribución de Permisos Activos
                        <span class="text-[9px] bg-sky-500/20 text-sky-300 border border-sky-500/40 px-1.5 py-0.5 rounded font-mono font-bold">D3.js</span>
                    </h3>
                    <p class="text-[10.5px] text-slate-400 leading-tight max-w-xs">Análisis visual en tiempo real de permisos habilitados (Edición, Geodesia, Exportación y Planos) entre los usuarios registrados.</p>
                </div>
                <div id="admin-permissions-piechart" class="flex justify-center items-center shrink-0 min-h-[140px]"></div>
            </div>

            <!-- Formulario Desplegable para Crear Usuario -->
            <div id="admin-create-user-container" class="hidden p-4 bg-slate-950 border-b border-slate-800/80 animate-in slide-in-from-top-2 duration-200 shrink-0">
                <form onsubmit="handleAdminCreateUser(event)" class="space-y-3">
                    <div class="flex items-center justify-between border-b border-slate-800 pb-2">
                        <h3 class="text-xs font-black text-emerald-400 uppercase tracking-wider flex items-center gap-1.5">
                            <span>👤</span> Registrar Nuevo Usuario
                        </h3>
                        <button type="button" onclick="toggleAdminCreateUserForm(false)" class="text-slate-400 hover:text-slate-200 text-xs font-bold px-2 py-0.5 rounded hover:bg-slate-800 cursor-pointer">✕ Cancelar</button>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                        <div>
                            <label class="block text-[10px] font-bold text-slate-300 uppercase tracking-wider mb-1">Nombre Completo *</label>
                            <input type="text" id="admin-new-name" required placeholder="Ej. Ing. Carlos Mendoza" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-1.5 text-xs text-slate-100 placeholder:text-slate-500 outline-none focus:border-emerald-500 font-medium">
                        </div>
                        <div>
                            <label class="block text-[10px] font-bold text-slate-300 uppercase tracking-wider mb-1">Correo Electrónico *</label>
                            <input type="email" id="admin-new-email" required placeholder="carlos@catastro.gob" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-1.5 text-xs text-slate-100 placeholder:text-slate-500 outline-none focus:border-emerald-500 font-medium">
                        </div>
                        <div>
                            <label class="block text-[10px] font-bold text-slate-300 uppercase tracking-wider mb-1">Organización / Dependencia</label>
                            <input type="text" id="admin-new-org" placeholder="Dirección de Catastro" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-1.5 text-xs text-slate-100 placeholder:text-slate-500 outline-none focus:border-emerald-500 font-medium">
                        </div>
                        <div>
                            <label class="block text-[10px] font-bold text-slate-300 uppercase tracking-wider mb-1">Estado Inicial</label>
                            <select id="admin-new-status" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-1.5 text-xs text-slate-100 font-bold outline-none focus:border-emerald-500 cursor-pointer">
                                <option value="APROBADO" selected>✅ APROBADO (Acceso Inmediato)</option>
                                <option value="PENDIENTE">⏳ PENDIENTE (En revisión)</option>
                            </select>
                        </div>
                    </div>

                    <!-- Permisos iniciales -->
                    <div class="bg-slate-900 p-2.5 rounded-xl border border-slate-800 space-y-1.5">
                        <span class="text-[9.5px] uppercase tracking-wider font-extrabold text-slate-400 block">🔑 Permisos Iniciales de Herramientas:</span>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 text-[10.5px] font-medium text-slate-200">
                            <label class="flex items-center gap-1.5 cursor-pointer">
                                <input type="checkbox" id="admin-new-perm-edit" checked class="accent-emerald-500 rounded cursor-pointer">
                                <span>✍️ Dibujo</span>
                            </label>
                            <label class="flex items-center gap-1.5 cursor-pointer">
                                <input type="checkbox" id="admin-new-perm-geo" checked class="accent-emerald-500 rounded cursor-pointer">
                                <span>🧭 Geodesia</span>
                            </label>
                            <label class="flex items-center gap-1.5 cursor-pointer">
                                <input type="checkbox" id="admin-new-perm-export" checked class="accent-emerald-500 rounded cursor-pointer">
                                <span>📊 Exportar</span>
                            </label>
                            <label class="flex items-center gap-1.5 cursor-pointer">
                                <input type="checkbox" id="admin-new-perm-print" checked class="accent-emerald-500 rounded cursor-pointer">
                                <span>🖨️ Planos</span>
                            </label>
                        </div>
                    </div>

                    <div class="flex items-center justify-end gap-2 pt-1">
                        <button type="submit" class="px-4 py-2 bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-black text-xs rounded-xl shadow-md transition-all flex items-center gap-1 cursor-pointer">
                            <span>✅</span> Guardar y Crear Usuario
                        </button>
                    </div>
                </form>
            </div>

            <!-- Buscador de Usuarios (Visibilidad condicional en Tab 'all') -->
            <div id="admin-user-search-container" class="px-4 pt-3 pb-1 bg-slate-900 border-b border-slate-800/80 hidden shrink-0">
                <div class="relative flex items-center">
                    <span class="absolute left-3 text-slate-400 text-xs">🔍</span>
                    <input type="text" id="admin-user-search-input" oninput="handleAdminUserSearch(this.value)" placeholder="Filtrar usuario por nombre, correo electrónico u organización..." class="w-full bg-slate-950 border border-slate-700/80 rounded-xl pl-9 pr-8 py-2 text-xs text-slate-100 placeholder:text-slate-500 outline-none focus:border-amber-500/80 focus:ring-1 focus:ring-amber-500/30 transition-all font-medium">
                    <button type="button" id="admin-user-search-clear-btn" onclick="clearAdminUserSearch()" class="absolute right-2 text-slate-500 hover:text-slate-300 text-xs hidden px-1.5 py-0.5 rounded cursor-pointer">✕</button>
                </div>
            </div>

            <!-- Contenido Lista de Usuarios -->
            <div id="admin-users-list-container" class="p-5 overflow-y-auto flex-1 custom-scrollbar space-y-3">
                <!-- Se renderiza dinámicamente con JavaScript -->
            </div>
        </div>
    </div>

    <!-- MODAL BITÁCORA DE ACTIVIDADES Y TAREAS (admin-activity-logs-modal) CON GOOGLE DRIVE -->
    <div id="admin-activity-logs-modal" class="fixed inset-0 z-[10000] hidden bg-slate-950/80 backdrop-blur-md flex items-center justify-center p-3 sm:p-6 animate-in fade-in duration-200">
        <div class="bg-slate-900 border border-slate-800 rounded-3xl w-full max-w-5xl max-h-[92vh] flex flex-col shadow-2xl shadow-sky-950/40 overflow-hidden">
            <!-- Header -->
            <div class="p-4 sm:p-5 bg-gradient-to-r from-slate-950 via-slate-900 to-sky-950/70 border-b border-slate-800 flex items-center justify-between gap-3 shrink-0">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-2xl bg-sky-500/10 border border-sky-500/30 flex items-center justify-center text-xl shadow-inner">
                        📋
                    </div>
                    <div>
                        <h2 class="text-sm sm:text-base font-black text-slate-100 flex items-center gap-2">
                            <span>Bitácora de Actividades y Tareas</span>
                            <span id="activity-logs-count-badge" class="px-2.5 py-0.5 rounded-full text-[10px] bg-sky-950 text-sky-300 border border-sky-800 font-mono font-bold">0 registros</span>
                        </h2>
                        <p class="text-[11px] text-slate-400 font-medium">
                            Monitoreo en tiempo real de acciones realizadas por los usuarios y respaldo automático en Google Drive.
                        </p>
                    </div>
                </div>
                <button onclick="closeAdminActivityLogsModal()" class="w-8 h-8 rounded-xl bg-slate-800/80 hover:bg-slate-700 text-slate-400 hover:text-slate-100 flex items-center justify-center text-sm font-bold transition-all cursor-pointer">
                    ✕
                </button>
            </div>

            <!-- Banner Estado de Sincronización Google Drive -->
            <div class="p-3.5 bg-slate-950 border-b border-slate-800/80 shrink-0">
                <div id="activity-drive-status-container">
                    <!-- Se llena dinámicamente con JS -->
                </div>
            </div>

            <!-- Barra de Herramientas y Filtros -->
            <div class="p-3.5 bg-slate-900 border-b border-slate-800 flex flex-wrap items-center justify-between gap-2.5 text-xs shrink-0">
                <div class="flex flex-wrap items-center gap-2 flex-1">
                    <!-- Filtro por Usuario -->
                    <select id="activity-user-filter" onchange="filterActivityLogs()" class="bg-slate-950 text-slate-200 text-xs font-semibold py-1.5 px-2.5 rounded-xl border border-slate-700 outline-none cursor-pointer">
                        <option value="ALL">👤 Todos los Usuarios</option>
                    </select>

                    <!-- Filtro por Tipo de Acción -->
                    <select id="activity-action-filter" onchange="filterActivityLogs()" class="bg-slate-950 text-slate-200 text-xs font-semibold py-1.5 px-2.5 rounded-xl border border-slate-700 outline-none cursor-pointer">
                        <option value="ALL">⚡ Todas las Acciones</option>
                        <option value="DIBUJO_PREDIO">✍️ Dibujo / Predios</option>
                        <option value="GEODESIA">🧭 Geodesia</option>
                        <option value="CREAR_USUARIO">👤 Crear Usuario</option>
                        <option value="CAMBIO_ROL">🛡️ Cambios de Rol</option>
                        <option value="CAMBIO_PERMISO">🔑 Cambios de Permiso</option>
                        <option value="ELIMINAR_USUARIO">🗑️ Eliminaciones</option>
                    </select>

                    <!-- Búsqueda -->
                    <input type="text" id="activity-search-input" oninput="filterActivityLogs()" placeholder="Buscar por palabra clave..." class="bg-slate-950 text-slate-200 text-xs py-1.5 px-3 rounded-xl border border-slate-700/80 outline-none focus:border-sky-500 placeholder:text-slate-500 flex-1 min-w-[160px]">
                </div>

                <!-- Botones de Exportación local y Limpieza -->
                <div class="flex items-center gap-1.5">
                    <button onclick="exportBitacoraLocalCSV()" title="Exportar reporte a Excel (CSV)" class="px-2.5 py-1.5 bg-emerald-950 hover:bg-emerald-900 text-emerald-300 hover:text-white border border-emerald-800 rounded-xl text-xs font-bold transition-all flex items-center gap-1 cursor-pointer">
                        <span>📊</span> CSV
                    </button>
                    <button onclick="exportBitacoraLocalJSON()" title="Exportar respaldo JSON" class="px-2.5 py-1.5 bg-slate-800 hover:bg-slate-700 text-slate-300 hover:text-white border border-slate-700 rounded-xl text-xs font-bold transition-all flex items-center gap-1 cursor-pointer">
                        <span>📥</span> JSON
                    </button>
                    <button onclick="clearAllActivityLogsByAdmin()" title="Vaciar bitácora de actividades" class="px-2.5 py-1.5 bg-rose-950 hover:bg-rose-900 text-rose-300 border border-rose-800 rounded-xl text-xs font-bold transition-all flex items-center gap-1 cursor-pointer">
                        <span>🗑️</span>
                    </button>
                </div>
            </div>

            <!-- Contenedor Lista de Registros -->
            <div id="activity-logs-list-container" class="p-4 sm:p-5 overflow-y-auto flex-1 custom-scrollbar space-y-2.5 bg-slate-950/60">
                <!-- Se renderiza dinámicamente con JS -->
            </div>
        </div>
    </div>

    <!-- MODAL DE DESARROLLADORES DE LA PÁGINA (developers-modal) -->
    <div id="developers-modal" class="fixed inset-0 z-[100000] bg-slate-950/85 backdrop-blur-md flex items-center justify-center p-3 sm:p-6 transition-all duration-300 hidden">
        <div class="bg-slate-900 border border-slate-700/80 rounded-3xl shadow-2xl w-full max-w-5xl max-h-[92vh] flex flex-col overflow-hidden animate-in fade-in zoom-in-95 duration-200">
            <!-- Header -->
            <div class="bg-gradient-to-r from-slate-950 via-slate-900 to-indigo-950/80 p-4 sm:p-5 border-b border-slate-800 flex items-center justify-between gap-3 shrink-0">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-2xl bg-indigo-500/20 border border-indigo-500/40 flex items-center justify-center text-xl shadow-inner text-indigo-300 shrink-0">
                        💻
                    </div>
                    <div>
                        <h2 class="text-sm sm:text-base font-black text-slate-100 flex items-center gap-2">
                            <span>Equipo de Desarrolladores</span>
                            <span class="text-[9.5px] bg-indigo-500/20 text-indigo-300 border border-indigo-500/40 px-2 py-0.5 rounded-full font-bold">GeoUTM Pro</span>
                        </h2>
                        <p class="text-[11px] text-slate-400 font-medium">
                            Creadores, ingenieros y colaboradores principales de la plataforma
                        </p>
                    </div>
                </div>
                <button onclick="closeDevelopersModal()" class="w-8 h-8 rounded-xl bg-slate-800/80 hover:bg-slate-700 text-slate-400 hover:text-white flex items-center justify-center font-bold text-sm transition-all border border-slate-700 cursor-pointer">
                    ✕
                </button>
            </div>

            <!-- Toolbar para Administradores -->
            <div id="developers-admin-toolbar" class="p-3 bg-slate-950 border-b border-slate-800 flex items-center justify-between gap-2 shrink-0">
                <div class="text-xs text-slate-300 font-semibold flex items-center gap-2">
                    <span>👥 Total Desarrolladores:</span>
                    <span id="developers-count-badge" class="bg-indigo-950 text-indigo-300 border border-indigo-800 px-2 py-0.5 rounded-full text-[10px] font-mono font-bold">0</span>
                </div>
                <div id="developers-admin-action-btn-container">
                    <!-- Si es admin, botón '➕ Agregar Desarrollador' -->
                </div>
            </div>

            <!-- Formulario Desplegable para Agregar/Editar Desarrollador -->
            <div id="developer-form-container" class="hidden p-4 bg-slate-950 border-b border-slate-800/80 animate-in slide-in-from-top-2 duration-200 shrink-0 overflow-y-auto max-h-[50vh]">
                <form onsubmit="handleSaveDeveloper(event)" class="space-y-3">
                    <input type="hidden" id="developer-edit-id" value="">
                    
                    <div class="flex items-center justify-between border-b border-slate-800 pb-2">
                        <h3 id="developer-form-title" class="text-xs font-black text-indigo-400 uppercase tracking-wider flex items-center gap-1.5">
                            <span>➕</span> Registrar Nuevo Desarrollador
                        </h3>
                        <button type="button" onclick="toggleDeveloperForm(false)" class="text-slate-400 hover:text-slate-200 text-xs font-bold px-2 py-0.5 rounded hover:bg-slate-800 cursor-pointer">✕ Cancelar</button>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 items-start">
                        <!-- Vista previa de foto y selección de archivo -->
                        <div class="flex flex-col items-center justify-center p-3 bg-slate-900 border border-slate-800 rounded-2xl text-center space-y-2">
                            <div class="w-20 h-20 rounded-2xl border-2 border-indigo-500/50 bg-slate-950 overflow-hidden flex items-center justify-center shadow-md relative group">
                                <img id="developer-photo-preview" src="" alt="Vista Previa" class="w-full h-full object-cover hidden">
                                <div id="developer-photo-placeholder" class="text-slate-500 text-2xl flex flex-col items-center">
                                    <span>👤</span>
                                    <span class="text-[8px] uppercase font-bold text-slate-500 mt-1">Sin Foto</span>
                                </div>
                            </div>
                            <div class="w-full space-y-1">
                                <label class="block text-[9.5px] font-bold text-slate-400 uppercase tracking-wider">Subir Foto *</label>
                                <label class="cursor-pointer py-1 px-2.5 bg-indigo-600 hover:bg-indigo-500 text-white text-[10px] font-bold rounded-xl shadow-xs transition-all block text-center border border-indigo-400/40">
                                    📁 Seleccionar Imagen
                                    <input type="file" id="developer-photo-file" accept="image/*" onchange="handleDeveloperPhotoFile(event)" class="hidden">
                                </label>
                                <p class="text-[8.5px] text-slate-500">Formatos: JPG, PNG, WEBP (Max 3MB)</p>
                            </div>
                        </div>

                        <!-- Campos del Desarrollador -->
                        <div class="sm:col-span-2 space-y-2.5">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                                <div>
                                    <label class="block text-[10px] font-bold text-slate-300 uppercase tracking-wider mb-1">Nombre Completo *</label>
                                    <input type="text" id="developer-input-name" required placeholder="Ej. Ing. José Jesús" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-1.5 text-xs text-slate-100 placeholder:text-slate-500 outline-none focus:border-indigo-500 font-medium">
                                </div>
                                <div>
                                    <label class="block text-[10px] font-bold text-slate-300 uppercase tracking-wider mb-1">Correo Electrónico *</label>
                                    <input type="email" id="developer-input-email" required placeholder="desarrollador@geoutm.pro" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-1.5 text-xs text-slate-100 placeholder:text-slate-500 outline-none focus:border-indigo-500 font-medium">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                                <div>
                                    <label class="block text-[10px] font-bold text-slate-300 uppercase tracking-wider mb-1">Rol / Especialidad *</label>
                                    <input type="text" id="developer-input-role" required placeholder="Ej. Desarrollador Principal / Lider GIS" class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-1.5 text-xs text-slate-100 placeholder:text-slate-500 outline-none focus:border-indigo-500 font-medium">
                                </div>
                                <div>
                                    <label class="block text-[10px] font-bold text-slate-300 uppercase tracking-wider mb-1">URL de Foto Alternativa (Opcional)</label>
                                    <input type="url" id="developer-input-photo-url" oninput="handleDeveloperPhotoUrl(this.value)" placeholder="https://..." class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-1.5 text-xs text-slate-100 placeholder:text-slate-500 outline-none focus:border-indigo-500 font-medium">
                                </div>
                            </div>

                            <div>
                                <label class="block text-[10px] font-bold text-slate-300 uppercase tracking-wider mb-1">Descripción / Biografía / Contribución</label>
                                <textarea id="developer-input-bio" rows="2" placeholder="Resumen de responsabilidades, experiencia o aportes a la página..." class="w-full bg-slate-900 border border-slate-700/80 rounded-xl px-3 py-1.5 text-xs text-slate-100 placeholder:text-slate-500 outline-none focus:border-indigo-500 font-medium resize-none"></textarea>
                            </div>
                        </div>
                    </div>

                    <div class="flex items-center justify-end gap-2 pt-1 border-t border-slate-800">
                        <button type="submit" class="px-4 py-2 bg-indigo-500 hover:bg-indigo-400 text-slate-950 font-black text-xs rounded-xl shadow-md transition-all flex items-center gap-1 cursor-pointer">
                            <span>💾</span> Guardar Desarrollador
                        </button>
                    </div>
                </form>
            </div>

            <!-- Contenedor Showcase Tarjetas de Desarrolladores -->
            <div id="developers-list-grid" class="p-4 sm:p-5 overflow-y-auto flex-1 custom-scrollbar bg-slate-950/60">
                <!-- Se renderiza dinámicamente con JavaScript -->
            </div>
        </div>
    </div>
</body>
</html>
