# Adding dynamic camera to a game.

## Starting a project

In a new Monogame project, the camera is by default fixed and has a field of view the same size as the buffer.
To implement a moving camera, or make a camera to to follow an object, some changes are required.

## Implement a moving camera.

There is a variety of ways to implement a moving camera. The following method allows us to move the camera and zoom in and out. The speed of the camera is adjusted by the zoom value.

## [Source Code and author](https://community.monogame.net/t/simple-2d-camera/9135)

Create a Camera class and add the code to it.

### Short description of how the camera works.
This method will update the camera position with every frame. To do this, we call this method in the Update() method of the game.

    public void UpdateCamera(Viewport bounds)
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
    }

The code above needs to be refactored. It adjust the speed depending on the zoom value and change the camera position by reading the keyboard input.

    private void UpdateMatrix()
    {
        Transform = Matrix.CreateTranslation(new Vector3(-Position.X, -Position.Y, 0)) *
                Matrix.CreateScale(Zoom) *
                Matrix.CreateTranslation(new Vector3(Bounds.Width * 0.5f, Bounds.Height * 0.5f, 0));
        UpdateVisibleArea();
    }
This code above is what makes the camera movement possible by adjusting the camera's matrix, and updating the visible areas.

### Understand more about how the matrix works, or how to manipulate the view [here.](http://rbwhitaker.wikidot.com/monogame-basic-matrices)

### The full code for the camera can be found here : [Source Code and author](https://community.monogame.net/t/simple-2d-camera/9135)

## Implement a moving camera that follows an object.

To implement this, all we need to do is to change the camera's position. The speed will become the object's speed and the camera position will change as the centre of the object moves.

*     private void UpdateMatrix()
*     {
*         var position = Matrix.CreateTranslation(-Player.Position.X - (Player.SourceRect.Width / 2),
*                 -Player.Position.Y - (Player.SourceRect.Height / 2), 0);
*                 var offset = Matrix.CreateTranslation(640, 360, 0);
*         Transform = position * offset; 
*     }

## How to implement this in the project

### In the game class, we initialize the camera by passing a viewport to it. 
public Game1()
{
    Viewport viewport = new Viewport(//your screen size);
    Camera camera = new Camera(viewport);
}

### To update the camera we need to call the camera update in the Update() method and specify the matrix

public void Update(GameTime gameTime)
{
    camera.Update(transformation Matrix: camera.Transform);   
} 


There are other ways we can manipulate the camera. Like changing the view angle or even [creating a 3D view](https://community.monogame.net/t/fixed-and-free-3d-camera-code-example/11476).
