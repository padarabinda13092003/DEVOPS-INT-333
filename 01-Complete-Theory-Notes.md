# Unit III – Nagios Monitoring: Complete Theory Notes

## 1. Continuous Monitoring Concepts
Continuous monitoring is the ongoing collection and evaluation of information about systems, applications, networks, and services. It helps teams detect failures, performance degradation, capacity problems, and security-relevant events.

### Importance and benefits
- Detects outages and faults early.
- Improves service availability.
- Helps identify performance bottlenecks.
- Supports capacity planning.
- Provides operational visibility.
- Helps teams respond before small issues become major incidents.

Monitoring should define what matters, acceptable thresholds, alert ownership, and escalation procedures. Too many low-value alerts create alert fatigue.

## 2. Introduction to Nagios
Nagios is an infrastructure monitoring system used to monitor hosts, services, and network resources. Nagios Core is the open-source monitoring engine. It evaluates checks, records states, and can notify administrators when configured conditions occur.

### Features
- Host and service monitoring.
- Plugin-based checks.
- Alerting and notification configuration.
- Event handlers.
- Web interface for status and history.
- Extensible checks for applications and infrastructure.

## 3. Nagios Architecture
A typical Nagios Core installation includes:
1. **Nagios Core:** Schedules checks, processes results, tracks states, and triggers notifications.
2. **Plugins:** Executable check programs that test hosts or services and return status plus text output.
3. **Configuration files:** Define hosts, services, commands, contacts, time periods, and dependencies.
4. **Web interface:** Displays monitoring status and operational information.
5. **Notification mechanism:** Sends alerts using configured commands and contacts.
6. **Monitored hosts:** Systems or devices being checked, directly or through agents/add-ons such as NRPE.

Nagios Core itself does not automatically know how to check every service. Plugins perform the checks.

## 4. Nagios Plugins
Plugins are programs invoked by Nagios to perform checks. They return a status code and a short output message. Common plugin exit codes are:
- `0`: OK
- `1`: WARNING
- `2`: CRITICAL
- `3`: UNKNOWN

Examples include checks for HTTP, disk usage, CPU load, ping, and SSH. The plugin output and exit code are used by Nagios to determine service state.

## 5. Soft and Hard States
A **soft state** occurs when a check changes state but has not yet met the configured retry criteria. Nagios may retry the check before treating the condition as confirmed.

A **hard state** is a confirmed state after the configured check attempts or an applicable state transition rule. Notifications and event handlers are commonly associated with hard-state changes, depending on configuration.

This retry model helps reduce alerts caused by transient failures.

## 6. Installation of Nagios
Nagios can be installed using distribution packages or by compiling from source. The exact package availability and steps vary by Linux distribution and Nagios version.

### Package-manager approach
- Debian/Ubuntu systems use APT packages such as `apt-get` and `.deb` packages managed by `dpkg`.
- Red Hat-family systems use DNF/YUM and RPM packages.
- Package names and repository versions may differ.

### Source-compilation approach
A source installation generally involves:
1. Installing build tools and prerequisites.
2. Downloading the official Nagios Core source.
3. Extracting the archive.
4. Configuring the build.
5. Compiling and installing.
6. Installing plugins.
7. Configuring the web server and CGI access.
8. Validating configuration and starting services.

Follow the official installation instructions for the selected Nagios release rather than mixing commands from different releases.

## 7. Installing Prerequisites
Typical prerequisites for a source-based Linux installation may include a compiler, make, development libraries, a web server, CGI support, PHP components where required by the selected interface, and user/group setup. The precise list depends on the Nagios release and operating system.

## 8. Setting Up the Web Server
The Nagios web interface commonly runs through a web server such as Apache. The web server configuration provides access to status pages and CGI programs. Authentication should be enabled and access restricted to authorized administrators. Do not expose an administrative monitoring interface publicly without appropriate network and access controls.

## 9. Command-Line Interfaces
Nagios administration uses Linux commands, service-management commands, configuration validation tools, and plugin executables. Administrators can inspect service status, validate configuration, run plugins manually, and review logs. The exact validation binary path depends on the installation.

## 10. Nagios Configuration
Nagios configuration defines:
- Hosts and their addresses.
- Services associated with hosts.
- Check commands and plugin arguments.
- Check intervals and retry settings.
- Contacts and notification periods.
- Host/service dependencies and groups.

Configuration should be validated before restarting or reloading Nagios.

## 11. Monitoring Web Servers
A web-server service check commonly tests whether an HTTP endpoint responds as expected. A plugin such as `check_http` can check a host, port, URL path, or expected response. A host may be reachable while its web service is unavailable, so host and service checks provide different information.

## 12. Built-in Web Interface
The Nagios web interface provides operational views for:
- **Hosts:** Displays monitored machine status.
- **Services:** Displays individual service-check status.
- **Downtimes:** Schedules planned maintenance periods to suppress expected alerts.
- **Comments:** Adds context to a host or service.
- **Information:** Shows status details, check output, and related monitoring information.

Use the interface to investigate alerts, not merely to acknowledge them. Record the reason for maintenance and remove obsolete downtime entries.

## 13. Deploying a Simple Web Application on a Server
A simple web application can be deployed by installing a web server, placing application files in its document root, configuring the service, and verifying access through a browser or HTTP check. Nagios can then monitor the endpoint. Keep deployment and monitoring as separate responsibilities: the web server hosts the application, while Nagios checks its availability.

### Revision summary
- Continuous monitoring provides ongoing operational visibility.
- Nagios Core schedules and evaluates checks.
- Plugins perform the actual tests.
- Plugin codes: OK `0`, WARNING `1`, CRITICAL `2`, UNKNOWN `3`.
- Soft states are retry/intermediate states; hard states are confirmed.
- Hosts represent machines/devices; services represent checks on them.
- Downtime is used for planned maintenance.
