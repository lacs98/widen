<script setup>
import { ref, onMounted, onBeforeUnmount, watch } from 'vue';
import { HandLandmarker, FilesetResolver } from '@mediapipe/tasks-vision';

const video = ref(null);
const canvas = ref(null);
let handLandmarker = null;
let animationId = null;
let lastMatch = null; // opcional: para evitar mostrar el mismo repetidamente
const currentLandmarks = ref(null);
const recognizedPose = ref('');
const etapa = ref(1); // 1 para parte 1, 2 para parte 2

const fail1 = ref(null);
const fail2 = ref(false);
const pass1 = ref(false);
const pass2 = ref(false);
const complete = ref(false);

const savedPoses = ref([
  {
    name: "parte 1",
    landmarks: [
  {
    "x": 0.24064,
    "y": 0.36909,
    "z": 0
  },
  {
    "x": 0.29187,
    "y": 0.38558,
    "z": 0.01068
  },
  {
    "x": 0.33383,
    "y": 0.36708,
    "z": 0.01836
  },
  {
    "x": 0.36244,
    "y": 0.3594,
    "z": 0.01951
  },
  {
    "x": 0.38776,
    "y": 0.35716,
    "z": 0.01958
  },
  {
    "x": 0.36359,
    "y": 0.27181,
    "z": 0.03525
  },
  {
    "x": 0.4096,
    "y": 0.24042,
    "z": 0.03098
  },
  {
    "x": 0.44057,
    "y": 0.22145,
    "z": 0.02226
  },
  {
    "x": 0.46723,
    "y": 0.20275,
    "z": 0.01487
  },
  {
    "x": 0.36184,
    "y": 0.25484,
    "z": 0.01873
  },
  {
    "x": 0.41629,
    "y": 0.21635,
    "z": 0.01588
  },
  {
    "x": 0.45233,
    "y": 0.19351,
    "z": 0.00627
  },
  {
    "x": 0.48296,
    "y": 0.17371,
    "z": -0.00204
  },
  {
    "x": 0.35132,
    "y": 0.24007,
    "z": -0.00083
  },
  {
    "x": 0.40502,
    "y": 0.20019,
    "z": -0.00632
  },
  {
    "x": 0.44097,
    "y": 0.17879,
    "z": -0.01472
  },
  {
    "x": 0.47069,
    "y": 0.15889,
    "z": -0.02163
  },
  {
    "x": 0.33383,
    "y": 0.22735,
    "z": -0.02077
  },
  {
    "x": 0.37754,
    "y": 0.19142,
    "z": -0.02695
  },
  {
    "x": 0.40795,
    "y": 0.17165,
    "z": -0.02999
  },
  {
    "x": 0.43697,
    "y": 0.15281,
    "z": -0.03314
  }
    ]
  },
  {
    name: "parte 2",
    landmarks: [
    {
      "x": 0.09485,
      "y": 0.72262,
      "z": 0
    },
    {
      "x": 0.14719,
      "y": 0.69806,
      "z": -0.0312
    },
    {
      "x": 0.18009,
      "y": 0.63455,
      "z": -0.04078
    },
    {
      "x": 0.19534,
      "y": 0.56921,
      "z": -0.0476
    },
    {
      "x": 0.20814,
      "y": 0.51403,
      "z": -0.054
    },
    {
      "x": 0.16157,
      "y": 0.54439,
      "z": -0.01612
    },
    {
      "x": 0.17424,
      "y": 0.4755,
      "z": -0.0345
    },
    {
      "x": 0.17848,
      "y": 0.42784,
      "z": -0.05146
    },
    {
      "x": 0.18085,
      "y": 0.38471,
      "z": -0.06403
    },
    {
      "x": 0.13163,
      "y": 0.52637,
      "z": -0.01292
    },
    {
      "x": 0.14495,
      "y": 0.4397,
      "z": -0.02957
    },
    {
      "x": 0.15237,
      "y": 0.38128,
      "z": -0.04635
    },
    {
      "x": 0.15898,
      "y": 0.33034,
      "z": -0.05862
    },
    {
      "x": 0.10124,
      "y": 0.52705,
      "z": -0.01442
    },
    {
      "x": 0.11034,
      "y": 0.44411,
      "z": -0.03255
    },
    {
      "x": 0.11722,
      "y": 0.38918,
      "z": -0.04786
    },
    {
      "x": 0.12382,
      "y": 0.34157,
      "z": -0.05797
    },
    {
      "x": 0.07015,
      "y": 0.54116,
      "z": -0.01892
    },
    {
      "x": 0.07643,
      "y": 0.47827,
      "z": -0.03607
    },
    {
      "x": 0.08257,
      "y": 0.435,
      "z": -0.04665
    },
    {
      "x": 0.09011,
      "y": 0.39363,
      "z": -0.05388
    }
  ]
  }
  ]);

