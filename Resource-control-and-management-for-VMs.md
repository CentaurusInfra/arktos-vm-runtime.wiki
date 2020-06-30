## Context and use cases
This wiki introduces some details on how compute resources are managed and restrained in Akrtos-vm-runtime, along with Arktos.
It focuses on two cases, VM creation, and VM resource vertical scaling, which is live-update of VM resources.

## Key VM computing resources
A few key compute resources were managed currently in Akrtos-vm-runtime, especially for vertical scaling. This wiki focuses
on VCPU, Memory. Hugepage, disk IO, network IO are not in the current scope.

## Resource configuration metadata and flow from Node agent to libvirt Domain

### An example
Let's use this below example to see the resources were transited from Kubernetes to VM domain definition.

Pod definition in Kubernetes:

    apiVersion: v1
    kind: Pod
    metadata:
      name: vmdefault
    spec:
      virtualMachine:
        keyPairName: "foobar"
        name: vm
        image: download.cirros-cloud.net/0.3.5/cirros-0.3.5-x86_64-disk.img
        imagePullPolicy: IfNotPresent
        resources:
          limits:
            cpu: "2"
            memory: "200Mi"
          requests:
            cpu: "1"
            memory: "200Mi"


After the pod is created, check the VM created at the runtime:

    <domain type='qemu' id='1' xmlns:qemu='http://libvirt.org/schemas/domain/qemu/1.0'>
      <name>virtlet-6c28cfff-0da0-vm</name>
      <uuid>6c28cfff-0da0-50fb-7b34-96cb7b05a55a</uuid>
      <memory unit='KiB'>204800</memory>
      <currentMemory unit='KiB'>204800</currentMemory>
      <vcpu placement='static' current='2'>4</vcpu>
      <cputune>
        <shares>2048</shares>
        <period>100000</period>
        <quota>100000</quota>
      </cputune>
 
Resource control with CGROUP:

    root@ip-172-31-11-43:/# cat /sys/fs/cgroup/cpu/kubepods/pod6a515c2c-c3e5-479b-99cf-f6fdb0abd3e2/6c28cfff-0da0-50fb-7b34-96cb7b05a55a/cpu.cfs_quota_us 
    200000
    root@ip-172-31-11-43:/# cat /sys/fs/cgroup/cpu/kubepods/pod6a515c2c-c3e5-479b-99cf-f6fdb0abd3e2/6c28cfff-0da0-50fb-7b34-96cb7b05a55a/cpu.cfs_period_us 
    100000
    root@ip-172-31-11-43:/# cat /sys/fs/cgroup/cpu/kubepods/pod6a515c2c-c3e5-479b-99cf-f6fdb0abd3e2/6c28cfff-0da0-50fb-7b34-96cb7b05a55a/cpu.shares 
    2048
    root@ip-172-31-11-43:/# cat /sys/fs/cgroup/memory/kubepods/pod6a515c2c-c3e5-479b-99cf-f6fdb0abd3e2/6c28cfff-0da0-50fb-7b34-96cb7b05a55a/memory.limit_in_bytes 
    209715200
    root@ip-172-31-11-43:/#

### Internal data structures and APIs
#### What happened behind the scene
Internally a few actions happened when the VM Pod is created at API server, scheduled for a particular node. after the node
agent pick it up via its SyncPod function from the API server, with its calculation of what action to take for a particular pod.

For a new POD, from runtime's perspective:

1. Node agent created the POD leve CGROUP with proper settings, this is normally under /kubepods/podxxx/ for guranteed QoS class pod, or
   /kubepods/burstable(beseEffort)/podxxx
2. RunPodSandbox() is called, runtime creates the Sandbox per the config, setup netns, and saves it to its metadata store
3. CreateContainer() is called, runtime creates the VM definition per the config and saves it to its metadata store
4. StartContaienr() is called, runtime creates the child CGROUP and set the properties per the config
5. Normal pod life API calls such as Pod(container)Status, containerStats to the runtime to get the status and statistics for the VM

For a patched POD for compute resource changes:

1. Node agent captures the compute resource update due to the POD is patched with new resources
2. Node agent calculates, against the current resource level reported from runtime 
3. if increase resources, update the POD level CGROUP
4. UpdateContainerResources() is called, runtime then update the child CGROUP for the VM, update the VM domain definition, 
   and update the VMConfig metadata
