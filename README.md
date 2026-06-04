# Students-helper
Very useful 
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Diploma Student Hub</title>

<style>
body{
font-family:Arial,sans-serif;
margin:0;
background:#f5f5f5;
}

header{
background:#2196F3;
color:white;
padding:15px;
text-align:center;
}

.container{
padding:15px;
}

.card{
background:white;
padding:15px;
margin-bottom:15px;
border-radius:10px;
box-shadow:0 2px 5px rgba(0,0,0,0.2);
}

input,button{
width:100%;
padding:10px;
margin-top:10px;
}

button{
background:#2196F3;
color:white;
border:none;
border-radius:5px;
}

footer{
text-align:center;
padding:10px;
background:#ddd;
}
</style>
</head>

<body>

<header>
<h1>Diploma Student Hub</h1>
<p>Developed by Chethan Chari</p>
</header>

<div class="container">

<div class="card">
<h2>Attendance Calculator</h2>
<input type="number" id="attended" placeholder="Classes Attended">
<input type="number" id="total" placeholder="Total Classes">
<button onclick="calc()">Calculate</button>
<p id="result"></p>
</div>

<div class="card">
<h2>Notes Sharing</h2>
<p>Upload and share notes with classmates.</p>
</div>

<div class="card">
<h2>Timetable</h2>
<p>Add your class schedule here.</p>
</div>

<div class="card">
<h2>Placement Preparation</h2>
<ul>
<li>Aptitude Practice</li>
<li>Interview Questions</li>
<li>Resume Tips</li>
</ul>
</div>

<div class="card">
<h2>AI Study Assistant</h2>
<button onclick="window.open('https://chatgpt.com')">
Ask AI
</button>
</div>

</div>

<footer>
© 2026 Diploma Student Hub
</footer>

<script>
function calc(){
let a=document.getElementById("attended").value;
let t=document.getElementById("total").value;

let p=(a/t)*100;
document.getElementById("result").innerHTML=
"Attendance: "+p.toFixed(2)+"%";
}
</script>

</body>
</html>
