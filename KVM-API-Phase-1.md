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
KVM_GET_CPUID2                    | Required | Easy       | Small  | Not Started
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
KVM_REGISTER_COALESCED_MMIO       | No       | N/A        | N/A    | N/A
KVM_UNREGISTER_COALESCED_MMIO     | No       | N/A        | N/A    | N/A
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
This is a driver specific thing. Calling mv_vm_op_set_trap_mmio will cause MicroV to send a trap as a return with mv_vps_op_run instead of killing the VM for and invalid memory access.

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
TBD. Not sure if this is needed. We might need this for VFIO. If it is, mv_vm_op_set_trap_mmio and mv_vps_op_set_trap_io can be used to implement what might be needed here. Most of this is a driver specific thing.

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
#### lapic_save_root_timers
#### lapic_restore_root_timers
#### lapic_update_guest_timers
#### lapic_clear_guest_timers
#### lapic_add_guest_timer
#### lapic_get_guest_timer
#### lapic_set_guest_timer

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
#### io_clr_trap
#### io_set_trap
#### io_is_trap_set
#### mmio_map
#### mmio_unmap
#### mmio_clr_trap
#### mmio_set_trap
#### mmio_is_trap_set
#### msr_clr_trap
#### msr_set_trap
#### msr_is_trapped
#### pic_get
#### pic_set
#### pic_get_all
#### pic_set_all
#### pic_get_irq
#### pic_set_irq
#### pic_has_pending_irq
#### ioapic_get
#### ioapic_set
#### ioapic_get_all
#### ioapic_set_all
#### ioapic_get_irq
#### ioapic_set_irq
#### ioapic_eoi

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
#### lapic_get_irq
#### lapic_set_irq
#### lapic_has_pending_irq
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
The io_t is a VM resource. Responsible for trapping on IO reads/writes from the Guest VM and determining which traps should kill the VM or be sent to userspace for emulation.

#### initialize
> ***needed by***: N/A <br>
  ***called by***: vm_t::release <br>
  ***arguments***: gs_t(gs), huge_pool_t(huge_pool) <br>
  ***ret value***: void <br> <br>
  If the VMID is the root VM, it will allocate the bitmaps for the root and the guest in global storage. For all other IDs, if the bitmaps are not allocated, this function will fail.

#### release
> ***needed by***: N/A <br>
  ***called by***: vm_t::release <br>
  ***arguments***: gs_t(gs), huge_pool_t(huge_pool) <br>
  ***ret value***: void <br> <br>
  For all VMIDs, this function will reset the trap bitmaps. For the root VMID, it will release the bitmaps in global storage and set their values to null pointers.

#### clr_trap
> ***needed by***: mv_vm_op_io_set_trap <br>
  ***called by***: vm_t::mmio_set_trap <br>
  ***arguments***: bsl::safe_uint8(port) <br>
  ***ret value***: bsl::errc_type <br> <br>
  Given a port, this function will clear the associated bit in the IO trap bitmaps.

#### set_trap
> ***needed by***: mv_vm_op_io_set_trap <br>
  ***called by***: vm_t::mmio_set_trap <br>
  ***arguments***: bsl::safe_uint8(port) <br>
  ***ret value***: bsl::errc_type <br> <br>
  Given a port, this function will set the associated bit in the IO trap bitmaps. If a VMExit occurs for IO and the port that caused the trap has been enabled in the IO trap bitmaps, the IO is given to userspace through mv_vps_op_run, otherwise, the VM is killed.

#### is_trap_set
> ***needed by***: mv_vm_op_io_set_trap <br>
  ***called by***: vm_t::mmio_is_trap_set <br>
  ***arguments***: bsl::safe_uint8(port) <br>
  ***ret value***: bool <br> <br>
  Returns true if the port was set by userspace to be trapped, false on error or otherwise.

## Memory Mapped IO Management
Provides the VM with a second level of paging to convert GPAs to SPAs.

Unless a GPA access is associated with an emulated device managed by MicroV (like an x1APIC), MicroV itself does not handle MMIO violations. The map and unmap functions can only be used by the root VM. This ensures that all source GPAs are SPAs. If guest VM to guest VM shared memory is required, a map_foreign and unmap_foreign can be added that would add a source VMID and MDL. Just note that forgein maps have issues with what happens when the source VM goes down before the destination VM. There are only two options. Either the destination VM has to be killed, or the source VM becomes a zombie and cannot be killed until the destination is killed. For these reasons, map and unmap require SPAs to keep things simple to start. Foreign maps will be needed for device domains, so this will be needed in the future. Just not right now.

The map functions likely require the use of the root OS kernel. Specifically, userspace will have GVA regions of memory to map, but MicroV only talks GPAs. The OS kernel can be used to convert GVAs into GPAs and then call MicroV with the resulting GPAs.

If a MMIO violation occurs, and it is not due to accesses to emulated devices provided by MicroV, the VM will be killed unless userspace (via the OS kernel) asks to trap on a specific memory range. NPT and EPT both provide software available bits in their page table entries. One of these bits will be used to identify if a page should be trapped to userspace. Due to the use of direct maps, walking the page tables is very fast. It is basically 4 static array lookups, and 4 additions (unlike previous versions of Bareflank where maps had to be created, cached, etc). For this reason, it is a lot faster to just to a page table walk each time a MMIO access occurs to identify if the MMIO violation should be given to userspace than to use some other storage method.

### mmio_t
The mmio_t is a VM resource. Responsible for trapping on MMIO reads/writes from the Guest VM and determining which traps should kill the VM or be sent to userspace for emulation.

#### initialize
> ***needed by***: N/A <br>
  ***called by***: vm_t::initialize <br>
  ***arguments***: page_pool_t(page_pool) <br>
  ***ret value***: bsl::errc_type <br> <br>
  Creates the pml4t and gets it's physical address.

