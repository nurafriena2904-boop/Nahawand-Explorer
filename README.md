
<!DOCTYPE html>
<html lang="ms">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NAHAWAND EXPLORER</title>
    <link rel="stylesheet" href="style.css">

    <script type="importmap">
    {
        "imports": {
            "three": "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js"
        }
    }
    </script>
</head>
<body>

<div id="game-container">
    <div id="game-world"></div>

    <header class="topbar">
        <div class="logo">ن</div>
        <div>
            <h2>NAHAWAND EXPLORER</h2>
            <small>KOTA NAHAWAND · LIFE SIMULATOR</small>
        </div>
    </header>

    <section id="welcome-screen">
        <p class="subtitle">SELAMAT DATANG KE KOTA NAHAWAND</p>
        <h1>Bina Kehidupan,<br><span>Terokai Ilmu.</span></h1>
        <p>Mulakan kehidupan baharu dalam sebuah kota Islamik Parsi.</p>

        <label>Nama pemain</label>
        <input id="player-name" type="text" placeholder="Masukkan nama">

        <label>Pilih watak</label>
        <select id="player-gender">
            <option value="female">Perempuan - Tudung labuh</option>
            <option value="male">Lelaki - Songkok</option>
        </select>

        <button id="start-game">MASUK KE KOTA →</button>
    </section>

    <aside id="game-menu" hidden>
        <h3 id="display-name">Pemain</h3>
        <p>LOKASI KOTA</p>

        <button data-location="library">📚 Perpustakaan Ilmu</button>
        <button data-location="market">🏛️ Pasar Ilmu</button>
        <button data-location="tower">🎵 Menara Alunan</button>
        <button data-location="palace">👑 Istana Nahawand</button>
        <button data-location="gate">✨ Gerbang Terakhir</button>
    </aside>

    <footer id="game-hud" hidden>
        <span id="nearby-location">Terokai Kota Nahawand</span>
        <span>WASD: Bergerak | SHIFT: Lari | E: Interaksi</span>
        <button id="interact-button" disabled>INTERAKSI [E]</button>
    </footer>

    <section id="learning-modal" hidden>
        <div class="learning-card">
            <button id="close-learning">✕</button>

            <p>PERPUSTAKAAN ILMU</p>
            <h2>Tarannum Nahawand</h2>

            <nav>
                <button data-page="0">Sejarah</button>
                <button data-page="1">Sifat</button>
                <button data-page="2">Peranan</button>
            </nav>

            <div id="learning-content" dir="rtl"></div>

            <div class="page-navigation">
                <button id="previous-page">Sebelum</button>
                <span id="page-number">1 / 3</span>
                <button id="next-page">Seterusnya</button>
            </div>
        </div>
    </section>

    <section id="activity-modal" hidden>
        <div class="learning-card">
            <button id="close-activity">✕</button>
            <p>CHECKPOINT PEMBELAJARAN</p>
            <h2 id="activity-heading"></h2>
            <div id="activity-description"></div>
        </div>
    </section>
</div>

<script type="module" src="game.js"></script>

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: "Segoe UI", sans-serif;
    background: #101a24;
    color: #fff;
    overflow: hidden;
}

button, input, select {
    font: inherit;
}

button {
    cursor: pointer;
    border: none;
}

#game-container {
    position: relative;
    width: 100vw;
    height: 100vh;
    overflow: hidden;
    background: linear-gradient(#9bc9d0, #e8d8b5);
}

#game-world {
    position: absolute;
    inset: 0;
    z-index: 0;
}

#game-world canvas {
    display: block;
    width: 100%;
    height: 100%;
}

.topbar {
    position: absolute;
    z-index: 5;
    top: 22px;
    left: 25px;
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 12px 18px;
    border: 1px solid #ffffff55;
    border-radius: 15px;
    background: #172b35cc;
    backdrop-filter: blur(12px);
}

.logo {
    width: 43px;
    height: 43px;
    display: grid;
    place-items: center;
    border-radius: 12px;
    background: #d4b36a;
    color: #20343a;
    font-size: 27px;
    font-weight: bold;
}

.topbar h2 {
    font-size: 15px;
    letter-spacing: 2px;
}

.topbar small {
    color: #d6c69e;
    font-size: 9px;
    letter-spacing: 1.5px;
}

#welcome-screen {
    position: absolute;
    z-index: 10;
    top: 50%;
    left: 50%;
    width: min(440px, calc(100% - 35px));
    padding: 35px;
    transform: translate(-50%, -50%);
    border: 1px solid #e4d3a477;
    border-radius: 24px;
    background: #152b35ed;
    box-shadow: 0 25px 80px #0008;
    backdrop-filter: blur(15px);
}

