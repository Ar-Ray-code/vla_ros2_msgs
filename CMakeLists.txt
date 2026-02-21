cmake_minimum_required(VERSION 3.8)
project(vla_ros2_msgs)

if(NOT CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 17)
endif()

find_package(ament_cmake REQUIRED)
find_package(rosidl_default_generators REQUIRED)

set(action_files
  action/PromptAction.action
)

set(srv_files
  srv/RecordData.srv
)

rosidl_generate_interfaces(${PROJECT_NAME}
  ${action_files}
  ${srv_files}
)

ament_export_dependencies(rosidl_default_runtime)

ament_package()