5. Node agent update the POD level CGROUP for cases with resource decrease

#### Key data structures
There are a few key data structures in the workflow:
LinuxContainerResource, which is defined in the CRI spec, used to convey the compute resources from node agent to the RuntimeSerivces via the
CreateContainer and UpdateContainerResource API calls:

    // LinuxContainerResources specifies Linux specific configuration for
    // resources.
    // TODO: Consider using Resources from opencontainers/runtime-spec/specs-go
    // directly.
    type LinuxContainerResources struct {
    	// CPU CFS (Completely Fair Scheduler) period. Default: 0 (not specified).
    	CpuPeriod int64 `protobuf:"varint,1,opt,name=cpu_period,json=cpuPeriod,proto3" json:"cpu_period,omitempty"`
    	// CPU CFS (Completely Fair Scheduler) quota. Default: 0 (not specified).
    	CpuQuota int64 `protobuf:"varint,2,opt,name=cpu_quota,json=cpuQuota,proto3" json:"cpu_quota,omitempty"`
    	// CPU shares (relative weight vs. other containers). Default: 0 (not specified).
    	CpuShares int64 `protobuf:"varint,3,opt,name=cpu_shares,json=cpuShares,proto3" json:"cpu_shares,omitempty"`
    	// Memory limit in bytes. Default: 0 (not specified).
    	MemoryLimitInBytes int64 `protobuf:"varint,4,opt,name=memory_limit_in_bytes,json=memoryLimitInBytes,proto3" json:"memory_limit_in_bytes,omitempty"`
    	// OOMScoreAdj adjusts the oom-killer score. Default: 0 (not specified).
    	OomScoreAdj int64 `protobuf:"varint,5,opt,name=oom_score_adj,json=oomScoreAdj,proto3" json:"oom_score_adj,omitempty"`
    	// CpusetCpus constrains the allowed set of logical CPUs. Default: "" (not specified).
    	CpusetCpus string `protobuf:"bytes,6,opt,name=cpuset_cpus,json=cpusetCpus,proto3" json:"cpuset_cpus,omitempty"`
    	// CpusetMems constrains the allowed set of memory nodes. Default: "" (not specified).
    	CpusetMems string `protobuf:"bytes,7,opt,name=cpuset_mems,json=cpusetMems,proto3" json:"cpuset_mems,omitempty"`
    }
    
LinuxResource, which is defined in openContainer spec, used to convey the compute resources at the runtime to cgroup package for create and update
the cgroup resources:

    // LinuxResources has container runtime resource constraints
    type LinuxResources struct {
    	// Devices configures the device whitelist.
    	Devices []LinuxDeviceCgroup `json:"devices,omitempty"`
    	// Memory restriction configuration
    	Memory *LinuxMemory `json:"memory,omitempty"`
    	// CPU resource restriction configuration
    	CPU *LinuxCPU `json:"cpu,omitempty"`
    	// Task resource restriction configuration.
    	Pids *LinuxPids `json:"pids,omitempty"`
    	// BlockIO restriction configuration
    	BlockIO *LinuxBlockIO `json:"blockIO,omitempty"`
    	// Hugetlb limit (in bytes)
    	HugepageLimits []LinuxHugepageLimit `json:"hugepageLimits,omitempty"`
    	// Network restriction configuration
    	Network *LinuxNetwork `json:"network,omitempty"`
    	// Rdma resource restriction configuration.
    	// Limits are a set of key value pairs that define RDMA resource limits,
    	// where the key is device name and value is resource limits.
    	Rdma map[string]LinuxRdma `json:"rdma,omitempty"`
    }
 
