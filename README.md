<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
  <title>🍳 Dapur Pink · Masak Seru</title>
  <!-- Three.js & OrbitControls -->
  <script type="importmap">
    {
      "imports": {
        "three": "https://unpkg.com/three@0.128.0/build/three.module.js",
        "three/addons/": "https://unpkg.com/three@0.128.0/examples/jsm/"
      }
    }
  </script>
  <style>
    body {
      margin: 0;
      overflow: hidden;
      font-family: 'Comic Sans MS', 'Chalkboard SE', 'Segoe UI', cursive, sans-serif;
      background-color: #ffd9e6;
    }
    #info {
      position: absolute;
      top: 15px;
      left: 0;
      width: 100%;
      text-align: center;
      color: #b3416b;
      text-shadow: 2px 2px 0 #f9b8d0;
      font-size: 2rem;
      font-weight: bold;
      pointer-events: none;
      z-index: 10;
      letter-spacing: 2px;
    }
    #info span {
      background: rgba(255, 230, 240, 0.7);
      padding: 0 20px;
      border-radius: 40px;
      backdrop-filter: blur(3px);
      box-shadow: 0 4px 10px rgba(255, 120, 160, 0.3);
    }
    #ui-panel {
      position: absolute;
      bottom: 30px;
      left: 20px;
      right: 20px;
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 15px 20px;
      z-index: 20;
      background: rgba(255, 220, 235, 0.8);
      backdrop-filter: blur(8px);
      padding: 18px 20px;
      border-radius: 60px;
      border: 3px solid #ffa5c3;
      box-shadow: 0 8px 30px rgba(255, 80, 130, 0.25);
      max-width: 700px;
      margin: 0 auto;
      pointer-events: auto;
    }
    .ui-btn {
      background: #ff8eb5;
      border: none;
      border-radius: 60px;
      padding: 10px 25px;
      font-size: 1.2rem;
      font-weight: bold;
      color: #4a1a2e;
      box-shadow: 0 5px 0 #b3416b, 0 6px 12px rgba(180, 50, 90, 0.3);
      cursor: pointer;
      transition: 0.08s linear;
      font-family: inherit;
      letter-spacing: 0.5px;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      border: 2px solid #ffe2ed;
    }
    .ui-btn:active {
      transform: translateY(5px);
      box-shadow: 0 1px 0 #b3416b;
    }
    .ui-btn:disabled {
      opacity: 0.5;
      transform: translateY(3px);
      box-shadow: 0 2px 0 #b3416b;
      pointer-events: none;
    }
    .ui-btn.primary {
      background: #ffb3cc;
      box-shadow: 0 5px 0 #c94f7a;
      color: #3d1a2a;
    }
    #step-indicator {
      position: absolute;
      top: 80px;
      right: 20px;
      background: #ffc1d4;
      padding: 14px 24px;
      border-radius: 50px;
      border: 3px solid #ff87ab;
      color: #4a1a2e;
      font-weight: bold;
      font-size: 1.5rem;
      box-shadow: 0 6px 0 #b3416b;
      backdrop-filter: blur(4px);
      z-index: 15;
      text-align: center;
      line-height: 1.3;
      min-width: 140px;
      background: rgba(255, 200, 215, 0.9);
    }
    #step-indicator small {
      display: block;
      font-size: 1rem;
      color: #6b2f47;
    }
    @media (max-width: 600px) {
      #info { font-size: 1.4rem; top: 10px; }
      #step-indicator { font-size: 1.1rem; padding: 10px 16px; min-width: 100px; right: 10px; top: 70px; }
      .ui-btn { padding: 6px 16px; font-size: 1rem; }
    }
    #reset-area {
      position: absolute;
      bottom: 100px;
      right: 20px;
      z-index: 25;
      background: #ffb0c9;
      border-radius: 50px;
      padding: 6px 12px;
      border: 2px solid #ff7ca8;
      color: #4d1e30;
      font-weight: bold;
      backdrop-filter: blur(4px);
      cursor: pointer;
      box-shadow: 0 4px 0 #a53d64;
      transition: 0.07s;
      font-size: 0.9rem;
    }
    #reset-area:active {
      transform: translateY(4px);
      box-shadow: 0 1px 0 #a53d64;
    }
  </style>