.subtitle {
    color: #e4c77f;
    font-size: 11px;
    letter-spacing: 2px;
    margin-bottom: 14px;
}

#welcome-screen h1 {
    font-family: Georgia, serif;
    font-size: 38px;
    line-height: 1.15;
    margin-bottom: 15px;
}

#welcome-screen h1 span {
    color: #e6c77d;
}

#welcome-screen > p:not(.subtitle) {
    color: #c9d4d1;
    font-size: 13px;
    line-height: 1.6;
    margin-bottom: 24px;
}

#welcome-screen label {
    display: block;
    margin: 15px 0 7px;
    color: #e7d8b5;
    font-size: 12px;
}

#welcome-screen input,
#welcome-screen select {
    width: 100%;
    padding: 13px;
    border: 1px solid #ffffff30;
    border-radius: 9px;
    outline: none;
    background: #ffffff12;
    color: white;
}

#welcome-screen select option {
    color: #172b35;
}

#start-game {
    width: 100%;
    margin-top: 25px;
    padding: 15px;
    border-radius: 9px;
    background: #d8b96e;
    color: #26363a;
    font-weight: 800;
    letter-spacing: 1px;
    transition: .2s;
}

#start-game:hover {
    background: #f0d995;
    transform: translateY(-2px);
}

#game-menu {
    position: absolute;
    z-index: 5;
    top: 105px;
    left: 25px;
    width: 220px;
    padding: 18px;
    border: 1px solid #ffffff44;
    border-radius: 15px;
    background: #172b35dc;
    backdrop-filter: blur(12px);
}

#game-menu h3 {
    margin-bottom: 15px;
    color: #f0d995;
}

#game-menu p {
    margin-bottom: 10px;
    color: #b9c8c5;
    font-size: 10px;
    letter-spacing: 2px;
}

#game-menu button {
    display: block;
    width: 100%;
    margin: 7px 0;
    padding: 11px;
    border-radius: 8px;
    background: #ffffff12;
    color: white;
    text-align: left;
    transition: .2s;
}

#game-menu button:hover {
    background: #d8b96e;
    color: #172b35;
}

#game-hud {
    position: absolute;
    z-index: 5;
    right: 20px;
    bottom: 20px;
    left: 20px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    padding: 15px 20px;
    border: 1px solid #ffffff44;
    border-radius: 14px;
    background: #172b35df;
    backdrop-filter: blur(12px);
    font-size: 12px;
}

#nearby-location {
    color: #f0d995;
    font-weight: bold;
}

#interact-button {
    padding: 10px 15px;
    border-radius: 8px;
    background: #d8b96e;
    color: #172b35;
    font-weight: bold;
}

#interact-button:disabled {
    opacity: .45;
    cursor: not-allowed;
}

#learning-modal,
#activity-modal {
    position: absolute;
    z-index: 20;
    inset: 0;
    display: grid;
    place-items: center;
    padding: 20px;
    background: #07141dcc;
    backdrop-filter: blur(8px);
}

.learning-card {
    position: relative;
    width: min(650px, 100%);
    max-height: 85vh;
    overflow-y: auto;
    padding: 35px;
    border: 1px solid #d9bd7c77;
    border-radius: 20px;
    background: #f5edda;
    color: #25383a;
    box-shadow: 0 20px 70px #0008;
}

.learning-card > p {
    margin-bottom: 10px;
    color: #9b7940;
    font-size: 11px;
    font-weight: bold;
    letter-spacing: 2px;
}

.learning-card h2 {
    margin-bottom: 22px;
    color: #263d40;
    font-family: Georgia, serif;
    font-size: 28px;
}

#close-learning,
#close-activity {
    position: absolute;
    top: 15px;
    right: 17px;
    width: 32px;
    height: 32px;
    border-radius: 50%;
    background: #e5d8bd;
    color: #263d40;
    font-size: 17px;
}

.learning-card nav {
    display: flex;
    gap: 8px;
    margin-bottom: 20px;
}

.learning-card nav button,
.page-navigation button {
    padding: 10px 15px;
    border-radius: 8px;
    background: #d9c79f;
    color: #263d40;
    font-weight: bold;
}

.learning-card nav button:hover,
.page-navigation button:hover {
    background: #b99755;
    color: white;
}

