# <a name="cognit_config"></a>cognit_config.h

## Overview
Main SDK configuration and device registration.

## Data Structures
### `cognit_config_t`
| Field                       | Type   | Range/Units | Description                      |
|----------------------------|--------|-------------|----------------------------------|
| `cognit_frontend_endpoint` | `char*`| URL         | Cognit Frontend endpoint         |
| `cognit_frontend_usr`      | `char*`|             | Username for authentication      |
| `cognit_frontend_pwd`      | `char*`|             | Password for authentication      |

**Notes**
- All fields must be defined before initializing the runtime.
- Strings must remain valid for the lifetime of the runtime.

---


# Overview
Main SDK configuration and device registration.


# Data Structures
## `cognit_config_t`
| Field                       | Type   | Range/Units | Description                      |
|----------------------------|--------|-------------|----------------------------------|
| `cognit_frontend_endpoint` | `char*`| URL         | Cognit Frontend endpoint         |
| `cognit_frontend_usr`      | `char*`|             | Username for authentication      |
| `cognit_frontend_pwd`      | `char*`|             | Password for authentication      |

**Notes**
- All fields must be defined before initializing the runtime.
- Strings must remain valid for the lifetime of the runtime.

---


# `cognit_config_t`
| Field                       | Type   | Range/Units | Description                      |
|----------------------------|--------|-------------|----------------------------------|
| `cognit_frontend_endpoint` | `char*`| URL         | Cognit Frontend endpoint         |
| `cognit_frontend_usr`      | `char*`|             | Username for authentication      |
| `cognit_frontend_pwd`      | `char*`|             | Password for authentication      |

**Notes**
- All fields must be defined before initializing the runtime.
- Strings must remain valid for the lifetime of the runtime.

---


# <a name="device_runtime"></a>device_runtime.h

## Overview
Entry point for device lifecycle and function offloading.

## Public API
```c
/** Initializes the device runtime. */
e_status_code_t device_runtime_init(device_runtime_t* pt_dr,
                                    cognit_config_t    t_config,
                                    scheduling_t       t_reqs,
                                    faas_t*            pt_faas);
```

| Param     | Type                | Units/Size | Constraints             |
|-----------|---------------------|------------|-------------------------|
| `pt_dr`   | `device_runtime_t*` |            | Output; not NULL        |
| `t_config`| `cognit_config_t`   |            | Must be valid           |
| `t_reqs`  | `scheduling_t`      |            | Must be valid           |
| `pt_faas` | `faas_t*`           |            | Output; not NULL        |

**Return**
- `E_ST_CODE_SUCCESS`/`E_ST_CODE_ERROR`.

**Thread-safety**: not thread-safe.

**Ownership**: the caller allocates `device_runtime_t` and `faas_t`.

---

```c
/** Executes a synchronous invocation to the ECF. */
e_status_code_t device_runtime_call(device_runtime_t* pt_dr,
                                    faas_t*           pt_faas,
                                    scheduling_t      t_reqs,
                                    void**            exec_response);
```

| Param           | Type                 | Description                          |
|-----------------|----------------------|--------------------------------------|
| `pt_dr`         | `device_runtime_t*`  | Initialized runtime                  |
| `pt_faas`       | `faas_t*`            | Function parameters                  |
| `t_reqs`        | `scheduling_t`       | Requirements for this call           |
| `exec_response` | `void**`             | OUT: buffer with result              |

**Ownership**: the caller must free `*exec_response`.

**Timeout/Retry**: controlled by `http_config_t`; no automatic retries.

---


# Overview
Entry point for device lifecycle and function offloading.


# Public API
```c
/** Initializes the device runtime. */
e_status_code_t device_runtime_init(device_runtime_t* pt_dr,
                                    cognit_config_t    t_config,
                                    scheduling_t       t_reqs,
                                    faas_t*            pt_faas);
```

| Param     | Type                | Units/Size | Constraints             |
|-----------|---------------------|------------|-------------------------|
| `pt_dr`   | `device_runtime_t*` |            | Output; not NULL        |
| `t_config`| `cognit_config_t`   |            | Must be valid           |
| `t_reqs`  | `scheduling_t`      |            | Must be valid           |
| `pt_faas` | `faas_t*`           |            | Output; not NULL        |

**Return**
- `E_ST_CODE_SUCCESS`/`E_ST_CODE_ERROR`.

**Thread-safety**: not thread-safe.

**Ownership**: the caller allocates `device_runtime_t` and `faas_t`.

---

```c
/** Executes a synchronous invocation to the ECF. */
e_status_code_t device_runtime_call(device_runtime_t* pt_dr,
                                    faas_t*           pt_faas,
                                    scheduling_t      t_reqs,
                                    void**            exec_response);
```

| Param           | Type                 | Description                          |
|-----------------|----------------------|--------------------------------------|
| `pt_dr`         | `device_runtime_t*`  | Initialized runtime                  |
| `pt_faas`       | `faas_t*`            | Function parameters                  |
| `t_reqs`        | `scheduling_t`       | Requirements for this call           |
| `exec_response` | `void**`             | OUT: buffer with result              |

**Ownership**: the caller must free `*exec_response`.

**Timeout/Retry**: controlled by `http_config_t`; no automatic retries.

---


# <a name="device_runtime_state_machine"></a>device_runtime_state_machine.h / .c

## Overview
State Machine (SM) that governs runtime lifecycle: authentication, requirements upload, obtaining Edge Cluster Frontend (ECF) address, and READY state to execute functions.

