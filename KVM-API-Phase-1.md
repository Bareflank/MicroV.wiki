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
KVM_GET_CPUID                     | Maybe    | Medium     | Medium | Not Started
KVM_GET_CPUID                     | Maybe    | Medium     | Medium | Not Started
KVM_SET_CPUID2                    | Maybe    | Medium     | Medium | Not Started
KVM_SET_CPUID2                    | Maybe    | Medium     | Medium | Not Started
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
KVM_GET_VCPU_EVENTS               | Required | Easy       | Medium | Not Started
KVM_SET_VCPU_EVENTS               | Required | Easy       | Medium | Not Started
KVM_GET_DEBUGREGS                 | Required | Easy       | Small  | Not Started
KVM_SET_DEBUGREGS                 | Required | Easy       | Small  | Not Started
KVM_SET_USER_MEMORY_REGION        | Required | Medium     | Medium | Not Started
KVM_SET_TSS_ADDR                  | No       | N/A        | N/A    | N/A
KVM_ENABLE_CAP                    | Required | Easy       | Small  | Not Started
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
KVM_SET_TSC_KHZ                   | No       | N/A        | N/A    | N/A
KVM_GET_TSC_KHZ                   | Required | Easy       | Medium | Not Started
KVM_GET_LAPIC                     | Required | Easy       | Small  | Not Started
KVM_SET_LAPIC                     | Required | Easy       | Small  | Not Started
KVM_IOEVENTFD                     | Required | Easy       | Medium | Not Started
KVM_NMI                           | No       | N/A        | N/A    | N/A
KVM_SET_ONE_REG                   | No       | N/A        | N/A    | N/A
KVM_GET_ONE_REG                   | Required | Easy       | Small  | Not Started
KVM_KVMCLOCK_CTRL                 | Required | Easy       | Small  | Not Started
KVM_SIGNAL_MSI                    | Required | Medium     | Medium | Not Started
KVM_CREATE_PIT2                   | Required | Medium     | Medium | Not Started
KVM_GET_PIT2                      | Required | Easy       | Small  | Not Started
KVM_SET_PIT2                      | Required | Easy       | Small  | Not Started
KVM_IRQFD                         | Required | Medium     | Medium | Not Started
KVM_CREATE_DEVICE                 | Maybe    | Medium     | Medium | Not Started
KVM_SET_DEVICE_ATTR               | Maybe    | Easy       | Small  | Not Started
KVM_GET_DEVICE_ATTR               | Maybe    | Easy       | Small  | Not Started
KVM_HAS_DEVICE_ATTR               | Maybe    | Easy       | Small  | Not Started
KVM_SET_GUEST_DEBUG               | No       | N/A        | N/A    | N/A
KVM_GET_EMULATED_CPUID            | Required | Easy       | Small  | Not Started
KVM_SMI                           | No       | N/A        | N/A    | N/A
KVM_REINJECT_CONTROL              | No       | N/A        | N/A    | N/A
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

# MicroV High Level Components

The MicroV extension will need the following high level components to work:

## VMCall Dispatch

Step one is to create a hypercall_t. This will be the thing that handles VMCall on AMD and Intel. It will implement all of the MicroV ABIs and dispatch each to the different objects that need to handle them. 

## VM, VP and VPS Management

These consist of the vm_t, vp_t, vps_t and the pool versions of these (vm_pool_t, vp_pool_t, vps_pool_t). Each object is used to store state associated with the object that it refers to. For example, the vm_t stores state that is global to an entire VM. The pool versions of these are what actually store the vm_t, vpt_ and vps_t respectively, and are the primary interface to these objects to prevent train wrecks during unit testing. 

It should be noted that the KVM APIs only have VMs and VCPUs. MicroV has this extra "VPS" thing, which is actually what the VCPU is to KVM. A VP to MicroV is just a collection of VPSs. To start, since we will not be implementing HyperV's VSM support for Nested Virtualization, each VP will have only one VPS, so for the most part, VPs can be ignored. We only care about a VM and VPS (except for VMCS migration which is done using the VP as you have to migrate an entire VP and all of it's VPS and not a single VPS). 

## Memory Management

This is obviously done with NPT on AMD and EPT on Intel. This code already exists, but some additional features from the previous Bareflank and MicroV/mono may need to be ported. Specifically unmapping, and shattering large pages. We might also need to port over the logic for doing GVA to GPA to SPA conversions as they might be needed by QEMU for it to handle it's instruction emulation. 