// Conexiones de la mano
const HAND_CONNECTIONS = [
  [0,1],[1,2],[2,3],[3,4], [0,5],[5,6],[6,7],[7,8],
  [0,9],[9,10],[10,11],[11,12], [0,13],[13,14],[14,15],[15,16],
  [0,17],[17,18],[18,19],[19,20], [0,17],[5,9],[9,13],[13,17]
];

function drawLandmarks(ctx, landmarks, color = '#00FF00', radius = 3) {
  for (const point of landmarks) {
    ctx.beginPath();
    ctx.arc(point.x * ctx.canvas.width, point.y * ctx.canvas.height, radius, 0, 2 * Math.PI);
    ctx.fillStyle = color;
    ctx.fill();
  }
}

function drawConnectors(ctx, landmarks, connections, color = '#FF0000', lineWidth = 2) {
  for (const [start, end] of connections) {
    const p1 = landmarks[start];
    const p2 = landmarks[end];
    ctx.beginPath();
    ctx.moveTo(p1.x * ctx.canvas.width, p1.y * ctx.canvas.height);
    ctx.lineTo(p2.x * ctx.canvas.width, p2.y * ctx.canvas.height);
    ctx.strokeStyle = color;
    ctx.lineWidth = lineWidth;
    ctx.stroke();
  }
}

async function initHandDetector() {
  const vision = await FilesetResolver.forVisionTasks(
    "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@latest/wasm"
  );
  handLandmarker = await HandLandmarker.createFromOptions(vision, {
    baseOptions: {
      modelAssetPath: "https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task",
      delegate: "GPU"
    },
    numHands: 2,
    runningMode: "VIDEO"
  });
  console.log("Detector listo");
}

function detectAndDraw() {
  if (!handLandmarker || !video.value || !canvas.value) return;

  const now = Date.now();
  const detections = handLandmarker.detectForVideo(video.value, now);

  // Preparar canvas para dibujar
  const ctx = canvas.value.getContext('2d');
  if (!ctx) return;
  ctx.clearRect(0, 0, canvas.value.width, canvas.value.height);

  if (detections.landmarks && detections.landmarks.length > 0) {
    // Guardar landmarks actuales (para reconocimiento y botón copiar)
    currentLandmarks.value = detections.landmarks[0];

    // ========== DIBUJAR LA MANO (puntos y líneas) ==========
    // Dibujar conexiones (líneas) primero
    drawConnectors(ctx, currentLandmarks.value, HAND_CONNECTIONS, '#FF0000', 3);
    // Dibujar puntos (landmarks) encima
    drawLandmarks(ctx, currentLandmarks.value, '#00FF00', 4);

    // ========== RECONOCIMIENTO (comparar con poses guardadas) ==========
    if (savedPoses.value.length > 0) {
      const result = findClosestPose(currentLandmarks.value, savedPoses.value);
      if (result && result.distance < 0.15) {
        if (lastMatch !== result.pose.name) {
          recognizedPose.value = result.pose.name;
          lastMatch = result.pose.name;
          
        }
      } else {
        if (lastMatch !== null) {
          recognizedPose.value = '';
          lastMatch = null;

        }
      }
    }
  } else {
    currentLandmarks.value = null;
    // Opcional: limpiar canvas si no hay mano (ya se limpió al inicio)
  }

  requestAnimationFrame(detectAndDraw);
}

