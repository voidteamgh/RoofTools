<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Roof Pitch</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body { font-family: system-ui, -apple-system, sans-serif; }
        .number { transition: all 0.3s ease; }
    </style>
</head>
<body class="bg-zinc-950 text-white min-h-screen">

    <div class="max-w-md mx-auto px-6 py-10">

        <div class="flex justify-between items-center mb-10">
            <h1 class="text-3xl font-semibold">Roof Pitch</h1>
            <button onclick="toggleHelp()" class="text-3xl opacity-70">ℹ️</button>
        </div>

        <!-- Angle -->
        <div class="text-center mb-8">
            <div id="angle" class="number text-[110px] font-bold leading-none text-emerald-400 tabular-nums">0.0°</div>
            <div class="text-zinc-400 text-xl -mt-3">from horizontal</div>
        </div>

        <!-- Pitch -->
        <div class="bg-zinc-900 rounded-3xl py-8 px-10 text-center mb-12">
            <div class="uppercase text-emerald-400 text-xs tracking-[2px] font-medium mb-2">Pitch</div>
            <div id="pitch" class="number text-7xl font-semibold tabular-nums text-white">0:12</div>
        </div>

        <!-- Simple Gauge -->
        <div class="relative mx-auto w-80 h-48">
            <svg width="320" height="200" viewBox="0 0 320 200" class="gauge">
                <line x1="40" y1="170" x2="280" y2="170" stroke="#27272a" stroke-width="22" stroke-linecap="round"/>
                <line id="slope" x1="40" y1="170" x2="280" y2="80" stroke="#10b981" stroke-width="22" stroke-linecap="round"/>
                <circle cx="40" cy="170" r="12" fill="#10b981"/>
            </svg>
        </div>

        <!-- Status -->
        <div onclick="requestPermission()" id="status-bar"
             class="mt-12 bg-zinc-900 hover:bg-zinc-800 cursor-pointer rounded-3xl py-4 px-6 flex items-center justify-between text-sm">
            <div class="flex items-center gap-3">
                <div id="dot" class="w-3 h-3 bg-amber-400 rounded-full"></div>
                <span id="status-text">Tap to enable accelerometer</span>
            </div>
            <span class="text-emerald-400 text-xs font-medium">ENABLE</span>
        </div>

        <div class="text-center text-[10px] text-zinc-500 mt-8">
            More stable readings • Updated every 300ms
        </div>
    </div>

    <!-- Help Modal -->
    <div id="help-modal" class="hidden fixed inset-0 bg-black/80 flex items-end">
        <div class="bg-zinc-900 w-full rounded-t-3xl p-8 space-y-6">
            <h2 class="text-xl font-semibold">How to use</h2>
            <div class="space-y-4 text-sm text-zinc-300">
                <div>1. Open this page in Safari on iPhone</div>
                <div>2. Place your iPhone flat on the roof surface</div>
                <div>3. Tap "ENABLE" and allow motion access</div>
            </div>
            <button onclick="toggleHelp()" 
                    class="w-full py-4 bg-emerald-500 rounded-2xl text-black font-semibold">
                Got it
            </button>
        </div>
    </div>

    <script>
        let angleEl, pitchEl, slopeEl, statusText, dot;
        let currentAngle = 0;
        let lastUpdate = 0;
        let isActive = false;

        // Slower, more stable update rate
        const UPDATE_INTERVAL = 300; // ms (increased from real-time)

        function calculateAngle(accel) {
            if (!accel) return 0;
            const magnitude = Math.hypot(accel.x || 0, accel.y || 0, accel.z || 0) || 9.81;
            const z = Math.abs(accel.z || 0);
            const angleRad = Math.acos(Math.min(z / magnitude, 1));
            return (angleRad * 180 / Math.PI);
        }

        function angleToPitch(angle) {
            if (angle < 0.3) return "0:12";
            const rise = 12 * Math.tan(angle * Math.PI / 180);
            return rise.toFixed(1) + ":12";
        }

        function updateDisplay(angle) {
            currentAngle = Math.round(angle * 10) / 10; // round to 1 decimal

            angleEl.textContent = currentAngle.toFixed(1) + "°";
            pitchEl.textContent = angleToPitch(currentAngle);

            // Update gauge (simple linear slope)
            const maxRise = 110;
            const rise = Math.min(maxRise, maxRise * Math.sin(currentAngle * Math.PI / 180));
            slopeEl.setAttribute("y2", 170 - rise);
        }

        function handleMotion(event) {
            if (!isActive) return;

            const now = Date.now();
            if (now - lastUpdate < UPDATE_INTERVAL) return; // throttle updates

            lastUpdate = now;

            const angle = calculateAngle(event.accelerationIncludingGravity);
            updateDisplay(angle);
        }

        function requestPermission() {
            if (typeof DeviceMotionEvent !== "undefined" && 
                typeof DeviceMotionEvent.requestPermission === "function") {
                
                DeviceMotionEvent.requestPermission().then(permission => {
                    if (permission === "granted") {
                        startSensors();
                    }
                });
            } else {
                startSensors();
            }
        }

        function startSensors() {
            isActive = true;
            dot.classList.remove("bg-amber-400");
            dot.classList.add("bg-emerald-400");
            statusText.textContent = "Accelerometer active • Stable mode";

            // Remove old listeners if any
            window.removeEventListener("devicemotion", handleMotion);
            window.addEventListener("devicemotion", handleMotion, { passive: true });

            // Show initial flat reading
            setTimeout(() => updateDisplay(0), 100);
        }

        function toggleHelp() {
            document.getElementById("help-modal").classList.toggle("hidden");
        }

        // Copy current reading
        function copyReading() {
            const text = `Roof Angle: ${currentAngle.toFixed(1)}°\nPitch: ${angleToPitch(currentAngle)}`;
            navigator.clipboard.writeText(text).then(() => {
                const bar = document.getElementById("status-bar");
                const original = bar.innerHTML;
                bar.style.transition = "all 0.2s";
                bar.innerHTML = `<span class="text-emerald-400">✅ Copied to clipboard</span>`;
                setTimeout(() => {
                    bar.innerHTML = original;
                }, 1800);
            });
        }

        // Initialize
        window.onload = () => {
            angleEl = document.getElementById("angle");
            pitchEl = document.getElementById("pitch");
            slopeEl = document.getElementById("slope");
            statusText = document.getElementById("status-text");
            dot = document.getElementById("dot");

            // Make status bar also copy the result on long press (optional)
            const statusBar = document.getElementById("status-bar");
            statusBar.addEventListener("dblclick", copyReading);

            // Initial display
            updateDisplay(0);
        };
    </script>
</body>
</html>