## Constants
```c
#define MAX_REQ_UPLOAD_ATTEMPTS  3
#define MAX_GET_ADDRESS_ATTEMPTS 3
```

## Types
```c
typedef enum { INIT, SEND_INIT_REQUEST, GET_ECF_ADDRESS, READY } State_t;

typedef enum {
  ADDRESS_OBTAINED, TOKEN_NOT_VALID_ADDRESS, RETRY_GET_ADDRESS, LIMIT_GET_ADDRESS,
  ADDRESS_UPDATE_REQUIREMENTS, SUCCESS_AUTH, REPEAT_AUTH, RESULT_GIVEN,
  TOKEN_NOT_VALID_READY, TOKEN_NOT_VALID_READY_2, READY_UPDATE_REQUIREMENTS,
  REQUIREMENTS_UP, TOKEN_NOT_VALID_REQUIREMENTS, RETRY_REQUIREMENTS_UPLOAD,
  LIMIT_REQUIREMENTS_UPLOAD, SEND_INIT_UPDATE_REQUIREMENTS
} Event_t;
```

## Structure `device_runtime_sm_t`
... (as before) ...

## Guards and actions (actual functions)
```c
// Guards
bool address_obtained_condition(device_runtime_sm_t* sm);
bool token_not_valid_address_condition(device_runtime_sm_t* sm);
bool retry_get_address_condition(device_runtime_sm_t* sm);
bool limit_get_address_condition(device_runtime_sm_t* sm);
bool address_update_requirements_condition(device_runtime_sm_t* sm);
// ... READY_* and REQUIREMENTS_* conditions ...

// Actions
void init_action(device_runtime_sm_t* sm);
void send_init_request_action(device_runtime_sm_t* sm);
void get_ecf_address_action(device_runtime_sm_t* sm);
void ready_action(device_runtime_sm_t* sm);
```

## Transitions (extended table)
| From               | Event                          | Guard/Condition (summary)                 | To                 | Main action                          |
|--------------------|--------------------------------|-------------------------------------------|--------------------|--------------------------------------|
| `GET_ECF_ADDRESS`  | `ADDRESS_OBTAINED`             | ECF and CFC connected; no req changes     | `READY`            | `get_ecf_address_action` ➜ `READY`   |
| `GET_ECF_ADDRESS`  | `TOKEN_NOT_VALID_ADDRESS`      | CFC disconnected                          | `INIT`             | Reauth                               |
| `GET_ECF_ADDRESS`  | `RETRY_GET_ADDRESS`            | ECF not connected and limit not reached   | `GET_ECF_ADDRESS`  | Retry `+1`                           |
| `GET_ECF_ADDRESS`  | `LIMIT_GET_ADDRESS`            | `MAX_GET_ADDRESS_ATTEMPTS` exceeded       | `INIT`             | Reset SM                             |
| `GET_ECF_ADDRESS`  | `ADDRESS_UPDATE_REQUIREMENTS`  | Req changed and CFC connected             | `SEND_INIT_REQUEST`| Upload updated reqs                  |
| `INIT`             | `SUCCESS_AUTH`                 | Non-empty token                           | `SEND_INIT_REQUEST`| `init_action` (auth OK)              |
| `INIT`             | `REPEAT_AUTH`                  | Empty token                               | `INIT`             | Reauth                               |
| `READY`            | `RESULT_GIVEN`                 | CFC/ECF connected; no changes             | `READY`            | N/A (no-op)                          |
| `READY`            | `TOKEN_NOT_VALID_READY`        | CFC disconnected                          | `INIT`             | Reauth                               |
| `READY`            | `TOKEN_NOT_VALID_READY_2`      | ECF disconnected                          | `INIT`             | Reauth                               |
| `READY`            | `READY_UPDATE_REQUIREMENTS`    | Req changed and CFC/ECF connected         | `SEND_INIT_REQUEST`| Upload reqs                          |
| `SEND_INIT_REQUEST`| `REQUIREMENTS_UP`              | Reqs uploaded; CFC connected; no changes  | `GET_ECF_ADDRESS`  | Request ECF address                  |
| `SEND_INIT_REQUEST`| `TOKEN_NOT_VALID_REQUIREMENTS` | CFC disconnected                          | `INIT`             | Reauth                               |
| `SEND_INIT_REQUEST`| `RETRY_REQUIREMENTS_UPLOAD`    | Req changed; not uploaded; limit not hit  | `SEND_INIT_REQUEST`| Retry upload                         |
| `SEND_INIT_REQUEST`| `LIMIT_REQUIREMENTS_UPLOAD`    | Attempt limit reached                      | `INIT`             | Reset SM + clear reqs                |
| `SEND_INIT_REQUEST`| `SEND_INIT_UPDATE_REQUIREMENTS`| Req changed; CFC connected                | `SEND_INIT_REQUEST`| Immediate upload                      |

## Requirements-update flow
`dr_sm_update_requirements()` marks changes, triggers the appropriate transition according to state (`READY_UPDATE_REQUIREMENTS`, `ADDRESS_UPDATE_REQUIREMENTS`, etc.), and iterates retries until success or `MAX_REQ_UPLOAD_ATTEMPTS` is reached, in which case it clears `scheduling_t` and resets the SM.

