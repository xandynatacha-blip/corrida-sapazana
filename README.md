<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>Corrida no Morro da Sapazana 3D</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; user-select: none; -webkit-user-select: none; }
    body, html { width: 100%; height: 100%; overflow: hidden; background: #1a1a1a; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
    #game-canvas { display: block; width: 100%; height: 100%; }

    .overlay { position: absolute; inset: 0; display: flex; flex-direction: column; align-items: center; justify-content: center; pointer-events: none; z-index: 10; }
    .hidden { display: none !important; }

    #menu-ui { justify-content: flex-end; padding-bottom: 45px; }
    .menu-buttons { display: flex; gap: 16px; pointer-events: auto; align-items: center; flex-wrap: wrap; justify-content: center; }
    .btn {
      padding: 16px 32px; font-size: 20px; font-weight: 900; text-transform: uppercase;
      border: 4px solid #111; border-radius: 16px; cursor: pointer;
      box-shadow: 0 6px 0 #111; transition: transform 0.1s, box-shadow 0.1s;
    }
    .btn:active { transform: translateY(4px); box-shadow: 0 2px 0 #111; }
    .btn-skin { background: #3b82f6; color: #fff; }
    .btn-play { background: #22c55e; color: #fff; font-size: 24px; padding: 18px 42px; }
    .btn-top { background: #f59e0b; color: #111; }

    #hud { position: absolute; top: 16px; left: 16px; right: 16px; display: flex; justify-content: space-between; align-items: flex-start; pointer-events: none; z-index: 5; }
    .hud-box {
      background: rgba(0, 0, 0, 0.72); color: #fff; padding: 10px 18px;
      border-radius: 14px; border: 3px solid #111; font-weight: 800; font-size: 18px;
    }
    .timer-active { color: #4ade80; }
    .timer-stopped { color: #f87171; text-decoration: line-through; }
    #power-status { margin-top: 8px; display: flex; flex-direction: column; gap: 6px; }
    .power-badge {
      padding: 6px 14px; border-radius: 10px; font-size: 15px; font-weight: 900;
      border: 2px solid #111; color: #111; text-transform: uppercase;
    }
    .badge-orelha { background: #f472b6; }
    .badge-speed { background: #38bdf8; }
    #burla-toast {
      position: absolute; top: 22%; left: 50%; transform: translateX(-50%);
      background: #facc15; color: #111; border: 4px solid #111; padding: 10px 24px;
      border-radius: 16px; font-weight: 900; font-size: 22px; z-index: 8;
      box-shadow: 0 5px 0 #111; pointer-events: none;
    }

    .modal-backdrop {
      position: absolute; inset: 0; background: rgba(0,0,0,0.75);
      display: flex; align-items: center; justify-content: center; pointer-events: auto; z-index: 20; padding: 16px;
    }
    .modal-card {
      background: #fef3c7; border: 5px solid #111; border-radius: 22px;
      width: 100%; max-width: 680px; max-height: 88vh; display: flex; flex-direction: column;
      box-shadow: 0 10px 0 #111; overflow: hidden;
    }
    .modal-header {
      background: #f59e0b; padding: 14px 20px; border-bottom: 4px solid #111;
      display: flex; justify-content: space-between; align-items: center; gap: 10px; flex-wrap: wrap;
    }
    .modal-header h2 { font-size: 22px; font-weight: 900; color: #111; }
    .modal-body { padding: 18px; overflow-y: auto; }
    .btn-small {
      padding: 8px 16px; font-size: 14px; font-weight: 900; border: 3px solid #111;
      border-radius: 10px; cursor: pointer; box-shadow: 0 3px 0 #111;
    }
    .btn-moto-on { background: #22c55e; color: #fff; }
    .btn-moto-off { background: #ef4444; color: #fff; }
    .btn-close { background: #fff; color: #111; }

    .skin-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(140px, 1fr)); gap: 12px; }
    .skin-item {
      background: #fff; border: 4px solid #111; border-radius: 14px; padding: 10px;
      text-align: center; cursor: pointer; transition: transform 0.1s;
    }
    .skin-item.selected { background: #bbf7d0; border-color: #16a34a; transform: scale(1.03); }
    .skin-item canvas { width: 72px; height: 72px; border-radius: 10px; border: 2px solid #111; background: #e0f2fe; display: block; margin: 0 auto 8px; }
    .skin-name { font-weight: 900; font-size: 14px; color: #111; }

    .rank-list { list-style: none; display: flex; flex-direction: column; gap: 10px; }
    .rank-row {
      background: #fff; border: 3px solid #111; border-radius: 12px; padding: 12px 16px;
      display: flex; justify-content: space-between; font-weight: 900; font-size: 18px;
    }
    .empty-msg { text-align: center; font-weight: 800; color: #555; padding: 24px; font-size: 16px; }

    #gameover-ui { background: rgba(0,0,0,0.72); pointer-events: auto; }
    .go-box {
      background: #fff; border: 5px solid #111; border-radius: 22px; padding: 28px;
      text-align: center; box-shadow: 0 8px 0 #111; max-width: 380px; width: 90%;
    }
    .go-box h1 { color: #ef4444; font-size: 32px; font-weight: 900; margin-bottom: 12px; }
    .go-stats { font-size: 18px; font-weight: 800; margin-bottom: 20px; line-height: 1.6; color: #111; }
  </style>
</head>
<body>

  <canvas id="game-canvas"></canvas>

  <div id="hud" class="hidden">
    <div>
      <div class="hud-box">
        ⏱️ Sem Moedas: <span id="nocoin-timer" class="timer-active">00:00</span>
      </div>
      <div id="power-status"></div>
    </div>
    <div class="hud-box">
      🪙 Centavos: <span id="coin-count">0</span>
    </div>
  </div>

  <div id="burla-toast" class="hidden">🔥 BURLA SECRETA ATIVA! 🔥</div>

  <div id="menu-ui" class="overlay">
    <div class="menu-buttons">
      <button id="btn-open-skin" class="btn btn-skin">Skin</button>
      <button id="btn-start" class="btn btn-play">Iniciar</button>
      <button id="btn-open-top" class="btn btn-top">Top Global</button>
    </div>
  </div>

  <div id="modal-skin" class="modal-backdrop hidden">
    <div class="modal-card">
      <div class="modal-header">
        <h2>Escolher Skin</h2>
        <div style="display:flex; gap:8px;">
          <button id="btn-toggle-moto" class="btn-small btn-moto-on">Moto: Ligada</button>
          <button id="btn-close-skin" class="btn-small btn-close">Fechar</button>
        </div>
      </div>
      <div class="modal-body">
        <div id="skin-grid" class="skin-grid"></div>
      </div>
    </div>
  </div>

  <div id="modal-top" class="modal-backdrop hidden">
    <div class="modal-card">
      <div class="modal-header">
        <h2>Top Global (Sem Moedas)</h2>
        <button id="btn-close-top" class="btn-small btn-close">Fechar</button>
      </div>
      <div class="modal-body">
        <ul id="rank-list" class="rank-list"></ul>
      </div>
    </div>
  </div>

  <div id="gameover-ui" class="overlay hidden">
    <div class="go-box">
      <h1>OREIA TE PEGOU!</h1>
      <div class="go-stats" id="go-stats"></div>
      <button id="btn-restart" class="btn btn-play" style="width:100%;">Voltar ao Menu</button>
    </div>
  </div>

  <script src="https://cloudflare.com"></script>
  <script>
    const SKINS = [
      { id: 0, name: "Enaldinho", skin: "#e0ac69", shirt: "#dc2626", logo: "#111111", pants: "#18181b", shoes: "#dc2626", hat: "#111111", bandana: "#dc2626", type: "human" },
      { id: 1, name: "Caneta Azul", skin: "#9c6b43", shirt: "#1d4ed8", logo: "#facc15", pants: "#1e293b", shoes: "#111111", hair: "#111111", type: "human" },
      { id: 2, name: "Ninja Preto", skin: "#c68642", shirt: "#09090b", logo: "#09090b", pants: "#09090b", shoes: "#c68642", mask: "#09090b", type: "ninja" },
      { id: 3, name: "Sapato Cabeçudo", skin: "#e0ac69", hair: "#1f2937", shoeColor: "#78350f", type: "shoehead" },
      { id: 4, name: "Túnica Bege", skin: "#4a2c11", tunic: "#e7d5b8", shoes: "#5c4033", hair: "#111111", type: "tunic" },
      { id: 5, name: "Bermuda Colorida", skin: "#3d2314", shortsA: "#f97316", shortsB: "#22c55e", hair: "#111111", type: "buff" },
      { id: 6, name: "Galo Careca", skin: "#d99b66", feather: "#18181b", tail: "#1d4ed8", comb: "#dc2626", type: "rooster" },
      { id: 7, name: "Cabeção Roblox", skin: "#f1c27d", jacket: "#111111", shirt: "#2563eb", pants: "#1f2937", shoes: "#dc2626", hat: "#16a34a", type: "bighead" }
    ];

    let selectedSkinIndex = 0;
    let motoEnabled = true;

    const canvas = document.getElementById('game-canvas');
    const renderer = new THREE.WebGLRenderer({ canvas, antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;

    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x7dd3fc);
    scene.fog = new THREE.Fog(0x7dd3fc, 45, 135);

    const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 200);

    const hemiLight = new THREE.HemisphereLight(0xffffff, 0x854d0e, 0.85);
    scene.add(hemiLight);

    const dirLight = new THREE.DirectionalLight(0xfffbeb, 0.9);
    dirLight.position.set(18, 32, 20);
    dirLight.castShadow = true;
    scene.add(dirLight);

    function makeBox(w, h, d, color, outline = true) {
      const geo = new THREE.BoxGeometry(w, h, d);
      const mat = new THREE.MeshToonMaterial({ color });
      const mesh = new THREE.Mesh(geo, mat);
      mesh.castShadow = true;
      mesh.receiveShadow = true;
      if (outline) {
        const edges = new THREE.EdgesGeometry(geo);
        const line = new THREE.LineSegments(edges, new THREE.LineBasicMaterial({ color: 0x111111 }));
        mesh.add(line);
      }
      return mesh;
    }

    function addFaceDetails(headMesh, isNinja) {
      const s = headMesh.geometry.parameters.width;
      const z = s / 2 + 0.02;
      const eyeL = makeBox(0.12, 0.12, 0.04, 0x111111, false);
      eyeL.position.set(-s * 0.2, s * 0.06, isNinja ? z + 0.02 : z);