VMConfig and DomainSettings are managed by the Arktos-vm-runtime to convey the compute resource settings from the CRI
to the Libvirt Domain. the VMConfig is persisted by the Arktos-vm-runtime as part of the container metadata.
    
    type VMConfig struct {
    	// Id of the containing pod sandbox.
    	PodSandboxID string
    	// Name of the containing pod sandbox.
    	PodName string
    	// Namespace of the containing pod sandbox.
    	PodNamespace string
    	// Tenant of the containing pod sandbox.
    	PodTenant string
    	// Name of the container (VM).
    	Name string
    	// Image to use for the VM.
    	Image string
    	// Attempt is the number of container creation attempts before this one.
    	Attempt uint32
    	// Memory limit in bytes. Default: 0 (not specified).
    	MemoryLimitInBytes int64
    	// CPU shares (relative weight vs. other containers). Default: 0 (not specified).
    	CPUShares int64
    	// CPU CFS (Completely Fair Scheduler) period. Default: 0 (not specified).
    	CPUPeriod int64
    	// CPU CFS (Completely Fair Scheduler) quota. Default: 0 (not specified).
    	CPUQuota int64
    	// Annotations for the containing pod.
    	PodAnnotations map[string]string
    	// Annotations for the container.
    	ContainerAnnotations map[string]string
    	// Labels for the container.
    	ContainerLabels map[string]string
    	// Parsed representation of pod annotations. Populated by LoadAnnotations() call.
    	ParsedAnnotations *VirtletAnnotations
    	// Domain UUID (set by the CreateContainer).
    	// TODO: this field should be moved to VMStatus
    	DomainUUID string
    	// Environment variables to set in the VM.
    	Environment []VMKeyValue
    	// Host directories corresponding to the volumes which are to.
    	// be mounted inside the VM
    	Mounts []VMMount
    	// Host block devices that should be made available inside the VM.
    	// This is used for block PVs.
    	VolumeDevices []VMVolumeDevice
    	// ContainerSideNetwork stores info about container side network configuration.
    	ContainerSideNetwork *network.ContainerSideNetwork
    	// Path to the directory on the host in which container log files are
    	// stored.
    	LogDirectory string
    	// Path relative to LogDirectory for container to store the
    	// log (STDOUT and STDERR) on the host.
    	LogPath string
    	// cgroup parent specified in the linuxPodsandboxconfig
    	CgroupParent string
    }
 
    type domainSettings struct {
    	useKvm           bool
    	domainName       string
    	domainUUID       string
    	memory           int
    	memoryUnit       string
    	vcpuNum          int
    	cpuShares        uint
    	cpuPeriod        uint64
    	cpuQuota         int64
    	rootDiskFilepath string
    	netFdKey         string
    	enableSriov      bool
    	cpuModel         string
    	systemUUID       *uuid.UUID
    }

Finally the Libvirt DomainXml, DomainMemory, DomainCurrentMemory, DomainMaxMemory, DomainVCPU, CPUTUNE etc,
which defines the libvirt domain and defined in the libvirt-go-xml/domain.go file. Libvirt persists the domain definition
as its metadata.

    // NB, try to keep the order of fields in this struct
    // matching the order of XML elements that libvirt
    // will generate when dumping XML.
    type Domain struct {
    	XMLName         xml.Name             `xml:"domain"`
    	Type            string               `xml:"type,attr,omitempty"`
    	ID              *int                 `xml:"id,attr"`
    	Name            string               `xml:"name"`
    	UUID            string               `xml:"uuid,omitempty"`
    	Title           string               `xml:"title,omitempty"`
    	Description     string               `xml:"description,omitempty"`
    	MaximumMemory   *DomainMaxMemory     `xml:"maxMemory"`
    	Memory          *DomainMemory        `xml:"memory"`
    	CurrentMemory   *DomainCurrentMemory `xml:"currentMemory"`
    	BlockIOTune     *DomainBlockIOTune   `xml:"blkiotune"`
    	MemoryTune      *DomainMemoryTune    `xml:"memtune"`
    	MemoryBacking   *DomainMemoryBacking `xml:"memoryBacking"`
    	VCPU            *DomainVCPU          `xml:"vcpu"`
    	VCPUs           *DomainVCPUs         `xml:"vcpus"`
    	IOThreads       uint                 `xml:"iothreads,omitempty"`
    	IOThreadIDs     *DomainIOThreadIDs   `xml:"iothreadids"`
    	CPUTune         *DomainCPUTune       `xml:"cputune"`
    	NUMATune        *DomainNUMATune      `xml:"numatune"`
    	Resource        *DomainResource      `xml:"resource"`
    	SysInfo         *DomainSysInfo       `xml:"sysinfo"`
    	Bootloader      string               `xml:"bootloader,omitempty"`
    	BootloaderArgs  string               `xml:"bootloader_args,omitempty"`
    	OS              *DomainOS            `xml:"os"`
    	IDMap           *DomainIDMap         `xml:"idmap"`
    	Features        *DomainFeatureList   `xml:"features"`
    	CPU             *DomainCPU           `xml:"cpu"`
    	Clock           *DomainClock         `xml:"clock,omitempty"`
    	OnPoweroff      string               `xml:"on_poweroff,omitempty"`
    	OnReboot        string               `xml:"on_reboot,omitempty"`
    	OnCrash         string               `xml:"on_crash,omitempty"`
    	PM              *DomainPM            `xml:"pm"`
    	Devices         *DomainDeviceList    `xml:"devices"`
    	SecLabel        []DomainSecLabel     `xml:"seclabel"`
    	QEMUCommandline *DomainQEMUCommandline
    	LXCNamespace    *DomainLXCNamespace
    	KeyWrap         *DomainKeyWrap `xml:"keywrap"`
    } 