## Function offloading
`dr_sm_offload_function()` runs if the state is `READY`. If not, it triggers the necessary transitions and retries. Synchronous execution performs: (1) upload to DaaS (obtains `fc_id`), (2) `ecf_cli_faas_exec_sync()` and returns `exec_resp--------------------------------------|------------------------------|--------------------------------------------------|
| `current_state`                         | `State_t`                    | Current state                                   |
| `m_t_config`                            | `cognit_config_t`            | Configuration                                   |
| `cfc`                                   | `cognit_frontend_cli_t`      | Cognit Frontend client                          |
| `ecf`                                   | `edge_cluster_frontend_cli_t`| Edge Cluster Frontend client                    |
| `biscuit_token`                         | `char[MAX_TOKEN_LENGTH]`     | Session token                                   |
| `app_req_id`                            | `int`                        | Requirements ID on server                       |
| `m_t_requirements`                      | `scheduling_t`               | Current requirements                            |
| `up_req_counter`, `get_address_counter` | `int`                        | Retry counters                                  |
| `requirements_changed`                  | `bool`                       | Marks if there are pending req changes          |
| `requirements_uploaded`                 | `bool`                       | Marks if requirements already uploaded          |
| `has_*_limit_reached`                   | `int`                        | Flags for limit reached                         |

## Public API
```c
int  dr_state_machine_init(device_runtime_sm_t* pt_dr_sm,
                           cognit_config_t      t_config,
                           faas_t*              pt_faas);

int  dr_state_machine_execute_transition(device_runtime_sm_t* pt_dr_sm,
                                         Event_t             event);

void dr_sm_offload_function(device_runtime_sm_t* pt_dr_sm,
                            faas_t*              pt_faas,
                            void**               pt_exec_response);

e_status_code_t dr_sm_update_requirements(device_runtime_sm_t* pt_dr_sm,
                                          scheduling_t         t_reqs);
```

## Transitions (table)
| From               | Event                          | Guard/Condition (summary)                 | To                 | Main action                          |
|--------------------|--------------------------------|-------------------------------------------|--------------------|--------------------------------------|
| `GET_ECF_ADDRESS`  | `ADDRESS_OBTAINED`             | ECF and CFC connected; no req changes     | `READY`            | `get_ecf_address_action` ➜ `READY`   |
| `GET_ECF_ADDRESS`  | `TOKEN_NOT_VALID_ADDRESS`      | CFC disconnected                          | `INIT`             | Reauth                               |
| `GET_ECF_ADDRESS`  | `RETRY_GET_ADDRESS`            | ECF not connected and limit not reached   | `GET_ECF_ADDRESS`  | Retry `+1`                           |
| `GET_ECF_ADDRESS`  | `LIMIT_GET_ADDRESS`            | `MAX_GET_ADDRESS_ATTEMPTS` exceeded       | `INIT`             | Reset SM                             |
| `GET_ECF_ADDRESS`  | `ADDRESS_UPDATE_REQUIREMENTS`  | Req changed and CFC connected             | `SEND_INIT_REQUEST`| Upload updated reqs                  |
| `INIT`             | `SUCCESS_AUTH`                 | Non-empty token                           | `SEND_INIT_REQUEST`| `init_action` (auth OK)              |
| `INIT`             | `REPEAT_AUTH`                  | Empty token                               | `INIT`             | Reauth                               |
| `READY`            | `RESULT_GIVEN`                 | CFC/ECF connected; no changes             | `READY`            | N/A (no-op)                          |
| `READY`            | `TOKEN_NOT_VALID_READY`        | CFC disconnected                          | `INIT`             | Reauth                               |
| `READY`            | `TOKEN_NOT_VALID_READY_2`      | ECF disconnected                          | `INIT`             | Reauth                               |
| `READY`            | `READY_UPDATE_REQUIREMENTS`    | Req changed and CFC/ECF connected         | `SEND_INIT_REQUEST`| Upload reqs                          |
| `SEND_INIT_REQUEST`| `REQUIREMENTS_UP`              | Reqs uploaded; CFC connected; no changes  | `GET_ECF_ADDRESS`  | Request ECF address                  |
| `SEND_INIT_REQUEST`| `TOKEN_NOT_VALID_REQUIREMENTS` | CFC disconnected                          | `INIT`             | Reauth                               |
| `SEND_INIT_REQUEST`| `RETRY_REQUIREMENTS_UPLOAD`    | Req changed; not uploaded; limit not hit  | `SEND_INIT_REQUEST`| Retry upload                         |
| `SEND_INIT_REQUEST`| `LIMIT_REQUIREMENTS_UPLOAD`    | Attempt limit reached                      | `INIT`             | Reset SM + clear reqs                |
| `SEND_INIT_REQUEST`| `SEND_INIT_UPDATE_REQUIREMENTS`| Req changed; CFC connected                | `SEND_INIT_REQUEST`| Immediate upload                      |

> **Guard notes**: see `*_condition()` functions in `device_runtime_state_machine.c` for the exact logic of each guard.

## Actions by state
- **`init_action`**: initializes CFC, obtains token (`authenticate`), and resets counters.
- **`send_init_request_action`**: uploads requirements to CFC; updates `requirements_uploaded` and `app_req_id`.
- **`get_ecf_address_action`**: requests ECF address from CFC; on success initializes ECF (`ecf_cli_init`).
- **`ready_action`**: enters READY and resets address counter.

## Requirements-update flow
`dr_sm_update_requirements()` marks changes, triggers the appropriate transition according to state (`READY_UPDATE_REQUIREMENTS`, `ADDRESS_UPDATE_REQUIREMENTS`, etc.), and iterates retries until success or `MAX_REQ_UPLOAD_ATTEMPTS` is reached, in which case it clears `scheduling_t` and resets the SM.

## Function offloading
`dr_sm_offload_function()` runs if the state is `READY`. If not, it triggers the necessary transitions and retries. Synchronous execution performs: (1) function upload to DaaS (obtains `fc_id`), (2) `ecf_cli_faas_exec_sync()` and returns `exec_response`.

---


# Overview
State Machine (SM) that governs runtime lifecycle: authentication, requirements upload, obtaining Edge Cluster Frontend (ECF) address, and READY state to execute functions.


# Constants
```c
#define MAX_REQ_UPLOAD_ATTEMPTS  3
#define MAX_GET_ADDRESS_ATTEMPTS 3
```


# Types
```c
typedef enum { INIT, SEND_INIT_REQUEST, GET_ECF_ADDRESS, READY } State_t;

