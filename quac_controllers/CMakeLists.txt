cmake_minimum_required(VERSION 3.18)
project(quac_controllers)

set(CMAKE_C_STANDARD 99)
set(CMAKE_CXX_STANDARD 14)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(std_msgs REQUIRED)
find_package(pluginlib REQUIRED)
find_package(controller_interface REQUIRED)

include_directories(include src)

add_library(quac_controllers SHARED
  src/wheel_monitor/wheel_monitor.cpp
)

ament_target_dependencies(quac_controllers
  rclcpp
  pluginlib
  std_msgs
  controller_interface
)

ament_export_libraries(
  quac_controllers
)

install(TARGETS quac_controllers
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION bin
)

install(FILES quac_controllers.xml
  DESTINATION share/${PROJECT_NAME}
)

pluginlib_export_plugin_description_file(controller_interface quac_controllers.xml)

ament_package()
