# Shaders

Started from 1.7.1, Saddy will support shaders if OpenGL version larger than 3.0. To support them two new classes are introduced, sad::Shader, which stores shader  programs and compiles them, and sad::ShaderFunction (sad::FontShaderFunction for fonts), which is used to set uniforms and change uniform variable in shaders. sad::ShaderFunction stores a reference to sad::Shader, thus allowing to use the same shader with several functions (an having several separate states). You also can share sad::ShaderFunction between nodes.

## Relations between nodes and shaders.