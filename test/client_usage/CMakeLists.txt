# Tests derived from how client projects call zlib, added by CodeSA.
# Each one is a standalone program; a non-zero exit fails it.

# Built along with the library's own tests, and only then.
if(NOT (TARGET infcover OR TARGET zlib_example OR TARGET zlib_example64 OR TARGET zlib_example64static OR TARGET zlib_examplestatic))
    return()
endif()

include(CheckLanguage)
foreach(language C CXX)
    check_language(${language})
    if(CMAKE_${language}_COMPILER)
        enable_language(${language})
    endif()
endforeach()

# The suite's warnings as errors would reject code its clients' builds accept.
set(CMAKE_COMPILE_WARNING_AS_ERROR OFF)
foreach(language C CXX)
    foreach(config "" _DEBUG _RELEASE _RELWITHDEBINFO _MINSIZEREL)
        set(flags " ${CMAKE_${language}_FLAGS${config}} ")
        while(flags MATCHES " -Werror(=[^ ]*)? ")
            string(REGEX REPLACE " -Werror(=[^ ]*)? " " " flags "${flags}")
        endwhile()
        string(STRIP "${flags}" CMAKE_${language}_FLAGS${config})
    endforeach()
endforeach()
get_directory_property(client_usage_options COMPILE_OPTIONS)
list(FILTER client_usage_options EXCLUDE REGEX "^-Werror(=.*)?$")
set_directory_properties(PROPERTIES COMPILE_OPTIONS "${client_usage_options}")

get_filename_component(client_usage_root "${CMAKE_CURRENT_SOURCE_DIR}/../.." ABSOLUTE)
set(client_usage_libraries)
if(TARGET zlib)
    list(APPEND client_usage_libraries zlib)
else()
    list(APPEND client_usage_libraries zlibstatic)
endif()

# A test's file name, without its extension, names it; each must be unique. OPTIONS
# are the compile options its client built it with (its language standard), INCLUDES
# are relative to the repository root.
function(client_usage_test source)
    cmake_parse_arguments(PARSE_ARGV 1 arg "" "" "OPTIONS;INCLUDES;DEFINES")
    get_filename_component(name ${source} NAME_WE)
    set(target client_usage_${name})
    add_executable(${target} ${source})
    target_link_libraries(${target} PRIVATE ${client_usage_libraries})
    list(TRANSFORM arg_INCLUDES PREPEND "${client_usage_root}/")
    target_include_directories(${target} PRIVATE ${arg_INCLUDES})
    target_compile_definitions(${target} PRIVATE ${arg_DEFINES})
    target_compile_options(${target} PRIVATE ${arg_OPTIONS} -Wno-error)
    add_test(NAME ${target} COMMAND ${target})
endfunction()
client_usage_test(ClearClients_deflateEnd.cpp OPTIONS -std=gnu++14 INCLUDES src . DEFINES NDEBUG)
client_usage_test(ConnectClient_deflateInit_.cpp OPTIONS -std=gnu++14 INCLUDES src . DEFINES NDEBUG)
client_usage_test(DisconnectClient_deflateEnd.cpp OPTIONS -std=gnu++14 INCLUDES src . DEFINES NDEBUG)
client_usage_test(Output_deflate.cpp OPTIONS -std=gnu++14 INCLUDES src . DEFINES NDEBUG)
client_usage_test(read_inflate.cpp OPTIONS -std=gnu++14 INCLUDES src . DEFINES DatArchive_EXPORTS NDEBUG)
