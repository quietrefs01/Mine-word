# Mine-word
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Mine World APK Extreme</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/0.160.0/three.min.js"></script>
    <style>
        body { margin: 0; overflow: hidden; background: #000; touch-action: none; font-family: sans-serif; }
        #ui { position: absolute; top: 15px; left: 15px; z-index: 100; pointer-events: none; }
        .heart { width: 18px; height: 18px; background: #ff0044; display: inline-block; clip-path: polygon(50% 15%, 80% 0%, 100% 30%, 50% 90%, 0% 30%, 20% 0%); }
        
        #hotbar { 
            position: absolute; bottom: 15px; left: 50%; transform: translateX(-50%); 
            display: flex; gap: 5px; background: rgba(0,0,0,0.85); padding: 8px; border: 2px solid #00ffff; border-radius: 8px;
        }
        .slot { width: 40px; height: 40px; background: #111; color: white; display: flex; flex-direction: column; align-items: center; justify-content: center; font-size: 10px; border: 1px solid #333; }

        /* Controles APK Avançados */
        #joy-zone { position: absolute; bottom: 40px; left: 40px; width: 120px; height: 120px; background: rgba(255,255,255,0.1); border-radius: 50%; border: 2px solid rgba(0,255,255,0.3); }
        #stick { position: absolute; top: 40px; left: 40px; width: 40px; height: 40px; background: #00ffff; border-radius: 50%; opacity: 0.6; }
        
        .action-btns { position: absolute; bottom: 40px; right: 30px; display: flex; flex-direction: column; gap: 20px; pointer-events: auto; }
        .btn { width: 85px; height: 85px; border-radius: 50%; border: 4px solid #00ffff; color: white; background: rgba(0,255,255,0.2); font-weight: bold; font-size: 16px; }
        
        #crosshair { position: absolute; top: 50%; left: 50%; width: 10px; height: 10px; border: 2px solid #fff; border-radius: 50%; transform: translate(-50%, -50%); opacity: 0.5; }
        #loader { position: fixed; inset: 0; background: #000; color: #00ffff; display: flex; flex-direction: column; align-items: center; justify-content: center; z-index: 2000; }
    </style>
</head>
<body>

    <div id="loader">
        <h1 style="letter-spacing: 8px;">MINE WORLD</h1>
        <div style="width: 200px; height: 6px; background: #222; border-radius: 3px; overflow: hidden; margin: 15px;">
            <div id="fill" style="width: 0%; height: 100%; background: #00ffff; transition: width 0.3s;"></div>
        </div>
        <p id="load-text">GERANDO CAMADAS PROFUNDAS...</p>
    </div>

    <div id="ui"><div class="heart"></div><div class="heart"></div><div class="heart"></div></div>
    <div id="crosshair"></div>
    
    <div id="hotbar">
        <div class="slot">🌿<br><span id="c-grass">0</span></div>
        <div class="slot">🪨<br><span id="c-stone">0</span></div>
        <div class="slot">🪵<br><span id="c-wood">0</span></div>
        <div class="slot">🟫<br><span id="c-dirt">0</span></div>
    </div>

    <div id="joy-zone"><div id="stick"></div></div>
    <div class="action-btns">
        <button class="btn" id="btn-action">AÇÃO</button>
        <button class="btn" id="btn-jump">PULO</button>
    </div>

<script>
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);
const renderer = new THREE.WebGLRenderer({ antialias: false }); // Desativado para performance APK
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

const mats = {
    grass: new THREE.MeshStandardMaterial({ color: 0x348C31 }),
    dirt: new THREE.MeshStandardMaterial({ color: 0x6B4423 }),
    stone: new THREE.MeshStandardMaterial({ color: 0x777777 }),
    wood: new THREE.MeshStandardMaterial({ color: 0x4D2D18 }),
    leaf: new THREE.MeshStandardMaterial({ color: 0x225522, transparent: true, opacity: 0.8 }),
    water: new THREE.MeshStandardMaterial({ color: 0x00aaff, transparent: true, opacity: 0.6 }),
    cow: new THREE.MeshStandardMaterial({ color: 0xffffff })
};

let world = {}, cows = [], inv = { grass: 0, stone: 0, wood: 0, dirt: 0 };
let isLoaded = false, velY = 0, worldW = 32;

async function init() {
    scene.background = new THREE.Color(0x87CEEB);
    scene.add(new THREE.AmbientLight(0xffffff, 0.8));
    const sun = new THREE.DirectionalLight(0xffffff, 1);
    sun.position.set(10, 40, 10);
    scene.add(sun);

    // Gerando Mapa Largo e Profundo (Consertado)
    for(let x = -worldW; x <= worldW; x++) {
        for(let z = -worldW; z <= worldW; z++) {
            let h = Math.floor(Math.sin(x*0.2)*1.5 + Math.cos(z*0.2)*1.5);
            
            if(h < -1) {
                spawn(x, -1, z, mats.water, "water", false);
            } else {
                spawn(x, h, z, mats.grass, "grass", true);
                // Mapa engrossado para baixo (10 camadas)
                for(let d = 1; d <= 3; d++) spawn(x, h-d, z, mats.dirt, "dirt", true);
                for(let s = 4; s <= 10; s++) spawn(x, h-s, z, mats.stone, "stone", true);

                if(Math.random() < 0.02) {
                    for(let i=1; i<=3; i++) spawn(x, h+i, z, mats.wood, "wood", true);
                    for(let lx=-1; lx<=1; lx++) 
                        for(let lz=-1; lz<=1; lz++) spawn(x+lx, h+4, z+lz, mats.leaf, "leaf", true);
                }
                if(Math.random() < 0.007) spawnCow(x, h+1, z);
            }
        }
        if(x % 4 === 0) {
            let prog = ((x + worldW) / (worldW*2) * 100);
            document.getElementById('fill').style.width = prog + "%";
            await new Promise(r => setTimeout(r, 1));
        }
    }
    document.getElementById('loader').style.display = 'none';
    camera.position.set(0, 10, 0);
    isLoaded = true;
}

function spawn(x, y, z, mat, type, solid) {
    const m = new THREE.Mesh(new THREE.BoxGeometry(1, 1, 1), mat);
    m.position.set(x, y, z);
    m.userData = { type, solid };
    scene.add(m);
    if(solid) world[`${x},${y},${z}`] = m;
}

function spawnCow(x, y, z) {
    const g = new THREE.Group();
    const b = new THREE.Mesh(new THREE.BoxGeometry(0.7, 0.5, 1), mats.cow);
    const h = new THREE.Mesh(new THREE.BoxGeometry(0.3, 0.3, 0.3), mats.cow);
    h.position.set(0, 0.2, 0.5); g.add(b, h);
    g.position.set(x, y, z);
    g.userData = { vx: (Math.random()-0.5)*0.03, vz: (Math.random()-0.5)*0.03, t: 100 };
    scene.add(g); cows.push(g);
}

// --- SISTEMA MULTI-TOUCH REAL ---
let move = { f: 0, s: 0 }, look = { lon: 0, lat: 0 };
let touches = {};

window.addEventListener('touchstart', (e) => {
    for(let t of e.changedTouches) {
        if(t.clientX < window.innerWidth/2) touches.joy = t.identifier;
        else touches.cam = t.identifier;
        touches.lastX = t.clientX; touches.lastY = t.clientY;
    }
}, {passive: false});

window.addEventListener('touchmove', (e) => {
    for(let t of e.touches) {
        if(t.identifier === touches.joy) {
            let dx = t.clientX - 100, dy = t.clientY - (window.innerHeight - 100);
            move.s = Math.max(-1, Math.min(1, dx/40)); move.f = Math.max(-1, Math.min(1, -dy/40));
            document.getElementById('stick').style.transform = `translate(${move.s*25}px, ${-move.f*25}px)`;
        } else if(t.identifier === touches.cam) {
            look.lon -= (t.clientX - touches.lastX) * 0.3;
            look.lat = Math.max(-80, Math.min(80, look.lat - (t.clientY - touches.lastY) * 0.3));
            touches.lastX = t.clientX; touches.lastY = t.clientY;
        }
    }
}, {passive: false});

window.addEventListener('touchend', (e) => {
    for(let t of e.changedTouches) {
        if(t.identifier === touches.joy) { touches.joy = null; move = {f:0, s:0}; document.getElementById('stick').style.transform = 'none'; }
        if(t.identifier === touches.cam) touches.cam = null;
    }
});

document.getElementById('btn-action').addEventListener('touchstart', () => {
    const ray = new THREE.Raycaster();
    ray.setFromCamera({x: 0, y: 0}, camera);
    const hits = ray.intersectObjects(scene.children, true);
    if(hits.length > 0 && hits[0].distance < 4.5) {
        let o = hits[0].object;
        if(o.userData.solid) {
            inv[o.userData.type]++;
            scene.remove(o);
            delete world[`${Math.round(o.position.x)},${Math.round(o.position.y)},${Math.round(o.position.z)}`];
            updateUI();
        }
    }
});

document.getElementById('btn-jump').addEventListener('touchstart', () => {
    if(Math.abs(velY) < 0.05) velY = 0.22;
});

function animate() {
    requestAnimationFrame(animate);
    if(!isLoaded) return;

    let phi = THREE.MathUtils.degToRad(90 - look.lat);
    let theta = THREE.MathUtils.degToRad(look.lon);
    const dir = new THREE.Vector3().setFromSphericalCoords(1, phi, theta);
    camera.lookAt(camera.position.clone().add(dir));

    const fw = new THREE.Vector3(dir.x, 0, dir.z).normalize();
    const rt = new THREE.Vector3().crossVectors(camera.up, fw);
    
    // Movimento e Colisão
    let nx = camera.position.x + (fw.x * move.f - rt.x * move.s) * 0.15;
    let nz = camera.position.z + (fw.z * move.f - rt.z * move.s) * 0.15;
    if(!world[`${Math.round(nx)},${Math.round(camera.position.y)},${Math.round(camera.position.z)}`]) camera.position.x = nx;
    if(!world[`${Math.round(camera.position.x)},${Math.round(camera.position.y)},${Math.round(nz)}`]) camera.position.z = nz;

    velY -= 0.012; camera.position.y += velY;
    if(world[`${Math.round(camera.position.x)},${Math.round(camera.position.y-1.6)},${Math.round(camera.position.z)}`]) {
        camera.position.y -= velY; velY = 0;
    }

    cows.forEach(c => {
        c.userData.t--;
        if(c.userData.t < 0) { c.userData.vx *= -1; c.userData.vz = (Math.random()-0.5)*0.03; c.userData.t = 150; }
        c.position.x += c.userData.vx; c.position.z += c.userData.vz;
        if(Math.abs(c.position.x) > worldW || world[`${Math.round(c.position.x+c.userData.vx*3)},${Math.round(c.position.y)},${Math.round(c.position.z)}`]) c.userData.vx *= -1;
    });

    renderer.render(scene, camera);
}

function updateUI() {
    document.getElementById('c-grass').innerText = inv.grass;
    document.getElementById('c-stone').innerText = inv.stone;
    document.getElementById('c-wood').innerText = inv.wood;
    document.getElementById('c-dirt').innerText = inv.dirt;
}

init();
animate();
</script>
</body>
</html>
