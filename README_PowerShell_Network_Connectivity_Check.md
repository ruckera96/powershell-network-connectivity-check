# PowerShell Network Connectivity Check

A small Windows troubleshooting lab using PowerShell to inspect the computer's IP configuration and test whether it can reach a website over TCP port 443 (HTTPS).

## Project goal

Practice basic network troubleshooting commands and record a clear result without changing the computer's network settings.

## Environment and tools

- Windows
- Windows PowerShell or PowerShell
- `Get-NetIPConfiguration`
- `Test-NetConnection`

## Commands used

Inspect the active network configuration:

```powershell
Get-NetIPConfiguration
```

Test TCP connectivity to Microsoft's website on port 443:

```powershell
Test-NetConnection www.microsoft.com -Port 443
```

The second command checks whether a TCP connection to that host and port succeeds. It does not change network settings.

## Result

In my test, the output showed:

```text
TcpTestSucceeded : True
```

This confirmed that the computer could establish a TCP connection to `www.microsoft.com` on port 443 at the time of the test. Results can vary with the network, firewall, DNS, or website availability.

## Troubleshooting approach

1. Check the IP configuration and note the active adapter, IP address, gateway, and DNS information.
2. Run the TCP test and read `TcpTestSucceeded`.
3. If the result is `False`, check whether the network is connected, whether the destination resolves, and whether a firewall or network policy blocks the connection.
4. Record findings before making any configuration changes.

## Skills practiced

- Inspecting Windows network configuration
- Testing TCP connectivity to a specific host and port
- Reading PowerShell command output
- Documenting a test result and its limits
- Troubleshooting without making unrequested network changes

## Safety and privacy

- This test checks connectivity to a public website; it is not a vulnerability scan or penetration test.
- Share only sanitized output. Remove public or private IP addresses, device names, usernames, and other identifying network details from screenshots before posting.
- Do not include passwords, Wi-Fi credentials, tokens, or private network configuration in this repository.

## Evidence to add

Add a sanitized screenshot or copied output showing the command and `TcpTestSucceeded` result. Do not add output containing private network details.
