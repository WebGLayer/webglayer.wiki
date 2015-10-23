The library is based on JavaScript and several WebGL shaders. The shaders are loaded dynamically through HTTP request therefore a HTTP server is needed to run the app. To use the library you need to copy the shader folder shipped with WebGLayer to the sub-folder of your application. Once you are done you can use the relative URL to the shader directory to instantiate the WGL object.

```js
WGL = new WGL(number_of_records,url_to_shader_dir, mapdivid);	
```