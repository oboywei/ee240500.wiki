`<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">`
`<html xmlns="http://www.w3.org/1999/xhtml">`
`<head>`
`<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />`
`<title>Mazing</title>`

`<style>`
`canvas{`
  `border:2px solid #000000;`
  `background-color: #f1f1f1;`
`}`
`</style>`
`<script type="text/javascript" src="walkertest.js"></script>`
`<button onclick="walking()">walking</button><br>`
`</head>`

`<body onload = "startmaze()">`
`<p id = "demo1">demo1</p>`
`<p id = "demo2">demo2</p>`
`<p id = "demo3">demo3</p>`
`<p id = "demo4">demo4</p>`
`<p id = "demo5">demo5</p>`
`<p id = "demo6">demo6</p>`
`<script>`
`<!--`

    `var batch=30;`
    `var samples=batch;`
    `var timecycle=0;`
    `var requestCounter = 0;`
    `var interval = 0;`
    `var nodata = 0;`
    `var serverAddressBase = "xdata.";`
    `var serverAddress = "xdata.0"; //default file to get from server`

    `var vx=0;`
    `var vy=0; `
    `var vz=0;`

    `d1 = [];`
    `d2 = [];`
    `d3 = [];`
    
    `// Pre-pad the arrays with # of samples null values`
    `for (var i=0; i< samples; ++i) {`
        `d1.push(null);`
        `d2.push(null);`
        `d3.push(null);`
    `}`

    `var xmlHttp = createXmlHttpRequestObject();`


    `// creates XMLHttpRequest Instance`
    `function createXmlHttpRequestObject(){`

      `// will store XMLHttpRequest object`
      `// at here`
      `var xmlHttp;`

      `// works all exceprt IE6 and older  `
      `try`
      `{`
      
	`// try to create XMLHttpRequest object`
	`xmlHttp = new XMLHttpRequest();    `
      `}`
      `catch(e)`
      `{`
	`// assume IE 6 or older`
	`try`
	`{`
	  `xmlHttp = new ActiveXObject("Microsoft.XMLHTTP");`
	`}`
	`catch(e){ }`
      `}`
      
      `// return object or display error`
      `if (!xmlHttp)`
	`alert("Error creating the XMLHttpRequest Object");`
      `else`
	`return xmlHttp;`
    `}`

    `function GetJsonData()`
    `{`
      `//debug`
      `//myDiv = document.getElementById("myDivElement"); `
      `//myDiv.innerHTML += "Getting Json Data<br>"; `
      `nodata=0;`

      `if(xmlHttp)`
      `{`
	`try`
	`{`
	  `xmlHttp.open("Get", serverAddress, false);`
	  `//xmlHttp.onreadystatechange = handleRequestStateChange; //We use synchronous data transfer, so we don't need this here`
	  `xmlHttp.send(null);`
	  `try{`
		  `handleJsonData();`
	  `}`
	  `catch(err){`
	     `if(err=="no data"){`
	          `//alert('Waiting '+serverAddressBase+requestCounter);`
		  `//setTimeout(GetJsonData,10); //Try again 10ms later`
		  `nodata=1; //record status`
	     `}`
	  `}`
	`}`
	`catch(e)`
	`{`
	  `alert("Can't connect to server\n" + e.toString());`
	`}`
      `}`
    `}`

    `function handleRequestStateChange()`
    `{`
      `if (xmlHttp.readyState == 4)`
      `{`
	`if(xmlHttp.status == 200|| xmlHttp.status == 0)`
	    `{`
	      `try`
	      `{`
		`handleJsonData();`
	      `}`
	      `catch(e)`
	      `{`
		`alert("Error reading the response: " + e.toString());`
	      `}`
	    `}`
	    `else`
	    `{`
	      `alert("Problem retrieving data:\n" + xmlHttp.statusText);`
	    `}`
      
      
      `}`
      
    `}`

    `function handleJsonData()`
    `{`
      `var result = xmlHttp.responseText;`
      `if(result==''){`
        `//alert('No data from xmlhttprequest object!');`
	`throw "no data";`
      `}`
      `else{`
	      `try{`
		      `var jobject = eval("(" + result + ")");`
		      `var i=0;`
		      `if(jobject.time>timecycle){`
			      `timecycle=jobject.time;`
			      `if(jobject.xarray.length==0){`
				`throw "no data";`
			      `}`
			      `else{`
				      `for (i=0;i<jobject.xarray.length;i++)`
				      `{`
					  `//debug`
					  `//myDiv.innerHTML += jobject.xarray[i][0] + ", " + jobject.xarray[i][1] + "<br>" ;`
					  `d1[i]=jobject.xarray[i][0];`
					  `d2[i]=jobject.xarray[i][1];`
					  `d3[i]=jobject.xarray[i][2];`
					  `/*`
					  `d1.push(jobject.xarray[i][0]); `
					  `d2.push(jobject.xarray[i][1]); `
					  `d3.push(jobject.xarray[i][2]);`
					  `*/`
				      `}`
			      `}`
		      `}`
		      `else{`
			`//Do nothing`
		      `}`
	      `}`
	      `catch(e){`
		`//Retry; ignore all json errors`
	      `}`
      `}`
    `}`


  
    `controll();`

`//-->`
`</script>`

`<div style="text-align:center;width:480px;">`
  `<button onclick="moveup()">UP</button><br>`
  `<button onclick="moveleft()">LEFT</button>`
  `<button onclick="moveright()">RIGHT</button><br>`
  `<button onclick="movedown()">DOWN</button>`
`</div>`   


`</body>`  
`</html>`  
