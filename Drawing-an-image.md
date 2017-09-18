Shapes are all well and good, but most games require images: your character, your backgrounds, etc. To draw an image we first need to add one. Download [this image](https://upload.wikimedia.org/wikipedia/commons/a/a5/Ball_icon.png) and place it in the root of your project as "ball.png"

```
import dgt;

void main()
{
    Window window = Window("Your First Window", 800, 600, WindowConfig());
    Texture ball = Texture("ball.png");
    while(window.isOpen)
    {
        window.begin(Color.white);
        window.draw(ball, 400, 300);
        window.end();
    }
}
```

You should now see the ball image near the middle of your window.

## New Lines

`window.draw(ball, 400, 300);` draws the image `ball` with the top left at the x position 400 and the y position 300.