function startCamera() {
  navigator.mediaDevices.getUserMedia({ video: true })
    .then(stream => {
      video.value.srcObject = stream;
      video.value.addEventListener('loadeddata', () => {
        canvas.value.width = video.value.videoWidth;
        canvas.value.height = video.value.videoHeight;
        detectAndDraw();
      });
    })
    .catch(err => console.error('Error de cámara:', err));
}

onMounted(async () => {
  await initHandDetector();
  startCamera();
});

onBeforeUnmount(() => {
  if (animationId) cancelAnimationFrame(animationId);
  if (handLandmarker) handLandmarker.close();
  if (video.value?.srcObject) {
    video.value.srcObject.getTracks().forEach(track => track.stop());
  }
});

// lo de arriba funciona aca hacemos jocha
// Normaliza los landmarks restando la posición de la muñeca (punto 0)
function normalizeLandmarks(landmarks) {
  if (!landmarks || landmarks.length === 0) return null;
  const wrist = landmarks[0];
  // Calcular la distancia de la muñeca a la punta del dedo medio (punto 12)
  const middleTip = landmarks[12];
  const dx = middleTip.x - wrist.x;
  const dy = middleTip.y - wrist.y;
  const dz = middleTip.z - wrist.z;
  const handSize = Math.sqrt(dx*dx + dy*dy + dz*dz);
  
  return landmarks.map(p => ({
    x: (p.x - wrist.x) / handSize,
    y: (p.y - wrist.y) / handSize,
    z: (p.z - wrist.z) / handSize
  }));
}
function comparePoses(landmarks1, landmarks2) {
  if (!landmarks1 || !landmarks2 || landmarks1.length !== landmarks2.length) {
    return Infinity;
  }
  let sumSq = 0;
  for (let i = 0; i < landmarks1.length; i++) {
    const dx = landmarks1[i].x - landmarks2[i].x;
    const dy = landmarks1[i].y - landmarks2[i].y;
    const dz = landmarks1[i].z - landmarks2[i].z;
    sumSq += dx*dx + dy*dy + dz*dz;
  }
  // Raíz cuadrada de la media de cuadrados (RMSE)
  return Math.sqrt(sumSq / landmarks1.length);
}
// Devuelve la pose guardada más cercana y su distancia
function findClosestPose(currentLandmarks, savedPosesArray) {
  if (!currentLandmarks || savedPosesArray.length === 0) return null;
  
  const currentNorm = normalizeLandmarks(currentLandmarks);
  let minDistance = Infinity;
  let bestMatch = null;
  
  for (const pose of savedPosesArray) {
    // Normalizar también la pose guardada (asumiendo que sus landmarks ya están crudos, sin normalizar)
    const poseNorm = normalizeLandmarks(pose.landmarks);
    const distance = comparePoses(currentNorm, poseNorm);
    if (distance < minDistance) {
      minDistance = distance;
      bestMatch = pose;
    }
  }
  
  return { pose: bestMatch, distance: minDistance };
}

function copyCurrentPose() {
  if (!currentLandmarks.value) {
    alert('No hay mano detectada');
    return;
  }

  // Extraer solo los landmarks (x, y, z) con 5 decimales
  const landmarksData = currentLandmarks.value.map(p => ({
    x: Number(p.x.toFixed(5)),
    y: Number(p.y.toFixed(5)),
    z: Number(p.z.toFixed(5))
  }));

  const jsonString = JSON.stringify(landmarksData, null, 2);

  navigator.clipboard.writeText(jsonString)
    .then(() => alert('Pose copiada al portapapeles como JSON'))
    .catch(() => {
      console.log('Copia manual:\n', jsonString);
      alert('Copia manual desde consola (F12)');
    });
}

