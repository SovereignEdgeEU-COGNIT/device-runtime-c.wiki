# Directory-tree

```
.
├── CMakeLists.txt
├── README.md
├── CHANGELOG.md
├── LICENSE
├── cognit/
│   ├── include/
│   ├── src/
│   └── nanopb/
├── examples/
│   ├── minimal-offload-sync-example.c
│   └── UC3-offload-sync-example.c
└── build/
    └── ...
```

---


# Building from source

Ensure you have updated gcc and clang.
```sh
sudo apt update
sudo apt install gcc clang
```

There are different points to compile using CMake.

| Option                   | Default | Description                           |
|-------------------------|---------|---------------------------------------|
| `COGNIT_BUILD_EXAMPLES` | ON      | Build example binaries                |
| `COGNIT_BUILD_TESTS`    | OFF     | Build tests                           |
| `SANITIZER`             | OFF     | Enable AddressSanitizer               |


**Without Sanitizer:**

	mkdir build && cd build && cmake .. && make
	
**With Sanitizer:**

    mkdir build && cd build && cmake .. -DSANITIZER="" && make

**Example:**

By default the example program is compiled, ensure libCurl and mbedtls are installed in your system to build the example.

| Library | Min. Version | CMake / Flag                | Notes                      |
|---------|---------------|-----------------------------|---------------------------|
| libcurl | 7.19.1          | `-DCURL_STATICLIB`          | HTTP(S) client            |
| mbedtls | 2.7.0          | `-DMBEDTLS_CONFIG_FILE`     | Crypto, base64, hash      |

---

If you only want to compile the library use:

    cmake -DCOGNIT_BUILD_EXAMPLES=OFF ..

**To compile with your own toolchain**

In order to compile the project with a custom toolchain (for Arm systems, for example), you will need to add to the main CMake the follows:
    
    set(CMAKE_SYSTEM_NAME custom_arm)
    set(CMAKE_SYSTEM_PROCESSOR arm)
    set(CMAKE_C_COMPILER <path_to_toolchain_gcc_bin>)
    set(CMAKE_CXX_COMPILER <path_to_toolchain_g++_bin>)
    set(CMAKE_SYSROOT path_to_toolchain)
    set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
    set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
    set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
    set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)
    
# Examples
In the `examples/` folder one can find the minimal example making use of the Cognit module. This example implements the minimal configurations to connect the Device Runtime to the Cognit Framework. To execute the example:

    ./examples/minimal-offload-example

## Configuration
The configuration to connect to the Cognit Frontend is set in a structure in the main file. Includes the URL of the Cognit Frontend and the credentials to access to it (The credentials are not included in the example):

```c
    cognit_config_t t_config = {
        .cognit_frontend_endpoint   = "https://cognit-lab-frontend.sovereignedge.eu",
        .cognit_frontend_usr        = "",
        b.cognit_frontend_pwd        = "",
    };
```

## Requirements
The requirements of the application are also defined in a structure in the main file:

```c
    scheduling_t app_reqs = {
        .flavour                     = "Energy",
        .max_latency                 = 100,
        .max_function_execution_time = 3.5,
        .min_renewable               = 85,
        .geolocation                 = {        
        .latitude  = 40.4168f,
        .longitude = -3.7038f
        } 
    };
```

## Callbacks

### HTTP
The HTTP requests are performed from the my_http_send_cb() callback, which is called by the Cognit module when a request shall be done. The callback receives the buffer to send and the rest of the needed parameters to configure the request. The minimal example implements this callback using libcurl, but users can implement it with the desired HTTP implementation. Just make your implementation and modify the examples/CMakeLists.txt file to remove the linking of libcurl and add your library.

```c
    int my_http_send_req_cb(const char* c_buffer, size_t size, http_config_t* config);
```

### Base64 and hash
The library executes 3 different callbacks to manage the base64 encoding and the hash calculation, necessary for the communication with the Cognit platform. These callbacks shall be implemented using the library of choice of the user. The minimal example implements these callbacks using MbedTLS, but users can implement them with their library of choice. Modify the examples/CMakeLists.txt file to add your library and make your implementations.

```c
    int cognit_base64_encode(unsigned char str_b64_buff[], size_t buff_len, size_t *base64_len, char str[], int str_len);

    int cognit_base64_decode(char decoded_buff[], size_t buff_size, size_t* decoded_len, const unsigned char* str, size_t str_len);

    int cognit_hash(const unsigned char* str, size_t str_len, unsigned char hash[]);
```

