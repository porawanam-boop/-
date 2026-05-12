<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fermentation Challenge</title>

<style>
    body{
        font-family: Arial, sans-serif;
        background: linear-gradient(to right,#f6d365,#fda085);
        text-align:center;
        padding:30px;
    }

    .game-box{
        background:white;
        width:70%;
        margin:auto;
        padding:30px;
        border-radius:20px;
        box-shadow:0 0 15px rgba(0,0,0,0.2);
    }

    h1{
        color:#d35400;
    }

    button{
        background:#e67e22;
        color:white;
        border:none;
        padding:12px 20px;
        margin:10px;
        border-radius:10px;
        cursor:pointer;
        font-size:16px;
    }

    button:hover{
        background:#ca6f1e;
    }

    #result{
        font-size:20px;
        margin-top:20px;
        font-weight:bold;
    }

    #score{
        font-size:22px;
        color:#c0392b;
    }
</style>
</head>

<body>

<div class="game-box">

    <h1>🧪 Fermentation Challenge 🍺</h1>

    <h2 id="question">การหมักน้ำตาลโดยยีสต์จะได้สารใด?</h2>

    <div id="choices">
        <button onclick="checkAnswer('A')">A) กรดไฮโดรคลอริก</button>
        <button onclick="checkAnswer('B')">B) เอทานอล</button>
        <button onclick="checkAnswer('C')">C) โซเดียมคลอไรด์</button>
        <button onclick="checkAnswer('D')">D) ออกซิเจน</button>
    </div>

    <div id="result"></div>

    <div id="score">คะแนน: 0</div>

</div>

<script>

let score = 0;

const questions = [
{
    question:"การหมักน้ำตาลโดยยีสต์จะได้สารใด?",
    choices:[
        "A) กรดไฮโดรคลอริก",
        "B) เอทานอล",
        "C) โซเดียมคลอไรด์",
        "D) ออกซิเจน"
    ],
    answer:"B",
    explanation:"ถูกต้อง! การหมักน้ำตาลโดยยีสต์จะได้เอทานอลและก๊าซคาร์บอนไดออกไซด์"
},

{
    question:"จุลินทรีย์ที่นิยมใช้ในการหมักแอลกอฮอล์คืออะไร?",
    choices:[
        "A) ยีสต์",
        "B) ราเขียว",
        "C) แบคทีเรียแลคโตบาซิลลัส",
        "D) สาหร่าย"
    ],
    answer:"A",
    explanation:"ถูกต้อง! ยีสต์ช่วยเปลี่ยนน้ำตาลเป็นแอลกอฮอล์"
},

{
    question:"สมการการหมักกลูโคสให้เอทานอลคือข้อใด?",
    choices:[
        "A) C6H12O6 → 2C2H5OH + 2CO2",
        "B) H2O → H2 + O2",
        "C) NaCl → Na + Cl",
        "D) CO2 + H2O → C6H12O6"
    ],
    answer:"A",
    explanation:"ถูกต้อง! กลูโคสสลายเป็นเอทานอลและคาร์บอนไดออกไซด์"
}

];

let currentQuestion = 0;

function loadQuestion(){

    document.getElementById("question").innerHTML =
        questions[currentQuestion].question;

    let buttons = document.querySelectorAll("#choices button");

    for(let i=0;i<4;i++){
        buttons[i].innerHTML = questions[currentQuestion].choices[i];
    }

    document.getElementById("result").innerHTML = "";
}

function checkAnswer(choice){

    if(choice === questions[currentQuestion].answer){

        score++;
        document.getElementById("result").innerHTML =
        "✅ " + questions[currentQuestion].explanation;

    }else{

        document.getElementById("result").innerHTML =
        "❌ ยังไม่ถูกนะ ลองใหม่ในข้อถัดไป";
    }

    document.getElementById("score").innerHTML =
    "คะแนน: " + score;

    currentQuestion++;

    if(currentQuestion < questions.length){

        setTimeout(loadQuestion,2000);

    }else{

        setTimeout(endGame,2000);
    }
}

function endGame(){

    document.querySelector(".game-box").innerHTML = `
        <h1>🎉 จบเกมแล้ว 🎉</h1>
        <h2>คะแนนรวมของคุณ = ${score} / ${questions.length}</h2>
        <p>เก่งมาก! คุณเข้าใจกระบวนการหมักและการเกิดแอลกอฮอล์แล้ว</p>

        <button onclick="location.reload()">
            เล่นอีกครั้ง
        </button>
    `;
}

</script>

</body>
</html>
