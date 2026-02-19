---
title: 'eBPF ile Runtime Security Monitoring'
description: 'Linux kernel''ının derinliklerine inerek container''larda gerçek zamanlı güvenlik monitöring nasıl yapılır? Falco, Tetragon ve custom eBPF programları ile pratik bir rehber.'
pubDate: '2024-03-15'
tags: ['eBPF', 'Security', 'Kubernetes', 'Linux', 'Observability']
readingTime: 12
---

## eBPF Nedir?

eBPF (extended Berkeley Packet Filter), Linux kernel'ı içinde sandboxed programlar çalıştırmanıza olanak tanıyan devrimci bir teknoloji. Kernel modülü yazmaya gerek kalmadan, sistem çağrılarını, ağ trafiğini ve kernel eventlerini izleyebilirsiniz.

```python
# Basit bir eBPF syscall tracer (Python bcc ile)
from bcc import BPF

program = """
int trace_execve(struct pt_regs *ctx) {
    char comm[TASK_COMM_LEN];
    bpf_get_current_comm(&comm, sizeof(comm));
    bpf_trace_printk("execve called by: %s\\n", comm);
    return 0;
}
"""

b = BPF(text=program)
b.attach_kprobe(event="sys_execve", fn_name="trace_execve")
b.trace_print()
```

## Kubernetes'te Falco Kurulumu

Falco, eBPF tabanlı runtime security için en olgun çözümlerden biri. Container davranışlarını izleyerek anormal aktiviteleri tespit eder.

```yaml
# falco-values.yaml
falco:
  rules_file:
    - /etc/falco/falco_rules.yaml
    - /etc/falco/falco_rules.local.yaml
  
  # Custom rule örneği
  customRules:
    rules-traefik.yaml: |-
      - rule: Unexpected outbound network connection
        desc: Detect unexpected network connections from containers
        condition: >
          outbound and
          not trusted_containers and
          container
        output: >
          Outbound network connection from container 
          (command=%proc.cmdline connection=%fd.name 
          container=%container.name)
        priority: WARNING
```

## Tetragon ile Gelişmiş Monitoring

Cilium Tetragon, eBPF üzerinde daha granular güvenlik politikaları uygulamanıza imkan tanır.

```yaml
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: "file-monitoring"
spec:
  kprobes:
  - call: "sys_openat"
    syscall: true
    args:
    - index: 0
      type: "int"
    - index: 1
      type: "char_buf"
      sizeArgIndex: 3
    selectors:
    - matchArgs:
      - index: 1
        operator: "Postfix"
        values:
        - "/etc/shadow"
        - "/etc/passwd"
```

## Sonuç

eBPF tabanlı security monitoring, geleneksel agent tabanlı çözümlerden çok daha düşük overhead ile kernel seviyesinde görünürlük sağlar. Production'da dikkat edilmesi gerekenler:

- eBPF programlarının overhead'ini benchmark edin
- Ring buffer boyutlarını yükünüze göre ayarlayın
- Alert fatigue'i önlemek için alert threshold'larını iyi konfigüre edin
- SIEM entegrasyonu için Falco'nun JSON output'unu kullanın