#### Key APIs
There are two set of APIs involved, one from node agent to Runtime service( aka north-bound APIs), one from 
Runtime service to Libvirt( aka south-bound APIs).

The north-bound APIs are CRI with some extension. Major changes were in the StartContainer() and UpdateContainerResource() for
CGROUP creation and management, and resource update for vertical scaling:

    // UpdateContainerResources stores in domain on libvirt info about Cpuset
    // for container then looks for running emulator and tries to adjust its
    // current settings through cgroups
    func (v *VirtletRuntimeService) UpdateContainerResources(ctx context.Context, req *kubeapi.UpdateContainerResourcesRequest) (*kubeapi.UpdateContainerResourcesResponse, error) {
    	glog.V(4).Infof("Update Container Resources : %v", req)
    	lcr := req.GetLinux()
    	if lcr == nil {
    		glog.Errorf("linuxContainerResource is not set in UpdateContainerResourceRequest")
    		return &kubeapi.UpdateContainerResourcesResponse{}, nil
    	}
    
    	lr := linuxContinerResourceToLinuxResource(lcr)
    
    	containerId := req.ContainerId
    	info, err := v.virtTool.ContainerInfo(containerId)
    	if err != nil {
    		return nil, err
    	}
    
    	err = cgroups.UpdateVmCgroup(path.Join(info.Config.CgroupParent, containerId), lr)
    	if err != nil {
    		return nil, err
    	}
    
    	// TODO: should revert the CG update if the update domain resource function failed
    	err = v.virtTool.UpdateDomainResources(containerId, lcr)
    	if err != nil {
    		return nil, err
    	}
    
    	return &kubeapi.UpdateContainerResourcesResponse{}, nil
    }

Two new APIs, SetVcpus() and SetCurrentMemory() were added to support VM vertical scaling, which extends the call to Libvirt APIs

    // Domain represents a domain which corresponds to a VM
    type Domain interface {
    	// Create boots the domain
    	Create() error
    	// Destroy destroys the domain
    	Destroy() error
    	// Undefine removes the domain so it will no longer be possible
    	// to locate it using LookupByName() or LookupByUUIDString()
    	Undefine() error
    	// Shutdown shuts down the domain
    	Shutdown() error
    	// State obtains the current state of the domain
    	State() (DomainState, error)
    	// UUIDString returns UUID string for this domain
    	UUIDString() (string, error)
    	// Name returns the name of this domain
    	Name() (string, error)
    	// XML retrieves xml definition of the domain
    	XML() (*libvirtxml.Domain, error)
    	// GetRSS returns RSS used by VM in bytes
    	GetRSS() (uint64, error)
    	// GetCPUTime returns cpu time used by VM in nanoseconds per core
    	GetCPUTime() (uint64, error)
    	// RebootVM reboots the VM
    	Reboot(libvirt.DomainRebootFlagValues) error
    	// CreateSnapshot creates a system snapshot of the current domain
    	CreateSnapshot(string) error
    	// RestoreToSnapshot restores current domain to the specified snapshot
    	RestoreToSnapshot(string) error
    	// Update vcpu for a give domain
    	SetVcpus(uint) error
    	// Update current memory for a given domain
    	SetCurrentMemory(uint64) error
    }
    
#### Computation of the VM resources

##### Type conversions
There are a few data struct that handles, transports or stores the resource info as metadata in Kubernetes, VM runtime 
and LibvirD. It is important to list here so during conversion the data will not be truncated.

