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
KVM_INTERRUPT                     | Maybe    | Medium     | Medium | Not Started
KVM_GET_MSRS                      | Required | Easy       | Small  |
KVM_SET_MSRS                      | Required | Easy       | Small  | Not Started
KVM_SET_CPUID                     | Maybe    | Easy       | Small  | Not Started
KVM_GET_CPUID2                    | Required | Easy       | Small  | Not Started
KVM_SET_CPUID2                    | Required | Easy       | Small  | Not Started
KVM_SET_SIGNAL_MASK               | No       | N/A        | N/A    | N/A
KVM_GET_FPU                       | Maybe    | Easy       | Small  | Not Started
KVM_SET_FPU                       | Maybe    | Easy       | Small  | Not Started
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
KVM_SET_TSS_ADDR                  | Maybe    | Easy       | Small  | Not Started
KVM_ENABLE_CAP                    | Maybe    | Easy       | Small  | Not Started
KVM_GET_MP_STATE                  | Required | Easy       | Small  | Not Started
KVM_SET_MP_STATE                  | Required | Easy       | Small  | Not Started
KVM_SET_IDENTITY_MAP_ADDR         | Maybe    | Easy       | Small  | Not Started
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
KVM_GET_ONE_REG                   | Maybe    | Easy       | Small  | Not Started
KVM_SET_ONE_REG                   | Maybe    | Easy       | Small  | Not Started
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

