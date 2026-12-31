<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>MUTOU SPEED CREW | 木頭飆車團</title>
    <!-- 引入 Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- 引入 Three.js (r128) -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;700;900&family=Orbitron:wght@600;800;900&display=swap');

        * {
            user-select: none;
            -webkit-user-select: none;
            touch-action: none;
        }

        body {
            margin: 0;
            padding: 0;
            overflow: hidden;
            background-color: #05020d;
            font-family: 'Noto Sans TC', sans-serif;
            color: #ffffff;
        }

        .font-cyber {
            font-family: 'Orbitron', 'Noto Sans TC', sans-serif;
        }

        #canvas-container {
            position: fixed;
            inset: 0;
            z-index: 1;
        }

        /* 賽博龐克毛玻璃面板 */
        .cyber-glass {
            background: rgba(10, 6, 26, 0.58);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 1px solid rgba(0, 243, 255, 0.3);
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.65), inset 0 0 18px rgba(0, 243, 255, 0.08);
        }

        .cyber-glass-pink {
            background: rgba(20, 4, 28, 0.62);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 1px solid rgba(255, 0, 170, 0.45);
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.65), inset 0 0 18px rgba(255, 0, 170, 0.12);
        }

        /* 發光霓虹按鈕 */
        .neon-btn {
            background: linear-gradient(135deg, rgba(0, 243, 255, 0.25), rgba(255, 0, 170, 0.35));
            border: 1px solid #00f3ff;
            box-shadow: 0 0 22px rgba(0, 243, 255, 0.45), inset 0 0 12px rgba(255, 0, 170, 0.3);
            text-shadow: 0 0 8px rgba(0, 243, 255, 0.9);
            transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .neon-btn:hover {
            background: linear-gradient(135deg, rgba(0, 243, 255, 0.5), rgba(255, 0, 170, 0.6));
            box-shadow: 0 0 36px rgba(0, 243, 255, 0.8), 0 0 18px rgba(255, 0, 170, 0.6);
            transform: translateY(-2px) scale(1.03);
        }

        .neon-btn:active {
            transform: translateY(1px) scale(0.97);
        }

        /* 氮氣加速全螢幕邊緣特效 */
        #nitro-vignette {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 12;
            background: radial-gradient(circle, transparent 48%, rgba(0, 243, 255, 0.38) 85%, rgba(255, 0, 170, 0.45) 100%);
            opacity: 0;
            transition: opacity 0.25s ease;
        }

        /* 擦身而過提示文字動畫 */
        @keyframes popUp {
            0% { transform: translate(-50%, 10px) scale(0.7); opacity: 0; }
            25% { transform: translate(-50%, -10px) scale(1.15); opacity: 1; }
            100% { transform: translate(-50%, -45px) scale(1); opacity: 0; }
        }

        .near-miss-toast {
            position: fixed;
            left: 50%;
            top: 28%;
            z-index: 25;
            pointer-events: none;
            animation: popUp 0.9s cubic-bezier(0.16, 1, 0.3, 1) forwards;
            text-shadow: 0 0 14px rgba(255, 0, 170, 0.9), 0 0 28px rgba(0, 243, 255, 0.8);
        }

        /* 撞擊紅閃 */
        #crash-flash {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 14;
            background: radial-gradient(circle, rgba(255, 40, 80, 0.25), rgba(255, 0, 60, 0.78));
            opacity: 0;
            transition: opacity 0.12s ease-out;
        }

        /* 微掃描線質感 */
        .scanlines {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 10;
            background: linear-gradient(to bottom, transparent 50%, rgba(0,0,0,0.09) 50%);
            background-size: 100% 4px;
            opacity: 0.45;
        }

        ::-webkit-scrollbar { display: none; }
    </style>
