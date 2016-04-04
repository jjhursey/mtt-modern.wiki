# Submit Side REST Interface

This page describes the REST interface to which the MTT Client can submit test results.

The server is running at:
 * <https://mtt.open-mpi.org/submit/cpy/api/>
 * Note that you will need MTT credentials to interact with the interface

The interface is broken into the following parts:
 * [/](#ping) - Ping the server to see if it is running
 * [/serial](#serial) - Request a `client_serial`
 * [/submit](#submit) - Submit data to the server


## <a name="ping"></a>/

**Title:** Ping the server to see if it is running.

**URL:** `/`

**Method:** GET

**URL Params:** None

**Data Params:** None

**Example JSON Output:**

On success:
```json
{
    "status": 0,
    "status_message": "Success"
}
```

Or if the server is not running you will see this text:
```text
Sorry, the MTT Server does not seem to be running!
```