# Three.js Journey - Course by Bruno Simon
## 10 - DAT GUI Debug UI
This exercise is about using dat GUI to create a debug UI for the scene.
Upon page load, the UI (top right) is closed by default. If hidden, it can be made visible by pressing the H key.
Within the UI the user can:
- Change the color of the cube
- Spin the cube
- Change the position of the cube (X, Y (elevation), Z)
- Toggle the visibility of the cube
- Toggle the wireframe of the cube

![A purple cube with a debug UI visible](./static/Project-screenshot.png)

### Setup instructions
Download [Node.js](https://nodejs.org/en/download/).
Run this followed commands:

``` bash
# Install dependencies (only the first time)
npm install

# Run the local server at localhost:8080
npm run dev

# Build for production in the dist/ directory
npm run build
```