<!DOCTYPE html>
<html lang="en">
<head>
    <title>ShapeAi</title>
    <style>*{
    box-sizing: border-box;
}
body{
    margin: 0px;
    padding: 0px;
    font: poppins;
}
#main{
    width: 100%;
    height: 50vh;
    position: relative;
}
nav{
    display: flex;
    justify-content: space-around;
    align-items: center;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    background-color: rgb(255, 255, 255);
    box-shadow:5px 10px 30px rgba(0,0,0,0.05);
    z-index: 1;
}
.logo img{
    height: 45px;
}
.menu{
    list-style: none;
    display: flex;
}
.menu li a{
    height: 40px;
    line-height: 43px;
    margin: 3px;
    padding: 0px 22px;
    display: flex;
    font-size: 0.8em;
    text-transform: uppercase;
    font-weight: 500;
    letter-spacing: 1px;
    color: gray;

}
a{
    text-decoration: none;
}
.hey{
    color: #1542b3;
    font-weight: 500;
    font-size:0.9em ;
    border-bottom: 2px solid #1542b3;
}

.image{
    width:500px;
    height: 700px;

}
.image img{
    width: 100%;
    height: 100%;
    object-fit:contain;
}
.Content{
    display: flex;
    width: 90%;
    justify-content: space-around;
    align-items: center;
    position: absolute;
    left: 50%;
    right: 50%;
    transform: translate(-50%,-50%);
}
.main-text{
    width: 500px;
}
.main-text h1{
    font-size: 3.5em;
    color: #1c2525;
    margin: 0px 0px 10px 0px;
    line-height: 60px;

}
.main-text p{
    color: gray;
}
.resume-btn{
    width: 190px;
    height: 44px;
    display: flex;
    justify-content: center;
    align-items: center;
    color: white;
    background-color: #1542b3;
    border-radius:20px ;
    box-shadow: 5px 10px 30px rgba(24,139,119,0.2);

}
.resume-btn:hover{
    background-color: #5377d3;
    transition: all ease 0.2s;
}
.menu li a:hover{
    background-color: #92a2ca;
    transition: all ease 0.2s;
}</style>
</head>
<body>
    <section id="main">
        <nav>
         <a href="#" class="logo">
             <img src="" alt="The Logo of ShapeAi">
         </a> 
         <span class="menu-space"></span>
         <ul class="menu">
             <li><a href="#">Home</a></li>
             <li><a href="#">Skills</a></li>
             <li><a href="#">Recent</a></li>
             <li><a href="#">Clints</a></li>
             <li><a href="#">Contact</a></li>
         </ul>
         <a href="#" class="hey"><strong>Say Hi!</strong></a>  
        </nav>
    </section>
    <div class="Content">
        <div class="image">
            <img src="shapeboy.png" alt="ShapeAi">
        </div>
        <div class="main-text">
            <h1>Hello, I am the <br>Student for ShapeAi</h1>
            <p>Hey in this video i will be showing you guys how to build a website using only HTML and CSS</p>
            <a href="#" class="resume-btn">See My Resume</a>
        
        </div>
    </div>
</body>
</html>