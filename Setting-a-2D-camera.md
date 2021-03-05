# Adding dynamic camera to a game.

## Starting a project

<p>In a new Monogame project, the camera is by default fixed and has a field of view the same size as the buffer.</p>
<p>To implement a moving camera, or make a camera to to follow an object, some changes are required.</p>

## Implement a moving camera.

<p>There is a variety of ways to implement a moving camera. The following method will allow us to move your camera and zoom in and out. The speed of the camera is adjusted by the zoom value.</p>
<p>[Code source](https://community.monogame.net/t/simple-2d-camera/9135)</p>

<p>Create a Camera class and add the code to it.</p>

### Short description of how the camera works.
<p>This method will update the camera position 60 times a second. To do this, we call this method in the Update() method of the game.</p>

`   public void UpdateCamera(Viewport bounds)
    {
        Bounds = bounds.Bounds;
        UpdateMatrix();

        Vector2 cameraMovement = Vector2.Zero;
        int moveSpeed;

        if (Zoom > .8f)
        {
            moveSpeed = 15;
        }
        else if (Zoom < .8f && Zoom >= .6f)
        {
            moveSpeed = 20;
        }
        else if (Zoom < .6f && Zoom > .35f)
        {
            moveSpeed = 25;
        }
        else if (Zoom <= .35f)
        {
            moveSpeed = 30;
        }
        else
        {
            moveSpeed = 10;
        }


        if (Keyboard.GetState().IsKeyDown(KeyBinds.CameraMoveUp))
        {
            cameraMovement.Y = -moveSpeed;
        }

        if (Keyboard.GetState().IsKeyDown(KeyBinds.CameraMoveDown))
        {
            cameraMovement.Y = moveSpeed;
        }

        if (Keyboard.GetState().IsKeyDown(KeyBinds.CameraMoveLeft))
        {
            cameraMovement.X = -moveSpeed;
        }

        if (Keyboard.GetState().IsKeyDown(KeyBinds.CameraMoveRight))
        {
            cameraMovement.X = moveSpeed;
        }

        previousMouseWheelValue = currentMouseWheelValue;
        currentMouseWheelValue = Mouse.GetState().ScrollWheelValue;

        if (currentMouseWheelValue > previousMouseWheelValue)
        {
            AdjustZoom(.05f);
            Console.WriteLine(moveSpeed);
        }

        if (currentMouseWheelValue < previousMouseWheelValue)
        {
            AdjustZoom(-.05f);
            Console.WriteLine(moveSpeed);
        }

        previousZoom = zoom;
        zoom = Zoom;
        if (previousZoom != zoom)
        {
            Console.WriteLine(zoom);

        }

        MoveCamera(cameraMovement);
    }`

<p>The code above needs to be refactored. It adjust the speed depending on the zoom value and change the camera position as the user's keyboard input.</p>

`private void UpdateMatrix()
    {
        Transform = Matrix.CreateTranslation(new Vector3(-Position.X, -Position.Y, 0)) *
                Matrix.CreateScale(Zoom) *
                Matrix.CreateTranslation(new Vector3(Bounds.Width * 0.5f, Bounds.Height * 0.5f, 0));
        UpdateVisibleArea();
    }`
<p>This code makes the camera movement possible by adjusting the camera's matrix, and updating the visible areas.</p>

## Implement a moving camera that follows an object.

<p>To implement this, all you need to do is to change the camera's position. The speed will be the same as the object's speed. The camera position will need to change as the object position</p>
` var position = Matrix.CreateTranslation(
                -Player.Image.Position.X - (Player.Image.SourceRect.Width / 2),
                -Player.Image.Position.Y - (Player.Image.SourceRect.Height / 2),
                0);
var offset = Matrix.CreateTranslation(640, 360, 0);
Transform = position * offset; `

## How to implement this in the project

### In the game class, we initialize the camera by passing a viewport to it. 
`public Game1()
{
    Veiwport viewport = new Viewport(//your screen size);
    Camera camera = new Camera(viewport);
} `
### To update the camera we need to call the camera update in the Update() method and specify the matrix
` public void Update(GameTime gameTime)
  {
      camera.Update(transformation Matrix: camera.Transform);   
  } 
 `

<p>There are other ways we can manipulate the camera. Like changing the view angle or even [creating a 3D view.](https://community.monogame.net/t/fixed-and-free-3d-camera-code-example/11476)</p>
