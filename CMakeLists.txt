cmake_minimum_required(VERSION 3.10)
project(bullet3_vendor CXX)

find_package(ament_cmake REQUIRED)
find_package(ament_cmake_vendor_package REQUIRED)

ament_add_default_options()

find_package(Bullet QUIET)

ament_vendor(bullet3_vendor
  SATISFIED ${BULLET_FOUND}
  VCS_URL https://github.com/bulletphysics/bullet3.git
  VCS_VERSION 3.24
  CMAKE_ARGS
    -DBUILD_BULLET2_DEMOS:BOOL=OFF
    -DBUILD_BULLET3:BOOL=ON
    -DBUILD_CLSOCKET:BOOL=OFF
    -DBUILD_CPU_DEMOS:BOOL=OFF
    -DBUILD_ENET:BOOL=OFF
    -DBUILD_EXTRAS:BOOL=OFF
    -DBUILD_OPENGL3_DEMOS:BOOL=OFF
    -DBUILD_PYBULLET:BOOL=OFF
    -DBUILD_SHARED_LIBS:BOOL=${BUILD_SHARED_LIBS}
    -DBUILD_UNIT_TESTS:BOOL=OFF
    -DUSE_GRAPHICAL_BENCHMARK:BOOL=OFF
    -DINSTALL_CMAKE_FILES:BOOL=ON
)

ament_package()
