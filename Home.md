# tiny_engine Wiki

## Contents
- Overview
- Lifecycle
  - isWindowOpen
  - update
- Scene management
  - createScene
  - addObject (three overloads)
  - deleteObject (two overloads)
  - updateScene
  - drawScene
  - setView
  - setDrawDistance
- Object manipulation
  - moveObject (two overloads)
- Lighting & environment
  - setAmbient
  - setDirLight
  - setDirLightColor
  - setPointLight
  - setPointLightColor
  - setPointLightsCount
- Input & timing
  - isKeyPressed
  - getDeltaTime
  - getFPSCount
- Window access
  - getWindow

---

## Overview
A small wrapper exposing inline helper methods that forward calls to an internal Renderer and Window. Methods are thin forwarders; renderer and window are expected to be properly initialized before use.

---

## Lifecycle

### isWindowOpen
```cpp
inline bool isWindowOpen()
```
Returns true while the window has not been flagged to close (uses glfwWindowShouldClose).

### update
```cpp
inline void update()
```
Calls glfwPollEvents(). Call every frame before rendering.

---

## Scene management

### createScene
```cpp
inline void createScene(const std::string &scene_name)
```
Creates a new scene with the given name. Behavior on duplicate names depends on the renderer implementation (overwrite/ignore/error).

### addObject (vertices + indices)
```cpp
inline void addObject(const std::string &scene_name,
                      const std::string &obj_name,
                      const std::vector<Vertex> &vertices,
                      const std::vector<uint32_t> &indices,
                      glm::mat4 pos,
                      const std::string &albedo_path = "_default",
                      const std::string &mr_path     = "_default",
                      const std::string &normal_path = "_default")
```
Adds a mesh built from raw vertices and indices to the named scene.

- vertices — vertex buffer (positions, normals, UVs, etc.).
- indices — index buffer.
- pos — model matrix (glm::mat4).
- albedo_path, mr_path, normal_path — texture paths or "_default".

Notes: vectors are copied; vertex format must match renderer expectations.

### addObject (gltf)
```cpp
inline void addObject(const std::string &scene_name,
                      const std::string &obj_name,
                      const std::string &gltf_model_path,
                      glm::mat4 pos,
                      const std::string &albedo_path = "_default",
                      const std::string &mr_path     = "_default",
                      const std::string &normal_path = "_default")
```
Loads a glTF model from file and adds it to the named scene.

- gltf_model_path — path to a .gltf file.

### addObject (Object)
```cpp
inline void addObject(const tiny_engine::Object &obj)
```
Adds an already-constructed Object (mesh + material + transform) to the renderer.

Notes: ownership semantics depend on tiny_engine::Object implementation.

### deleteObject (by scene name, object name)
```cpp
inline void deleteObject(const std::string &scene_name, const std::string &obj_name)
```
Deletes an object by scene name and object name. Thread-safe.

### deleteObject (by Object)
```cpp
inline void deleteObject(const tiny_engine::Object &obj)
```
Deletes an object by object reference/handle. Thread-safe.

### updateScene
```cpp
inline void updateScene(const std::string &scene_name)
```
Must be called after adding or changing objects before drawScene.

### drawScene
```cpp
inline void drawScene(const std::string &scene_name)
```
Renders the named scene to the currently bound window.

Notes:
- Call after updateScene if you changed objects this frame.
- Ensure view/projection matrices are set.

### setView
```cpp
inline void setView(const std::string &scene_name, glm::mat4 view)
```
Sets the camera view matrix (may be view or combined view-projection depending on renderer). Usually updated each frame.

### setDrawDistance
```cpp
inline void setDrawDistance(const std::string &scene_name, float distance)
```
Sets maximum draw distance / far plane for frustum culling.

- distance — world units (renderer-dependent).

---

## Object manipulation

### moveObject (by name)
```cpp
inline void moveObject(const std::string &scene_name,
                       const std::string &obj_name,
                       glm::mat4 model)
```
Updates the transform for the named object in the given scene. Call updateScene after moving objects before drawing.

### moveObject (by Object)
```cpp
inline void moveObject(const tiny_engine::Object &obj, glm::mat4 model)
```
Move an object reference/instance to a new transform.

---

## Lighting & environment
(All lighting functions operate per-scene)

| Function | Signature | Summary |
|---|---:|---|
| setAmbient | inline void setAmbient(const std::string &scene_name, glm::vec3 ambient) | Set ambient light color/intensity |
| setDirLight | inline void setDirLight(const std::string &scene_name, glm::vec3 dir) | Set directional light direction (should be normalized) |
| setDirLightColor | inline void setDirLightColor(const std::string &scene_name, glm::vec3 color) | Set directional light color/intensity |
| setPointLight | inline void setPointLight(const std::string &scene_name, glm::vec3 pos, uint8_t index) | Place a point light at position for a given slot index |
| setPointLightColor | inline void setPointLightColor(const std::string &scene_name, glm::vec3 color, uint8_t index) | Set color for indexed point light |
| setPointLightsCount | inline void setPointLightsCount(const std::string &scene_name, uint8_t count) | Allocate number of point light slots (may reallocate renderer resources) |

Note: point light index must be less than the count set via setPointLightsCount.

---

## Input & timing

### isKeyPressed
```cpp
inline bool isKeyPressed(int key)
```
Query whether a key is currently pressed.

- key — GLFW key code (e.g., GLFW_KEY_W).
- Return: true if pressed. For edge-triggered input, compare with previous frame state.

### getDeltaTime
```cpp
inline float getDeltaTime()
```
Returns time delta in seconds between the last two frames as calculated by the renderer.

### getFPSCount
```cpp
inline float getFPSCount()
```
Returns frames-per-second measurement from the renderer.

---

## Window access

### getWindow
```cpp
inline GLFWwindow* getWindow()
```
Returns the raw GLFWwindow pointer managed by the engine.

Notes:
- Use with care; the engine retains ownership. Do not destroy the window yourself.
- Use only for GLFW calls not wrapped by the engine.

---