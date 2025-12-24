# Examples & Preview

<img width="400" height="250" alt="Screenshot 2025-12-04 185854" src="https://github.com/user-attachments/assets/3f362997-6730-4086-bf7f-9d625621900d" />
<img width="400" height="250" alt="Screenshot 2025-12-03 234104" src="https://github.com/user-attachments/assets/f8040001-1cd9-4ba0-988f-136d41322bae" />
<img width="400" height="250" alt="Screenshot 2025-12-03 233324" src="https://github.com/user-attachments/assets/3ebdf1bc-7411-4aac-a1d5-1728f1b90869" />

### Important note
**You need to have some knowledge of C++**

## Mesh Creation:
(as an example we're going to create a cutie Miku plush which was totaly not stolen from some free assets website)

First of all to make a mesh we need to allocate one:
```cpp
Mesh* miku = new Mesh;
```
Then, we set up the parameters we need

## Mesh Parameters
GameObject class (which Mesh class inherit) has following members:
```
┌ GameObject
|
├ name [name of the object (std::string)]
|
|           ┌ position [x,y,z (glm::vec3)]
|           |
|           ├ rotation [x,y,z (glm::vec3)]
├ transform ┤
|           ├ scale [x,y,z (glm::vec3)]
|           |
|           └ GetMatrix() [returns 3D identity matrix I guess (glm::mat4)]
|
├ Start() [runs at start, individual for every child class]
|
└ Update() [runs every frame, individual for every child class]
```
Mesh class inherit GameObject, and adds following members:
```
┌ Mesh : GameObject
|
|          ┌ ambient [(glm::vec3)]
|          |
|          ├ diffuse [(glm::vec3)]
|          |
├ material ┤ specular [(glm::vec3)]
|          |
|          ├ shininess [(float)]
|          |
|          └ shader [(Shader*)]
|
|          ┌ LoadModel(const std::string& ObjPath)
|          |
├ model    ┤ loadOBJ(const std::string& ObjPath) [loads OBJ model]
|          |
|          └ setupMesh() [sets up mesh (wow)]
|
└ Draw(Shader shader)
```
With that being said, here's an example of possible mesh parameters:
```cpp
mikuPlush->transform.position = {0, 0, 0};
mikuPlush->material.LoadTexture("resources/Models/miku/miku.png");
mikuPlush->model.loadOBJ("resources/Models/miku/miku.obj");
mikuPlush->model.setupMesh();
```
## Add Game Object
Finally, we can create a game object by calling the ``AddGameObject()`` function:
```cpp
AddGameObject(mikuPlush); 
```
At the end the code will look like this:
```cpp
Mesh* miku = new Mesh;
mikuPlush->transform.position = {0, 0, 0};
mikuPlush->material.LoadTexture("resources/Models/miku/miku.png");
mikuPlush->model.loadOBJ("resources/Models/miku/miku.obj");
mikuPlush->model.setupMesh();
AddGameObject(mikuPlush); 
```
## Congratulations! You made your first object, cool ain't it?
[Previous page](Learning-Path) [Continue](API-Reference)
