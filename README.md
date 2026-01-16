<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Charles</title>
 
  <style>
    body{
  display:flex;
  background-color:black;
  flex-direction:column;
  align-items:center;
  background-image:url(thumbnails/mypic.jpeg);
  background-repeat: no-repeat;
  background-attachment:fixed;
  background-size: cover;
  margin:0;
  padding:0;
  height:700px;
  overflow:hidden;
  flex-grow:0;
  flex-shrink:0;
}
main{
  display:flex;
  justify-content:center;
  flex-direction:column;
  text-align:center;
  flex-wrap:wrap;
  top:0;
  background-color:rgba(255,255,255,0.2);
  color:rgba(56, 6, 97, 0.952);
  position:absolute;
  width:580px;
  box-shadow:0 0 100px gold;
  border-radius:50px;
  cursor:pointer;
  flex-grow:0;
  flex-shrink:0;

}
header{
  display:flex;
  flex-direction:column;
  align-items:center;
  flex-grow:0;
  flex-shrink:0;
  
}
h1{
  font-family:arial;
  color:rgb(42, 128, 165);
}
#profilepic{
  display:flex;
  flex:1;
  margin:0;
 
}
#profile{
position:relative;
margin:0;
flex-grow:0;
flex-shrink:0;
object-fit:contain;
}
#igicon{
  width:15px;
  height:15px;
}
nav{
  background-color:brown;
  bottom:0;
  position:fixed;
  top:0;
  left:0;
  width:205px;
  padding-left:20px;
  white-space: normal;
  overflow-wrap:break-word;
  margin-right:10px;
}

@media (max-width:725px) {
main{
flex-shrink:1;
}

}

  </style>
</head>
<body>
    
      
    
  <main>
  
  <header>
    
    
    <h1>CHARLES KINYUA</h1>
    <hr>
  </header>
  <artical id="bio">
    <details><summary>Who am I ?</summary>I am a motivated computer science student with a strong foundation in HTML5,CSS,Javascript and basic databases.I enjoy turning ideas into functional products and continuosly improving my technical skills.
      <details>
        <summary>Skills</summary>
    <ul>
      <p>Programming languages</p>
      <li><aside><p>HTML5</p></aside></li>
      <li><p>CSS</p></li>
      <li><p>Javascript</p></li>
      <li><p>SQL (basics)</p></li>
      <p>Tools</p>
      <li><p>Git & Github</p></li>
      <li><p>Vs code</p></li>
      
    </ul>
    </details>
    </details>
  </artical>
  

  
  </main>
  <nav>
      <li>📱Contact:0701136834</li><br>
      <li><a href="mailto:charleswaithaka24@gmail.com">📧E-mail:charleswaithaka24@gmail.com</a></li><br>
      <li>
        <img src="thumbnails/download (1).jpg" id="igicon">
        limitless_ckw</li>
  </nav>
  
</body>
</html>
