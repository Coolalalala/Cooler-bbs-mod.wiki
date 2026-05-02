# Description

Shader forms allow users to edit and run Iris shader programs in real time, enabling customizations such as deforming geometries, adding post processing effect or simulating physics.

# Usage

Each custom shader program exists as a form under the shader section. Below is the basics of utilizing them.

## Setup

First, place a model block and select one of `composite`, `G-buffer` or composite shader form. Or, just in any means get the shader form to be rendered as a form in the world. It is recommended to edit the shader form while looking at the log output, as any errors will be printed on there.

At this stage, nothing happens since the shaders are empty.

## Programming

Shader forms execute GLSL code as a shader at the desired rendering stage. For details on shader code, see [Iris Wiki](https://shaders.properties/). Shader code for each form are defined in `vertex shader`, `geometry shader` and `fragment shader`, or simply `compute shader` in the case of a compute shader form.

The composite shader form renders a full screen quad, the G-buffer shader form renders its body parts (currently supports only external models and GL vertex form), and the compute shader form invokes a compute pass.

Here are simple example shaders:

Composite vertex
``` glsl
#version 330 compatibility

out vec2 texcoord;

void main() {
  gl_Position = ftransform();
  texcoord = (gl_TextureMatrix[0] * gl_MultiTexCoord0).xy;
}
```

Composite fragment
``` glsl
#version 330 compatibility

in vec2 texcoord;
uniform sampler2D colortex0;

layout(location = 0) out vec4 color0;


void main() {
    color0 = texture(colortex0, texcoord);
}
```

G-buffer vertex
``` glsl
#version 330 compatibility

uniform mat4 gbufferProjection;

layout(location = 0) in vec4 position;
layout(location = 2) in vec2 uv;

out vec2 texcoord;

void main() {
  gl_Position = gbufferProjection * gl_ModelViewMatrix * position;
  texcoord = uv;
}
```

G-buffer fragment
``` glsl
#version 330 compatibility

in vec2 texcoord;

uniform sampler2D modelTexture;

layout(location = 0) out vec4 color0;
void main() {
    color0 = texture(modelTexture, texcoord);
    if (color0.a <= 0.) discard;
}
```

## Added uniforms

In order to incoorperate BBS into the shader code, some extra uniforms are added.

- `uniform mat4 modelPose` - transforms from eye position to view position
- `uniform mat4 modelPoseInverse` - transforms from view position to eye position

## Custom Buffers

SSBO forms and image texture forms serve as ways to store persistent data from the shader, useful for time dependent effects, for example TAA or simulations. Note that newer GLSL version is required to utilize these features, see Iris wiki ([SSBOs](https://shaders.properties/current/reference/buffers/ssbo/) and [custom images](https://shaders.properties/current/reference/buffers/custom_images/)) for more detail.