</head>
<body>

    <!-- 3D 渲染容器 -->
    <div id="canvas-container"></div>

    <!-- 視覺濾鏡層 -->
    <div class="scanlines"></div>
    <div id="nitro-vignette"></div>
    <div id="crash-flash"></div>

    <!-- 遊戲中 HUD -->
    <div id="hud" class="fixed inset-0 z-20 pointer-events-none flex flex-col justify-between p-4 sm:p-6 hidden">
        <!-- 頂部：分數、連擊與音效 -->
        <div class="flex justify-between items-start gap-3">
            <!-- 分數與最高紀錄 -->
            <div class="cyber-glass rounded-2xl px-4 py-2.5 sm:px-6 sm:py-3">
                <div class="flex items-baseline gap-2.5">
                    <span class="text-xs font-bold tracking-widest text-cyan-300">分數</span>
                    <span id="score-display" class="font-cyber text-2xl sm:text-4xl font-black text-white drop-shadow-[0_0_12px_rgba(0,243,255,0.7)]">0</span>
                </div>
                <div class="flex items-center gap-3 mt-1 text-xs text-slate-300">
                    <span>最高紀錄: <strong id="highscore-display" class="font-cyber text-fuchsia-400">0</strong></span>
                    <span id="combo-badge" class="hidden px-2 py-0.5 rounded-full bg-fuchsia-500/30 border border-fuchsia-400 text-fuchsia-200 font-bold animate-pulse">
                        連擊 x<span id="combo-display" class="font-cyber">1</span>
                    </span>
                </div>
            </div>

            <!-- 右上角：音效開關 -->
            <button id="mute-btn" class="pointer-events-auto cyber-glass rounded-xl p-3 hover:bg-cyan-500/25 transition-colors text-cyan-300 cursor-pointer" title="音效開關">
                <svg id="icon-sound-on" class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M15.536 8.464a5 5 0 010 7.072m2.828-9.9a9 9 0 010 12.728M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z"/>
                </svg>
                <svg id="icon-sound-off" class="w-6 h-6 hidden text-rose-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z"/>
                    <path stroke-linecap="round" stroke-linejoin="round" d="M17 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2"/>
                </svg>
            </button>
        </div>

        <!-- 底部：速度錶、氮氣條與行動觸控鍵 -->
        <div class="flex flex-col sm:flex-row justify-between items-end gap-4">
            <!-- 速度錶與氮氣條 -->
            <div class="cyber-glass rounded-2xl p-3.5 sm:p-4 w-full max-w-xs sm:max-w-sm">
                <div class="flex justify-between items-end mb-2">
                    <div>
                        <div class="text-[10px] tracking-[0.25em] text-cyan-300 font-bold">目前時速</div>
                        <div class="flex items-baseline gap-1.5">
                            <span id="speed-display" class="font-cyber text-3xl sm:text-4xl font-black text-white leading-none">120</span>
                            <span class="font-cyber text-xs text-cyan-400 font-bold">KM/H</span>
                        </div>
                    </div>
                    <div class="text-right">
                        <div class="text-[10px] tracking-widest text-fuchsia-300 font-bold">氮氣能量 (NITRO)</div>
                        <div id="nitro-text" class="font-cyber text-sm font-bold text-fuchsia-300">100%</div>
                    </div>
                </div>
                <div class="w-full h-3 bg-slate-950/85 rounded-full overflow-hidden border border-cyan-500/30 p-0.5">
                    <div id="nitro-bar" class="h-full rounded-full bg-gradient-to-r from-cyan-400 via-blue-500 to-fuchsia-500 transition-all duration-150 shadow-[0_0_12px_rgba(0,243,255,0.85)]" style="width: 100%;"></div>
                </div>
            </div>

            <!-- 行動裝置觸控按鈕 -->
            <div class="pointer-events-auto flex sm:hidden items-center justify-between w-full gap-3">
                <div class="flex gap-2.5">
                    <button id="touch-left" class="cyber-glass active:bg-cyan-500/40 rounded-2xl w-16 h-16 flex items-center justify-center text-cyan-300 text-2xl font-black">◀</button>
                    <button id="touch-right" class="cyber-glass active:bg-cyan-500/40 rounded-2xl w-16 h-16 flex items-center justify-center text-cyan-300 text-2xl font-black">▶</button>
                </div>
                <button id="touch-nitro" class="cyber-glass-pink active:bg-fuchsia-500/50 rounded-2xl px-6 h-16 flex items-center justify-center text-fuchsia-200 font-black tracking-widest text-sm shadow-[0_0_20px_rgba(255,0,170,0.45)]">
                    氮氣加速
                </button>
            </div>
        </div>
    </div>

    <!-- 開始畫面 Overlay -->
    <div id="start-screen" class="fixed inset-0 z-30 flex items-center justify-center p-4 bg-gradient-to-t from-slate-950/70 via-slate-950/30 to-transparent">
        <div class="cyber-glass rounded-3xl p-7 sm:p-10 max-w-lg w-full text-center relative overflow-hidden">
            <div class="absolute -top-24 -left-24 w-52 h-52 bg-cyan-500/20 rounded-full blur-3xl pointer-events-none"></div>
            <div class="absolute -bottom-24 -right-24 w-52 h-52 bg-fuchsia-500/25 rounded-full blur-3xl pointer-events-none"></div>

            <div class="inline-block px-3.5 py-1 rounded-full bg-fuchsia-500/20 border border-fuchsia-400/50 text-fuchsia-300 text-xs font-bold tracking-[0.25em] mb-4">
                MUTOU SPEED CREW
            </div>
            <h1 class="font-cyber text-3xl sm:text-5xl font-black tracking-tight text-white mb-1 drop-shadow-[0_0_20px_rgba(0,243,255,0.65)]">
                MUTOU <span class="text-cyan-400">SPEED CREW</span>
            </h1>
            <p class="text-lg font-bold tracking-[0.35em] text-fuchsia-300 mb-4">木頭飆車團</p>
            <p class="text-slate-300 text-sm mb-7 leading-relaxed">
                在雨夜的霓虹高速公路上高速穿梭，閃避車潮、貼身超車累積連擊並補充氮氣能量。
            </p>

            <!-- 操作說明 -->
            <div class="grid grid-cols-3 gap-2 sm:gap-3 mb-7 text-xs">
                <div class="bg-slate-950/60 rounded-xl p-3 border border-cyan-500/20">
                    <div class="text-cyan-300 font-bold mb-1">左右閃避</div>
                    <div class="text-slate-300">A / D 或方向鍵</div>
                </div>
                <div class="bg-slate-950/60 rounded-xl p-3 border border-fuchsia-500/25">
                    <div class="text-fuchsia-300 font-bold mb-1">氮氣加速</div>
                    <div class="text-slate-300">W / ↑ / 空白 / Shift</div>
                </div>
                <div class="bg-slate-950/60 rounded-xl p-3 border border-rose-500/20">
                    <div class="text-rose-300 font-bold mb-1">緊急煞車</div>
                    <div class="text-slate-300">S / 下方向鍵</div>
                </div>
            </div>

            <button id="start-btn" class="neon-btn w-full py-4 rounded-2xl text-lg font-black tracking-[0.22em] text-white cursor-pointer">
                立即發車
            </button>
        </div>
    </div>

    <!-- 遊戲結束畫面 Overlay -->
    <div id="gameover-screen" class="fixed inset-0 z-30 flex items-center justify-center p-4 bg-slate-950/65 backdrop-blur-md hidden">
        <div class="cyber-glass-pink rounded-3xl p-8 sm:p-10 max-w-md w-full text-center">
            <div class="inline-block px-3.5 py-1 rounded-full bg-rose-500/25 border border-rose-400/60 text-rose-300 text-xs font-bold tracking-[0.25em] mb-3">
                系統警報：車輛毀損
            </div>
            <h2 class="text-3xl sm:text-4xl font-black text-white mb-6">遊戲結束</h2>

            <div class="grid grid-cols-2 gap-4 mb-8">
                <div class="bg-slate-950/65 rounded-2xl p-4 border border-cyan-500/25">
                    <div class="text-xs text-slate-400 mb-1">本次得分</div>
                    <div id="final-score" class="font-cyber text-3xl font-black text-cyan-400">0</div>
                </div>
                <div class="bg-slate-950/65 rounded-2xl p-4 border border-fuchsia-500/25">
                    <div class="text-xs text-slate-400 mb-1">最高紀錄</div>
                    <div id="final-highscore" class="font-cyber text-3xl font-black text-fuchsia-400">0</div>
                </div>
            </div>

            <button id="restart-btn" class="neon-btn w-full py-4 rounded-2xl text-lg font-black tracking-[0.2em] text-white cursor-pointer">
                重新開始挑戰
            </button>
        </div>
    </div>

    <script>
        // ========================================================
        // 1. 程式化音效合成引擎 (Web Audio API)
        // ========================================================
        class AudioSynth {
            constructor() {
                this.ctx = null;
                this.muted = false;
                this.engineOsc = null;
                this.engineGain = null;
                this.engineFilter = null;
            }

            init() {
                if (!this.ctx) {
                    const AudioCtx = window.AudioContext || window.webkitAudioContext;
                    this.ctx = new AudioCtx();
                    this.setupEngineHum();
                }
                if (this.ctx.state === 'suspended') {
                    this.ctx.resume();
                }
            }

            setupEngineHum() {
                this.engineOsc = this.ctx.createOscillator();
                this.engineOsc.type = 'sawtooth';
                this.engineOsc.frequency.value = 55;

                this.engineFilter = this.ctx.createBiquadFilter();
                this.engineFilter.type = 'lowpass';
                this.engineFilter.frequency.value = 260;

                this.engineGain = this.ctx.createGain();
                this.engineGain.gain.value = 0;

                this.engineOsc.connect(this.engineFilter);
                this.engineFilter.connect(this.engineGain);
                this.engineGain.connect(this.ctx.destination);
                this.engineOsc.start();
            }

            updateEngine(speedRatio, isNitro, active) {
                if (!this.ctx || !this.engineGain) return;
                const now = this.ctx.currentTime;
                if (this.muted || !active) {
                    this.engineGain.gain.setTargetAtTime(0, now, 0.1);
                    return;
                }
                const targetFreq = 48 + speedRatio * 95 + (isNitro ? 42 : 0);
                const targetCutoff = 220 + speedRatio * 550 + (isNitro ? 700 : 0);
                this.engineOsc.frequency.setTargetAtTime(targetFreq, now, 0.08);
                this.engineFilter.frequency.setTargetAtTime(targetCutoff, now, 0.08);
                this.engineGain.gain.setTargetAtTime(isNitro ? 0.095 : 0.055, now, 0.1);
            }

            playNearMiss(combo = 1) {
                if (this.muted || !this.ctx) return;
                const now = this.ctx.currentTime;
                const baseFreq = 520 + Math.min(combo, 10) * 65;
                [baseFreq, baseFreq * 1.5].forEach((f, idx) => {
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(f, now + idx * 0.05);
                    osc.frequency.exponentialRampToValueAtTime(f * 1.25, now + idx * 0.05 + 0.15);

                    gain.gain.setValueAtTime(0.08, now + idx * 0.05);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + idx * 0.05 + 0.22);

                    osc.connect(gain);
                    gain.connect(this.ctx.destination);
                    osc.start(now + idx * 0.05);
                    osc.stop(now + idx * 0.05 + 0.22);
                });
            }

            playEnergyOrb() {
                if (this.muted || !this.ctx) return;
                const now = this.ctx.currentTime;
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(660, now);
                osc.frequency.exponentialRampToValueAtTime(1320, now + 0.18);

                gain.gain.setValueAtTime(0.09, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.22);

                osc.connect(gain);
                gain.connect(this.ctx.destination);
                osc.start(now);
                osc.stop(now + 0.22);
            }

            playCrash() {
                if (this.muted || !this.ctx) return;
                const now = this.ctx.currentTime;

                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                osc.type = 'sawtooth';
                osc.frequency.setValueAtTime(120, now);
                osc.frequency.exponentialRampToValueAtTime(28, now + 0.45);
                gain.gain.setValueAtTime(0.28, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.5);
                osc.connect(gain);
                gain.connect(this.ctx.destination);
                osc.start(now);
                osc.stop(now + 0.5);

                const bufferSize = this.ctx.sampleRate * 0.35;
                const buffer = this.ctx.createBuffer(1, bufferSize, this.ctx.sampleRate);
                const data = buffer.getChannelData(0);
                for (let i = 0; i < bufferSize; i++) data[i] = Math.random() * 2 - 1;

                const noise = this.ctx.createBufferSource();
                noise.buffer = buffer;
                const filter = this.ctx.createBiquadFilter();
                filter.type = 'bandpass';
                filter.frequency.setValueAtTime(750, now);
                const nGain = this.ctx.createGain();
                nGain.gain.setValueAtTime(0.22, now);
                nGain.gain.exponentialRampToValueAtTime(0.001, now + 0.35);

                noise.connect(filter);
                filter.connect(nGain);
                nGain.connect(this.ctx.destination);
                noise.start(now);
            }

            toggleMute() {
                this.muted = !this.muted;
                return this.muted;
            }
        }

        const audio = new AudioSynth();

        // ========================================================
        // 2. 程式化生成潮濕柏油路面紋理 (Color & Roughness Map)
        // ========================================================
        function createWetRoadTextures() {
            const w = 512, h = 512;
            const colorCanvas = document.createElement('canvas');
            const roughCanvas = document.createElement('canvas');
            colorCanvas.width = roughCanvas.width = w;
            colorCanvas.height = roughCanvas.height = h;
            const cCtx = colorCanvas.getContext('2d');
            const rCtx = roughCanvas.getContext('2d');

            cCtx.fillStyle = '#0e0f18';
            cCtx.fillRect(0, 0, w, h);
            rCtx.fillStyle = '#808080';
            rCtx.fillRect(0, 0, w, h);

            for (let i = 0; i < 6000; i++) {
                const x = Math.random() * w;
                const y = Math.random() * h;
                const v = Math.floor(Math.random() * 24 + 12);
                cCtx.fillStyle = `rgb(${v},${v},${v + 8})`;
                cCtx.fillRect(x, y, 2, 2);
            }

            for (let i = 0; i < 32; i++) {
                const x = Math.random() * w;
                const y = Math.random() * h;
                const rx = Math.random() * 55 + 18;
                const ry = Math.random() * 90 + 30;
                const grad = rCtx.createRadialGradient(x, y, rx * 0.1, x, y, ry);
                grad.addColorStop(0, '#101010');
                grad.addColorStop(0.6, '#282828');
                grad.addColorStop(1, 'rgba(128,128,128,0)');
                rCtx.fillStyle = grad;
                rCtx.beginPath();
                rCtx.ellipse(x, y, rx, ry, 0, 0, Math.PI * 2);
                rCtx.fill();
            }

            cCtx.fillStyle = '#00f3ff';
            cCtx.fillRect(10, 0, 10, h);
            cCtx.fillStyle = '#ff00aa';
            cCtx.fillRect(w - 20, 0, 10, h);

            cCtx.fillStyle = '#e0f7ff';
            for (let lane = 1; lane <= 3; lane++) {
                const lx = (w / 4) * lane - 4;
                for (let y = 0; y < h; y += 128) {
                    cCtx.fillRect(lx, y + 18, 8, 64);
                }
            }

            const colorTex = new THREE.CanvasTexture(colorCanvas);
            const roughTex = new THREE.CanvasTexture(roughCanvas);
            colorTex.wrapS = colorTex.wrapT = THREE.RepeatWrapping;
            roughTex.wrapS = roughTex.wrapT = THREE.RepeatWrapping;
            colorTex.repeat.set(1, 8);
            roughTex.repeat.set(1, 8);
            return { colorTex, roughTex };
        }

        function createBuildingTexture(accentColor) {
            const canvas = document.createElement('canvas');
            canvas.width = 128;
            canvas.height = 256;
            const ctx = canvas.getContext('2d');
            ctx.fillStyle = '#090714';
            ctx.fillRect(0, 0, 128, 256);

            for (let y = 10; y < 248; y += 14) {
                for (let x = 8; x < 120; x += 16) {
                    if (Math.random() > 0.38) {
                        const r = Math.random();
                        ctx.fillStyle = r > 0.7 ? accentColor : (r > 0.35 ? '#00f3ff' : '#312e81');
                        ctx.globalAlpha = 0.35 + Math.random() * 0.65;
                        ctx.fillRect(x, y, 10, 7);
                    }
                }
            }
            const tex = new THREE.CanvasTexture(canvas);
            tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
            return tex;
        }

        // ========================================================
        // 3. Three.js 場景、光影與攝影機
        // ========================================================
        const container = document.getElementById('canvas-container');
        const scene = new THREE.Scene();
        scene.background = new THREE.Color(0x070316);
        scene.fog = new THREE.FogExp2(0x0b0524, 0.0115);

        const camera = new THREE.PerspectiveCamera(65, window.innerWidth / window.innerHeight, 0.1, 350);
        camera.position.set(0, 3.6, 8.8);

        const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
        renderer.toneMapping = THREE.ACESFilmicToneMapping;
        renderer.toneMappingExposure = 1.3;
        container.appendChild(renderer.domElement);

        scene.add(new THREE.AmbientLight(0x281a55, 1.1));
        const hemiLight = new THREE.HemisphereLight(0x00f3ff, 0xff00aa, 0.75);
        scene.add(hemiLight);

        const ROAD_WIDTH = 16;
        const LANES = [-6, -2, 2, 6];

        const { colorTex: roadColor, roughTex: roadRough } = createWetRoadTextures();
        const roadGeo = new THREE.PlaneGeometry(ROAD_WIDTH, 320);
        const roadMat = new THREE.MeshStandardMaterial({
            map: roadColor,
            roughnessMap: roadRough,
            roughness: 0.45,
            metalness: 0.65
        });
        const road = new THREE.Mesh(roadGeo, roadMat);
        road.rotation.x = -Math.PI / 2;
        road.position.z = -110;
        scene.add(road);

        const railGeo = new THREE.BoxGeometry(0.45, 0.85, 320);
        const leftRail = new THREE.Mesh(railGeo, new THREE.MeshStandardMaterial({ color: 0x111827, emissive: 0x00f3ff, emissiveIntensity: 0.55 }));
        leftRail.position.set(-ROAD_WIDTH / 2 - 0.3, 0.42, -110);
        scene.add(leftRail);

        const rightRail = new THREE.Mesh(railGeo, new THREE.MeshStandardMaterial({ color: 0x111827, emissive: 0xff00aa, emissiveIntensity: 0.55 }));
        rightRail.position.set(ROAD_WIDTH / 2 + 0.3, 0.42, -110);
        scene.add(rightRail);

        const sunGeo = new THREE.CircleGeometry(36, 48);
        const sunMat = new THREE.MeshBasicMaterial({ color: 0xff0088, transparent: true, opacity: 0.72 });
        const cyberSun = new THREE.Mesh(sunGeo, sunMat);
        cyberSun.position.set(0, 18, -240);
        scene.add(cyberSun);

        // ========================================================
        // 4. 精緻 3D 玩家未來跑車模型
        // ========================================================
        function createPlayerCar() {
            const car = new THREE.Group();

            const bodyMat = new THREE.MeshStandardMaterial({
                color: 0x0f172a,
                metalness: 0.88,
                roughness: 0.16
            });
            const neonCyanMat = new THREE.MeshBasicMaterial({ color: 0x00f3ff });
            const taillightMat = new THREE.MeshBasicMaterial({ color: 0xff1144 });

            const chassis = new THREE.Mesh(new THREE.BoxGeometry(2.1, 0.55, 4.6), bodyMat);
            chassis.position.y = 0.52;
            car.add(chassis);

            const cabin = new THREE.Mesh(new THREE.BoxGeometry(1.72, 0.5, 2.2), new THREE.MeshStandardMaterial({
                color: 0x020617,
                metalness: 0.95,
                roughness: 0.08
            }));
            cabin.position.set(0, 0.95, 0.1);
            car.add(cabin);

            const stripGeo = new THREE.BoxGeometry(0.08, 0.08, 4.2);
            const leftStrip = new THREE.Mesh(stripGeo, neonCyanMat);
            leftStrip.position.set(-1.08, 0.35, 0);
            car.add(leftStrip);
            const rightStrip = leftStrip.clone();
            rightStrip.position.x = 1.08;
            car.add(rightStrip);

            const wing = new THREE.Mesh(new THREE.BoxGeometry(2.3, 0.1, 0.55), bodyMat);
            wing.position.set(0, 1.15, 2.05);
            car.add(wing);
            const strutGeo = new THREE.BoxGeometry(0.1, 0.45, 0.35);
            const lStrut = new THREE.Mesh(strutGeo, bodyMat);
            lStrut.position.set(-0.75, 0.9, 2.05);
            car.add(lStrut);
            const rStrut = lStrut.clone();
            rStrut.position.x = 0.75;
            car.add(rStrut);

            const headlightGeo = new THREE.BoxGeometry(0.55, 0.14, 0.1);
            const hlL = new THREE.Mesh(headlightGeo, neonCyanMat);
            hlL.position.set(-0.68, 0.58, -2.31);
            car.add(hlL);
            const hlR = hlL.clone();
            hlR.position.x = 0.68;
            car.add(hlR);

            const headLightPoint = new THREE.PointLight(0x00f3ff, 2.2, 24);
            headLightPoint.position.set(0, 0.9, -4.5);
            car.add(headLightPoint);

            const tailBar = new THREE.Mesh(new THREE.BoxGeometry(1.9, 0.16, 0.1), taillightMat);
            tailBar.position.set(0, 0.65, 2.31);
            car.add(tailBar);

            const wheelGeo = new THREE.CylinderGeometry(0.38, 0.38, 0.32, 16);
            wheelGeo.rotateZ(Math.PI / 2);
            const wheelMat = new THREE.MeshStandardMaterial({ color: 0x111827, roughness: 0.7 });
            const rimMat = new THREE.MeshBasicMaterial({ color: 0x00f3ff });
            const wheelPositions = [
                [-1.12, 0.38, -1.45], [1.12, 0.38, -1.45],
                [-1.12, 0.38, 1.45], [1.12, 0.38, 1.45]
            ];
            const wheels = [];
            wheelPositions.forEach(([x, y, z]) => {
                const w = new THREE.Mesh(wheelGeo, wheelMat);
                w.position.set(x, y, z);
                const rim = new THREE.Mesh(new THREE.TorusGeometry(0.22, 0.03, 8, 16), rimMat);
                rim.rotation.y = Math.PI / 2;
                rim.position.x = x < 0 ? -0.17 : 0.17;
                w.add(rim);
                car.add(w);
                wheels.push(w);
            });

            const flameGeo = new THREE.ConeGeometry(0.18, 1.6, 10);
            flameGeo.rotateX(Math.PI / 2);
            const flameMat = new THREE.MeshBasicMaterial({ color: 0x00f3ff, transparent: true, opacity: 0.85 });
            const fL = new THREE.Mesh(flameGeo, flameMat);
            fL.position.set(-0.48, 0.36, 3.0);
            car.add(fL);
            const fR = fL.clone();
            fR.position.x = 0.48;
            car.add(fR);

            car.userData = { wheels, tailBar, taillightMat, flames: [fL, fR], flameMat };
            return car;
        }

        const playerCar = createPlayerCar();
        scene.add(playerCar);

        // ========================================================
        // 5. 城市霓虹摩天大樓、路燈與雨絲
        // ========================================================
        const buildings = [];
        const bTexPink = createBuildingTexture('#ff00aa');
        const bTexCyan = createBuildingTexture('#00f3ff');

        function spawnBuilding(side, zPos) {
            const h = 18 + Math.random() * 48;
            const w = 8 + Math.random() * 10;
            const d = 10 + Math.random() * 10;
            const isPink = Math.random() > 0.5;
            const mat = new THREE.MeshStandardMaterial({
                map: isPink ? bTexPink : bTexCyan,
                roughness: 0.4,
                metalness: 0.5
            });
            const b = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), mat);
            b.position.set(side * (ROAD_WIDTH / 2 + 10 + w / 2 + Math.random() * 14), h / 2 - 1, zPos);
            scene.add(b);
            buildings.push(b);
        }

        for (let z = 30; z > -240; z -= 18) {
            spawnBuilding(-1, z);
            spawnBuilding(1, z);
        }

        const streetLights = [];
        const poleMat = new THREE.MeshStandardMaterial({ color: 0x1e293b, metalness: 0.8 });
        for (let z = 20; z > -220; z -= 26) {
            [-1, 1].forEach(side => {
                const pole = new THREE.Group();
                const shaft = new THREE.Mesh(new THREE.BoxGeometry(0.25, 7.5, 0.25), poleMat);
                shaft.position.y = 3.75;
                pole.add(shaft);

                const bulb = new THREE.Mesh(
                    new THREE.BoxGeometry(1.8, 0.18, 0.45),
                    new THREE.MeshBasicMaterial({ color: side === -1 ? 0x00f3ff : 0xff00aa })
                );
                bulb.position.set(-side * 0.8, 7.5, 0);
                pole.add(bulb);

                pole.position.set(side * (ROAD_WIDTH / 2 + 0.9), 0, z);
                scene.add(pole);
                streetLights.push(pole);
            });
        }

        // 3D 霓虹雨絲粒子系統
        const rainCount = 900;
        const rainGeo = new THREE.BufferGeometry();
        const rainPos = new Float32Array(rainCount * 3);
        for (let i = 0; i < rainCount; i++) {
            rainPos[i * 3] = (Math.random() - 0.5) * 44;
            rainPos[i * 3 + 1] = Math.random() * 24;
            rainPos[i * 3 + 2] = -Math.random() * 140 + 15;
        }
        rainGeo.setAttribute('position', new THREE.BufferAttribute(rainPos, 3));
        const rainMat = new THREE.PointsMaterial({
            color: 0x67e8f9,
            size: 0.22,
            transparent: true,
            opacity: 0.55
        });
        const rainSystem = new THREE.Points(rainGeo, rainMat);
        scene.add(rainSystem);

        // ========================================================
        // 6. 交通車流、能量球與碰撞系統
        // ========================================================
        const trafficCars = [];
        const energyOrbs = [];

        const trafficPalette = [0xff00aa, 0xf59e0b, 0x38bdf8, 0xa855f7, 0x10b981, 0xf43f5e];

        function createTrafficCar() {
            const group = new THREE.Group();
            const isVan = Math.random() > 0.72;
            const accent = trafficPalette[Math.floor(Math.random() * trafficPalette.length)];
            const bodyLen = isVan ? 5.6 : 4.2 + Math.random() * 0.5;
            const bodyH = isVan ? 1.55 : 0.75;

            const bodyMat = new THREE.MeshStandardMaterial({
                color: 0x111827,
                metalness: 0.75,
                roughness: 0.3
            });

            const body = new THREE.Mesh(new THREE.BoxGeometry(2.05, bodyH, bodyLen), bodyMat);
            body.position.y = bodyH / 2 + 0.28;
            group.add(body);

            if (!isVan) {
                const top = new THREE.Mesh(
                    new THREE.BoxGeometry(1.7, 0.52, 2.0),
                    new THREE.MeshStandardMaterial({ color: 0x050814, metalness: 0.9, roughness: 0.1 })
                );
                top.position.set(0, bodyH + 0.45, 0.2);
                group.add(top);
            }

            const tail = new THREE.Mesh(
                new THREE.BoxGeometry(1.75, 0.16, 0.1),
                new THREE.MeshBasicMaterial({ color: 0xff2255 })
            );
            tail.position.set(0, 0.7, bodyLen / 2 + 0.02);
            group.add(tail);

            const stripe = new THREE.Mesh(
                new THREE.BoxGeometry(2.1, 0.08, bodyLen * 0.75),
                new THREE.MeshBasicMaterial({ color: accent })
            );
            stripe.position.y = 0.52;
            group.add(stripe);

            const wheelGeo = new THREE.CylinderGeometry(0.35, 0.35, 0.28, 12);
            wheelGeo.rotateZ(Math.PI / 2);
            const wheelMat = new THREE.MeshBasicMaterial({ color: 0x0f172a });
            [[-1.02, -bodyLen * 0.3], [1.02, -bodyLen * 0.3], [-1.02, bodyLen * 0.3], [1.02, bodyLen * 0.3]].forEach(([x, z]) => {
                const w = new THREE.Mesh(wheelGeo, wheelMat);
                w.position.set(x, 0.35, z);
                group.add(w);
            });

            group.userData = {
                speed: 18 + Math.random() * 14,
                length: bodyLen,
                nearMissed: false
            };
            return group;
        }

        function spawnTrafficWave() {
            const count = Math.random() > 0.6 ? 2 : 1;
            const availableLanes = [0, 1, 2, 3].sort(() => Math.random() - 0.5);

            for (let i = 0; i < count; i++) {
                const laneIdx = availableLanes[i];
                const car = createTrafficCar();
                car.position.set(LANES[laneIdx], 0, -170 - Math.random() * 35);
                scene.add(car);
                trafficCars.push(car);
            }

            if (Math.random() > 0.55) {
                const freeLanes = availableLanes.slice(count);
                const orbLane = freeLanes[Math.floor(Math.random() * freeLanes.length)];
                const orb = new THREE.Mesh(
                    new THREE.OctahedronGeometry(0.65, 0),
                    new THREE.MeshBasicMaterial({ color: 0x00f3ff, wireframe: false })
                );
                const halo = new THREE.Mesh(
                    new THREE.TorusGeometry(0.95, 0.06, 8, 24),
                    new THREE.MeshBasicMaterial({ color: 0xff00aa })
                );
                orb.add(halo);
                orb.position.set(LANES[orbLane], 1.15, -175 - Math.random() * 25);
                scene.add(orb);
                energyOrbs.push(orb);
            }
        }

        // ========================================================
        // 7. 遊戲狀態、控制與 UI 綁定
        // ========================================================
        let gameState = 'menu'; // menu | playing | gameover
        let score = 0;
        let highScore = Number(localStorage.getItem('mutou_speed_crew_highscore') || 0);
        let speed = 34;
        let nitro = 100;
        let combo = 1;
        let comboTimer = 0;
        let spawnTimer = 0;
        let playerX = 0;
        let shakeAmount = 0;

        const keys = { left: false, right: false, nitro: false, brake: false };

        const hud = document.getElementById('hud');
        const startScreen = document.getElementById('start-screen');
        const gameoverScreen = document.getElementById('gameover-screen');
        const scoreEl = document.getElementById('score-display');
        const highScoreEl = document.getElementById('highscore-display');
        const speedEl = document.getElementById('speed-display');
        const nitroBar = document.getElementById('nitro-bar');
        const nitroText = document.getElementById('nitro-text');
        const comboBadge = document.getElementById('combo-badge');
        const comboDisplay = document.getElementById('combo-display');
        const nitroVignette = document.getElementById('nitro-vignette');
        const crashFlash = document.getElementById('crash-flash');
        const finalScoreEl = document.getElementById('final-score');
        const finalHighScoreEl = document.getElementById('final-highscore');

        highScoreEl.textContent = highScore;

        function showToast(text) {
            const el = document.createElement('div');
            el.className = 'near-miss-toast font-cyber text-xl sm:text-3xl font-black text-white tracking-wider';
            el.textContent = text;
            document.body.appendChild(el);
            setTimeout(() => el.remove(), 900);
        }

        function resetGame() {
            trafficCars.forEach(c => scene.remove(c));
            trafficCars.length = 0;
            energyOrbs.forEach(o => scene.remove(o));
            energyOrbs.length = 0;

            score = 0;
            speed = 36;
            nitro = 100;
            combo = 1;
            comboTimer = 0;
            spawnTimer = 0.6;
            playerX = 0;
            shakeAmount = 0;

            playerCar.position.set(0, 0, 0);
            playerCar.rotation.set(0, 0, 0);

            scoreEl.textContent = '0';
            comboBadge.classList.add('hidden');
            nitroVignette.style.opacity = '0';
            crashFlash.style.opacity = '0';
        }

        function startGame() {
            audio.init();
            resetGame();
            gameState = 'playing';
            startScreen.classList.add('hidden');
            gameoverScreen.classList.add('hidden');
            hud.classList.remove('hidden');
        }

        function triggerGameOver() {
            gameState = 'gameover';
            audio.playCrash();
            crashFlash.style.opacity = '0.9';
            setTimeout(() => { crashFlash.style.opacity = '0'; }, 180);
            shakeAmount = 0.9;

            const roundedScore = Math.floor(score);
            if (roundedScore > highScore) {
                highScore = roundedScore;
                localStorage.setItem('mutou_speed_crew_highscore', highScore);
            }
            highScoreEl.textContent = highScore;
            finalScoreEl.textContent = roundedScore;
            finalHighScoreEl.textContent = highScore;

            nitroVignette.style.opacity = '0';
            hud.classList.add('hidden');
            gameoverScreen.classList.remove('hidden');
        }

        document.getElementById('start-btn').addEventListener('click', startGame);
        document.getElementById('restart-btn').addEventListener('click', startGame);

        const muteBtn = document.getElementById('mute-btn');
        const iconOn = document.getElementById('icon-sound-on');
        const iconOff = document.getElementById('icon-sound-off');
        muteBtn.addEventListener('click', () => {
            audio.init();
            const isMuted = audio.toggleMute();
            iconOn.classList.toggle('hidden', isMuted);
            iconOff.classList.toggle('hidden', !isMuted);
        });

        window.addEventListener('keydown', (e) => {
            if (['ArrowLeft', 'ArrowRight', 'ArrowUp', 'ArrowDown', 'Space', ' '].includes(e.key)) {
                e.preventDefault();
            }
            const k = e.key.toLowerCase();
            if (k === 'a' || e.key === 'ArrowLeft') keys.left = true;
            if (k === 'd' || e.key === 'ArrowRight') keys.right = true;
            if (k === 'w' || e.key === 'ArrowUp' || e.key === ' ' || e.key === 'Shift') keys.nitro = true;
            if (k === 's' || e.key === 'ArrowDown') keys.brake = true;
        });

        window.addEventListener('keyup', (e) => {
            const k = e.key.toLowerCase();
            if (k === 'a' || e.key === 'ArrowLeft') keys.left = false;
            if (k === 'd' || e.key === 'ArrowRight') keys.right = false;
            if (k === 'w' || e.key === 'ArrowUp' || e.key === ' ' || e.key === 'Shift') keys.nitro = false;
            if (k === 's' || e.key === 'ArrowDown') keys.brake = false;
        });

        const bindTouch = (id, keyName) => {
            const btn = document.getElementById(id);
            const on = (e) => { e.preventDefault(); keys[keyName] = true; };
            const off = (e) => { e.preventDefault(); keys[keyName] = false; };
            btn.addEventListener('touchstart', on, { passive: false });
            btn.addEventListener('touchend', off, { passive: false });
            btn.addEventListener('mousedown', on);
            btn.addEventListener('mouseup', off);
            btn.addEventListener('mouseleave', off);
        };
        bindTouch('touch-left', 'left');
        bindTouch('touch-right', 'right');
        bindTouch('touch-nitro', 'nitro');

        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });

        // ========================================================
        // 8. 主動畫迴圈
        // ========================================================
        const clock = new THREE.Clock();

        function animate() {
            requestAnimationFrame(animate);
            const dt = Math.min(clock.getDelta(), 0.05);

            const isPlaying = gameState === 'playing';
            const isNitroActive = isPlaying && keys.nitro && nitro > 2;
            const isBraking = isPlaying && keys.brake && !isNitroActive;

            let targetSpeed = isPlaying ? Math.min(72, 36 + score * 0.004) : 22;
            if (isNitroActive) {
                targetSpeed += 26;
                nitro = Math.max(0, nitro - dt * 28);
            } else {
                nitro = Math.min(100, nitro + dt * 5.5);
                if (isBraking) targetSpeed = Math.max(18, targetSpeed - 18);
            }
            speed += (targetSpeed - speed) * Math.min(1, dt * 6);

            roadColor.offset.y += speed * dt * 0.048;
            roadRough.offset.y += speed * dt * 0.048;

            buildings.forEach(b => {
                b.position.z += speed * dt * 0.9;
                if (b.position.z > 40) b.position.z -= 270;
            });
            streetLights.forEach(p => {
                p.position.z += speed * dt;
                if (p.position.z > 30) p.position.z -= 260;
            });

            const rPos = rainGeo.attributes.position.array;
            for (let i = 0; i < rainCount; i++) {
                rPos[i * 3 + 1] -= dt * 26;
                rPos[i * 3 + 2] += dt * (speed * 1.4);
                if (rPos[i * 3 + 1] < 0) rPos[i * 3 + 1] = 24;
                if (rPos[i * 3 + 2] > 18) rPos[i * 3 + 2] = -130;
            }
            rainGeo.attributes.position.needsUpdate = true;

            if (isPlaying) {
                const steerSpeed = 14.5;
                if (keys.left) playerX -= steerSpeed * dt;
                if (keys.right) playerX += steerSpeed * dt;
                playerX = Math.max(-ROAD_WIDTH / 2 + 1.35, Math.min(ROAD_WIDTH / 2 - 1.35, playerX));

                const dx = playerX - playerCar.position.x;
                playerCar.position.x += dx * Math.min(1, dt * 14);
                playerCar.rotation.z = THREE.MathUtils.lerp(playerCar.rotation.z, -dx * 0.14, dt * 10);
                playerCar.rotation.y = THREE.MathUtils.lerp(playerCar.rotation.y, -dx * 0.05, dt * 10);

                score += speed * dt * (isNitroActive ? 2.2 : 1.0) * combo;

                if (combo > 1) {
                    comboTimer -= dt;
                    if (comboTimer <= 0) {
                        combo = 1;
                        comboBadge.classList.add('hidden');
                    }
                }

                spawnTimer -= dt;
                if (spawnTimer <= 0) {
                    spawnTrafficWave();
                    spawnTimer = Math.max(0.55, 1.45 - speed * 0.011);
                }
            }

            playerCar.userData.wheels.forEach(w => { w.rotation.x -= speed * dt * 0.4; });
            playerCar.userData.flames.forEach(f => {
                const baseScale = isNitroActive ? 1.9 + Math.random() * 0.6 : 0.7 + Math.random() * 0.25;
                f.scale.set(isNitroActive ? 1.25 : 0.9, baseScale, isNitroActive ? 1.25 : 0.9);
            });
            playerCar.userData.flameMat.color.setHex(isNitroActive ? 0xff00aa : 0x00f3ff);

            for (let i = trafficCars.length - 1; i >= 0; i--) {
                const tc = trafficCars[i];
                tc.position.z += (speed - tc.userData.speed) * dt;

                if (isPlaying) {
                    const dz = Math.abs(tc.position.z - playerCar.position.z);
                    const dx = Math.abs(tc.position.x - playerCar.position.x);
                    const hitZ = (tc.userData.length + 4.2) * 0.48;

                    if (dz < hitZ && dx < 1.85) {
                        triggerGameOver();
                    } else if (!tc.userData.nearMissed && tc.position.z > playerCar.position.z + 1.5 && dz < 7.5 && dx < 3.6) {
                        tc.userData.nearMissed = true;
                        combo = Math.min(10, combo + 1);
                        comboTimer = 4.5;
                        nitro = Math.min(100, nitro + 18);
                        score += 150 * combo;
                        audio.playNearMiss(combo);
                        showToast(`擦身超車! +${150 * combo} (x${combo})`);
                        comboDisplay.textContent = combo;
                        comboBadge.classList.remove('hidden');
                    }
                }

                if (tc.position.z > 25) {
                    scene.remove(tc);
                    trafficCars.splice(i, 1);
                }
            }

            for (let i = energyOrbs.length - 1; i >= 0; i--) {
                const orb = energyOrbs[i];
                orb.position.z += speed * dt;
                orb.rotation.y += dt * 3;
                orb.rotation.x += dt * 1.5;

                if (isPlaying) {
                    const dist = orb.position.distanceTo(playerCar.position);
                    if (dist < 2.6) {
                        nitro = Math.min(100, nitro + 35);
                        score += 200 * combo;
                        audio.playEnergyOrb();
                        showToast('氮氣補充! +35%');
                        scene.remove(orb);
                        energyOrbs.splice(i, 1);
                        continue;
                    }
                }

                if (orb.position.z > 20) {
                    scene.remove(orb);
                    energyOrbs.splice(i, 1);
                }
            }

            const targetFov = isNitroActive ? 80 : 65;
            camera.fov += (targetFov - camera.fov) * dt * 6;
            camera.updateProjectionMatrix();

            shakeAmount = Math.max(0, shakeAmount - dt * 2.5);
            const sx = (Math.random() - 0.5) * shakeAmount;
            const sy = (Math.random() - 0.5) * shakeAmount;
            camera.position.x = THREE.MathUtils.lerp(camera.position.x, playerCar.position.x * 0.45, dt * 6) + sx;
            camera.position.y = 3.6 + sy;
            camera.lookAt(playerCar.position.x * 0.2, 1.0, -24);

            if (isPlaying) {
                scoreEl.textContent = Math.floor(score);
                speedEl.textContent = Math.round(speed * 3.4);
                nitroBar.style.width = `${Math.round(nitro)}%`;
                nitroText.textContent = `${Math.round(nitro)}%`;
                nitroVignette.style.opacity = isNitroActive ? '0.9' : '0';
            }
            audio.updateEngine((speed - 20) / 70, isNitroActive, isPlaying);

            renderer.render(scene, camera);
        }

        animate();
    </script>
</body>
</html>