#learning-content {
    min-height: 160px;
    padding: 22px;
    border-radius: 12px;
    background: #fffaf0;
    color: #293c3b;
    font-size: 19px;
    line-height: 2;
    text-align: right;
}

.page-navigation {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    margin-top: 20px;
    font-size: 12px;
}

#activity-description {
    padding: 20px;
    border-radius: 12px;
    background: #fffaf0;
    color: #293c3b;
    line-height: 1.8;
}

[hidden] {
    display: none !important;
}

@media (max-width: 600px) {
    .topbar {
        top: 12px;
        left: 12px;
    }

    #game-menu {
        top: 85px;
        left: 12px;
        width: 185px;
    }

    #game-hud {
        right: 10px;
        bottom: 10px;
        left: 10px;
        flex-wrap: wrap;
        font-size: 10px;
    }

    #welcome-screen {
        padding: 25px;
    }

    #welcome-screen h1 {
        font-size: 31px;
    }

    .learning-card {
        padding: 25px 18px;
    }
}

import * as THREE from "three";

/* =====================================
   NAHAWAND EXPLORER
   3D LIFE SIMULATOR
===================================== */

const world = document.getElementById("game-world");

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x9bcbd0);
scene.fog = new THREE.Fog(0x9bcbd0, 35, 110);

const camera = new THREE.PerspectiveCamera(
    60,
    window.innerWidth / window.innerHeight,
    0.1,
    300
);

const renderer = new THREE.WebGLRenderer({
    antialias: true
});

renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
renderer.outputColorSpace = THREE.SRGBColorSpace;

world.appendChild(renderer.domElement);

/* LIGHTING */

scene.add(new THREE.HemisphereLight(0xfff3d9, 0x647b69, 2));

const sunlight = new THREE.DirectionalLight(0xffe3ae, 3);
sunlight.position.set(-25, 40, 25);
sunlight.castShadow = true;
sunlight.shadow.mapSize.set(2048, 2048);
scene.add(sunlight);

/* MATERIALS */

const mat = (color, roughness = 0.85) =>
    new THREE.MeshStandardMaterial({ color, roughness });

const materials = {
    ground: mat(0xd9c69c),
    wall: mat(0xf0dfbd),
    white: mat(0xffefd5),
    turquoise: mat(0x299d9a),
    darkTurquoise: mat(0x176b70),
    gold: mat(0xc99d4d),
    wood: mat(0x865735),
    darkWood: mat(0x503a2b),
    green: mat(0x668d50),
    leaf: mat(0x8eaa61),
    water: new THREE.MeshStandardMaterial({
        color: 0x55b8c2,
        roughness: 0.25,
        metalness: 0.2
    }),
    skin: mat(0xc98e68),
    skinLight: mat(0xe3ad83),
    clothes: mat(0x365d70),
    clothesLight: mat(0xe9dfc8),
    hijab: mat(0x315b60),
    songkok: mat(0x282d35),
    shoe: mat(0x42352e)
};

/* HELPERS */

function box(parent, x, y, z, sx, sy, sz, material) {
    const mesh = new THREE.Mesh(
        new THREE.BoxGeometry(sx, sy, sz),
        material
    );

    mesh.position.set(x, y, z);
    mesh.castShadow = true;
    mesh.receiveShadow = true;
    parent.add(mesh);
    return mesh;
}

function sphere(parent, x, y, z, sx, sy, sz, material) {
    const mesh = new THREE.Mesh(
        new THREE.SphereGeometry(1, 24, 18),
        material
    );

    mesh.position.set(x, y, z);
    mesh.scale.set(sx, sy, sz);
    mesh.castShadow = true;
    parent.add(mesh);
    return mesh;
}

function cylinder(parent, x, y, z, rt, rb, height, material, sides = 24) {
    const mesh = new THREE.Mesh(
        new THREE.CylinderGeometry(rt, rb, height, sides),
        material
    );

    mesh.position.set(x, y, z);
    mesh.castShadow = true;
    mesh.receiveShadow = true;
    parent.add(mesh);
    return mesh;
}

function dome(parent, x, y, z, radius, height, material) {
    const mesh = new THREE.Mesh(
        new THREE.SphereGeometry(radius, 32, 20, 0, Math.PI * 2, 0, Math.PI / 2),
        material
    );

    mesh.position.set(x, y, z);
    mesh.scale.y = height / radius;
    mesh.castShadow = true;
    parent.add(mesh);
    return mesh;
}