|item	|Kubelet|linuxContainerResource in CRI|LinuxResource & CG	|Virtlet VMConfig	|Virtlet DomainSettings	|Libvirt domain |
|-------|-------|-----------------------------|-----------------------|-----------------------|-----------------------|---------------|
|vcpus	|int64	|-	                      |-	              |-	              |int	              |domainVcpu.Value, int
|cpuShares|-	|int64, default 0	      |LinuxCPU.Shares, *uint64|Int64	              |uint |domainCpuTuneShares.Value |uint
|cpuQuota |-	|Int64, default 0.            |LinuxCPU.Quota, *int64	|Int64	|int64	|domainCPUTTuneQuota.Value |int64
|cpuPeriod|-	|Int64, default 0.            |LinuxCPU.Period, *uint64	|Int64	|Uint64	|domainCPUTunePeriod.Value |uint64
|Memory	| Int64	|Int64 InBytes, default 0.    |LinuxMemory.Limit *int64, inBytes|Int64	|Int, with Unit def	|domainMemory.Value uint
	
##### Compute resource calculation
The resource calculation involves in both side in node agent's kuberuntime package  and the runtime service
Convert from Pod spec resource to LinuxContainerResource, this can be found in the kuberuntime_container_linux.go file:

    func (m *kubeGenericRuntimeManager) generateLinuxContainerResources(pod *v1.Pod, container *v1.Container) *runtimeapi.LinuxContainerResources {
	linuxContainerResources := &runtimeapi.LinuxContainerResources{}

	// set linux container resources
	var cpuShares int64
	cpuRequest := container.Resources.Requests.Cpu()
	if utilfeature.DefaultFeatureGate.Enabled(kubefeatures.InPlacePodVerticalScaling) {
		cpuRequest = container.ResourcesAllocated.Cpu()
	}
	cpuLimit := container.Resources.Limits.Cpu()
	memoryLimit := container.Resources.Limits.Memory().Value()
	oomScoreAdj := int64(qos.GetContainerOOMScoreAdjust(pod, container,
		int64(m.machineInfo.MemoryCapacity)))
	// If request is not specified, but limit is, we want request to default to limit.
	// API server does this for new containers, but we repeat this logic in Kubelet
	// for containers running on existing Kubernetes clusters.
	if cpuRequest.IsZero() && !cpuLimit.IsZero() {
		cpuShares = milliCPUToShares(cpuLimit.MilliValue())
	} else {
		// if cpuRequest.Amount is nil, then milliCPUToShares will return the minimal number
		// of CPU shares.
		cpuShares = milliCPUToShares(cpuRequest.MilliValue())
	}
	linuxContainerResources.CpuShares = cpuShares
	if memoryLimit != 0 {
		linuxContainerResources.MemoryLimitInBytes = memoryLimit
	}
	// Set OOM score of the container based on qos policy. Processes in lower-priority pods should
	// be killed first if the system runs out of memory.
	linuxContainerResources.OomScoreAdj = oomScoreAdj

	if m.cpuCFSQuota {
		// if cpuLimit.Amount is nil, then the appropriate default value is returned
		// to allow full usage of cpu resource.
		cpuPeriod := int64(quotaPeriod)
		if utilfeature.DefaultFeatureGate.Enabled(kubefeatures.CPUCFSQuotaPeriod) {
			cpuPeriod = int64(m.cpuCFSQuotaPeriod.Duration / time.Microsecond)
		}
		cpuQuota := milliCPUToQuota(cpuLimit.MilliValue(), cpuPeriod)
		linuxContainerResources.CpuQuota = cpuQuota
		linuxContainerResources.CpuPeriod = cpuPeriod
	}
	return linuxContainerResources
}

And in Arktos-vm-runtime:
Construct the VMConfig struct, in manager/cri.go file, function GetVMConfig() function:

	if linuxCfg := in.Config.Linux; linuxCfg != nil && linuxCfg.Resources != nil {
		res := linuxCfg.Resources
		r.MemoryLimitInBytes = res.MemoryLimitInBytes
		r.CPUShares = res.CpuShares
		r.CPUPeriod = res.CpuPeriod
		r.CPUQuota = res.CpuQuota
	}
