# Unit II – Advanced Puppet: Complete Theory Notes

## 1. Puppet Configuration
Puppet configuration controls how the Puppet Server and Agent behave. Configuration is commonly stored in `puppet.conf`, with sections such as `[main]`, `[server]`, and `[agent]`. Settings can define the server address, certificate name, environment, run interval, and configuration directories. Use `puppet config print <setting>` to inspect effective settings. Exact defaults can differ by Puppet version and installation method.

## 2. Managing Packages in Puppet
The `package` resource manages software packages through the host's package provider (for example, apt or yum). Common attributes include `ensure`, `name`, `provider`, and `source`. `ensure => installed` requests installation; `ensure => absent` requests removal; a version string can request a particular version if the provider supports it.

Example:
```puppet
package { 'nginx':
  ensure => installed,
}
```
Package names and provider capabilities vary by operating system.

## 3. Puppet Modules
A module is a reusable, structured collection of Puppet code, files, templates, and metadata. Modules usually contain directories such as `manifests/`, `files/`, `templates/`, and `lib/`. A module helps organize configuration and share it across environments. The main manifest is commonly `manifests/init.pp`. Modules can be installed from a module repository or developed locally.

## 4. Monitoring Web Servers
Puppet can ensure that web-server packages are installed, configuration files are present, and services are running and enabled. Puppet is a configuration-management tool, not a full metrics-monitoring system. Pair it with a monitoring tool when you need availability checks, performance metrics, alerting, or dashboards.

Example:
```puppet
package { 'nginx':
  ensure => installed,
}
service { 'nginx':
  ensure  => running,
  enable  => true,
  require => Package['nginx'],
}
```

## 5. Load-Balancing Clusters
A load-balancing cluster distributes incoming requests across multiple backend servers. Puppet can configure the load balancer and backend web servers consistently by managing packages, configuration files, and services. A typical design has a load balancer in front of two or more web servers. Health checks and traffic distribution are generally provided by the load-balancing software, not Puppet itself.

## 6. Scaling a Puppet Environment
A Puppet environment can scale by organizing nodes into roles, using reusable modules, separating environments (such as development, test, and production), and managing code through version control. Larger deployments may use compile-server capacity, appropriate Agent run intervals, reliable DNS and time synchronization, and controlled deployment practices. Avoid duplicating nearly identical manifests across many nodes.

## 7. Connecting Puppet Agent with Puppet Master/Server
The Agent needs network access to the Puppet Server, a correct server name, working DNS or host resolution, and trusted certificates. A typical first-connection process is:
1. Configure the Agent's server setting.
2. Run an Agent test to submit a certificate request.
3. On the Server, inspect pending certificate requests.
4. Sign the expected Agent certificate.
5. Run the Agent again and verify catalog application.

Use only trusted client certificate requests. Modern Puppet Server installations commonly use `puppetserver ca`; older installations may use different certificate-management commands.

## 8. Making Configuration Dynamic
Dynamic configuration uses variables, facts, and templates to produce values appropriate to each node. Facts describe the node, such as its operating system or hostname. Templates (often ERB) can insert variables into configuration files. This avoids maintaining a separate static file for every server.

## 9. Extending Puppet
Puppet can be extended through modules, custom facts, providers, resource types, and functions. Extensions should be version-controlled, documented, tested, and compatible with the Puppet version in use. Prefer an existing maintained module when it meets the requirement rather than writing a custom extension unnecessarily.

## 10. Puppet Classes and Functions
A class groups related resources into a reusable unit of configuration. A class can be declared in a node's catalog and can accept parameters. Functions calculate or transform values during catalog compilation; they do not directly manage system resources. Puppet includes built-in functions, and custom functions can be developed when required.

Example class:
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
Declare it with `include webserver`.

## 11. Custom Functions
A custom function adds reusable logic to Puppet's language. Modern Puppet functions are generally written in Ruby and placed in a module's `lib/puppet/functions/` directory. Function APIs and implementation conventions are version-sensitive. Keep custom functions small, deterministic, tested, and free of side effects.

## 12. Using Puppet via Command Line
Puppet provides commands for applying manifests, validating syntax, inspecting resources, running Agents, and managing modules. Common examples:
- `puppet --version`: show installed version.
- `puppet help`: show command help.
- `puppet parser validate site.pp`: validate manifest syntax.
- `puppet apply site.pp`: apply a manifest locally.
- `puppet agent --test`: request and apply a catalog from the Server.

## 13. Managing Resources with `puppet apply`
`puppet apply` compiles and applies a manifest locally. It is useful for standalone systems, labs, and testing a resource before central deployment. Use `--noop` to preview changes without enforcing them, and validate syntax before applying. Run with appropriate privileges when the resources require administrative access.

## 14. Puppet Manifests
A manifest is a `.pp` file containing Puppet code. It declares resources and their desired state. Resources have a type, title, and attributes. Relationships such as `require`, `before`, `notify`, and `subscribe` control ordering and refresh behavior. Manifests should be readable, modular, validated, and stored in version control.

### Quick revision
- Configuration: controls Puppet Server/Agent behavior.
- Package resource: manages software.
- Module: reusable Puppet code structure.
- Class: groups related resources.
- Function: computes or transforms values.
- Template: generates dynamic file content.
- `puppet apply`: applies a manifest locally.
- Agent/Server: communicate using authenticated certificates.
