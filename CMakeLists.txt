# The addon that uses this repository provides the target third_party_libs, with the include paths of
# ImGui 1.80 and of the headers nexus/Nexus.h, mumble/Mumble.h and rtapi/RTAPI.hpp.

add_library(httpclient STATIC
    "httpclient/httpclient.h"
    "httpclient/httpclient.cpp"
)
target_include_directories(httpclient PUBLIC ".")

add_library(addon_common STATIC
    "src/Icons.cpp"
    "src/ItemPrices.cpp"
    "src/KeyboardCapture.cpp"
    "src/Popup.cpp"
    "src/Professions.cpp"
    "src/Shared.cpp"
    "src/Theme.cpp"
    "src/Wiki.cpp"
)
target_include_directories(addon_common PUBLIC "." "src")
target_link_libraries(addon_common PUBLIC
    third_party_libs
    httpclient
)