watch(recognizedPose, (nuevaPose) => {
  if (complete.value) return;
  if (etapa.value === 1) {
    if (nuevaPose !== "parte 1") {
      fail1.value = true;
    } else if (nuevaPose === "parte 1") {
      pass1.value = true;
      fail1.value = false;
      etapa.value = 2;  // avanzar
    }
  } 
  else if (etapa.value === 2) {
    if (nuevaPose === "parte 2") {
      pass2.value = true;
      fail2.value = false;
      complete.value = true;
      // Aquí puedes llamar a completarLeccion()
    } else {
      fail2.value = true;
      pass2.value = false;
      console.log("Fallo en parte 2");
    }
  }
});

function retryLesson() {
  fail1.value = null;
  fail2.value = false;
  pass1.value = false;
  pass2.value = false;
  complete.value = false;
  etapa.value = 1;
}
</script>

<template>
  <div class="flex flex-col">
    <div class="bg-cyan-500 p-5 text-2xl text-white font-bold grid grid-cols-2 items-center pl-20">
      <div>Widen Arauz</div>
      <div class="flex justify-around items-center">
        <div class="flex items-end space-x-2 font-bold text-xl cursor-pointer select-none">
          <span>Modulo</span>
          <span><svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="size-6">
  <path stroke-linecap="round" stroke-linejoin="round" d="m19.5 8.25-7.5 7.5-7.5-7.5" />
</svg>
</span>
        </div>
        <div class="flex items-end space-x-2 font-bold text-xl cursor-pointer select-none">
          <span>Clase</span>
          <span><svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="size-6">
  <path stroke-linecap="round" stroke-linejoin="round" d="m19.5 8.25-7.5 7.5-7.5-7.5" />
