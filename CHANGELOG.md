# CHANGELOG.md

## Missing word

Changed line : https://github.com/MonoGame/docs.monogame.github.io/blame/main/articles/tutorials/building_2d_games/10_handling_input/index.md#L102

> Recall from [Chapter 01](../01_what_is_monogame/index.md) that MonoGame is a implementation **of** the XNA API.


## Wrong directory/namespace

Changed line : https://github.com/MonoGame/docs.monogame.github.io/blob/main/articles/tutorials/building_2d_games/07_optimizing_texture_rendering/index.md?plain=1#L77
Reason : the directory mentionned does not reflect the namespace and the directory in the corresponding tutorial sources (here https://github.com/MonoGame/MonoGame.Samples/tree/3.8.4/Tutorials/learn-monogame-2d/src/08-The-Sprite-Class/MonoGameLibrary) 

## Wrong highlight

https://github.com/MonoGame/docs.monogame.github.io/blob/main/articles/tutorials/building_2d_games/11_input_management/index.md?plain=1#L386

 - highlighted lines number are offset 
 - missing line removal in Update method L48-L49 and L80-82


# Things to fix

The diff is missing here https://docs.monogame.net/articles/tutorials/building_2d_games/11_input_management/index.html#updating-the-core-class but line to highlights are correct in the file.

Broken highlight here https://docs.monogame.net/articles/tutorials/building_2d_games/11_input_management/index.html#updating-the-game1-class

https://docs.monogame.net/articles/tutorials/building_2d_games/12_collision_detection/index.html#adding-collision-to-our-game
 - No highlight visible here but it is declared in md
 - A diff between the file from Chapter 11 and Chapter 12 show changes in lines 240 and 244 (but nothing to do with the chapter subjet, this is vibration) 
```diff
    private void CheckGamePadInput()
    {
        GamePadInfo gamePadOne = Input.GamePads[(int)PlayerIndex.One];

        // If the A button is held down, the movement speed increases by 1.5
        // and the gamepad vibrates as feedback to the player.
        float speed = MOVEMENT_SPEED;
        if (gamePadOne.IsButtonDown(Buttons.A))
        {
            speed *= 1.5f;
-            gamePadOne.SetVibration(1.0f, TimeSpan.FromSeconds(1));
+            GamePad.SetVibration(PlayerIndex.One, 1.0f, 1.0f);
        }
        else
        {
-            gamePadOne.StopVibration();
+            GamePad.SetVibration(PlayerIndex.One, 0.0f, 0.0f);
        }
```