function label(text, x, y, z) {
    const canvas = document.createElement("canvas");
    canvas.width = 512;
    canvas.height = 128;

    const ctx = canvas.getContext("2d");
    ctx.fillStyle = "#193b3b";
    ctx.beginPath();
    ctx.roundRect(5, 5, 502, 118, 20);
    ctx.fill();

    ctx.fillStyle = "#f6e5b9";
    ctx.font = "bold 38px Segoe UI";
    ctx.textAlign = "center";
    ctx.textBaseline = "middle";
    ctx.fillText(text, 256, 65);

    const texture = new THREE.CanvasTexture(canvas);
    const sprite = new THREE.Sprite(
        new THREE.SpriteMaterial({
            map: texture,
            transparent: true
        })
    );

    sprite.position.set(x, y, z);
    sprite.scale.set(5, 1.25, 1);
    scene.add(sprite);
    return sprite;
}

/* GROUND */

const ground = new THREE.Mesh(
    new THREE.PlaneGeometry(180, 180),
    materials.ground
);

ground.rotation.x = -Math.PI / 2;
ground.receiveShadow = true;
scene.add(ground);

/* PATHS */

function path(x, z, width, length) {
    const p = box(
        scene, x, 0.025, z,
        width, 0.05, length,
        mat(0xc3a878)
    );
    return p;
}

path(0, 0, 8, 95);
path(-15, 0, 30, 5);
path(15, 0, 30, 5);
path(0, -25, 35, 5);
path(0, 25, 35, 5);

/* WATER CANAL */

function canal(x, z, width, length) {
    const water = new THREE.Mesh(
        new THREE.BoxGeometry(width, 0.12, length),
        materials.water
    );

    water.position.set(x, 0.04, z);
    scene.add(water);

    for (let side of [-1, 1]) {
        box(
            scene,
            x + side * (width / 2 + 0.2),
            0.25,
            z,
            0.35,
            0.45,
            length,
            materials.white
        );
    }
}

canal(18, 0, 3, 55);

/* BUILDINGS */

function buildHouse(x, z, width, depth, height, color = materials.wall) {
    const group = new THREE.Group();
    group.position.set(x, 0, z);
    scene.add(group);

    box(group, 0, height / 2, 0, width, height, depth, color);

    box(
        group,
        0,
        1.5,
        depth / 2 + 0.04,
        1.5,
        3,
        0.12,
        materials.wood
    );

    for (let i = -1; i <= 1; i++) {
        box(
            group,
            i * width * 0.3,
            height * 0.65,
            depth / 2 + 0.07,
            0.9,
            1.1,
            0.12,
            materials.darkTurquoise
        );
    }

    box(
        group,
        0,
        height + 0.2,
        0,
        width + 0.7,
        0.4,
        depth + 0.7,
        materials.gold
    );

    dome(
        group,
        0,
        height + 0.4,
        0,
        Math.min(width, depth) * 0.32,
        height * 0.45,
        materials.turquoise
    );

    cylinder(
        group,
        0,
        height + 1.7,
        0,
        0.08,
        0.08,
        2,
        materials.gold
    );

    return group;
}

/* MAIN LANDMARKS */

const library = buildHouse(-14, -16, 15, 12, 7);
const market = buildHouse(14, -16, 13, 10, 6);
const tower = buildHouse(-14, 17, 11, 11, 9);
const palace = buildHouse(14, 17, 17, 13, 9);
const gate = buildHouse(0, -40, 19, 8, 7);

/* MINARET */

function minaret(x, z) {
    const group = new THREE.Group();
    group.position.set(x, 0, z);
    scene.add(group);

    cylinder(group, 0, 5, 0, 1.1, 1.5, 10, materials.white);
    cylinder(group, 0, 10, 0, 1.4, 1.1, 1, materials.gold);
    cylinder(group, 0, 12, 0, 0.85, 0.85, 3, materials.turquoise);
    dome(group, 0, 13.5, 0, 0.85, 1.5, materials.darkTurquoise);
    cylinder(group, 0, 15, 0, 0.06, 0.06, 1.2, materials.gold);

    for (let y = 3; y <= 9; y += 3) {
        cylinder(group, 0, y, 0, 1.2, 1.2, 0.2, materials.gold);
    }
}

minaret(-25, -20);
minaret(27, -20);
minaret(-27, 24);
minaret(27, 24);

/* TREES */

function tree(x, z) {
    const group = new THREE.Group();
    group.position.set(x, 0, z);
    scene.add(group);

    cylinder(group, 0, 1.5, 0, 0.3, 0.45, 3, materials.wood);

    sphere(group, 0, 3.2, 0, 1.6, 1.8, 1.6, materials.green);
    sphere(group, -0.8, 3.5, 0.2, 0.9, 1.1, 0.9, materials.leaf);
    sphere(group, 0.8, 3.4, -0.2, 0.9, 1.1, 0.9, materials.leaf);
}

