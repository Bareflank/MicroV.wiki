# Description

The goal of this effort is to implement KVM support in MicroV. For more information on KVM, please see the [following](https://www.kernel.org/doc/Documentation/virtual/kvm/api.txt).

![MicroV](https://i.ibb.co/yYFCzhB/Screenshot-2021-07-15-110321.png)

# High Level Components

KVM normally consists of a userspace application that performs emulation and handles some VMExits (not all). Traditionally this application is QEMU, but it could also be kvmtool from Google or rust-vmm from Amazon's Firecracker (just to name the big ones). In phase 1, we will focus on QEMU, ensuring MicroV is executing VMs properly on AMD hardware. Future phases will add support for rust-vmm which requires additional KVM APIs to be implemented to work properly.

The phase 1 high level components are:
- **Bareflank Microkernel**: This is what will run in Ring 0 of VMX-root. It's only job is to load the MicroV extension and handle privileged operations, memory management, state transition, policy enforcement, etc. It doesn't actually implement a hypervisor, but it is aware of HVE tasks that an extension needs help with.
- **MicroV**: This is Bareflank Microkernel Extension that runs in userspace of VMX root. It is the thing that implements the hypervisor (sort of, more on that later). MicroV's main job is to implement the MicroV ABI Spec, which defines how a VMX nonroot kernel and userspace communicate with MicroV to cooperatively implement a complete VMM. For Phase 1, MicroV implements the MicroV ABI Spec, which is a hypercall interface, most of which just calls into the Microkernel to handle state reads/writes. It will also trap on VMExits and for the most part, return the VMExit information to the kernel in VMX nonroot, which in turn will hand the information to userspace in VMX nonroot to actually handle, meaning for most operations MicroV is just a pass-through mechanism. In future Phases, MicroV will have to also handle LAPIC and IOAPIC emulation which is needed to support rust-vmm, and generally better for performance.
- **KVM Driver**: This is a wrapper driver designed to emulate the actual KVM driver. All of the existing KVM tools expect to run from VMX root and simply IOCTL into the Linux kernel to implement Guest VM support. With MicroV, Linux is running in VMX nonroot, and therefore the Linux kernel cannot handle most of the APIs userspace will be asking of it. Instead, this driver will simply forward the IOCTL to MicroV using the MicroV ABI Spec.

# Step 1 (quick demo)
The first step will be to get the following working:
https://zserge.com/posts/kvm/

This will require that we verify that this works with regular KVM. Once that is done, we can use this to ensure that MicroV can run the same code. Getting MicroV to run such a simple example will ensure all of the basics are in place and working. This includes the following KVM APIs:
- KVM_CREATE_VM
- KVM_CREATE_VCPU
- KVM_SET_USER_MEMORY_REGION
- KVM_GET_VCPU_MMAP_SIZE
- KVM_GET_REGS
- KVM_SET_REGS
- KVM_GET_SREGS
- KVM_SET_SREGS
- KVM_RUN

For KVM_RUN, we will need the following exit reasons implemented:
- KVM_EXIT_IO
- KVM_EXIT_SHUTDOWN

From a MicroV point of view, we will need the following ABIs defined and implemented (the ABI is still in flux but should settle shortly)
- mv_id_op_version
- mv_handle_op_open_handle
- mv_handle_op_close_handle
- mv_pp_op_get_shared_page_gpa
- mv_pp_op_set_shared_page_gpa
- mv_vm_op_create_vm
- mv_vm_op_mmio_map
- mv_vp_op_create_vp
- mv_vps_op_create_vps
- mv_vps_op_reg_get_general
- mv_vps_op_reg_set_general
- mv_vps_op_reg_get_system
- mv_vps_op_reg_set_system
- mv_vps_op_run
- mv_vps_op_gva_to_gpa

**SHIM_INIT:** <br>
This will call mv_id_op_version and make sure the version is correct. If it is, it will call mv_handle_op_open_handle to get a handle. It will then, on each PP, call mv_pp_op_set_shared_page_gpa to set the GPA of the PP's shared page. This shared page will be used to pass non-register based arguments between MicroV and the shim. For example, mv_vps_op_run takes a structure, as there is more data than can git in the registers alone. The shared page is used for all of this. 

**SHIM_FINI:** <br>
Calls mv_handle_op_close_handle

**KVM_CREATE_VM:** <br>
Calls mv_vm_op_create_vm. This will return a VMID. The shim will have to create an FD for userspace software. Any time that FD is used, it will need to use the VMID associated with the FD for MicroV hypercalls. 

**KVM_CREATE_VCPU:** <br>
Calls mv_vp_op_create_vp and mv_vps_op_create_vps. MicroV has a VP and a VPS. Most of the time, you will just work with the VPS. For this first step, think of them as the same thing. These will return a VPID and a VPSID. The shim will have to create an FD for userspace software. Any time that FD is used, it will need to use the VPID or VPSID associated with the FD for MicroV hypercalls. 

**KVM_SET_USER_MEMORY_REGION:** <br>
Calls mv_vm_op_mmio_map. Will have to perform GVA to GPA conversions using virt_to_phys from the Linux kernel. DO NOT USE mv_vps_op_gva_to_gpa. That hypercall is only needed for integration testing. It should not be used by the shim unless we have to implement KVM_TRANSLATE in the future. This IOCTL might also have to break this one call into multiple hypercalls if it cannot be fit into a single hypercall. Also, this hypercall might perform a continuation as it is slow, so the IOCTL might have to handle this. 

**KVM_GET_VCPU_MMAP_SIZE:** <br>
Returns the size of the KVM_RUN struct. No hypercalls are needed for this. 

**KVM_GET_REGS:** <br>
Calls mv_vps_op_reg_get_general

**KVM_SET_REGS:** <br>
Calls mv_vps_op_reg_set_general

**KVM_SGET_REGS:** <br>
Calls mv_vps_op_reg_get_system

**KVM_SSET_REGS:** <br>
Calls mv_vps_op_reg_set_system

**KVM_RUN:** <br>
Calls mv_vps_op_run. This IOCTL will have to translate between MicroV's ABI and KVM's. MicroV will have something similar to KVM_EXIT_IO, but it will not have anything for KVM_EXIT_SHUTDOWN. KVM_EXIT_SHUTDOWN is a Linux specific thing that the shim will have to implement. 

