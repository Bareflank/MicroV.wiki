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