typedef enum {
  ADDRESS_OBTAINED, TOKEN_NOT_VALID_ADDRESS, RETRY_GET_ADDRESS, LIMIT_GET_ADDRESS,
  ADDRESS_UPDATE_REQUIREMENTS, SUCCESS_AUTH, REPEAT_AUTH, RESULT_GIVEN,
  TOKEN_NOT_VALID_READY, TOKEN_NOT_VALID_READY_2, READY_UPDATE_REQUIREMENTS,
  REQUIREMENTS_UP, TOKEN_NOT_VALID_REQUIREMENTS, RETRY_REQUIREMENTS_UPLOAD,
  LIMIT_REQUIREMENTS_UPLOAD, SEND_INIT_UPDATE_REQUIREMENTS
} Event_t;
```


# Structure `device_runtime_sm_t`
... (as before) ...


# Guards and actions (actual functions)
```c
// Guards
bool address_obtained_condition(device_runtime_sm_t* sm);
bool token_not_valid_address_condition(device_runtime_sm_t* sm);
bool retry_get_address_condition(device_runtime_sm_t* sm);
bool limit_get_address_condition(device_runtime_sm_t* sm);
bool address_update_requirements_condition(device_runtime_sm_t* sm);
// ... READY_* and REQUIREMENTS_* conditions ...

// Actions
void init_action(device_runtime_sm_t* sm);
void send_init_request_action(device_runtime_sm_t* sm);
void get_ecf_address_action(device_runtime_sm_t* sm);
void ready_action(device_runtime_sm_t* sm);
```


# Transitions (extended table)
| From               | Event                          | Guard/Condition (summary)                 | To                 | Main action                          |
|--------------------|--------------------------------|-------------------------------------------|--------------------|--------------------------------------|
| `GET_ECF_ADDRESS`  | `ADDRESS_OBTAINED`             | ECF and CFC connected; no req changes     | `READY`            | `get_ecf_address_action` ➜ `READY`   |
| `GET_ECF_ADDRESS`  | `TOKEN_NOT_VALID_ADDRESS`      | CFC disconnected                          | `INIT`             | Reauth                               |
| `GET_ECF_ADDRESS`  | `RETRY_GET_ADDRESS`            | ECF not connected and limit not reached   | `GET_ECF_ADDRESS`  | Retry `+1`                           |
| `GET_ECF_ADDRESS`  | `LIMIT_GET_ADDRESS`            | `MAX_GET_ADDRESS_ATTEMPTS` exceeded       | `INIT`             | Reset SM                             |
| `GET_ECF_ADDRESS`  | `ADDRESS_UPDATE_REQUIREMENTS`  | Req changed and CFC connected             | `SEND_INIT_REQUEST`| Upload updated reqs                  |
| `INIT`             | `SUCCESS_AUTH`                 | Non-empty token                           | `SEND_INIT_REQUEST`| `init_action` (auth OK)              |
| `INIT`             | `REPEAT_AUTH`                  | Empty token                               | `INIT`             | Reauth                               |
| `READY`            | `RESULT_GIVEN`                 | CFC/ECF connected; no changes             | `READY`            | N/A (no-op)                          |
| `READY`            | `TOKEN_NOT_VALID_READY`        | CFC disconnected                          | `INIT`             | Reauth                               |
| `READY`            | `TOKEN_NOT_VALID_READY_2`      | ECF disconnected                          | `INIT`             | Reauth                               |
| `READY`            | `READY_UPDATE_REQUIREMENTS`    | Req changed and CFC/ECF connected         | `SEND_INIT_REQUEST`| Upload reqs                          |
| `SEND_INIT_REQUEST`| `REQUIREMENTS_UP`              | Reqs uploaded; CFC connected; no changes  | `GET_ECF_ADDRESS`  | Request ECF address                  |
| `SEND_INIT_REQUEST`| `TOKEN_NOT_VALID_REQUIREMENTS` | CFC disconnected                          | `INIT`             | Reauth                               |
| `SEND_INIT_REQUEST`| `RETRY_REQUIREMENTS_UPLOAD`    | Req changed; not uploaded; limit not hit  | `SEND_INIT_REQUEST`| Retry upload                         |
| `SEND_INIT_REQUEST`| `LIMIT_REQUIREMENTS_UPLOAD`    | Attempt limit reached                      | `INIT`             | Reset SM + clear reqs                |
| `SEND_INIT_REQUEST`| `SEND_INIT_UPDATE_REQUIREMENTS`| Req changed; CFC connected                | `SEND_INIT_REQUEST`| Immediate upload                      |


# Requirements-update flow
`dr_sm_update_requirements()` marks changes, triggers the appropriate transition according to state (`READY_UPDATE_REQUIREMENTS`, `ADDRESS_UPDATE_REQUIREMENTS`, etc.), and iterates retries until success or `MAX_REQ_UPLOAD_ATTEMPTS` is reached, in which case it clears `scheduling_t` and resets the SM.


# Function offloading
`dr_sm_offload_function()` runs if the state is `READY`. If not, it triggers the necessary transitions and retries. Synchronous execution performs: (1) upload to DaaS (obtains `fc_id`), (2) `ecf_cli_faas_exec_sync()` and returns `exec_resp--------------------------------------|------------------------------|--------------------------------------------------|
| `current_state`                         | `State_t`                    | Current state                                   |
| `m_t_config`                            | `cognit_config_t`            | Configuration                                   |
| `cfc`                                   | `cognit_frontend_cli_t`      | Cognit Frontend client                          |
| `ecf`                                   | `edge_cluster_frontend_cli_t`| Edge Cluster Frontend client                    |
| `biscuit_token`                         | `char[MAX_TOKEN_LENGTH]`     | Session token                                   |
| `app_req_id`                            | `int`                        | Requirements ID on server                       |
| `m_t_requirements`                      | `scheduling_t`               | Current requirements                            |
| `up_req_counter`, `get_address_counter` | `int`                        | Retry counters                                  |
| `requirements_changed`                  | `bool`                       | Marks if there are pending req changes          |
| `requirements_uploaded`                 | `bool`                       | Marks if requirements already uploaded          |
| `has_*_limit_reached`                   | `int`                        | Flags for limit reached                         |


