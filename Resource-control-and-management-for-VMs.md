## Context and use cases

## Key VM computing resources

## Resource configuration metadata and flow from Kubelet to libvirt Domain
The resource configurations are transitted in this flow:
Kubelet->CRI LinuxContainerResource & LinuxResource -> VmConfig -> VMSettings -> VM domain in Libvirt.

During VM creation ( CreateContainer flow in CRI ), the CpuQuota is divided by the number of VCPUs when define the VM domain's CPUTune structure.

    settings := domainSettings{
		domainUUID: domainUUID,
		// Note: using only first 13 characters because libvirt has an issue with handling
		// long path names for qemu monitor socket
		domainName:  "virtlet-" + domainUUID[:13] + "-" + config.Name,
		netFdKey:    netFdKey,
		vcpuNum:     config.ParsedAnnotations.VCPUCount,
		memory:      int(config.MemoryLimitInBytes),
		cpuShares:   uint(config.CPUShares),
		cpuPeriod:   uint64(config.CPUPeriod),
		enableSriov: v.config.EnableSriov,
		// CPU bandwidth limits for domains are actually set equal per
		// each vCPU by libvirt. Thus, to limit overall VM's CPU
		// threads consumption by the value from the pod definition
		// we need to perform this division
		cpuQuota:   config.CPUQuota / int64(config.ParsedAnnotations.VCPUCount),
		memoryUnit: "b",
		useKvm:     !v.config.DisableKVM,
		cpuModel:   cpuModel,
		systemUUID: config.ParsedAnnotations.SystemUUID,
	}
	if settings.memory == 0 {
		settings.memory = defaultMemory
		settings.memoryUnit = defaultMemoryUnit
	}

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
	
