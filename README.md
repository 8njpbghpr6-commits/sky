# sky
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>3D First-Person Ski Game - Sunset</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #f97316;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
    }
    canvas { display: block; width: 100%; height: 100%; }
    #hud {
      position: fixed;
      top: 16px;
      left: 16px;
      z-index: 10;
      display: flex;
      gap: 12px;
      pointer-events: none;
    }
    .pill {
      background: rgba(15, 23, 42, 0.65);
      color: #f8fafc;
      backdrop-filter: blur(6px);
      padding: 8px 14px;
      border-radius: 999px;
      font-size: 14px;
      font-weight: 600;
      letter-spacing: 0.3px;
      border: 1px solid rgba(255, 255, 255, 0.16);
    }
    #timeControl {
      position: fixed;
      top: 16px;
      right: 16px;
      z-index: 10;
      background: rgba(15, 23, 42, 0.68);
      color: #f8fafc;
      backdrop-filter: blur(6px);
      padding: 10px 14px;
      border-radius: 16px;
      border: 1px solid rgba(255, 255, 255, 0.18);
      display: flex;
      flex-direction: column;
      gap: 6px;
      min-width: 190px;
    }
    #timeControl label {
      font-size: 12px;
      font-weight: 600;
      display: flex;
      justify-content: space-between;
      color: #fed7aa;
    }
    #todSlider {
      width: 100%;
      accent-color: #fb923c;
      cursor: pointer;
    }
    .tod-ticks {
      display: flex;
      justify-content: space-between;
      font-size: 10px;
      color: #cbd5e1;
    }
    #help {
      position: fixed;
      bottom: 14px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 10;
      background: rgba(15, 23, 42, 0.55);
      color: #e2e8f0;
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 12px;
      pointer-events: none;
      white-space: nowrap;
    }
  </style>