</head>
<body>
  <div id="info"><span>🎀 Dapur Pink · Masak Bareng 🎀</span></div>
  <div id="step-indicator">
    🍳 Langkah <span id="step-num">1</span>/6
    <small id="step-desc">Potong bawang</small>
  </div>
  <div id="ui-panel">
    <button class="ui-btn" id="action-btn">🔪 Potong</button>
    <button class="ui-btn primary" id="next-btn">➡️ Langkah Selanjutnya</button>
  </div>
  <div id="reset-area">🔄 Reset Masakan</div>

  <script type="module">
    import * as THREE from 'three';
    import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

    // --- Setup Scene ---
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0xffd9e6); // pink pastel

    const camera = new THREE.PerspectiveCamera(40, window.innerWidth / window.innerHeight, 0.1, 1000);
    camera.position.set(5, 5, 10);
    camera.lookAt(0, 0.5, 0);

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    document.body.appendChild(renderer.domElement);

    // Controls (agar anak-anak bisa putar-putar 3D)
    const controls = new OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;
    controls.dampingFactor = 0.1;
    controls.autoRotate = false;
    controls.enableZoom = true;
    controls.target.set(0, 0.8, 0);
    controls.maxPolarAngle = Math.PI / 2.2;

    // --- Pencahayaan pinky ---
    const ambient = new THREE.AmbientLight(0xffccdd, 0.5);
    scene.add(ambient);

    const mainLight = new THREE.DirectionalLight(0xfff0f5, 1.2);
    mainLight.position.set(2, 8, 4);
    mainLight.castShadow = true;
    mainLight.shadow.mapSize.width = 512;
    mainLight.shadow.mapSize.height = 512;
    scene.add(mainLight);

    const fillLight = new THREE.DirectionalLight(0xffaacc, 0.6);
    fillLight.position.set(-3, 3, -2);
    scene.add(fillLight);

    const backLight = new THREE.PointLight(0xff88aa, 0.5, 10);
    backLight.position.set(1, 3, -3);
    scene.add(backLight);

    // --- Lantai & meja ---
    const floorMat = new THREE.MeshStandardMaterial({ color: 0xffb6c9, roughness: 0.7, metalness: 0.1 });
    const floor = new THREE.Mesh(new THREE.PlaneGeometry(12, 12), floorMat);
    floor.rotation.x = -Math.PI / 2;
    floor.position.y = -0.2;
    floor.receiveShadow = true;
    scene.add(floor);

    // Meja dapur (pink)
    const tableMat = new THREE.MeshStandardMaterial({ color: 0xff9eb5, roughness: 0.6 });
    const table = new THREE.Mesh(new THREE.BoxGeometry(6, 0.2, 4), tableMat);
    table.position.set(0, 0.1, 0);
    table.receiveShadow = true;
    table.castShadow = true;
    scene.add(table);

    // Kaki meja (4 buah)
    const legMat = new THREE.MeshStandardMaterial({ color: 0xff7a9e });
    const posLegs = [[-2.6, -0.2, -1.6], [2.6, -0.2, -1.6], [-2.6, -0.2, 1.6], [2.6, -0.2, 1.6]];
    posLegs.forEach(pos => {
      const leg = new THREE.Mesh(new THREE.CylinderGeometry(0.15, 0.2, 0.4, 8), legMat);
      leg.position.set(pos[0], -0.1, pos[2]);
      leg.castShadow = true;
      scene.add(leg);
    });

    // --- Peralatan Dapur 3D (kompor, piring, sendok, mangkok, pisau) ---
    // 1. Kompor (pink)
    const stoveGroup = new THREE.Group();
    const stoveBase = new THREE.Mesh(new THREE.BoxGeometry(1.2, 0.2, 0.8), new THREE.MeshStandardMaterial({ color: 0xff8daa, roughness: 0.5 }));
    stoveBase.position.set(-2, 0.4, -0.8);
    stoveBase.castShadow = true;
    stoveBase.receiveShadow = true;
    scene.add(stoveBase);
    // kompor "api" (lingkaran)
    const burnerMat = new THREE.MeshStandardMaterial({ color: 0xff5500, emissive: 0xff3300, emissiveIntensity: 0.4 });
    const burner = new THREE.Mesh(new THREE.CylinderGeometry(0.25, 0.25, 0.05, 16), burnerMat);
    burner.position.set(-2, 0.6, -0.8);
    burner.castShadow = true;
    scene.add(burner);
    // kompor ring
    const ringMat = new THREE.MeshStandardMaterial({ color: 0xffa07a });
    const ring = new THREE.Mesh(new THREE.TorusGeometry(0.3, 0.04, 8, 20), ringMat);
    ring.position.set(-2, 0.62, -0.8);
    ring.rotation.x = Math.PI / 2;
    ring.castShadow = true;
    scene.add(ring);

    // 2. Piring (pink)
    const plateMat = new THREE.MeshStandardMaterial({ color: 0xffaacc, roughness: 0.3 });
    const plate = new THREE.Mesh(new THREE.CylinderGeometry(0.8, 0.85, 0.08, 24), plateMat);
    plate.position.set(1.2, 0.3, 0.2);
    plate.castShadow = true;
    plate.receiveShadow = true;
    scene.add(plate);
    // garis piring
    const plateLine = new THREE.Mesh(new THREE.TorusGeometry(0.65, 0.03, 8, 24), new THREE.MeshStandardMaterial({ color: 0xff88aa }));
    plateLine.position.set(1.2, 0.35, 0.2);
    plateLine.rotation.x = Math.PI / 2;
    plateLine.castShadow = true;
    scene.add(plateLine);

    // 3. Sendok (pinkish)
    const spoonGroup = new THREE.Group();
    const handleMat = new THREE.MeshStandardMaterial({ color: 0xffb3c6 });
    const handle = new THREE.Mesh(new THREE.CylinderGeometry(0.05, 0.07, 0.8, 8), handleMat);
    handle.rotation.z = Math.PI / 3;
    handle.position.set(1.8, 0.4, -0.8);
    handle.castShadow = true;
    scene.add(handle);
    const spoonHead = new THREE.Mesh(new THREE.SphereGeometry(0.15, 12, 8), new THREE.MeshStandardMaterial({ color: 0xffa5b9 }));
    spoonHead.position.set(2.15, 0.6, -0.9);
    spoonHead.scale.set(0.8, 0.2, 0.8);
    spoonHead.castShadow = true;
    scene.add(spoonHead);

    // 4. Mangkok (pink)
    const bowlMat = new THREE.MeshStandardMaterial({ color: 0xff9eb5, roughness: 0.5 });
    const bowl = new THREE.Mesh(new THREE.SphereGeometry(0.4, 16, 12), bowlMat);
    bowl.scale.set(1, 0.5, 1);
    bowl.position.set(-0.5, 0.35, 1.2);
    bowl.castShadow = true;
    bowl.receiveShadow = true;
    scene.add(bowl);
    // bibir mangkok
    const bowlRim = new THREE.Mesh(new THREE.TorusGeometry(0.4, 0.04, 8, 16), new THREE.MeshStandardMaterial({ color: 0xff7a9e }));
    bowlRim.position.set(-0.5, 0.55, 1.2);
    bowlRim.rotation.x = Math.PI / 2;
    bowlRim.castShadow = true;
    scene.add(bowlRim);

    // 5. Pisau (3D)
    const knifeGroup = new THREE.Group();
    const bladeMat = new THREE.MeshStandardMaterial({ color: 0xffb0c0, emissive: 0xff6688, emissiveIntensity: 0.1 });
    const blade = new THREE.Mesh(new THREE.BoxGeometry(0.8, 0.02, 0.15), bladeMat);
    blade.position.set(0.5, 0.45, -1.5);
    blade.castShadow = true;
    scene.add(blade);
    const handleKnife = new THREE.Mesh(new THREE.BoxGeometry(0.2, 0.05, 0.15), new THREE.MeshStandardMaterial({ color: 0xff7a9e }));
    handleKnife.position.set(0.1, 0.45, -1.5);
    handleKnife.castShadow = true;
    scene.add(handleKnife);

    // --- Bahan masakan (bawang, wortel, dll) untuk step visual ---
    const ingredientGroup = new THREE.Group();
    scene.add(ingredientGroup);

    // Bawang (bentuk bulat pink)
    const onionMat = new THREE.MeshStandardMaterial({ color: 0xffaacc });
    const onion = new THREE.Mesh(new THREE.SphereGeometry(0.3, 16, 12), onionMat);
    onion.position.set(-0.2, 0.45, 0.1);
    onion.castShadow = true;
    ingredientGroup.add(onion);
    // daun bawang
    const stemMat = new THREE.MeshStandardMaterial({ color: 0xaaffaa });
    const stem = new THREE.Mesh(new THREE.CylinderGeometry(0.03, 0.05, 0.2), stemMat);
    stem.position.set(-0.2, 0.7, 0.1);
    stem.castShadow = true;
    ingredientGroup.add(stem);

    // Wortel (oranye)
    const carrotMat = new THREE.MeshStandardMaterial({ color: 0xffaa66 });
    const carrot = new THREE.Mesh(new THREE.CylinderGeometry(0.12, 0.18, 0.4, 8), carrotMat);
    carrot.position.set(0.6, 0.45, 0.4);
    carrot.rotation.z = 0.2;
    carrot.castShadow = true;
    ingredientGroup.add(carrot);
    const carrotTop = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.06, 0.15), new THREE.MeshStandardMaterial({ color: 0x88dd88 }));
    carrotTop.position.set(0.6, 0.7, 0.4);
    carrotTop.castShadow = true;
    ingredientGroup.add(carrotTop);

    // Tomat (merah muda)
    const tomatoMat = new THREE.MeshStandardMaterial({ color: 0xff7a7a });
    const tomato = new THREE.Mesh(new THREE.SphereGeometry(0.25, 12, 10), tomatoMat);
    tomato.position.set(0.2, 0.4, -0.3);
    tomato.castShadow = true;
    ingredientGroup.add(tomato);

    // --- Step logic (mirip Cooking Mama) ---
    const steps = [
      { id: 1, desc: 'Potong bawang', action: '🔪 Potong', emoji: '🧅' },
      { id: 2, desc: 'Iris wortel', action: '🥕 Iris', emoji: '🥕' },
      { id: 3, desc: 'Potong tomat', action: '🍅 Potong', emoji: '🍅' },
      { id: 4, desc: 'Masak di kompor', action: '🔥 Aduk', emoji: '🍳' },
      { id: 5, desc: 'Tambahkan bumbu', action: '🧂 Tabur', emoji: '🧂' },
      { id: 6, desc: 'Sajikan di piring!', action: '🍽️ Saji', emoji: '✨' }
    ];

    let currentStep = 0; // 0-index
    const stepNumEl = document.getElementById('step-num');
    const stepDescEl = document.getElementById('step-desc');
    const actionBtn = document.getElementById('action-btn');
    const nextBtn = document.getElementById('next-btn');
    const resetBtn = document.getElementById('reset-area');

    function updateStepUI() {
      const step = steps[currentStep];
      stepNumEl.textContent = currentStep + 1;
      stepDescEl.textContent = step.desc;
      actionBtn.textContent = step.action;
      // jika sudah langkah terakhir, next button disable
      if (currentStep === steps.length - 1) {
        nextBtn.disabled = true;
        nextBtn.textContent = '🎉 Selesai!';
      } else {
        nextBtn.disabled = false;
        nextBtn.textContent = '➡️ Langkah Selanjutnya';
      }
      // visual effect: ubah warna bahan? kita lakukan di action
    }

    // Action: simulasi "memasak" dengan mengubah warna/posisi bahan
    function performAction() {
      const step = steps[currentStep];
      // efek visual sesuai step
      switch(step.id) {
        case 1: // potong bawang -> ubah warna jadi lebih terang & kecil
          onion.scale.set(0.6, 0.4, 0.6);
          onion.material.color.setHex(0xffbbcc);
          break;
        case 2: // iris wortel
          carrot.scale.set(0.5, 0.3, 0.5);
          carrot.material.color.setHex(0xffaa44);
          break;
        case 3: // potong tomat
          tomato.scale.set(0.5, 0.3, 0.5);
          tomato.material.color.setHex(0xff5555);
          break;
        case 4: // masak di kompor -> bahan bergerak ke kompor
          ingredientGroup.position.set(-1.8, 0.1, -0.3);
          // nyalakan api lebih terang
          burner.material.emissiveIntensity = 0.9;
          break;
        case 5: // tabur bumbu -> bintang kecil (partikel) kita ubah warna mangkok
          bowl.material.color.setHex(0xffaa77);
          break;
        case 6: // sajikan! pindahkan bahan ke piring
          ingredientGroup.position.set(1.2, 0.3, 0.2);
          ingredientGroup.scale.set(0.4, 0.4, 0.4);
          // piring jadi lebih warna-warni
          plate.material.color.setHex(0xff88aa);
          break;
        default: break;
      }
      // tambah efek bunyi? tidak ada, tapi kita kasih feedback dengan alert-like di UI
      actionBtn.textContent = '✅ ' + step.action;
      setTimeout(() => {
        actionBtn.textContent = step.action;
      }, 500);
    }

    // Next step
    function nextStep() {
      if (currentStep < steps.length - 1) {
        currentStep++;
        updateStepUI();
        // reset visual ingredient position kalau step 4 pindah kembali?
        if (currentStep === 3) { // step 4 (masak) kita pindahkan bahan ke kompor
          ingredientGroup.position.set(-1.8, 0.1, -0.3);
        } else if (currentStep === 5) { // step 6 sajikan
          ingredientGroup.position.set(1.2, 0.3, 0.2);
        } else {
          ingredientGroup.position.set(0, 0, 0);
        }
        // reset skala jika perlu
        if (currentStep < 4) {
          ingredientGroup.scale.set(1,1,1);
        }
        // reset warna bahan (biar fresh)
        onion.scale.set(1,1,1);
        onion.material.color.setHex(0xffaacc);
        carrot.scale.set(1,1,1);
        carrot.material.color.setHex(0xffaa66);
        tomato.scale.set(1,1,1);
        tomato.material.color.setHex(0xff7a7a);
        burner.material.emissiveIntensity = 0.4;
        bowl.material.color.setHex(0xff9eb5);
        plate.material.color.setHex(0xffaacc);
      } else {
        // sudah selesai, reset? biarkan saja, tombol reset yang handle
      }
    }

    // Reset game
    function resetGame() {
      currentStep = 0;
      updateStepUI();
      // reset semua visual
      ingredientGroup.position.set(0, 0, 0);
      ingredientGroup.scale.set(1, 1, 1);
      onion.scale.set(1, 1, 1);
      onion.material.color.setHex(0xffaacc);
      carrot.scale.set(1, 1, 1);
      carrot.material.color.setHex(0xffaa66);
      tomato.scale.set(1, 1, 1);
      tomato.material.color.setHex(0xff7a7a);
      burner.material.emissiveIntensity = 0.4;
      bowl.material.color.setHex(0xff9eb5);
      plate.material.color.setHex(0xffaacc);
      nextBtn.disabled = false;
      nextBtn.textContent = '➡️ Langkah Selanjutnya';
      actionBtn.textContent = steps[0].action;
    }

    // Event listeners
    actionBtn.addEventListener('click', performAction);
    nextBtn.addEventListener('click', nextStep);
    resetBtn.addEventListener('click', resetGame);

    // Initial UI
    updateStepUI();

    // --- Animasi & render loop ---
    function animate() {
      requestAnimationFrame(animate);
      controls.update(); // untuk damping
      renderer.render(scene, camera);
    }
    animate();

    // Resize handler
    window.addEventListener('resize', onWindowResize, false);
    function onWindowResize() {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    }

    // Tambahan dekorasi pink (hati kecil)
    function addDecor() {
      const heartMat = new THREE.MeshStandardMaterial({ color: 0xff7a9e });
      for (let i = 0; i < 12; i++) {
        const heart = new THREE.Mesh(new THREE.SphereGeometry(0.06, 6, 6), heartMat);
        heart.position.set(Math.sin(i)*2.5, 0.9, Math.cos(i*1.3)*2);
        heart.scale.set(0.8, 0.3, 0.8);
        scene.add(heart);
      }
    }
    addDecor();
  </script>
