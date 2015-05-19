# Reporting Side REST Interface

This page describes the REST interface that faces those MTT tools that need to access the testing database. Primarily, this means the MTT Reporter.

The server is running on a development machine at the following URL:
 * <http://flux.cs.uwlax.edu:9090/>

The interface is broken into three categories of queries:
 * [/fields](#fields) - A listing of the fields available for searching/sorting
 * [/summary](#summary) - Perform a search and report aggregated "summary" data
 * [/detail](#detail) - Perform a search and report "detailed" data

Current limitations:
 * Does not support performance data

## <a name="fields"></a>/fields

**Title:** Show all search parameter fields and their descriptions.

**URL:** `/fields`

**Method:** GET

**URL Params:** None

**Data Params:** None

**Example JSON Output:**
````
{
    "detail": {
        "bandwidth_avg": "Bandwidth avg.",
        "bandwidth_max": "Bandwidth max.",
        "bandwidth_min": "Bandwidth min.",
        "configure_arguments": "Configure arguments",
        "description": "Description",
        "environment": "Environment",
        "full_command": "Command",
        "latency_avg": "Latency avg.",
        "latency_max": "Latency max.",
        "latency_min": "Latency min.",
        "launcher": "Launcher",
        "merge_stdout_stderr": "Merge stdout stderr",
        "message_size": "Message size",
        "message_size_range": "Message sizes",
        "mtt_client_version": "MTT version",
        "mtt_version_major": "MTT version major",
        "mtt_version_minor": "MTT version minor",
        "network": "Network",
        "parameters": "Runtime Parameters",
        "resource_mgr": "Resource Manager",
        "result_message": "Result message",
        "result_stderr": "Stderr",
        "result_stdout": "Stdout",
        "start_timestamp": "Date range",
        "submit_timestamp": "Date range",
        "test_result": "Test result",
        "username": "Username",
        "value": "Value"
    },
    "summary": {
        "all_phases": "All phases",
        "bitness": "Bitness",
        "compiler_name": "Compiler",
        "compiler_version": "Compiler version",
        "compute_cluster": "Cluster",
        "duration": "Duration",
        "endian": "Endian",
        "exit_signal": "Signal",
        "exit_value": "Exit value",
        "hostname": "Hostname",
        "http_username": "Org",
        "local_username": "Local username",
        "mpi_get": "MPI get",
        "mpi_install": "MPI install",
        "mpi_install_fail": "MPI install Fail",
        "mpi_install_pass": "MPI install Pass",
        "mpi_name": "MPI name",
        "mpi_version": "MPI version",
        "np": "np",
        "os_name": "OS",
        "os_version": "OS version",
        "platform_hardware": "Hardware",
        "platform_name": "Platform name",
        "platform_type": "Platform type",
        "test_build": "Test build",
        "test_build_fail": "Test build Fail",
        "test_build_pass": "Test build Pass",
        "test_name": "Test",
        "test_run": "Test run",
        "test_run_fail": "Test run Fail",
        "test_run_pass": "Test run Pass",
        "test_run_perf": "Test run Perf",
        "test_run_skip": "Test run Skip",
        "test_run_timed": "Test run Timed",
        "test_suite_name": "Test Suite",
        "trial": "Trial",
        "vpath_mode": "Vpath mode"
    },
    "unsorted": {
        "_build_f": "fail",
        "_build_p": "pass",
        "_mpi_f": "fail",
        "_mpi_p": "pass",
        "_run_f": "fail",
        "_run_l": "latency_bandwidth",
        "_run_p": "pass",
        "_run_s": "skipped",
        "_run_t": "timed_out",
        "bandwidth_avg": "Average Bandwidth",
        "bandwidth_max": "Maximum Bandwidth",
        "bandwidth_min": "Minimum Bandwidth",
        "fail": "Fail",
        "latency_avg": "Average Latency",
        "latency_bandwidth": "Perf",
        "latency_max": "Maximum Latency",
        "latency_min": "Minimum Latency",
        "pass": "Pass",
        "results": "Results",
        "skip": "Skip",
        "skipped": "Skip",
        "submit": "Submit",
        "timed": "Timed",
        "timed_out": "Timed"
    }
}
````

