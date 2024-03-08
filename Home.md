Learning about rusty plastic robots in public.

## Next Actions
- learn how to drive a servo with embassy
- I'll use PWM, but will I use it directly or is there a lib/crate/utility to simplify the process?
- learn how to serve up a web interface on the pico w
- learn more about OTA firmware updates
- write code to move a servo based on the potentiometer values

## Resources
- [ADC example code (embassy source)](https://github.com/embassy-rs/embassy/blob/main/examples/rp/src/bin/adc.rs).
- [Peripheral Trait (embassy docs)](https://docs.embassy.dev/embassy-rp/git/rp2040/trait.Peripheral.html)
- [EEZYbotARM](http://www.eezyrobots.it/eba_mk1.html)
- [What is PIO (raspberrypi.com)](https://www.raspberrypi.com/news/what-is-pio/)
- [What is Programmable I/O on Raspberry Pi Pico? (hackspace)](https://hackspace.raspberrypi.com/articles/what-is-programmable-i-o-on-raspberry-pi-pico).

## Things to Research
This is a big wad of stuff I don't understand:
```
bind_interrupts!(struct Irqs {
    ADC_IRQ_FIFO => InterruptHandler;
});
```
### What is that `bind_interrupts` macro about?
> This defines the right interrupt handlers, and creates a unit struct (like `struct Irqs;`)
> and implements the right [`Binding`]s for it. You can pass this struct to drivers to
> prove at compile-time that the right interrupts have been bound.
—[embassy source](https://github.com/embassy-rs/embassy/blob/b2d236ee390081ec6aeef1a27da06098f9febbf9/embassy-stm32/src/lib.rs#L101C5-L103C69)

### What is Irqs?
The [struct](https://docs.embassy.dev/embassy-rp/git/rp2040/pio/struct.Irq.html) says: 
>Type representing a PIO interrupt

#### Ok, but what is PIO?
[PIO](https://www.raspberrypi.com/news/what-is-pio/) is a standardized way to communicate with tech that doesn't support protocols such as SPI and I2C. It's a more formalized and performant means of [bit banging](https://en.wikipedia.org/wiki/Bit_banging). The "What is PIO" video went so far as to call out PIO is good for controlling robot arms. Sounds like I need to follow up and read [this hackspace] article(https://hackspace.raspberrypi.com/articles/what-is-programmable-i-o-on-raspberry-pi-pico).

### What purpose does `bind_interrupts` serve?