for (let x = -35; x <= 35; x += 10) {
    tree(x, -32);
    tree(x, 33);
}

for (let z = -25; z <= 25; z += 10) {
    tree(-35, z);
    tree(35, z);
}

/* FLOWER GARDENS */

function flower(x, z, color) {
    const flowerMat = mat(color);

    cylinder(scene, x, 0.35, z, 0.04, 0.04, 0.7, materials.green);

    for (let i = 0; i < 5; i++) {
        const angle = i * Math.PI * 2 / 5;

        sphere(
            scene,
            x + Math.cos(angle) * 0.2,
            0.8,
            z + Math.sin(angle) * 0.2,
            0.16,
            0.16,
            0.16,
            flowerMat
        );
    }

    sphere(scene, x, 0.8, z, 0.1, 0.1, 0.1, materials.gold);
}

for (let i = 0; i < 60; i++) {
    const x = (Math.random() - 0.5) * 65;
    const z = (Math.random() - 0.5) * 65;

    if (Math.abs(x) > 21 || Math.abs(z) > 21) {
        flower(
            x,
            z,
            [0xd77b85, 0xf0c75e, 0xc6a2d8][i % 3]
        );
    }
}

/* FOUNTAIN */

cylinder(scene, 0, 0.35, 10, 3.2, 3.2, 0.7, materials.white);
cylinder(scene, 0, 0.75, 10, 2.8, 2.8, 0.12, materials.water);
cylinder(scene, 0, 1.4, 10, 0.35, 0.55, 1.3, materials.white);
sphere(scene, 0, 2.2, 10, 0.4, 0.5, 0.4, materials.gold);

/* CHARACTER */

let player;
let playerBody;
let leftLeg;
let rightLeg;
let leftArm;
let rightArm;
let playerReady = false;

function createCharacter(gender) {
    const character = new THREE.Group();

    const body = new THREE.Group();
    character.add(body);

    /* FEET */

    const lFoot = box(body, -0.2, 0.16, 0.12, 0.25, 0.22, 0.48, materials.shoe);
    const rFoot = box(body, 0.2, 0.16, 0.12, 0.25, 0.22, 0.48, materials.shoe);

    /* LEGS */

    leftLeg = new THREE.Group();
    rightLeg = new THREE.Group();

    leftLeg.position.set(-0.2, 0.85, 0);
    rightLeg.position.set(0.2, 0.85, 0);

    body.add(leftLeg, rightLeg);

    box(leftLeg, 0, -0.28, 0, 0.23, 0.75, 0.25, materials.clothes);
    box(rightLeg, 0, -0.28, 0, 0.23, 0.75, 0.25, materials.clothes);

    /* TORSO */

    const torso = new THREE.Mesh(
        new THREE.CapsuleGeometry(0.48, 0.65, 5, 12),
        gender === "female" ? materials.clothesLight : materials.clothes
    );

    torso.position.y = 1.55;
    torso.scale.set(0.95, 1.05, 0.7);
    torso.castShadow = true;
    body.add(torso);

    if (gender === "female") {
        const skirt = new THREE.Mesh(
            new THREE.ConeGeometry(0.75, 1.25, 32, 1, false),
            materials.clothesLight
        );

        skirt.position.y = 0.95;
        skirt.scale.z = 0.8;
        skirt.castShadow = true;
        body.add(skirt);

        /* LONG HIJAB */

        sphere(
            body, 0, 2.65, -0.05,
            0.52, 0.62, 0.5,
            materials.skinLight
        );

        sphere(
            body, 0, 2.85, -0.14,
            0.61, 0.7, 0.55,
            materials.hijab
        );

        sphere(
            body, 0, 2.35, 0.28,
            0.48, 0.7, 0.32,
            materials.hijab
        );

        const hijabTail = new THREE.Mesh(
            new THREE.ConeGeometry(0.48, 1.1, 20),
            materials.hijab
        );

        hijabTail.position.set(0, 1.55, -0.32);
        hijabTail.rotation.x = -0.1;
        body.add(hijabTail);

    } else {
        /* MALE HEAD */

        sphere(
            body, 0, 2.65, 0,
            0.43, 0.5, 0.4,
            materials.skinLight
        );

        /* SONGKOK */

        cylinder(
            body, 0, 3.12, 0,
            0.42, 0.42, 0.35,
            materials.songkok
        );

        /* SAMPIN */

        box(
            body, 0, 1.15, 0.28,
            0.85, 0.55, 0.08,
            materials.gold
        );
    }

    /* FACE */

    const faceZ = 0.36;

    sphere(body, -0.16, 2.68, faceZ, 0.045, 0.06, 0.035, materials.darkWood);
    sphere(body, 0.16, 2.68, faceZ, 0.045, 0.06, 0.035, materials.darkWood);

    sphere(body, 0, 2.48, faceZ + 0.015, 0.12, 0.035, 0.025, materials.skin);

    /* ARMS */

    leftArm = new THREE.Group();
    rightArm = new THREE.Group();

    leftArm.position.set(-0.48, 1.95, 0);
    rightArm.position.set(0.48, 1.95, 0);

    body.add(leftArm, rightArm);

    const armMat = gender === "female" ? materials.clothesLight : materials.clothes;

    const arm1 = new THREE.Mesh(
        new THREE.CapsuleGeometry(0.13, 0.55, 4, 8),
        armMat
    );

    arm1.position.y = -0.38;
    arm1.rotation.z = -0.12;
    arm1.castShadow = true;
    leftArm.add(arm1);

    const arm2 = arm1.clone();
    rightArm.add(arm2);

    sphere(leftArm, 0, -0.78, 0, 0.13, 0.14, 0.13, materials.skinLight);
    sphere(rightArm, 0, -0.78, 0, 0.13, 0.14, 0.13, materials.skinLight);

    return {
        group: character,
        body
    };
}

