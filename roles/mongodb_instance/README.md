# mongodb_instance

Role to install mongodb on kubernetes cluster.
It install community operator via its helm chart and deploy mongodb replicatset.

## Table of contents

- [Requirements](#requirements)
- [Default Variables](#default-variables)
  - [mongodb_default_instance](#mongodb_default_instance)
  - [mongodb_instance_admin_password](#mongodb_instance_admin_password)
  - [mongodb_instance_crd_helm_version](#mongodb_instance_crd_helm_version)
  - [mongodb_instance_enabled](#mongodb_instance_enabled)
  - [mongodb_instance_members](#mongodb_instance_members)
  - [mongodb_instance_name](#mongodb_instance_name)
  - [mongodb_instance_namespace](#mongodb_instance_namespace)
  - [mongodb_instance_values_override](#mongodb_instance_values_override)
  - [mongodb_instance_version](#mongodb_instance_version)
- [Discovered Tags](#discovered-tags)
- [Dependencies](#dependencies)
- [License](#license)
- [Author](#author)

---

## Requirements

- Minimum Ansible version: `2.17`

## Default Variables

### mongodb_default_instance

default values for helm chart deployement.
`fullname_override` sets the chart `fullnameOverride`, which names the MongoDBCommunity resource and its
dependent resources (empty: `<release>-mongodb-instance` unless the release name contains the chart name).
Set it to keep existing resource names when moving a release from another chart.

**_Type:_** dict<br />

#### Default value

```YAML
mongodb_default_instance:
  name: '{{ mongodb_instance_name }}'
  fullname_override: ''
  namespace: '{{ mongodb_instance_namespace }}'
  version: '{{ mongodb_instance_version }}'
  feature_compatibility_version: "{{ (mongodb_instance_version | ansible.builtin.split('.'))[0] }}.{{ (mongodb_instance_version | ansible.builtin.split('.'))[1] }}"
  members: '{{ mongodb_instance_members }}'
  persistent: true
  create_service_account: false
  admin_password: '{{ mongodb_instance_admin_password }}'
  additional_connection_string_config: {}
  additional_mongod_config: {}
  container_additional_config: {}
  backup_enabled: false
  backup_cronjob_schedule: '*/20 * * * *'
  backup_cronjob_timezone: Europe/Paris
  backup_cronjob_command: []
  backup_cronjob_container_env: []
  backup_cronjob_container_secret_env: []
  backup_cronjob_image: {}
  backup_cronjob_image_pull_secret: {}
  backup_additional_config: {}
  metrics_enabled: false
  metrics_username: prometheus
  metrics_password: ''
```

### mongodb_instance_admin_password

password for the MongoDB admin user

**_Type:_** string<br />

#### Default value

```YAML
mongodb_instance_admin_password: ''
```

### mongodb_instance_crd_helm_version

mongodb instance helm chart version

**_Type:_** string<br />

#### Default value

```YAML
mongodb_instance_crd_helm_version: 0.6.0
```

### mongodb_instance_enabled

Should MongoDb Instance helm chart be installed

**_Type:_** boolean<br />

#### Default value

```YAML
mongodb_instance_enabled: true
```

### mongodb_instance_members

number of replicatset members

**_Type:_** integer<br />

#### Default value

```YAML
mongodb_instance_members: 3
```

### mongodb_instance_name

mongodb instance name

**_Type:_** string<br />

#### Default value

```YAML
mongodb_instance_name: mongodb-database
```

### mongodb_instance_namespace

K8s namespace to install deploy mongodb instance

**_Type:_** string<br />

#### Default value

```YAML
mongodb_instance_namespace: mongodb
```

### mongodb_instance_values_override

Overrides for default values

**_Type:_** dict<br />

#### Default value

```YAML
mongodb_instance_values_override: {}
```

#### Example usage

```YAML
 mongodb_instance_values_override:
   create_service_account: true
   additional_connection_string_config:
     authenticationMechanism: "scram-sha256"
     authSource: "admin"
   metrics_enabled: true
   metrics_username: "monitoring"
   metrics_password: "metricspassword"
```

### mongodb_instance_version

mongodb version

**_Type:_** string<br />

#### Default value

```YAML
mongodb_instance_version: 8.0.6
```

## Discovered Tags

**_helm_chart_**

**_helm_repository_**

**_install_**

**_mongodb_instance_**

**_namespace_**

**_uninstall_**

## Dependencies

None.

## License

MPL-2.0

## Author

Clément Hubert
