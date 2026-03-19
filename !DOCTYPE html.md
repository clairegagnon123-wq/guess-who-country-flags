<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<title>Guess Who: Flags Edition</title>  
  
<style>  
body {  
    font-family: Arial;  
    background: #f7f7f7;  
    text-align: center;  
}  
  
h1 {  
    margin-top: 20px;  
}  
  
.grid {  
    display: grid;  
    grid-template-columns: repeat(5, 110px);  
    gap: 15px;  
    justify-content: center;  
    margin-top: 20px;  
}  
  
.card {  
    perspective: 1000px;  
}  
  
.inner {  
    width: 110px;  
    height: 90px;  
    position: relative;  
    transition: transform 0.5s;  
    transform-style: preserve-3d;  
    cursor: pointer;  
}  
  
.card.flipped .inner {  
    transform: rotateX(180deg);  
}  
  
.front, .back {  
    position: absolute;  
    width: 100%;  
    height: 100%;  
    border-radius: 10px;  
    backface-visibility: hidden;  
}  
  
.front {  
    background: white;  
    box-shadow: 0 2px 6px rgba(0,0,0,0.2);  
}  
  
.front img {  
    width: 100%;  
    height: 65%;  
    border-radius: 10px 10px 0 0;  
}  
  
.front p {  
    margin: 5px;  
    font-size: 12px;  
}  
  
.back {  
    background: #444;  
    transform: rotateX(180deg);  
}  
  
button {  
    margin-top: 20px;  
    padding: 10px 20px;  
    border: none;  
    border-radius: 8px;  
    background: black;  
    color: white;  
    cursor: pointer;  
}  
</style>  
</head>  
  
<body>  
  
<h1>🌍 Guess Who: Flags Edition</h1>  
<p>Tap flags to flip them down 👇</p>  
  
<div class="grid" id="grid"></div>  
  
<button onclick="resetGame()">Reset Board</button>  
  
<script>  
const countries = [  
{name:"Canada",flag:"https://flagcdn.com/w320/ca.png"},  
{name:"France",flag:"https://flagcdn.com/w320/fr.png"},  
{name:"Japan",flag:"https://flagcdn.com/w320/jp.png"},  
{name:"Brazil",flag:"https://flagcdn.com/w320/br.png"},  
{name:"Germany",flag:"https://flagcdn.com/w320/de.png"},  
{name:"Italy",flag:"https://flagcdn.com/w320/it.png"},  
{name:"India",flag:"https://flagcdn.com/w320/in.png"},  
{name:"Mexico",flag:"https://flagcdn.com/w320/mx.png"},  
{name:"UK",flag:"https://flagcdn.com/w320/gb.png"},  
{name:"USA",flag:"https://flagcdn.com/w320/us.png"},  
{name:"China",flag:"https://flagcdn.com/w320/cn.png"},  
{name:"Argentina",flag:"https://flagcdn.com/w320/ar.png"},  
{name:"South Korea",flag:"https://flagcdn.com/w320/kr.png"},  
{name:"Spain",flag:"https://flagcdn.com/w320/es.png"},  
{name:"Sweden",flag:"https://flagcdn.com/w320/se.png"},  
{name:"Norway",flag:"https://flagcdn.com/w320/no.png"},  
{name:"Turkey",flag:"https://flagcdn.com/w320/tr.png"},  
{name:"Greece",flag:"https://flagcdn.com/w320/gr.png"},  
{name:"Portugal",flag:"https://flagcdn.com/w320/pt.png"},  
{name:"Switzerland",flag:"https://flagcdn.com/w320/ch.png"}  
];  
  
const grid = document.getElementById("grid");  
  
function loadBoard() {  
    grid.innerHTML = "";  
    countries.forEach(country => {  
        const card = document.createElement("div");  
        card.className = "card";  
  
        card.innerHTML = `  
            <div class="inner">  
                <div class="front">  
                    <img src="${country.flag}">  
                    <p>${country.name}</p>  
                </div>  
                <div class="back"></div>  
            </div>  
        `;  
  
        card.onclick = () => {  
            card.classList.toggle("flipped");  
        };  
  
        grid.appendChild(card);  
    });  
}  
  
function resetGame() {  
    loadBoard();  
}  
  
loadBoard();  
</script>  
  
</body>  
</html>  