# Public API
```c
int  dr_state_machine_init(device_runtime_sm_t* pt_dr_sm,
                           cognit_config_t      t_config,
                           faas_t*              pt_faas);

int  dr_state_machine_execute_transition(device_runtime_sm_t* pt_dr_sm,
                                         Event_t             event);

void dr_sm_offload_function(device_runtime_sm_t* pt_dr_sm,
                            faas_t*              pt_faas,
                            void**               pt_exec_response);

e_status_code_t dr_sm_update_requirements(device_runtime_sm_t* pt_dr_sm,
                                          scheduling_t         t_reqs);
```


# Transitions (table)
| From               | Event                          | Guard/Condition (summary)                 | To                 | Main action                          |
|--------------------|--------------------------------|-------------------------------------------|--------------------|--------------------------------------|
| `GET_ECF_ADDRESS`  | `ADDRESS_OBTAINED`             | ECF and CFC connected; no req changes     | `READY`            | `get_ecf_address_action` ➜ `READY`   |
| `GET_ECF_ADDRESS`  | `TOKEN_NOT_VALID_ADDRESS`      | CFC disconnected                          | `INIT`             | Reauth                               |
| `GET_ECF_ADDRESS`  | `RETRY_GET_ADDRESS`            | ECF not connected and limit not reached   | `GET_ECF_ADDRESS`  | Retry `+1`                           |
| `GET_ECF_ADDRESS`  | `LIMIT_GET_ADDRESS`            | `MAX_GET_ADDRESS_ATTEMPTS` exceeded       | `INIT`             | Reset SM                             |
| `GET_ECF_ADDRESS`  | `ADDRESS_UPDATE_REQUIREMENTS`  | Req changed and CFC connected             | `SEND_INIT_REQUEST`| Upload updated reqs                  |
| `INIT`             | `SUCCESS_AUTH`                 | Non-empty token                           | `SEND_INIT_REQUEST`| `init_action` (auth OK)              |
| `INIT`             | `REPEAT_AUTH`                  | Empty token                               | `INIT`             | Reauth                               |
| `READY`            | `RESULT_GIVEN`                 | CFC/ECF connected; no changes             | `READY`            | N/A (no-op)                          |
| `READY`            | `TOKEN_NOT_VALID_READY`        | CFC disconnected                          | `INIT`             | Reauth                               |
| `READY`            | `TOKEN_NOT_VALID_READY_2`      | ECF disconnected                          | `INIT`             | Reauth                               |
| `READY`            | `READY_UPDATE_REQUIREMENTS`    | Req changed and CFC/ECF connected         | `SEND_INIT_REQUEST`| Upload reqs                          |
| `SEND_INIT_REQUEST`| `REQUIREMENTS_UP`              | Reqs uploaded; CFC connected; no changes  | `GET_ECF_ADDRESS`  | Request ECF address                  |
| `SEND_INIT_REQUEST`| `TOKEN_NOT_VALID_REQUIREMENTS` | CFC disconnected                          | `INIT`             | Reauth                               |
| `SEND_INIT_REQUEST`| `RETRY_REQUIREMENTS_UPLOAD`    | Req changed; not uploaded; limit not hit  | `SEND_INIT_REQUEST`| Retry upload                         |
| `SEND_INIT_REQUEST`| `LIMIT_REQUIREMENTS_UPLOAD`    | Attempt limit reached                      | `INIT`             | Reset SM + clear reqs                |
| `SEND_INIT_REQUEST`| `SEND_INIT_UPDATE_REQUIREMENTS`| Req changed; CFC connected                | `SEND_INIT_REQUEST`| Immediate upload                      |

> **Guard notes**: see `*_condition()` functions in `device_runtime_state_machine.c` for the exact logic of each guard.


