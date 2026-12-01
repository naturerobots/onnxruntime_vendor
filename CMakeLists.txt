cmake_minimum_required(VERSION 3.10)
project(onnxruntime_vendor)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)

# Handle the case in which ONNX Runtime should not be vendored, for example in
# conda-forge/robostack where a recent enough onnxruntime package is available
# in the distribution and there is no need to vendor it.
# We use the AMENT_VENDOR_POLICY option proposed in
# https://github.com/ament/ament_cmake/pull/592 and that will be introduced at
# some point in ament_vendor for this purpose.
if(DEFINED AMENT_VENDOR_POLICY AND (AMENT_VENDOR_POLICY STREQUAL "NEVER_VENDOR" OR AMENT_VENDOR_POLICY STREQUAL "NEVER_VENDOR_IGNORE_SATISFIED_CHECK"))
  ament_export_dependencies(onnxruntime)
  ament_package()
  return()
endif()

set(ORT_VERSION "1.24.3")

# Detect system and architecture for appropriate asset selection (ROS 2 distro platforms)
if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
  if(CMAKE_SYSTEM_PROCESSOR MATCHES "aarch64|ARM64")
    set(ORT_NUGET_RID "linux-arm64")
  elseif(CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64|AMD64")
    set(ORT_NUGET_RID "linux-x64")
  else()
    message(FATAL_ERROR "Unsupported Linux architecture: ${CMAKE_SYSTEM_PROCESSOR}")
  endif()
elseif(CMAKE_SYSTEM_NAME STREQUAL "Darwin")
  message(FATAL_ERROR "onnxruntime_vendor: macOS (Darwin) is not supported.")
elseif(CMAKE_SYSTEM_NAME STREQUAL "Windows")
  message(FATAL_ERROR "onnxruntime_vendor: Windows is not supported.")
else()
  message(FATAL_ERROR "Unsupported operating system: ${CMAKE_SYSTEM_NAME}")
endif()

# microsoft/onnxruntime's GitHub repo (and its release binaries) disappeared
# from GitHub industry-wide around Nov 2026 (see
# https://github.com/onnx/onnx/issues/8842) - fetch the same official binary
# from Microsoft's NuGet package instead, which is unaffected. Its internal
# layout differs from the old release .tgz (build/native/include/,
# runtimes/<rid>/native/*.so with no SONAME-versioned filename), so it's
# reconstructed below into the include/ + lib/ shape this file expects.
set(ORT_NUGET_PACKAGE "microsoft.ml.onnxruntime")
set(ORT_NUGET_URL "https://api.nuget.org/v3-flatcontainer/${ORT_NUGET_PACKAGE}/${ORT_VERSION}/${ORT_NUGET_PACKAGE}.${ORT_VERSION}.nupkg")
set(ORT_NUGET_PKG "${CMAKE_BINARY_DIR}/${ORT_NUGET_PACKAGE}.${ORT_VERSION}.nupkg")

message(STATUS "Downloading ONNX Runtime from NuGet (${ORT_NUGET_RID}): ${ORT_NUGET_URL}")

if(NOT EXISTS "${ORT_NUGET_PKG}")
  file(DOWNLOAD "${ORT_NUGET_URL}" "${ORT_NUGET_PKG}"
    # TODO: pin EXPECTED_HASH SHA256=<known_sha256> once confirmed - the NuGet
    # build is not byte-identical to the old GitHub tarball, so no old hash applies.
    STATUS _ort_download_status
  )
  list(GET _ort_download_status 0 _ort_download_code)
  if(NOT _ort_download_code EQUAL 0)
    file(REMOVE "${ORT_NUGET_PKG}")
    list(GET _ort_download_status 1 _ort_download_message)
    message(FATAL_ERROR "Failed downloading ONNX Runtime from NuGet: ${_ort_download_message}")
  endif()
endif()

# Copy to a stable, version-named directory so cmake_install.cmake does not
# reference FetchContent _deps/ path (e.g. for Debian packaging).
set(ONNXRUNTIME_ROOT_DIR "${CMAKE_BINARY_DIR}/onnxruntime_prebuilt_${ORT_VERSION}")
if(NOT EXISTS "${ONNXRUNTIME_ROOT_DIR}")
  set(_ort_extract_dir "${CMAKE_BINARY_DIR}/onnxruntime_nupkg_${ORT_VERSION}")
  file(ARCHIVE_EXTRACT
    INPUT "${ORT_NUGET_PKG}"
    DESTINATION "${_ort_extract_dir}"
    PATTERNS "build/native/include/*" "runtimes/${ORT_NUGET_RID}/native/*"
  )
  file(MAKE_DIRECTORY "${ONNXRUNTIME_ROOT_DIR}/include" "${ONNXRUNTIME_ROOT_DIR}/lib")
  file(COPY "${_ort_extract_dir}/build/native/include/" DESTINATION "${ONNXRUNTIME_ROOT_DIR}/include")
  file(COPY "${_ort_extract_dir}/runtimes/${ORT_NUGET_RID}/native/" DESTINATION "${ONNXRUNTIME_ROOT_DIR}/lib")
  # NuGet's library has no SONAME-versioned filename/symlinks, unlike the old
  # release tarball - recreate the libonnxruntime.so -> .so.1 -> .so.<ver>
  # chain that downstream linking/dlopen expects.
  if(EXISTS "${ONNXRUNTIME_ROOT_DIR}/lib/libonnxruntime.so" AND NOT IS_SYMLINK "${ONNXRUNTIME_ROOT_DIR}/lib/libonnxruntime.so")
    file(RENAME "${ONNXRUNTIME_ROOT_DIR}/lib/libonnxruntime.so" "${ONNXRUNTIME_ROOT_DIR}/lib/libonnxruntime.so.${ORT_VERSION}")
    file(CREATE_LINK "libonnxruntime.so.${ORT_VERSION}" "${ONNXRUNTIME_ROOT_DIR}/lib/libonnxruntime.so.1" SYMBOLIC)
    file(CREATE_LINK "libonnxruntime.so.1" "${ONNXRUNTIME_ROOT_DIR}/lib/libonnxruntime.so" SYMBOLIC)
  endif()
endif()

install(DIRECTORY "${ONNXRUNTIME_ROOT_DIR}/include/"
  DESTINATION opt/${PROJECT_NAME}/include
)

install(DIRECTORY "${ONNXRUNTIME_ROOT_DIR}/lib/"
  DESTINATION opt/${PROJECT_NAME}/lib
  USE_SOURCE_PERMISSIONS
  FILES_MATCHING
  PATTERN "*"
)

ament_export_include_directories(opt/${PROJECT_NAME}/include)

# Install environment hook to set LD_LIBRARY_PATH so that libonnxruntime.so and
# the dlopen'd libonnxruntime_providers_shared.so are found at runtime.
ament_environment_hooks("${CMAKE_CURRENT_SOURCE_DIR}/env-hooks/${PROJECT_NAME}.dsv")

ament_package(
  CONFIG_EXTRAS_POST "onnxruntime_vendor-extras.cmake"
)
