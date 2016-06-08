`var walker;`
`var Exit;`

`function startmaze() {`
    `mazeArea.start();`
    `walker = new component(20, 20, "green.png", (mazeArea.canvas.width-20)/2, (mazeArea.canvas.height-20)/2);`
    `ctxx = mazeArea.context;`
    `ctx.drawImage("green.png",0,0,400,200);`
`}`