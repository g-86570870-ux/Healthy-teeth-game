<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="UTF-8" />

<title>Healthy Teeth Head Tilt Challenge</title>

<style>

&#x20; body { 

&#x20;   margin:0; 

&#x20;   display:flex; 

&#x20;   justify-content:center; 

&#x20;   align-items:center; 

&#x20;   height:100vh; 

&#x20;   background:#f4f8ff; 

&#x20;   font-family:"Nunito", sans-serif;

&#x20; }

&#x20; #screen { text-align:center; width:90%; max-width:900px; }

&#x20; .hidden { display:none; }

&#x20; .food-img { width:300px; height:300px; object-fit:contain; }

&#x20; .btn { 

&#x20;   background:#4fc3f7; color:#fff; padding:15px 30px; 

&#x20;   border-radius:20px; font-size:24px; cursor:pointer; 

&#x20;   border:none; margin-top:20px;

&#x20; }

&#x20; #progress { height:20px; background:#ddd; border-radius:10px; margin:20px; }

&#x20; #progress-bar { height:100%; width:0%; background:#4caf50; border-radius:10px; }

&#x20; #feedback { font-size:40px; margin-top:20px; height:50px; }

&#x20; .stars {

&#x20;   animation: pop 0.5s ease;

&#x20; }

&#x20; @keyframes pop { 

&#x20;   0% { transform:scale(0); opacity:0; } 

&#x20;   100% { transform:scale(1); opacity:1; }

&#x20; }

</style>

</head>

<body>



<div id="screen">



&#x20; <div id="welcome-screen">

&#x20;   <h1>Healthy Teeth Head Tilt Challenge</h1>

&#x20;   <p>Use your head to pick healthy foods!</p>

&#x20;   <button class="btn" onclick="showInstructions()">Start</button>

&#x20; </div>



&#x20; <div id="instructions-screen" class="hidden">

&#x20;   <h2>How to Play</h2>

&#x20;   <p>Tilt LEFT = Good for Teeth 👍</p>

&#x20;   <p>Tilt RIGHT = Bad for Teeth 👎</p>

&#x20;   <button class="btn" onclick="startWebcam()">Activate Webcam</button>

&#x20; </div>



&#x20; <div id="calibration-screen" class="hidden">

&#x20;   <h2>Look straight at the screen</h2>

&#x20;   <p>Calibrating...</p>

&#x20;   <video id="video" width="300" autoplay></video>

&#x20; </div>



&#x20; <div id="game-screen" class="hidden">

&#x20;   <div id="progress"><div id="progress-bar"></div></div>

&#x20;   <img id="food-img" class="food-img" />

&#x20;   <div id="feedback"></div>

&#x20; </div>



&#x20; <div id="final-screen" class="hidden">

&#x20;   <h2>Great work!</h2>

&#x20;   <p id="final-score"></p>

&#x20;   <p>Your teeth are super healthy! 🦷✨</p>

&#x20; </div>



</div>



<script src="\[cdn.jsdelivr.net](https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.3)"></script>



<script>

let foods = \[

&#x20; { name:"Milk", good:true, img:"images/milk.png" },

&#x20; { name:"Cheese", good:true, img:"images/cheese.png" },

&#x20; { name:"Yogurt", good:true, img:"images/yogurt.png" },

&#x20; { name:"Apple", good:true, img:"images/apple.png" },

&#x20; { name:"Carrot", good:true, img:"images/carrot.png" },

&#x20; { name:"Fish", good:true, img:"images/fish.png" },

&#x20; { name:"Broccoli", good:true, img:"images/broccoli.png" },

&#x20; { name:"Water", good:true, img:"images/water.png" },

&#x20; { name:"Candy", good:false, img:"images/candy.png" },

&#x20; { name:"Lollipop", good:false, img:"images/lollipop.png" },

&#x20; { name:"Soda", good:false, img:"images/soda.png" },

&#x20; { name:"Chocolate bar", good:false, img:"images/chocolate.png" },

&#x20; { name:"Doughnut", good:false, img:"images/doughnut.png" },

&#x20; { name:"Ice cream", good:false, img:"images/icecream.png" },

&#x20; { name:"Gummy sweets", good:false, img:"images/gummy.png" },

&#x20; { name:"Chips", good:false, img:"images/chips.png" }

];



