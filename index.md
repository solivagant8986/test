const RAW_LANGS = "English:I love you|Vietnamese:Anh yêu em|German:Ich liebe dich|Russian:Я тебя люблю|Hindi:मैं तुमसे प्यार करता हूँ|Bengali:আমি তোমাকে ভালোবাসি|Thai:ฉันรักเธอ|Khmer:ខ្ញុំស្រឡាញ់អ្នក|Arabic:أنا أحبك|Hebrew:אני אוהב אותך|Korean:사랑해|Japanese:愛してる|Chinese:我爱你|Portuguese:Eu te amo|Finnish:Minä rakastan sinua|Swahili:Nakupenda|Tagalog:Mahal kita|Maori:Aroha ahau ki a koe|Welsh:Rwy'n dy garu di|French:Je t'aime|Spanish:Te amo|Italian:Ti amo|Dutch:Ik hou van jou|Swedish:Jag älskar dig|Norwegian:Jeg elsker deg|Danish:Jeg elsker dig|Icelandic:Ég elska þig|Polish:Kocham cię|Czech:Miluji tě|Slovak:Ľúbim ťa|Hungarian:Szeretlek|Romanian:Te iubesc|Bulgarian:Обичам те|Ukrainian:Я тебе кохаю|Belarusian:Я цябе кахаю|Serbian:Волим те|Croatian:Volim te|Slovenian:Ljubim te|Bosnian:Volim te|Macedonian:Те сакам|Albanian:Të dua|Greek:Σ' αγαπώ|Turkish:Seni seviyorum|Azerbaijani:Mən səni sevirəm|Kazakh:Мен сені жақсы көремін|Uzbek:Men seni sevaman|Turkmen:Men seni söýýärin|Kyrgyz:Мен сени сүйөм|Tajik:Ман туро дӯст медорам|Mongolian:Би чамд хайртай|Georgian:მიყვარხარ|Armenian:Ես քեզ սիրում եմ|Persian:دوستت دارم|Kurdish:Ez ji te hez dikim|Pashto:زه تا سره مینه لرم|Urdu:میں تم سے پیار کرتا ہوں|Punjabi:ਮੈਂ ਤੈਨੂੰ ਪਿਆਰ ਕਰਦਾ ਹਾਂ|Gujarati:હું તને પ્રેમ કરું છું|Marathi:मी तुझ्यावर प्रेम करतो|Tamil:நான் உன்னை காதலிக்கிறேன்|Telugu:నేను నిన్ను ప్రేమిస్తున్నాను|Kannada:ನಾನು ನಿನ್ನನ್ನು ಪ್ರೀತಿಸುತ್ತೇನೆ|Malayalam:ഞാൻ നിന്നെ സ്നേഹിക്കുന്നു|Sinhala:මම ඔයාට ආදරෙයි|Nepali:म तिमीलाई माया गर्छु|Burmese:မင်းကိုချစ်တယ်|Lao:ຂ້ອຍຮັກເຈົ້າ|Indonesian:Aku cinta kamu|Malay:Saya cinta awak|Javanese:Aku tresna sampeyan|Sundanese:Abdi bogoh ka anjeun|Cebuano:Gihigugma tika|Hawaiian:Aloha wau iā ʻoe|Samoan:Ou te alofa ia te oe|Tongan:Oku ou ofa kiate koe|Fijian:Au domoni iko|Tahitian:Ua here vau ia oe|Irish:Tá grá agam duit|Scottish Gaelic:Tha gaol agam ort|Breton:Da garout a ran|Basque:Maite zaitut|Catalan:T'estimo|Galician:Quérote|Asturian:Quiérote|Corsican:Ti tengu caru|Maltese:Inħobbok|Luxembourgish:Ech hunn dech gär|Frisian:Ik hâld fan dy|Estonian:Ma armastan sind|Latvian:Es tevi mīlu|Lithuanian:Aš tave myliu|Latin:Te amo|Esperanto:Mi amas vin|Amharic:እወድሃለሁ|Tigrinya:የፍቅረካ እየ|Somali:Waan ku jeclahay|Oromo:Sin jaalladha|Hausa:Ina son ku|Yoruba:Mo nifẹ rẹ|Igbo:A hụrụ m gị n'anya|Zulu:Ngiyakuthanda|Xhosa:Ndiyakuthanda|Afrikaans:Ek het jou lief|Shona:Ndinokuda|Malagasy:Tiako ianao|Kinyarwanda:Ndagukunda|Luganda:Nkwagala|Chichewa:Ndimakukonda|Sesotho:Kea u rata|Setswana:Ke a go rata|Wolof:Nop naa la|Bambara:N b'i fɛ|Lingala:Nalingi yo|Akan:Me dɔ wo|Quechua:Kuyayki|Guarani:Rohayhu|Nahuatl:Nimitzetlazohtla";
const LANGUAGES = RAW_LANGS.split('|').map(function(pair) {
const idx = pair.indexOf(':');
return { lang: pair.slice(0, idx), text: pair.slice(idx + 1) };
});
const codeInner = document.getElementById('code-scroll-inner');
const sampleJson = LANGUAGES.slice(0, 24).map(function(item, idx) {
return '  { "id": ' + (idx + 1) + ', "lang": "' + item.lang + '", "phrase": "' + item.text + '" },';
}).join('\n');
codeInner.textContent = 'const LOVE_CORPUS = [\n' + sampleJson + '\n];\n' + sampleJson;
try {
await Promise.race([document.fonts.ready, new Promise(function(r) { setTimeout(r, 2000); })]);
} catch (e) {}
function createTextAtlas() {
const cols = 9, rows = 13, cellW = 512, cellH = 128;
const atlasCanvas = document.createElement('canvas');
atlasCanvas.width = cols * cellW;
atlasCanvas.height = rows * cellH;
const ctx = atlasCanvas.getContext('2d');
ctx.fillStyle = '#ffffff';
ctx.textAlign = 'center';
ctx.textBaseline = 'middle';
const uvData = [];
for (let i = 0; i < LANGUAGES.length; i++) {
const col = i % cols, row = Math.floor(i / cols);
const x = col * cellW + cellW / 2, y = row * cellH + cellH / 2;
const phrase = LANGUAGES[i].text;
let fontSize = phrase.length > 24 ? 33 : (phrase.length > 18 ? 40 : 54);
ctx.font = '400 ' + fontSize + 'px "Cormorant Garamond", "Noto Sans", "Noto Sans Devanagari", "Noto Sans Bengali", "Noto Sans Thai", "Noto Sans Khmer", "Noto Sans Arabic", "Noto Sans Hebrew", "Noto Sans JP", "Noto Sans KR", "Noto Sans SC", Georgia, serif';
ctx.shadowColor = 'rgba(255, 255, 255, 0.55)';
ctx.shadowBlur = 4;
ctx.fillText(phrase, x, y);
uvData.push({
u0: (col * cellW) / atlasCanvas.width,
v0: 1.0 - ((row + 1) * cellH) / atlasCanvas.height,
du: cellW / atlasCanvas.width,
dv: cellH / atlasCanvas.height
});
}
const texture = new THREE.CanvasTexture(atlasCanvas);
texture.minFilter = THREE.LinearMipmapLinearFilter;
texture.magFilter = THREE.LinearFilter;
texture.anisotropy = 8;
texture.needsUpdate = true;
return { texture: texture, uvData: uvData };
}
const stage = document.getElementById('app-stage');
const canvas = document.getElementById('gl-canvas');
const renderer = new THREE.WebGLRenderer({ canvas: canvas, antialias: true, powerPreference: 'high-performance' });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.setSize(stage.clientWidth, stage.clientHeight);
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.08;
const scene = new THREE.Scene();
scene.background = new THREE.Color(CONFIG.COLORS.bg);
scene.fog = new THREE.FogExp2(CONFIG.COLORS.bg, 0.022);
const camera = new THREE.PerspectiveCamera(42, stage.clientWidth / stage.clientHeight, 0.05, 150);
const controls = new OrbitControls(camera, canvas);
controls.enableDamping = true;
controls.dampingFactor = 0.06;
controls.enabled = false;
controls.target.set(0, -1.25, 0);
const composer = new EffectComposer(renderer);
composer.addPass(new RenderPass(scene, camera));
const bloomPass = new UnrealBloomPass(new THREE.Vector2(stage.clientWidth, stage.clientHeight), CONFIG.BLOOM_STRENGTH, CONFIG.BLOOM_RADIUS, CONFIG.BLOOM_THRESHOLD);
composer.addPass(bloomPass);
const cinematicPass = new ShaderPass({
uniforms: { tDiffuse: { value: null }, uFade: { value: 1.0 } },
vertexShader: 'varying vec2 vUv; void main() { vUv = uv; gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0); }',
fragmentShader: 'uniform sampler2D tDiffuse; uniform float uFade; varying vec2 vUv; void main() { vec2 dist = vUv - 0.5; float r2 = dot(dist, dist); vec2 offset = dist * r2 * 0.012; vec3 col = vec3(texture2D(tDiffuse, vUv + offset).r, texture2D(tDiffuse, vUv).g, texture2D(tDiffuse, vUv - offset).b); col *= mix(0.62, 1.0, smoothstep(0.85, 0.25, length(dist))) * uFade; gl_FragColor = vec4(col, 1.0); }'
});
composer.addPass(cinematicPass);
function buildRoseSystem(atlas) {
const count = CONFIG.TOTAL_INSTANCES;
const baseGeo = new THREE.PlaneGeometry(1, 0.25);
const aStartPos = new Float32Array(count * 3), aTargetPos = new Float32Array(count * 3), aTargetQuat = new Float32Array(count * 4);
const aColor = new Float32Array(count * 3), aUvRect = new Float32Array(count * 4), aMeta = new Float32Array(count * 4);
const dummyObj = new THREE.Object3D(), tmpColor = new THREE.Color();
const stamenCount = 450, petalPieces = 18400, stemPieces = count - stamenCount - petalPieces;
let idx = 0;
const assignStartAndMeta = function(i, radialNorm, scale, partType) {
const side = (i % 2 === 0) ? 1 : -1;
aStartPos[i * 3 + 0] = side * (16 + Math.random() * 22);
aStartPos[i * 3 + 1] = (Math.random() - 0.5) * 18;
aStartPos[i * 3 + 2] = (Math.random() - 0.5) * 14;
aMeta[i * 4 + 0] = Math.min(0.68, radialNorm * 0.35 + Math.random() * 0.38);
aMeta[i * 4 + 1] = scale;
aMeta[i * 4 + 2] = radialNorm;
aMeta[i * 4 + 3] = partType;
const uv = atlas.uvData[i % LANGUAGES.length];
aUvRect[i * 4 + 0] = uv.u0; aUvRect[i * 4 + 1] = uv.v0; aUvRect[i * 4 + 2] = uv.du; aUvRect[i * 4 + 3] = uv.dv;
};
const goldenAngle = 137.507764 * (Math.PI / 180);
for (let s = 0; s < stamenCount; s++, idx++) {
const t = s / stamenCount, r = 0.04 + Math.sqrt(t) * 0.36, theta = s * goldenAngle;
const y = 0.35 + (1.0 - t) * 0.25 + Math.sin(s * 0.7) * 0.04;
dummyObj.position.set(Math.cos(theta) * r, y, Math.sin(theta) * r);
dummyObj.lookAt(0, y + 1.5, 0);
dummyObj.rotateZ(Math.random() * Math.PI);
aTargetPos[idx * 3] = dummyObj.position.x; aTargetPos[idx * 3 + 1] = dummyObj.position.y; aTargetPos[idx * 3 + 2] = dummyObj.position.z;
aTargetQuat[idx * 4] = dummyObj.quaternion.x; aTargetQuat[idx * 4 + 1] = dummyObj.quaternion.y; aTargetQuat[idx * 4 + 2] = dummyObj.quaternion.z; aTargetQuat[idx * 4 + 3] = dummyObj.quaternion.w;
tmpColor.lerpColors(CONFIG.COLORS.stamenGold, CONFIG.COLORS.petalMid, t * 0.45);
aColor[idx * 3] = tmpColor.r; aColor[idx * 3 + 1] = tmpColor.g; aColor[idx * 3 + 2] = tmpColor.b;
assignStartAndMeta(idx, t * 0.15, 0.16 + Math.random() * 0.06, 2.0);
}
const numPetals = 42, piecesPerPetal = Math.floor(petalPieces / numPetals);
for (let p = 0; p < numPetals; p++) {
const pNorm = p / (numPetals - 1), spiralAngle = p * goldenAngle;
const baseRadius = 0.22 + Math.pow(pNorm, 0.85) * 1.48;
const petalWidth = 0.55 + pNorm * 1.35, petalHeight = 0.85 + pNorm * 1.15;
const openAngle = 0.18 + Math.pow(pNorm, 1.15) * 1.12;
for (let k = 0; k < piecesPerPetal && idx < stamenCount + petalPieces; k++, idx++) {
const rowsInPetal = 22, rowIdx = k % rowsInPetal, colIdx = Math.floor(k / rowsInPetal);
const colsInPetal = Math.ceil(piecesPerPetal / rowsInPetal);
const v = (rowIdx + (colIdx % 2) * 0.45) / rowsInPetal;
const uRaw = (colIdx / colsInPetal) * 2 - 1;
const u = uRaw * Math.sin(Math.pow(v, 0.72) * Math.PI);
const cupDepth = (1.0 - uRaw * uRaw) * 0.24 * Math.sin(v * Math.PI);
const edgeCurl = Math.pow(v, 2.4) * 0.28;
const wave = Math.sin(uRaw * 4.5 + p * 0.9) * Math.cos(v * 3.5) * 0.055 * v;
const pos = new THREE.Vector3(u * petalWidth * 0.5, v * petalHeight, cupDepth - edgeCurl + wave);
pos.applyAxisAngle(new THREE.Vector3(1, 0, 0), openAngle);
pos.z += baseRadius; pos.y -= 0.15 + pNorm * 0.35;
pos.applyAxisAngle(new THREE.Vector3(0, 1, 0), spiralAngle);
const normal = new THREE.Vector3(uRaw * 0.45, -0.25, 1.0).normalize();
normal.applyAxisAngle(new THREE.Vector3(1, 0, 0), openAngle);
normal.applyAxisAngle(new THREE.Vector3(0, 1, 0), spiralAngle);
dummyObj.position.copy(pos);
dummyObj.lookAt(pos.clone().add(normal));
dummyObj.rotateZ(-uRaw * 0.25 + Math.sin(p) * 0.08);
aTargetPos[idx * 3] = pos.x; aTargetPos[idx * 3 + 1] = pos.y; aTargetPos[idx * 3 + 2] = pos.z;
aTargetQuat[idx * 4] = dummyObj.quaternion.x; aTargetQuat[idx * 4 + 1] = dummyObj.quaternion.y; aTargetQuat[idx * 4 + 2] = dummyObj.quaternion.z; aTargetQuat[idx * 4 + 3] = dummyObj.quaternion.w;
const colorFactor = Math.min(1.0, pNorm * 0.55 + Math.pow(v, 1.35) * 0.55);
if (colorFactor < 0.55) tmpColor.lerpColors(CONFIG.COLORS.petalCore, CONFIG.COLORS.petalMid, colorFactor / 0.55);
else tmpColor.lerpColors(CONFIG.COLORS.petalMid, CONFIG.COLORS.petalEdge, (colorFactor - 0.55) / 0.45);
aColor[idx * 3] = tmpColor.r; aColor[idx * 3 + 1] = tmpColor.g; aColor[idx * 3 + 2] = tmpColor.b;
assignStartAndMeta(idx, Math.min(1.0, (baseRadius + v * 0.8) / 2.6), 0.22 + pNorm * 0.14 + v * 0.06, 0.0);
}
}
const stemCurve = new THREE.CatmullRomCurve3([
new THREE.Vector3(0.0, -0.25, 0.0), new THREE.Vector3(0.08, -1.4, 0.06),
new THREE.Vector3(-0.06, -2.8, -0.05), new THREE.Vector3(0.05, -4.4, 0.04)
]);
const mainStemCount = Math.floor(stemPieces * 0.52), leafCount = stemPieces - mainStemCount;
for (let s = 0; s < mainStemCount && idx < count; s++, idx++) {
const t = s / mainStemCount, pt = stemCurve.getPoint(t), angle = s * 1.45, radius = 0.095 * (1.0 - t * 0.25);
const pos = new THREE.Vector3(pt.x + Math.cos(angle) * radius, pt.y, pt.z + Math.sin(angle) * radius);
dummyObj.position.copy(pos);
dummyObj.lookAt(pt.x + Math.cos(angle) * 2.0, pt.y, pt.z + Math.sin(angle) * 2.0);
dummyObj.rotateZ(Math.PI * 0.42);
aTargetPos[idx * 3] = pos.x; aTargetPos[idx * 3 + 1] = pos.y; aTargetPos[idx * 3 + 2] = pos.z;
aTargetQuat[idx * 4] = dummyObj.quaternion.x; aTargetQuat[idx * 4 + 1] = dummyObj.quaternion.y; aTargetQuat[idx * 4 + 2] = dummyObj.quaternion.z; aTargetQuat[idx * 4 + 3] = dummyObj.quaternion.w;
tmpColor.lerpColors(CONFIG.COLORS.stemDeep, CONFIG.COLORS.stemMint, (Math.sin(t * 12) + 1) * 0.5);
aColor[idx * 3] = tmpColor.r; aColor[idx * 3 + 1] = tmpColor.g; aColor[idx * 3 + 2] = tmpColor.b;
assignStartAndMeta(idx, 0.4 + t * 0.5, 0.24, 1.0);
}
for (let l = 0; l < leafCount && idx < count; l++, idx++) {
const isRightLeaf = (l % 2 === 0), leafIdx = Math.floor(l / 2), halfTotal = Math.floor(leafCount / 2);
const u = (leafIdx % 36) / 36, vSide = ((Math.floor(leafIdx / 36) / Math.ceil(halfTotal / 36)) * 2 - 1);
const leafWidth = Math.sin(Math.pow(u, 0.65) * Math.PI) * 0.48, dir = isRightLeaf ? 1 : -1;
const attachPt = stemCurve.getPoint(isRightLeaf ? 0.36 : 0.54);
const pos = new THREE.Vector3(
attachPt.x + dir * (0.08 + u * 1.45),
attachPt.y + Math.sin(u * Math.PI * 0.85) * 0.35 - Math.pow(u, 2.2) * 0.25 + vSide * leafWidth * 0.3,
attachPt.z + vSide * leafWidth + Math.sin(u * 6.0) * 0.04
);
dummyObj.position.copy(pos);
dummyObj.lookAt(pos.x, pos.y + 1.0, pos.z + 0.65);
dummyObj.rotateZ(dir * 0.28);
aTargetPos[idx * 3] = pos.x; aTargetPos[idx * 3 + 1] = pos.y; aTargetPos[idx * 3 + 2] = pos.z;
aTargetQuat[idx * 4] = dummyObj.quaternion.x; aTargetQuat[idx * 4 + 1] = dummyObj.quaternion.y; aTargetQuat[idx * 4 + 2] = dummyObj.quaternion.z; aTargetQuat[idx * 4 + 3] = dummyObj.quaternion.w;
tmpColor.lerpColors(CONFIG.COLORS.stemDeep, CONFIG.COLORS.stemMint, u * 0.8 + 0.2);
aColor[idx * 3] = tmpColor.r; aColor[idx * 3 + 1] = tmpColor.g; aColor[idx * 3 + 2] = tmpColor.b;
assignStartAndMeta(idx, 0.55 + u * 0.4, 0.25, 1.0);
}
const instGeo = new THREE.InstancedBufferGeometry();
instGeo.index = baseGeo.index;
instGeo.attributes.position = baseGeo.attributes.position;
instGeo.attributes.uv = baseGeo.attributes.uv;
instGeo.setAttribute('aStartPos', new THREE.InstancedBufferAttribute(aStartPos, 3));
instGeo.setAttribute('aTargetPos', new THREE.InstancedBufferAttribute(aTargetPos, 3));
instGeo.setAttribute('aTargetQuat', new THREE.InstancedBufferAttribute(aTargetQuat, 4));
instGeo.setAttribute('aColor', new THREE.InstancedBufferAttribute(aColor, 3));
instGeo.setAttribute('aUvRect', new THREE.InstancedBufferAttribute(aUvRect, 4));
instGeo.setAttribute('aMeta', new THREE.InstancedBufferAttribute(aMeta, 4));
instGeo.instanceCount = count;
const roseMaterial = new THREE.ShaderMaterial({
uniforms: { uAtlas: { value: atlas.texture }, uTime: { value: 0 }, uGather: { value: 0 }, uCloseUpMix: { value: 0 } },
vertexShader: 'attribute vec3 aStartPos; attribute vec3 aTargetPos; attribute vec4 aTargetQuat; attribute vec3 aColor; attribute vec4 aUvRect; attribute vec4 aMeta; uniform float uTime; uniform float uGather; uniform float uCloseUpMix; varying vec2 vUv; varying vec3 vColor; varying float vShimmer; varying float vDepth; varying float vStreak; vec3 applyQuat(vec3 v, vec4 q) { return v + 2.0 * cross(q.xyz, cross(q.xyz, v) + q.w * v); } float easeOutCubic(float x) { return 1.0 - pow(1.0 - x, 3.0); } void main() { float delay = aMeta.x; float baseScale = aMeta.y; float radialDist = aMeta.z; float localProg = clamp((uGather - delay) / max(0.001, 1.0 - delay), 0.0, 1.0); float easeProg = easeOutCubic(localProg); float breath = sin(uTime * 1.45 - radialDist * 3.2) * 0.032 * easeProg; vec3 target = aTargetPos * (1.0 + breath); float rotAngle = uTime * 0.09; float c = cos(rotAngle); float s = sin(rotAngle); target.xz = mat2(c, -s, s, c) * target.xz; vec3 centerPos = mix(aStartPos, target, easeProg); float velocity = sin(localProg * 3.14159265) * (1.0 - easeProg * 0.65); vStreak = velocity; vec3 localVert = position; localVert.x *= baseScale * (1.0 + velocity * 5.2); localVert.y *= baseScale * (1.0 - velocity * 0.25); vec3 rotatedVert = applyQuat(localVert, aTargetQuat); rotatedVert.xz = mat2(c, -s, s, c) * rotatedVert.xz; vec3 finalLocal = mix(localVert, rotatedVert, easeProg); vec4 mvPosition = modelViewMatrix * vec4(centerPos + finalLocal, 1.0); gl_Position = projectionMatrix * mvPosition; vUv = aUvRect.xy + uv * aUvRect.zw; vColor = aColor; vDepth = -mvPosition.z; float wavePhase = fract(uTime * 0.26); float waveFront = wavePhase * 1.45; vShimmer = exp(-pow((radialDist - waveFront) * 6.5, 2.0)) * easeProg; }',
fragmentShader: 'uniform sampler2D uAtlas; uniform float uCloseUpMix; varying vec2 vUv; varying vec3 vColor; varying float vShimmer; varying float vDepth; varying float vStreak; void main() { vec4 tex = texture2D(uAtlas, vUv); float alpha = tex.a; if (alpha < 0.04) discard; vec3 glowTint = mix(vColor * 1.35, vec3(1.45, 1.35, 1.42), vShimmer * 0.78) + vColor * vStreak * 0.85; float nearMask = smoothstep(2.2, 0.4, vDepth) * uCloseUpMix; glowTint = mix(glowTint, mix(vColor * 1.4, vec3(1.35), 0.72), nearMask); float farBokeh = smoothstep(2.8, 7.5, vDepth) * uCloseUpMix; gl_FragColor = vec4(glowTint, alpha * mix(1.0, 0.32, farBokeh)); }',
transparent: true, depthWrite: false, blending: THREE.AdditiveBlending
});
const mesh = new THREE.Mesh(instGeo, roseMaterial);
mesh.frustumCulled = false;
return { mesh: mesh, material: roseMaterial };
}
function buildStarfieldAndSparkles() {
const starCount = 700, starGeo = new THREE.BufferGeometry();
const starPos = new Float32Array(starCount * 3), starSeed = new Float32Array(starCount);
for (let i = 0; i < starCount; i++) {
const r = 8 + Math.random() * 42, theta = Math.random() * Math.PI * 2, phi = Math.acos(2 * Math.random() - 1);
starPos[i * 3] = r * Math.sin(phi) * Math.cos(theta); starPos[i * 3 + 1] = r * Math.cos(phi); starPos[i * 3 + 2] = r * Math.sin(phi) * Math.sin(theta);
starSeed[i] = Math.random() * 100.0;
}
starGeo.setAttribute('position', new THREE.BufferAttribute(starPos, 3));
starGeo.setAttribute('aSeed', new THREE.BufferAttribute(starSeed, 1));
const starMat = new THREE.ShaderMaterial({
uniforms: { uTime: { value: 0 } },
vertexShader: 'attribute float aSeed; uniform float uTime; varying float vTwinkle; void main() { vec3 p = position; p.y += sin(uTime * 0.25 + aSeed) * 0.15; vec4 mvPosition = modelViewMatrix * vec4(p, 1.0); gl_Position = projectionMatrix * mvPosition; gl_PointSize = (18.0 + sin(aSeed) * 10.0) / -mvPosition.z; vTwinkle = 0.35 + 0.65 * pow(0.5 + 0.5 * sin(uTime * 2.2 + aSeed * 3.1), 3.0); }',
fragmentShader: 'varying float vTwinkle; void main() { float d = length(gl_PointCoord - 0.5); if (d > 0.5) discard; float glow = exp(-d * 7.5); gl_FragColor = vec4(vec3(1.0, 0.92, 0.98) * vTwinkle * 1.4, glow * vTwinkle); }',
transparent: true, depthWrite: false, blending: THREE.AdditiveBlending
});
scene.add(new THREE.Points(starGeo, starMat));
const sparkCount = 180, sparkGeo = new THREE.BufferGeometry();
const sparkPos = new Float32Array(sparkCount * 3), sparkSeed = new Float32Array(sparkCount);
for (let i = 0; i < sparkCount; i++) {
const angle = Math.random() * Math.PI * 2, rad = 0.2 + Math.random() * 2.1;
sparkPos[i * 3] = Math.cos(angle) * rad; sparkPos[i * 3 + 1] = -0.8 + Math.random() * 2.4; sparkPos[i * 3 + 2] = Math.sin(angle) * rad;
sparkSeed[i] = Math.random() * 50.0;
}
sparkGeo.setAttribute('position', new THREE.BufferAttribute(sparkPos, 3));
sparkGeo.setAttribute('aSeed', new THREE.BufferAttribute(sparkSeed, 1));
const sparkMat = new THREE.ShaderMaterial({
uniforms: { uTime: { value: 0 }, uGather: { value: 0 } },
vertexShader: 'attribute float aSeed; uniform float uTime; uniform float uGather; varying float vAlpha; void main() { vec3 p = position; p.y += sin(uTime * 0.6 + aSeed) * 0.18; p.x += cos(uTime * 0.45 + aSeed) * 0.14; vec4 mvPosition = modelViewMatrix * vec4(p, 1.0); gl_Position = projectionMatrix * mvPosition; float flash = pow(max(0.0, sin(uTime * 3.4 + aSeed * 5.0)), 8.0); gl_PointSize = (42.0 * (0.4 + flash)) / -mvPosition.z; vAlpha = flash * smoothstep(0.6, 1.0, uGather); }',
fragmentShader: 'varying float vAlpha; void main() { vec2 uv = (gl_PointCoord - 0.5) * 2.0; float starShape = clamp(exp(-abs(uv.y) * 14.0) * exp(-abs(uv.x) * 2.2) + exp(-abs(uv.x) * 14.0) * exp(-abs(uv.y) * 2.2) + exp(-length(uv) * 5.0), 0.0, 1.5); if (starShape < 0.03) discard; vec3 col = mix(vec3(1.0, 0.55, 0.8), vec3(1.6, 1.5, 1.6), exp(-length(uv) * 5.0)); gl_FragColor = vec4(col * starShape, starShape * vAlpha); }',
transparent: true, depthWrite: false, blending: THREE.AdditiveBlending
});
scene.add(new THREE.Points(sparkGeo, sparkMat));
return { starMat: starMat, sparkMat: sparkMat };
}
const camPosCurve = new THREE.CatmullRomCurve3([
new THREE.Vector3(0.0, -0.6, 8.8), new THREE.Vector3(0.0, -0.5, 7.6), new THREE.Vector3(0.65, -2.3, 3.4),
new THREE.Vector3(0.15, 2.1, 1.25), new THREE.Vector3(0.55, 0.45, 0.85), new THREE.Vector3(-0.45, 0.25, 0.92),
new THREE.Vector3(0.35, -2.1, 2.4), new THREE.Vector3(-0.2, 1.3, 2.8), new THREE.Vector3(1.8, 0.4, 5.6),
new THREE.Vector3(4.6, 0.9, 4.2), new THREE.Vector3(5.6, 1.4, 1.6), new THREE.Vector3(1.2, -0.75, 8.9)
], false, 'catmullrom', 0.35);
const camLookCurve = new THREE.CatmullRomCurve3([
new THREE.Vector3(0.0, -1.1, 0.0), new THREE.Vector3(0.0, -0.9, 0.0), new THREE.Vector3(0.0, 0.35, 0.0),
new THREE.Vector3(0.0, 0.3, 0.0), new THREE.Vector3(-0.3, 0.25, -0.4), new THREE.Vector3(0.4, 0.15, -0.3),
new THREE.Vector3(0.0, -2.0, 0.0), new THREE.Vector3(0.0, 0.2, 0.0), new THREE.Vector3(0.0, -0.4, 0.0),
new THREE.Vector3(0.0, -0.5, 0.0), new THREE.Vector3(0.0, -0.6, 0.0), new THREE.Vector3(0.0, -1.25, 0.0)
], false, 'catmullrom', 0.35);
function mapTimeToCurveU(t) {
const kf = [
{ time: 0.0, u: 0/11 }, { time: 5.0, u: 1/11 }, { time: 8.5, u: 2/11 }, { time: 9.8, u: 3/11 },
{ time: 10.5, u: 4/11 }, { time: 13.8, u: 5/11 }, { time: 15.2, u: 6/11 }, { time: 16.2, u: 7/11 },
{ time: 17.5, u: 8/11 }, { time: 21.5, u: 9/11 }, { time: 25.5, u: 10/11 }, { time: 29.0, u: 11/11 }
];
if (t <= 0) return 0; if (t >= 29) return 1;
for (let i = 0; i < kf.length - 1; i++) {
if (t >= kf[i].time && t <= kf[i + 1].time) {
const lt = (t - kf[i].time) / (kf[i + 1].time - kf[i].time);
const eased = lt < 0.5 ? 4 * lt * lt * lt : 1 - Math.pow(-2 * lt + 2, 3) / 2;
return kf[i].u + (kf[i + 1].u - kf[i].u) * eased;
}
}
return 1;
}
const atlas = createTextAtlas();
const roseObj = buildRoseSystem(atlas);
scene.add(roseObj.mesh);
const envEffects = buildStarfieldAndSparkles();
let elapsedTime = 0, isPlaying = true, manualOrbit = false, lastFrameTime = performance.now();
const elCount = document.getElementById('sentence-count'), elSlider = document.getElementById('timeline-slider');
const elTimeDisp = document.getElementById('time-display'), elQuote = document.getElementById('ending-quote'), btnPlay = document.getElementById('btn-play');
function updateSimulation(t, liveClock) {
const gather = t <= 5.0 ? (t / 5.0) * 0.91 : (t <= 9.0 ? 0.91 + ((t - 5.0) / 4.0) * 0.09 : 1.0);
elCount.textContent = Math.round(gather * CONFIG.TOTAL_INSTANCES).toLocaleString('en-US');
const animClock = manualOrbit ? liveClock : t;
roseObj.material.uniforms.uTime.value = animClock;
roseObj.material.uniforms.uGather.value = gather;
roseObj.material.uniforms.uCloseUpMix.value = THREE.MathUtils.smoothstep(t, 9.6, 10.5) * (1.0 - THREE.MathUtils.smoothstep(t, 13.7, 14.4));
roseObj.mesh.rotation.z = THREE.MathUtils.smoothstep(t, 25.5, 27.2) * 0.14;
envEffects.starMat.uniforms.uTime.value = animClock;
envEffects.sparkMat.uniforms.uTime.value = animClock;
envEffects.sparkMat.uniforms.uGather.value = gather;
if (!manualOrbit) {
const u = mapTimeToCurveU(t), pos = camPosCurve.getPoint(u), look = camLookCurve.getPoint(u);
const shakeAmp = (t > 10.0 && t < 14.0) ? 0.012 : 0.025;
pos.x += Math.sin(t * 1.7) * shakeAmp + Math.cos(t * 2.9) * shakeAmp * 0.4;
pos.y += Math.cos(t * 1.4) * shakeAmp;
camera.position.copy(pos);
camera.lookAt(look);
if (t >= 9.8 && t <= 14.5) camera.rotation.z += Math.sin(((t - 9.8) / 4.7) * Math.PI) * 0.16;
} else {
controls.update();
}
elQuote.classList.toggle('visible', t >= 26.0 && t <= 28.6);
cinematicPass.uniforms.uFade.value = (t >= 27.5 && !manualOrbit) ? 1.0 - THREE.MathUtils.clamp((t - 27.5) / 1.5, 0.0, 1.0) : 1.0;
elSlider.value = t.toFixed(2);
elTimeDisp.textContent = t.toFixed(1).padStart(4, '0') + 's';
}
function animate(now) {
requestAnimationFrame(animate);
const dt = Math.min((now - lastFrameTime) / 1000, 0.1);
lastFrameTime = now;
if (isPlaying) {
elapsedTime += dt * CONFIG.CAMERA_SPEED;
if (elapsedTime >= CONFIG.DURATION) { elapsedTime = CONFIG.DURATION; isPlaying = false; btnPlay.textContent = '▶'; }
}
updateSimulation(elapsedTime, now * 0.001);
composer.render();
}
function handleResize() {
const w = stage.clientWidth, h = stage.clientHeight;
camera.aspect = w / h; camera.updateProjectionMatrix();
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.setSize(w, h); composer.setSize(w, h); bloomPass.resolution.set(w, h);
}
window.addEventListener('resize', handleResize);
canvas.addEventListener('pointerdown', function() {
if (!manualOrbit) { manualOrbit = true; isPlaying = false; btnPlay.textContent = '▶'; controls.enabled = true; controls.target.set(0, -0.8, 0); }
});
window.addEventListener('keydown', function(e) {
if (e.code === 'Space') { e.preventDefault(); togglePlay(); }
else if (e.code === 'KeyR') replay();
});
function togglePlay() {
manualOrbit = false; controls.enabled = false;
if (elapsedTime >= CONFIG.DURATION) { elapsedTime = 0; isPlaying = true; } else { isPlaying = !isPlaying; }
btnPlay.textContent = isPlaying ? '❚❚' : '▶';
}
function replay() { manualOrbit = false; controls.enabled = false; elapsedTime = 0; isPlaying = true; btnPlay.textContent = '❚❚'; }
btnPlay.addEventListener('click', togglePlay);
document.getElementById('btn-replay').addEventListener('click', replay);
elSlider.addEventListener('input', function(e) { manualOrbit = false; controls.enabled = false; elapsedTime = parseFloat(e.target.value); updateSimulation(elapsedTime, performance.now() * 0.001); });
document.getElementById('btn-aspect').addEventListener('click', function(e) { stage.classList.toggle('fullscreen-mode'); e.currentTarget.classList.toggle('active'); setTimeout(handleResize, 50); });
document.getElementById('btn-mockup').addEventListener('click', function(e) { stage.classList.toggle('has-mockup'); e.currentTarget.classList.toggle('active'); });
loaderEl.style.opacity = '0';
setTimeout(function() { loaderEl.remove(); }, 600);
lastFrameTime = performance.now();
requestAnimationFrame(animate);
} catch (err) {
loaderEl.style.color = '#ff5f56';
loaderEl.textContent = 'ERROR: ' + err.message;
console.error(err);
}
})();
