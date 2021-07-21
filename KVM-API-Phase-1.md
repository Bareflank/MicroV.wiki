# Description

The goal of this effort is to implement KVM support in MicroV. For more information on KVM, please see the [following](https://www.kernel.org/doc/Documentation/virtual/kvm/api.txt).

![MicroV](https://i.ibb.co/yYFCzhB/Screenshot-2021-07-15-110321.png)

# High Level Components

KVM normally consists of a userspace application that performs emulation and handles some VMExits (not all). Traditionally this application is QEMU, but it could also be kvmtool from Google or rust-vmm from Amazon's Firecracker (just to name the big ones). In phase 1, we will focus on QEMU, ensuring MicroV is executing VMs properly on AMD hardware. Future phases will add support for rust-vmm which requires additional KVM APIs to be implemented to work properly.

The phase 1 high level components are:
- **Bareflank Microkernel**: This is what will run in Ring 0 of VMX-root. It's only job is to load the MicroV extension and handle privileged operations, memory management, state transition, policy enforcement, etc. It doesn't actually implement a hypervisor, but it is aware of HVE tasks that an extension needs help with.
- **MicroV**: This is Bareflank Microkernel Extension that runs in userspace of VMX root. It is the thing that implements the hypervisor (sort of, more on that later). MicroV's main job is to implement the MicroV ABI Spec, which defines how a VMX nonroot kernel and userspace communicate with MicroV to cooperatively implement a complete VMM. For Phase 1, MicroV implements the MicroV ABI Spec, which is a hypercall interface, most of which just calls into the Microkernel to handle state reads/writes. It will also trap on VMExits and for the most part, return the VMExit information to the kernel in VMX nonroot, which in turn will hand the information to userspace in VMX nonroot to actually handle, meaning for most operations MicroV is just a pass-through mechanism. In future Phases, MicroV will have to also handle LAPIC and IOAPIC emulation which is needed to support rust-vmm, and generally better for performance.
- **KVM Driver**: This is a wrapper driver designed to emulate the actual KVM driver. All of the existing KVM tools expect to run from VMX root and simply IOCTL into the Linux kernel to implement Guest VM support. With MicroV, Linux is running in VMX nonroot, and therefore the Linux kernel cannot handle most of the APIs userspace will be asking of it. Instead, this driver will simply forward the IOCTL to MicroV using the MicroV ABI Spec.

That's it. Most of the details that this project has had to deal with in the past are actually handled by QEMU, kvmtool and rust-vmm. This includes interrupts, PCI pass-through, SMP support, etc.

# KVM APIs
IOCTL                             | Support  | Difficulty | LOE    | Status
:-------------------------------- | :------: | :--------: | :----: | :----:
KVM_GET_API_VERSION               | Required | Easy       | Medium | Not Started
KVM_CREATE_VM                     | Required | Easy       | Small  | Not Started
KVM_GET_MSR_INDEX_LIST            | Required | Easy       | Medium | Not Started
KVM_GET_MSR_FEATURE_INDEX_LIST    | Required | Easy       | Medium | Not Started
KVM_CHECK_EXTENSION               | Required | Easy       | Medium | Not Started
KVM_GET_VCPU_MMAP_SIZE            | Required | Easy       | Small  | Not Started
KVM_CREATE_VCPU                   | Required | Easy       | Small  | Not Started
KVM_GET_DIRTY_LOG                 | No       | N/A        | N/A    | N/A
KVM_RUN                           | Required | Hard       | Large  | Not Started
KVM_GET_REGS                      | Required | Easy       | Small  | Not Started
KVM_SET_REGS                      | Required | Easy       | Small  | Not Started
KVM_GET_SREGS                     | Required | Easy       | Small  | Not Started
KVM_SET_SREGS                     | Required | Easy       | Small  | Not Started
KVM_TRANSLATE                     | No       | N/A        | N/A    | N/A
KVM_INTERRUPT                     | Required | Medium     | Medium | Not Started
KVM_GET_MSRS                      | Required | Easy       | Small  |
KVM_SET_MSRS                      | Required | Easy       | Small  | Not Started
KVM_SET_CPUID                     | Required | Easy       | Small  | Not Started
KVM_SET_CPUID2                    | Required | Easy       | Small  | Not Started
KVM_SET_SIGNAL_MASK               | No       | N/A        | N/A    | N/A
KVM_GET_FPU                       | Required | Easy       | Small  | Not Started
KVM_SET_FPU                       | Required | Easy       | Small  | Not Started
KVM_CREATE_IRQCHIP                | Required | Hard       | Medium | Not Started
KVM_IRQ_LINE                      | Required | Easy       | Small  | Not Started
KVM_GET_IRQCHIP                   | Required | Easy       | Small  | Not Started
KVM_SET_IRQCHIP                   | Required | Easy       | Small  | Not Started
KVM_XEN_HVM_CONFIG                | No       | N/A        | N/A    | N/A
KVM_GET_CLOCK                     | No       | N/A        | N/A    | N/A
KVM_SET_CLOCK                     | No       | N/A        | N/A    | N/A
KVM_GET_VCPU_EVENTS               | Maybe    | Easy       | Small  | Not Started
KVM_SET_VCPU_EVENTS               | Maybe    | Easy       | Small  | Not Started
KVM_GET_DEBUGREGS                 | Required | Easy       | Small  | Not Started
KVM_SET_DEBUGREGS                 | Required | Easy       | Small  | Not Started
KVM_SET_USER_MEMORY_REGION        | Required | Medium     | Medium | Not Started
KVM_SET_TSS_ADDR                  | No       | N/A        | N/A    | N/A
KVM_ENABLE_CAP                    | Maybe    | Easy       | Small  | Not Started
KVM_GET_MP_STATE                  | Required | Easy       | Small  | Not Started
KVM_SET_MP_STATE                  | Required | Easy       | Small  | Not Started
KVM_SET_IDENTITY_MAP_ADDR         | No       | N/A        | N/A    | N/A
KVM_SET_BOOT_CPU_ID               | No       | N/A        | N/A    | N/A
KVM_GET_XSAVE                     | Required | Easy       | Small  | Not Started
KVM_SET_XSAVE                     | Required | Easy       | Small  | Not Started
KVM_GET_XCRS                      | Required | Easy       | Small  | Not Started
KVM_SET_XCRS                      | Required | Easy       | Small  | Not Started
KVM_GET_SUPPORTED_CPUID           | Required | Easy       | Small  | Not Started
KVM_SET_GSI_ROUTING               | Required | Hard       | Medium | Not Started
KVM_GET_TSC_KHZ                   | Required | Easy       | Medium | Not Started
KVM_SET_TSC_KHZ                   | No       | N/A        | N/A    | N/A
KVM_GET_LAPIC                     | Required | Easy       | Small  | Not Started
KVM_SET_LAPIC                     | Required | Easy       | Small  | Not Started
KVM_IOEVENTFD                     | Required | Easy       | Medium | Not Started
KVM_NMI                           | No       | N/A        | N/A    | N/A
KVM_GET_ONE_REG                   | Required | Easy       | Small  | Not Started
KVM_SET_ONE_REG                   | No       | N/A        | N/A    | N/A
KVM_KVMCLOCK_CTRL                 | No       | N/A        | N/A    | N/A
KVM_SIGNAL_MSI                    | Required | Medium     | Medium | Not Started
KVM_CREATE_PIT2                   | Required | Medium     | Medium | Not Started
KVM_GET_PIT2                      | Required | Easy       | Small  | Not Started
KVM_SET_PIT2                      | Required | Easy       | Small  | Not Started
KVM_IRQFD                         | Required | Medium     | Medium | Not Started
KVM_CREATE_DEVICE                 | Maybe    | Medium     | Medium | Not Started
KVM_GET_DEVICE_ATTR               | Maybe    | Easy       | Small  | Not Started
KVM_SET_DEVICE_ATTR               | Maybe    | Easy       | Small  | Not Started
KVM_HAS_DEVICE_ATTR               | Maybe    | Easy       | Small  | Not Started
KVM_SET_GUEST_DEBUG               | No       | N/A        | N/A    | N/A
KVM_GET_EMULATED_CPUID            | Required | Easy       | Small  | Not Started
KVM_SMI                           | No       | N/A        | N/A    | N/A
KVM_REINJECT_CONTROL              | Required | Easy       | Small  | Not Started
KVM_X86_GET_MCE_CAP_SUPPORTED     | No       | N/A        | N/A    | N/A
KVM_X86_SETUP_MCE                 | No       | N/A        | N/A    | N/A
KVM_X86_SET_MCE                   | No       | N/A        | N/A    | N/A
KVM_MEMORY_ENCRYPT_OP             | No       | N/A        | N/A    | N/A
KVM_MEMORY_ENCRYPT_REG_REGION     | No       | N/A        | N/A    | N/A
KVM_MEMORY_ENCRYPT_UNREG_REGION   | No       | N/A        | N/A    | N/A
KVM_HYPERV_EVENTFD                | No       | N/A        | N/A    | N/A
KVM_GET_NESTED_STATE              | No       | N/A        | N/A    | N/A
KVM_SET_NESTED_STATE              | No       | N/A        | N/A    | N/A
KVM_(UN)REGISTER_COALESCED_MMIO   | No       | N/A        | N/A    | N/A
KVM_CLEAR_DIRTY_LOG               | No       | N/A        | N/A    | N/A
KVM_GET_SUPPORTED_HV_CPUID        | No       | N/A        | N/A    | N/A
KVM_SET_PMU_EVENT_FILTER          | No       | N/A        | N/A    | N/A

# KVM API Notes:
## KVM_GET_API_VERSION
Returns an existing API version. We should pick one that matches the APIs we are actually implementing. This will help with potential assumptions that software might make. In general though, we have noticed that software like QEMU and rust-vmm have a minimum set of requirements for this API, so some features have to be implemented.

## KVM_CREATE_VM
Call mv_vm_op_create_vm. Then create a FD and map the FD to the VMID that mv_vm_op_create_vm returns. Any time this FD is used, the driver can look up what the VMID is and use that as needed in other hypercalls.

## KVM_GET_MSR_INDEX_LIST
Call mv_system_op_get_supported_msrs. All the driver has to do is convert from MicroV's format to KVMs.

## KVM_GET_MSR_FEATURE_INDEX_LIST
Call mv_system_op_get_permissable_msrs. All the driver has to do is convert from MicroV's format to KVMs.

## KVM_CHECK_EXTENSION
Needs to return the following capabilities as "supported":
- KVM_CAP_IRQCHIP: return 1
- KVM_CAP_USER_MEMORY: return 1
- KVM_CAP_SET_TSS_ADDR: return 1
- KVM_CAP_EXT_CPUID: return 1
- KVM_CAP_NR_VCPUS: return MICROV_MAX_PPS
- KVM_CAP_NR_MEMSLOTS: return same thing as KVM today, this is driver specific
- KVM_CAP_MP_STATE: return 1
- KVM_CAP_IRQ_ROUTING: return 1
- KVM_CAP_IRQ_INJECT_STATUS: TBD, we need this, but not sure what it does yet
- KVM_CAP_IRQFD: return 1
- KVM_CAP_PIT2: return 1
- KVM_CAP_PIT_STATE2: return 1
- KVM_CAP_IOEVENTFD: return 1
- KVM_CAP_SET_IDENTITY_MAP_ADDR: return 1
- KVM_CAP_DEBUGREGS: return 1
- KVM_CAP_ENABLE_CAP: return 1
- KVM_CAP_XSAVE: return 1, xsave is a requirement
- KVM_CAP_XCRS: return 1, xcrs is a requirement
- KVM_CAP_TSC_CONTROL: return 1
- KVM_CAP_GET_TSC_KHZ: return 1, invariant TSC is a requirement
- KVM_CAP_MAX_VCPUS: return MICROV_MAX_VPS
- KVM_CAP_MAX_VCPU_ID: return MICROV_MAX_PPS
- KVM_CAP_ONE_REG: return 1
- KVM_CAP_TSC_DEADLINE_TIMER: return 1
- KVM_CAP_SYNC_REGS: return 1
- KVM_CAP_SIGNAL_MSI: return 1
- KVM_CAP_READONLY_MEM: return 1
- KVM_CAP_EXT_EMUL_CPUID: return 1
- KVM_CAP_ENABLE_CAP_VM: return 1
- KVM_CAP_IMMEDIATE_EXIT: return 1

Capabilities that we are currently not sure about and hopefully are not needed for Phase 1:
- KVM_CAP_COALESCED_MMIO
- KVM_CAP_SYNC_MMU
- KVM_CAP_DEVICE_CTRL
- KVM_CAP_VM_ATTRIBUTES
- KVM_CAP_VCPU_ATTRIBUTES
- KVM_CAP_VCPU_EVENTS

## KVM_GET_VCPU_MMAP_SIZE

## KVM_CREATE_VCPU
Return sizeof(mv_run_t)

## KVM_RUN
Needs to parse kvm_run struct to see if there is any driver specific stuff that it needs to do. Otherwise, calls mv_vps_run_vp

## KVM_GET_REGS
Calls mv_vps_op_get_regs

## KVM_SET_REGS
Call mv_vps_op_set_regs

## KVM_GET_SREGS
Call mv_vps_op_get_system_regs

## KVM_SET_SREGS
Call mv_vps_op_set_system_regs

## KVM_INTERRUPT
Call mv_vps_op_queue_interrupt

## KVM_GET_MSRS
Call mv_vps_op_get_msrs. Note that MicroV is limited to a single page, so multiple calls might be required.

## KVM_SET_MSRS
Call mv_vps_op_set_msrs. Note that MicroV is limited to a single page, so multiple calls might be required.

## KVM_SET_CPUID
Call mv_vps_op_cpuid_set

## KVM_SET_CPUID2
Call mv_vps_op_cpuid_set

## KVM_GET_FPU
Call mv_vps_op_get_fpu

## KVM_SET_FPU
Call mv_vps_op_set_fpu

## KVM_CREATE_IRQCHIP
Call mv_vm_op_create_irqchip

## KVM_IRQ_LINE
Call mv_vm_op_set_irq_mode

## KVM_GET_IRQCHIP
Call mv_vm_op_irqchip_get_all

## KVM_SET_IRQCHIP
Call mv_vm_op_irqchip_set_all

## KVM_SET_GSI_ROUTING
Call mv_vm_op_set_irq_routing

## KVM_GET_VCPU_EVENTS
This allows you to see exactly what exceptions and interrupts are being queued by the lapic in the VPS. This appears to be something that is needed for migration so it might be needed. For now it does not appear to be needed. In QEMU, it is even something you can compile out. It is supported by rust-vmm, but does not appear to be used.

## KVM_SET_VCPU_EVENTS
This allows you to see exactly what exceptions and interrupts are being queued by the lapic in the VPS. This appears to be something that is needed for migration so it might be needed. It is supported by rust-vmm, but does not appear to be used.

## KVM_GET_DEBUGREGS
Call mv_vps_op_get_debug_regs

## KVM_SET_DEBUGREGS
Call mv_vps_op_set_debug_regs

## KVM_SET_USER_MEMORY_REGION
This is driver specific. The driver will actually have to implement this call. Under the hood, it will use mv_vm_op_map and mv_vm_op_unmap. Note that the memory that is given from userspace should be locked by the driver, meaning it cannot be paged out.

## KVM_ENABLE_CAP
Based on the documentation, this should not be needed. But, I cannot seem to get a clear answer on this. Either way, it should be easy. Any features that actually need to be enabled (meaning they can be turned on/off) should be done so using a virtual MSR, and the MSR should be added to the MicroV spec near the discovery logic for CPUID. This is also how HyperV does it and is similar to actual hardware, meaning don't use a hypercall for this, just set an MSR.

## KVM_GET_MP_STATE
Call mv_vps_op_get_mp_state

## KVM_SET_MP_STATE
Call mv_vps_op_set_mp_state

## KVM_GET_XSAVE
Call mv_vps_op_get_xsave

## KVM_SET_XSAVE
Call mv_vps_op_set_xsave

## KVM_GET_XCRS
Call mv_vps_op_get_reg with mv_ret_t_xcr0. Any other xcr values should be ignored as they do not exist.

## KVM_SET_XCRS
Call mv_vps_op_set_reg with mv_ret_t_xcr0. Any other xcr values should be ignored as they do not exist.

## KVM_GET_SUPPORTED_CPUID
Call mv_system_op_get_supported_cpuid

## KVM_GET_TSC_KHZ
Call mv_vps_op_get_tsc_khz

## KVM_GET_LAPIC
Call mv_vps_op_get_lapic. This is needed by rust-vmm.

## KVM_SET_LAPIC
Call mv_vps_op_set_lapic. This is needed by rust-vmm.

## KVM_IOEVENTFD
This is a driver specific thing. Calling mv_vm_op_trap_mmio will cause MicroV to send a trap as a return with mv_vps_op_run instead of killing the VM for and invalid memory access.

## KVM_GET_ONE_REG
Call mv_vps_op_get_reg

## KVM_SET_ONE_REG
Call mv_vps_op_set_reg

## KVM_SIGNAL_MSI
Call mv_vm_op_queue_msi

## KVM_CREATE_PIT2
This is driver specific. MicroV itself doesn't actually have a timer, and doesn't need one. Just like how KVM currently creates an emulated PIT, our KVM driver will have to do the same thing.

## KVM_GET_PIT2
This is driver specific.

## KVM_SET_PIT2
This is driver specific.

## KVM_REINJECT_CONTROL
This is driver specific.

## KVM_IRQFD
This is a driver specific thing. Calling mv_vps_op_queue_interrupt will inject the interrupt as needed to implement this ioctl.

## KVM_CREATE_DEVICE
TBD. Not sure if this is needed. We might need this for VFIO. If it is, mv_vm_op_trap_mmio and mv_vps_op_trap_io can be used to implement what might be needed here. Most of this is a driver specific thing.

## KVM_SET_DEVICE_ATTR
TBD. Not sure if this is needed.

## KVM_GET_DEVICE_ATTR
TBD. Not sure if this is needed.

## KVM_HAS_DEVICE_ATTR
TBD. Not sure if this is needed.

## KVM_GET_EMULATED_CPUID
Call mv_system_op_get_emulated_cpuids

# MicroV High Level Components
The MicroV extension will need the following high level components to work:

## KVM Driver (Shim or microv_kvm_shim)
The shim will register as "KVM". This will allow existing tools to open KVM thinking they are taking to the real KVM when they are actually talking to MicroV. The SHIM will NOT INCLUDE ANYTHING FROM THE EXISTING KVM DRIVER. We want to ensure that the code that we write does not have any copyright issues as this shim will be needed for other operating systems like Windows, and RTOS, etc, so it will have to be self contained and will not pull from the existing KVM driver. KVM's IOCTLs cannot change, so we should be fine.

Some of the IOCTLs that this shim has to implement will be a direct pass-through from MicroV to userspace. In the future, userspace might actually be able to just call the hypervisor directly instead of performing an IOCTL to the kernel.

Other IOCTLs will need a translation from MicroV's ABI to KVM's API (not sure why they call it an API as it is more of an ABI, but whatever). For example, when creating a VM with MicroV, a VMID is returned. Userspace will expect a file descriptor that it will be able to make additional IOCTLs on. The shim will have to store the translation from VMID to file descriptor and back. In other cases, the ABIs are just different and a translation from one ABI to another is needed. But in most of these cases, the logic is still really simple.

There are a handful of IOCTLs that are specific to the shim. Meaning, these really aren't acting as shim, they are actually implementing the functionality. The PIT is an example of this. MicroV doesn't have a timer and doesn't need one. KVM can optimize the injection of PIT interrupts as it can create a timer in the kernel, and then when it expires, inject an interrupt into the guest VM directly. With MicroV that is not possible. The shim will have to create the virtual PIT, and inject interrupts into the guest VM by calling into MicroV. There are other examples of this where the shim will provide the bulk of the work.

At the end of the day, MicroV's main task to is handle isolation and policy enforcement. Emulation, so long as state is not an issue, can and should still be handled in the existing KVM way.

## VMExit Dispatch

MicroV will need a VMExit dispatcher. This will mimic the microkernel syscall dispatcher as no state will be stored, meaning an object is not needed. Arch specific stuff can be handled without the need for inheritance.

Some of the VMExit dispatch functions that will be needed include:
- dispatch_vmexit_vmcall
- dispatch_vmexit_cr
- dispatch_vmexit_dr
- dispatch_vmexit_interrupt
- dispatch_vmexit_exception
- dispatch_vmexit_init
- dispatch_vmexit_sipi
- dispatch_vmexit_iret
- dispatch_vmexit_nmi_window
- dispatch_vmexit_interrupt_window
- dispatch_vmexit_hlt
- dispatch_vmexit_rdmsr
- dispatch_vmexit_wrmsr
- dispatch_vmexit_io
- dispatch_vmexit_mmio
- dispatch_vmexit_triple_fault

## VMCall Dispatch

MicroV will need a VMCall dispatcher. This will mimic the microkernel syscall dispatcher as no state will be stored, meaning an object is not needed. Arch specific stuff can be handled without the need for inheritance.

Some of the VMCall dispatch functions that will be needed are documented in the MicroV ABI. The high level dispatchers include:
- dispatch_vmcall_debug_op
- dispatch_vmcall_handle_op
- dispatch_vmcall_pp_op
- dispatch_vmcall_vm_op
- dispatch_vmcall_vp_op
- dispatch_vmcall_vps_op

## PP Management

PPs are creating during bootstrapping. KVM does not have a PP construct. Some of the IOCTLs will need to translated between a PP and the system or a VCPU. For example, the supported/emulated calls are all system based which would just use the BSP while some of the calls are VCPU based, which will have to determine which PP the VP is assigned to (basically VCPU FD to VPID and then read the assigned PP for the VPID).

To handle PP management, all PPs will be stored in a pp_pool_t. The pp_pool_t will store an array of pp_t objects. The array is static as the microkernel has a static limit on the total number of PPs that can be used, so MicroV will use this same static limit.

The pp_pool_t will NOT return a pointer to a pp_t for any functions. The pp_t is an internal resource to the pp_pool_t. Returning a pointer would create a train wreck. If a resource needs something from a PP, it will use the PP's ID and call the pool. The pool will find the correct PP and set/get as needed. Since a static array is used, the overhead is negligible (similar to a vtable lookup).

### pp_pool_t
Stores all of the PPs, and is the external interface for working with PPs. For more information on the APIs the pool provides, see the pp_t below. The only difference is the addition of a PPID to look up the PP to forward the arguments to.

### pp_t
Represents a PP. Is only accessible from the pp_pool_t.

#### initialize
#### release
#### create
#### destroy
#### shared_page_get<T>
#### shared_page_set
#### cpuid_get_supported
#### cpuid_get_permissable
#### cpuid_get_emulated
#### reg_get_supported
#### reg_get_permissable
#### reg_get_emulated
#### msr_get_supported
#### msr_get_permissable
#### msr_get_emulated
#### tsc_get_khz
#### tsc_set_khz
#### lapic_get
#### lapic_set
#### lapic_add_timer
#### lapic_get_timer
#### lapic_set_timer
#### lapic_next_timer_to_expire

## VM Management

VMs are managed using mv_vm_op_create_vm and mv_vm_op_destroy_vm. These use IDs, while KVM uses FDs. The shim will have to maintain translations as needed.

To handle VM management, all VMs will be stored in a vm_pool_t. The vm_pool_t will store an array of vm_t objects. The array is static as the microkernel has a static limit on the total number of VMs that can be used, so MicroV will use this same static limit.

The vm_pool_t will NOT return a pointer to a vm_t for any functions. The vm_t is an internal resource to the vm_pool_t. Returning a pointer would create a train wreck. If a resource needs something from a VM, it will use the VM's ID and call the pool. The pool will find the correct VM and set/get as needed. Since a static array is used, the overhead is negligible (similar to a vtable lookup).

### vm_pool_t
Stores all of the VMs, and is the external interface for working with VMs. For more information on the APIs the pool provides, see the vm_t below. The only difference is the addition of a VMID to look up the VM to forward the arguments to.

### vm_t
Represents a VM. Is only accessible from the vm_pool_t.

#### initialize
#### release
#### create
#### destroy
#### io_trap
#### io_trappable
#### mmio_map
#### mmio_unmap
#### mmio_trap
#### mmio_trappable
#### ioapic_get
#### ioapic_set
#### ioapic_get_all
#### ioapic_set_all
#### ioapic_get_mode
#### ioapic_set_mode
#### ioapic_get_routing
#### ioapic_set_routing
#### ioapic_route

## VP Management

VPs are managed using mv_vp_op_create_vp and mv_vp_op_destroy_vp. KVM does not have a VP construct. The shim will have to create a VP and a VPS when a VCPU is asked to be created and handle FDs as needed.

To handle VP management, all VPs will be stored in a vp_pool_t. The vp_pool_t will store an array of vp_t objects. The array is static as the microkernel has a static limit on the total number of VPs that can be used, so MicroV will use this same static limit.

The vp_pool_t will NOT return a pointer to a vp_t for any functions. The vp_t is an internal resource to the vp_pool_t. Returning a pointer would create a train wreck. If a resource needs something from a VP, it will use the VP's ID and call the pool. The pool will find the correct VP and set/get as needed. Since a static array is used, the overhead is negligible (similar to a vtable lookup).

### vp_pool_t
Stores all of the VPs, and is the external interface for working with VPs. For more information on the APIs the pool provides, see the vp_t below. The only difference is the addition of a VPID to look up the VP to forward the arguments to.

### vp_t
Represents a VP. Is only accessible from the vp_pool_t.

#### initialize
#### release
#### create
#### destroy
#### assigned_vm
#### assigned_pp

## VPS Management

VPSs are managed using mv_vps_op_create_vps and mv_vps_op_destroy_vps. KVM does not have a VPS construct. The shim will have to create a VP and a VPS when a VCPU is asked to be created and handle FDs as needed.

To handle VPS management, all VPSs will be stored in a vps_pool_t. The vps_pool_t will store an array of vps_t objects. The array is static as the microkernel has a static limit on the total number of VPSs that can be used, so MicroV will use this same static limit.

The vps_pool_t will NOT return a pointer to a vps_t for any functions. The vps_t is an internal resource to the vps_pool_t. Returning a pointer would create a train wreck. If a resource needs something from a VPS, it will use the VPS's ID and call the pool. The pool will find the correct VPS and set/get as needed. Since a static array is used, the overhead is negligible (similar to a vtable lookup).

### vps_pool_t
Stores all of the VPSs, and is the external interface for working with VPSs. For more information on the APIs the pool provides, see the vpsp_t below. The only difference is the addition of a VPSID to look up the VPS to forward the arguments to.

### vps_t
Represents a VPS. Is only accessible from the vps_pool_t.

#### initialize
#### release
#### create
#### destroy
#### assigned_vm
#### assigned_vp
#### cpuid_get
#### cpuid_set
#### cpuid_get_all
#### cpuid_set_all
#### reg_get
#### reg_set
#### reg_get_all
#### reg_set_all
#### reg_get_general
#### reg_set_general
#### reg_get_system
#### reg_set_system
#### reg_get_debug
#### reg_set_debug
#### msr_get
#### msr_set
#### msr_get_all
#### msr_set_all
#### fpu_get
#### fpu_set
#### fpu_get_all
#### fpu_set_all
#### xsave_get
#### xsave_set
#### xsave_get_all
#### xsave_set_all
#### lapic_get
#### lapic_set
#### lapic_get_all
#### lapic_set_all
#### lapic_add_vector
#### lapic_next_vector_to_deliver
#### lapic_eoi
#### status_get
#### status_set
#### status_get_all
#### status_set_all
#### run

## IO Management
Handles port IO trapping. For the root VM, no ports are trapped (i.e., the IO bitmaps are all clear). For guest VM, all ports are trapped (i.e., the IO bitmaps are all set).

Thanks to AMD, the huge pool is needed for the IO bitmaps as they must be physically contiguous. This means that the IO bitmaps must be a global resource as we don't have enough memory for IO bitmaps per VM. Since th root VM cannot be destroyed, when the root VM is created, the IO bitmaps are created, and they are only destroyed when the root VM is destroyed during unit testing.

If userspace wants to handle IO, it can tell MicroV which ports it wants to handle. When a VMExit occurs for IO, if userspace is supposed to handle the IO, it will be returned to userspace via mv_vps_op_run. If userspace has not asked to handle IO that generates a trap, the VM will be killed. To handle this, the io_t has IO trap bitmaps. Although this has the same format as the IO bitmaps, it doesn't tell hardware which IO to general VMExits for, instead it tells MicroV which VMExit should be given to userspace. It is called a trap, because userspace is asking to "trap" on the ports it provides so that it can handle it. It is an implementation detail that MicroV happens to actually trap on everything using the hardware IO bitmaps.

### io_t
The io_t is a VM resource.

#### initialize
**needed by**: N/A
**called by**: vm_t::initialize
**arguments**: gs, huge_pool
**ret value**: bsl::errc_type

If the VMID is the root VM, it will allocate the bitmaps for the root and the guest in global storage. For all other IDs, if the bitmaps are not allocated, this function will fail.

#### release
**needed by**: N/A
**called by**: vm_t::release
**arguments**: gs, huge_pool
**ret value**: void

For all VMIDs, this function will reset the trap bitmaps. For the root VMID, it will release the bitmaps in global storage and set their values to null pointers.

#### trap
**needed by**: mv_vm_op_io_trap
**called by**: vm_t::mmio_trap
**arguments**: port
**ret value**: bsl::errc_type

Given a port, this function will set the associated bit in the IO trap bitmaps. If a VMExit occurs for IO and the port that caused the trap has been enabled in the IO trap bitmaps, the IO is given to userspace through mv_vps_op_run, otherwise, the VM is killed.

#### trappable
**needed by**: mv_vm_op_io_trap
**called by**: vm_t::mmio_trappable
**arguments**: port
**ret value**: bool

Returns true if the port was set by userspace to be trapped, false on error or otherwise.

## Memory Mapped IO Management
Provides the VM with a second level of paging to convert GPAs to SPAs.

Unless a GPA access is associated with an emulated device managed by MicroV (like an x1APIC), MicroV itself does not handle MMIO violations. The map and unmap functions can only be used by the root VM. This ensures that all source GPAs are SPAs. If guest VM to guest VM shared memory is required, a map_foreign and unmap_foreign can be added that would add a source VMID and MDL. Just note that forgein maps have issues with what happens when the source VM goes down before the destination VM. There are only two options. Either the destination VM has to be killed, or the source VM becomes a zombie and cannot be killed until the destination is killed. For these reasons, map and unmap require SPAs to keep things simple to start. Foreign maps will be needed for device domains, so this will be needed in the future. Just not right now.

The map functions likely require the use of the root OS kernel. Specifically, userspace will have GVA regions of memory to map, but MicroV only talks GPAs. The OS kernel can be used to convert GVAs into GPAs and then call MicroV with the resulting GPAs.

If a MMIO violation occurs, and it is not due to accesses to emulated devices provided by MicroV, the VM will be killed unless userspace (via the OS kernel) asks to trap on a specific memory range. NPT and EPT both provide software available bits in their page table entries. One of these bits will be used to identify if a page should be trapped to userspace. Due to the use of direct maps, walking the page tables is very fast. It is basically 4 static array lookups, and 4 additions (unlike previous versions of Bareflank where maps had to be created, cached, etc). For this reason, it is a lot faster to just to a page table walk each time a MMIO access occurs to identify if the MMIO violation should be given to userspace than to use some other storage method.

### mmio_t
The mmio_t is a VM resource.

#### initialize
**needed by**: N/A
**called by**: vm_t::initialize
**arguments**: page_pool
**ret value**: bsl::errc_type

Creates the pml4t and gets it's physical address.

#### release
**needed by**: N/A
**called by**: vm_t::release
**arguments**: page_pool
**ret value**: void

Releases all previously allocated memory back to the page pool.

#### map
**needed by**: mv_vm_op_mmio_map
**called by**: vm_t::mmio_map
**arguments**: tls, page_pool, mdl_t
**ret value**: bsl::errc_type

Maps the MDL into NPT/EPT. The page pool is needed for any new page tables that need to be allocated, and TLS is needed to mutex lock the function. The mdl_t describes the GPA to SPA maps.

#### unmap
**needed by**: mv_vm_op_mmio_unmap
**called by**: vm_t::mmio_unmap
**arguments**: tls, mdl_t
**ret value**: bsl::errc_type

Unmaps the MDL into NPT/EPT. TLS is needed to mutex lock the function. The mdl_t describes the GPA to SPA maps. Preivously allocated page tables are not released back the page pool. Release does this. Ideally this is not called at all, or very little. Otherwise a more robust implementation will be needed.

TLB flushing is needed to ensure changes are seen on all PPs. For Phase 1, we should be able to use the remoet TLB instructions provided by Zen 3 on AMD. When Intel support is added, we will need to set up an IPI mechanism in the microkernel so that remote TLB flushes can be implemented. The TLB flush should only be done once all of the changes are in place.

#### remap
**needed by**: mv_vm_op_mmio_remap
**called by**: vm_t::mmio_remap
**arguments**: tls, mdl_t
**ret value**: bsl::errc_type

Remaps the MDL in NPT/EPT. TLS is needed to mutex lock the function. The mdl_t describes the GPA to SPA maps. If any maps are missing in the existing NPT/EPT, this function fails. It is used to change the map properties of existing GPAs including SPAs and flags.

The main goal of this API is to support the lockdown process. Before the first mv_vps_op_run command is issued, the VM should be locked down, preventing the root VM from being able to see guest VM memory. KVM does not have this, and so the shim will likely need to figure out when to call this. Either that, or we will need to add a small patch to userspace software.

TLB flushing is needed to ensure changes are seen on all PPs. For Phase 1, we should be able to use the remoet TLB instructions provided by Zen 3 on AMD. When Intel support is added, we will need to set up an IPI mechanism in the microkernel so that remote TLB flushes can be implemented. The TLB flush should only be done once all of the changes are in place.

#### trap
**needed by**: mv_vm_op_mmio_trap
**called by**: vm_t::mmio_trap
**arguments**: tls, mdl_t
**ret value**: bsl::errc_type

This is similar to remap. The difference is, the mdl_t flags are ignored. Instead, this adds the trap flag to each entry. TLB flushing is not needed as the trap flag is not used by hardware. It is just a bookeeping flag. Even if we need to shatter large pages, TLB flushing is still not needed as the shatter is not changing anything about hardware's view of the maps. It is simply adding a flag, so any cached version of the large page is still valid, even if the actual page tables are shattered. Hardware still catch up eventually.

Since we are still modifying the page tables, we still need to the TLS for a mutex lock.

#### trappable
**needed by**: mv_vm_op_mmio_trappable
**called by**: vm_t::mmio_trappable
**arguments**: tls, GPA
**ret value**: bool

Returns true if the provided GPA is marked as trappable. Returns false if the GPA is not marked trappable, or if an error occurs.

## Interrupt Management

We will need to create an IRQ chip. This really refers to an IOAPIC. To start, this will actually be really simple as the IOAPIC can largely be ignored when PCI pass-through is not used (which is the case for Phase 1). In phase 2, this could get more interesting.

We will need two LAPICs. A real one (lapic_t) and an emulated one (emulated_lapic_t).

The real LAPIC will be able to read/write the actual LAPIC (x1 and x2) and it will have the ability to add timers. Whenever mv_vps_ops is executed, timers will be added for the real LAPIC, the emulated LAPIC and potentially the PIT. Whichever timer expires first will see it's value programmed into the real LAPIC. Once the timer expires, the event will be handled. If the real LAPIC expired, we will return to the root VM and inject the interrupt. If the emulated LAPIC expired, we will determine what interrupt should have fired and inject that into the guest VM. The emulated LAPIC timer will be removed until a new write to the LAPIC occurs when it will added again. If the PIT is added, we will look up the interrupt from the emulated pit and inject that interrupt. In all cases, once a timer has expired, we will calculate which timer should be next in line until another timer expires or another timer is added. When we return to the root VM, we will determine how much time is left in the real LAPIC and set the values of the real LAPIC to reflect the time that has expired. This way the root VM can continue to have full control of the actual LAPIC without MicroV having to trap on LAPIC accesses to the root VM.

The emulated LAPIC will implement a real LAPIC. It will have a struct that resembles the x2APIC. It will emulate priorities, dropping, timers, etc. Just like the real LAPIC. Idealy, as little emulation will be provided as possible. The emulatead LAPIC will not have an MSR or MMIO interface, but instead will have our own interface. The MSR and MMIO dispatchers can handle who gets what from there.

The IOAPIC will likely need to be created from scratch. What we are using in MicroV/mono likely will not work well here as we are not creating an emulated IOAPIC, we are creating an IRQ chip which is defined by the KVM API. It's interfaces are not the same. This should be pretty simple for Phase 1.

The PIT will also need to be created from scratch. The PIT will be a VM resource, but which timer it uses will depend on how the IRQ chip is configured. Whichever LAPIC is configured to get the PIT interrupt will have a PIT specific timer added that will be used for PIT interrupts. These interrupts will be delievered through the IRQ chip so that routing and any other PIT and IRQ chip configuration information is given to the LAPIC for delivery. It should be noted that we could use a timer in the shim to emulate the PIT, but this would introduce a who interrupts who problem. A timer in the shim may not fire on the LAPIC that should get the interrupt. If this happens, that PP will need to be interrupted which is not trivial, and would result in a second interrupt. Using the LAPIC ensures that we only need one interrupt for emulation.

### irqchip_t
The irqchip_t is a VM resource.

#### initialize
**needed by**: N/A
**called by**: vm_t::initialize
**arguments**: VMID
**ret value**: bsl::errc_type

Initializes the IRQ chip. The IRQ chip is required, so if userspace doesn't create it, we need to error on our first execution of mv_vps_op_run in the shim. MicroV itself does not have a hypercall for creating the IRQ chip, so this is a shim responsibility. Since callbacks are used in the kernel, we should replace the KVM_RUN callback with a version that does not do any of these checks once the first KVM_RUN IOCTL is executed to remove the need for the extra branches.

If the VMID is the root VM, there is nothing to do for now. In phase 2 this might change when PCI pass-through is implemented, as we might have to implement an ioapic_t and read the state from this and use it to configure an IRQ chip that can control the actual IOAPIC in the root VM after the hypervisor has been started.

If the VMID is a guest VM, the IRQ chip initializes the irqchip_state_t to it's default values including routing, line modes, etc.

#### release
**needed by**: N/A
**called by**: vm_t::release
**arguments**: void
**ret value**: void

Cleans up resources.

#### get
**needed by**: mv_vm_op_irqchip_get
**called by**: vm_t::irqchip_get
**arguments**: irqchip_reg_t
**ret value**: bsl::safe_uintmax

Given a irqchip_reg_t, returns the value of the requested register by reading the interal irqchip_state_t.

#### set
**needed by**: mv_vm_op_irqchip_set
**called by**: vm_t::irqchip_set
**arguments**: irqchip_reg_t, bsl::safe_uintmax
**ret value**: bsl::errc_type

Given a irqchip_reg_t, and a bsl::safe_uintmax value, sets the value of the requested register by writing to the interal irqchip_state_t.

#### get_all
**needed by**: mv_vm_op_irqchip_get_all
**called by**: vm_t::irqchip_get_all
**arguments**: void
**ret value**: const reference to irqchip_state_t

Returns a const reference to the IRQ chip's internal irqchip_state_t. Although this creats a train wreck, it is required by the KVM APIs. To reduce the impact on unit testing, the irqchip_state_t is a trivial type.

#### set_all
**needed by**: mv_vm_op_irqchip_set_all
**called by**: vm_t::irqchip_set_all
**arguments**: irqchip_reg_t, const reference to irqchip_state_t
**ret value**: bsl::errc_type

Replaces the IRQ chip's internal irqchip_state_t with a copy of the provided irqchip_state_t. Although this creats a train wreck, it is required by the KVM APIs. To reduce the impact on unit testing, the irqchip_state_t is a trivial type.

#### get_mode
**needed by**: mv_vm_op_irqchip_get
**called by**: vm_t::irqchip_get
**arguments**: irqchip_reg_t
**ret value**: bsl::safe_uintmax

#### set_mode
Called when mv_vm_op_irqchip_set_mode is called, and sets the line level for a specific IRQ in the IRQ chip.

#### get_routing
Called when mv_vm_op_irqchip_get_routing is called, and returns the routing tables in the IRQ chip using an irqchip_routing_t.

#### set_routing
Called when mv_vm_op_irqchip_set_routing is called, and sets the routing tables in the IRQ chip using an irqchip_routing_t.

#### route
Called by multiple hypercalls, and is used to convert an irq_t to an lapic_vector_t.

### lapic_t
The lapic_t is a PP resource.

#### initialize
Called when MicroV is initialized. Gets the actual location of the LAPIC. Tracks when the LAPIC mode changes so that it can read/write the LAPIC properly. Ideally, we only support x2APIC to start with a todo on x1APIC.

#### release
Only used for unit testing.

#### get_reg
Given an lapic_reg_t, returns the value of an APIC register (only applies to readable registers). This reads the actual hardware.

#### set_reg
Given an lapic_reg_t, set the value of an APIC register (only applies to writeable registers). This writes the actual hardware.

#### add_timer
Given a lapic_timer_t, adds a timer to the lapic_t.

#### get_timer
Given the ID of a timer, returns the value of the timer using a lapic_timer_t.

#### set_timer
Given the ID of a timer, sets the value of the timer using a lapic_timer_t.

#### next_timer_to_expire
Returns the value of the timer that will expire next (or has just expired) using a lapic_timer_t.

### emulated_lapic_t
The emulated_lapic_t is a VPS resource.

#### initialize
Called when mv_vps_op_create_vps is called. This will initialize the LAPIC so that it can be used.

#### release
Called when mv_vps_op_destroy_vps is called, cleans up resources.

#### get_all
Called when mv_vps_op_lapic_get_all is called, and returns the entire state of the LAPIC using an lapic_state_t.

#### set_all
Called when mv_vps_op_lapic_set_all is called, and sets the entire state of the LAPIC using an lapic_state_t.

#### get_reg
Given an lapic_reg_t, returns the value of an APIC register (only applies to readable registers).

#### set_reg
Given an lapic_reg_t, set the value of an APIC register (only applies to writeable registers).

#### add_vector
Given an interrupt vector number, will add the interrupt vector to the emulated LAPIC.

#### next_vector_to_deliver
If an interrupt is currently queued, will return the vector number. A set(eoi) is needed to pop the interrupt.

#### eoi
Shorthand for set_reg(eoi, 0)

### emulated_pit_t
The emulated_pit_t is a VM resource.

#### initialize
Called when mv_vm_op_create_vm is called. This will initialize the PIT so that it can be used.

#### release
Called when mv_vm_op_destroy_vm is called, cleans up resources.

#### get_all
Called when mv_vps_op_lapic_get_all is called, and returns the entire state of the LAPIC using an pit_state_t.

#### set_all
Called when mv_vps_op_lapic_set_all is called, and returns the entire state of the LAPIC using an pit_state_t.

#### get_reg
Given an lapic_reg_t, returns the value of an APIC register (only applies to readable registers).

#### set_reg
Given an lapic_reg_t, set the value of an APIC register (only applies to writeable registers).

#### add_vector
Called by multiple hypercalls, and adds a vector to the LAPIC using an lapic_vector_t. In some cases, the hypercall might provide an irq_t, which can be converted into an lapic_vector_t using the irqchip_t.

#### next_vector_to_deliver
Returns a vector that should be injected into the guest VM. Once called, the vector will be removed from the LAPIC. If another vector is queued, it will not be returned by this function until the LAPIC has seen an EOI. In a normal running system, the LAPIC will see an EOI, and then the interrupt window will open again as IRET is executed.

#### eoi
Shorthand for set_reg(eoi, 0)

## CPUID Management
CPUID management will be handled using two different CPUID objects, a real CPUID and an emulated CPUID.

The real CPUID (cpuid_t) will be a PP resource and is intialized during the bootstrap process. It will cache all of the CPUID values in a cpuid_state_t. The cpuid_t will then return a cpuid_state_t using two different functions. One function will be used to initialize the emulated_cpuid_t and can be used to implement mv_pp_op_cpuid_get_supported. The other can be used to implement mv_pp_op_cpuid_get_emulated.

The emulated CPUID (emulated_cpuid_t) will be a VPS resource and takes a cpuid_state_t as input and copies it. Some of the state is VPS specific, and these fields will be initialized during initialization. The get functions either return the cached cpuid_state_t, or leaves in the cpuid_state_t. The set functions provide a means to change the cached cpuid_state_t or leaves in the cached cpuid_state_t, but the set functions can only disabled features. They cannot enabled them. The get functions can be used to implement CPUID emulation from the CPUID VMExit. The set functions can be used to implement mv_vps_op_cpuid_set.

### cpuid_t
The cpuid_t is a PP resource.

#### initialize
Called when MicroV is initialized. Caches the actual values of CPUID on the given PP.

#### release
Only used for unit testing.

#### get_supported
Called when mv_pp_op_cpuid_get_supported is called, and returns the initial view of CPUID based on the provided VMID using a cpuid_state_t. If the VMID is 0, get_supported returns MicroV's initial view of CPUID for a root VPS. If the VMID is any other value, including an invalid ID, get_supported returns MicroV's intial view of CPUID for a guest VPS. VPS specific fields are defaulted. Used to implement mv_pp_op_cpuid_get_supported.

#### get_emualted
Called when mv_pp_op_cpuid_get_emualted is called, and returns the CPU features that are emulated by MicroV based on the provided VMID using a cpuid_state_t. If the VMID is 0, get_emualted returns the CPU features that are emulated by MicroV for a root VPS. If the VMID is any other value, including an invalid ID, get_emualted returns the CPU features that are emulated by MicroV for a guest VPS. VPS specific fields are defaulted. Used to implement mv_pp_op_cpuid_get_emulated.

### emulated_cpuid_t
The emulated_cpuid_t is a VPS resource.

#### initialize
Called when mv_vps_op_create_vps is called. This will initialize the emulated_cpuid_t so that it can be used. The VPS specific fields need to be passed to the initialize function. Any changes to these fields in other parts of MicroV need to be updated in the emulated_cpuid_t to stay in sync.

#### release
Called when mv_vps_op_destroy_vps is called, cleans up resources.

#### get_all
Called when mv_vps_op_cpuid_get_all is called, and returns the entire state of the emulated_cpuid_t using an cpuid_state_t.

#### set_all
Called when mv_vps_op_cpuid_set_all is called, and sets the entire state of the emulated_cpuid_t using an cpuid_state_t. VPS specific fields are ignored and features can only be disabled, not enabled.

#### get_leaf
Called when mv_vps_op_cpuid_get is called, and returns the a specific leaf from the emulated_cpuid_t using an cpuid_leaf_state_t. Also used to implement the VMExit for CPUID.

#### set_leaf
Called when mv_vps_op_cpuid_set is called, and sets a specific leaf from the emulated_cpuid_t using an cpuid_leaf_state_t. VPS specific fields are ignored and features can only be disabled, not enabled.

## MSR management

We will need an msr_t for handling which MSRs to trap on, what values they have, and when to swap the state of specific MSRs. This should be pretty straight forward.

## Control Register Management

Specifically, we will need to trap on CR0 and CR4. For guest VMs we will likely only need to send the exit info to QEMU. For the root VM, we will need to handle CR0 and CR4 emulation appropriately so that we can handle the boot sequence. In Bareflank we use the shadow registers. This is not something that AMD provides, and we should not use them on Intel either to keep things simple.

## Debug Registers, XSAVE and XCR0

There are some registers that need to be saved and restored on a VM switch. The microkernel should do this for us. It doesn't yet, so that code will have to be added, but there is no reason why the microkernel cannot do this as it is already handling all of the other state. Once that is done, the VMCall dispatcher will just have to provide some functions read/writing this state to the Microkernel which is easy enough.

## Clock

Its not clear if there is anything here for us to do. The only reason we need to know anything about the clock is so that we know when to interrupt the guest so that it can schedule new work. This might be done already for us with QEMU. Since the clock is shared via a page in memory, it is possible that there is nothing for MicroV to do here. If there is, it is likely minimal. AMD does not have a preemption timer, so if we are required to general an interrupt, we should simply reprogram the APIC oneshot timer instead, but with any luck, that will not be ended.

# Isolation

Once we see everything working, we will need to lock down what the Root VM can see for each guest. Like Boxy and MicroV/mono, the Root VM has to create a buffer, fill in that buffer with whatever the guest needs to boot, and then it is mapped into the guest from there. This means to start, the root VM can see all of guest VM memory which is a problem. Once the guest is running, we will need to lock down what memory the guest is allowed to see. This will take a little bit of research as this will largely be dictated by VirtIO, the PV clocks, APIC emulation being done by QEMU, etc.

The rest of the VM state will have to be done on a case by case basis. For the most part, QEMU will only be able to see register, MSR, IO and VirtIO state. None of this contains "secrets", it is just hardware state. But with that said, once a VM is running, we don't want it to be able to do something strange and cause state to be leaked, so in general, we will likely want to do some lockdowns on the once it is running to prevent certain kinds of state from being modified. In general, we can take previous approaches to this by recording what QEMU does normally and simply enforcing that behavior (like writing an SELinux policy).

From there, all we have left is the sort of state that SEV and TDX are attempting to protect. We cannot emulate this behavior inside of MicroV, but we could reduce how much state QEMU is allowed to see by moving more of the emulation to MicroV, similar to what we do with MicroV/mono today. This has a much smaller ROI but it would likely reduce how much QEMU is actually doing which would improve performance, and make something like rust-vmm more useful as you wouldn't have a lot to do (where as today, rust-vmm has to implement a lot). Either way, Phase 1 should only include the memory lock down. Everything else can be done in later phases as it only protects hardware state and not secrets.

### emulate_t
