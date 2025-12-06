# Million-tree
<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Million Tree Project — Interactive Pixel Map (Three.js demo)</title>
  <style>
    html, body { height:100%; margin:0; font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial; background:#f6f7f8; }
    #app { height:100vh; width:100vw; position:relative; overflow:hidden; }

    /* UI overlay */
    .ui {
      position: absolute;
      left: 18px;
      top: 18px;
      background: rgba(255,255,255,0.92);
      padding: 14px;
      border-radius: 12px;
      box-shadow: 0 6px 20px rgba(10,10,10,0.08);
      min-width: 220px;
    }
    .logo { font-weight:700; color:#058e4b; display:flex; gap:8px; align-items:center; margin-bottom:8px; font-size:16px; }
    .legend { margin-top:8px; font-size:14px; color:#333; }
    .legend-row { display:flex; gap:8px; align-items:center; margin:6px 0; }
    .swatch { width:18px; height:18px; border-radius:4px; box-shadow: inset 0 -2px 0 rgba(0,0,0,0.06); }
    .controls { position:absolute; right:18px; top:18px; display:flex; gap:12px; align-items:center; }
    .price { background: rgba(255,255,255,0.92); padding:12px 16px; border-radius:12px; box-shadow: 0 6px 20px rgba(10,10,10,0.08); font-weight:700; color:#111; }
    .buyBtn {
      background: linear-gradient(180deg,#00b266,#00924f);
      color:white; padding:12px 18px; border-radius:10px; border:0; font-size:15px;
      cursor:pointer; box-shadow: 0 8px 22px rgba(0,146,79,0.18);
    }
    .info-bottom {
      position: absolute; left:18px; bottom:18px; background: rgba(255,255,255,0.95);
      padding:10px 12px; border-radius:10px; font-size:13px; box-shadow: 0 6px 20px rgba(10,10,10,0.06);
    }

    /* small helper */
    .small { font-size:13px; color:#555; margin-top:6px; }
    button:disabled { opacity:0.5; cursor:not-allowed; }

    canvas { display:block; } /* fill container */
  </style>
</head>
<body>
  <div id="app">
    <div class="ui">
      <div class="logo">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" style="flex:0 0 20px;">
          <rect x="2" y="2" width="8" height="8" fill="#058e4b" rx="2"></rect>
          <rect x="14" y="2" width="8" height="8" fill="#00b066" rx="2"></rect>
          <rect x="2" y="14" width="8" height="8" fill="#00b066" rx="2"></rect>
        </svg>
        MILLION TREE PROJECT
      </div>
      <div class="legend">
        <div class="legend-row"><span class="swatch" style="background:#e6e6e6;border:1px solid #ddd;"></span> <span>Свободно</span></div>
        <div class="legend-row"><span class="swatch" style="background:#28c26a;"></span> <span>Занято</span></div>
        <div class="legend-row"><span class="swatch" style="background:#2ee18a; box-shadow:0 0 16px rgba(46,225,138,0.25);"></span> <span>Ваш пиксель</span></div>
      </div>
      <div class="small">Клик — выбрать пиксель. Кнопка "Купить пиксель" пометит его как занятый.</div>
    </div>

    <div class="controls">
      <div class="price" id="priceText">Цена: 150$</div>
      <button class="buyBtn" id="buyBtn" disabled>Купить пиксель</button>
    </div>

    <div class="info-bottom" id="progressBox">
      <div><strong id="soldCount">Продано: 0</strong> / <span id="totalCount">0</span></div>
      <div class="small" id="treesPlanted">Деревьев будет посажено: 0</div>
    </div>
    <!-- Canvas will be appended by Three.js -->
  </div>

  <!-- Three.js via ES modules CDN -->
  <script type="module">
    import * as THREE from 'https://unpkg.com/three@0.152.2/build/three.module.js';
    import { OrbitControls } from 'https://unpkg.com/three@0.152.2/examples/jsm/controls/OrbitControls.js';

    // ---------- CONFIG ----------
    const gridSize = 60;        // gridSize x gridSize. Increase slowly; 200x200 heavy.
    const spacing = 1.02;       // gap between cubes
    const cubeSize = 0.96;      // cube base size
    const startPrice = 150;     // price displayed
    // ----------------------------

    // State
    const totalCount = gridSize * gridSize;
    let sold = 0;
    const claimed = new Uint8Array(totalCount); // 0 = free, 1 = claimed
    let hoveredIndex = -1;
    let selectedIndex = -1;

    // Three.js setup
    const container = document.getElementById('app');
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0xf6f7f8);

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.setSize(container.clientWidth, container.clientHeight);
    renderer.outputEncoding = THREE.sRGBEncoding;
    container.appendChild(renderer.domElement);

    // Camera - mild isometric perspective
    const aspect = container.clientWidth / container.clientHeight;
    const camera = new THREE.PerspectiveCamera(40, aspect, 0.1, 2000);
    camera.position.set(gridSize * 0.7, gridSize * 0.6, gridSize * 1.4);

    const controls = new OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;
    controls.minDistance = 10;
    controls.maxDistance = 2000;
    controls.target.set(gridSize/2, 0, gridSize/2);

    // Light
    const hemi = new THREE.HemisphereLight(0xffffff, 0xaaaaaa, 0.9);
    scene.add(hemi);
    const dir = new THREE.DirectionalLight(0xffffff, 0.6);
    dir.position.set(1, 3, 2);
    scene.add(dir);

    // Floor subtle (for shadow feel)
    const floorMat = new THREE.MeshStandardMaterial({ color:0xffffff, roughness:1, metalness:0 });
    const floor = new THREE.Mesh(new THREE.PlaneGeometry(gridSize*3, gridSize*3), floorMat);
    floor.rotation.x = -Math.PI/2;
    floor.position.y = -1.05;
    floor.receiveShadow = false;
    scene.add(floor);

    // Instanced mesh - many cubes
    const instanceCount = totalCount;
    const geometry = new THREE.BoxGeometry(cubeSize, cubeSize, cubeSize);
    // Use MeshStandardMaterial with instance color support (three >= r125)
    const material = new THREE.MeshStandardMaterial({ roughness:0.6, metalness:0.05 });

    const mesh = new THREE.InstancedMesh(geometry, material, instanceCount);
    mesh.instanceMatrix.setUsage(THREE.DynamicDrawUsage); // will be updated
    // instanceColor attribute
    const instanceColors = new Float32Array(instanceCount * 3);
    const dummy = new THREE.Object3D();

    // Helper arrays for animation
    const heights = new Float32Array(instanceCount); // current raised Y offset
    const targetHeights = new Float32Array(instanceCount); // target offset
    const baseY = cubeSize / 2; // base center Y position

    // Layout grid in XZ plane
    const half = gridSize / 2;
    let idx = 0;
    const freeColor = new THREE.Color(0xe6e6e6);
    const claimedColor = new THREE.Color(0x28c26a);
    const selectedColor = new THREE.Color(0x2ee18a);

    for (let i = 0; i < gridSize; i++) {
      for (let j = 0; j < gridSize; j++) {
        const x = (i - half + 0.5) * spacing;
        const z = (j - half + 0.5) * spacing;
        dummy.position.set(x, baseY, z);
        dummy.rotation.set(0, 0, 0);
        dummy.scale.set(1,1,1);
        dummy.updateMatrix();
        mesh.setMatrixAt(idx, dummy.matrix);

        // initial color = free
        instanceColors[idx*3] = freeColor.r;
        instanceColors[idx*3+1] = freeColor.g;
        instanceColors[idx*3+2] = freeColor.b;

        heights[idx] = 0;
        targetHeights[idx] = 0;
        idx++;
      }
    }

    // Attach instance colors to geometry (requires material.vertexColors = true)
    geometry.setAttribute('instanceColor', new THREE.InstancedBufferAttribute(instanceColors, 3));
    material.onBeforeCompile = shader => {
      // We will rely on built-in support for instanceColor in recent three.js versions.
    };
    // Alternative: set material.vertexColors = true and use instanceColor attribute name 'instanceColor'
    material.vertexColors = true;

    scene.add(mesh);

    // Raycaster for interaction
    const raycaster = new THREE.Raycaster();
    const pointer = new THREE.Vector2();

    function getInstanceUnderPointer(clientX, clientY) {
      const rect = renderer.domElement.getBoundingClientRect();
      pointer.x = ((clientX - rect.left) / rect.width) * 2 - 1;
      pointer.y = -((clientY - rect.top) / rect.height) * 2 + 1;
      raycaster.setFromCamera(pointer, camera);
      const intersects = raycaster.intersectObject(mesh);
      if (intersects.length > 0) {
        const intersect = intersects[0];
        const instanceId = intersect.instanceId;
        return instanceId !== undefined ? instanceId : -1;
      }
      return -1;
    }

    // DOM UI hooks
    const buyBtn = document.getElementById('buyBtn');
    const priceText = document.getElementById('priceText');
    const soldCountEl = document.getElementById('soldCount');
    const totalCountEl = document.getElementById('totalCount');
    const treesPlantedEl = document.getElementById('treesPlanted');

    priceText.textContent = `Цена: ${startPrice}$`;
    totalCountEl.textContent = totalCount.toLocaleString();
    updateProgress();

    function updateProgress(){
      soldCountEl.textContent = `Продано: ${sold.toLocaleString()}`;
      treesPlantedEl.textContent = `Деревьев будет посажено: ${sold.toLocaleString()}`;
    }

    // Interaction handlers
    renderer.domElement.addEventListener('pointermove', (e) => {
      const id = getInstanceUnderPointer(e.clientX, e.clientY);
      if (id !== hoveredIndex) {
        // reset previous hovered
        if (hoveredIndex !== -1 && hoveredIndex !== selectedIndex) {
          setInstanceColor(hoveredIndex, freeColor);
          // lower target height if not selected/claimed
          if (!claimed[hoveredIndex]) targetHeights[hoveredIndex] = 0;
        }
        hoveredIndex = id;
        if (hoveredIndex !== -1 && hoveredIndex !== selectedIndex) {
          // highlight hovered tile
          if (!claimed[hoveredIndex]) setInstanceColor(hoveredIndex, selectedColor);
          targetHeights[hoveredIndex] = 0.45; // raise a bit on hover
        }
        buyBtn.disabled = (selectedIndex === -1) || claimed[selectedIndex];
      }
    });

    renderer.domElement.addEventListener('pointerdown', (e) => {
      const id = getInstanceUnderPointer(e.clientX, e.clientY);
      if (id !== -1) {
        // select
        if (selectedIndex !== -1 && selectedIndex !== id && !claimed[selectedIndex]) {
          // revert previous selected if not claimed
          setInstanceColor(selectedIndex, freeColor);
          targetHeights[selectedIndex] = 0;
        }
        selectedIndex = id;
        // mark visual for selection
        if (!claimed[selectedIndex]) setInstanceColor(selectedIndex, selectedColor);
        targetHeights[selectedIndex] = 0.6;
        buyBtn.disabled = claimed[selectedIndex];
      } else {
        // click on empty area deselect
        if (selectedIndex !== -1 && !claimed[selectedIndex]) {
          setInstanceColor(selectedIndex, freeColor);
          targetHeights[selectedIndex] = 0;
        }
        selectedIndex = -1;
        buyBtn.disabled = true;
      }
    });

    buyBtn.addEventListener('click', () => {
      if (selectedIndex === -1) return;
      if (claimed[selectedIndex]) return;
      // simulate purchase: mark claimed, change color, keep raised
      claimed[selectedIndex] = 1;
      sold++;
      setInstanceColor(selectedIndex, claimedColor);
      targetHeights[selectedIndex] = 1.25; // higher raise after purchase
      buyBtn.disabled = true;
      updateProgress();
    });

    // Helper: set instance color in buffer and mark attribute needsUpdate
    function setInstanceColor(i, color) {
      instanceColors[i*3]   = color.r;
      instanceColors[i*3+1] = color.g;
      instanceColors[i*3+2] = color.b;
      mesh.geometry.attributes.instanceColor.needsUpdate = true;
    }

    // Animate loop - smoothly interpolate heights and apply matrices
    const tempMatrix = new THREE.Matrix4();
    const tempPos = new THREE.Vector3();
    const tempQuat = new THREE.Quaternion();
    const tempScale = new THREE.Vector3();

    function animate(time) {
      requestAnimationFrame(animate);
      // LERP heights toward targets and update instance matrices when they move
      let updatedAny = false;
      for (let i = 0; i < instanceCount; i++) {
        const h = heights[i];
        const th = targetHeights[i];
        if (Math.abs(h - th) > 0.0005) {
          heights[i] = THREE.MathUtils.lerp(h, th, 0.18);
          // compute position based on grid layout
          const row = Math.floor(i / gridSize);
          const col = i % gridSize;
          const x = (row - half + 0.5) * spacing;
          const z = (col - half + 0.5) * spacing;
          const y = baseY + heights[i] * (cubeSize * 1.0);
          tempPos.set(x, y, z);
          tempQuat.set(0,0,0,1);
          // small scale change for claimed tiles to feel 'grown'
          const claimedFactor = claimed[i] ? 1.02 : 1.0;
          tempScale.set(1, 1 + heights[i]*0.04 * claimedFactor, 1);
          tempMatrix.compose(tempPos, tempQuat, tempScale);
          mesh.setMatrixAt(i, tempMatrix);
          updatedAny = true;
        }
      }
      if (updatedAny) mesh.instanceMatrix.needsUpdate = true;

      controls.update();
      renderer.render(scene, camera);
    }

    animate();

    // Resize handling
    window.addEventListener('resize', () => {
      const w = container.clientWidth;
      const h = container.clientHeight;
      renderer.setSize(w, h);
      camera.aspect = w/h;
      camera.updateProjectionMatrix();
    });

    // keyboard shortcuts
    window.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        // deselect
        if (selectedIndex !== -1 && !claimed[selectedIndex]) {
          setInstanceColor(selectedIndex, freeColor);
          targetHeights[selectedIndex] = 0;
        }
        selectedIndex = -1;
        buyBtn.disabled = true;
      }
    });

    // initial subtle animation for a few random claimed patches (demo)
    (function seedDemoClusters(){
      // create some claimed clusters to illustrate
      const makeCluster = (cx, cz, size) => {
        for (let dx = -size; dx <= size; dx++){
          for (let dz = -size; dz <= size; dz++){
            const x = Math.round(cx + dx);
            const z = Math.round(cz + dz);
            if (x < 0 || x >= gridSize || z < 0 || z >= gridSize) continue;
            const id = x * gridSize + z;
            claimed[id] = 1;
            setInstanceColor(id, claimedColor);
            targetHeights[id] = 1.0;
            sold++;
          }
        }
      };
      makeCluster(Math.floor(gridSize*0.65), Math.floor(gridSize*0.2), 3);
      makeCluster(Math.floor(gridSize*0.3),  Math.floor(gridSize*0.45), 2);
      updateProgress();
    })();

    // Performance tip printed in console
    console.log('Three.js pixel map demo loaded. GRID:', gridSize, 'x', gridSize, 'Total instances:', instanceCount);
    console.log('Tip: increase gridSize to test performance, but be mindful of FPS.');

  </script>
</body>
</html>
