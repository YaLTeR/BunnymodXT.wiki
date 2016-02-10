List of Bunnymod XT's console commands and variables.

### Movement
- `bxt_bhopcap` - Controls the bunnyhop speed cap. **1** means it's enabled, **0** means it's disabled. You cannot add a bhop cap if it wasn't already in a mod.
- `bxt_bhopcap_prediction` - Should be usually set to the same as `bxt_bhopcap`. Same as above, but clientside. This especially matters when you're playing on servers - set accordingly to the presence of the bhop cap on the server in order to eliminate lag.
- `bxt_autojump` - if **1**, you jump automatically when holding your jump key.
- `bxt_autojump_prediction` - Should be usually set to the same as `bxt_autojump`. Controls the autojump clientside prediction.

### Visuals
- `_bxt_min_frametime`  
Limits how high the frame rate at which the game can render. This CVar accepts a *frametime* parameter, which is the inverse of frame rate. For example, if the supplied parameter is **0.01**, then the game will not render faster than 100 FPS. If `host_framerate` is nonzero, then this does not affect the frame rate at which game physics are run: it merely affects the *rendering* frame rate. This is useful for TASing, because if `host_framerate` is large, the game will appear to speed up. This makes it hard to observe what is happening. By specifying an appropriate limit to how low the frametime can be (i.e. how high the frame rate can be), the game will render at a comfortable speed. This CVar is ignored if `_bxt_norefresh` is enabled.

- `_bxt_norefresh`  
Prevents the game from rendering anything to the screen. This can be considered a stronger version of `r_norefresh`. While the latter prevents the screen from *refreshing*, it still allows the engine to draw on the screen. With `_bxt_norefresh 1` even the drawing is disabled, resulting in even higher rendering frame rates when it is enabled. This is useful for speeding up sections when TASing to cut down on iteration times.

- `bxt_fade_remove`  
Removes all screen fades. The usefulness of this CVar is obvious: fades are annoying because you cannot see what is happening.

- `bxt_show_hidden_entities`  
Visualizes non-trigger entities that are invisible during normal gameplay but nevertheless exist. This CVar accepts **0**, **1**, **2**, or **3** as its sole parameter. The default is **0**. In general, the higher this the value, the more hidden entities will be made visible. These hidden entities may or may not be solid.

- `bxt_show_triggers`  
Visualizes trigger entities. Different trigger types are displayed in different colors. Most triggers pulsate, while inactive triggers do not and will be displayed in dimmer colors. Examples of triggers that could be inactive are push and hurt triggers.

## HUD

### General
The following settings control how certain custom elements are displayed.

- `bxt_hud`  
Controls whether the custom HUD elements should be drawn. The default is **1**.

- `bxt_hud_color`  
Specifies the color in which sprite-based custom HUD elements are drawn. The parameter may be of the format **"R G B"**, including the double quotes, where **R**, **G** and **B** are numbers between **0** and **255**. **R** is the red component, **G** is the green component, and **B** is the blue component. For instance, **"0 255 128"**. Alternatively, give an empty parameter or the text **auto** to specify the default yellowish color.

- `bxt_hud_precision`  
Specifies how many digits to be printed after the decimal mark. The default is **6**. Note that this is not the same as the number of [significant figures](https://en.wikipedia.org/wiki/Significant_figures). While it may make the user feel good, printing more than the default number of digits is most often an exercise in futility even when planning.