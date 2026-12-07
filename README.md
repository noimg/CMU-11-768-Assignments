## Overview

[Course Website](https://www.cmu-agents.com/)

## Details

### Assignment 1

- `uv run modal setup` failed with `Could not connect to the Modal server.`

  Related pull: https://github.com/cmu-agents/assignment-1/pull/5

  Change:
    
    ```
    -    "modal>=1.5.3",
    +    "modal[api-proxy-support]==1.7.0",
    ```