</body>
</html><!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
  <title>🍳 Dapur Pink · Masak Seru</title>
  <!-- Three.js & OrbitControls -->
  <script type="importmap">
    {
      "imports": {
        "three": "https://unpkg.com/three@0.128.0/build/three.module.js",
        "three/addons/": "https://unpkg.com/three@0.128.0/examples/jsm/"
      }
    }
  </script>
  <style>
    body {
      margin: 0;
      overflow: hidden;
      font-family: 'Comic Sans MS', 'Chalkboard SE', 'Segoe UI', cursive, sans-serif;
      background-color: #ffd9e6;
    }
    #info {
      position: absolute;
      top: 15px;
      left: 0;
      width: 100%;
      text-align: center;
      color: #b3416b;
      text-shadow: 2px 2px 0 #f9b8d0;
      font-size: 2rem;
      font-weight: bold;
      pointer-events: none;
      z-index: 10;
      letter-spacing: 2px;
    }
    #info span {
      background: rgba(255, 230, 240, 0.7);
      padding: 0 20px;
      border-radius: 40px;
      backdrop-filter: blur(3px);
      box-shadow: 0 4px 10px rgba(255, 120, 160, 0.3);
    }
    #ui-panel {
      position: absolute;
      bottom: 30px;
      left: 20px;
      right: 20px;
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 15px 20px;
      z-index: 20;
      background: rgba(255, 220, 235, 0.8);
      backdrop-filter: blur(8px);
      padding: 18px 20px;
      border-radius: 60px;
      border: 3px solid #ffa5c3;
      box-shadow: 0 8px 30px rgba(255, 80, 130, 0.25);
      max-width: 700px;
      margin: 0 auto;
      pointer-events: auto;
    }
    .ui-btn {
      background: #ff8eb5;
      border: none;
      border-radius: 60px;
      padding: 10px 25px;
      font-size: 1.2rem;
      font-weight: bold;
      color: #4a1a2e;
      box-shadow: 0 5px 0 #b3416b, 0 6px 12px rgba(180, 50, 90, 0.3);
      cursor: pointer;
      transition: 0.08s linear;
      font-family: inherit;
      letter-spacing: 0.5px;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      border: 2px solid #ffe2ed;
    }
    .ui-btn:active {
      transform: translateY(5px);
      box-shadow: 0 1px 0 #b3416b;
    }
    .ui-btn:disabled {
      opacity: 0.5;
      transform: translateY(3px);
      box-shadow: 0 2px 0 #b3416b;
      pointer-events: none;
    }
    .ui-btn.primary {
      background: #ffb3cc;
      box-shadow: 0 5px 0 #c94f7a;
      color: #3d1a2a;
    }
    #step-indicator {
      position: absolute;
      top: 80px;
      right: 20px;
      background: #ffc1d4;
      padding: 14px 24px;
      border-radius: 50px;
      border: 3px solid #ff87ab;
      color: #4a1a2e;
      font-weight: bold;
      font-size: 1.5rem;
      box-shadow: 0 6px 0 #b3416b;
      backdrop-filter: blur(4px);
      z-index: 15;
      text-align: center;
      line-height: 1.3;
      min-width: 140px;
      background: rgba(255, 200, 215, 0.9);
    }
    #step-indicator small {
      display: block;
      font-size: 1rem;
      color: #6b2f47;
    }
    @media (max-width: 600px) {
      #info { font-size: 1.4rem; top: 10px; }
      #step-indicator { font-size: 1.1rem; padding: 10px 16px; min-width: 100px; right: 10px; top: 70px; }
      .ui-btn { padding: 6px 16px; font-size: 1rem; }
    }
    #reset-area {
      position: absolute;
      bottom: 100px;
      right: 20px;
      z-index: 25;
      background: #ffb0c9;
      border-radius: 50px;
      padding: 6px 12px;
      border: 2px solid #ff7ca8;
      color: #4d1e30;
      font-weight: bold;
      backdrop-filter: blur(4px);
      cursor: pointer;
      box-shadow: 0 4px 0 #a53d64;
      transition: 0.07s;
      font-size: 0.9rem;
    }
    #reset-area:active {
      transform: translateY(4px);
      box-shadow: 0 1px 0 #a53d64;
    }
  </style>
