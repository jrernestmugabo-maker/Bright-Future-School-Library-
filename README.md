# Bright-Future-School-Library-
It's a digital library related with science and technology 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BRIGHT FUTURE SCHOOL LIBRARY</title>

<style>

body{
  margin:0;
  font-family: 'Segoe UI', sans-serif;
  background:#f4f6f9;
}

/* HEADER */
header{
  background:linear-gradient(90deg,#002147,#004080);
  color:white;
  padding:20px;
  text-align:center;
  position:relative;
}

header h1{
  margin:0;
}

.search-box{
  position:absolute;
  right:20px;
  top:25px;
}

.search-box input{
  padding:7px;
  border:none;
  border-radius:5px;
}

/* NAVIGATION */
nav{
  background:white;
  display:flex;
  justify-content:center;
  gap:20px;
  padding:15px;
  box-shadow:0 2px 5px rgba(0,0,0,0.1);
}

nav a{
  text-decoration:none;
  color:#002147;
  font-weight:bold;
  transition:0.3s;
}

nav a:hover{
  color:#0073e6;
}

/* MAIN */
.container{
  padding:30px;
}

.section{
  background:white;
  padding:20px;
  margin-bottom:20px;
  border-radius:10px;
  box-shadow:0 3px 8px rgba(0,0,0,0.08);
  transition:0.3s;
}

.section:hover{
  transform:translateY(-5px);
}

video{
  width:100%;
  border-radius:10px;
}

/* BUTTON */
.btn{
  background:#002147;
  color:white;
  padding:10px 15px;
  border:none;
  border-radius:5px;
  cursor:pointer;
}

.btn:hover{
  background:#004080;
}

/* ADMIN */
.admin{
  background:#e6f2ff;
  border-left:5px solid #002147;
}

/* FOOTER */
footer{
  background:#002147;
  color:white;
  text-align:center;
  padding:15px;
  margin-top:20px;
}

/* RESPONSIVE */
@media(max-width:768px){
  nav{
    flex-direction:column;
    align-items:center;
  }

  .search-box{
    position:static;
    margin-top:10px;
  }
}

</style>
</head>

<body>

<header>
  <h1>BRIGHT FUTURE SCHOOL LIBRARY</h1>
  <div class="search-box">
    <input type="text" id="searchInput" placeholder="Search..." onkeyup="searchContent()">
  </div>
</header>

<nav>
  <a href="#library">Library</a>
  <a href="#videos">Science & Technology Videos</a>
  <a href="#exams">National Exams</a>
  <a href="#qa">Q & A</a>
  <a href="#others">Others</a>
  <a href="#download">Download</a>
</nav>

<div class="container">

  <div class="section">
    <h2>Hi, welcome my scientific!</h2>
    <video controls>
      <source src="video.mp4" type="video/mp4">
    </video>
    <p>This platform helps students access books, science videos, and national examination papers (P6, S3, S6).</p>
  </div>

  <div class="section" id="library">
    <h3>📚 Library</h3>
    <p>Access digital books and learning materials.</p>
  </div>

  <div class="section" id="videos">
    <h3>🎥 Science & Technology Videos</h3>
    <p>Watch educational videos related to science and innovation.</p>
  </div>

  <div class="section" id="exams">
    <h3>📝 National Examination Papers (P6, S3, S6)</h3>
    <p>Download past national exam papers.</p>
  </div>

  <div class="section" id="qa">
    <h3>❓ Question & Answer</h3>
    <p>Students can ask and answer academic questions.</p>
  </div>

  <div class="section" id="others">
    <h3>➕ Others</h3>
    <p>More educational resources.</p>
  </div>

  <div class="section" id="download">
    <h3>📥 Download Section</h3>
    <button class="btn">Download Materials</button>
  </div>

  <div class="section admin">
    <h3>🔐 Admin Panel</h3>
    <p>Admin can upload new books, videos, and exam papers.</p>
    <button class="btn">Add New Content</button>
  </div>

</div>

<footer>
  Admin: MUGABO Ernest from ACEJ Karama TSS
</footer>

<script>
function searchContent(){
  let input=document.getElementById("searchInput").value.toLowerCase();
  let sections=document.getElementsByClassName("section");

  for(let i=0;i<sections.length;i++){
    if(sections[i].innerText.toLowerCase().includes(input)){
      sections[i].style.display="block";
    }else{
      sections[i].style.display="none";
    }
  }
}
</script>

</body>
</html>