#### release
> ***needed by***: N/A <br>
  ***called by***: vm_t::release <br>
  ***arguments***: page_pool_t(page_pool) <br>
  ***ret value***: void <br> <br>
  Releases all previously allocated memory back to the page pool.

#### map
> ***needed by***: mv_vm_op_mmio_map <br>
  ***called by***: vm_t::mmio_map <br>
  ***arguments***: tls_t(tls), page_pool_t(page_pool), mv_mdl_t(mdl) <br>
  ***ret value***: bsl::errc_type <br> <br>
  Maps the mdl into NPT/EPT. The page pool is needed for any new page tables that need to be allocated, and TLS is needed to mutex lock the function.

#### unmap
> ***needed by***: mv_vm_op_mmio_unmap <br>
  ***called by***: vm_t::mmio_unmap <br>
  ***arguments***: tls_t(tls), mv_mdl_t(mdl) <br>
  ***ret value***: bsl::errc_type <br> <br>
  Unmaps the mdl into NPT/EPT. TLS is needed to mutex lock the function. The mv_mdl_t describes the GPA to SPA maps. Preivously allocated page tables are not released back the page pool. Release does this. Ideally this is not called at all, or very little. Otherwise a more robust implementation will be needed. <br> <br>
  TLB flushing is needed to ensure changes are seen on all PPs. For Phase 1, we should be able to use the remoet TLB instructions provided by Zen 3 on AMD. When Intel support is added, we will need to set up an IPI mechanism in the microkernel so that remote TLB flushes can be implemented. The TLB flush should only be done once all of the changes are in place.

#### remap
> ***needed by***: mv_vm_op_mmio_remap <br>
  ***called by***: vm_t::mmio_remap <br>
  ***arguments***: tls_t(tls), mv_mdl_t(mdl) <br>
  ***ret value***: bsl::errc_type <br> <br>
  Remaps the MDL in NPT/EPT. TLS is needed to mutex lock the function. The mv_mdl_t describes the GPA to SPA maps. If any maps are missing in the existing NPT/EPT, this function fails. It is used to change the map properties of existing GPAs including SPAs and flags. <br> <br>
  The main goal of this API is to support the lockdown process. Before the first mv_vps_op_run command is issued, the VM should be locked down, preventing the root VM from being able to see guest VM memory. KVM does not have this, and so the shim will likely need to figure out when to call this. Either that, or we will need to add a small patch to userspace software. <br> <br>
  TLB flushing is needed to ensure changes are seen on all PPs. For Phase 1, we should be able to use the remoet TLB instructions provided by Zen 3 on AMD. When Intel support is added, we will need to set up an IPI mechanism in the microkernel so that remote TLB flushes can be implemented. The TLB flush should only be done once all of the changes are in place.

#### trap
> ***needed by***: mv_vm_op_mmio_set_trap <br>
  ***called by***: vm_t::mmio_set_trap <br>
  ***arguments***: tls_t(tls), mv_mdl_t(mdl) <br>
  ***ret value***: bsl::errc_type <br> <br>
  This is similar to remap. The difference is, the mdl flags are ignored. Instead, this adds the trap flag to each entry. TLB flushing is not needed as the trap flag is not used by hardware. It is just a bookeeping flag. Even if we need to shatter large pages, TLB flushing is still not needed as the shatter is not changing anything about hardware's view of the maps. It is simply adding a flag, so any cached version of the large page is still valid, even if the actual page tables are shattered. Hardware still catch up eventually. <br> <br>
  Since we are still modifying the page tables, we still need to the TLS for a mutex lock.

#### is_trap_set
> ***needed by***: mv_vm_op_mmio_is_trap_set <br>
  ***called by***: vm_t::mmio_is_trap_set <br>
  ***arguments***: tls_t(tls), bsl::safe_uintmax(gpa) <br>
  ***ret value***: bool <br> <br>
  Returns true if the provided gpa is marked as is_trap_set. Returns false if the gpa is not marked is_trap_set, or if an error occurs.

## Interrupt Management

