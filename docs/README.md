{{- generatedHeader }}
# SSH Connectivity Monitor Integration for Elastic

## Overview

The SSH Connectivity Monitor integration for Elastic enables continuous monitoring of SSH service availability and connectivity. This integration periodically attempts SSH connections to specified hosts and reports connection status, response times, and any errors encountered.

This integration facilitates proactive monitoring of SSH services, helping you detect connectivity issues, measure response times, and maintain visibility into your SSH infrastructure health.

### Compatibility

This integration is compatible with:
* SSH protocol version 2
* Any SSH server (OpenSSH, dropbear, etc.)
* Linux, macOS, and Unix-like systems with SSH client installed
* Elastic Agent 8.0+

### How it works

The integration uses a script-based input that executes periodic SSH connection tests. For each check interval:

1. The agent executes a bash script that attempts an SSH connection to the configured host
2. The script measures connection time and captures any error messages
3. Results are formatted as JSON and ingested into Elasticsearch
4. Metrics include connection status (up/down), response time, and detailed messages

## What data does this integration collect?

The SSH Connectivity Monitor integration collects metrics including:
* SSH connection status (up/down)
* Connection response time in milliseconds
* Target host and port information
* Error messages for failed connections
* Event metadata (kind, type, category, outcome)

### Supported use cases

* **Service Availability Monitoring**: Continuously monitor SSH service availability across your infrastructure
* **Performance Tracking**: Track SSH connection response times and identify performance degradation
* **Alerting**: Set up alerts for SSH service downtime or slow response times
* **Security Monitoring**: Detect when SSH services become unavailable, potentially indicating security incidents
* **Compliance**: Maintain audit trails of SSH service availability

## What do I need to use this integration?

* Elastic Agent installed on a host with network access to the target SSH servers
* SSH client (`ssh`) installed on the Elastic Agent host
* (Optional) `sshpass` utility if using password-based authentication
* SSH credentials (username + password or SSH private key) for authentication
* Network connectivity from Elastic Agent host to target SSH servers on the specified port

## How do I deploy this integration?

### Agent-based deployment

Elastic Agent must be installed. For more details, check the Elastic Agent [installation instructions](docs-content://reference/fleet/install-elastic-agents.md). You can install only one Elastic Agent per host.

Elastic Agent is required to execute the SSH connectivity checks and ship the metrics to Elastic, where the events will be indexed and available for visualization and alerting.

### Onboard / configure

1. **Add the SSH Connectivity Monitor integration** to your Elastic Agent policy in Fleet
2. **Configure the SSH check parameters**:
   - **SSH Host**: Hostname or IP address of the SSH server to monitor (required)
   - **SSH Port**: Port number (default: 22)
   - **Check Period**: How often to perform checks (default: 60s)
   - **Connection Timeout**: Maximum time to wait for connection (default: 10s)
3. **Configure authentication** (choose one method):
   - **SSH Username + Password**: Provide username and password (requires `sshpass` on agent host)
   - **SSH Username + Private Key**: Provide username and path to SSH private key file
   - **No authentication**: For servers that allow connection without authentication (testing only)
4. **Save the integration** and assign it to your Elastic Agent
5. **Monitor the data stream** `test_ep.ssh_check` for incoming metrics

### Validation

To verify the integration is working:

1. Check Fleet to ensure the Elastic Agent is online and healthy
2. Navigate to **Discover** in Kibana and filter for `data_stream.dataset: "test_ep.ssh_check"`
3. You should see documents appearing at your configured check interval
4. Verify the `ssh.status` field shows "up" for successful connections or "down" for failures
5. Check the `ssh.response_time_ms` field for connection timing metrics

Example KQL queries:
```
data_stream.dataset: "test_ep.ssh_check" and ssh.status: "down"
data_stream.dataset: "test_ep.ssh_check" and ssh.response_time_ms > 1000
```

## Troubleshooting

For help with Elastic ingest tools, check [Common problems](https://www.elastic.co/docs/troubleshoot/ingest/fleet/common-problems).

### Common issues

**SSH connection always fails**
- Verify the SSH host and port are correct and accessible from the Elastic Agent host
- Check network connectivity: `telnet <ssh_host> <ssh_port>` from the agent host
- Verify SSH credentials are correct
- Check if the SSH server requires specific authentication methods

**Password authentication not working**
- Ensure `sshpass` utility is installed on the Elastic Agent host
- Install with: `apt-get install sshpass` (Debian/Ubuntu) or `yum install sshpass` (RHEL/CentOS)

**Private key authentication not working**
- Verify the private key file path is correct and accessible to the Elastic Agent
- Ensure the private key has proper permissions (typically 600)
- Check that the private key format is supported (OpenSSH format recommended)

**No data appearing in Elasticsearch**
- Check Elastic Agent logs for errors: `elastic-agent logs`
- Verify the integration is added to the correct agent policy
- Ensure the Elastic Agent is enrolled and online in Fleet

## Scaling

For more information on architectures that can be used for scaling this integration, check the [Ingest Architectures](https://www.elastic.co/docs/manage-data/ingest/ingest-reference-architectures) documentation.

To monitor multiple SSH servers:
- Add multiple configurations of this integration to your agent policy, one for each SSH host
- Distribute checks across multiple Elastic Agents to reduce load on individual agents
- Adjust check periods based on your monitoring requirements and agent capacity

## Reference

### ssh_check

The `ssh_check` data stream provides SSH connectivity metrics by attempting SSH connections to configured hosts.

#### ssh_check fields

{{ fields "ssh_check" }}

#### Sample Event

{{ event "ssh_check" }}

### Inputs used

{{ inputDocs }}