# Actions by state
- **`init_action`**: initializes CFC, obtains token (`authenticate`), and resets counters.
- **`send_init_request_action`**: uploads requirements to CFC; updates `requirements_uploaded` and `app_req_id`.
- **`get_ecf_address_action`**: requests ECF address from CFC; on success initializes ECF (`ecf_cli_init`).
- **`ready_action`**: enters READY and resets address counter.


# Requirements-update flow
`dr_sm_update_requirements()` marks changes, triggers the appropriate transition according to state (`READY_UPDATE_REQUIREMENTS`, `ADDRESS_UPDATE_REQUIREMENTS`, etc.), and iterates retries until success or `MAX_REQ_UPLOAD_ATTEMPTS` is reached, in which case it clears `scheduling_t` and resets the SM.


# Function offloading
`dr_sm_offload_function()` runs if the state is `READY`. If not, it triggers the necessary transitions and retries. Synchronous execution performs: (1) function upload to DaaS (obtains `fc_id`), (2) `ecf_cli_faas_exec_sync()` and returns `exec_response`.

---


# <a name="cognit_frontend_cli"></a>cognit_frontend_cli.h (Frontend Client)

## Overview
Client for the Cognit Frontend (auth, requirements upload, and ECF address retrieval/negotiation).

## Scheduling model (`scheduling_t`)

**Geolocation**

`geolocation_t`
| Field     | Type  | Units  |
|-----------|-------|--------|
| latitude  | float | degrees|
| longitude | float | degrees|

**Application requirements**

`scheduling_t`
| Field                        | Type           | Units/Range | Description                                 |
|-----------------------------|----------------|-------------|---------------------------------------------|
| flavour                     | `char*`        |             | Flavor/Resource profile                     |
| max_latency                 | `int`          | ms          | Maximum allowed latency                     |
| max_function_execution_time | `float`        | seconds     | Max function execution time                 |
| min_renewable               | `int`          | % (0–100)   | Minimum % of renewable energy               |
| geolocation                 | `geolocation_t`|             | Geographic position                         |

> `scheduling_t` is sent/updated against Cognit Frontend and is part of the resource-negotiation contract.

## Defines & Macros
| Macro                       | Value                 | Description                      |
|----------------------------|-----------------------|----------------------------------|
| `CF_AUTH_ENDPOINT`         | `"v1/authenticate"`   | Authentication endpoint          |
| `CF_REQ_ENDPOINT`          | `"v1/app_requirements"` | Requirements upload            |
| `CF_ECF_ADDRESS_ENDPOINT`  | `"ec_fe"`             | ECF address                      |
| `FUNC_UPLOAD_ENDPOINT`     | `"v1/daas/upload"`    | Function upload to DaaS          |
| `MAX_URL_LENGTH`           | `1024`                | Max URL length                   |
| `CFC_REQ_TIMEOUT`          | `60` s                | Timeout per request              |
| `MAX_TOKEN_LENGTH`         | `512`                 | Max token length                 |
| `MAX_HOSTS/DATASTORES/VNETS`| `15`                 | Array limits in response         |
| `NAME_MAX_LEN`             | `50`                  | Max name length                  |

## Data Structures
- `ecf_response_t` (ID, `name`, arrays `hosts/datastores/vnets`)

> **Typical exposed functions** (summary):
- `cognit_frontend_cli_init()`
- `cognit_frontend_cli_authenticate()`
- `cognit_frontend_cli_update_requirements()` → returns/updates `app_req_id`
- `cognit_frontend_cli_get_ecf_address()` → fills structure with ECF address
- `cfc_get_has_connection()`

**Notes**
- Manages token, timeouts, and endpoint URLs.

---


# Overview
Client for the Cognit Frontend (auth, requirements upload, and ECF address retrieval/negotiation).


# Scheduling model (`scheduling_t`)

**Geolocation**

`geolocation_t`
| Field     | Type  | Units  |
|-----------|-------|--------|
| latitude  | float | degrees|
| longitude | float | degrees|

**Application requirements**

`scheduling_t`
| Field                        | Type           | Units/Range | Description                                 |
|-----------------------------|----------------|-------------|---------------------------------------------|
| flavour                     | `char*`        |             | Flavor/Resource profile                     |
| max_latency                 | `int`          | ms          | Maximum allowed latency                     |
| max_function_execution_time | `float`        | seconds     | Max function execution time                 |
| min_renewable               | `int`          | % (0–100)   | Minimum % of renewable energy               |
| geolocation                 | `geolocation_t`|             | Geographic position                         |

> `scheduling_t` is sent/updated against Cognit Frontend and is part of the resource-negotiation contract.


# Defines & Macros
| Macro                       | Value                 | Description                      |
|----------------------------|-----------------------|----------------------------------|
| `CF_AUTH_ENDPOINT`         | `"v1/authenticate"`   | Authentication endpoint          |
| `CF_REQ_ENDPOINT`          | `"v1/app_requirements"` | Requirements upload            |
| `CF_ECF_ADDRESS_ENDPOINT`  | `"ec_fe"`             | ECF address                      |
| `FUNC_UPLOAD_ENDPOINT`     | `"v1/daas/upload"`    | Function upload to DaaS          |
| `MAX_URL_LENGTH`           | `1024`                | Max URL length                   |
| `CFC_REQ_TIMEOUT`          | `60` s                | Timeout per request              |
| `MAX_TOKEN_LENGTH`         | `512`                 | Max token length                 |
| `MAX_HOSTS/DATASTORES/VNETS`| `15`                 | Array limits in response         |
| `NAME_MAX_LEN`             | `50`                  | Max name length                  |