So in general, this will require NPT and a page pool. On Intel we will have to add the MTRRs as well, which is also already done. EPT is a global resource to a VM, so it will live in the VM itself, meaning mapping operations will have to take place on the VM itself. There is really only one KVM API for this and it is KVM_SET_USER_MEMORY_REGION, which should be really easy to handle as it doesn't appear to be something that is called a lot. 

## Interrupt Management

This looks like it will actually be easier than we think, for Phase 1 that is. PCI pass-through in Phase 2 is where this will get more interesting. For now, external interrupt exiting only needs to be enabled for guest VMs. When interrupt fires, we switch back to the Root VM and inject. We will also need a way to inject interrupts into the Guest using the KVM APIs. Basically, the code that is currently in Boxy should be all that is needed. There are no Xen Events. 

## IO

Likely we will need to trap on all IO so that it can be given to QEMU to process. This will work basically the same as Boxy today. We will need an io_t, and all it will do is set up the IO bitmaps so that we trap on all IO for a guest VM (not the root VM), and from there, we simply return back to QEMU to have it process the request. So nothing to do on our end, we just need to ensure IO is forwarded to QEMU.  

## CPUID

We will also need a cpuid_t. This will have to be a bit different from what we have done in the past as QEMU will tell us what to do here, so we will likely have to have some storage where we can set what CPUID should be returning vs right now where it is hard coded. We might also need a way to report what CPUID features MicroV wants to support so that QEMU doesn't go nuts on us. 

## MSR management

We will need an msr_t for handling which MSRs to trap on, what values they have, and when to swap the state of specific MSRs. This should be pretty straight forward. 

## Control Register Management

Specifically, we will need to trap on CR0 and CR4. For guest VMs we will likely only need to send the exit info to QEMU. For the root VM, we will need to handle CR0 and CR4 emulation appropriately so that we can handle the boot sequence. In Bareflank we use the shadow registers. This is not something that AMD provides, and we should not use them on Intel either to keep things simple. 

## Debug Registers, XSAVE and XCR0

There are some registers that need to be saved and restored on a VM switch. The microkernel should do this for us. It doesn't yet, so that code will have to be added, but there is no reason why the microkernel cannot do this as it is already handling all of the other state. Once that is done, the VMCall dispatcher will just have to provide some functions read/writing this state to the Microkernel which is easy enough. 

## Clock

Its not clear if there is anything here for us to do. The only reason we need to know anything about the clock is so that we know when to interrupt the guest so that it can schedule new work. This might be done already for us with QEMU. Since the clock is shared via a page in memory, it is possible that there is nothing for MicroV to do here. If there is, it is likely minimal. AMD does not have a preemption timer, so if we are required to general an interrupt, we should simply reprogram the APIC oneshot timer instead, but with any luck, that will not be ended. 

# Isolation

Once we see everything working, we will need to lock down what the Root VM can see for each guest. Like Boxy and MicroV/mono, the Root VM has to allocate a buffer, fill in that buffer with whatever the guest needs to boot, and then it is mapped into the guest from there. This means to start, the root VM can see all of guest VM memory which is a problem. Once the guest is running, we will need to lock down what memory the guest is allowed to see. This will take a little bit of research as this will largely be dictated by VirtIO, the PV clocks, APIC emulation being done by QEMU, etc. 

The rest of the VM state will have to be done on a case by case basis. For the most part, QEMU will only be able to see register, MSR, IO and VirtIO state. None of this contains "secrets", it is just hardware state. But with that said, once a VM is running, we don't want it to be able to do something strange and cause state to be leaked, so in general, we will likely want to do some lockdowns on the once it is running to prevent certain kinds of state from being modified. In general, we can take previous approaches to this by recording what QEMU does normally and simply enforcing that behavior (like writing an SELinux policy). 

From there, all we have left is the sort of state that SEV and TDX are attempting to protect. We cannot emulate this behavior inside of MicroV, but we could reduce how much state QEMU is allowed to see by moving more of the emulation to MicroV, similar to what we do with MicroV/mono today. This has a much smaller ROI but it would likely reduce how much QEMU is actually doing which would improve performance, and make something like rust-vmm more useful as you wouldn't have a lot to do (where as today, rust-vmm has to implement a lot). Either way, Phase 1 should only include the memory lock down. Everything else can be done in later phases as it only protects hardware state and not secrets. 
