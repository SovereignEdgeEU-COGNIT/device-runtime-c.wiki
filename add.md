# COGNIT Device Runtime - Module Reference (Frontend & Parsers)

---


## cognit_frontend_cli

### Overview
Client interface for interacting with the COGNIT frontend API. Handles authentication, requirements submission, and endpoint management for device registration and negotiation.

### Defines & Macros
| Macro | Value | Description |
|-------|-------|-------------|
| `CF_AUTH_ENDPOINT` | "v1/authenticate" | Auth endpoint |
| `CF_REQ_ENDPOINT` | "v1/app_requirements" | Requirements endpoint |
| `CF_ECF_ADDRESS_ENDPOINT` | "ec_fe" | Edge cluster address endpoint |
| `FUNC_UPLOAD_ENDPOINT` | "v1/daas/upload" | Function upload endpoint |
| `MAX_URL_LENGTH` | 1024 | Max URL length |
| `CFC_REQ_TIMEOUT` | 60 | Request timeout (s) |
| `MAX_TOKEN_LENGTH` | 512 | Max token length |
| `MAX_HOSTS` | 15 | Max hosts per cluster |
| `MAX_DATASTORES` | 15 | Max datastores per cluster |
| `MAX_VNETS` | 15 | Max vnets per cluster |
| `NAME_MAX_LEN` | 50 | Max name length |

### Data Structures
#### `geolocation_t`
| Field | Type | Description |
|-------|------|-------------|
| latitude | float | Latitude |
| longitude | float | Longitude |

#### `scheduling_t`
| Field | Type | Description |
|--------|------|-------------|
| flavour | char[NAME_MAX_LEN] | Resource flavour |
| max_latency | int | Max allowed latency (ms) |
| max_function_execution_time | float | Max execution time (s) |
| min_renewable | int | Min renewable (%) |
| geolocation | geolocation_t | Geolocation |

#### `ecf_response_t`
| Field | Type | Description |
|-------|------|-------------|
| id | int | Cluster ID |
| name | char[NAME_MAX_LEN] | Cluster name |
| hosts | int[MAX_HOSTS] | Host IDs |
| datastores | int[MAX_DATASTORES] | Datastore IDs |
| vnets | int[MAX_VNETS] | VNet IDs |

### Functions
<!-- TODO: Add function prototypes and documentation when available -->

### Notes
- Manages token handling, request timeouts, and endpoint URLs.
- Used for device registration and requirements negotiation.



## edge_cluster_frontend_cli

### Overview
Client for interacting with the Edge Cluster Frontend, enabling function upload and synchronous execution on edge clusters.

### Defines & Macros
| Macro | Value | Description |
|-------|-------|-------------|
| `FAAS_REQUEST_ENDPOINT` | "v1/functions" | FaaS request endpoint |
| `MAX_URL_LENGTH` | 1024 | Max URL length |
| `ECF_REQ_TIMEOUT` | 60 | Request timeout (s) |

### Data Structures
#### `edge_cluster_frontend_cli_t`
| Field | Type | Description |
|-------|------|-------------|
| t_ecf_endpoint | char[MAX_URL_LENGTH] | Cluster endpoint URL |
| has_connection | int | Connection status (bool/int) |

### Functions
#### `void ecf_cli_init(edge_cluster_frontend_cli_t* pt, char* endpoint);`
> Initializes the edge cluster frontend client with the server endpoint.
| Param | Type | Description |
|-------|------|-------------|
| pt | edge_cluster_frontend_cli_t* | Client struct pointer |
| endpoint | char* | Server endpoint URL |

#### `int ecf_cli_faas_exec_sync(edge_cluster_frontend_cli_t* pt, char* biscuit_token, int app_req_id, faas_t* faas, void** exec_response);`
> Executes a synchronous FaaS task on the edge cluster.
| Param | Type | Description |
|-------|------|-------------|
| pt | edge_cluster_frontend_cli_t* | Client struct pointer |
| biscuit_token | char* | Session token |
| app_req_id | int | App requirements ID |
| faas | faas_t* | FaaS parameters |
| exec_response | void** | Output: execution response |
| Return | int | 0 on success, error code otherwise |

#### `int ecf_cli_upload_function_to_daas(edge_cluster_frontend_cli_t* pt, char* biscuit_token, faas_t* faas);`
> Uploads a function to DaaS.
| Param | Type | Description |
|-------|------|-------------|
| pt | edge_cluster_frontend_cli_t* | Client struct pointer |
| biscuit_token | char* | Session token |
| faas | faas_t* | FaaS parameters |
| Return | int | 0 on success, error code otherwise |

#### `void ecf_set_has_connection(edge_cluster_frontend_cli_t* pt, bool value);`
> Sets the connection status.
| Param | Type | Description |
|-------|------|-------------|
| pt | edge_cluster_frontend_cli_t* | Client struct pointer |
| value | bool | Connection status |

### Notes
- Handles session tokens, endpoint configuration, and connection state.
- Used for function execution and deployment.



## cf_parser

### Overview
Parsing utilities for converting between C structs and JSON strings for communication with the frontend.

### Defines & Macros
| Macro | Value | Description |
|-------|-------|-------------|
| `JSON_ERR_CODE_OK` | 0 | No error |
| `JSON_ERR_CODE_INVALID_JSON` | -1 | Invalid JSON error |

### Functions
#### `void cfparser_parse_str_response_as_token(char* token, uint8_t* payload);`
> Extracts a token from a string response payload.
| Param | Type | Description |
|-------|------|-------------|
| token | char* | Output: extracted token |
| payload | uint8_t* | Input: response payload |

#### `int8_t cfparser_parse_requirements_as_str_json(scheduling_t* reqs, uint8_t* buff, size_t* len);`
> Serializes a `scheduling_t` struct to a JSON string.
| Param | Type | Description |
|-------|------|-------------|
| reqs | scheduling_t* | App requirements |
| buff | uint8_t* | Output: JSON buffer |
| len | size_t* | Output: JSON length |
| Return | int8_t | 0 if OK, -1 if error |

#### `int8_t cfparser_parse_json_str_as_ecf_address(const char* json, ecf_response_t* ecf_res);`
> Parses an edge cluster frontend address from a JSON string.
| Param | Type | Description |
|-------|------|-------------|
| json | const char* | Input: JSON string |
| ecf_res | ecf_response_t* | Output: parsed response |
| Return | int8_t | 0 if OK, -1 if error |

#### `int8_t faasparser_parse_fc_as_str_json(faas_t* faas, uint8_t* buff, size_t* len);`
> Serializes FaaS parameters to a JSON string.
| Param | Type | Description |
|-------|------|-------------|
| faas | faas_t* | FaaS parameters |
| buff | uint8_t* | Output: JSON buffer |
| len | size_t* | Output: JSON length |
| Return | int8_t | 0 if OK, -1 if error |

### Notes
- Handles error codes for JSON parsing.
- Serializes requirements and function parameters.
- Extracts addresses/tokens from responses.


## Download
This document is ready for download as `wiki/FRONTEND_MODULES_REFERENCE.md`.
