## Context and use cases

## Key VM computing resources

## Resource configuration metadata and flow from Kubelet to libvirt Domain

## Resource control

#### Cgroup layout

#### Type conversions
There are a few data struct that handles, transports or stores the resource info as metadata in Kubernetes, VM runtime and LibvirD. It is important to list here so during conversion the data will not be truncated.

|item	|Kubelet|linuxContainerResource in CRI|LinuxResource & CG	|Virtlet VMConfig	|Virtlet DomainSettings	|Libvirt domain |
|-------|-------|-----------------------------|-----------------------|-----------------------|-----------------------|---------------|
|vcpus	|int64	|-	                      |-	              |-	              |int	              |domainVcpu.Value, int
|cpuShares|-	|int64, default 0	      |LinuxCPU.Shares, *uint64|Int64	              |uint |domainCpuTuneShares.Value |uint
|cpuQuota |-	|Int64, default 0.            |LinuxCPU.Quota, *int64	|Int64	|int64	|domainCPUTTuneQuota.Value |int64
|cpuPeriod|-	|Int64, default 0.            |LinuxCPU.Period, *uint64	|Int64	|Uint64	|domainCPUTunePeriod.Value |uint64
|Memory	| Int64	|Int64 InBytes, default 0.    |LinuxMemory.Limit *int64, inBytes|Int64	|Int, with Unit def	|domainMemory.Value uint
	