/* INTERACTIVE LOCATIONS */

const locations = [
    {
        id: "library",
        name: "Perpustakaan Ilmu",
        x: -14,
        z: -16,
        title: "Tarannum Nahawand",
        description: "Pelajari sejarah, sifat dan peranan Tarannum Nahawand."
    },
    {
        id: "market",
        name: "Pasar Ilmu",
        x: 14,
        z: -16,
        title: "Kuiz Tarannum",
        description: "Uji pengetahuan berdasarkan maklumat Perpustakaan Ilmu."
    },
    {
        id: "tower",
        name: "Menara Alunan",
        x: -14,
        z: 17,
        title: "Dengar Harakat",
        description: "Dengar audio harakat satu hingga empat."
    },
    {
        id: "palace",
        name: "Istana Nahawand",
        x: 14,
        z: 17,
        title: "Padanan Harakat",
        description: "Padankan audio yang didengar dengan harakat yang betul."
    },
    {
        id: "gate",
        name: "Gerbang Terakhir",
        x: 0,
        z: -40,
        title: "Analisis Bacaan",
        description: "Dengar bacaan Surah al-Waqi'ah dan analisis harakat."
    }
];

/* LOCATION SIGNS */

locations.forEach(loc => {
    label(loc.name, loc.x, 11, loc.z);
});

/* KEYBOARD */

const keys = {};

window.addEventListener("keydown", e => {
    keys[e.key.toLowerCase()] = true;

    if (e.key.toLowerCase() === "e") {
        interact();
    }
});

window.addEventListener("keyup", e => {
    keys[e.key.toLowerCase()] = false;
});

/* GAME START */

const startButton = document.getElementById("start-game");

startButton.addEventListener("click", () => {
    const nameInput = document.getElementById("player-name");
    const name = nameInput.value.trim();

    if (!name) {
        alert("Sila masukkan nama pemain dahulu.");
        nameInput.focus();
        return;
    }

    const gender = document.getElementById("player-gender").value;

    if (player) {
        scene.remove(player);
    }

    const character = createCharacter(gender);
    player = character.group;
    playerBody = character.body;

    player.position.set(0, 0, 5);
    scene.add(player);

    playerReady = true;

    document.getElementById("display-name").textContent = name;
    document.getElementById("welcome-screen").hidden = true;
    document.getElementById("game-menu").hidden = false;
    document.getElementById("game-hud").hidden = false;

    camera.position.set(0, 5, 13);
});

/* MOVEMENT */

const clock = new THREE.Clock();

let walkTime = 0;
let currentLocation = null;

