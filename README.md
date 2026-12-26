# Glad with cmake

This repo is simply the latest glad loader for OpenGL 4.6 core in both debug and release. Which is controlled via the `GLAD_USE_DEBUG` option being set or the `CMAKE_BUILD_TYPE` being debug (`-DCMAKE_BUILD_TYPE=Debug`).

## Usage

- Add this project as a git submodule (or download using Cmake's `FetchContent` thing).
- Add this project add a subdirectory in your CMakeLists file (`add_subdirectory()`)
- Link your target with `glad` like so:

```cmake
target_link_libraries(my_target PRIVATE glad)
```

From there it is all standard glad:

```cpp
// example using GLFW, this is not intended to be working code :p

#include <glad/gl.h>
#include <GLFW/glfw3.h>

int main()
{
    GLFWwindow* window = glfwCreateWindow(WIDTH, HEIGHT, "[glad] GL with GLFW", NULL, NULL);
    glfwMakeContextCurrent(window);

    int version = gladLoadGL(glfwGetProcAddress);
    printf("GL %d.%d\n", GLAD_VERSION_MAJOR(version), GLAD_VERSION_MINOR(version));
}
```

## Permalinks

Here are permalinks to the generated versions of glad used in this project.

- Debug: https://gen.glad.sh/#generator=c&api=gl%3D4.6&profile=gl%3Dcore%2Cgles1%3Dcommon&options=ALIAS%2CDEBUG
- Release: https://gen.glad.sh/#generator=c&api=gl%3D4.6&profile=gl%3Dcore%2Cgles1%3Dcommon&options=ALIAS