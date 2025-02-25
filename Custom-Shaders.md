## Shader files

Shaders are stored in `.fx` files in `assets\shaders`. Ignore the `.txt` files, they are used after compilation in the editor.

## Shaders

All shaders are written in HLSL (i think). All of my default shaders are fragment. I don't think that you can make a vertex shader but you can try if you want.

To make your own shader take the `default.fx` which is a default shader that does nothing and start from there.

## User Variable (Parameter)

If you want to take input from the user (the effect parameter in the editor) you nedd to specify an external variable in the shader.
`extern float UserVariable;`

Then you can freely use it in your fragment shader to alter its behaviour.

If you want your effect parameter to be as a slider then you need to define its constraints.
Put this line as the first line of the shader:
`// QMEDITOR USER VARIABLE 0.0 10.0`
First and the second values are min and max of the parameter.

## Compilation errors

When you load your shader into the editor it can crash if your shader is written badly. Check the `logs\session.log` for shader compilation errors and try to fix it.

## Usage

When you are done just put the shader into the folder and you can load it into the editor.