foods = foods.sort(() => 0.5 - Math.random()).slice(0, 12);



let index = 0;

let score = 0;

let faceLandmarker;

let webcamRunning = false;

let calibrationRoll = 0;



function showInstructions(){

&#x20; document.getElementById("welcome-screen").classList.add("hidden");

&#x20; document.getElementById("instructions-screen").classList.remove("hidden");

}



async function startWebcam(){

&#x20; document.getElementById("instructions-screen").classList.add("hidden");

&#x20; document.getElementById("calibration-screen").classList.remove("hidden");



&#x20; let video = document.getElementById("video");

&#x20; const stream = await navigator.mediaDevices.getUserMedia({ video:true });

&#x20; video.srcObject = stream;



&#x20; await loadFaceModel();

&#x20; setTimeout(calibrate, 2000);

}



async function loadFaceModel(){

&#x20; const vision = await FilesetResolver.forVisionTasks(

&#x20;   "\[cdn.jsdelivr.net](https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision/wasm)"

&#x20; );



&#x20; faceLandmarker = await FaceLandmarker.createFromOptions(

&#x20;   vision,

&#x20;   { baseOptions:{ modelAssetPath:"\[cdn.jsdelivr.net](https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision/face\_landmarker.task)" },

&#x20;     outputFaceBlendshapes:true,

&#x20;     runningMode:"VIDEO" }

&#x20; );

}



function calibrate(){

&#x20; detectFrame(true);

}



function startGame(){

&#x20; document.getElementById("calibration-screen").classList.add("hidden");

&#x20; document.getElementById("game-screen").classList.remove("hidden");

&#x20; nextQuestion();

&#x20; webcamRunning = true;

&#x20; detectFrame(false);

}



function nextQuestion(){

&#x20; if(index >= foods.length){

&#x20;   showFinal();

&#x20;   return;

&#x20; }



&#x20; let item = foods\[index];

&#x20; document.getElementById("food-img").src = item.img;

&#x20; document.getElementById("feedback").textContent = "";

&#x20; updateProgress();

}



function updateProgress(){

&#x20; let percent = (index / foods.length) \* 100;

&#x20; document.getElementById("progress-bar").style.width = percent + "%";

}



function detectFrame(isCalibrating){

&#x20; let video = document.getElementById("video");



&#x20; function frame(){

&#x20;   if(!faceLandmarker) return;

&#x20;   

&#x20;   const face = faceLandmarker.detectForVideo(video, performance.now());

&#x20;   if(face?.faceGeometry?.poseTransformationMatrix){

&#x20;     let roll = face.faceGeometry.poseTransformationMatrix.roll \* (180/Math.PI);



&#x20;     if(isCalibrating){

&#x20;       calibrationRoll = roll;

&#x20;       startGame();

&#x20;       return;

&#x20;     }



&#x20;     let relative = roll - calibrationRoll;



&#x20;     if(relative < -12) evaluate(true);  

&#x20;     if(relative > 12) evaluate(false); 

&#x20;   }

&#x20;   requestAnimationFrame(frame);

&#x20; }



&#x20; frame();

}



function evaluate(playerThinksGood){

&#x20; let correct = foods\[index].good === playerThinksGood;



&#x20; if(correct){

&#x20;   score++;

&#x20;   showFeedback("Correct! ⭐", "stars");

&#x20; } else {

&#x20;   showFeedback("Oops!", "");

&#x20; }



&#x20; index++;

&#x20; setTimeout(nextQuestion, 1000);

}



function showFeedback(text, effectClass){

&#x20; let el = document.getElementById("feedback");

&#x20; el.textContent = text;

&#x20; el.className = effectClass;

&#x20; setTimeout(()=> el.className="", 500);

}



function showFinal(){

&#x20; document.getElementById("game-screen").classList.add("hidden");

&#x20; document.getElementById("final-screen").classList.remove("hidden");

&#x20; document.getElementById("final-score").textContent =

&#x20;   `You scored ${score} out of ${foods.length}!`;

}

</script>

</body>

</html>



