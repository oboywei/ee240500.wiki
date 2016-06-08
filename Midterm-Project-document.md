`var walker;
var Exit;

function startmaze() {
    mazeArea.start();
    walker = new component(20, 20, "green.png", (mazeArea.canvas.width-20)/2, (mazeArea.canvas.height-20)/2);
    ctxx = mazeArea.context;
    ctx.drawImage("green.png",0,0,400,200);
}


//create a canvas that represent the whole maze plane
var mazeArea = {
    canvas : document.createElement("canvas"),
    start : function() {
        this.canvas.width = 400;
        this.canvas.height = 400;
        this.context = this.canvas.getContext("2d");
        document.body.insertBefore(this.canvas, document.body.childNodes[0]);
        this.interval = setInterval(updatemazeArea, 20);
    },
    //the mazeArea.clear method, we don't use it here. Instead, we use the clearwalker method
    clear : function(){  
        this.context.clearRect(0, 0, this.canvas.width, this.canvas.height);
    }
}

function component(width, height, img, x, y) {
    this.image = new Image();
    this.image.src = img;
    this.width = width;
    this.height = height;
    this.x = x;
    this.y = y; 
    this.speed_x = 0;
    this.speed_y = 0;
    this.trackornot = 0;

  this.update = function(){   //update the new walker's image
    ctx = mazeArea.context;
    ctx.drawImage(this.image, this.x, this.y, this.width, this.height);
  }  
  this.newPosition = function(){
    this.x += this.speed_x;
    this.y += this.speed_y;
    //preventing the walker from walking out of the canvas
    this.hitWall();
  }
  this.hitWall = function(){
  var upWall = 0;
  var downWall = mazeArea.canvas.height - this.height;
  var leftWall = 0;
  var rightWall = mazeArea.canvas.height - this.width;
  if(this.y < upWall){this.y = upWall; this.speed_y=0;}
  if(this.y > downWall){this.y = downWall; this.speed_y=0;}
  if(this.x < leftWall){this.x = leftWall; this.speed_x=0;}
  if(this.x > rightWall){this.x = rightWall; this.speed_x=0;}
  }

   //
  this.clearwalker = function(){
  mazeArea.context.clearRect(this.x, this.y, this.x+this.width, this.y+this.height);

  }
}

function updatemazeArea(){
  
        //mazeArea.clear();    //use the mazeArea.clear method(we don't use it in this case)
    walker.clearwalker();  //use the clearwalker method
    mazeArea.context.moveTo(walker.x+walker.width/2, walker.y+walker.height/2);
    walker.newPosition();
    walker.update();
    mazeArea.context.lineTo(walker.x+walker.width/2, walker.y+walker.height/2);
    mazeArea.context.stroke();
}

//track the walker's path
function track(){
    walker.trackornot = 1;
}

//testing the movement of the walker
function moveup(){
    walker.speed_y -= 1;
}
function movedown(){
    walker.speed_y += 1;
}
function moveleft(){
    walker.speed_x -= 1;
}
function moveright(){
    walker.speed_x += 1;
}
//<--


 function controll()
    {
	serverAddress=serverAddressBase+requestCounter;
	
       
	GetJsonData();

	if(!nodata){ 
		requestCounter=(requestCounter+1)%2; 
	}
	else{
		
	}
           document.getElementById("demo1").innerHTML = "d1:"+d1+", d2:"+d2+", d3:"+d3+", time:"+timecycle;
           document.getElementById("demo2").innerHTML = "d1[0]:"+d1[0]+", d2[0]:"+d2[0]+", d3[0]:"+d3[0];

        //   document.getElementById("demo3").innerHTML =  accInx;
        //   document.getElementById("demo4").innerHTML =  accIny;
         var errorcounty=0;
         var errorcountx=0;
         for(var dcount=0; dcount<samples; ++dcount){
         var ay=0;
         var ax=0;
         if(d1[dcount]>150||d1[dcount]<-150){ay = d1[dcount];}
         if(d2[dcount]>100||d2[dcount]<-100){ax = d2[dcount];}
        
         vy += ay/20000;
         vx += ax/20000;

         if(d1[dcount]<100&&d1[dcount]>-100){errorcounty+=1;}
         if(d2[dcount]<150&&d2[dcount]>-150){errorcountx+=1;}
         if(errorcounty>15){vy=0;}
         if(errorcountx>15){vx=0;}
         }
           document.getElementById("demo3").innerHTML =  "vx:"+vx;
           document.getElementById("demo4").innerHTML =  "vy:"+vy;

	setTimeout(controll,20);
    }

function walking(){
    walker.speed_x = vx;
    walker.speed_y = vy;

           document.getElementById("demo5").innerHTML = "walker.speed_x:"+walker.speed_x;
           document.getElementById("demo6").innerHTML = "walker.speed_y:"+walker.speed_y;
     
   setTimeout(walking,20);
}

   

`