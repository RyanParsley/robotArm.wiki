Learning about rusty plastic robots in public.

## Resources
The potentiometer code was derived from [this example code](https://github.com/embassy-rs/embassy/blob/main/examples/rp/src/bin/adc.rs).

Robot arm hardware is based on [EEZYbotARM](http://www.eezyrobots.it/eba_mk1.html)

## Things to Research
This is a big wad of stuff I don't understand:
```
bind_interrupts!(struct Irqs {
    ADC_IRQ_FIFO => InterruptHandler;
});
```
### What is Irqs?
### What purpose does `bind_interrupts` serve?