function updatePlayer(delta) {
    if (!playerReady || !player) return;

    let moveX = 0;
    let moveZ = 0;

    if (keys["w"] || keys["arrowup"]) moveZ -= 1;
    if (keys["s"] || keys["arrowdown"]) moveZ += 1;
    if (keys["a"] || keys["arrowleft"]) moveX -= 1;
    if (keys["d"] || keys["arrowright"]) moveX += 1;

    const moving = moveX !== 0 || moveZ !== 0;
    const running = keys["shift"];
    const speed = running ? 10 : 5;

    if (moving) {
        const direction = new THREE.Vector3(moveX, 0, moveZ).normalize();

        player.position.addScaledVector(direction, speed * delta);

        const targetRotation = Math.atan2(direction.x, direction.z);

        let difference = targetRotation - player.rotation.y;
        difference = Math.atan2(Math.sin(difference), Math.cos(difference));

        player.rotation.y += difference * Math.min(delta * 10, 1);

        walkTime += delta * (running ? 13 : 8);

        leftLeg.rotation.x = Math.sin(walkTime) * 0.55;
        rightLeg.rotation.x = -Math.sin(walkTime) * 0.55;

        leftArm.rotation.x = -Math.sin(walkTime) * 0.35;
        rightArm.rotation.x = Math.sin(walkTime) * 0.35;

        playerBody.position.y = Math.abs(Math.sin(walkTime * 2)) * 0.04;
    } else {
        leftLeg.rotation.x = THREE.MathUtils.damp(leftLeg.rotation.x, 0, 10, delta);
        rightLeg.rotation.x = THREE.MathUtils.damp(rightLeg.rotation.x, 0, 10, delta);

        leftArm.rotation.x = THREE.MathUtils.damp(leftArm.rotation.x, 0, 10, delta);
        rightArm.rotation.x = THREE.MathUtils.damp(rightArm.rotation.x, 0, 10, delta);

        playerBody.position.y = THREE.MathUtils.damp(playerBody.position.y, 0, 10, delta);
    }

    player.position.x = THREE.MathUtils.clamp(player.position.x, -55, 55);
    player.position.z = THREE.MathUtils.clamp(player.position.z, -55, 55);

    /* FOLLOW CAMERA */

    const cameraOffset = new THREE.Vector3(0, 5, -9);
    cameraOffset.applyAxisAngle(new THREE.Vector3(0, 1, 0), player.rotation.y);

    const cameraTarget = player.position.clone().add(cameraOffset);

    camera.position.lerp(cameraTarget, 1 - Math.exp(-5 * delta));

    const lookAt = player.position.clone();
    lookAt.y += 2;

    camera.lookAt(lookAt);

    detectLocation();
}

/* DETECT CHECKPOINT */

function detectLocation() {
    if (!playerReady) return;

    let nearest = null;
    let nearestDistance = Infinity;

    locations.forEach(loc => {
        const distance = Math.hypot(
            player.position.x - loc.x,
            player.position.z - loc.z
        );

        if (distance < nearestDistance) {
            nearestDistance = distance;
            nearest = loc;
        }
    });

    if (nearest && nearestDistance < 7) {
        currentLocation = nearest;

        document.getElementById("nearby-location").textContent =
            "📍 " + nearest.name + " — Tekan E untuk masuk";

        document.getElementById("interact-button").disabled = false;
    } else {
        currentLocation = null;

        document.getElementById("nearby-location").textContent =
            "Terokai Kota Nahawand";

        document.getElementById("interact-button").disabled = true;
    }
}

/* INTERACTION */

document.getElementById("interact-button").addEventListener("click", interact);

function interact() {
    if (!playerReady || !currentLocation) return;

    if (currentLocation.id === "library") {
        openLearning();
    } else {
        openActivity(currentLocation);
    }
}

/* LEARNING CONTENT */

