# hanbok-brew Crepes
MY FIRST PROJECT 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hanbok Brew & Crepes</title>
    <style>
        body {
            margin: 0;
            font-family: 'Arial', sans-serif;
            background: linear-gradient(to bottom, #FFB6C1, #FFFFFF, #ADD8E6);
            color: #333;
        }
        #canvas {
            width: 100vw;
            height: 100vh;
        }
        .nav {
            position: absolute;
            top: 20px;
            left: 20px;
            z-index: 10;
        }
        .nav a {
            color: #ADD8E6;
            margin: 0 10px;
            text-decoration: none;
            font-weight: bold;
        }
        .welcome {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            text-align: center;
            color: white;
            font-size: 2em;
            z-index: 10;
        }
    </style>
</head>
<body>
    <div class="nav">
        <a href="#home">Home</a>
        <a href="#menu">Menu</a>
        <a href="#order">Order</a>
        <a href="#about">About</a>
    </div>
    <div class="welcome">
        <h1>Welcome to Hanbok Brew & Crepes!</h1>
        <p>Cute, cozy vibes with Moroccan charm and Korean inspiration.</p>
    </div>
    <canvas id="canvas"></canvas>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script>
        // Three.js setup for 3D scene
        const scene = new THREE.Scene();
        const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        const renderer = new THREE.WebGLRenderer({ canvas: document.getElementById('canvas') });
        renderer.setSize(window.innerWidth, window.innerHeight);

        // Add a 3D coffee cup (example model)
        const geometry = new THREE.CylinderGeometry(0.5, 0.5, 1, 32);
        const material = new THREE.MeshLambertMaterial({ color: 0x8B4513 }); // Brown for coffee
        const cup = new THREE.Mesh(geometry, material);
        scene.add(cup);

        // Add lighting
        const light = new THREE.DirectionalLight(0xffffff, 1);
        light.position.set(1, 1, 1);
        scene.add(light);

        camera.position.z = 5;

        // Animation loop
        function animate() {
            requestAnimationFrame(animate);
            cup.rotation.y += 0.01; // Rotate cup
            renderer.render(scene, camera);
        }
        animate();

        // Resize handler
        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });
    </script>
</body>
</html>