</head>
<body>
  <div id="hud">
    <div class="pill" id="speedHud">Speed: 0 km/h</div>
    <div class="pill" id="timeHud">Time: 00.0s</div>
  </div>

  <div id="timeControl">
    <label for="todSlider">
      <span>Time of Day</span>
      <span id="todLabel">Sunset</span>
    </label>
    <input id="todSlider" type="range" min="0" max="2" step="0.01" value="2" />
    <div class="tod-ticks">
      <span>Morning</span>
      <span>Noon</span>
      <span>Sunset</span>
    </div>
  </div>

  <div id="help">A/D or Left/Right: Turn · W: Tuck/Faster · S: Brake · R: Reset</div>

  <script src="https://unpkg.com/three@0.160.0/build/three.min.js"></script>
  <script>
    // --- Scene & Renderer ---
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0xfb7185);
    scene.fog = new THREE.FogExp2(0xfda4af, 0.0016);

    const camera = new THREE.PerspectiveCamera(72, window.innerWidth / window.innerHeight, 0.2, 1600);
    const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'default' });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    scene.add(camera);
    document.body.appendChild(renderer.domElement);

    // --- Sky Dome Shader (Gradient for Morning, Noon, Sunset) ---
    const skyUniforms = {
      topColor: { value: new THREE.Color(0x3b0764) },
      midColor: { value: new THREE.Color(0xf43f5e) },
      horizonColor: { value: new THREE.Color(0xfdba74) },
      sunDir: { value: new THREE.Vector3(0.5, 0.14, 0.85).normalize() },
      sunColor: { value: new THREE.Color(0xffedd5) }
    };

    const skyMat = new THREE.ShaderMaterial({
      side: THREE.BackSide,
      depthWrite: false,
      uniforms: skyUniforms,
      vertexShader: `
        varying vec3 vWorldPos;
        void main() {
          vec4 wp = modelMatrix * vec4(position, 1.0);
          vWorldPos = wp.xyz;
          gl_Position = projectionMatrix * viewMatrix * wp;
        }
      `,
      fragmentShader: `
        uniform vec3 topColor;
        uniform vec3 midColor;
        uniform vec3 horizonColor;
        uniform vec3 sunDir;
        uniform vec3 sunColor;
        varying vec3 vWorldPos;
        void main() {
          vec3 dir = normalize(vWorldPos);
          float h = clamp(dir.y, 0.0, 1.0);
          vec3 col = mix(horizonColor, midColor, smoothstep(0.0, 0.28, h));
          col = mix(col, topColor, smoothstep(0.25, 0.85, h));
          float sunAmt = max(dot(dir, normalize(sunDir)), 0.0);
          col += sunColor * pow(sunAmt, 24.0) * 0.55;
          col += sunColor * pow(sunAmt, 280.0) * 1.4;
          gl_FragColor = vec4(col, 1.0);
        }
      `
    });
    const skyDome = new THREE.Mesh(new THREE.SphereGeometry(1400, 32, 20), skyMat);
    scene.add(skyDome);

    // --- Procedural Camera Sun Flare Sprite ---
    function createFlareTexture() {
      const c = document.createElement('canvas');
      c.width = 256;
      c.height = 256;
      const ctx = c.getContext('2d');
      const g = ctx.createRadialGradient(128, 128, 4, 128, 128, 126);
      g.addColorStop(0.0, 'rgba(255, 255, 245, 1.0)');
      g.addColorStop(0.18, 'rgba(255, 215, 160, 0.85)');
      g.addColorStop(0.45, 'rgba(251, 113, 133, 0.32)');
      g.addColorStop(1.0, 'rgba(251, 113, 133, 0.0)');
      ctx.fillStyle = g;
      ctx.fillRect(0, 0, 256, 256);

      // Horizontal anamorphic streak
      const streak = ctx.createLinearGradient(0, 128, 256, 128);
      streak.addColorStop(0.0, 'rgba(255, 220, 180, 0.0)');
      streak.addColorStop(0.5, 'rgba(255, 235, 205, 0.55)');
      streak.addColorStop(1.0, 'rgba(255, 220, 180, 0.0)');
      ctx.fillStyle = streak;
      ctx.fillRect(0, 122, 256, 12);

      return new THREE.CanvasTexture(c);
    }

    const flareMat = new THREE.SpriteMaterial({
      map: createFlareTexture(),
      transparent: true,
      blending: THREE.AdditiveBlending,
      depthWrite: false,
      opacity: 0.9
    });
    const sunFlare = new THREE.Sprite(flareMat);
    sunFlare.scale.set(260, 260, 1);
    scene.add(sunFlare);

    const ghostMat = new THREE.SpriteMaterial({
      map: createFlareTexture(),
      transparent: true,
      blending: THREE.AdditiveBlending,
      depthWrite: false,
      opacity: 0.25,
      color: 0xf472b6
    });
    const flareGhost = new THREE.Sprite(ghostMat);
    flareGhost.scale.set(70, 70, 1);
    scene.add(flareGhost);

    // --- Lighting ---
    const hemiLight = new THREE.HemisphereLight(0xfda4af, 0x475569, 0.85);
    scene.add(hemiLight);

    const sunLight = new THREE.DirectionalLight(0xffedd5, 1.5);
    sunLight.castShadow = true;
    sunLight.shadow.mapSize.width = 2048;
    sunLight.shadow.mapSize.height = 2048;
    sunLight.shadow.camera.near = 10;
    sunLight.shadow.camera.far = 900;
    const dShadow = 140;
    sunLight.shadow.camera.left = -dShadow;
    sunLight.shadow.camera.right = dShadow;
    sunLight.shadow.camera.top = dShadow;
    sunLight.shadow.camera.bottom = -dShadow;
    sunLight.shadow.bias = -0.0005;
    scene.add(sunLight);
    scene.add(sunLight.target);

    // Soft sky clouds
    const cloudGroup = new THREE.Group();
    const cloudMat = new THREE.MeshStandardMaterial({ color: 0xffe4e6, roughness: 0.95, metalness: 0.0 });
    for (let i = 0; i < 24; i++) {
      const c = new THREE.Group();
      const puffs = 3 + (i % 3);
      for (let p = 0; p < puffs; p++) {
        const geo = new THREE.IcosahedronGeometry(14 + p * 5, 1);
        const mesh = new THREE.Mesh(geo, cloudMat);
        mesh.position.set((p - 1) * 14, (p % 2) * 3, Math.sin(p + i) * 6);
        mesh.scale.set(1.5, 0.65, 1.1);
        c.add(mesh);
      }
      c.position.set(
        (Math.sin(i * 73.1) * 0.5) * 900,
        195 + (i % 5) * 28,
        -650 + i * 52
      );
      cloudGroup.add(c);
    }
    scene.add(cloudGroup);

    // --- Procedural Noise & Mountain Terrain ---
    function hash2(x, z) {
      const s = Math.sin(x * 127.1 + z * 311.7) * 43758.5453123;
      return s - Math.floor(s);
    }

    function valueNoise(x, z) {
      const ix = Math.floor(x);
      const iz = Math.floor(z);
      const fx = x - ix;
      const fz = z - iz;
      const ux = fx * fx * (3 - 2 * fx);
      const uz = fz * fz * (3 - 2 * fz);

      const a = hash2(ix, iz);
      const b = hash2(ix + 1, iz);
      const c = hash2(ix, iz + 1);
      const d = hash2(ix + 1, iz + 1);

      return a + (b - a) * ux + (c - a) * uz + (a - b - c + d) * ux * uz;
    }

    function fbm(x, z, octaves = 4) {
      let val = 0;
      let amp = 0.5;
      let freq = 1;
      for (let i = 0; i < octaves; i++) {
        val += amp * valueNoise(x * freq, z * freq);
        freq *= 2.02;
        amp *= 0.5;
      }
      return val;
    }

    const Z_TOP = -600;
    const Z_BOTTOM = 500;
    const TERRAIN_W = 900;
    const TERRAIN_L = 1260;

    function runCenterX(z) {
      return Math.sin(z * 0.0085) * 75 + Math.cos(z * 0.0035) * 35;
    }

    function getTerrainHeight(x, z) {
      const t = THREE.MathUtils.clamp((z - Z_TOP) / (Z_BOTTOM - Z_TOP), 0, 1.25);
      const baseSlope = (1 - t) * 240;

      const cx = runCenterX(z);
      const distRun = Math.abs(x - cx);
      const runFactor = THREE.MathUtils.smoothstep(distRun, 14, 75);

      const ridgeNoise = (fbm(x * 0.0065, z * 0.0065, 4) - 0.45) * 115;
      const microNoise = (fbm(x * 0.03, z * 0.03, 2) - 0.5) * 6;
      const sideWalls = Math.pow(THREE.MathUtils.clamp(distRun / 160, 0, 1.6), 1.5) * 55 * (1 - t * 0.6);
      const villageFlat = THREE.MathUtils.smoothstep(z, 380, 520);

      let h = baseSlope + ridgeNoise * (0.28 + 0.72 * runFactor) + microNoise * (0.35 + 0.65 * runFactor) + sideWalls;
      h = THREE.MathUtils.lerp(h, 4 + microNoise * 0.2, villageFlat);
      return h;
    }

    const segX = 180;
    const segZ = 240;
    const terrainGeo = new THREE.PlaneGeometry(TERRAIN_W, TERRAIN_L, segX, segZ);
    terrainGeo.rotateX(-Math.PI / 2);

    const posAttr = terrainGeo.attributes.position;
    const colors = new Float32Array(posAttr.count * 3);
    const cSnow = new THREE.Color(0xffffff);
    const cShade = new THREE.Color(0xe2e8f0);
    const cRock = new THREE.Color(0x64748b);
    const tmpCol = new THREE.Color();

    for (let i = 0; i < posAttr.count; i++) {
      const vx = posAttr.getX(i);
      const vz = posAttr.getZ(i) - 40;
      const vy = getTerrainHeight(vx, vz);
      posAttr.setXYZ(i, vx, vy, vz);

      const hx = getTerrainHeight(vx + 2, vz);
      const hz = getTerrainHeight(vx, vz + 2);
      const slope = Math.hypot(hx - vy, hz - vy) * 0.5;

      if (slope > 1.35 && vy > 25) {
        tmpCol.copy(cRock);
      } else {
        tmpCol.copy(cSnow).lerp(cShade, THREE.MathUtils.clamp(slope * 0.35, 0, 0.45));
      }
      colors[i * 3] = tmpCol.r;
      colors[i * 3 + 1] = tmpCol.g;
      colors[i * 3 + 2] = tmpCol.b;
    }

    terrainGeo.setAttribute('color', new THREE.BufferAttribute(colors, 3));
    terrainGeo.computeVertexNormals();

    const terrainMat = new THREE.MeshStandardMaterial({
      vertexColors: true,
      roughness: 0.85,
      metalness: 0.05
    });
    const terrainMesh = new THREE.Mesh(terrainGeo, terrainMat);
    terrainMesh.receiveShadow = true;
    scene.add(terrainMesh);

    // --- Light Valley Fog Layer ---
    const valleyFogGroup = new THREE.Group();
    const valleyFogLayers = [];
    for (let i = 0; i < 6; i++) {
      const fogMat = new THREE.MeshBasicMaterial({
        color: 0xffcdd2,
        transparent: true,
        opacity: 0.14 - i * 0.015,
        depthWrite: false
      });
      const plane = new THREE.Mesh(new THREE.PlaneGeometry(1100, 950), fogMat);
      plane.rotation.x = -Math.PI / 2;
      plane.position.set(0, 12 + i * 11, 210 + i * 25);
      valleyFogGroup.add(plane);
      valleyFogLayers.push(fogMat);
    }
    scene.add(valleyFogGroup);

    // --- Rocks & Pine Trees ---
    const rockGeo = new THREE.DodecahedronGeometry(1, 1);
    const rockMat = new THREE.MeshStandardMaterial({ color: 0x57606f, roughness: 0.9 });
    const rocks = new THREE.InstancedMesh(rockGeo, rockMat, 140);
    rocks.castShadow = true;
    rocks.receiveShadow = true;

    const trunkGeo = new THREE.CylinderGeometry(0.25, 0.45, 2.2, 6);
    const trunkMat = new THREE.MeshStandardMaterial({ color: 0x5c4033, roughness: 0.95 });
    const foliageGeo = new THREE.ConeGeometry(2.2, 6.5, 7);
    const foliageMat = new THREE.MeshStandardMaterial({ color: 0x1b4332, roughness: 0.85 });

    const TREE_COUNT = 260;
    const trunks = new THREE.InstancedMesh(trunkGeo, trunkMat, TREE_COUNT);
    const foliages = new THREE.InstancedMesh(foliageGeo, foliageMat, TREE_COUNT);
    trunks.castShadow = true;
    foliages.castShadow = true;
    foliages.receiveShadow = true;

    const dummy = new THREE.Object3D();

    let rockIdx = 0;
    for (let i = 0; i < 220 && rockIdx < 140; i++) {
      const rx = ((hash2(i, 11) - 0.5) * 620);
      const rz = Z_TOP + 60 + hash2(i, 29) * 1020;
      const distRun = Math.abs(rx - runCenterX(rz));
      if (distRun < 9) continue;
      const ry = getTerrainHeight(rx, rz);
      const scale = 1.5 + hash2(i, 47) * 5.5;
      dummy.position.set(rx, ry + scale * 0.35, rz);
      dummy.rotation.set(hash2(i, 3) * 2, hash2(i, 7) * 6, hash2(i, 13) * 2);
      dummy.scale.set(scale * 1.2, scale * 0.85, scale);
      dummy.updateMatrix();
      rocks.setMatrixAt(rockIdx++, dummy.matrix);
    }
    rocks.count = rockIdx;
    scene.add(rocks);

    let treeIdx = 0;
    for (let i = 0; i < 420 && treeIdx < TREE_COUNT; i++) {
      const tx = (hash2(i, 81) - 0.5) * 680;
      const tz = Z_TOP + 120 + hash2(i, 97) * 980;
      const distRun = Math.abs(tx - runCenterX(tz));
      if (distRun < 14 || tz > 410) continue;
      const ty = getTerrainHeight(tx, tz);
      const s = 0.8 + hash2(i, 53) * 1.1;

      dummy.position.set(tx, ty + 1.0 * s, tz);
      dummy.rotation.set(0, hash2(i, 19) * Math.PI * 2, 0);
      dummy.scale.set(s, s, s);
      dummy.updateMatrix();
      trunks.setMatrixAt(treeIdx, dummy.matrix);

      dummy.position.set(tx, ty + 4.2 * s, tz);
      dummy.updateMatrix();
      foliages.setMatrixAt(treeIdx, dummy.matrix);
      treeIdx++;
    }
    trunks.count = treeIdx;
    foliages.count = treeIdx;
    scene.add(trunks, foliages);

    // --- Small Village at the Bottom ---
    const villageGroup = new THREE.Group();
    const wallMat = new THREE.MeshStandardMaterial({ color: 0xf1f5f9, roughness: 0.8 });
    const woodMat = new THREE.MeshStandardMaterial({ color: 0x78350f, roughness: 0.85 });
    const roofMat = new THREE.MeshStandardMaterial({ color: 0x991b1b, roughness: 0.75 });
    const windowMat = new THREE.MeshStandardMaterial({ color: 0xfbbf24, emissive: 0xd97706, emissiveIntensity: 0.65 });

    const cabinCoords = [
      [-36, 445, 0.2],
      [18, 455, -0.3],
      [-12, 485, 0.1],
      [44, 478, -0.15],
      [6, 512, 0.05]
    ];

    cabinCoords.forEach(([cx, cz, rot]) => {
      const cabin = new THREE.Group();
      const cy = getTerrainHeight(cx, cz);

      const base = new THREE.Mesh(new THREE.BoxGeometry(11, 6, 9), wallMat);
      base.position.y = 3;
      base.castShadow = true;
      base.receiveShadow = true;
      cabin.add(base);

      const trim = new THREE.Mesh(new THREE.BoxGeometry(11.3, 0.5, 9.3), woodMat);
      trim.position.y = 5.8;
      cabin.add(trim);

      const roof = new THREE.Mesh(new THREE.ConeGeometry(8.2, 5.2, 4), roofMat);
      roof.position.y = 8.5;
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      cabin.add(roof);

      const win = new THREE.Mesh(new THREE.BoxGeometry(2.2, 1.8, 0.2), windowMat);
      win.position.set(0, 3.2, 4.55);
      cabin.add(win);

      cabin.position.set(cx, cy - 0.3, cz);
      cabin.rotation.y = rot;
      villageGroup.add(cabin);
    });
    scene.add(villageGroup);

    // --- Invisible Shadow-Casting Skier Proxy & Ground Contact Shadow ---
    const skierProxy = new THREE.Group();
    const shadowOnlyMat = new THREE.MeshBasicMaterial({ colorWrite: false, depthWrite: false });

    const torso = new THREE.Mesh(new THREE.CapsuleGeometry(0.26, 0.75, 4, 8), shadowOnlyMat);
    torso.position.y = 1.15;
    torso.castShadow = true;
    skierProxy.add(torso);

    const head = new THREE.Mesh(new THREE.SphereGeometry(0.2, 8, 8), shadowOnlyMat);
    head.position.y = 1.78;
    head.castShadow = true;
    skierProxy.add(head);

    const leftLeg = new THREE.Mesh(new THREE.CylinderGeometry(0.09, 0.08, 0.85, 6), shadowOnlyMat);
    leftLeg.position.set(-0.16, 0.45, 0);
    leftLeg.castShadow = true;
    skierProxy.add(leftLeg);

    const rightLeg = new THREE.Mesh(new THREE.CylinderGeometry(0.09, 0.08, 0.85, 6), shadowOnlyMat);
    rightLeg.position.set(0.16, 0.45, 0);
    rightLeg.castShadow = true;
    skierProxy.add(rightLeg);

    const leftPole = new THREE.Mesh(new THREE.CylinderGeometry(0.02, 0.02, 1.15, 5), shadowOnlyMat);
    leftPole.position.set(-0.42, 0.75, -0.15);
    leftPole.rotation.x = 0.35;
    leftPole.castShadow = true;
    skierProxy.add(leftPole);

    const rightPole = new THREE.Mesh(new THREE.CylinderGeometry(0.02, 0.02, 1.15, 5), shadowOnlyMat);
    rightPole.position.set(0.42, 0.75, -0.15);
    rightPole.rotation.x = 0.35;
    rightPole.castShadow = true;
    skierProxy.add(rightPole);

    scene.add(skierProxy);

    // --- First-Person Red Skis Attached to Camera ---
    const skisGroup = new THREE.Group();
    const skiMat = new THREE.MeshStandardMaterial({ color: 0xdc2626, roughness: 0.35, metalness: 0.15 });
    const bindingMat = new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.6 });

    function makeSki(offsetX) {
      const ski = new THREE.Group();
      const plank = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.04, 2.35), skiMat);
      plank.position.set(0, 0, -0.2);
      ski.add(plank);

      const tip = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.04, 0.35), skiMat);
      tip.position.set(0, 0.06, -1.48);
      tip.rotation.x = -0.35;
      ski.add(tip);

      const binding = new THREE.Mesh(new THREE.BoxGeometry(0.21, 0.09, 0.36), bindingMat);
      binding.position.set(0, 0.05, 0.05);
      ski.add(binding);

      ski.position.set(offsetX, -1.25, -1.25);
      return ski;
    }

    const leftSki = makeSki(-0.24);
    const rightSki = makeSki(0.24);
    skisGroup.add(leftSki, rightSki);
    camera.add(skisGroup);

    // --- Carved Snow Lines (Trails) ---
    const MAX_TRAIL_SEGMENTS = 700;
    const trailGeo = new THREE.BufferGeometry();
    const trailPositions = new Float32Array(MAX_TRAIL_SEGMENTS * 2 * 3);
    trailGeo.setAttribute('position', new THREE.BufferAttribute(trailPositions, 3));
    const trailMat = new THREE.LineBasicMaterial({ color: 0xfff1f2, transparent: true, opacity: 0.85 });
    const trailLines = new THREE.LineSegments(trailGeo, trailMat);
    trailLines.frustumCulled = false;
    scene.add(trailLines);

    let trailCursor = 0;
    let prevLeftPt = null;
    let prevRightPt = null;

    function addTrailSegment(p1, p2) {
      if (!p1 || !p2) return;
      const i = trailCursor * 6;
      trailPositions[i] = p1.x;
      trailPositions[i + 1] = p1.y;
      trailPositions[i + 2] = p1.z;
      trailPositions[i + 3] = p2.x;
      trailPositions[i + 4] = p2.y;
      trailPositions[i + 5] = p2.z;
      trailCursor = (trailCursor + 1) % MAX_TRAIL_SEGMENTS;
      trailGeo.attributes.position.needsUpdate = true;
    }

    // --- Snow Spray Particles on Hard Turns ---
    const SPRAY_COUNT = 160;
    const sprayGeo = new THREE.BufferGeometry();
    const sprayPos = new Float32Array(SPRAY_COUNT * 3);
    const sprayVel = new Float32Array(SPRAY_COUNT * 3);
    const sprayLife = new Float32Array(SPRAY_COUNT);
    sprayGeo.setAttribute('position', new THREE.BufferAttribute(sprayPos, 3));
    const sprayMat = new THREE.PointsMaterial({ color: 0xffe4e6, size: 0.45, transparent: true, opacity: 0.9 });
    const sprayPoints = new THREE.Points(sprayGeo, sprayMat);
    sprayPoints.frustumCulled = false;
    scene.add(sprayPoints);

    let sprayCursor = 0;
    function spawnSnowSpray(origin, turnDir, intensity) {
      const count = Math.min(8, Math.ceil(intensity * 6));
      for (let k = 0; k < count; k++) {
        const idx = sprayCursor;
        sprayCursor = (sprayCursor + 1) % SPRAY_COUNT;
        sprayPos[idx * 3] = origin.x + (Math.random() - 0.5) * 0.6;
        sprayPos[idx * 3 + 1] = origin.y + 0.15;
        sprayPos[idx * 3 + 2] = origin.z + (Math.random() - 0.5) * 0.6;

        sprayVel[idx * 3] = -turnDir * (2 + Math.random() * 5) + (Math.random() - 0.5) * 2;
        sprayVel[idx * 3 + 1] = 1.8 + Math.random() * 3.5;
        sprayVel[idx * 3 + 2] = (Math.random() - 0.5) * 3;
        sprayLife[idx] = 0.35 + Math.random() * 0.25;
      }
    }

    // --- Time of Day Lighting Presets (0: Morning, 1: Noon, 2: Sunset) ---
    const todPresets = [
      {
        // Morning
        skyTop: new THREE.Color(0x38bdf8),
        skyMid: new THREE.Color(0xbae6fd),
        skyHorizon: new THREE.Color(0xfef3c7),
        fogColor: new THREE.Color(0xe0f2fe),
        fogDensity: 0.0015,
        sunColor: new THREE.Color(0xfef9c3),
        sunIntensity: 1.25,
        hemiSky: new THREE.Color(0xe0f2fe),
        hemiGround: new THREE.Color(0x64748b),
        hemiIntensity: 0.9,
        snowTint: new THREE.Color(0xf8fafc),
        cloudTint: new THREE.Color(0xffffff),
        valleyFog: new THREE.Color(0xe0f2fe),
        sunOffset: new THREE.Vector3(-220, 95, 190),
        flareOpacity: 0.45
      },
      {
        // Noon
        skyTop: new THREE.Color(0x0284c7),
        skyMid: new THREE.Color(0x7dd3fc),
        skyHorizon: new THREE.Color(0xe0f2fe),
        fogColor: new THREE.Color(0xbae6fd),
        fogDensity: 0.0011,
        sunColor: new THREE.Color(0xffffff),
        sunIntensity: 1.4,
        hemiSky: new THREE.Color(0xdbeafe),
        hemiGround: new THREE.Color(0x64748b),
        hemiIntensity: 1.0,
        snowTint: new THREE.Color(0xffffff),
        cloudTint: new THREE.Color(0xffffff),
        valleyFog: new THREE.Color(0xdbeafe),
        sunOffset: new THREE.Vector3(60, 290, 90),
        flareOpacity: 0.25
      },
      {
        // Sunset (Pink & Orange snow/sky, long shadows, camera sun flare)
        skyTop: new THREE.Color(0x4c1d95),
        skyMid: new THREE.Color(0xf43f5e),
        skyHorizon: new THREE.Color(0xfb923c),
        fogColor: new THREE.Color(0xfda4af),
        fogDensity: 0.0017,
        sunColor: new THREE.Color(0xff9e5e),
        sunIntensity: 1.65,
        hemiSky: new THREE.Color(0xf472b6),
        hemiGround: new THREE.Color(0x4c1d95),
        hemiIntensity: 0.85,
        snowTint: new THREE.Color(0xffcbd8),
        cloudTint: new THREE.Color(0xfda4af),
        valleyFog: new THREE.Color(0xfecdd3),
        sunOffset: new THREE.Vector3(195, 42, 310),
        flareOpacity: 0.95
      }
    ];

    let currentSunOffset = todPresets[2].sunOffset.clone();
    const todSlider = document.getElementById('todSlider');
    const todLabel = document.getElementById('todLabel');

    function applyTimeOfDay(val) {
      const idx = val < 1 ? 0 : 1;
      const t = val < 1 ? val : val - 1;
      const a = todPresets[idx];
      const b = todPresets[idx + 1];

      skyUniforms.topColor.value.copy(a.skyTop).lerp(b.skyTop, t);
      skyUniforms.midColor.value.copy(a.skyMid).lerp(b.skyMid, t);
      skyUniforms.horizonColor.value.copy(a.skyHorizon).lerp(b.skyHorizon, t);
      skyUniforms.sunColor.value.copy(a.sunColor).lerp(b.sunColor, t);

      scene.fog.color.copy(a.fogColor).lerp(b.fogColor, t);
      scene.fog.density = THREE.MathUtils.lerp(a.fogDensity, b.fogDensity, t);

      sunLight.color.copy(a.sunColor).lerp(b.sunColor, t);
      sunLight.intensity = THREE.MathUtils.lerp(a.sunIntensity, b.sunIntensity, t);

      hemiLight.color.copy(a.hemiSky).lerp(b.hemiSky, t);
      hemiLight.groundColor.copy(a.hemiGround).lerp(b.hemiGround, t);
      hemiLight.intensity = THREE.MathUtils.lerp(a.hemiIntensity, b.hemiIntensity, t);

      terrainMat.color.copy(a.snowTint).lerp(b.snowTint, t);
      cloudMat.color.copy(a.cloudTint).lerp(b.cloudTint, t);
      trailMat.color.copy(a.snowTint).lerp(b.snowTint, t);
      sprayMat.color.copy(a.snowTint).lerp(b.snowTint, t);

      valleyFogLayers.forEach((m) => m.color.copy(a.valleyFog).lerp(b.valleyFog, t));

      currentSunOffset.copy(a.sunOffset).lerp(b.sunOffset, t);
      skyUniforms.sunDir.value.copy(currentSunOffset).normalize();
      flareMat.opacity = THREE.MathUtils.lerp(a.flareOpacity, b.flareOpacity, t);
      ghostMat.opacity = flareMat.opacity * 0.3;

      if (val < 0.4) todLabel.textContent = 'Morning';
      else if (val < 1.4) todLabel.textContent = 'Noon';
      else todLabel.textContent = 'Sunset';
    }

    todSlider.addEventListener('input', (e) => {
      applyTimeOfDay(parseFloat(e.target.value));
    });

    // Start the game at sunset
    applyTimeOfDay(2);

    // --- Player & Physics State ---
    const keys = {};
    window.addEventListener('keydown', (e) => {
      keys[e.code] = true;
      if (e.code === 'KeyR') resetRun();
    });
    window.addEventListener('keyup', (e) => {
      keys[e.code] = false;
    });

    const state = {
      x: runCenterX(Z_TOP + 35),
      z: Z_TOP + 35,
      heading: 0,
      speed: 8,
      elapsed: 0
    };

    function resetRun() {
      state.x = runCenterX(Z_TOP + 35);
      state.z = Z_TOP + 35;
      state.heading = 0;
      state.speed = 8;
      state.elapsed = 0;
      prevLeftPt = null;
      prevRightPt = null;
      trailCursor = 0;
      trailPositions.fill(0);
      trailGeo.attributes.position.needsUpdate = true;
    }

    const speedHud = document.getElementById('speedHud');
    const timeHud = document.getElementById('timeHud');

    let lastTime = performance.now();

    function animate(now) {
      requestAnimationFrame(animate);
      const dt = Math.min((now - lastTime) / 1000, 0.05);
      lastTime = now;

      if (state.z < Z_BOTTOM - 20) {
        state.elapsed += dt;
      }

      const turnLeft = keys['ArrowLeft'] || keys['KeyA'];
      const turnRight = keys['ArrowRight'] || keys['KeyD'];
      const faster = keys['KeyW'];
      const brake = keys['KeyS'];

      const turnInput = (turnLeft ? 1 : 0) - (turnRight ? 1 : 0);
      const turnRate = 1.85;
      state.heading += turnInput * turnRate * dt;
      state.heading = THREE.MathUtils.clamp(state.heading, -1.15, 1.15);

      // Compute terrain slope along heading
      const hHere = getTerrainHeight(state.x, state.z);
      const lookDist = 3.0;
      const dirX = Math.sin(state.heading);
      const dirZ = Math.cos(state.heading);
      const hAhead = getTerrainHeight(state.x + dirX * lookDist, state.z + dirZ * lookDist);
      const slopeFactor = (hHere - hAhead) / lookDist;

      const gravityAccel = slopeFactor * 26;
      const drag = 0.42 * state.speed;
      let accel = gravityAccel - drag;

      if (faster) accel += 11;
      if (brake) accel -= 18;
      if (Math.abs(turnInput) > 0) accel -= Math.abs(turnInput) * 2.2 * (state.speed * 0.06);

      state.speed = THREE.MathUtils.clamp(state.speed + accel * dt, 1.5, 42);

      // Move player
      state.x += dirX * state.speed * dt;
      state.z += dirZ * state.speed * dt;
      state.x = THREE.MathUtils.clamp(state.x, -360, 360);
      state.z = THREE.MathUtils.clamp(state.z, Z_TOP + 10, Z_BOTTOM + 30);

      const groundY = getTerrainHeight(state.x, state.z);
      const eyeHeight = 1.85;
      camera.position.set(state.x, groundY + eyeHeight, state.z);
      camera.rotation.order = 'YXZ';
      camera.rotation.y = -state.heading;
      camera.rotation.x = THREE.MathUtils.clamp(-slopeFactor * 0.45 - (faster ? 0.05 : 0), -0.45, 0.35);
      camera.rotation.z = turnInput * 0.08;

      // Update skier shadow caster proxy on the snow
      skierProxy.position.set(state.x, groundY, state.z);
      skierProxy.rotation.y = state.heading;
      skierProxy.rotation.z = -turnInput * 0.22;
      skierProxy.rotation.x = faster ? 0.32 : 0.12;

      // Keep directional shadow frustum centered on player for crisp long shadows
      sunLight.position.copy(camera.position).add(currentSunOffset);
      sunLight.target.position.set(state.x, groundY, state.z);
      sunLight.target.updateMatrixWorld();

      // Update sky dome & camera sun flare position
      skyDome.position.copy(camera.position);
      const sunDirNorm = currentSunOffset.clone().normalize();
      sunFlare.position.copy(camera.position).addScaledVector(sunDirNorm, 900);
      flareGhost.position.copy(camera.position).addScaledVector(sunDirNorm, 450);

      // Modulate flare intensity based on camera look alignment with sun
      const camForward = new THREE.Vector3(0, 0, -1).applyQuaternion(camera.quaternion);
      const facingSun = THREE.MathUtils.clamp(camForward.dot(sunDirNorm), 0, 1);
      const baseFlare = parseFloat(todSlider.value) >= 1.4 ? 0.95 : 0.35;
      flareMat.opacity = baseFlare * (0.35 + 0.85 * Math.pow(facingSun, 2));
      ghostMat.opacity = flareMat.opacity * 0.32;

      // Ski visual tilt & carving trails
      leftSki.rotation.z = turnInput * 0.25;
      rightSki.rotation.z = turnInput * 0.25;

      const rightX = Math.cos(state.heading);
      const rightZ = -Math.sin(state.heading);

      const lx = state.x - rightX * 0.24 + dirX * 0.6;
      const lz = state.z - rightZ * 0.24 + dirZ * 0.6;
      const rx = state.x + rightX * 0.24 + dirX * 0.6;
      const rz = state.z + rightZ * 0.24 + dirZ * 0.6;

      const curLeftPt = new THREE.Vector3(lx, getTerrainHeight(lx, lz) + 0.08, lz);
      const curRightPt = new THREE.Vector3(rx, getTerrainHeight(rx, rz) + 0.08, rz);

      addTrailSegment(prevLeftPt, curLeftPt);
      addTrailSegment(prevRightPt, curRightPt);
      prevLeftPt = curLeftPt;
      prevRightPt = curRightPt;

      // Snow spray on hard turns at speed
      if (Math.abs(turnInput) > 0 && state.speed > 9) {
        spawnSnowSpray(
          new THREE.Vector3(state.x + dirX * 0.5, groundY, state.z + dirZ * 0.5),
          turnInput,
          state.speed / 28
        );
      }

      // Update spray particles
      for (let i = 0; i < SPRAY_COUNT; i++) {
        if (sprayLife[i] > 0) {
          sprayLife[i] -= dt;
          sprayPos[i * 3] += sprayVel[i * 3] * dt;
          sprayPos[i * 3 + 1] += sprayVel[i * 3 + 1] * dt;
          sprayPos[i * 3 + 2] += sprayVel[i * 3 + 2] * dt;
          sprayVel[i * 3 + 1] -= 9.8 * dt;
        } else {
          sprayPos[i * 3 + 1] = -999;
        }
      }
      sprayGeo.attributes.position.needsUpdate = true;

      // Drift clouds gently
      cloudGroup.children.forEach((c, idx) => {
        c.position.x += Math.sin(now * 0.0001 + idx) * 2.5 * dt;
      });

      // Update HUD
      const kmh = Math.round(state.speed * 3.6);
      speedHud.textContent = `Speed: ${kmh} km/h`;
      timeHud.textContent = `Time: ${state.elapsed.toFixed(1)}s`;

      renderer.render(scene, camera);
    }

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    requestAnimationFrame(animate);
  </script>
</body>
</html>