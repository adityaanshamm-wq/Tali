```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Clap to Find Phone - Tali Baja Kar Phone Dhundhein</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Inter Font -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            -webkit-tap-highlight-color: transparent;
        }

        /* Pulsing glow when actively listening */
        @keyframes pulse-listening {
            0%, 100% {
                box-shadow: 0 0 25px rgba(16, 185, 129, 0.35), inset 0 0 20px rgba(16, 185, 129, 0.15);
            }
            50% {
                box-shadow: 0 0 48px rgba(16, 185, 129, 0.7), inset 0 0 32px rgba(16, 185, 129, 0.3);
            }
        }

        .status-listening-ring {
            animation: pulse-listening 1.8s ease-in-out infinite;
        }

        /* Full-screen strobe alarm flash (Red, White, Yellow) */
        @keyframes strobe-ringing {
            0%, 32% { background-color: #dc2626; }
            33%, 65% { background-color: #ffffff; }
            66%, 100% { background-color: #facc15; }
        }

        .alarm-flash {
            animation: strobe-ringing 0.25s infinite !important;
        }

        /* Giant stop button pulse */
        @keyframes stop-pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        .btn-stop-pulse {
            animation: stop-pulse 0.7s ease-in-out infinite;
        }

        /* Custom styled range slider for mobile usability */
        input[type="range"] {
            -webkit-appearance: none;
            appearance: none;
            background: transparent;
            cursor: pointer;
        }

        input[type="range"]::-webkit-slider-runnable-track {
            height: 8px;
            border-radius: 9999px;
            background: #1e293b;
            border: 1px solid #334155;
        }

        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            height: 22px;
            width: 22px;
            border-radius: 9999px;
            background: #3b82f6;
            border: 3px solid #ffffff;
            margin-top: -8px;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.4);
        }

        input[type="range"]::-moz-range-track {
            height: 8px;
            border-radius: 9999px;
            background: #1e293b;
            border: 1px solid #334155;
        }

        input[type="range"]::-moz-range-thumb {
            height: 22px;
            width: 22px;
            border-radius: 9999px;
            background: #3b82f6;
            border: 3px solid #ffffff;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.4);
        }
    </style>
</head>
<body class="min-h-screen bg-slate-950 text-slate-100 flex items-center justify-center p-4 select-none overflow-x-hidden">

    <!-- Full-Screen Flashing Alarm Overlay -->
    <div id="alarmOverlay" class="fixed inset-0 z-50 hidden alarm-flash flex flex-col items-center justify-center p-6 text-center">
        <div class="bg-slate-950/92 backdrop-blur-md border-4 border-white/90 rounded-3xl p-8 max-w-sm w-full shadow-2xl">
            <div class="w-20 h-20 mx-auto mb-4 rounded-full bg-red-600/20 border-2 border-red-500 flex items-center justify-center animate-bounce">
                <svg class="w-10 h-10 text-red-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M14.857 17.082a23.848 23.848 0 005.454-1.31A8.967 8.967 0 0118 9.75v-.7V9A6 6 0 006 9v.75a8.967 8.967 0 01-2.312 6.022c1.733.64 3.56 1.085 5.455 1.31m5.714 0a24.255 24.255 0 01-5.714 0m5.714 0a3 3 0 11-5.714 0" />
                </svg>
            </div>
            <h2 class="text-2xl sm:text-3xl font-extrabold text-white tracking-tight mb-2">Tali Suna! Alarm Baj Raha Hai!</h2>
            <p class="text-slate-300 text-sm mb-8">Alarm tab tak bajega jab tak aap band nahi karenge.</p>
            <button id="stopAlarmBtn" class="btn-stop-pulse w-full py-5 px-6 rounded-2xl bg-red-600 hover:bg-red-500 active:scale-95 text-white font-extrabold text-xl shadow-xl shadow-red-600/50 border-2 border-white/50 cursor-pointer">
                Alarm Band Karein
            </button>
        </div>
    </div>

    <!-- Main Mobile-First Card -->
    <main class="w-full max-w-md bg-slate-900/90 border border-slate-800 rounded-3xl p-5 sm:p-6 shadow-2xl">
        <!-- Header & Status Badge -->
        <header class="text-center mb-5">
            <div id="statusBadge" class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-slate-800 border border-slate-700 text-xs font-bold text-slate-300 mb-3">
                <span id="statusDot" class="w-2 h-2 rounded-full bg-slate-400"></span>
                <span id="statusBadgeText">Auto-start ho raha hai...</span>
            </div>
            <h1 class="text-2xl sm:text-3xl font-extrabold tracking-tight text-white">
                Clap to Find Phone
            </h1>
            <p class="text-xs text-slate-400 mt-1">Tali Baja Kar Phone Dhundhein</p>
        </header>

        <!-- Error / Diagnostic Banner -->
        <div id="messageBox" class="hidden mb-4 p-3 rounded-2xl bg-amber-500/15 border border-amber-500/40 text-amber-200 text-xs sm:text-sm flex items-start gap-2.5">
            <svg class="w-5 h-5 text-amber-400 shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v3.75m9-.75a9 9 0 11-18 0 9 9 0 0118 0zm-9 3.75h.008v.008H12v-.008z" />
            </svg>
            <span id="messageText"></span>
        </div>

        <!-- Central Status Orb -->
        <section class="flex flex-col items-center justify-center mb-5">
            <div id="statusOrb" class="w-32 h-32 sm:w-36 sm:h-36 rounded-full bg-slate-800 border-2 border-slate-700 flex flex-col items-center justify-center transition-all duration-300 shadow-inner">
                <svg id="statusIcon" class="w-12 h-12 text-slate-400 transition-colors" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M12 18.75a6 6 0 006-6v-1.5m-6 7.5a6 6 0 01-6-6v-1.5m6 7.5v3.75m-3.75 0h7.5M12 15.75a3 3 0 01-3-3V4.5a3 3 0 116 0v8.25a3 3 0 01-3 3z" />
                </svg>
                <span id="orbLabel" class="mt-2 text-[11px] font-bold uppercase tracking-wider text-slate-400 text-center px-2">Band Hai</span>
            </div>
            <p id="statusDiagnostic" class="mt-3 text-xs sm:text-sm font-medium text-slate-300 text-center min-h-[20px]">
                Auto-start check ho raha hai...
            </p>
        </section>

        <!-- Live Volume Meter, Peak Readout & Tap-to-Set Threshold -->
        <section class="bg-slate-950/70 border border-slate-800 rounded-2xl p-4 mb-4">
            <div class="flex items-center justify-between text-xs font-medium mb-2">
                <span class="text-slate-400">
                    Live: <span id="volumePercent" class="font-bold text-white text-sm">0%</span>
                </span>
                <span class="text-slate-400">
                    Peak: <span id="peakPercent" class="font-bold text-emerald-400 text-sm">0%</span>
                </span>
                <span class="text-slate-400">
                    Trigger: <span id="thresholdPercent" class="font-bold text-amber-400 text-sm">18%</span>
                </span>
            </div>

            <!-- Interactive Bar Container -->
            <div id="meterContainer" class="relative w-full h-11 bg-slate-800 rounded-xl overflow-hidden border border-slate-700/80 touch-none cursor-ew-resize">
                <!-- Live Volume Fill -->
                <div id="volumeBar" class="h-full w-0 bg-gradient-to-r from-emerald-500 via-yellow-400 to-red-500 transition-[width] duration-75 ease-out pointer-events-none"></div>

                <!-- Bright White Vertical Threshold Marker -->
                <div id="thresholdMarker" class="absolute top-0 bottom-0 w-1.5 bg-white shadow-[0_0_12px_rgba(255,255,255,0.95)] z-10 pointer-events-none" style="left: 18%;">
                    <div class="w-4 h-4 bg-amber-400 border-2 border-white rounded-full -ml-[5px] mt-0.5 shadow-md"></div>
                </div>
            </div>

            <div class="flex justify-between text-[11px] text-slate-500 mt-1.5">
                <span>5%</span>
                <span class="text-slate-400">Bar par tap/drag karke trigger set karein</span>
                <span>80%</span>
            </div>
        </section>

        <!-- Sensitivity Slider -->
        <section class="bg-slate-950/50 border border-slate-800/80 rounded-2xl p-4 mb-5">
            <div class="flex items-center justify-between mb-2.5">
                <label for="sensitivitySlider" class="text-sm font-semibold text-slate-200">Sensitivity</label>
                <span id="sensitivityLabel" class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-blue-500/20 text-blue-400 border border-blue-500/30">
                    Ultra High (18% Trigger)
                </span>
            </div>
            <!-- Slider 0..100 maps threshold 80% (Low) down to 5% (High). Value 83 -> ~18% -->
            <input id="sensitivitySlider" type="range" min="0" max="100" value="83" class="w-full">
            <div class="flex justify-between text-[11px] text-slate-500 mt-1.5">
                <span>Low (80% - Tez Tali)</span>
                <span>High (5% - Halki Tali)</span>
            </div>
        </section>

        <!-- Action Buttons -->
        <section class="flex flex-col gap-3">
            <button id="toggleListenBtn" class="w-full py-4 px-6 rounded-2xl bg-emerald-600 hover:bg-emerald-500 active:scale-[0.98] text-white font-bold text-base shadow-lg shadow-emerald-600/25 flex items-center justify-center gap-2.5 transition-all cursor-pointer">
                <svg id="btnIcon" class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M12 18.75a6 6 0 006-6v-1.5m-6 7.5a6 6 0 01-6-6v-1.5m6 7.5v3.75m-3.75 0h7.5M12 15.75a3 3 0 01-3-3V4.5a3 3 0 116 0v8.25a3 3 0 01-3 3z" />
                </svg>
                <span id="toggleListenText">Listening Chalu Karein</span>
            </button>

            <button id="testRingBtn" class="w-full py-3.5 px-6 rounded-2xl bg-slate-800 hover:bg-slate-700 active:scale-[0.98] text-slate-200 font-semibold text-sm border border-slate-700 flex items-center justify-center gap-2 transition-all cursor-pointer">
                <svg class="w-4 h-4 text-amber-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M14.857 17.082a23.848 23.848 0 005.454-1.31A8.967 8.967 0 0118 9.75v-.7V9A6 6 0 006 9v.75a8.967 8.967 0 01-2.312 6.022c1.733.64 3.56 1.085 5.455 1.31m5.714 0a24.255 24.255 0 01-5.714 0m5.714 0a3 3 0 11-5.714 0" />
                </svg>
                <span>Test Ring</span>
            </button>
        </section>

        <!-- Compact Collapsible Help / Tips -->
        <details class="mt-4 bg-slate-950/60 border border-slate-800 rounded-2xl p-3 text-xs text-slate-300">
            <summary class="font-semibold text-amber-400 cursor-pointer select-none">
                Help / Tips (Zaroori Jankari)
            </summary>
            <ul class="list-disc pl-5 mt-2 space-y-1 text-slate-400">
                <li>Is app ko <strong>Chrome browser</strong> mein alag tab mein kholein (in-app preview mein mic/audio block ho sakta hai).</li>
                <li>Phone ka <strong>Media Volume</strong> full (tez) rakhein.</li>
                <li>Agar browser auto-start block kare, to ek baar <strong>Listening Chalu Karein</strong> button dabayein.</li>
                <li>Room mein shor ho to white trigger line ko thoda upar (25%–40%) drag karein.</li>
            </ul>
        </details>

        <!-- Wake Lock Footer Status -->
        <footer class="mt-3 text-center">
            <span id="wakeLockStatus" class="text-[11px] text-slate-500">
                Screen Wake Lock: Listening par active hoga
            </span>
        </footer>
    </main>

    <script>
        // --- DOM Elements ---
        const toggleListenBtn = document.getElementById('toggleListenBtn');
        const toggleListenText = document.getElementById('toggleListenText');
        const btnIcon = document.getElementById('btnIcon');
        const testRingBtn = document.getElementById('testRingBtn');
        const stopAlarmBtn = document.getElementById('stopAlarmBtn');
        const alarmOverlay = document.getElementById('alarmOverlay');

        const statusBadge = document.getElementById('statusBadge');
        const statusDot = document.getElementById('statusDot');
        const statusBadgeText = document.getElementById('statusBadgeText');

        const statusOrb = document.getElementById('statusOrb');
        const statusIcon = document.getElementById('statusIcon');
        const orbLabel = document.getElementById('orbLabel');
        const statusDiagnostic = document.getElementById('statusDiagnostic');

        const volumeBar = document.getElementById('volumeBar');
        const volumePercent = document.getElementById('volumePercent');
        const peakPercent = document.getElementById('peakPercent');
        const meterContainer = document.getElementById('meterContainer');
        const thresholdMarker = document.getElementById('thresholdMarker');
        const thresholdPercent = document.getElementById('thresholdPercent');

        const sensitivitySlider = document.getElementById('sensitivitySlider');
        const sensitivityLabel = document.getElementById('sensitivityLabel');

        const messageBox = document.getElementById('messageBox');
        const messageText = document.getElementById('messageText');
        const wakeLockStatus = document.getElementById('wakeLockStatus');

        // --- App State ---
        let isListening = false;
        let isRinging = false;
        let audioCtx = null;
        let analyser = null;
        let mediaStream = null;
        let animationFrameId = null;
        let timeDataArray = null;
        let freqDataArray = null;

        let alarmIntervalId = null;
        let alarmToggle = false;
        let vibrateIntervalId = null;
        let peakLevel = 0;
        let cooldownUntil = 0;
        const COOLDOWN_MS = 500;

        let wakeLock = null;

        // --- Helper: Show / Hide Message Banner ---
        function showMessage(msg) {
            messageText.textContent = msg;
            messageBox.classList.remove('hidden');
        }

        function hideMessage() {
            messageBox.classList.add('hidden');
        }

        // --- 1. Single Shared AudioContext Unlock ---
        async function ensureAudioUnlocked() {
            const AudioCtx = window.AudioContext || window.webkitAudioContext;
            if (!AudioCtx) {
                throw new Error('Aapka browser Web Audio API support nahi karta.');
            }
            if (!audioCtx || audioCtx.state === 'closed') {
                audioCtx = new AudioCtx();
            }
            if (audioCtx.state === 'suspended') {
                await audioCtx.resume();
            }
            // Play 1-sample silent buffer to prime audio output on mobile browsers
            const silentBuffer = audioCtx.createBuffer(1, 1, 22050);
            const source = audioCtx.createBufferSource();
            source.buffer = silentBuffer;
            source.connect(audioCtx.destination);
            source.start(0);
        }

        // --- 6. Screen Wake Lock API ---
        async function requestWakeLock() {
            if ('wakeLock' in navigator) {
                try {
                    wakeLock = await navigator.wakeLock.request('screen');
                    wakeLockStatus.textContent = 'Screen Wake Lock: Active (Phone sleep nahi hoga)';
                    wakeLockStatus.className = 'text-[11px] text-emerald-400';
                    wakeLock.addEventListener('release', () => {
                        if (!isListening) {
                            wakeLockStatus.textContent = 'Screen Wake Lock: Listening par active hoga';
                            wakeLockStatus.className = 'text-[11px] text-slate-500';
                        }
                    });
                } catch (err) {
                    wakeLockStatus.textContent = 'Screen Wake Lock: Supported nahi / block hai';
                    wakeLockStatus.className = 'text-[11px] text-slate-500';
                }
            } else {
                wakeLockStatus.textContent = 'Screen Wake Lock: Is browser mein available nahi';
            }
        }

        function releaseWakeLock() {
            if (wakeLock) {
                wakeLock.release().catch(() => {});
                wakeLock = null;
            }
            wakeLockStatus.textContent = 'Screen Wake Lock: Listening par active hoga';
            wakeLockStatus.className = 'text-[11px] text-slate-500';
        }

        document.addEventListener('visibilitychange', () => {
            if (document.visibilityState === 'visible' && isListening) {
                requestWakeLock();
            }
        });

        // --- 3. Sensitivity Slider & Tap/Drag Threshold (5% to 80%, default 18%) ---
        function getThresholdPercent() {
            const sens = parseInt(sensitivitySlider.value, 10);
            // sens = 0 -> 80% threshold, sens = 100 -> 5% threshold, sens = 83 -> 18%
            return Math.round(80 - (sens / 100) * 75);
        }

        function updateSensitivityUI() {
            const sens = parseInt(sensitivitySlider.value, 10);
            const threshold = getThresholdPercent();

            thresholdPercent.textContent = `${threshold}%`;
            thresholdMarker.style.left = `${threshold}%`;

            if (sens < 35) {
                sensitivityLabel.textContent = `Low (${threshold}% Trigger)`;
            } else if (sens < 65) {
                sensitivityLabel.textContent = `Medium (${threshold}% Trigger)`;
            } else {
                sensitivityLabel.textContent = `Ultra High (${threshold}% Trigger)`;
            }
        }

        let isDragging = false;
        function setThresholdFromPointer(clientX) {
            const rect = meterContainer.getBoundingClientRect();
            const ratio = Math.max(0, Math.min(1, (clientX - rect.left) / rect.width));
            const threshold = Math.max(5, Math.min(80, ratio * 100));
            const sens = Math.round(((80 - threshold) / 75) * 100);
            sensitivitySlider.value = Math.max(0, Math.min(100, sens));
            updateSensitivityUI();
        }

        meterContainer.addEventListener('pointerdown', (e) => {
            isDragging = true;
            meterContainer.setPointerCapture(e.pointerId);
            setThresholdFromPointer(e.clientX);
        });
        meterContainer.addEventListener('pointermove', (e) => {
            if (!isDragging) return;
            setThresholdFromPointer(e.clientX);
        });
        meterContainer.addEventListener('pointerup', () => { isDragging = false; });
        meterContainer.addEventListener('pointercancel', () => { isDragging = false; });

        sensitivitySlider.addEventListener('input', updateSensitivityUI);
        updateSensitivityUI();

        // --- UI State Helper ---
        function setUIState(state, diagnosticText) {
            if (state === 'idle') {
                statusBadge.className = 'inline-flex items-center gap-2 px-3 py-1 rounded-full bg-slate-800 border border-slate-700 text-xs font-bold text-slate-300 mb-3';
                statusDot.className = 'w-2 h-2 rounded-full bg-slate-400';
                statusBadgeText.textContent = 'Band Hai';

                statusOrb.className = 'w-32 h-32 sm:w-36 sm:h-36 rounded-full bg-slate-800 border-2 border-slate-700 flex flex-col items-center justify-center transition-all duration-300 shadow-inner';
                statusIcon.className = 'w-12 h-12 text-slate-400 transition-colors';
                orbLabel.className = 'mt-2 text-[11px] font-bold uppercase tracking-wider text-slate-400 text-center px-2';
                orbLabel.textContent = 'Band Hai';

                toggleListenBtn.className = 'w-full py-4 px-6 rounded-2xl bg-emerald-600 hover:bg-emerald-500 active:scale-[0.98] text-white font-bold text-base shadow-lg shadow-emerald-600/25 flex items-center justify-center gap-2.5 transition-all cursor-pointer';
                toggleListenText.textContent = 'Listening Chalu Karein';
                btnIcon.innerHTML = '<path stroke-linecap="round" stroke-linejoin="round" d="M12 18.75a6 6 0 006-6v-1.5m-6 7.5a6 6 0 01-6-6v-1.5m6 7.5v3.75m-3.75 0h7.5M12 15.75a3 3 0 01-3-3V4.5a3 3 0 116 0v8.25a3 3 0 01-3 3z" />';

                volumeBar.style.width = '0%';
                volumePercent.textContent = '0%';
                peakLevel = 0;
                peakPercent.textContent = '0%';
            } else if (state === 'listening') {
                statusBadge.className = 'inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-500/20 border border-emerald-500/40 text-xs font-bold text-emerald-300 mb-3';
                statusDot.className = 'w-2 h-2 rounded-full bg-emerald-400 animate-pulse';
                statusBadgeText.textContent = 'Listening...';

                statusOrb.className = 'w-32 h-32 sm:w-36 sm:h-36 rounded-full bg-emerald-950/80 border-2 border-emerald-400 flex flex-col items-center justify-center transition-all duration-300 status-listening-ring';
                statusIcon.className = 'w-12 h-12 text-emerald-400 transition-colors';
                orbLabel.className = 'mt-2 text-[11px] font-bold uppercase tracking-wider text-emerald-300 text-center px-2';
                orbLabel.textContent = 'Listening...';

                toggleListenBtn.className = 'w-full py-4 px-6 rounded-2xl bg-red-600 hover:bg-red-500 active:scale-[0.98] text-white font-bold text-base shadow-lg shadow-red-600/25 flex items-center justify-center gap-2.5 transition-all cursor-pointer';
                toggleListenText.textContent = 'Listening Band Karein';
                btnIcon.innerHTML = '<path stroke-linecap="round" stroke-linejoin="round" d="M5.25 7.5A2.25 2.25 0 017.5 5.25h9a2.25 2.25 0 012.25 2.25v9a2.25 2.25 0 01-2.25 2.25h-9a2.25 2.25 0 01-2.25-2.25v-9z" />';
            } else if (state === 'ringing') {
                statusBadge.className = 'inline-flex items-center gap-2 px-3 py-1 rounded-full bg-red-500/25 border border-red-400 text-xs font-bold text-red-200 mb-3';
                statusDot.className = 'w-2 h-2 rounded-full bg-red-400 animate-ping';
                statusBadgeText.textContent = 'Tali Suna! Alarm Baj Raha Hai!';

                statusOrb.className = 'w-32 h-32 sm:w-36 sm:h-36 rounded-full bg-red-950/90 border-2 border-red-400 flex flex-col items-center justify-center transition-all duration-300';
                statusIcon.className = 'w-12 h-12 text-red-400 transition-colors';
                orbLabel.className = 'mt-2 text-[11px] font-bold uppercase tracking-wider text-red-300 text-center px-2';
                orbLabel.textContent = 'ALARM!';
            }

            if (diagnosticText) {
                statusDiagnostic.textContent = diagnosticText;
            }
        }

        // --- 5. Non-Stop Loud Dual-Tone Siren (900Hz / 1400Hz every 250ms, GainNode 0.95) ---
        function playSirenTone() {
            if (!isRinging || !audioCtx || audioCtx.state === 'closed') return;
            if (audioCtx.state === 'suspended') {
                audioCtx.resume().catch(() => {});
            }

            const now = audioCtx.currentTime;
            const freq = alarmToggle ? 1400 : 900;
            alarmToggle = !alarmToggle;

            const osc1 = audioCtx.createOscillator();
            const osc2 = audioCtx.createOscillator();
            const gain = audioCtx.createGain();

            osc1.type = 'sawtooth';
            osc1.frequency.setValueAtTime(freq, now);

            osc2.type = 'square';
            osc2.frequency.setValueAtTime(freq * 0.5, now);

            gain.gain.setValueAtTime(0.95, now);
            gain.gain.setValueAtTime(0.95, now + 0.22);
            gain.gain.exponentialRampToValueAtTime(0.01, now + 0.245);

            osc1.connect(gain);
            osc2.connect(gain);
            gain.connect(audioCtx.destination);

            osc1.start(now);
            osc2.start(now);
            osc1.stop(now + 0.25);
            osc2.stop(now + 0.25);
        }

        async function triggerAlarm(reasonText = 'Tali Suna! Alarm Baj Raha Hai!') {
            if (isRinging) return;
            isRinging = true;
            alarmToggle = false;
            setUIState('ringing', reasonText);
            alarmOverlay.classList.remove('hidden');

            try {
                await ensureAudioUnlocked();
                playSirenTone();
                alarmIntervalId = setInterval(playSirenTone, 250);
            } catch (err) {
                showMessage('Audio play nahi ho saka. Screen par tap karke dobara koshish karein.');
            }

            if ('vibrate' in navigator) {
                navigator.vibrate([400, 150, 400]);
                vibrateIntervalId = setInterval(() => {
                    if (isRinging) {
                        navigator.vibrate([400, 150, 400]);
                    }
                }, 1050);
            }
        }

        function stopAlarm() {
            isRinging = false;
            alarmOverlay.classList.add('hidden');

            if (alarmIntervalId) {
                clearInterval(alarmIntervalId);
                alarmIntervalId = null;
            }
            if (vibrateIntervalId) {
                clearInterval(vibrateIntervalId);
                vibrateIntervalId = null;
            }
            if ('vibrate' in navigator) {
                navigator.vibrate(0);
            }

            // 500ms cooldown right after stopping alarm
            cooldownUntil = Date.now() + COOLDOWN_MS;
            peakLevel = 0;
            peakPercent.textContent = '0%';

            if (isListening) {
                setUIState('listening', 'Listening... Tali ka wait hai');
            } else {
                setUIState('idle', 'Alarm band ho gaya.');
            }
        }

        // --- 3. Ultra-Sensitive Clap Detection Loop ---
        function monitorAudio() {
            if (!isListening || !analyser) return;

            // A. Time-domain peak deviation from 128
            analyser.getByteTimeDomainData(timeDataArray);
            let maxDeviation = 0;
            for (let i = 0; i < timeDataArray.length; i++) {
                const dev = Math.abs(timeDataArray[i] - 128);
                if (dev > maxDeviation) maxDeviation = dev;
            }
            const timeLevel = Math.min(100, (maxDeviation / 128) * 190);

            // B. Mid/High frequency energy average
            analyser.getByteFrequencyData(freqDataArray);
            const startBin = Math.floor(freqDataArray.length * 0.1);
            const endBin = Math.floor(freqDataArray.length * 0.78);
            let sum = 0;
            for (let i = startBin; i < endBin; i++) {
                sum += freqDataArray[i];
            }
            const freqAvg = sum / (endBin - startBin);
            const freqLevel = Math.min(100, (freqAvg / 255) * 190);

            // MAX of time-domain spike and mid/high frequency energy
            const level = Math.round(Math.max(timeLevel, freqLevel));

            volumeBar.style.width = `${level}%`;
            volumePercent.textContent = `${level}%`;

            if (level > peakLevel) {
                peakLevel = level;
                peakPercent.textContent = `${peakLevel}%`;
            }

            const threshold = getThresholdPercent();
            const now = Date.now();

            if (!isRinging && level >= threshold && now >= cooldownUntil) {
                triggerAlarm('Tali Suna! Alarm Baj Raha Hai!');
            }

            animationFrameId = requestAnimationFrame(monitorAudio);
        }

        // --- 2. Raw Microphone Access (strictly to AnalyserNode, never to destination) ---
        async function startListening(isAutoAttempt = false) {
            if (!isAutoAttempt) {
                hideMessage();
            }

            if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
                showMessage('Aapke browser mein microphone supported nahi hai. Chrome mein open karein.');
                setUIState('idle', 'Mic unavailable');
                return;
            }

            try {
                await ensureAudioUnlocked();

                try {
                    mediaStream = await navigator.mediaDevices.getUserMedia({
                        audio: {
                            echoCancellation: false,
                            noiseSuppression: false,
                            autoGainControl: false
                        }
                    });
                } catch (strictErr) {
                    mediaStream = await navigator.mediaDevices.getUserMedia({ audio: true });
                }

                const source = audioCtx.createMediaStreamSource(mediaStream);
                analyser = audioCtx.createAnalyser();
                analyser.fftSize = 1024;
                analyser.smoothingTimeConstant = 0.15;

                // Connect ONLY to AnalyserNode (NEVER to audioCtx.destination)
                source.connect(analyser);

                timeDataArray = new Uint8Array(analyser.fftSize);
                freqDataArray = new Uint8Array(analyser.frequencyBinCount);

                isListening = true;
                peakLevel = 0;
                cooldownUntil = Date.now() + COOLDOWN_MS;
                hideMessage();
                setUIState('listening', 'Listening... Tali ka wait hai');
                await requestWakeLock();
                monitorAudio();
            } catch (err) {
                stopListening();
                if (isAutoAttempt) {
                    setUIState('idle', 'Auto-start block hua — Neeche button dabayein');
                    showMessage('Browser security ke kaaran mic auto-start nahi hua. Start karne ke liye "Listening Chalu Karein" par ek baar tap karein.');
                } else {
                    const msg = err && err.name === 'NotAllowedError'
                        ? 'Microphone permission denied! Browser settings mein Mic Allow karein aur dobara try karein.'
                        : 'Microphone access block ya unavailable hai. App ko Chrome mein kholein.';
                    showMessage(msg);
                    setUIState('idle', 'Error: Mic blocked / denied');
                }
            }
        }

        function stopListening() {
            isListening = false;
            if (animationFrameId) {
                cancelAnimationFrame(animationFrameId);
                animationFrameId = null;
            }
            if (mediaStream) {
                mediaStream.getTracks().forEach(track => track.stop());
                mediaStream = null;
            }
            analyser = null;
            releaseWakeLock();
            if (!isRinging) {
                setUIState('idle', 'Listening band hai.');
            }
        }

        // --- Event Listeners ---
        toggleListenBtn.addEventListener('click', () => {
            if (isListening) {
                stopListening();
            } else {
                startListening(false);
            }
        });

        testRingBtn.addEventListener('click', () => {
            hideMessage();
            triggerAlarm('Test Ring chalu hai! Band karne ke liye button dabayein.');
        });

        stopAlarmBtn.addEventListener('click', stopAlarm);

        // --- 1. Auto-attempt listening on page load ---
        window.addEventListener('load', () => {
            startListening(true);
        });
    </script>
</body>
</html>
```