Construct the DomainSettings struct and create domain definition in libvirtTools/virtualization.go file, CreateContainer() function:
    
    settings := domainSettings{
		domainUUID: domainUUID,
		// Note: using only first 13 characters because libvirt has an issue with handling
		// long path names for qemu monitor socket
		domainName:  "virtlet-" + domainUUID[:13] + "-" + config.Name,
		netFdKey:    netFdKey,
		vcpuNum:     config.ParsedAnnotations.VCPUCount,
		memory:      int(config.MemoryLimitInBytes/KiValue),
		memoryUnit:  defaultMemoryUnit,
		cpuShares:   uint(config.CPUShares),
		cpuPeriod:   uint64(config.CPUPeriod),
		enableSriov: v.config.EnableSriov,
		// CPU bandwidth limits for domains are actually set equal per
		// each vCPU by libvirt. Thus, to limit overall VM's CPU
		// threads consumption by the value from the pod definition
		// we need to perform this division
		cpuQuota:   config.CPUQuota / int64(config.ParsedAnnotations.VCPUCount),
		useKvm:     !v.config.DisableKVM,
		cpuModel:   cpuModel,
		systemUUID: config.ParsedAnnotations.SystemUUID,
	}
	if settings.memory == 0 {
		settings.memory = defaultMemory
		settings.memoryUnit = defaultMemoryUnit
	}

	domainDef := settings.createDomain(config)

       
##### Keep metadata in-sync
The Arktos-vm-runtime service has to handle three pieces metadata, VM cgroup, VMconfig, and libvirt domain definition, and ensure they are insync when they were used.

All three of them were persisted in different stores, cgroup in files, VMconfig in runtime's metadata store and domain definition in the Libvirt metadata store. it is runtime's responsibility to keep them in sync.

when VM resource is created or updated, cgroup, vmconfig, domain definition are persisted in such order:

1. update cgroup
2. update VMResources( vmconfig and domainDef)

if updateResource failed, then rollback the cgroup update and return error

During UpdateVmResources(), no rollback is enforced, however, ContainerStatus() function will sync up the vmconfig and domain definition if they are out of sync.




## Resource control

#### CGROUP management package:
Instead of writing its own CG package, Arktos-vm-runtime leverages the cgroup package maintained by containerd.io, which
is used by containerd to manage it cgroups for containers.

Here is the code inside the startContainer() function:

    // create the cgroup for the qemu process
	//TODO: hugepage setting and match with k8s pod cg property settings, after hugepage is supported in VM type
	cpuShares := uint64(info.Config.CPUShares)
	cg, err := cgroups.CreateChildCgroup(info.Config.CgroupParent, info.Config.DomainUUID, &specs.LinuxResources{
		Memory: &specs.LinuxMemory{Limit: &info.Config.MemoryLimitInBytes},
		CPU:    &specs.LinuxCPU{Shares: &cpuShares, Quota: &info.Config.CPUQuota},
	})

	if err != nil {
		glog.Errorf("failed to create cgroup for domain ID:%v, Name:%v", info.Config.DomainUUID, info.Config.Name)
		return err
	}

	if err = domain.Create(); err != nil {
		cg.Delete()
		return fmt.Errorf("failed to create domain %q: %v", containerID, err)
	}


#### Cgroup layout
In Arktos-vm-runtime service, all VM process (the qemu process)were put under the CGROUP create and managed by the Kubernetes.
All VM qemu processes were moved to under the POD cgroup created by the  node agent.

In the example above, it is a QoS class Guranteed pod, the CGROUP layout will be like below, using CPU as an example.

The kubepods/pod6a515c2c-c3e5-479b-99cf-f6fdb0abd3e2 is created and managed by the Kubernetes, and the 6c28cfff-0da0-50fb-7b34-96cb7b05a55a
child Cgroup is created and managed by the Arktos-vm-runtime service, where the VMUUID is used as the child CG name.

    ├─kubepods
    │ ├─pod6a515c2c-c3e5-479b-99cf-f6fdb0abd3e2
    │ │ └─6c28cfff-0da0-50fb-7b34-96cb7b05a55a
    │ │   └─532 /usr/bin/qemu-system-x86_64 -name guest=virtlet-6c28cfff-0da0-vm,debug-threads=on -S -object secret,id=masterKey0,format=raw,file=/var/lib/libvirt/qemu/domain-1-virtlet-6c28cfff-0da/master-key.aes -machine pc-i440fx-
    │ └─burstable
    