![APIC](https://i.ibb.co/nRzTx2H/Screenshot-2021-07-21-113023.png)

KVM's APIs for interrupt management are all over the place. There are really four ways for userspace to inject an interrupt into a guest VM (excluding things like NMIs and SMIs):
- KVM_INTERRUPT
- KVM_IRQ_LINE
- KVM_SIGNAL_MSI
- KVM_IRQFD

Before we describ what these are we need to define some things:
- PIC: This is the original interrupt controller. All CPUs that we care about have 2 of them. Each PIC has a total of 8 IRQ pins (for a grand total of 15 because one of the pins is used to cascade to the other PIC). We call one of the PICs the master and the other the slave. To interrupt the CPU, you would raise an IRQ (i.e., apply a voltage), and the CPU would call the IVT (real mode) or IDT (protected mode) "vector" associated with the IRQ. So for example, raising IRQ 7 would call IVT/IDT vector 7. Since IDT vectors 0-31 are actually exceptions, the PIC can be reprogrammed with an offset. Common practice is to program this offset to 0x20, meaning raising IRQ 0 would cause the CPU to execute IDT vector 32. PIC supports both level triggered and edge triggered interrupts. Level triggered interrupts are when you raise the IRQ and then lower the IRQ once the software acks to the device. An edge triggered interrupt is when you raise and then immediately lower the IRQ.
- APIC: Also called the LAPIC, this is a newer version of the PIC. It has 256 IRQs to match the 256 vectors in the IDT. Each processor that we care about has one. The LAPIC also handles timers, but that will be talked about in a different section. To interrupt the CPU, you raise an IRQ on the LAPIC and the CPU will call the IDT vector associated with the IRQ. Since IDT vectors 0-31 are actually exceptions, LAPIC IRQs 0-31 are often times not used.
- IOAPIC: In multiprocessor systems, you have more than one LAPIC. So which LAPIC do you interrupt? This is what the IOAPIC does. It has 24 IRQs that a device can raise. The IOAPIC then has routing tables for each IRQ that tell the IOAPIC which LAPIC to send the IRQ to, and what IRQ to send. So for example, you can program the IOAPIC to send IRQ 0 to LAPIC 1 with an LAPIC IRQ of 42.
- MSI: The IOAPIC only supports 24 IRQs (with a max total of 6 IOAPICs on a system), but the LAPIC supports 256 IRQs. Even if all of the IOAPICs had 256 IRQs to match, modern systems are even reaching this limit (as there are more LAPICs and IOAPICs). Instead of a PCI device raising an IRQ, it sends a "packet" over the PCI bus that states what LAPIC to target and which LAPIC IRQ to raise. MSIs can be both edge triggered (usually the case), but also level triggered by sending two packets (yes, level triggered MSIs are a thing). MSIs allow for thousands of IRQs (for CPUs with more than 256), and since they can target any LAPIC, the OS can configure one PCI device to interrupt CPU 0 with IRQ 42 and another PCI device to interrupt CPU 1 with the same IRQ and they are never shared providing a lot of flexibility.
- GSI: Standard for Global System Interrupt and defined by ACPI (also defined in the IOAPIC spec as well). Within KVM, a GSI is just a "number" that it sends to KVM using one of many IOCTLs. Which IOCTL userspace uses, and how KVM is configured will determine what it's meaning actually is.

KVM_INTERRUPT allows you to directly queue an interrupt vector into a VCPU. From a MicroV point of view, each VPS has a VMCB that allows you to inject an interrupt vector into the guest. To support KVM_INTERRUPT, each VPS will put a queue in front of this VMCB field. Each time KVM_INTERRUPT is called, an interrupt vector is added to the queue. Whenever possible, if the queue has entries, an interrupt vector is popped from the queue and injected into the guest through the VMCB. The documenation sadly uses the term "IRQ" in the inputs to the IOCTL. This is not an "IRQ". No physical pin is raised in a PIC, LAPIC or IOAPIC. This IOCTL completely bypasses all of this hardware and instead directly communicates with interrupt injection with KVM's VCPU (in our case, this part of the VCPU is the VPS). This was used when QEMU was emulating the PIC, LAPIC and IOAPIC. Basically, an emulated or PV device would raise an IRQ or send an MSI and QEMU would use it's internal emulation of the PIC, LAPIC and IOAPIC to determine what VCPU needs to be interrupted and what vector in the IVT or IDT to call. Once it did that, it would use KVM_INTERRUPT to inject the interrupt.

Eventually, KVM realized that going back and forth between QEMU and the kernel and then the guest VM for every interrupt was slow. To address this, KVM moved the emulated PIC, LAPIC and IOAPIC to the KVM driver, meaning emulation of these devices would be done in the Linux Kernel (which is a good thing, there really aren't many isolation related issues with this). This is where the IRQCHIP in the KVM API comes into play. The IRQCHIP adds emualtion for a master and slave PIC, an IOAPIC and an LAPIC for each VCPU.

KVM_IRQ_LINE states that it sets the level of a GSI in the IRQCHIP and that edge triggered interrupts require two calls, one to raise the GSI and one to lower the GSI. Again, a GSI is just a number that userspace uses. So, the question is, when userspace calls KVM_IRQ_LINE with some random GSI number, which emulated device does the IRQ go to, and what IRQ pin does it raise/lower. This "routing" is done using KVM_SET_GSI_ROUTING.

KVM_SET_GSI_ROUTING provides a mechanism similar to the IOAPIC. The tables that this IOCTL provides determines the meaning of a GSI. When userspace raises a GSI, these routing tables determine if the GSI is an IRQ or an MSI. If it is an MSI, an MSI packet is constructed using information in the table and sent on it's way. If the GSI is an IRQ, the routing table determines if the PIC, IOAPIC or both should be used, and which IRQ pin to raise.

If the PIC gets the IRQ, the queston is, how does it get to the CPU. Prior to the addition of the LAPIC and IOAPIC, the PIC delivered the interrupt directly to the CPU which would call the appropriate IVT/IDT handler. With the addition of the LAPIC and IOAPIC, Intel's MP spec states that there are three options:
- PCI mode: In this mode, when the IMCR is set to 0, the BSP's LAPIC and IOAPIC are bypassed and all IRQs seen by the PIC are delivered directly to the BSP. This mode is rarely supported any more.
- Virtual Wire Mode: In this mode, the PIC is delivered directly to the BSP's LAPIC through the LINT0IN pin. Any IRQ raised on the PIC passes through the BSP's LAPIC and is given directly to the BSP (meaning the LAPIC's state is not changed). Another way to configure Virtual Wire Mode is to have the PIC pass through the IOAPIC and then to the BSP's LAPIC. Either way, it is a direct pass-through. The setup that is used depends on the system. If the PIC is plumbed into LINT0IN, LINT0 needs to be configured to use ExtINT. If the PIC is plumbed into the IOAPIC, the IOAPIC IRQ pin that the PIC is plumbed into needs to be programmed to ExtINT. From a MicroV point of view, most of this does not matter.
- Symmetric IO Mode: This is the same as Virtual Wire Mode, but the PIC is not used, and the CPU has more than one core, so there are more than one LAPIC. All IRQs are plumbed into the IOAPIC.

KVM supports both Virtual Wire Mode and Symmetric IO Mode. Pretty much nobody supports PIC Mode. Not even most real hardware. The important point here is that if the IRQ is given to the PIC, the PIC delivers the IRQ to the CPU directly. Any IRQ that comes from the PIC should see an EOI from the CPU when the interrupt handler is done, so if we see an EOI sent to the LAPIC instead, we know something is wrong.

See the following for how QEMU sets up the routing tables:
https://github.com/qemu/qemu/blob/33ba8b0adc91482dd4247a0773cfe7def011933f/hw/i386/kvm/ioapic.c

As can be seen, IRQs 0-15 are given to both the master/slave PICs and the IOAPIC. Which one is used depends on what the emulated/PV device is hooked up to using the GSI routing tables. When userspace attempts to inject an interrupt, it has to pick a GSI to use. The GSI routing tables will determine if the destintation is the master/slave PIC or the IOAPIC.

KVM_SIGNAL_MSI is way more staright forward. This does NOT use GSIs. It uses MSIs. Userspace fills out an MSI packet. KVM will read this packet and determine which LAPIC to use and which IRQ on that LAPIC to raise/lower. For now, we will only support edge triggered MSIs. Exactly how level triggered works is a bit nebulous as who holds the latch?

Up until this point, userspace can inject an interrupt directly using KVM_INTERRUPT, KVM_IRQ_LINE which injects a GSI or MSI (based on KVM_SET_GSI_ROUTING) and KVM_SIGNAL_MSI to directly inject an MSI.

The problem is, a GSI can be any number. Userspace defines the GSIs and defines the GSI routining tables, which means a GSI is really just an index that userspace creates into a table that userspace also creates, and the entry in that table defines how to inject an interrupt into the guest. Since a GSI can be any number, a static array is not really possible, so performance is an issue. Each GSI has to loop through the table to find the routing information.

KVM_IRQFD is an attempt to address this issue. This IOCTL allows KVM to provide userspace with an FD that is associated with a specific GSI. KVM internally will determine which entry in the GSI table the FD should use. This allows userspace to write to an FD to trigger an interrupt. KVM internally can directly retrieve the routing information without the need for searching.

To implement support for all of this, MicroV will only provide emulated devices and interfaces. Specifically, MicroV will have the following objects:
- emulated_pic_t
- emulated_lapic_t
- emulated_ioapic_t
- lapic_t

All of the GSI stuff including KVM_IRQ_LINE, KVM_IRQFD and KVM_SET_GSI_ROUTING will be handled by the shim. There is no reason to overcomplicate MicroV's interface with these details. What this means is that MicroV will provide interfaces for working with the master/slave PICs, the IOAPIC, the LAPICs and directly with the VPS bypassing all emulated hardware. Using this structure greatly simplifies MicroV's interfaces and MicroV simply needs to provide emulated versions of these hardware devices and interfaces for working with them, giving userspace and the shim complete control on what it wants to do. For example, when the shim sees KVM_SIGNAL_MSI, it will queue an interrupt directly the LAPIC described in the MSI packet provided by userspace. If the shim sees KVM_IRQ_LINE, it will use it's own internal GSI tables set by KVM_SET_GSI_ROUTING to determine if it needs to queue an interrupt with a PIC or the IOAPIC. If userspace is not using this emulated hardware, it can directly inject the interrupt with the VPS. This also scales well with other archiectures as MicroV's ARM implemenation can simply emulate the GIC, provide the interface and the shim and userspace can sort out how to convert KVM interfaces into GIC commands.

From an internal point of view, each VPS will have an interrupt queue and an emulated_lapic_t. Whenever the VPS is about to run, it will check to see if any interrupts need to be injected. To do this, it will check it's queue first, the PIC second (if the VPS is the BSP), and then the LAPIC. If an interrupt needs to be injected, the VPS will use it's own HVE logic to do this (on Intel you need to use the Window and on AMD you use the virtual interrupt injection as AMD does not have an interrupt window).

Calls to KVM_INTERRUPT will add to the interrupt queue. Calls to KVM_IRQ_LINE will add to the emulated_pic_t or emulated_ioapic_t, which will be routed to the emulated_lapic_t, depending on what KVM_SET_GSI_ROUTING provided. How IRQs go from the emulated_ioapic_t to the emulated_lapic_t depends on how userspace and the guest VM configure the emulated_ioapic_t.

There is one final detail that needs to be handled here, and that is IRR, ISR, TMR, EOI, Remote-IRR and interrupt latching.
- IRR: There is one of these for each IRQ that the emulated_pic_t and emulated_lapic_t can handle. When an IRQ is given to the these devices, it is either accepted because IRR is not set, or it is rejected becaue IRR is set.
- ISR: When the VPS is about to run, if the emulated_pic_t or the emulated_lapic_t has an IRR bit set, it will ask for the next IRQ (highest priority). When this happens, the IRR bit is cleared and the ISR bit is set indicating which interrupt is in service. More than one of these can be set at a time (as higher priority interrupts can interrupt lower priority interrupts, up to 14 possible nested interrupts).
- TMR: When the IRR bit is set, if the IRQ is edge triggered, TMR is cleared. If the IRQ was level triggered, TMR is set. If the TMR bit is set, you cannot have both the ISR and IRR bits set at the same time. This is only supported for edge triggered interrupts (which allows for two interrupts to be queued). For level triggered, things are different. The manual does not really talk about this, so it might be undefined when both edge and level triggered are given to the same IRQ on the LAPIC, so this should be prevented as well.
- EOI: Once the interrupt handler is done, it will execute an EOI. This clears the ISR bit. If the TMR bit is set, and auto-EOI is enabled (auto-EOI is a PIC thing, the LAPIC defines this is the spurious interrupt vector as broadcast EOI), the EOI is also sent to the emulated_ioapic_t. This only happends for level-triggered interrupts.
- Remote-IRR: When the emulated_ioapic_t sees an IRQ that it is going to send to the emulated_lapic_t, it sends this information as a packet through the APIC bus. For level triggered interrupts, the emulated_ioapic_t would constantly see interrupts coming in. Basically, it needs a way to tell the device to be quiet for a while. To do this, when the level triggered IRQ is seen by the emulated_ioapic_t, it will set the Remote-IRR. This causes the emulated_ioapic_t to ignore the IRQ pin. Once the emulated_ioapic_t sees an EOI (either from the emulated_lapic_t or from the guest VM directly), it will clear the Remote-IRR bit. This allows the emulated_ioapic_t to listen on the IRQ pin again.
- IRQ Latching: The emulated_pic_t and the emulated_ioapic_t are both tied to physical pins (or at least emulated ones). In a real system, a device would have a wire hooked up to these. For level triggered interrupts, the device simply holds the IRQ pin high. MicroV doesn't have a connection with the physical device. Instead, userspace can make a call to inject an edge triggered IRQ, or a level-triggered IRQ in which case it sends a 1 when the device is high and a 0 when the device is low. Both the emulated_pic_t and the emulated_ioapic_t will have to remember what information it was given. For an edge triggered interrupt there is nothing to do here. For a level triggered interrupt, the emulated_pic_t and the emulated_ioapic_t will have to know what the current line level is. When the emulated_pic_t's ISR is cleared, or when the emulated_ioapic_t's Remote-IRR bit is cleared, if the line level is still high, these devices need to reinject the interrupt.

### emulated_pic_t
The emulated_pic_t is a VM resource. The emulated_pic_t is responsible for emulating both the master and slave PIC used by a VM. MicroV always creates the emulated_pic_t. It is up to root OS software to determine if it is needed and how to use it. By default, all port accesses to the PICs will be sent to the emulated_pic_t by the dispatcher. If userspace wants to emulate the PICs instead, it needs to execute mv_vm_op_io_set_trap for the PIC ports telling MicroV to forward these ports to userspace using mv_vps_op_run. If software doesn't do this already, it is up to the shim to do this for userspace software.

Internally, emulated_pic_t maintains a mv_pic_state_t cache which stores the state of both the master and slave PICs. This state can be modified from two different locations. MicroV itself can modify the state when port IO is performed by the guest VM. Software in the root OS can also modify the state using the MircoV specification. This allows root OS software to configure the initial state of the emulated_pic_t and then guest VM software to modify the emulated_pic_t as it sees fit during execution. Finally, this state is used to queue interrupts by the guest BSP. MicroV's emulated_pic_t handles both the master and the slave PICs to simplify things. It is up to the shim to convert MicroV ABIs to KVM APIs as needed (as KVM emulates two different PICs).

Unlike the LAPIC version of this, the emulated_pic_t has to latch level triggered IRQs which allows the emulated_pic_t to reinject an IRQ if needed. Also, when the ISR bit is set, the IRR bit is not cleared like it is in the LAPIC. Both the ISR and IRR are cleared when the emulated_pic_t sees an EOI. What this means is that the emulated_pic_t cannot queue two edge triggered interrupts like the LAPIC can.

Other than the registers that are identified, all registers that are not used can be ignored, meaning full emulation is not required.

For more information, please see:
http://www.brokenthorn.com/Resources/OSDevPic.html

#### initialize
> ***needed by***: N/A <br>
  ***called by***: vm_t::initialize <br>
  ***arguments***: void <br>
  ***ret value***: bsl::errc_type <br> <br>
  Initializes the emulated_pic_t

#### release
> ***needed by***: N/A <br>
  ***called by***: vm_t::release <br>
  ***arguments***: void <br>
  ***ret value***: void <br> <br>
  Cleans up resources.

#### get
> ***needed by***: mv_vm_op_pic_get, mv_vm_op_pic_get, dispatch_vmexit_io <br>
  ***called by***: vm_t::pic_get, vm_t::pic_get <br>
  ***arguments***: mv_pic_reg_t(reg), bool(master) <br>
  ***ret value***: bsl::safe_uint8 <br> <br>
  Returns the master reg from mv_pic_state_t if master is true. Otherwise returns the master reg from mv_pic_state_t. If reg is the data register, the current value of the command register is used to read the correct register in mv_pic_state_t.

#### set
> ***needed by***: mv_vm_op_pic_set, mv_vm_op_pic_set, dispatch_vmexit_io <br>
  ***called by***: vm_t::pic_set, vm_t::pic_set <br>
  ***arguments***: mv_pic_reg_t(reg), bsl::safe_uint8(val), bool(master) <br>
  ***ret value***: bsl::errc_type <br> <br>
  Sets the master reg in mv_pic_state_t if master is true. Otherwise sets the master reg in mv_pic_state_t. If reg is the data register, the current value of the command register is used to write val to the correct register in mv_pic_state_t. <br> <br>
  If the command is an EOI, the following takes place. If the get_irq_mask is clear, returns and error. Locates the IRQ with ISR = 1. If no IRQ is located, returns and error. If the latched IRQ is edge triggered, ISR and IRR are set to 0, get_irq_mask is cleared, the latched IRQ is removed. If the latched IRQ is level triggered, and the level is low, ISR and IRR are cleared, get_irq_mask is cleared, and the IRQ is removed. If the latched IRQ is level triggered, and the level is high, ISR is cleared, get_irq_mask is cleared, but IRR is left at 1, the latched IRQ remains.

#### get_all
> ***needed by***: mv_vm_op_pic_get_all, mv_vm_op_pic_get_all <br>
  ***called by***: vm_t::pic_get_all, vm_t::pic_get_all <br>
  ***arguments***: void <br>
  ***ret value***: const ref to mv_pic_state_t <br> <br>
  Returns a const reference to mv_pic_state_t.

#### set_all
> ***needed by***: mv_vm_op_pic_set_all, mv_vm_op_pic_set_all <br>
  ***called by***: vm_t::pic_set_all, vm_t::pic_set_all <br>
  ***arguments***: const ref to mv_pic_state_t(val) <br>
  ***ret value***: void <br> <br>
  Overwrites the contents of mv_pic_state_t with val.

#### get_irq
> ***needed by***: N/A <br>
  ***called by***: vm_t::pic_get_irq, vm_t::pic_get_irq <br>
  ***arguments***: void <br>
  ***ret value***: mv_irq_t <br> <br>
  If the get_irq_mask is set, returns an invalid mv_irq_t. Locates the highest priority IRQ with IRR = 1, IMR = 0 and ISR = 0. If none exist, an invalid mv_irq_t is returned, otherwise, get_irq_mask is set, ISR is set to 1, and the IRQ is returned through mv_irq_t. All other errors return an invalid mv_irq_t.

#### set_irq
> ***needed by***: mv_vm_op_pic_set_irq, mv_vm_op_pic_set_irq <br>
  ***called by***: vm_t::pic_set_irq, vm_t::pic_set_irq <br>
  ***arguments***: mv_irq_t <br>
  ***ret value***: bsl::errc_type <br> <br>
  If the IRR bit is set, a busy error is returned. If the IRR bit is clear, the IRQ is stored in the emulated_pic_t's latch and the IRR bit is set. Both the IMR and get_irq_mask are ignored.

#### has_pending_irq
> ***needed by***: N/A <br>
  ***called by***: vm_t::pic_has_pending_irq, vm_t::pic_has_pending_irq <br>
  ***arguments***: void <br>
  ***ret value***: bool <br> <br>
  If the get_irq_mask is set, returns false. Returns true if IRR = 1, IMR = 0 and ISR = 0 for any IRQ. Returns false otherwise.

### emulated_lapic_t
The emulated_lapic_t is a VPS resource. The emulated_lapic_t is responsible for emulating the LAPIC used by a VPS. MicroV always creates the emulated_lapic_t. It is up to root OS software to determine if it is needed and how to use it. By default, all MSR and MMIO accesses to the LAPIC will be sent to the emulated_lapic_t by the dispatcher. If userspace wants to emulate the LAPICs instead, it needs to execute mv_vm_op_msr_set_trap and mv_vm_op_mmio_set_trap for the LAPIC's MMIO and MSR registers telling MicroV to forward these regsiters to userspace using mv_vps_op_run. If software doesn't do this already, it is up to the shim to do this for userspace software.

Internally, emulated_lapic_t maintains a mv_lapic_state_t cache which stores the state of the LAPIC (x2 version). This state can be modified from two different locations. MicroV itself can modify the state when MSR or MMIO access is performed by the guest VM. Software in the root OS can also modify the state using the MircoV specification. This allows root OS software to configure the initial state of the emulated_lapic_t and then guest VM software to modify the emulated_lapic_t as it sees fit during execution.

Unlike the emulated_pic_t, the emulated_lapic_t does not latch the IRQs that it is given. It will save these IRQs so that they can be returned, but if a level triggered interrupt needs to be reinjected, the emulated_ioapic_t must do this.

Other than the registers that are identified, all registers that are not used can be ignored, meaning full emulation is not required.

#### initialize
> ***needed by***: N/A <br>
  ***called by***: vps_t::initialize <br>
  ***arguments***: void <br>
  ***ret value***: bsl::errc_type <br> <br>
  Stores whether or not the emulated_lapic_t is the master or slave.

#### release
> ***needed by***: N/A <br>
  ***called by***: vps_t::release <br>
  ***arguments***: void <br>
  ***ret value***: void <br> <br>
  Cleans up resources.

#### get
> ***needed by***: mv_vps_op_lapic_get, mv_vps_op_lapic_get <br>
  ***called by***: vps_t::lapic_get, vps_t::lapic_get, dispatch_vmexit_msr, dispatch_vmexit_mmio <br>
  ***arguments***: mv_lapic_reg_t(reg) <br>
  ***ret value***: bsl::safe_uint32 <br> <br>
  Returns the reg from mv_lapic_state_t.

#### set
> ***needed by***: mv_vps_op_lapic_set, mv_vps_op_lapic_set <br>
  ***called by***: vps_t::lapic_set, vps_t::lapic_set, dispatch_vmexit_msr, dispatch_vmexit_mmio <br>
  ***arguments***: mv_lapic_reg_t(reg), bsl::safe_uint32(val), out mv_irq_t(irq) <br>
  ***ret value***: bsl::errc_type <br> <br>
  Sets the reg in mv_lapic_state_t to val. <br>
  If the command is an EOI, the following takes place. Locates the highest priority IRQ with ISR = 1. Sets the ISR to 0. If TMR is set to 1, and broadcast EOI is enabled, the IRQ is returned using the irq out param. Otherwise, the irq out param is set to an invalid mv_irq_t. If a valid mv_irq_t is set, the mv_irq_t should be given to the emulated_ioapic_t::eoi() to ensure the Remote-IRR is cleared. <br> <br>
  For non EOI commands, the irq out param is set to an invalid mv_irq_t.

#### get_all
> ***needed by***: mv_vps_op_lapic_get_all, mv_vps_op_lapic_get_all <br>
  ***called by***: vps_t::lapic_get_all, vps_t::lapic_get_all <br>
  ***arguments***: void <br>
  ***ret value***: const ref to mv_lapic_state_t <br> <br>
  Returns a const reference to mv_lapic_state_t.

#### set_all
> ***needed by***: mv_vps_op_lapic_set_all, mv_vps_op_lapic_set_all <br>
  ***called by***: vps_t::lapic_set_all, vps_t::lapic_set_all <br>
  ***arguments***: const ref to mv_lapic_state_t(val) <br>
  ***ret value***: void <br> <br>
  Overwrites the contents of mv_lapic_state_t with val.

#### get_irq
> ***needed by***: N/A <br>
  ***called by***: vps_t::lapic_get_irq, vps_t::lapic_get_irq <br>
  ***arguments***: void <br>
  ***ret value***: mv_irq_t <br> <br>
  Locates the highest priority IRQ with IRR = 1, ISR = 0 that is not masked with PPR and TPR. If none exist, an invalid mv_irq_t is returned, otherwise, ISR is set to 1, IRR is set to 0 and the IRQ is returned through mv_irq_t. All other errors return an invalid mv_irq_t.

#### set_irq
> ***needed by***: mv_vps_op_lapic_set_irq, mv_vps_op_lapic_set_irq <br>
  ***called by***: vps_t::lapic_set_irq, vps_t::lapic_set_irq <br>
  ***arguments***: mv_irq_t <br>
  ***ret value***: bsl::errc_type <br> <br>
  If the IRR bit is set, a busy error is returned. If the IRR bit is clear, the IRQ is stored in the emulated_lapic_t and the IRR bit is set. If the IRQ is level triggered, TMR is set to 1. PPR and TPR are ignored.

#### has_pending_irq
> ***needed by***: N/A <br>
  ***called by***: vps_t::lapic_has_pending_irq, vps_t::lapic_has_pending_irq <br>
  ***arguments***: void <br>
  ***ret value***: bool <br> <br>
  Returns true if IRR = 1, ISR = 0 and the IRQ is not masked with PPR and TPR for any IRQ. Returns false otherwise.

### emulated_ioapic_t
The emulated_ioapic_t is a VM resource. The emulated_ioapic_t is responsible for emulating the IOAPIC used by a VM. MicroV always creates the emulated_ioapic_t. It is up to root OS software to determine if it is needed and how to use it. By default, all MMIO accesses to the IOAPIC will be sent to the emulated_ioapic_t by the dispatcher. If userspace wants to emulate the IOAPIC instead, it needs to execute mv_vm_op_mmio_set_trap for the IOAPIC's MMIO registers telling MicroV to forward these regsiters to userspace using mv_vps_op_run. If software doesn't do this already, it is up to the shim to do this for userspace software.

Internally, emulated_ioapic_t maintains a mv_ioapic_state_t cache which stores the state of the IOAPIC. This state can be modified from two different locations. MicroV itself can modify the state when MMIO access is performed by the guest VM. Software in the root OS can also modify the state using the MircoV specification. This allows root OS software to configure the initial state of the emulated_ioapic_t and then guest VM software to modify the emulated_ioapic_t as it sees fit during execution.

The emulated_ioapic_t has to latch level triggered IRQs which allows the emulated_ioapic_t to reinject an IRQ if needed.

Other than the registers that are identified, all registers that are not used can be ignored, meaning full emulation is not required.

#### initialize
> ***needed by***: N/A <br>
  ***called by***: vm_t::initialize <br>
  ***arguments***: void <br>
  ***ret value***: bsl::errc_type <br> <br>
  Initializes the emulated_ioapic_t.

#### release
> ***needed by***: N/A <br>
  ***called by***: vm_t::release <br>
  ***arguments***: void <br>
  ***ret value***: void <br> <br>
  Cleans up resources.

#### get
> ***needed by***: mv_vm_op_ioapic_get, mv_vm_op_ioapic_get <br>
  ***called by***: vm_t::ioapic_get, vm_t::ioapic_get <br>
  ***arguments***: mv_ioapic_reg_t(reg) <br>
  ***ret value***: bsl::safe_uint32 <br> <br>
  Returns the reg from mv_ioapic_state_t. If reg is the window register, the current value of the register select register is used to read the correct register in mv_ioapic_state_t.

#### set
> ***needed by***: mv_vm_op_ioapic_set, mv_vm_op_ioapic_set <br>
  ***called by***: vm_t::ioapic_set, vm_t::ioapic_set <br>
  ***arguments***: mv_ioapic_reg_t(reg), bsl::safe_uint32(val) <br>
  ***ret value***: bsl::errc_type <br> <br>
  Sets the reg in mv_ioapic_state_t. If reg is the window register, the current value of the register select register is used to write the correct register in mv_ioapic_state_t.

#### get_all
> ***needed by***: mv_vm_op_ioapic_get_all, mv_vm_op_ioapic_get_all <br>
  ***called by***: vm_t::ioapic_get_all, vm_t::ioapic_get_all <br>
  ***arguments***: void <br>
  ***ret value***: const ref to mv_ioapic_state_t <br> <br>
  Returns a const reference to mv_ioapic_state_t.

#### set_all
> ***needed by***: mv_vm_op_ioapic_set_all, mv_vm_op_ioapic_set_all <br>
  ***called by***: vm_t::ioapic_set_all, vm_t::ioapic_set_all <br>
  ***arguments***: const ref to mv_ioapic_state_t(val) <br>
  ***ret value***: void <br> <br>
  Overwrites the contents of mv_ioapic_state_t with val.

#### get_irq
> ***needed by***: N/A <br>
  ***called by***: N/A <br>
  ***arguments***: mv_route_t(route) <br>
  ***ret value***: mv_irq_t <br> <br>
  Given a route, returns a valid mv_irq_t if an IRQ has been stored. Otherwise, returns an invalid mv_irq_t.

#### set_irq
> ***needed by***: mv_vm_op_ioapic_set_irq, mv_vm_op_ioapic_set_irq <br>
  ***called by***: vm_t::ioapic_set_irq, vm_t::ioapic_set_irq <br>
  ***arguments***: mv_irq_t(irq) <br>
  ***ret value***: mv_route_t <br> <br>
  If the Remote-IRR is clear, the IRQ is stored in the mv_ioapic_state_t and a valid mv_route_t is returned, telling MicroV which emulated_lapic_t to deliver the IRQ to. If the Remote-IRR is set, an invalid mv_route_t is returned.

#### eoi
> ***needed by***: dispatch_vmexit_msr, dispatch_vmexit_mmio <br>
  ***called by***: vm_t::ioapic_eoi, vm_t::ioapic_eoi <br>
  ***arguments***: mv_irq_t(irq) <br>
  ***ret value***: mv_route_t <br> <br>
  If the Remote-IRR is clear, an invalid route is returned. Otherwise the Remote-IRR is cleared if the latched IRQ is edge triggered or level triggered and low and an invalid route is returned. If the latched IRQ is raise high, the Remote-IRR is left as is, and a valid route is returned which needs to be sent to the emulated_lapic_t to be reinjected.

### lapic_t
The lapic_t is a PP resource. The lapic_t is responsible for accessing the real LAPIC used by a PP, as well as manage timers. MicroV always creates the lapic_t.

The LAPIC has local timers that tick at the same rate as the TSC. The lapic_t is mainly used to manage these timers. When a VPS is run, it needs to be stopped at some point. Usually this happens because a VMExit occures that the root OS has to handle. But sometimes, the guest VM's scheduler will have a timer that has expired, and MicroV needs to VMExit so that it can inject a timer interrupt into the guest.

In the past we have used the preemption timer for this. AMD does not have a preemption timer, and VMWare does not emulate one on Intel as nobody uses. The reason it is not used is the hypervisor can simply reprogram the LAPIC timers prior to running the guest. To support this, the lapic_t provides the ability to save and restore the current LAPIC timers. MicroV can then add, get and set timers to the lapic_t. These will reprogram the LAPIC timers based on the next LAPIC timer to expire. MicroV can then run the VPS. A VMExit will occur that either has to be handled by the root OS, or is the LAPIC timer. If it is the LAPIC timer, the VPS can update the lapic_t timers, inject an interrupt into the guest VM using the emulated_lapic_t, and then run the VPS again. Rinse and repeat. Once it is time to actually return to the root OS, the LAPIC timers can be restored (with any elapsed time actually removed). Once the root OS is running again, MicroV will not have control of the LAPIC until a Guest VM is run again, meaning we are only modifying the LAPIC when a Guest VM is running.

#### initialize
> ***needed by***: N/A <br>
  ***called by***: pp_t::initialize <br>
  ***arguments***: void <br>
  ***ret value***: bsl::errc_type <br> <br>
  Initializes the emulated_ioapic_t.

#### release
> ***needed by***: N/A <br>
  ***called by***: pp_t::release <br>
  ***arguments***: void <br>
  ***ret value***: void <br> <br>
  Cleans up resources.

#### save_root_timers
> ***needed by***: mv_vps_op_run <br>
  ***called by***: vps_t::run <br>
  ***arguments***: mv_lapic_reg_t(reg) <br>
  ***ret value***: bsl::safe_uint32 <br> <br>
  Saves the current LAPIC timers.

#### restore_root_timers
> ***needed by***: mv_vps_op_run <br>
  ***called by***: vps_t::run <br>
  ***arguments***: mv_lapic_reg_t(reg) <br>
  ***ret value***: bsl::safe_uint32 <br> <br>
  Restores the current LAPIC timers with any elapsed time removed. If the timers are to be set to 0, an interrupt is injected into the root.

#### update_guest_timers
> ***needed by***: mv_vps_op_run <br>
  ***called by***: vps_t::run <br>
  ***arguments***: mv_lapic_reg_t(reg) <br>
  ***ret value***: bsl::safe_uint32 <br> <br>
  Updates all added timers to reflect any elapsed time. Be careful with this function, as each time it is executed, more time will elapse, so in general you want to run this once on an exit. Even if it means that once the VPS is run, and interrupt will fire immediately. 

#### clear_guest_timers
> ***needed by***: mv_vps_op_run <br>
  ***called by***: vps_t::run <br>
  ***arguments***: void <br>
  ***ret value***: void <br> <br>
  Removes all timers.

#### add_guest_timer
> ***needed by***: mv_vps_op_run <br>
  ***called by***: vps_t::run <br>
  ***arguments***: mv_lapic_timer_t(reg) <br>
  ***ret value***: bsl::errc_type <br> <br>
  Given a mv_lapic_timer_t, adds a timer to the lapic_t.

#### get_guest_timer
> ***needed by***: N/A <br>
  ***called by***: N/A <br>
  ***arguments***: bsl::safe_uint16(id) <br>
  ***ret value***: mv_lapic_timer_t <br> <br>
  Given an ID, locates a previously added timer and returns it's mv_lapic_timer_t. If no timer with this ID has been added, an invalid mv_lapic_timer_t is returned. If the ID is MV_EXPIRED_TIMER an expired mv_lapic_timer_t is returned if one exists and is removed from the lapic_t. If no timers have expired, and invalid mv_lapic_timer_t is returned. MicroV should update once, and then check until this function returns an invalid timer as more than one could occur. All associated interrupts should be injected as needed.

#### set_guest_timer
> ***needed by***: N/A <br>
  ***called by***: N/A <br>
  ***arguments***: bsl::safe_uint16(id), mv_lapic_timer_t <br>
  ***ret value***: bsl::errc_type <br> <br>
  Given an ID, locates a previously added timer and sets it's mv_lapic_timer_t. If no timer with this ID has been added, an error is returned.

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
