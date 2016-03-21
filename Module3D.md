Module3D utilises WebGL via THREE.js.

## Proposed Module3D

```JavaScript
var module = new modV.Module3D({
	info: {
		// usual info stuff
	},
	init: function(scene, camera, material, texture) {
		camera = new THREE.PerspectiveCamera(70, window.innerWidth / window.innerHeight, 1, 1000);
		camera.position.z = 400;
		
		this.geometry = new THREE.IcosahedronGeometry( 5, 0 );
		this.ico = new THREE.Mesh(this.geometry, material);
		scene.add(this.ico);
	},
	draw: function(scene, camera, material, texture, features, video, bpm, etc..) {
		this.ico.rotation.x += 0.005;
		this.ico.rotation.y += 0.01;
		var scale = 1+features.rms;
		this.ico.scale.set(scale, scale, scale);
	}
	
});
```

Within modV's global loop ```texture.needsUpdate = true;``` will be called for the ```material```.

```material``` will be:  

```JavaScript
var material = new THREE.MeshBasicMaterial({
	map: texture,
	side: THREE.DoubleSide
});
```

```texture``` will also be provided if custom materials are required.

modV will switch the scene and camera of THREE.js per Module3D instance.