const learningPages = [
    {
        title: "Sejarah Tarannum Nahawand",
        content: `
        <h3>ترنم نهواند دان سجارهڽ</h3>
        <p>دري سݢي بهاس ڤركاتاءن نهواند اداله نام باݢي سواتو تمڤت يڠ ترلتق ددائيره همذان، ڤرسي</p>
        <p>ڤد ايستيله علمو ترنم، نهواند اداله نام باݢي سواتو جنيس الونن يڠ دڤوڤولركن اوليه قاري٢ دائيره ترسبوت مڠيكوت ذوْق بودايا تمڤتن</p>
        <p>ترنم نهواند يڠ دعملكن سكارڠ اداله حاصيل دري ڤڠوبهسواين اوليه قاري٢ مصر مڠيكوت ذوق بودايا مريك سهيڠݢ كيني ڤڠݢوناءنڽ امت ترسرله سكالي موڠکين دسببکن اوليه صفة كسدرهاناءنڽ يڠ ممڤو مموكاو جيوا</p>
        `
    },
    {
        title: "Sifat Tarannum Nahawand",
        content: `
        <h3>٦ صفة ترنم نهواند</h3>
        <ol>
        <li>ممڤوڽاءي ݢرق ريڠن دان بركسن</li>
        <li>ممڤوڽاءي كلمبوتن يڠ ڤنوه برسوڤن</li>
        <li>ممڤوڽاءي كسدرهاناءن يڠ مميكت جيوا</li>
        <li>ممڤوڽاءي كسسواين دڠن طبقات يڠ سدرهان</li>
        <li>ممڤوڽاءي كهالوسن سني يڠ مڠعاشيقكن</li>
        <li>ممڤوپائي كسسواين دڠن اية٢ يڠ منونجوقکن مموهون (دعاء) دان اية٢ قيصه دالم القرءان</li>
        </ol>
        `
    },
    {
        title: "Peranan Tarannum Nahawand",
        content: `
        <h3>٥ ڤرانن ترنم نهواند</h3>
        <ol>
        <li>ممڤو ملمبوتكن باچاءن القرءان</li>
        <li>ممڤو مننڠکن جيوا ڤمباچ دان ڤندڠر</li>
        <li>داڤت ممبري ڤڽسواين كڤد اية يڠ منونجوقكن كݢمبيراءن، ڤرموهونن دان چريتا٢ دالم القرءان</li>
        <li>داڤت ملاهيركن كفصيحن حروف</li>
        <li>داڤت ملاهيركن كمعجزتن القرءان</li>
        </ol>
        `
    }
];

let learningIndex = 0;

function renderLearningPage() {
    const page = learningPages[learningIndex];

    document.getElementById("learning-content").innerHTML =
        `<h2>${page.title}</h2>${page.content}`;

    document.getElementById("page-number").textContent =
        `${learningIndex + 1} / ${learningPages.length}`;

    document.getElementById("previous-page").disabled = learningIndex === 0;
    document.getElementById("next-page").disabled =
        learningIndex === learningPages.length - 1;
}

function openLearning() {
    learningIndex = 0;
    renderLearningPage();
    document.getElementById("learning-modal").hidden = false;
}

document.getElementById("close-learning").addEventListener("click", () => {
    document.getElementById("learning-modal").hidden = true;
});

document.getElementById("previous-page").addEventListener("click", () => {
    if (learningIndex > 0) {
        learningIndex--;
        renderLearningPage();
    }
});

document.getElementById("next-page").addEventListener("click", () => {
    if (learningIndex < learningPages.length - 1) {
        learningIndex++;
        renderLearningPage();
    }
});

document.querySelectorAll("[data-page]").forEach(button => {
    button.addEventListener("click", () => {
        learningIndex = Number(button.dataset.page);
        renderLearningPage();
    });
});

/* OTHER CHECKPOINTS */

function openActivity(location) {
    document.getElementById("activity-heading").textContent = location.title;
    document.getElementById("activity-description").innerHTML =
        `<p>${location.description}</p>
         <p style="margin-top:15px">
         Kandungan aktiviti checkpoint ini akan dibina bersama audio dan soalan pembelajaran.
         </p>`;

    document.getElementById("activity-modal").hidden = false;
}

document.getElementById("close-activity").addEventListener("click", () => {
    document.getElementById("activity-modal").hidden = true;
});

/* QUICK LOCATION MENU */

document.querySelectorAll("#game-menu button").forEach(button => {
    button.addEventListener("click", () => {
        if (!playerReady) return;

        const loc = locations.find(
            item => item.id === button.dataset.location
        );

        if (!loc) return;

        player.position.set(loc.x, 0, loc.z + 7);
        currentLocation = loc;
        detectLocation();
    });
});

/* DECORATIVE CLOUDS */

function cloud(x, y, z) {
    const group = new THREE.Group();
    group.position.set(x, y, z);

    for (let i = 0; i < 5; i++) {
        sphere(
            group,
            (i - 2) * 0.8,
            Math.sin(i) * 0.2,
            0,
            0.9,
            0.55,
            0.6,
            mat(0xfff7e8)
        );
    }

    scene.add(group);
}

cloud(-25, 25, -35);
cloud(25, 30, -40);
cloud(5, 27, 35);

/* RESIZE */

window.addEventListener("resize", () => {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();

    renderer.setSize(window.innerWidth, window.innerHeight);
});

/* MAIN LOOP */

function animate() {
    requestAnimationFrame(animate);

    const delta = Math.min(clock.getDelta(), 0.05);

    updatePlayer(delta);

    renderer.render(scene, camera);
}

animate();

</body>
</html>
