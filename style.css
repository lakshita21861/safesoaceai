<!doctype html>
<html lang="en" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>FeelFlow AI</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdn.jsdelivr.net/npm/lucide@0.263.0/dist/umd/lucide.min.js"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600;700&amp;display=swap" rel="stylesheet">
  <style>
    * { font-family: 'Outfit', sans-serif; }
    html, body { height: 100%; margin: 0; }
    .fade-in { animation: fadeIn 0.6s ease forwards; opacity: 0; }
    .fade-in-delay-1 { animation-delay: 0.1s; }
    .fade-in-delay-2 { animation-delay: 0.2s; }
    .fade-in-delay-3 { animation-delay: 0.3s; }
    .fade-in-delay-4 { animation-delay: 0.4s; }
    .fade-in-delay-5 { animation-delay: 0.5s; }
    .fade-in-delay-6 { animation-delay: 0.6s; }
    .fade-in-delay-7 { animation-delay: 0.7s; }
    @keyframes fadeIn { to { opacity: 1; transform: translateY(0); } }
    .fade-in { transform: translateY(12px); }
    .glow-btn { box-shadow: 0 0 20px rgba(139, 182, 255, 0.3); }
    .glow-btn:hover { box-shadow: 0 0 30px rgba(139, 182, 255, 0.5); }
    .card-glass { background: rgba(255,255,255,0.04); backdrop-filter: blur(10px); border: 1px solid rgba(255,255,255,0.08); }
    .sound-btn.active { background: rgba(139,182,255,0.2); border-color: rgba(139,182,255,0.5); }
    .pulse-soft { animation: pulseSoft 3s ease-in-out infinite; }
    @keyframes pulseSoft { 0%,100% { opacity: 0.6; } 50% { opacity: 1; } }
  </style>
  <style>body { box-sizing: border-box; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
 </head>
 <body class="h-full">
  <div id="app" class="h-full w-full overflow-auto" style="background: linear-gradient(135deg, #0f0c29 0%, #1a1a3e 40%, #24243e 100%);"><!-- Main Input Screen -->
   <div id="input-screen" class="min-h-full flex flex-col items-center justify-center px-4 py-12">
    <div class="text-center max-w-lg w-full">
     <div class="mb-2 text-5xl pulse-soft">
      💙
     </div>
     <h1 id="title-el" class="text-3xl md:text-4xl font-semibold text-white mb-2">FeelFlow AI</h1>
     <p id="subtitle-el" class="text-lg text-blue-200/70 mb-8">Tell me how you're feeling 💙</p>
     <div class="relative mb-6"><textarea id="feeling-input" rows="3" class="w-full rounded-2xl bg-white/5 border border-white/10 text-white placeholder-white/30 px-5 py-4 text-lg focus:outline-none focus:border-blue-400/50 focus:bg-white/8 transition-all resize-none" placeholder="Write anything..."></textarea>
     </div><button id="submit-btn" onclick="handleSubmit()" class="glow-btn px-8 py-3.5 rounded-full bg-gradient-to-r from-blue-500 to-purple-500 text-white font-medium text-lg transition-all hover:scale-105 active:scale-95"> Talk to me </button>
     <div class="mt-6 flex justify-center gap-3 text-2xl opacity-50"><span>😊</span><span>😌</span><span>💙</span>
     </div>
    </div>
   </div><!-- Results Screen -->
   <div id="results-screen" class="hidden min-h-full px-4 py-8 max-w-2xl mx-auto"><button onclick="goBack()" class="mb-6 flex items-center gap-2 text-blue-300/70 hover:text-blue-200 transition-colors"> <i data-lucide="arrow-left" style="width:18px;height:18px;"></i> <span>Back</span> </button> <!-- Comfort -->
    <div class="card-glass rounded-2xl p-6 mb-4 fade-in fade-in-delay-1">
     <div class="flex items-center justify-between mb-3">
      <h2 class="text-blue-200 font-medium text-lg">💬 Comfort Response</h2><button onclick="speakComfort()" class="text-blue-300/60 hover:text-blue-200 transition-colors" title="Listen"> <i data-lucide="volume-2" style="width:20px;height:20px;"></i> </button>
     </div>
     <p id="comfort-text" class="text-white/80 leading-relaxed"></p>
    </div><!-- Relax -->
    <div class="card-glass rounded-2xl p-6 mb-4 fade-in fade-in-delay-2">
     <h2 class="text-blue-200 font-medium text-lg mb-4">🧘 Relax Mode</h2>
     <div id="sound-buttons" class="flex flex-wrap gap-2 mb-4"></div>
     <p class="text-white/40 text-sm">Close your eyes and breathe...</p>
    </div><!-- Jokes -->
    <div class="card-glass rounded-2xl p-6 mb-4 fade-in fade-in-delay-3">
     <h2 class="text-blue-200 font-medium text-lg mb-3">😂 Mood Lift</h2>
     <div id="jokes-text" class="text-white/80 space-y-2"></div>
    </div><!-- Story -->
    <div class="card-glass rounded-2xl p-6 mb-4 fade-in fade-in-delay-4">
     <h2 class="text-blue-200 font-medium text-lg mb-3">📖 Story Mode</h2>
     <p id="story-text" class="text-white/80 leading-relaxed italic"></p>
    </div><!-- Music -->
    <div class="card-glass rounded-2xl p-6 mb-4 fade-in fade-in-delay-5">
     <h2 class="text-blue-200 font-medium text-lg mb-3">🎧 Music Suggestions</h2>
     <div id="music-links" class="space-y-2"></div>
    </div><!-- Motivation -->
    <div class="card-glass rounded-2xl p-6 mb-4 fade-in fade-in-delay-6">
     <h2 class="text-blue-200 font-medium text-lg mb-3">🔥 Gentle Motivation</h2>
     <div id="motivation-text" class="text-white/80 space-y-2"></div>
    </div><!-- Pause Mode -->
    <div class="card-glass rounded-2xl p-6 mb-4 fade-in fade-in-delay-7">
     <h2 class="text-blue-200 font-medium text-lg mb-3">🚫 Pause Mode</h2><button id="pause-btn" onclick="handlePause()" class="px-5 py-2.5 rounded-full bg-rose-500/20 border border-rose-400/30 text-rose-200 hover:bg-rose-500/30 transition-all text-sm"> I feel like texting them </button>
     <p id="pause-msg" class="hidden mt-4 text-white/70 leading-relaxed"></p>
    </div><!-- Feedback -->
    <div class="text-center py-8 fade-in fade-in-delay-7">
     <p class="text-white/40 mb-3">How do you feel now?</p>
     <div class="flex justify-center gap-4 text-3xl"><button onclick="this.classList.add('scale-125')" class="hover:scale-110 transition-transform">😊</button> <button onclick="this.classList.add('scale-125')" class="hover:scale-110 transition-transform">😌</button> <button onclick="this.classList.add('scale-125')" class="hover:scale-110 transition-transform">💙</button>
     </div>
    </div>
   </div>
  </div>
  <script>
const defaultConfig = {
  app_title: 'FeelFlow AI',
  input_placeholder: 'Write anything...',
  button_text: 'Talk to me',
  background_color: '#0f0c29',
  surface_color: '#1a1a3e',
  text_color: '#c3d4f7',
  primary_action: '#6366f1',
  secondary_action: '#a78bfa',
  font_family: 'Outfit',
  font_size: 16
};

window.elementSdk.init({
  defaultConfig,
  onConfigChange: async (config) => {
    const t = (k) => config[k] || defaultConfig[k];
    document.getElementById('title-el').textContent = t('app_title');
    document.getElementById('feeling-input').placeholder = t('input_placeholder');
    document.getElementById('submit-btn').textContent = t('button_text');
    const font = t('font_family');
    document.body.style.fontFamily = `${font}, Outfit, sans-serif`;
    const size = config.font_size || defaultConfig.font_size;
    document.body.style.fontSize = size + 'px';
    const bg = t('background_color');
    const surface = t('surface_color');
    document.getElementById('app').style.background = `linear-gradient(135deg, ${bg} 0%, ${surface} 40%, ${bg} 100%)`;
    document.querySelectorAll('.card-glass').forEach(c => { c.style.borderColor = `${t('text_color')}15`; });
    document.getElementById('title-el').style.color = '#fff';
    document.getElementById('subtitle-el').style.color = t('text_color');
    document.getElementById('submit-btn').style.background = `linear-gradient(to right, ${t('primary_action')}, ${t('secondary_action')})`;
  },
  mapToCapabilities: (config) => ({
    recolorables: [
      { get: () => config.background_color || defaultConfig.background_color, set: (v) => { config.background_color = v; window.elementSdk.setConfig({ background_color: v }); } },
      { get: () => config.surface_color || defaultConfig.surface_color, set: (v) => { config.surface_color = v; window.elementSdk.setConfig({ surface_color: v }); } },
      { get: () => config.text_color || defaultConfig.text_color, set: (v) => { config.text_color = v; window.elementSdk.setConfig({ text_color: v }); } },
      { get: () => config.primary_action || defaultConfig.primary_action, set: (v) => { config.primary_action = v; window.elementSdk.setConfig({ primary_action: v }); } },
      { get: () => config.secondary_action || defaultConfig.secondary_action, set: (v) => { config.secondary_action = v; window.elementSdk.setConfig({ secondary_action: v }); } }
    ],
    borderables: [],
    fontEditable: { get: () => config.font_family || defaultConfig.font_family, set: (v) => { config.font_family = v; window.elementSdk.setConfig({ font_family: v }); } },
    fontSizeable: { get: () => config.font_size || defaultConfig.font_size, set: (v) => { config.font_size = v; window.elementSdk.setConfig({ font_size: v }); } }
  }),
  mapToEditPanelValues: (config) => new Map([
    ['app_title', config.app_title || defaultConfig.app_title],
    ['input_placeholder', config.input_placeholder || defaultConfig.input_placeholder],
    ['button_text', config.button_text || defaultConfig.button_text]
  ])
});

// Content data
const comfortResponses = {
  sad: [
    "Hey, it's okay to feel this way. You don't have to be strong every second. Just being here means you're doing more than you think. 💙",
    "Sometimes the bravest thing you can do is just exist through a hard day. I'm proud of you for that.",
    "You're allowed to feel sad without a reason. Your feelings are valid, always."
  ],
  stressed: [
    "Take a breath. You're carrying so much, and you don't have to figure it all out right now. One thing at a time. 🌿",
    "The pressure you're feeling? It's temporary. You've survived 100% of your hardest days so far.",
    "You don't need to have all the answers tonight. Just be here, right now. That's enough."
  ],
  overthinking: [
    "Your mind is loud right now, and that's okay. Let's quiet it down together. Not everything your brain says is true. 🌙",
    "You're spiraling a little — and I get it. But most of what you're worried about won't happen. Come back to now.",
    "Hey, your thoughts aren't facts. They're just thoughts. Let them pass like clouds."
  ]
};

const jokes = [
  "Why don't scientists trust atoms? Because they make up everything. 😄",
  "What did the ocean say to the beach? Nothing, it just waved. 🌊",
  "I told my computer I needed a break... now it won't stop sending me Kit-Kat ads.",
  "Why did the scarecrow win an award? He was outstanding in his field. 🌾",
  "Parallel lines have so much in common... it's a shame they'll never meet.",
  "I'm reading a book about anti-gravity. It's impossible to put down!"
];

const stories = [
  "A little firefly once thought its light was too small to matter. But one night, a lost traveler followed that tiny glow all the way home. You never know who you're lighting the way for. ✨",
  "There was a tree that lost all its leaves one autumn and thought it was dying. But spring came, as it always does, and the tree bloomed more beautifully than ever before. 🌳",
  "A river once tried to rush past every obstacle. Eventually it learned that flowing gently around the rocks made it stronger and more graceful than fighting ever could. 🌊",
  "A small seed sat in darkness for weeks, wondering if anything would ever change. Then one morning, without warning, it broke through the soil and met the sun. 🌱"
];

const motivations = [
  "You're not behind. You're not broken. You're just building something that takes time. 🌟",
  "The fact that you're here, trying to feel better, already shows incredible strength.",
  "Healing isn't linear. Some days are harder. That doesn't erase your progress.",
  "You don't need to be perfect to be worthy of love and rest.",
  "Small steps still move you forward. You're doing better than you think."
];

const pauseMessages = [
  "Wait. Take 10 deep breaths first. If you still want to text after that, then do it. But right now, your emotions are driving — let your calm self take the wheel. 🛑",
  "I know it's tempting. But future-you will thank present-you for not sending that text tonight. Sleep on it. 💙",
  "Ask yourself: will this text make things better or just make you feel something for 5 minutes? You deserve more than temporary relief."
];

const musicSuggestions = [
  { title: "🎵 Healing Frequencies — 528Hz", url: "https://www.youtube.com/results?search_query=528hz+healing+frequency" },
  { title: "🎹 Calm Piano for Relaxation", url: "https://www.youtube.com/results?search_query=calm+piano+relaxation+music" },
  { title: "☀️ Positive Energy Music", url: "https://www.youtube.com/results?search_query=positive+energy+music+morning" }
];

const sounds = ['Rain', 'Ocean', 'Fireplace', 'Wind Chimes', 'Om Chant', 'Flute', 'Lofi'];
let audioCtx = null;
let currentOsc = null;
let currentSound = null;

function detectMood(text) {
  const lower = text.toLowerCase();
  if (/sad|cry|alone|lonely|miss|lost|empty|hurt|broken|pain|depress/.test(lower)) return 'sad';
  if (/stress|busy|overwhelm|pressure|deadline|tired|exhaust|work|anxious/.test(lower)) return 'stressed';
  return 'overthinking';
}

function pick(arr) { return arr[Math.floor(Math.random() * arr.length)]; }
function pickN(arr, n) {
  const shuffled = [...arr].sort(() => 0.5 - Math.random());
  return shuffled.slice(0, n);
}

function handleSubmit() {
  const input = document.getElementById('feeling-input').value.trim();
  if (!input) return;
  const mood = detectMood(input);
  
  // Comfort
  document.getElementById('comfort-text').textContent = pick(comfortResponses[mood]);
  
  // Jokes
  const selectedJokes = pickN(jokes, 2);
  document.getElementById('jokes-text').innerHTML = selectedJokes.map(j => `<p>${j}</p>`).join('');
  
  // Story
  document.getElementById('story-text').textContent = pick(stories);
  
  // Music
  document.getElementById('music-links').innerHTML = musicSuggestions.map(m =>
    `<a href="${m.url}" target="_blank" rel="noopener noreferrer" class="flex items-center gap-2 text-blue-300 hover:text-blue-100 transition-colors py-1">${m.title} <i data-lucide="external-link" style="width:14px;height:14px;"></i></a>`
  ).join('');
  
  // Motivation
  const selectedMotivations = pickN(motivations, 2);
  document.getElementById('motivation-text').innerHTML = selectedMotivations.map(m => `<p>${m}</p>`).join('');
  
  // Sound buttons
  document.getElementById('sound-buttons').innerHTML = sounds.map(s =>
    `<button onclick="playSound('${s}')" class="sound-btn px-3 py-1.5 rounded-full text-sm border border-white/10 text-white/60 hover:text-white hover:border-white/30 transition-all" data-sound="${s}">${s}</button>`
  ).join('');
  
  // Reset pause
  document.getElementById('pause-msg').classList.add('hidden');
  document.getElementById('pause-btn').classList.remove('hidden');
  
  // Show results
  document.getElementById('input-screen').classList.add('hidden');
  document.getElementById('results-screen').classList.remove('hidden');
  
  lucide.createIcons();
}

function goBack() {
  stopSound();
  document.getElementById('results-screen').classList.add('hidden');
  document.getElementById('input-screen').classList.remove('hidden');
}

function speakComfort() {
  const text = document.getElementById('comfort-text').textContent;
  if ('speechSynthesis' in window) {
    speechSynthesis.cancel();
    const utt = new SpeechSynthesisUtterance(text);
    utt.rate = 0.9;
    utt.pitch = 1;
    speechSynthesis.speak(utt);
  }
}

function playSound(name) {
  stopSound();
  document.querySelectorAll('.sound-btn').forEach(b => b.classList.remove('active'));
  const btn = document.querySelector(`[data-sound="${name}"]`);
  if (currentSound === name) { currentSound = null; return; }
  btn.classList.add('active');
  currentSound = name;
  
  if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
  
  // Generate ambient sounds with Web Audio API
  const ctx = audioCtx;
  const gainNode = ctx.createGain();
  gainNode.gain.value = 0.3;
  gainNode.connect(ctx.destination);
  
  if (name === 'Rain' || name === 'Ocean' || name === 'Fireplace') {
    // White/brown noise variations
    const bufferSize = 2 * ctx.sampleRate;
    const buffer = ctx.createBuffer(1, bufferSize, ctx.sampleRate);
    const data = buffer.getChannelData(0);
    let lastOut = 0;
    for (let i = 0; i < bufferSize; i++) {
      const white = Math.random() * 2 - 1;
      if (name === 'Ocean') {
        data[i] = (lastOut + (0.02 * white)) / 1.02;
        lastOut = data[i];
        data[i] *= 3.5 * (0.5 + 0.5 * Math.sin(i / (ctx.sampleRate * 4)));
      } else if (name === 'Fireplace') {
        data[i] = (lastOut + (0.05 * white)) / 1.05;
        lastOut = data[i];
        data[i] *= 2 * (Math.random() > 0.99 ? 3 : 1);
      } else {
        data[i] = white * 0.5;
      }
    }
    const source = ctx.createBufferSource();
    source.buffer = buffer;
    source.loop = true;
    source.connect(gainNode);
    source.start();
    currentOsc = source;
  } else {
    // Tonal sounds
    const osc = ctx.createOscillator();
    const freqMap = { 'Wind Chimes': 800, 'Om Chant': 136, 'Flute': 440, 'Lofi': 220 };
    osc.frequency.value = freqMap[name] || 220;
    osc.type = name === 'Om Chant' ? 'sine' : name === 'Flute' ? 'triangle' : 'sine';
    
    if (name === 'Wind Chimes') {
      const lfo = ctx.createOscillator();
      const lfoGain = ctx.createGain();
      lfo.frequency.value = 2;
      lfoGain.gain.value = 200;
      lfo.connect(lfoGain);
      lfoGain.connect(osc.frequency);
      lfo.start();
    }
    
    gainNode.gain.value = 0.15;
    osc.connect(gainNode);
    osc.start();
    currentOsc = osc;
  }
}

function stopSound() {
  if (currentOsc) { try { currentOsc.stop(); } catch(e){} currentOsc = null; }
}

function handlePause() {
  document.getElementById('pause-btn').classList.add('hidden');
  const msg = document.getElementById('pause-msg');
  msg.textContent = pick(pauseMessages);
  msg.classList.remove('hidden');
}

// Enter key support
document.getElementById('feeling-input').addEventListener('keydown', (e) => {
  if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); handleSubmit(); }
});

lucide.createIcons();
</script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9f505d0e27d197f7',t:'MTc3NzY1NTA0Ny4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>