</head>
<body>
  <div id="info"><span>🎀 Dapur Pink · Masak Bareng 🎀</span></div>
  <div id="step-indicator">
    🍳 Langkah <span id="step-num">1</span>/6
    <small id="step-desc">Potong bawang</small>
  </div>
  <div id="ui-panel">
    <button class="ui-btn" id="action-btn">🔪 Potong</button>
    <button class="ui-btn primary" id="next-btn">➡️ Langkah Selanjutnya</button>
  </div>
  <div id="reset-area">🔄 Reset Masakan</div>

  <script type="module">
    import * as THREE from 'three';
    import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

    // --- Setup Scene ---
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0xffd9e6); // pink pastel

    const camera = new THREE.PerspectiveCamera(40, window.innerWidth / window.innerHeight, 0.1, 1000);
    camera.position.set(5, 5, 10);
    camera.lookAt(0, 0.5, 0);

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    document.body.appendChild(renderer.domElement);

    // Controls (agar anak-anak bisa putar-putar 3D)
    const controls = new OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;
    controls.dampingFactor = 0.1;
    controls.autoRotate = false;
    controls.enableZoom = true;
    controls.target.set(0, 0.8, 0);
    controls.maxPolarAngle = Math.PI / 2.2;

    // --- Pencahayaan pinky ---
    const ambient = new THREE.AmbientLight(0xffccdd, 0.5);
    scene.add(ambient);

    const mainLight = new THREE.DirectionalLight(0xfff0f5, 1.2);
    mainLight.position.set(2, 8, 4);
    mainLight.castShadow = true;
    mainLight.shadow.mapSize.width = 512;
    mainLight.shadow.mapSize.height = 512;
    scene.add(mainLight);

    const fillLight = new THREE.DirectionalLight(0xffaacc, 0.6);
    fillLight.position.set(-3, 3, -2);
    scene.add(fillLight);

    const backLight = new THREE.PointLight(0xff88aa, 0.5, 10);
    backLight.position.set(1, 3, -3);
    scene.add(backLight);

    // --- Lantai & meja ---
    const floorMat = new THREE.MeshStandardMaterial({ color: 0xffb6c9, roughness: 0.7, metalness: 0.1 });
    const floor = new THREE.Mesh(new THREE.PlaneGeometry(12, 12), floorMat);
    floor.rotation.x = -Math.PI / 2;
    floor.position.y = -0.2;
    floor.receiveShadow = true;
    scene.add(floor);

    // Meja dapur (pink)
    const tableMat = new THREE.MeshStandardMaterial({ color: 0xff9eb5, roughness: 0.6 });
    const table = new THREE.Mesh(new THREE.BoxGeometry(6, 0.2, 4), tableMat);
    table.position.set(0, 0.1, 0);
    table.receiveShadow = true;
    table.castShadow = true;
    scene.add(table);

    // Kaki meja (4 buah)
    const legMat = new THREE.MeshStandardMaterial({ color: 0xff7a9e });
    const posLegs = [[-2.6, -0.2, -1.6], [2.6, -0.2, -1.6], [-2.6, -0.2, 1.6], [2.6, -0.2, 1.6]];
    posLegs.forEach(pos => {
      const leg = new THREE.Mesh(new THREE.CylinderGeometry(0.15, 0.2, 0.4, 8), legMat);
      leg.position.set(pos[0], -0.1, pos[2]);
      leg.castShadow = true;
      scene.add(leg);
    });

    // --- Peralatan Dapur 3D (kompor, piring, sendok, mangkok, pisau) ---
    // 1. Kompor (pink)
    const stoveGroup = new THREE.Group();
    const stoveBase = new THREE.Mesh(new THREE.BoxGeometry(1.2, 0.2, 0.8), new THREE.MeshStandardMaterial({ color: 0xff8daa, roughness: 0.5 }));
    stoveBase.position.set(-2, 0.4, -0.8);
    stoveBase.castShadow = true;
    stoveBase.receiveShadow = true;
    scene.add(stoveBase);
    // kompor "api" (lingkaran)
    const burnerMat = new THREE.MeshStandardMaterial({ color: 0xff5500, emissive: 0xff3300, emissiveIntensity: 0.4 });
    const burner = new THREE.Mesh(new THREE.CylinderGeometry(0.25, 0.25, 0.05, 16), burnerMat);
    burner.position.set(-2, 0.6, -0.8);
    burner.castShadow = true;
    scene.add(burner);
    // kompor ring
    const ringMat = new THREE.MeshStandardMaterial({ color: 0xffa07a });
    const ring = new THREE.Mesh(new THREE.TorusGeometry(0.3, 0.04, 8, 20), ringMat);
    ring.position.set(-2, 0.62, -0.8);
    ring.rotation.x = Math.PI / 2;
    ring.castShadow = true;
    scene.add(ring);

    // 2. Piring (pink)
    const plateMat = new THREE.MeshStandardMaterial({ color: 0xffaacc, roughness: 0.3 });
    const plate = new THREE.Mesh(new THREE.CylinderGeometry(0.8, 0.85, 0.08, 24), plateMat);
    plate.position.set(1.2, 0.3, 0.2);
    plate.castShadow = true;
    plate.receiveShadow = true;
    scene.add(plate);
    // garis piring
    const plateLine = new THREE.Mesh(new THREE.TorusGeometry(0.65, 0.03, 8, 24), new THREE.MeshStandardMaterial({ color: 0xff88aa }));
    plateLine.position.set(1.2, 0.35, 0.2);
    plateLine.rotation.x = Math.PI / 2;
    plateLine.castShadow = true;
    scene.add(plateLine);

    // 3. Sendok (pinkish)
    const spoonGroup = new THREE.Group();
    const handleMat = new THREE.MeshStandardMaterial({ color: 0xffb3c6 });
    const handle = new THREE.Mesh(new THREE.CylinderGeometry(0.05, 0.07, 0.8, 8), handleMat);
    handle.rotation.z = Math.PI / 3;
    handle.position.set(1.8, 0.4, -0.8);
    handle.castShadow = true;
    scene.add(handle);
    const spoonHead = new THREE.Mesh(new THREE.SphereGeometry(0.15, 12, 8), new THREE.MeshStandardMaterial({ color: 0xffa5b9 }));
    spoonHead.position.set(2.15, 0.6, -0.9);
    spoonHead.scale.set(0.8, 0.2, 0.8);
    spoonHead.castShadow = true;
    scene.add(spoonHead);

    // 4. Mangkok (pink)
    const bowlMat = new THREE.MeshStandardMaterial({ color: 0xff9eb5, roughness: 0.5 });
    const bowl = new THREE.Mesh(new THREE.SphereGeometry(0.4, 16, 12), bowlMat);
    bowl.scale.set(1, 0.5, 1);
    bowl.position.set(-0.5, 0.35, 1.2);
    bowl.castShadow = true;
    bowl.receiveShadow = true;
    scene.add(bowl);
    // bibir mangkok
    const bowlRim = new THREE.Mesh(new THREE.TorusGeometry(0.4, 0.04, 8, 16), new THREE.MeshStandardMaterial({ color: 0xff7a9e }));
    bowlRim.position.set(-0.5, 0.55, 1.2);
    bowlRim.rotation.x = Math.PI / 2;
    bowlRim.castShadow = true;
    scene.add(bowlRim);

    // 5. Pisau (3D)
    const knifeGroup = new THREE.Group();
    const bladeMat = new THREE.MeshStandardMaterial({ color: 0xffb0c0, emissive: 0xff6688, emissiveIntensity: 0.1 });
    const blade = new THREE.Mesh(new THREE.BoxGeometry(0.8, 0.02, 0.15), bladeMat);
    blade.position.set(0.5, 0.45, -1.5);
    blade.castShadow = true;
    scene.add(blade);
    const handleKnife = new THREE.Mesh(new THREE.BoxGeometry(0.2, 0.05, 0.15), new THREE.MeshStandardMaterial({ color: 0xff7a9e }));
    handleKnife.position.set(0.1, 0.45, -1.5);
    handleKnife.castShadow = true;
    scene.add(handleKnife);

    // --- Bahan masakan (bawang, wortel, dll) untuk step visual ---
    const ingredientGroup = new THREE.Group();
    scene.add(ingredientGroup);

    // Bawang (bentuk bulat pink)
    const onionMat = new THREE.MeshStandardMaterial({ color: 0xffaacc });
    const onion = new THREE.Mesh(new THREE.SphereGeometry(0.3, 16, 12), onionMat);
    onion.position.set(-0.2, 0.45, 0.1);
    onion.castShadow = true;
    ingredientGroup.add(onion);
    // daun bawang
    const stemMat = new THREE.MeshStandardMaterial({ color: 0xaaffaa });
    const stem = new THREE.Mesh(new THREE.CylinderGeometry(0.03, 0.05, 0.2), stemMat);
    stem.position.set(-0.2, 0.7, 0.1);
    stem.castShadow = true;
    ingredientGroup.add(stem);

    // Wortel (oranye)
    const carrotMat = new THREE.MeshStandardMaterial({ color: 0xffaa66 });
    const carrot = new THREE.Mesh(new THREE.CylinderGeometry(0.12, 0.18, 0.4, 8), carrotMat);
    carrot.position.set(0.6, 0.45, 0.4);
    carrot.rotation.z = 0.2;
    carrot.castShadow = true;
    ingredientGroup.add(carrot);
    const carrotTop = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.06, 0.15), new THREE.MeshStandardMaterial({ color: 0x88dd88 }));
    carrotTop.position.set(0.6, 0.7, 0.4);
    carrotTop.castShadow = true;
    ingredientGroup.add(carrotTop);

    // Tomat (merah muda)
    const tomatoMat = new THREE.MeshStandardMaterial({ color: 0xff7a7a });
    const tomato = new THREE.Mesh(new THREE.SphereGeometry(0.25, 12, 10), tomatoMat);
    tomato.position.set(0.2, 0.4, -0.3);
    tomato.castShadow = true;
    ingredientGroup.add(tomato);

    // --- Step logic (mirip Cooking Mama) ---
    const steps = [
      { id: 1, desc: 'Potong bawang', action: '🔪 Potong', emoji: '🧅' },
      { id: 2, desc: 'Iris wortel', action: '🥕 Iris', emoji: '🥕' },
      { id: 3, desc: 'Potong tomat', action: '🍅 Potong', emoji: '🍅' },
      { id: 4, desc: 'Masak di kompor', action: '🔥 Aduk', emoji: '🍳' },
      { id: 5, desc: 'Tambahkan bumbu', action: '🧂 Tabur', emoji: '🧂' },
      { id: 6, desc: 'Sajikan di piring!', action: '🍽️ Saji', emoji: '✨' }
    ];

    let currentStep = 0; // 0-index
    const stepNumEl = document.getElementById('step-num');
    const stepDescEl = document.getElementById('step-desc');
    const actionBtn = document.getElementById('action-btn');
    const nextBtn = document.getElementById('next-btn');
    const resetBtn = document.getElementById('reset-area');

    function updateStepUI() {
      const step = steps[currentStep];
      stepNumEl.textContent = currentStep + 1;
      stepDescEl.textContent = step.desc;
      actionBtn.textContent = step.action;
      // jika sudah langkah terakhir, next button disable
      if (currentStep === steps.length - 1) {
        nextBtn.disabled = true;
        nextBtn.textContent = '🎉 Selesai!';
      } else {
        nextBtn.disabled = false;
        nextBtn.textContent = '➡️ Langkah Selanjutnya';
      }
      // visual effect: ubah warna bahan? kita lakukan di action
    }

    // Action: simulasi "memasak" dengan mengubah warna/posisi bahan
    function performAction() {
      const step = steps[currentStep];
      // efek visual sesuai step
      switch(step.id) {
        case 1: // potong bawang -> ubah warna jadi lebih terang & kecil
          onion.scale.set(0.6, 0.4, 0.6);
          onion.material.color.setHex(0xffbbcc);
          break;
        case 2: // iris wortel
          carrot.scale.set(0.5, 0.3, 0.5);
          carrot.material.color.setHex(0xffaa44);
          break;
        case 3: // potong tomat
          tomato.scale.set(0.5, 0.3, 0.5);
          tomato.material.color.setHex(0xff5555);
          break;
        case 4: // masak di kompor -> bahan bergerak ke kompor
          ingredientGroup.position.set(-1.8, 0.1, -0.3);
          // nyalakan api lebih terang
          burner.material.emissiveIntensity = 0.9;
          break;
        case 5: // tabur bumbu -> bintang kecil (partikel) kita ubah warna mangkok
          bowl.material.color.setHex(0xffaa77);
          break;
        case 6: // sajikan! pindahkan bahan ke piring
          ingredientGroup.position.set(1.2, 0.3, 0.2);
          ingredientGroup.scale.set(0.4, 0.4, 0.4);
          // piring jadi lebih warna-warni
          plate.material.color.setHex(0xff88aa);
          break;
        default: break;
      }
      // tambah efek bunyi? tidak ada, tapi kita kasih feedback dengan alert-like di UI
      actionBtn.textContent = '✅ ' + step.action;
      setTimeout(() => {
        actionBtn.textContent = step.action;
      }, 500);
    }

    // Next step
    function nextStep() {
      if (currentStep < steps.length - 1) {
        currentStep++;
        updateStepUI();
        // reset visual ingredient position kalau step 4 pindah kembali?
        if (currentStep === 3) { // step 4 (masak) kita pindahkan bahan ke kompor
          ingredientGroup.position.set(-1.8, 0.1, -0.3);
        } else if (currentStep === 5) { // step 6 sajikan
          ingredientGroup.position.set(1.2, 0.3, 0.2);
        } else {
          ingredientGroup.position.set(0, 0, 0);
        }
        // reset skala jika perlu
        if (currentStep < 4) {
          ingredientGroup.scale.set(1,1,1);
        }
        // reset warna bahan (biar fresh)
        onion.scale.set(1,1,1);
        onion.material.color.setHex(0xffaacc);
        carrot.scale.set(1,1,1);
        carrot.material.color.setHex(0xffaa66);
        tomato.scale.set(1,1,1);
        tomato.material.color.setHex(0xff7a7a);
        burner.material.emissiveIntensity = 0.4;
        bowl.material.color.setHex(0xff9eb5);
        plate.material.color.setHex(0xffaacc);
      } else {
        // sudah selesai, reset? biarkan saja, tombol reset yang handle
      }
    }

    // Reset game
    function resetGame() {
      currentStep = 0;
      updateStepUI();
      // reset semua visual
      ingredientGroup.position.set(0, 0, 0);
      ingredientGroup.scale.set(1, 1, 1);
      onion.scale.set(1, 1, 1);
      onion.material.color.setHex(0xffaacc);
      carrot.scale.set(1, 1, 1);
      carrot.material.color.setHex(0xffaa66);
      tomato.scale.set(1, 1, 1);
      tomato.material.color.setHex(0xff7a7a);
      burner.material.emissiveIntensity = 0.4;
      bowl.material.color.setHex(0xff9eb5);
      plate.material.color.setHex(0xffaacc);
      nextBtn.disab<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
  <title>🍳 Dapur Pink · Masak Seru</title>
  <!-- Three.js & OrbitControls -->
  <script type="importmap">
    {
      "imports": {
        "three": "https://unpkg.com/three@0.128.0/build/three.module.js",
        "three/addons/": "https://unpkg.com/three@0.128.0/examples/jsm/"
      }
    }
  </script>
  <style>
    body {
      margin: 0;
      overflow: hidden;
      font-family: 'Comic Sans MS', 'Chalkboard SE', 'Segoe UI', cursive, sans-serif;
      background-color: #ffd9e6;
    }
    #info {
      position: absolute;
      top: 15px;
      left: 0;
      width: 100%;
      text-align: center;
      color: #b3416b;
      text-shadow: 2px 2px 0 #f9b8d0;
      font-size: 2rem;
      font-weight: bold;
      pointer-events: none;
      z-index: 10;
      letter-spacing: 2px;
    }
    #info span {
      background: rgba(255, 230, 240, 0.7);
      padding: 0 20px;
      border-radius: 40px;
      backdrop-filter: blur(3px);
      box-shadow: 0 4px 10px rgba(255, 120, 160, 0.3);
    }
    #ui-panel {
      position: absolute;
      bottom: 30px;
      left: 20px;
      right: 20px;
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 15px 20px;
      z-index: 20;
      background: rgba(255, 220, 235, 0.8);
      backdrop-filter: blur(8px);
      padding: 18px 20px;
      border-radius: 60px;
      border: 3px solid #ffa5c3;
      box-shadow: 0 8px 30px rgba(255, 80, 130, 0.25);
      max-width: 700px;
      margin: 0 auto;
      pointer-events: auto;
    }
    .ui-btn {
      background: #ff8eb5;
      border: none;
      border-radius: 60px;
      padding: 10px 25px;
      font-size: 1.2rem;
      font-weight: bold;
      color: #4a1a2e;
      box-shadow: 0 5px 0 #b3416b, 0 6px 12px rgba(180, 50, 90, 0.3);
      cursor: pointer;
      transition: 0.08s linear;
      font-family: inherit;
      letter-spacing: 0.5px;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      border: 2px solid #ffe2ed;
    }
    .ui-btn:active {
      transform: translateY(5px);
      box-shadow: 0 1px 0 #b3416b;
    }
    .ui-btn:disabled {
      opacity: 0.5;
      transform: translateY(3px);
      box-shadow: 0 2px 0 #b3416b;
      pointer-events: none;
    }
    .ui-btn.primary {
      background: #ffb3cc;
      box-shadow: 0 5px 0 #c94f7a;
      color: #3d1a2a;
    }
    #step-indicator {
      position: absolute;
      top: 80px;
      right: 20px;
      background: #ffc1d4;
      padding: 14px 24px;
      border-radius: 50px;
      border: 3px solid #ff87ab;
      color: #4a1a2e;
      font-weight: bold;
      font-size: 1.5rem;
      box-shadow: 0 6px 0 #b3416b;
      backdrop-filter: blur(4px);
      z-index: 15;
      text-align: center;
      line-height: 1.3;
      min-width: 140px;
      background: rgba(255, 200, 215, 0.9);
    }
    #step-indicator small {
      display: block;
      font-size: 1rem;
      color: #6b2f47;
    }
    @media (max-width: 600px) {
      #info { font-size: 1.4rem; top: 10px; }
      #step-indicator { font-size: 1.1rem; padding: 10px 16px; min-width: 100px; right: 10px; top: 70px; }
      .ui-btn { padding: 6px 16px; font-size: 1rem; }
    }
    #reset-area {
      position: absolute;
      bottom: 100px;
      right: 20px;
      z-index: 25;
      background: #ffb0c9;
      border-radius: 50px;
      padding: 6px 12px;
      border: 2px solid #ff7ca8;
      color: #4d1e30;
      font-weight: bold;
      backdrop-filter: blur(4px);
      cursor: pointer;
      box-shadow: 0 4px 0 #a53d64;
      transition: 0.07s;
      font-size: 0.9rem;
    }
    #reset-area:active {
      transform: translateY(4px);
      box-shadow: 0 1px 0 #a53d64;
    }
  </style>
