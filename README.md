<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>sumgames2 - 3D Open World</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; touch-action: none; -webkit-user-select: none; user-select: none; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body, html { width: 100%; height: 100%; overflow: hidden; background: #000; }
    #canvas-container { width: 100%; height: 100%; position: absolute; }

    /* HUD */
    #hud {
      position: absolute; top: 15px; left: 15px; z-index: 10;
      background: rgba(15, 23, 42, 0.75); padding: 12px 18px; border-radius: 12px;
      color: #fff; border: 1px solid rgba(255,255,255,0.15); backdrop-filter: blur(10px);
      font-size: 13px;
    }
    .bar-wrap { width: 140px; height: 8px; background: #334155; border-radius: 4px; margin: 4px 0 8px; overflow: hidden; }
    #health-bar { width: 100%; height: 100%; background: #ef4444; }
    #stamina-bar { width: 100%; height: 100%; background: #10b981; }
    #speed-stat { color: #38bdf8; font-weight: bold; font-size: 14px; }

    /* On-Screen Mobile Joystick & Buttons */
    #touch-controls { position: absolute; bottom: 0; left: 0; width: 100%; height: 100%; pointer-events: none; z-index: 20; }
    #joystick-zone { position: absolute; bottom: 30px; left: 30px; width: 130px; height: 130px; background: rgba(255,255,255,0.08); border: 2px solid rgba(255,255,255,0.2); border-radius: 50%; pointer-events: auto; }
    #joystick-knob { position: absolute; top: 40px; left: 40px; width: 50px; height: 50px; background: rgba(56, 189, 248, 0.7); border-radius: 50%; pointer-events: none; }
    .action-pad { position: absolute; bottom: 35px; right: 25px; display: flex; flex-direction: column; gap: 12px; pointer-events: auto; }
    .action-btn { width: 62px; height: 62px; border-radius: 50%; background: rgba(15, 23, 42, 0.85); border: 2px solid #38bdf8; color: #fff; font-weight: bold; font-size: 14px; display: flex; align-items: center; justify-content: center; backdrop-filter: blur(8px); }
    .action-btn:active { background: #38bdf8; color: #000; transform: scale(0.95); }

    /* In-Game Phone */
    #phone {
      position: absolute; bottom: 20px; right: 20px; width: 310px; height: 530px;
      background: #090d16; border: 4px solid #334155; border-radius: 36px;
      z-index: 50; display: none; flex-direction: column; overflow: hidden;
      box-shadow: 0 25px 50px rgba(0,0,0,0.85);
    }
    .notch { height: 26px; background: #000; display: flex; justify-content: center; align-items: center; }
    .notch-bar { width: 70px; height: 4px; background: #334155; border-radius: 2px; }
    .phone-body { flex: 1; display: flex; flex-direction: column; background: #0f172a; }
    .phone-nav { display: flex; justify-content: space-around; padding: 10px; background: #020617; border-bottom: 1px solid #1e293b; }
    .phone-nav button { background: none; border: none; color: #94a3b8; font-weight: bold; font-size: 12px; cursor: pointer; }
    .phone-nav button.active { color: #38bdf8; }
    .phone-content { flex: 1; position: relative; overflow: hidden; }
    .phone-page { width: 100%; height: 100%; display: none; }
    .phone-page.active { display: block; }
    iframe { width: 100%; height: 100%; border: none; }

    /* Jail overlay */
    #jail-modal {
      position: absolute; top:0; left:0; width:100%; height:100%; background: rgba(0,0,0,0.95);
      z-index: 100; display: none; flex-direction: column; justify-content: center; align-items: center; color: #ef4444;
    }
  </style>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
</head>
<body>

  <div id="canvas-container"></div>

  <!-- HUD -->
  <div id="hud">
    <div><strong>Health</strong></div>
    <div class="bar-wrap"><div id="health-bar"></div></div>
    <div><strong>Stamina</strong></div>
    <div class="bar-wrap"><div id="stamina-bar"></div></div>
    <div id="speed-stat">0 km/h</div>
    <div id="job-stat" style="color: #94a3b8; margin-top: 4px;">Job: Citizen</div>
  </div>

  <!-- Mobile Touch Controls -->
  <div id="touch-controls">
    <div id="joystick-zone"><div id="joystick-knob"></div></div>
    <div class="action-pad">
      <div class="action-btn" id="btn-phone">📱</div>
      <div class="action-btn" id="btn-punch">👊</div>
      <div class="action-btn" id="btn-sprint">⚡</div>
    </div>
  </div>

  <!-- Virtual Smartphone -->
  <div id="phone">
    <div class="notch"><div class="notch-bar"></div></div>
    <div class="phone-body">
      <div class="phone-nav">
        <button class="active" onclick="switchPhoneApp('yt')">YouTube</button>
        <button onclick="switchPhoneApp('search')">Browser</button>
        <button onclick="closePhone()">✕ Close</button>
      </div>
      <div class="phone-content">
        <div id="page-yt" class="phone-page active">
          <!-- Embed player bypassing frame locks -->
          <iframe id="yt-frame" src="https://www.youtube-nocookie.com/embed/dQw4w9WgXcQ?enablejsapi=1" allow="autoplay; encrypted-media" allowfullscreen></iframe>
        </div>
        <div id="page-search" class="phone-page" style="padding: 15px; color: #fff;">
          <input type="text" id="phone-search-input" placeholder="Search sumgames2 web..." style="width: 100%; padding: 8px; border-radius: 6px; border: 1px solid #334155; background: #020617; color: #fff; font-size: 13px;">
          <div style="margin-top: 15px; font-size: 12px; color: #94a3b8;">
            <p><strong>Top Trends:</strong></p>
            <p style="margin-top: 6px;">• New Engiwork AI Headquarters Open</p>
            <p>• Highway Radar Enforcing 80 km/h</p>
            <p>• Hospital Expands ER Capacity</p>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- Jail Overlay -->
  <div id="jail-modal">
    <h1 style="font-size: 2.5rem; margin-bottom: 10px;">ARRESTED</h1>
    <p style="color: #cbd5e1;">Highway patrol clocked you over 80 km/h!</p>
    <h2 style="color: #fff; margin-top: 15px;">Release in: <span id="jail-counter">120</span>s</h2>
  </div>

  <script>
    let scene, camera, renderer, clock;
    let player, sun, hemiLight;
    let traffic = [], pedestrians = [];
    let moveDir = { x: 0, y: 0 };
    let isSprinting = false;
    let speed = 0, health = 100, stamina = 100;
    let isJailed = false;

    init();

    function init() {
      const container = document.getElementById('canvas-container');

      // Realistic Renderer Setup
      renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: "high-performance" });
      renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2)); // High-DPI for Retina/iPads
      renderer.setSize(window.innerWidth, window.innerHeight);
      renderer.toneMapping = THREE.ACESFilmicToneMapping;
      renderer.toneMappingExposure = 1.0;
      renderer.shadowMap.enabled = true;
      renderer.shadowMap.type = THREE.PCFSoftShadowMap;
      container.appendChild(renderer.domElement);

      scene = new THREE.Scene();
      scene.background = new THREE.Color(0x87ceeb);
      scene.fog = new THREE.FogExp2(0x87ceeb, 0.0035);

      camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 1000);
      clock = new THREE.Clock();

      // Atmospheric Lighting (Day/Night Ready)
      hemiLight = new THREE.HemisphereLight(0xffffff, 0x444455, 0.6);
      scene.add(hemiLight);

      sun = new THREE.DirectionalLight(0xfff5e6, 1.4);
      sun.position.set(60, 120, 40);
      sun.castShadow = true;
      sun.shadow.mapSize.width = 2048;
      sun.shadow.mapSize.height = 2048;
      sun.shadow.camera.near = 0.5;
      sun.shadow.camera.far = 300;
      sun.shadow.camera.left = -100;
      sun.shadow.camera.right = 100;
      sun.shadow.camera.top = 100;
      sun.shadow.camera.bottom = -100;
      scene.add(sun);

      // Realistic Asphalt Ground with PBR material
      const roadGeo = new THREE.PlaneGeometry(800, 800);
      const roadMat = new THREE.MeshStandardMaterial({ color: 0x18181b, roughness: 0.85, metalness: 0.1 });
      const ground = new THREE.Mesh(roadGeo, roadMat);
      ground.rotation.x = -Math.PI / 2;
      ground.receiveShadow = true;
      scene.add(ground);

      // Build City Architecture
      createCityEnvironment();

      // Player Avatar
      const playerGeo = new THREE.CapsuleGeometry ? new THREE.CapsuleGeometry(0.45, 1.0, 8, 16) : new THREE.CylinderGeometry(0.45, 0.45, 1.8);
      const playerMat = new THREE.MeshStandardMaterial({ color: 0x0284c7, roughness: 0.4 });
      player = new THREE.Mesh(playerGeo, playerMat);
      player.position.set(0, 0.9, 0);
      player.castShadow = true;
      scene.add(player);

      // Autonomous Traffic & Pedestrians
      createTraffic();
      createPedestrians();

      // Touch & Keyboard Events
      setupTouchControls();
      window.addEventListener('resize', onResize);

      animate();
    }

    function createCityEnvironment() {
      const bMat = new THREE.MeshStandardMaterial({ color: 0x334155, roughness: 0.3, metalness: 0.2 });
      for (let x = -250; x <= 250; x += 70) {
        for (let z = -250; z <= 250; z += 70) {
          if (Math.abs(x) < 40 && Math.abs(z) < 40) continue;
          const h = 30 + Math.random() * 60;
          const b = new THREE.Mesh(new THREE.BoxGeometry(45, h, 45), bMat);
          b.position.set(x, h/2, z);
          b.castShadow = true;
          b.receiveShadow = true;
          scene.add(b);
        }
      }

      // Engiwork HQ
      const engiMat = new THREE.MeshStandardMaterial({ color: 0x0284c7, roughness: 0.1, metalness: 0.9 });
      const engi = new THREE.Mesh(new THREE.BoxGeometry(50, 30, 50), engiMat);
      engi.position.set(55, 15, 55);
      engi.castShadow = true;
      scene.add(engi);
    }

    function createTraffic() {
      const colors = [0xffffff, 0xd97706, 0xef4444, 0x1e293b];
      for (let i = 0; i < 10; i++) {
        const car = new THREE.Mesh(
          new THREE.BoxGeometry(2.4, 1.4, 4.8),
          new THREE.MeshStandardMaterial({ color: colors[i % colors.length], metalness: 0.7, roughness: 0.2 })
        );
        car.position.set(-180 + i * 35, 0.7, (i % 2 === 0 ? 12 : -12));
        car.castShadow = true;
        car.userData = { speed: 0.5 + Math.random() * 0.4, dir: i % 2 === 0 ? 1 : -1 };
        traffic.push(car);
        scene.add(car);
      }
    }

    function createPedestrians() {
      for (let i = 0; i < 16; i++) {
        const p = new THREE.Mesh(
          new THREE.CylinderGeometry(0.4, 0.4, 1.7),
          new THREE.MeshStandardMaterial({ color: 0xe2e8f0, roughness: 0.6 })
        );
        p.position.set((Math.random() - 0.5) * 100, 0.85, (Math.random() - 0.5) * 100);
        p.userData = { hostile: false, hp: 40 };
        pedestrians.push(p);
        scene.add(p);
      }
    }

    // On-Screen Touch Joystick
    function setupTouchControls() {
      const zone = document.getElementById('joystick-zone');
      const knob = document.getElementById('joystick-knob');
      let touchId = null, center = { x: 0, y: 0 };

      zone.addEventListener('touchstart', (e) => {
        const t = e.changedTouches[0];
        touchId = t.identifier;
        const rect = zone.getBoundingClientRect();
        center = { x: rect.left + rect.width / 2, y: rect.top + rect.height / 2 };
      });

      window.addEventListener('touchmove', (e) => {
        for (let i = 0; i < e.changedTouches.length; i++) {
          const t = e.changedTouches[i];
          if (t.identifier === touchId) {
            let dx = t.clientX - center.x;
            let dy = t.clientY - center.y;
            const dist = Math.min(45, Math.hypot(dx, dy));
            const angle = Math.atan2(dy, dx);
            const kx = Math.cos(angle) * dist;
            const ky = Math.sin(angle) * dist;
            knob.style.transform = `translate(${kx}px, ${ky}px)`;
            moveDir.x = kx / 45;
            moveDir.y = ky / 45;
          }
        }
      });

      const endTouch = (e) => {
        for (let i = 0; i < e.changedTouches.length; i++) {
          if (e.changedTouches[i].identifier === touchId) {
            touchId = null;
            knob.style.transform = `translate(0px, 0px)`;
            moveDir = { x: 0, y: 0 };
          }
        }
      };
      window.addEventListener('touchend', endTouch);
      window.addEventListener('touchcancel', endTouch);

      // Buttons
      document.getElementById('btn-phone').onclick = togglePhone;
      document.getElementById('btn-sprint').ontouchstart = () => isSprinting = true;
      document.getElementById('btn-sprint').ontouchend = () => isSprinting = false;
      document.getElementById('btn-punch').onclick = punchAction;
    }

    function punchAction() {
      pedestrians.forEach(p => {
        if (player.position.distanceTo(p.position) < 2.5) {
          p.userData.hp -= 20;
          p.userData.hostile = true;
          p.material.color.setHex(0xdc2626);
          if (p.userData.hp <= 0) scene.remove(p);
        }
      });
    }

    function togglePhone() {
      const p = document.getElementById('phone');
      p.style.display = p.style.display === 'flex' ? 'none' : 'flex';
    }
    function closePhone() { document.getElementById('phone').style.display = 'none'; }
    function switchPhoneApp(app) {
      document.querySelectorAll('.phone-page').forEach(el => el.classList.remove('active'));
      document.querySelectorAll('.phone-nav button').forEach(el => el.classList.remove('active'));
      if (app === 'yt') {
        document.getElementById('page-yt').classList.add('active');
        event.target.classList.add('active');
      } else {
        document.getElementById('page-search').classList.add('active');
        event.target.classList.add('active');
      }
    }

    function arrestPlayer() {
      if (isJailed) return;
      isJailed = true;
      document.getElementById('jail-modal').style.display = 'flex';
      let sec = 120;
      const t = setInterval(() => {
        sec--;
        document.getElementById('jail-counter').innerText = sec;
        if (sec <= 0) {
          clearInterval(t);
          isJailed = false;
          document.getElementById('jail-modal').style.display = 'none';
          player.position.set(0, 0.9, 0);
        }
      }, 1000);
    }

    function onResize() {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    }

    function animate() {
      requestAnimationFrame(animate);
      const dt = clock.getDelta();
      if (isJailed) return;

      // Player Movement
      let speedFactor = isSprinting ? 18.0 : 9.0;
      if (moveDir.x !== 0 || moveDir.y !== 0) {
        player.position.x += moveDir.x * speedFactor * dt;
        player.position.z += moveDir.y * speedFactor * dt;
        speed = Math.min(105, speed + dt * 45);
      } else {
        speed = Math.max(0, speed - dt * 40);
      }

      document.getElementById('speed-stat').innerText = `${Math.round(speed)} km/h`;
      if (speed > 80) arrestPlayer();

      // Camera Follow
      camera.position.set(player.position.x, player.position.y + 4.5, player.position.z + 7.5);
      camera.lookAt(player.position.x, player.position.y + 1, player.position.z);

      // Traffic movement
      traffic.forEach(car => {
        car.position.x += car.userData.speed * car.userData.dir;
        if (car.position.x > 280) car.position.x = -280;
        if (car.position.x < -280) car.position.x = 280;
      });

      // Hostile Pedestrian Follow
      pedestrians.forEach(p => {
        if (p.userData.hostile) {
          const v = new THREE.Vector3().subVectors(player.position, p.position).normalize();
          p.position.add(v.multiplyScalar(dt * 3));
          if (p.position.distanceTo(player.position) < 1.4) {
            health -= dt * 10;
            document.getElementById('health-bar').style.width = Math.max(0, health) + '%';
            if (health <= 0) {
              health = 100;
              player.position.set(-50, 0.9, -50);
              alert("Respawned at the hospital!");
            }
          }
        }
      });

      renderer.render(scene, camera);
    }
  </script>
</body>
</html>

