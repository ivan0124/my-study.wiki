**Source code**
```json
[
	{
		"id": "fbaf1e80.93f5e8",
		"type": "function",
		"z": "13e70a0b.b3094e",
		"name": "check version",
		"func": "function versionCompare(a, b) {\n\n  var A = a.split('.'), B = b.split('.'), ret = 0, base, sig, x, y;\n\n  for(var i = 0, n = Math.max(A.length, B.length); i < n; i++) {\n\n    x = 'undefined' == typeof A[i] ? 0 : parseInt(A[i]);\n    y = 'undefined' == typeof B[i] ? 0 : parseInt(B[i]);\n\n    base = Math.pow(10, n - i - 1);\n\n    sig = 0;\n\n    if( x < y ) { sig = -1; }\n    else if( x > y ) { sig = 1; }\n\n    ret += sig * base;\n\n  }\n\n  return ret == 0 ? 0 : ret / Math.abs(ret);\n\n};\n\nvar specVer=\"3.2.5\"\nvar ver=msg.payload.susiCommData.version;\n\nres=versionCompare(ver,specVer)\n\nif (res == 1){\n    payload=\"[OK] version(\"+ver+\") is greater than \"+specVer;\n}\nelse{\n     payload=\"[FAIL] version(\"+ver+\") is equal or smaller than \"+specVer;\n}\n\n\nreturn payload;",
		"outputs": 1,
		"noerr": 0,
		"x": 495,
		"y": 148,
		"wires": [
			[
				"b4cefabe.5b97d"
			]
		]
	}
]
```