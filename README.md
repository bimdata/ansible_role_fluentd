Ansible role Fluentd
=========

This role installs and configures Fluentd.

Requirements
------------

* This role only supports fluent-package v6 (Fluentd 1.19), on Debian 12 (Bookworm) and Debian 13 (Trixie).
* It is only tested on Debian 12.x (Bookworm).

Role Variables
--------------

This role tries to keep the same default configuration as if you manually install
Fluentd.
You can find more information about each option in the [Fluentd documentation](
https://docs.fluentd.org/).

Variables used for the installation:

| Variables                    | Default value                                      | Description                                               |
|--------------------------|--------------------------------------------------------|-----------------------------------------------------------|
| fluentd_prerequisites        | ['apt-transport-https', 'curl', 'gnupg']           | List of package that need to be installed before Fluentd. |
| fluentd_major_version        | 6                                                  | Major version of fluent-package. Only 6 is supported.     |
| fluentd_lts                  | true                                               | Use the LTS channel (v6 LTS is supported until the end of 2027) instead of the normal release channel. |
| fluentd_apt_key_url          | https://fluentd.cdn.cncf.io/GPG-KEY-fluent-package | The APT key for the Fluentd package.                      |
| fluentd_apt_repos_url        | "https://fluentd.cdn.cncf.io/{{ fluentd_lts \| bool \| ternary('lts/', '') }}{{ fluentd_major_version }}/{{ ansible_distribution \| lower }}/{{ ansible_distribution_release \| lower }}/" | The APT repository address needed to install Fluentd. The official URL (packages.fluentd.org) redirects to the same CDN through scarf.sh download analytics. |
| fluentd_apt_repos_suites     | "{{ ansible_distribution_release \| lower }}"      | The APT repos suites.                                     |
| fluentd_apt_repos_components | ['contrib']                                        | The APT repos components.                                 |
| fluentd_pkg_name             | fluent-package                                     | The Fluentd APT package name.                             |
| fluentd_pkg_version:         | ""                                                 | Install a specific version of the package.                |
| fluentd_pkg_version_hold     | "{{ fluentd_pkg_version \| default(False) \| ternary(True, False) }}" | Lock package version to prevent accidental update. By default, `True` if `fluentd_pkg_version` is defined, `False` otherwise. |
| fluentd_svc_name             | fluentd                                            | The Fluentd service name to start/stop the daemon.        |

Variables used for the general configuration:

| Variables                 | Default value                               | Description                                               |
|---------------------------|---------------------------------------------|-----------------------------------------------------------|
| fluentd_plugins           | []                                          | List of plugins to install.                               |
| fluentd_gem_exec_path     | /usr/sbin/fluent-gem                        | Gem binary path to install fluentd plugins.               |
| fluentd_bin_path          | /usr/sbin/fluentd                           | Fluentd binary path, used to validate the configuration.  |
| fluentd_system            | {}                                          | fluentd system configuration.                             |
| fluentd_conf_directory    | "/etc/fluent"                               | Fluentd configuration directory.                          |
| fluentd_conf_file_path    | "{{ fluentd_conf_directory }}/fluentd.yaml" | Fluentd configuration file path (YAML format).            |
| fluentd_conf_validation   | true                                        | Check the configuration with `fluentd --dry-run` before replacing it. |
| fluentd_default_file_path | /etc/default/fluentd                        | File read by the service, used to set `FLUENT_CONF` to `fluentd_conf_file_path`. |
| fluentd_conf_legacy_paths | ["{{ fluentd_conf_directory }}/fluentd.conf"] | Configuration files of the previous role versions, removed. |

For `fluentd_system`, each key is used as a configuration option name and values as values.
You can see all the avaible options in the [Fluentd documentation](https://docs.fluentd.org/deployment/system-config)

`fluentd_plugins` is a list of the plugins that will be installed by `fluentd_gem_exec_path`.
You can specify the wanted version for each plugin:
```
fluentd_plugins:
  - name: fluent-plugin-gelf-hs
    version: 1.0.8
```
fluent-package already ships some plugins (for example `fluent-plugin-prometheus` and `fluent-plugin-record-modifier`).

Variables for log processing:

| Variables       | Description                                                    |
|-----------------|----------------------------------------------------------------|
| _fluentd_config | All the variables matching `^fluentd_.+_config$`, in one list. |

**In most cases, you should not modify this variable.**
It is built from the other variables, **sorted by variable name**.
It allows you to define variables in multiple group_vars and cumulate them for
hosts in multiples groups without the need to rewrite the complete list.

The configuration file uses the [Fluentd YAML format](https://docs.fluentd.org/configuration/config-file-yaml).
Each `fluentd_*_config` variable is a list of elements of its `config` list, written as is
(a single element can also be given as a dictionary).
Fluentd routes the events from top to bottom: the elements are written in the order of the
list, and the variables in the order of their names.
Each element is a `source`, `filter`, `match`, `label` or `worker` and uses the YAML format keys:
* `$type`, `$id`, `$label`, `$log_level` for the plugin parameters,
* `$tag` for the pattern of a filter / match,
* `$arg` for the arguments of a section (for example the chunk keys of a `buffer`),
* `$name` and `config` (list of `filter` / `match` elements) for a label,
* a list for a section that needs to be repeated (for example the `store` of a `copy` output).

For example:
```
fluentd_input_config:
  - source:
      $type: forward
      $id: forward
      bind: 0.0.0.0
      port: 24224
  - filter:
      $tag: "systemd.**"
      $type: systemd_entry
      $id: parse_systemd
      field_map: '{"_HOSTNAME": "host"}'
      field_map_strict: false
      fields_lowercase: true
      fields_strip_underscores: true
  - match:
      $tag: "**"
      $type: copy
      store:
        - $type: relabel
          $label: "@archive"
        - $type: stdout

fluentd_archive_config:
  - label:
      $name: "@archive"
      config:
        - match:
            $tag: "syslog.*.4 syslog.*.10"
            $type: file
            $id: archives_syslog_auth
            path: /logs/archives/${host}/auth-%Y%m%d
            buffer:
              $arg: host, time
              timekey: 1d
        - match:
            $tag: "**"
            $type: "null"
            $id: archives_drop
```

will create (`fluentd_archive_config` is sorted before `fluentd_input_config`):
```
config:
- label:
    $name: '@archive'
    config:
    - match:
        $tag: syslog.*.4 syslog.*.10
        $type: file
        $id: archives_syslog_auth
        path: /logs/archives/${host}/auth-%Y%m%d
        buffer:
          $arg: host, time
          timekey: 1d
    - match:
        $tag: '**'
        $type: 'null'
        $id: archives_drop
- source:
    $type: forward
    $id: forward
    bind: 0.0.0.0
    port: 24224
- filter:
    $tag: systemd.**
    $type: systemd_entry
    $id: parse_systemd
    field_map: '{"_HOSTNAME": "host"}'
    field_map_strict: false
    fields_lowercase: true
    fields_strip_underscores: true
- match:
    $tag: '**'
    $type: copy
    store:
    - $type: relabel
      $label: '@archive'
    - $type: stdout
```

A configuration change reloads Fluentd gracefully (the inputs stay up).
A change of the package, the plugins or `fluentd_conf_file_path` restarts it.


Dependencies
------------

None


License
-------

BSD

Author Information
------------------

[BIMData.io](https://bimdata.io/)
