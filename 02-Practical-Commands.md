# Unit III – Nagios Monitoring: Commands and Practical Guide

> These are common Linux examples, not a universal installation script. Nagios package names, paths, service names, and web configuration vary by distribution and release. Prefer the official instructions for your exact Nagios version.

## 1. System preparation

| Command | Short description |
|---|---|
| `cat /etc/os-release` | Identifies the Linux distribution. |
| `sudo apt-get update` | Refreshes package metadata on Debian/Ubuntu. |
| `sudo apt-get install <package>` | Installs a package using APT. |
| `sudo dpkg -i package.deb` | Installs a local Debian package; dependencies may need repair. |
| `sudo yum install <package>` | Installs a package on older RHEL-family systems. |
| `sudo dnf install <package>` | Installs a package on newer RHEL-family systems. |
| `sudo rpm -ivh package.rpm` | Installs a local RPM package. |
| `sudo systemctl status apache2` | Checks Apache on Debian/Ubuntu. |
| `sudo systemctl status httpd` | Checks Apache on many RHEL-family systems. |

## 2. Nagios service commands

Depending on the installation, the service may be named `nagios` or `nagios4`.

```bash
sudo systemctl status nagios
sudo systemctl start nagios
sudo systemctl stop nagios
sudo systemctl restart nagios
sudo systemctl enable nagios
```
These commands inspect, start, stop, restart, and enable the Nagios service. Use the service name actually installed on your machine.

## 3. Web server commands

Debian/Ubuntu examples:
```bash
sudo systemctl status apache2
sudo systemctl restart apache2
```
RHEL-family examples:
```bash
sudo systemctl status httpd
sudo systemctl restart httpd
```

## 4. Configuration validation

A source installation commonly provides a validation command similar to:
```bash
sudo /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
```
Description: checks Nagios configuration syntax and object definitions. If installed from packages, the binary and configuration paths may differ.

## 5. Plugin checks

If the Nagios plugins are installed, paths commonly resemble `/usr/local/nagios/libexec/` or a distribution-specific plugin directory.

```bash
/usr/local/nagios/libexec/check_http -H example.com
```
Description: performs an HTTP check against the specified host.

```bash
/usr/local/nagios/libexec/check_ping -H 127.0.0.1 -w 100,20% -c 500,60%
```
Description: checks ping response time and packet loss using warning and critical thresholds. Plugin options can differ by version; run the plugin with `--help`.

## 6. Inspect logs and processes

| Command | Short description |
|---|---|
| `sudo journalctl -u nagios` | Reads systemd logs for the Nagios unit. |
| `sudo journalctl -u apache2` | Reads Apache logs on Debian/Ubuntu. |
| `sudo journalctl -u httpd` | Reads Apache logs on RHEL-family systems. |
| `ps aux | grep nagios` | Searches process list for Nagios. |
| `sudo ss -tulpn` | Displays listening network sockets. |
| `curl -I http://localhost` | Checks HTTP response headers from the local server. |

## 7. Simple web application check

Create a simple page in the web server document root, for example:
```bash
echo '<h1>Nagios Web Monitoring Lab</h1>' | sudo tee /var/www/html/index.html
```
Verify locally:
```bash
curl -I http://localhost
curl http://localhost
```
Then run the HTTP plugin check if installed:
```bash
/usr/local/nagios/libexec/check_http -H 127.0.0.1
```

## 8. Package inventory and help

```bash
dpkg -l | grep nagios
```
Lists installed Nagios-related Debian packages.

```bash
rpm -qa | grep nagios
```
Lists installed Nagios-related RPM packages.

```bash
/usr/local/nagios/libexec/check_http --help
```
Displays options for the HTTP plugin.

## 9. Practical checklist
1. Identify OS and version.
2. Install Nagios using the method specified by your lab.
3. Install required plugins.
4. Set up and secure the web server interface.
5. Validate Nagios configuration.
6. Start services and verify status.
7. Run an HTTP plugin check manually.
8. Add or verify a host and service in configuration.
9. Open the web interface and inspect Hosts and Services.
10. Demonstrate a planned downtime or comment if required by the lab.