# Data Structures
- `ecf_response_t` (ID, `name`, arrays `hosts/datastores/vnets`)

> **Typical exposed functions** (summary):
- `cognit_frontend_cli_init()`
- `cognit_frontend_cli_authenticate()`
- `cognit_frontend_cli_update_requirements()` → returns/updates `app_req_id`
- `cognit_frontend_cli_get_ecf_address()` → fills structure with ECF address
- `cfc_get_has_connection()`

**Notes**
- Manages token, timeouts, and endpoint URLs.

---


# <a name="edge_cluster_frontend_cli"></a>edge_cluster_frontend_cli.h (ECF Client)

## Overview
Client for the Edge Cluster Frontend (function upload/execution).

## Public API (summary)
```c
void ecf_cli_init(edge_cluster_frontend_cli_t* pt, char* endpoint);
int  ecf_cli_faas_exec_sync(edge_cluster_frontend_cli_t* pt, char* biscuit_token,
                            int app_req_id, faas_t* faas, void** exec_response);
int  ecf_cli_upload_function_to_daas(edge_cluster_frontend_cli_t* pt, char* biscuit_token,
                                     faas_t* faas);
void ecf_set_has_connection(edge_cluster_frontend_cli_t* pt, bool value);
bool ecf_get_has_connection(edge_cluster_frontend_cli_t* pt);
```

## Parameters and ownership
| Function | Ownership/Notes |
|---------|------------------|
| `ecf_cli_init` | `endpoint` must be `\0`-terminated and persist while the client is in use. |
| `ecf_cli_faas_exec_sync` | Writes to `*exec_response` with `malloc`; **the caller must `free()`**. Returns 0 on success; `<0` platform error; `>0` function error. |
| `ecf_cli_upload_function_to_daas` | Returns internal `fc_id` (>=0) or `<0` on network/serialization error. |

## Typical errors and mapping
| Origin | Code/Condition     | Recommended action                    |
|--------|--------------------|---------------------------------------|
| HTTP   | `401 Unauthorized` | Re-authenticate and restart SM (`TOKEN_NOT_VALID_*` event). |
| HTTP   | `5xx`              | Retry with exponential backoff up to N. |
| Net    | Timeout            | Check `ui32_timeout_ms` and ECF connectivity. |
| PB     | Serialization      | Verify buffer limits and nanopb schema. |

---


# Overview
Client for the Edge Cluster Frontend (function upload/execution).


# Public API (summary)
```c
void ecf_cli_init(edge_cluster_frontend_cli_t* pt, char* endpoint);
int  ecf_cli_faas_exec_sync(edge_cluster_frontend_cli_t* pt, char* biscuit_token,
                            int app_req_id, faas_t* faas, void** exec_response);
int  ecf_cli_upload_function_to_daas(edge_cluster_frontend_cli_t* pt, char* biscuit_token,
                                     faas_t* faas);
void ecf_set_has_connection(edge_cluster_frontend_cli_t* pt, bool value);
bool ecf_get_has_connection(edge_cluster_frontend_cli_t* pt);
```


# Parameters and ownership
| Function | Ownership/Notes |
|---------|------------------|
| `ecf_cli_init` | `endpoint` must be `\0`-terminated and persist while the client is in use. |
| `ecf_cli_faas_exec_sync` | Writes to `*exec_response` with `malloc`; **the caller must `free()`**. Returns 0 on success; `<0` platform error; `>0` function error. |
| `ecf_cli_upload_function_to_daas` | Returns internal `fc_id` (>=0) or `<0` on network/serialization error. |


# Typical errors and mapping
| Origin | Code/Condition     | Recommended action                    |
|--------|--------------------|---------------------------------------|
| HTTP   | `401 Unauthorized` | Re-authenticate and restart SM (`TOKEN_NOT_VALID_*` event). |
| HTTP   | `5xx`              | Retry with exponential backoff up to N. |
| Net    | Timeout            | Check `ui32_timeout_ms` and ECF connectivity. |
| PB     | Serialization      | Verify buffer limits and nanopb schema. |

---


# <a name="cf_parser"></a>cf_parser.h (Frontend Parsers)

## Overview
Parsing utilities to convert between structs and JSON (exchange with Frontend).

## Public API (detailed)
```c
void   cfparser_parse_str_response_as_token(char* token, uint8_t* payload);
int8_t cfparser_parse_requirements_as_str_json(scheduling_t* reqs, uint8_t* buff, size_t* len);
int8_t cfparser_parse_json_str_as_ecf_address(const char* json, ecf_response_t* ecf_res);
int8_t faasparser_parse_fc_as_str_json(faas_t* faas, uint8_t* buff, size_t* len);
```

## Contracts
- **Buffers**: `buff` must have sufficient capacity; `*len` outputs bytes written.
- **Errors**: `JSON_ERR_CODE_OK` (0), `JSON_ERR_CODE_INVALID_JSON` (-1), `JSON_ERR_CODE_OVERFLOW` (-2).
- **Compatibility**: keep optional fields for future extensions.

## Example
```c
uint8_t buf[512]; size_t n=sizeof(buf);
int8_t rc = cfparser_parse_requirements_as_str_json(&reqs, buf, &n);
if (rc==JSON_ERR_CODE_OK) {
    http_send_json((char*)buf, n);
}
```

---


# Overview
Parsing utilities to convert between structs and JSON (exchange with Frontend).


