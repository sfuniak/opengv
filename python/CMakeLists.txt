
find_package(Python3 COMPONENTS Interpreter Development.Module REQUIRED)
find_package(pybind11 CONFIG REQUIRED)

pybind11_add_module(pyopengv pyopengv.cpp)
target_link_libraries(pyopengv PRIVATE opengv::opengv Python3::Module)

if(DEFINED Python3_SITEARCH)
  set(PYTHON_INSTALL_DIR "${Python3_SITEARCH}")
elseif(DEFINED Python3_SITELIB)
  set(PYTHON_INSTALL_DIR "${Python3_SITELIB}")
else()
  message(FATAL_ERROR "Could not determine the Python site-packages install directory")
endif()

install(
  TARGETS pyopengv
  LIBRARY DESTINATION "${PYTHON_INSTALL_DIR}"
  ARCHIVE DESTINATION "${PYTHON_INSTALL_DIR}"
  RUNTIME DESTINATION "${PYTHON_INSTALL_DIR}")
