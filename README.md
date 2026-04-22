<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Ladder Safety</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body { font-family: system-ui, -apple-system, sans-serif; }
        .number { transition: all 0.4s ease; }
    </style>
</head>
<body class="bg-zinc-950 text-white min-h-screen">

    <div class="max-w-md mx-auto px-6 py-10">

        <div class="flex justify-between items-center mb-8">
            <h1 class="text-3xl font-semibold">Ladder Safety</h1>
            <button onclick="toggleHelp()" class="text-3xl opacity-70">ℹ️</button>
        </div>

        <!-- Current Angle -->
        <div class="text-center mb-8">
            <div id="angle" class="number text-[108px] font-bold leading-none text-emerald-400 tabular-nums">75.0°</div>
            <div class="text-zinc-400 text-xl -mt-4">ladder angle</div>
        </div>

        <!-- Status Indicator -->
        <div id="status-box" class="rounded-3xl py-6 px-8 mb-10 text-center transition-all">
            <div id="status" class="text-2xl font-semibold">Safe • Follow 4:1 rule</div>
            <div id="advice" class="text-zinc-400 mt-2 text-sm">≈75° is ideal</div>
        </div>

        <!-- Simple Visual -->
        <div class="relative mx-auto w-72 h-56 flex justify-center">
            <svg width="280" height="220" viewBox="0 0 280 220" fill="none" xmlns="http://www.w3.org/2000/svg">
                <!-- Wall -->
                <line x1="220" y1="40" x2="220" y2="200" stroke="#3f3f46" stroke-width="28" stroke-linecap="round"/>
                <!-- Ground -->
                <line x1="40" y1="200" x2="260" y2="200" stroke="#3f3f46" stroke-width="22" stroke-linecap="round"/>
                <!-- Ladder -->
                <line id="ladder" x1="40" y1="200" x2="220" y2="60" stroke="#10b981" stroke-width="18" stroke-linecap="round"/>
                <!-- Angle arc -->
                <path id="arc" d="M 60 190 Q 90 150 120 150" fill="none" stroke="#10b981" stroke-width="8" stroke-linecap="round"/>
            </svg>
        </div>

        <!-- Info footer -->
        <div class="mt-12 text-center">
            <div onclick="requestPermission()" id="enable-bar"
                 class="bg-zinc-900 hover:bg-zinc-800 cursor-pointer rounded-3xl py-4 px-6 text-sm flex items-center justify-between">
                <div class="flex items-center gap-3">
                    <div id="dot" class="w-3 h-3 bg-amber-400 rounded-full"></div>
                    <span id="status-text">Tap to enable sensors • Place phone along ladder</span>
                </div>
            </div>
        </div>

        <div class="text-[10px] text-zinc-500 text-center mt-8">
            Based on OSHA 4:1 rule • ~75° is safest for extension ladders
        </div>
    </div>

    <!-- Help Modal -->
    <div id="help-modal" class="hidden fixed inset-0 bg-black/80 flex items-end">
        <div class="bg-zinc-900 w-full rounded-t-3xl p-8 space-y-6">
            <h2 class="text-2xl font-semibold">Ladder Safety Tips</h2>
            <div class="space-y-5 text-sm text-zinc-300">
                <div><strong>4:1 Rule (OSHA):</strong> For every 4 feet of height the ladder reaches, move the base 1 foot away from the wall.</div>
                <div><strong>Ideal angle:</strong> Approximately 75° from horizontal.</div>
                <div><strong>Too steep (&gt;80°):</strong> Risk of tipping backward.</div>
                <div><strong>Too flat (&lt;70°):</strong> Risk of base sliding out.</div>
                <div class="pt-3 border-t border-white/10">
                    <strong>Extra tips:</strong><br>
                    • Extend ladder 3 feet above roof edge<br>
                    • Secure top and bottom when possible<br>
                    • Keep 3 points of contact while climbing
                </div>
            </div>
            <button onclick="toggleHelp()" 
                    class="w-full py-4 bg-emerald-500 rounded-2xl text-black font-semibold">
                Got it
            </button>
        </div>
    </div>

    <script>
        let angleEl, statusEl, adviceEl, ladderLine, dot, statusText;
        let isActive = false;
        let lastUpdate = 0;
        const UPDATE_INTERVAL = 250; // ms for smooth but stable reading

        function calculateAngle(accel) {
            if (!accel) return 75;
            const magnitude = Math.hypot(accel.x || 0, accel.y || 0, accel.z || 0) || 9.81;
            const z = Math.abs(accel.z || 0);
            const angleRad = Math.acos(Math.min(z / magnitude, 1));
            return angleRad * (180 / Math.PI);
        }

        function updateDisplay(angle) {
            const rounded = Math.round(angle * 10) / 10;
            angleEl.textContent = rounded.toFixed(1) + "°";

            // Update ladder visual (simple angle simulation)
            const clamped = Math.max(45, Math.min(85, rounded));
            const rise = 140 * Math.sin((clamped) * Math.PI / 180);
            ladderLine.setAttribute("y2", 200 - rise);

            // Safety status
            let color = "emerald";
            let message = "Good angle";
            let sub = "≈75° is ideal";

            if (rounded > 82) {
                color = "amber";
                message = "Too steep";
                sub = "Risk of tipping backward";
            } else if (rounded < 68) {
                color = "red";
                message = "Too flat";
                sub = "Base may slide out";
            } else if (rounded >= 72 && rounded <= 78) {
                color = "emerald";
                message = "Safe • Excellent";
                sub = "Follows 4:1 rule well";
            }

            statusEl.textContent = message;
            adviceEl.textContent = sub;
            statusEl.parentElement.className = `rounded-3xl py-6 px-8 mb-10 text-center bg-zinc-900 border border-${color}-500/30`;
        }

        function handleMotion(e) {
            if (!isActive) return;
            if (Date.now() - lastUpdate < UPDATE_INTERVAL) return;
            lastUpdate = Date.now();

            const angle = calculateAngle(e.accelerationIncludingGravity);
            updateDisplay(angle);
        }

        function requestPermission() {
            if (typeof DeviceMotionEvent !== "undefined" && 
                typeof DeviceMotionEvent.requestPermission === "function") {
                DeviceMotionEvent.requestPermission().then(state => {
                    if (state === "granted") startSensors();
                });
            } else {
                startSensors();
            }
        }

        function startSensors() {
            isActive = true;
            dot.classList.remove("bg-amber-400");
            dot.classList.add("bg-emerald-400");
            statusText.textContent = "Sensors active • Hold phone along ladder";

            window.addEventListener("devicemotion", handleMotion, { passive: true });
            updateDisplay(75); // safe default
        }

        function toggleHelp() {
            document.getElementById("help-modal").classList.toggle("hidden");
        }

        window.onload = () => {
            angleEl = document.getElementById("angle");
            statusEl = document.getElementById("status");
            adviceEl = document.getElementById("advice");
            ladderLine = document.getElementById("ladder");
            dot = document.getElementById("dot");
            statusText = document.getElementById("status-text");

            // Make the bar clickable
            document.getElementById("enable-bar").addEventListener("click", requestPermission);

            // Initial display
            updateDisplay(75);
        };
    </script>
</body>
</html>