# Public API (detailed)
```c
void   cfparser_parse_str_response_as_token(char* token, uint8_t* payload);
int8_t cfparser_parse_requirements_as_str_json(scheduling_t* reqs, uint8_t* buff, size_t* len);
int8_t cfparser_parse_json_str_as_ecf_address(const char* json, ecf_response_t* ecf_res);
int8_t faasparser_parse_fc_as_str_json(faas_t* faas, uint8_t* buff, size_t* len);
```


# Contracts
- **Buffers**: `buff` must have sufficient capacity; `*len` outputs bytes written.
- **Errors**: `JSON_ERR_CODE_OK` (0), `JSON_ERR_CODE_INVALID_JSON` (-1), `JSON_ERR_CODE_OVERFLOW` (-2).
- **Compatibility**: keep optional fields for future extensions.


# Example
```c
uint8_t buf[512]; size_t n=sizeof(buf);
int8_t rc = cfparser_parse_requirements_as_str_json(&reqs, buf, &n);
if (rc==JSON_ERR_CODE_OK) {
    http_send_json((char*)buf, n);
}
```

---


# <a name="faas_parser"></a>faas_parser.h

## Overview
Parsing of function parameters and response.

## Data Structures
### `SExecResponse`
| Field   | Type  | Description                               |
|---------|-------|-------------------------------------------|
| `code`  | `int` | Execution return code                     |
| `result`| `void*` | Pointer to result (caller owns)         |

> **Note**: document size/type limits of the payload according to nanopb messages.

---


# Overview
Parsing of function parameters and response.


# Data Structures
## `SExecResponse`
| Field   | Type  | Description                               |
|---------|-------|-------------------------------------------|
| `code`  | `int` | Execution return code                     |
| `result`| `void*` | Pointer to result (caller owns)         |

> **Note**: document size/type limits of the payload according to nanopb messages.

---


# `SExecResponse`
| Field   | Type  | Description                               |
|---------|-------|-------------------------------------------|
| `code`  | `int` | Execution return code                     |
| `result`| `void*` | Pointer to result (caller owns)         |

> **Note**: document size/type limits of the payload according to nanopb messages.

---


# <a name="pb_parser"></a>pb_parser.h

## Overview
Nanopb serialization/deserialization for FaaS messages.

## Public API
```c
void pb_parser_init(faas_t* pt_faas);
int  pb_serialize_faas_param(faas_t* pt_faas, uint8_t* buf, size_t buf_len, size_t* out_len);
int  pb_deserialize_faas_param(uint8_t* res_buf, size_t buf_len, size_t* res_len, void** result);
```

**Ownership**: the caller manages all buffers and frees `result`.

---


# Overview
Nanopb serialization/deserialization for FaaS messages.


# Public API
```c
void pb_parser_init(faas_t* pt_faas);
int  pb_serialize_faas_param(faas_t* pt_faas, uint8_t* buf, size_t buf_len, size_t* out_len);
int  pb_deserialize_faas_param(uint8_t* res_buf, size_t buf_len, size_t* res_len, void** result);
```

**Ownership**: the caller manages all buffers and frees `result`.

---


# <a name="cognit_http"></a>cognit_http.h

## Overview
HTTP(S) abstraction for communication with the platform.

## Data Structures
- `http_config_t`: `c_url`, `c_method`, `c_token`/`c_username`/`c_password`, `ui32_timeout_ms`, `t_http_response`.
- `http_response_t`: response buffer, size, and `l_http_code`.

## Public API
```c
int8_t my_http_send_req_cb(const char* c_buffer, size_t size, http_config_t* config);
```
**Timeouts** controlled by `ui32_timeout_ms`.

---


# Overview
HTTP(S) abstraction for communication with the platform.


# Data Structures
- `http_config_t`: `c_url`, `c_method`, `c_token`/`c_username`/`c_password`, `ui32_timeout_ms`, `t_http_response`.
- `http_response_t`: response buffer, size, and `l_http_code`.


# Public API
```c
int8_t my_http_send_req_cb(const char* c_buffer, size_t size, http_config_t* config);
```
**Timeouts** controlled by `ui32_timeout_ms`.

---


# <a name="cognit_encoding"></a>cognit_encoding.h

## Overview
Base64 (encode/decode) and SHA-256 hash.

## Public API
```c
int cognit_base64_encode(unsigned char str_b64_buff[], size_t buff_len, size_t *base64_len, char str[], int str_len);
int cognit_base64_decode(char decoded_buff[], size_t buff_size, size_t* decoded_len, const unsigned char* str, size_t str_len);
int cognit_hash(const unsigned char* str, size_t str_len, unsigned char hash[]);
```

---


# Overview
Base64 (encode/decode) and SHA-256 hash.


# Public API
```c
int cognit_base64_encode(unsigned char str_b64_buff[], size_t buff_len, size_t *base64_len, char str[], int str_len);
int cognit_base64_decode(char decoded_buff[], size_t buff_size, size_t* decoded_len, const unsigned char* str, size_t str_len);
int cognit_hash(const unsigned char* str, size_t str_len, unsigned char hash[]);
```

---


# <a name="logger"></a>logger.h

Logging macros (`COGNIT_LOG_DEBUG/INFO/ERROR/TRACE`). Verbosity control via `COGNIT_LOG_LEVEL`.

---


# <a name="nanopb_serialization"></a>nanopb serialization

Schemas in `cognit/nanopb/*.pb.h`. Default max size: **512 B** (configurable). Maintain backward compatibility.

---
