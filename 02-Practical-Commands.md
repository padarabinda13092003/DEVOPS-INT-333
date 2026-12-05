# Unit II – Advanced Puppet: Commands and Practical Guide

> Commands below are examples for Linux systems. Package names, service names, paths, and Puppet subcommands can vary by distribution and Puppet release. Check your lab environment before running commands.

## 1. Inspect Puppet installation and configuration

| Command | Short description |
|---|---|
| `puppet --version` | Prints the Puppet version. |
| `puppet help` | Lists Puppet command help. |
| `puppet config print server` | Shows the configured Puppet Server name. |
| `puppet config print certname` | Shows the Agent certificate name. |
| `puppet config print confdir` | Shows the configuration directory. |
| `puppet config print environment` | Shows the configured environment. |
| `sudo systemctl status puppetserver` | Checks Puppet Server service status, if installed as a systemd service. |
| `sudo systemctl status puppet` | Checks Puppet Agent service status, if present. |

## 2. Package management manifest

Create `package.pp`:
```puppet
package { 'nginx':
  ensure => installed,
}
```
Run:
```bash
sudo puppet parser validate package.pp
sudo puppet apply --noop package.pp
sudo puppet apply package.pp
```
- `parser validate` checks syntax.
- `--noop` previews intended changes.
- `puppet apply` enforces the desired package state.

To request removal:
```puppet
package { 'nginx':
  ensure => absent,
}
```

## 3. Service management manifest

Create `service.pp`:
```puppet
service { 'nginx':
  ensure => running,
  enable => true,
}
```
Run:
```bash
sudo puppet apply --noop service.pp
sudo puppet apply service.pp
systemctl status nginx
```
The manifest asks Puppet to keep the service running and enabled at boot.

## 4. Module commands

| Command | Short description |
|---|---|
| `puppet module list` | Lists installed modules. |
| `puppet module search apache` | Searches for modules matching a term, if supported by the installed CLI. |
| `puppet module install puppetlabs-apache` | Installs the Apache module from the configured module source. |
| `puppet module uninstall puppetlabs-apache` | Removes the named module. |

Check module documentation and compatibility before installing modules in a production environment.

## 5. Agent and certificate workflow

On the Agent, configure the Server in `puppet.conf` (the exact file path depends on installation), then run:
```bash
sudo puppet agent --test
```
On the Puppet Server, inspect and sign the expected request:
```bash
sudo puppetserver ca list
sudo puppetserver ca sign --certname agent1.example.test
```
Then retry on the Agent:
```bash
sudo puppet agent --test
```
Only sign a certificate after verifying the requesting machine's identity. Some older Puppet versions use different CA commands.

## 6. Classes and manifests

Create `webserver/manifests/init.pp`:
```puppet
class webserver {
  package { 'nginx':
    ensure => installed,
  }

  service { 'nginx':
    ensure  => running,
    enable  => true,
    require => Package['nginx'],
  }
}
```
For a simple local test, create `class-test.pp`:
```puppet
include webserver
```
Run from a module-aware environment where the module is on Puppet's module path:
```bash
sudo puppet apply --modulepath=. class-test.pp
```

## 7. Templates and dynamic configuration

A template file may use ERB syntax, for example `templates/index.html.erb`:
```erb
<h1>Server: <%= @hostname %></h1>
```
A Puppet file resource can render it:
```puppet
file { '/var/www/html/index.html':
  ensure  => file,
  content => epp('myweb/index.html.epp'),
}
```
This example uses EPP rather than ERB. For ERB templates, use the appropriate `template()` function and a `.erb` file. Template function availability depends on the Puppet language version and module context. Do not mix ERB and EPP syntax.

## 8. Useful validation and troubleshooting

| Command | Short description |
|---|---|
| `puppet parser validate site.pp` | Checks manifest syntax. |
| `sudo puppet apply --noop site.pp` | Previews local changes. |
| `sudo puppet apply --verbose site.pp` | Shows detailed apply output. |
| `sudo puppet agent --test --noop` | Tests Agent catalog without enforcing changes. |
| `sudo journalctl -u puppetserver` | Reads Puppet Server systemd logs. |
| `sudo journalctl -u puppet` | Reads Agent service logs if the unit exists. |

## 9. Practical evidence checklist
1. Show Puppet version.
2. Show effective Server and certificate-name settings.
3. Validate a package manifest.
4. Preview with `--noop`.
5. Apply a package or file resource.
6. Verify the resulting package, file, or service.
7. If your lab includes a Server/Agent setup, show the certificate request, signing, and successful Agent run.
