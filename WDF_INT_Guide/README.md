# KMDF interrupt lifecycle: 
## Summary

- A `WDFINTERRUPT` object being created, or its resource being visible, does **not** mean the interrupt is connected.
- `EvtDevicePrepareHardware`: the resource is only *held*. The ISR cannot enter.
- `EvtDeviceD0Entry`: D0 is where the interrupt starts. On the normal start path the ISR is still not connected while this callback runs.
- `EvtInterruptEnable` is **only a callback**. The system-level connect/enable happens *before* the framework calls it. The callback exists so the driver can program the *device-side* mask.
- Between "framework connected the ISR" and "`EvtInterruptEnable` ran" there is a short window in which the ISR may be called. Keep the ISR defensive.

## Correct callback sequence

Power up:

```
EvtDevicePrepareHardware            resources held, WDFINTERRUPT may be created here, NOT connected
        |
EvtDeviceD0Entry                    still NOT connected on the normal start path
        |
framework registers/connects ISR    system-level connect + enable (D0 path)
        |
EvtInterruptEnable                  callback, framework holds the interrupt lock
        |
EvtDeviceD0EntryPostInterruptsEnabled
```

Power down:

```
EvtDeviceD0ExitPreInterruptsDisabled
        |
EvtInterruptDisable                 callback, called before EvtDeviceD0Exit
        |
EvtDeviceD0Exit
```

Originally, the 'evtInterruptEnable' is a callback to enable device-side interrupt (like register-cfg). The common misuse lies that regarding 'CreateInterrupt' as the ISR/CALLBACKS are linked to real FIQ/EXTI.


It's of responsible by D0/Power, or you call the 'WDFInterruptEnable' explicitly. **So please don't write any codes depending ISR on 'PrepareHardware/D0Entry'**.

<img width="968" height="327" alt="image" src="https://github.com/user-attachments/assets/867a4b66-be12-45ce-8d2b-83ac1c1eff53" />

## Sample
ISR become valid after the EvtDevicePrepareHardware & EvtDeviceD0Entry returns.
```c
2: kd> gu
oemTouch: // PrepareHardware 
9259c49c 4604     mov         r4,r0
2: kd> gu
Wdf01000!FxPkgPnp::PnpPrepareHardware+0x8a:
84d1c96e 4605     mov         r5,r0
2: kd> gu
Wdf01000!FxPkgPnp::PnpEventHardwareAvailable+0x2a:
84d1c7ba 2800     cmp         r0,#0

// WPF D0 ends here
2: kd> gu
oemTouch: // D0Entry
9259c200 4605     mov         r5,r0
2: kd> gu
Wdf01000!FxPkgPnp::PowerD0Starting+0x26:
84d283aa 2800     cmp         r0,#0
2: kd> gu
Wdf01000!FxPkgPnp::PowerEnterNewState+0xb8:
84d0fc84 4605     mov         r5,r0
2: kd> gu
Wdf01000!FxPkgPnp::PowerProcessEventInner+0x9c:
84d0ddcc e7bb     b           Wdf01000!FxPkgPnp::PowerProcessEventInner+0x16 (84d0dd46)
3: kd> gu
Wdf01000!FxPkgPnp::PowerProcessEvent+0xc6:
84d0dcf2 f50570a2 add         r0,r5,#0x144
3: kd> gu
Wdf01000!FxPkgPnp::NotPowerPolOwnerStarting+0xc:
84d19f70 f2405099 mov         r0,#0x599
3: kd> gu
Wdf01000!FxPkgPnp::NotPowerPolicyOwnerEnterNewState+0x90:
84d19f08 4605     mov         r5,r0
3: kd> gu
Wdf01000!FxPkgPnp::PowerPolicyProcessEventInner+0x1f2:
84d0fa0e e7ba     b           Wdf01000!FxPkgPnp::PowerPolicyProcessEventInner+0x16a (84d0f986)
3: kd> gu
Wdf01000!FxPkgPnp::PowerPolicyProcessEvent+0xca:
84d0e73a 2300     movs        r3,#0
3: kd> gu
Wdf01000!FxPkgPnp::PnpEventHardwareAvailable+0x52:
84d1c7e2 f44f709d mov         r0,#0x13A
3: kd> gu
Wdf01000!FxPkgPnp::PnpEnterNewState+0xa4:
84d1c6d4 4605     mov         r5,r0

// INT execute
3: kd> gu
Breakpoint 0 hit at 'oemTouch'
0: kd> gu
Wdf01000!FxInterrupt::_InterruptThunk+0x7e:
84d0df1a 4605     mov         r5,r0
1: kd> gu
nt!KiCallInterruptServiceRoutine+0x1a:
814d24f6 4680     mov         r8,r0
1: kd> gu
nt!KiInvokeInterruptServiceRoutine+0x84:
814d2458 4680     mov         r8,r0
1: kd> gu
nt!KiInterruptDispatchCommon+0x12c:
814d216c 2302     movs        r3,#2
1: kd> gu
nt!IopPassiveInterruptWorker+0x9e:
814d1dba f8d93000 ldr         r3,[r9]
```