</svg>
</span>
        </div>
        <div class="h-10 w-10">
          <img src="/src/assets/pp.png" class="w-full h-full object-cover rounded-full border border-white" alt="">
        </div>
      </div>
    </div>
  </div>
  <div class="mx-40 mt-10 flex flex-col space-y-5">
    <div class="p-5 flex bg-cyan-500 rounded">
        <div class="flex-1 font-bold text-xl text-center text-white">Modulo 1</div>
        <div>
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" class="size-5 cursor-pointer text-white"><path fill-rule="evenodd" d="M5.22 8.22a.75.75 0 0 1 1.06 0L10 11.94l3.72-3.72a.75.75 0 1 1 1.06 1.06l-4.25 4.25a.75.75 0 0 1-1.06 0L5.22 9.28a.75.75 0 0 1 0-1.06Z" clip-rule="evenodd" /></svg>
    </div>
    </div>
    <div class="relative bg-gray-100 rounded flex flex-col space-y-10 justify-around p-5">
      <div class="flex justify-around items-center">
        <div class="relative w-96 h-64 justify-center items-center flex rounded">
          <video ref="video" autoplay playsinline></video>
          <canvas ref="canvas" class="absolute top-0 left-0 w-96 h-64"></canvas>
          <div class="absolute bottom-2 left-2 bg-black bg-opacity-50 text-white text-sm px-2 py-1 rounded">
            {{ recognizedPose ? `Seña: ${recognizedPose}` : 'No seña reconocida' }}
          </div>
        </div>
          <!-- <button class="rounded border border-black" @click="copyPoseAsJSON">Copiar pose como JSON</button> -->
        <div class="flex space-x-5">
          <div class="flex flex-col items-center space-y-5">
            <img class="object-cover w-80 h-96 justify-center items-center flex rounded" src="/src/assets/hola1.jpeg" alt="Instructivo">
            <p>Parte 1</p>
          </div>
          <div class="flex flex-col items-center space-y-5">
            <img class="object-cover w-80 h-96 justify-center items-center flex rounded" src="/src/assets/hola2.jpeg" alt="Instructivo">
            <p>Parte 2</p>
          </div>
        </div>
      </div>
      <div class="bg-cyan-500 text-white rounded w-full flex flex-col space-y-2 justify-between pb-5">
        <div class="m-10 rounded bg-gray-100 text-black font-bold text-xl p-5 flex items-center"> <span v-if="!complete">Traduce esta oración: Hola</span> 
          <span v-if="fail1" class="ml-2">(Esperando la primera parte)</span>
          <span v-if="pass1 && pass2===false" class="ml-2">(Esperando la segunda parte)</span>
          <span v-if="complete" class="ml-2 flex space-x-2 items-center text-green-700"><span>Lección completada!</span>
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="size-6"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75 11.25 15 15 9.75M21 12c0 1.268-.63 2.39-1.593 3.068a3.745 3.745 0 0 1-1.043 3.296 3.745 3.745 0 0 1-3.296 1.043A3.745 3.745 0 0 1 12 21c-1.268 0-2.39-.63-3.068-1.593a3.746 3.746 0 0 1-3.296-1.043 3.745 3.745 0 0 1-1.043-3.296A3.745 3.745 0 0 1 3 12c0-1.268.63-2.39 1.593-3.068a3.745 3.745 0 0 1 1.043-3.296 3.746 3.746 0 0 1 3.296-1.043A3.746 3.746 0 0 1 12 3c1.268 0 2.39.63 3.068 1.593a3.746 3.746 0 0 1 3.296 1.043 3.746 3.746 0 0 1 1.043 3.296A3.745 3.745 0 0 1 21 12Z" /></svg>
          <button @click="retryLesson" class="cursor-pointer ml-10 transform text-white bg-amber-500 border border-amber-500 p-2 hover:text-amber-500 hover:bg-transparent hover:scale-105 rounded">Reintentar ?</button>
        </span>
        </div>
        <div class="mx-10 p-10 rounded flex justify-center space-x-10 bg-gray-100 text-black">
          <div class="flex flex-col">
            <p v-if="pass1" class="text-4xl font-bold text-green-700">HO</p>
            <div v-if="pass1" class="w-full h-1 bg-green-700 mt-2"></div>
          </div>
          <div>
            <p v-if="pass2" class="text-4xl font-bold text-green-700">LA</p>
            <div v-if="pass2" class="w-full h-1 bg-green-700 mt-2"></div>
          </div>
        </div>
      </div>
      <button v-if="complete" class="absolute top-50 right-10 bg-amber-500 p-2 border border-white rounded-full text-white cursor-pointer">
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" class="size-5"><path fill-rule="evenodd" d="M3 10a.75.75 0 0 1 .75-.75h10.638L10.23 5.29a.75.75 0 1 1 1.04-1.08l5.5 5.25a.75.75 0 0 1 0 1.08l-5.5 5.25a.75.75 0 1 1-1.04-1.08l4.158-3.96H3.75A.75.75 0 0 1 3 10Z" clip-rule="evenodd" /></svg>
      </button>
      <button v-if="!complete" class="absolute top-50 right-10 bg-white p-2 border border-amber-500 rounded-full text-amber-500 cursor-pointer">
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" class="size-5"><path fill-rule="evenodd" d="M3 10a.75.75 0 0 1 .75-.75h10.638L10.23 5.29a.75.75 0 1 1 1.04-1.08l5.5 5.25a.75.75 0 0 1 0 1.08l-5.5 5.25a.75.75 0 1 1-1.04-1.08l4.158-3.96H3.75A.75.75 0 0 1 3 10Z" clip-rule="evenodd" /></svg>
      </button>
    </div>
  </div>
  
</template>