</head>
<body>
  <div id="info"><span>🎀 Dapur Pink · Masak Bareng 🎀</span></div>
  <div id="step-indicator">
    🍳 Langkah <span id="step-num">1</span>/6
    <small id="step-desc">Potong bawang</small>
  </div>
  <div id="ui-panel">
    <button class="ui-btn" id="action-btn">🔪 Potong</button>
    <button class="ui-btn primary" id="next-btn">➡️ Langkah Selanjutnya</button>
  </div>
  <div id="reset-area">🔄 Reset Masakan</div>

  <script type="module">
    import * as THREE from 'three';
    import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

    // --- Setup Scene ---
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0xffd9e6); // pink pastel

    const camera = new THREE.PerspectiveCamera(40, window.innerWidth / window.innerHeight, 0.1, 1000);
    camera.position.set(5, 5, 10);
    camera.lookAt(0, 0.5, 0);

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    document.body.appendChild(renderer.domElement);

    // Controls (agar anak-anak bisa putar-putar 3D)
    const controls = new OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;
    controls.dampingFactor = 0.1;
    controls.autoRotate = false;
    controls.enableZoom = true;
    controls.target.set(0, 0.8, 0);
    controls.maxPolarAngle = Math.PI / 2.2;

    // --- Pencahayaan pinky ---
    const ambient = new THREE.AmbientLight(0xffccdd, 0.5);
    scene.add(ambient);

    const mainLight = new THREE.DirectionalLight(0xfff0f5, 1.2);
    mainLight.position.set(2, 8, 4);
    mainLight.castShadow = true;
    mainLight.shadow.mapSize.width = 512;
    mainLight.shadow.mapSize.height = 512;
    scene.add(mainLight);

    const fillLight = new THREE.DirectionalLight(0xffaacc, 0.6);
    fillLight.position.set(-3, 3, -2);
    scene.add(fillLight);

    const backLight = new THREE.PointLight(0xff88aa, 0.5, 10);
    backLight.position.set(1, 3, -3);
    scene.add(backLight);

    // --- Lantai & meja ---
    const floorMat = new THREE.MeshStandardMaterial({ color: 0xffb6c9, roughness: 0.7, metalness: 0.1 });
    const floor = new THREE.Mesh(new THREE.PlaneGeometry(12, 12), floorMat);
    floor.rotation.x = -Math.PI / 2;
    floor.position.y = -0.2;
    floor.receiveShadow = true;
    scene.add(floor);

    // Meja dapur (pink)
    const tableMat = new THREE.MeshStandardMaterial({ color: 0xff9eb5, roughness: 0.6 });
    const table = new THREE.Mesh(new THREE.BoxGeometry(6, 0.2, 4), tableMat);
    table.position.set(0, 0.1, 0);
    table.receiveShadow = true;
    table.castShadow = true;
    scene.add(table);

    // Kaki meja (4 buah)
    const legMat = new THREE.MeshStandardMaterial({ color: 0xff7a9e });
    const posLegs = [[-2.6, -0.2, -1.6], [2.6, -0.2, -1.6], [-2.6, -0.2, 1.6], [2.6, -0.2, 1.6]];
    posLegs.forEach(pos => {
      const leg = new THREE.Mesh(new THREE.CylinderGeometry(0.15, 0.2, 0.4, 8), legMat);
      leg.position.set(pos[0], -0.1, pos[2]);
      leg.castShadow = true;
      scene.add(leg);
    });

    // --- Peralatan Dapur 3D (kompor, piring, sendok, mangkok, pisau) ---
    // 1. Kompor (pink)
    const stoveGroup = new THREE.Group();
    const stoveBase = new THREE.Mesh(new THREE.BoxGeometry(1.2, 0.2, 0.8), new THREE.MeshStandardMaterial({ color: 0xff8daa, roughness: 0.5 }));
    stoveBase.position.set(-2, 0.4, -0.8);
    stoveBase.castShadow = true;
    stoveBase.receiveShadow = true;
    scene.add(stoveBase);
    // kompor "api" (lingkaran)
    const burnerMat = new THREE.MeshStandardMaterial({ color: 0xff5500, emissive: 0xff3300, emissiveIntensity: 0.4 });
    const burner = new THREE.Mesh(new THREE.CylinderGeometry(0.25, 0.25, 0.05, 16), burnerMat);
    burner.position.set(-2, 0.6, -0.8);
    burner.castShadow = true;
    scene.add(burner);
    // kompor ring
    const ringMat = new THREE.MeshStandardMaterial({ color: 0xffa07a });
    const ring = new THREE.Mesh(new THREE.TorusGeometry(0.3, 0.04, 8, 20), ringMat);
    ring.position.set(-2, 0.62, -0.8);
    ring.rotation.x = Math.PI / 2;
    ring.castShadow = true;
    scene.add(ring);

    // 2. Piring (pink)
    const plateMat = new THREE.MeshStandardMaterial({ color: 0xffaacc, roughness: 0.3 });
    const plate = new THREE.Mesh(new THREE.CylinderGeometry(0.8, 0.85, 0.08, 24), plateMat);
    plate.position.set(1.2, 0.3, 0.2);
    plate.castShadow = true;
    plate.receiveShadow = true;
    scene.add(plate);
    // garis piring
    const plateLine = new THREE.Mesh(new THREE.TorusGeometry(0.65, 0.03, 8, 24), new THREE.MeshStandardMaterial({ color: 0xff88aa }));
    plateLine.position.set(1.2, 0.35, 0.2);
    plateLine.rotation.x = Math.PI / 2;
    plateLine.castShadow = true;
    scene.add(plateLine);

    // 3. Sendok (pinkish)
    const spoonGroup = new THREE.Group();
    const handleMat = new THREE.MeshStandardMaterial({ color: 0xffb3c6 });
    const handle = new THREE.Mesh(new THREE.CylinderGeometry(0.05, 0.07, 0.8, 8), handleMat);
    handle.rotation.z = Math.PI / 3;
    handle.position.set(1.8, 0.4, -0.8);
    handle.castShadow = true;
    scene.add(handle);
    const spoonHead = new THREE.Mesh(new THREE.SphereGeometry(0.15, 12, 8), new THREE.MeshStandardMaterial({ color: 0xffa5b9 }));
    spoonHead.position.set(2.15, 0.6, -0.9);
    spoonHead.scale.set(0.8, 0.2, 0.8);
    spoonHead.castShadow = true;
    scene.add(spoonHead);

    // 4. Mangkok (pink)
    const bowlMat = new THREE.MeshStandardMaterial({ color: 0xff9eb5, roughness: 0.5 });
    const bowl = new THREE.Mesh(new THREE.SphereGeometry(0.4, 16, 12), bowlMat);
    bowl.scale.set(1, 0.5, 1);
    bowl.position.set(-0.5, 0.35, 1.2);
    bowl.castShadow = true;
    bowl.receiveShadow = true;
    scene.add(bowl);
    // bibir mangkok
    const bowlRim = new THREE.Mesh(new THREE.TorusGeometry(0.4, 0.04, 8, 16), new THREE.MeshStandardMaterial({ color: 0xff7a9e }));
    bowlRim.position.set(-0.5, 0.55, 1.2);
    bowlRim.rotation.x = Math.PI / 2;
    bowlRim.castShadow = true;
    scene.add(bowlRim);

    // 5. Pisau (3D)
    const knifeGroup = new THREE.Group();
    const bladeMat = new THREE.MeshStandardMaterial({ color: 0xffb0c0, emissive: 0xff6688, emissiveIntensity: 0.1 });
    const blade = new THREE.Mesh(new THREE.BoxGeometry(0.8, 0.02, 0.15), bladeMat);
    blade.position.set(0.5, 0.45, -1.5);
    blade.castShadow = true;
    scene.add(blade);
    const handleKnife = new THREE.Mesh(new THREE.BoxGeometry(0.2, 0.05, 0.15), new THREE.MeshStandardMaterial({ color: 0xff7a9e }));
    handleKnife.position.set(0.1, 0.45, -1.5);
    handleKnife.castShadow = true;
    scene.add(handleKnife);

    // --- Bahan masakan (bawang, wortel, dll) untuk step visual ---
    const ingredientGroup = new THREE.Group();
    scene.add(ingredientGroup);

    // Bawang (bentuk bulat pink)
    const onionMat = new THREE.MeshStandardMaterial({ color: 0xffaacc });
    const onion = new THREE.Mesh(new THREE.SphereGeometry(0.3, 16, 12), onionMat);
    onion.position.set(-0.2, 0.45, 0.1);
    onion.castShadow = true;
    ingredientGroup.add(onion);
    // daun bawang
    const stemMat = new THREE.MeshStandardMaterial({ color: 0xaaffaa });
    const stem = new THREE.Mesh(new THREE.CylinderGeometry(0.03, 0.05, 0.2), stemMat);
    stem.position.set(-0.2, 0.7, 0.1);
    stem.castShadow = true;
    ingredientGroup.add(stem);

    // Wortel (oranye)
    const carrotMat = new THREE.MeshStandardMaterial({ color: 0xffaa66 });
    const carrot = new THREE.Mesh(new THREE.CylinderGeometry(0.12, 0.18, 0.4, 8), carrotMat);
    carrot.position.set(0.6, 0.45, 0.4);
    carrot.rotation.z = 0.2;
    carrot.castShadow = true;
    ingredientGroup.add(carrot);
    const carrotTop = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.06, 0.15), new THREE.MeshStandardMaterial({ color: 0x88dd88 }));
    carrotTop.position.set(0.6, 0.7, 0.4);
    carrotTop.castShadow = true;
    ingredientGroup.add(carrotTop);

    // Tomat (merah muda)
    const tomatoMat = new THREE.MeshStandardMaterial({ color: 0xff7a7a });
    const tomato = new THREE.Mesh(new THREE.SphereGeometry(0.25, 12, 10), tomatoMat);
    tomato.position.set(0.2, 0.4, -0.3);
    tomato.castShadow = true;
    ingredientGroup.add(tomato);

    // --- Step logic (mirip Cooking Mama) ---
    const steps = [
      { id: 1, desc: 'Potong bawang', action: '🔪 Potong', emoji: '🧅' },
      { id: 2, desc: 'Iris wortel', action: '🥕 Iris', emoji: '🥕' },
      { id: 3, desc: 'Potong tomat', action: '🍅 Potong', emoji: '🍅' },
      { id: 4, desc: 'Masak di kompor', action: '🔥 Aduk', emoji: '🍳' },
      { id: 5, desc: 'Tambahkan bumbu', action: '🧂 Tabur', emoji: '🧂' },
      { id: 6, desc: 'Sajikan di piring!', action: '🍽️ Saji', emoji: '✨' }
    ];

    let currentStep = 0; // 0-index
    const stepNumEl = document.getElementById('step-num');
    const stepDescEl = document.getElementById('step-desc');
    const actionBtn = document.getElementById('action-btn');
    const nextBtn = document.getElementById('next-btn');
    const resetBtn = document.getElementById('reset-area');

    function updateStepUI() {
      const step = steps[currentStep];
      stepNumEl.textContent = currentStep + 1;
      stepDescEl.textContent = step.desc;
      actionBtn.textContent = step.action;
      // jika sudah langkah terakhir, next button disable
      if (currentStep === steps.length - 1) {
        nextBtn.disabled = true;
        nextBtn.textContent = '🎉 Selesai!';
      } else {
        nextBtn.disabled = false;
        nextBtn.textContent = '➡️ Langkah Selanjutnya';
      }
      // visual effect: ubah warna bahan? kita lakukan di action
    }

    // Action: simulasi "memasak" dengan mengubah warna/posisi bahan
    function performAction() {
      const step = steps[currentStep];
      // efek visual sesuai step
      switch(step.id) {
        case 1: // potong bawang -> ubah warna jadi lebih terang & kecil
          onion.scale.set(0.6, 0.4, 0.6);
          onion.material.color.setHex(0xffbbcc);
          break;
        case 2: // iris wortel
          carrot.scale.set(0.5, 0.3, 0.5);
          carrot.material.color.setHex(0xffaa44);
          break;
        case 3: // potong tomat
          tomato.scale.set(0.5, 0.3, 0.5);
          tomato.material.color.setHex(0xff5555);
          break;
        case 4: // masak di kompor -> bahan bergerak ke kompor
          ingredientGroup.position.set(-1.8, 0.1, -0.3);
          // nyalakan api lebih terang
          burner.material.emissiveIntensity = 0.9;
          break;
        case 5: // tabur bumbu -> bintang kecil (partikel) kita ubah warna mangkok
          bowl.material.color.setHex(0xffaa77);
          break;
        case 6: // sajikan! pindahkan bahan ke piring
          ingredientGroup.position.set(1.2, 0.3, 0.2);
          ingredientGroup.scale.set(0.4, 0.4, 0.4);
          // piring jadi lebih warna-warni
          plate.material.color.setHex(0xff88aa);
          break;
        default: break;
      }
      // tambah efek bunyi? tidak ada, tapi kita kasih feedback dengan alert-like di UI
      actionBtn.textContent = '✅ ' + step.action;
      setTimeout(() => {
        actionBtn.textContent = step.action;
      }, 500);
    }

    // Next step
    function nextStep() {
      if (currentStep < steps.length - 1) {
        currentStep++;
        updateStepUI();
        // reset visual ingredient position kalau step 4 pindah kembali?
        if (currentStep === 3) { // step 4 (masak) kita pindahkan bahan ke kompor
          ingredientGroup.position.set(-1.8, 0.1, -0.3);
        } else if (currentStep === 5) { // step 6 sajikan
          ingredientGroup.position.set(1.2, 0.3, 0.2);
        } else {
          ingredientGroup.position.set(0, 0, 0);
        }
        // reset skala jika perlu
        if (currentStep < 4) {
          ingredientGroup.scale.set(1,1,1);
        }
        // reset warna bahan (biar fresh)
        onion.scale.set(1,1,1);
        onion.material.color.setHex(0xffaacc);
        carrot.scale.set(1,1,1);
        carrot.material.color.setHex(0xffaa66);
        tomato.scale.set(1,1,1);
        tomato.material.color.setHex(0xff7a7a);
        burner.material.emissiveIntensity = 0.4;
        bowl.material.color.setHex(0xff9eb5);
        plate.material.color.setHex(0xffaacc);
      } else {
        // sudah selesai, reset? biarkan saja, tombol reset yang handle
      }
    }

    // Reset game
    function resetGame() {
      currentStep = 0;
      updateStepUI();
      // reset semua visual
      ingredientGroup.position.set(0, 0, 0);
      ingredientGroup.scale.set(1, 1, 1);
      onion.scale.set(1, 1, 1);
      onion.material.color.setHex(0xffaacc);
      carrot.scale.set(1, 1, 1);
      carrot.material.color.setHex(0xffaa66);
      tomato.scale.set(1, 1, 1);
      tomato.material.color.setHex(0xff7a7a);
      burner.material.emissiveIntensity = 0.4;
      bowl.material.color.setHex(0xff9eb5);
      plate.material.color.setHex(0xffaacc);
      nextBtn.disabled = false;
      nextBtn.textContent = '➡️ Langkah Selanjutnya';
      actionBtn.textContent = steps[0].action;
    }

    // Event listeners
    actionBtn.addEventListener('click', performAction);
    nextBtn.addEventListener('click', nextStep);
    resetBtn.addEventListener('click', resetGame);

    // Initial UI
    updateStepUI();

    // --- Animasi & render loop ---
    function animate() {
      requestAnimationFrame(animate);
      controls.update(); // untuk damping
      renderer.render(scene, camera);
    }
    animate();

    // Resize handler
    window.addEventListener('resize', onWindowResize, false);
    function onWindowResize() {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    }

    // Tambahan dekorasi pink (hati kecil)
    function addDecor() {
      const heartMat = new THREE.MeshStandardMaterial({ color: 0xff7a9e });
      for (let i = 0; i < 12; i++) {
        const heart = new THREE.Mesh(new THREE.SphereGeometry(0.06, 6, 6), heartMat);
        heart.position.set(Math.sin(i)*2.5, 0.9, Math.cos(i*1.3)*2);
        heart.scale.set(0.8, 0.3, 0.8);
        scene.add(heart);
      }
    }
    addDecor();
  </script>
</body>
</html>led = false;
      nextBtn.textContent = '➡️ Langkah Selanjutnya';
      actionBtn.textContent = steps[0].action;
    }

    // Event listeners
    actionBtn.addEventListener('click', performAction);
    nextBtn.addEventListener('click', nextStep);
    resetBtn.addEventListener('click', resetGame);

    // Initial UI
    updateStepUI();

    // --- Animasi & render loop ---
    function animate() {
      requestAnimationFrame(animate);
      controls.update(); // untuk damping
      renderer.render(scene, camera);
    }
    animate();

    // Resize handler
    window.addEventListener('resize', onWindowResize, false);
    function onWindowResize() {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    }

    // Tambahan dekorasi pink (hati kecil)
    function addDecor() {
      const heartMat = new THREE.MeshStandardMaterial({ color: 0xff7a9e });
      for (let i = 0; i < 12; i++) {
        const heart = new THREE.Mesh(new THREE.SphereGeometry(0.06, 6, 6), heartMat);
        heart.position.set(Math.sin(i)*2.5, 0.9, Math.cos(i*1.3)*2);
        heart.scale.set(0.8, 0.3, 0.8);
        scene.add(heart);
      }
    }
    addDecor();
  </script>
</body>
</html>
