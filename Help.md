This is the help page for Shdr

## Summary
* [Update Modes](#upmodes)
   * [Auto Update](#upauto)
   * [ENTER Update](#upenter)
   * [Ctrl+S Update](#upctrls)
* [Available Uniforms](#unif)
* [Available Attributes](#attr)
   * [Default Vertex](#defvs)
   * [Default Fragment](#deffs)

## <a id="upmodes"></a>Update modes
### <a id="upauto"></a>Auto Update
This update mode will recompile your shaders and update the viewer upon every keystroke in the editor. Choose auto update if you would like to see your changes immediately. If you are experiencing delays or lags in this mode, please use a less demanding update mode.
 ### <a id="upenter"></a>ENTER Update
This mode will update the viewer everytime the key is used in the editor.
### <a id="upctrls"></a>Ctrl+S Update
This mode will update the viewer everytime the key combination <CTRL> and <S> is used in the editor.

## <a id="unif"></a>Available Uniforms
```
uniform mat3 normalMatrix;
uniform mat4 modelViewMatrix;
uniform mat4 projectionMatrix;
uniform vec2 resolution;
uniform float time;
```

## <a id="attr"></a>Available Attributes
```
attribute vec3 position;
attribute vec3 normal;
```
## <a id="defsh"></a>Default Shaders
### <a id="defvs"></a>Default Vertex
```
precision highp float;

attribute vec3 position;
attribute vec3 normal;

uniform mat3 normalMatrix;
uniform mat4 modelViewMatrix;
uniform mat4 projectionMatrix;

varying vec3 fNormal;
varying vec3 fPosition;

void main()
{
  fNormal = normalize(normalMatrix * normal);
  vec4 pos = modelViewMatrix * vec4(position, 1.0);
  fPosition = pos.xyz;
  gl_Position = projectionMatrix * pos;
}
```
### <a id="deffs"></a>Default Fragment
```
precision highp float;

uniform float time;
uniform vec2 resolution;

varying vec3 fPosition;
varying vec3 fNormal;

void main()
   {
   gl_FragColor = vec4(fNormal, 1.0);
}
```