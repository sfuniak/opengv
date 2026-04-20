cmake_minimum_required(VERSION 3.16)

project(opengv VERSION 1.0 LANGUAGES CXX)

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)

option(BUILD_TESTS "Build tests" ON)
option(BUILD_PYTHON "Build Python extension" OFF)

if(MSVC)
  set(BUILD_SHARED_LIBS OFF CACHE BOOL "Build shared libraries" FORCE)
else()
  option(BUILD_SHARED_LIBS "Build shared libraries" OFF)
  option(BUILD_POSITION_INDEPENDENT_CODE "Build position independent code (-fPIC)" ON)
endif()

if(NOT CMAKE_CONFIGURATION_TYPES AND NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
  set_property(CACHE CMAKE_BUILD_TYPE PROPERTY STRINGS Debug Release RelWithDebInfo MinSizeRel)
endif()

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin")
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib")
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib")

find_package(Eigen3 REQUIRED NO_MODULE)

get_target_property(EIGEN3_INCLUDE_DIRS Eigen3::Eigen INTERFACE_INCLUDE_DIRECTORIES)
set(OPENGV_EIGEN_UNSUPPORTED_INCLUDE_DIRS "")
foreach(eigen_include_dir IN LISTS EIGEN3_INCLUDE_DIRS)
  if(EXISTS "${eigen_include_dir}/unsupported")
    list(APPEND OPENGV_EIGEN_UNSUPPORTED_INCLUDE_DIRS "${eigen_include_dir}/unsupported")
  endif()
endforeach()

set(OPENGV_SOURCE_FILES
  src/absolute_pose/modules/main.cpp
  src/absolute_pose/modules/gp3p/code.cpp
  src/absolute_pose/modules/gp3p/init.cpp
  src/absolute_pose/modules/gp3p/reductors.cpp
  src/absolute_pose/modules/gp3p/spolynomials.cpp
  src/absolute_pose/modules/Epnp.cpp
  src/absolute_pose/modules/gpnp1/code.cpp
  src/absolute_pose/modules/gpnp1/init.cpp
  src/absolute_pose/modules/gpnp1/reductors.cpp
  src/absolute_pose/modules/gpnp1/spolynomials.cpp
  src/absolute_pose/modules/gpnp2/code.cpp
  src/absolute_pose/modules/gpnp2/init.cpp
  src/absolute_pose/modules/gpnp2/reductors.cpp
  src/absolute_pose/modules/gpnp2/spolynomials.cpp
  src/absolute_pose/modules/gpnp3/code.cpp
  src/absolute_pose/modules/gpnp3/init.cpp
  src/absolute_pose/modules/gpnp3/reductors.cpp
  src/absolute_pose/modules/gpnp3/spolynomials.cpp
  src/absolute_pose/modules/gpnp4/code.cpp
  src/absolute_pose/modules/gpnp4/init.cpp
  src/absolute_pose/modules/gpnp4/reductors.cpp
  src/absolute_pose/modules/gpnp4/spolynomials.cpp
  src/absolute_pose/modules/gpnp5/code.cpp
  src/absolute_pose/modules/gpnp5/init.cpp
  src/absolute_pose/modules/gpnp5/reductors.cpp
  src/absolute_pose/modules/gpnp5/spolynomials.cpp
  src/absolute_pose/modules/upnp2.cpp
  src/absolute_pose/modules/upnp4.cpp
  src/relative_pose/modules/main.cpp
  src/relative_pose/modules/fivept_nister/modules.cpp
  src/relative_pose/modules/fivept_stewenius/modules.cpp
  src/relative_pose/modules/fivept_kneip/code.cpp
  src/relative_pose/modules/fivept_kneip/init.cpp
  src/relative_pose/modules/fivept_kneip/reductors.cpp
  src/relative_pose/modules/fivept_kneip/spolynomials.cpp
  src/relative_pose/modules/sixpt/modules2.cpp
  src/relative_pose/modules/eigensolver/modules.cpp
  src/relative_pose/modules/ge/modules.cpp
  src/math/cayley.cpp
  src/math/quaternion.cpp
  src/math/arun.cpp
  src/math/Sturm.cpp
  src/math/roots.cpp
  src/math/gauss_jordan.cpp
  src/absolute_pose/methods.cpp
  src/absolute_pose/CentralAbsoluteAdapter.cpp
  src/absolute_pose/NoncentralAbsoluteAdapter.cpp
  src/absolute_pose/NoncentralAbsoluteMultiAdapter.cpp
  src/relative_pose/methods.cpp
  src/relative_pose/CentralRelativeAdapter.cpp
  src/relative_pose/CentralRelativeWeightingAdapter.cpp
  src/relative_pose/NoncentralRelativeAdapter.cpp
  src/relative_pose/CentralRelativeMultiAdapter.cpp
  src/relative_pose/NoncentralRelativeMultiAdapter.cpp
  src/triangulation/methods.cpp
  src/point_cloud/methods.cpp
  src/point_cloud/PointCloudAdapter.cpp
  src/sac_problems/absolute_pose/AbsolutePoseSacProblem.cpp
  src/sac_problems/absolute_pose/MultiNoncentralAbsolutePoseSacProblem.cpp
  src/sac_problems/relative_pose/CentralRelativePoseSacProblem.cpp
  src/sac_problems/relative_pose/NoncentralRelativePoseSacProblem.cpp
  src/sac_problems/relative_pose/RotationOnlySacProblem.cpp
  src/sac_problems/relative_pose/TranslationOnlySacProblem.cpp
  src/sac_problems/relative_pose/EigensolverSacProblem.cpp
  src/sac_problems/relative_pose/MultiCentralRelativePoseSacProblem.cpp
  src/sac_problems/relative_pose/MultiNoncentralRelativePoseSacProblem.cpp
  src/sac_problems/point_cloud/PointCloudSacProblem.cpp
  src/absolute_pose/MACentralAbsolute.cpp
  src/absolute_pose/MANoncentralAbsolute.cpp
  src/relative_pose/MACentralRelative.cpp
  src/relative_pose/MANoncentralRelative.cpp
  src/relative_pose/MANoncentralRelativeMulti.cpp
  src/point_cloud/MAPointCloud.cpp)

set(RANDOM_GENERATOR_SOURCES
  test/random_generators.cpp
  test/experiment_helpers.cpp
  test/time_measurement.cpp)

set(RANDOM_GENERATOR_HEADERS
  test/random_generators.hpp
  test/experiment_helpers.hpp
  test/time_measurement.hpp)

add_library(opengv ${OPENGV_SOURCE_FILES})
add_library(opengv::opengv ALIAS opengv)

add_library(random_generators ${RANDOM_GENERATOR_SOURCES} ${RANDOM_GENERATOR_HEADERS})

set_target_properties(opengv random_generators PROPERTIES
  VERSION ${PROJECT_VERSION}
  SOVERSION ${PROJECT_VERSION_MAJOR}
  DEBUG_POSTFIX d)

target_compile_features(opengv PUBLIC cxx_std_11)
target_compile_features(random_generators PUBLIC cxx_std_11)

target_include_directories(opengv
  PUBLIC
    $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/include>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>)

target_include_directories(opengv SYSTEM PRIVATE ${OPENGV_EIGEN_UNSUPPORTED_INCLUDE_DIRS})

target_link_libraries(opengv PUBLIC Eigen3::Eigen)
target_link_libraries(random_generators PUBLIC opengv)

if(MSVC)
  target_compile_options(opengv PRIVATE /wd4514 /wd4267 /bigobj)
  target_compile_options(random_generators PRIVATE /wd4514 /wd4267 /bigobj)
  target_compile_definitions(opengv PUBLIC _USE_MATH_DEFINES)
else()
  if(CMAKE_SYSTEM_PROCESSOR MATCHES "(arm64|ARM64|aarch64|AARCH64)")
    set(OPENGV_ARCH_FLAGS -march=armv8-a)
  elseif(CMAKE_SYSTEM_PROCESSOR MATCHES "(arm|ARM|armhf|ARMHF|armel|ARMEL)")
    set(OPENGV_ARCH_FLAGS -march=armv7-a)
  else()
    set(OPENGV_ARCH_FLAGS -march=native)
  endif()

  target_compile_options(opengv
    PRIVATE
      ${OPENGV_ARCH_FLAGS}
      -O3
      -Wall
      -Wextra
      -Wwrite-strings
      -Wno-unused-parameter
      -fno-strict-aliasing)
endif()

function(opengv_add_test test_name source_file)
  add_executable(${test_name} ${source_file})
  target_link_libraries(${test_name} PRIVATE random_generators)
  target_compile_features(${test_name} PRIVATE cxx_std_11)

  if(MSVC)
    target_compile_options(${test_name} PRIVATE /wd4514 /wd4267 /bigobj)
  endif()

  set_target_properties(${test_name} PROPERTIES DEBUG_POSTFIX d)

  add_test(NAME ${test_name}
    WORKING_DIRECTORY ${CMAKE_RUNTIME_OUTPUT_DIRECTORY}
    COMMAND ${test_name})
endfunction()

if(BUILD_TESTS)
  enable_testing()

  opengv_add_test(test_absolute_pose test/test_absolute_pose.cpp)
  opengv_add_test(test_absolute_pose_sac test/test_absolute_pose_sac.cpp)
  opengv_add_test(test_noncentral_absolute_pose test/test_noncentral_absolute_pose.cpp)
  opengv_add_test(test_noncentral_absolute_pose_sac test/test_noncentral_absolute_pose_sac.cpp)
  opengv_add_test(test_multi_noncentral_absolute_pose_sac test/test_multi_noncentral_absolute_pose_sac.cpp)
  opengv_add_test(test_relative_pose test/test_relative_pose.cpp)
  opengv_add_test(test_relative_pose_rotationOnly test/test_relative_pose_rotationOnly.cpp)
  opengv_add_test(test_relative_pose_rotationOnly_sac test/test_relative_pose_rotationOnly_sac.cpp)
  opengv_add_test(test_relative_pose_sac test/test_relative_pose_sac.cpp)
  opengv_add_test(test_noncentral_relative_pose test/test_noncentral_relative_pose.cpp)
  opengv_add_test(test_noncentral_relative_pose_sac test/test_noncentral_relative_pose_sac.cpp)
  opengv_add_test(test_multi_noncentral_relative_pose_sac test/test_multi_noncentral_relative_pose_sac.cpp)
  opengv_add_test(test_eigensolver_sac test/test_eigensolver_sac.cpp)
  opengv_add_test(test_triangulation test/test_triangulation.cpp)
  opengv_add_test(test_eigensolver test/test_eigensolver.cpp)
  opengv_add_test(test_point_cloud test/test_point_cloud.cpp)
  opengv_add_test(test_point_cloud_sac test/test_point_cloud_sac.cpp)
  opengv_add_test(test_Sturm test/test_Sturm.cpp)
endif()

set(config_install_dir "${CMAKE_INSTALL_LIBDIR}/cmake/${PROJECT_NAME}")
set(version_config "${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}ConfigVersion.cmake")
set(project_config "${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}Config.cmake")
set(targets_export_name "${PROJECT_NAME}Targets")

write_basic_package_version_file(
  "${version_config}"
  COMPATIBILITY SameMajorVersion)

configure_package_config_file(
  "${PROJECT_SOURCE_DIR}/modules/Config.cmake.in"
  "${project_config}"
  INSTALL_DESTINATION "${config_install_dir}")

export(
  TARGETS opengv
  NAMESPACE opengv::
  FILE "${CMAKE_CURRENT_BINARY_DIR}/${targets_export_name}.cmake")

install(
  TARGETS opengv
  EXPORT "${targets_export_name}"
  LIBRARY DESTINATION "${CMAKE_INSTALL_LIBDIR}"
  ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}"
  RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}"
  INCLUDES DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}")

install(
  FILES "${project_config}" "${version_config}"
  DESTINATION "${config_install_dir}")

install(
  EXPORT "${targets_export_name}"
  NAMESPACE opengv::
  DESTINATION "${config_install_dir}")

install(
  DIRECTORY include/
  DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}"
  FILES_MATCHING PATTERN "*.h" PATTERN "*.hpp")

if(BUILD_PYTHON)
  add_subdirectory(python)
endif()
