Learning about rusty plastic robots in public.

## Next Actions
- learn how to drive a servo with embassy
- I'll use PWM, but will I use it directly or is there a lib/crate/utility to simplify the process?
- learn how to serve up a web interface on the pico w
- learn more about OTA firmware updates
- write code to move a servo based on the potentiometer values

## Resources
- [ADC example code](https://github.com/embassy-rs/embassy/blob/main/examples/rp/src/bin/adc.rs).
- [Peripheral Trait](https://docs.embassy.dev/embassy-rp/git/rp2040/trait.Peripheral.html)
- [EEZYbotARM](http://www.eezyrobots.it/eba_mk1.html)

## Things to Research
This is a big wad of stuff I don't understand:
```
bind_interrupts!(struct Irqs {
    ADC_IRQ_FIFO => InterruptHandler;
});
```
### What is Irqs?
### What purpose does `bind_interrupts` serve?
