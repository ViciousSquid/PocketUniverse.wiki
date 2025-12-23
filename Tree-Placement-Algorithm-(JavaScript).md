#### Core Logic:

* Random Point: Pick a random spot on the sphere.

* Height Check: Run the exact same noise math as the shader (samplePlanetHeight) to see how high the ground is at that spot.

* Biome Masking:

1. If height < Sea Level → Discard (Don't spawn underwater).

2. If height > Snow Level → Discard (Don't spawn on peaks).


* Instancing: If valid, add a matrix to the InstancedMesh (draws thousands of trees with 1 draw call).

```javascript

function generateTrees() {
    // ... setup code ...

    while (placedTrees < actualTreeCount && attempts < maxAttempts) {
        // 1. Pick a random spherical coordinate
        const theta = treeRng() * Math.PI * 2;
        const phi = Math.acos(2 * treeRng() - 1);
        const position = new THREE.Vector3(
            Math.sin(phi) * Math.cos(theta), 
            Math.cos(phi), 
            Math.sin(phi) * Math.sin(theta)
        );

        // 2. CPU must re-run the shader math to find the ground height
        const height = samplePlanetHeight(position);
        
        // 3. Rules: No trees in ocean, no trees in snow
        if (height < oceanLevel + 0.08) continue;
        if (height > snowLevel - 0.05) continue;
        
        // 4. Calculate final 3D position
        // "heightScale" scales the noise displacement
        const surfacePosition = position.clone().multiplyScalar(
            planetRadius * (1 + height * heightScale)
        );

        // 5. Orient tree to point away from center (upVector)
        tempQuaternion.setFromUnitVectors(upVector, position);
        
        // Add to batch...
        trunkInstances.setMatrixAt(placedTrees, tempMatrix);
        placedTrees++;
    }
}
```