# Tutorial 18th
I made this shader using the scaling shader from lesson 9 as a base. Then I made it wildly impracticable and ugly by making the UVX and UVY values attach to RGB values for the colour of the cube and the metallic and smoothness value (also there's a UVZ to let the rgb values be fully edited). If you want to make the shader emissive change the gunk value.\
<img width="453" height="188" alt="Screenshot 2026-11-18 132555" src="https://github.com/user-attachments/assets/8046991b-a785-4f7e-98d6-31b70c283421" />\
Above is an image of the default values.\
<img width="558" height="503" alt="Screenshot 2026-11-18 132639" src="https://github.com/user-attachments/assets/50fdb617-f767-4940-9a11-ed428ebf724d" />\
Above is an image of the shader on a cube with the UVX value set to max making the cube red and weird looking.\
<img width="521" height="485" alt="Screenshot 2026-11-18 132803" src="https://github.com/user-attachments/assets/488c61c1-979d-4c9c-ad7a-eb2bc2c24f33" />\
A picture of the cube with the gunk value at 0.25.\
<img width="763" height="552" alt="Screenshot 2026-11-18 132950" src="https://github.com/user-attachments/assets/42eddc3d-deaa-4546-8ca2-10bd708d231d" />\
A picture of the shader in shader graph.\
\
Reflection:\
This shader was made entirely to be as impracticable, cumbersome and unattractive as possible and I think it went quite well in that regard. Values are connected in ways that mean it's impossible to change one part of your shader without changing another. If I were to go back and change something I'd have made there be less consistency in what values control what (for example one of the color values would use the gunk value instead of the UV values so that it's more obtuse). You may think that making a shader that is actively insufferable but if you learn how to do everything wrong then that can teach you a lot on how to do things right (or at least not do the things that you know are wrong).
