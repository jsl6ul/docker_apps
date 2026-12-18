# snmp exporter

Deploy and manage a docker container for prometheus SNMP exporter
using ansible.

https://github.com/prometheus/snmp_exporter


# prometheus.yml

```yaml
  - job_name: 'snmp_pdu_geist'
    static_configs:
      - targets:
        - pdu-a01-a
        - pdu-a01-b
        - pdu-a02-a
        - pdu-a02-b
    metrics_path: /snmp
    params:
      module: [geist_imd]
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: 127.0.0.1:9116  # The SNMP exporter's real hostname:port.
```
