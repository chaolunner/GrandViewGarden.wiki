[Virtual Keyboard](https://github.com/chaolunner/GrandViewGarden/blob/develop/Assets/GrandViewGarden/Scripts/Utilities/VirtualKeyboard.cs)
---

```
private void Start()
{
    var virtualKeyboard = new VirtualKeyboard();

    // Open on screen keyboard
    virtualKeyboard.ShowOnScreenKeyboard();

    // Just set on screen keyboard position and size
    //virtualKeyboard.RepositionOnScreenKeyboard(new Rect(0, 0.5f * Screen.height, Screen.width, 0.5f * Screen.height));

    // Not only set on screen keyboard position and size, but also hide on screen keyboard title bar and borders
    StartCoroutine(virtualKeyboard.AsynRepositionOnScreenKeyboard(new Rect(0, 0.5f * Screen.height, Screen.width, 0.5f * Screen.height)));

    // Close on screen keyboard
    //virtualKeyboard.HideOnScreenKeyboard();
}
```

How to get Display2 mousePosition
---

`var mousePosition = Display.RelativeMouseAt(new Vector3(Input.mousePosition.x, Input.mousePosition.y, 1));`
	
`z` mean display index, So ...

If you want to get display2 mousePosition, z = 1.

If you want to get display3 mousePosition, z = 2.
	
...