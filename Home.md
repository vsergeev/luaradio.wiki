# Project Roadmap

## Short-term

What's going into the next release, what's planned for the following release, and what's outstanding.

#### Next release

* 0.2.0
    * Block additions
        * [x] AirspySource ([#11](../issues/11))
        * [x] HackRFSource ([#18](../issues/18))
        * [x] SDRPlaySource ([#20](../issues/20))
    * Block changes
        * [x] Add proper close to RtlSdrSource ([#8](../issues/8))
    * Documentation changes
        * [x] Add supported hardware document `docs/7.supported-hardware.md` ([#23](../issues/23))

#### Following release

* 0.3.0
    * Block additions
        * [ ] AGCBlock ([#10](../issues/10))
        * [ ] SquelchBlock ([#9](../issues/9))
        * [x] VaricodeDecoderBlock
    * Composite additions
        * [x] BPSK31Receiver
    * C API changes
        * [ ] Add traceback reporting to C API ([#7](../issues/7))
    * Installation changes
        * [ ] Add Debian package and PPA ([#12](../issues/12))

#### Outstanding

* Blocks wanted
    * Sources
        * [ ] BladeRFSource ([#19](../issues/19))
        * [ ] SoapySDRSource ([#28](../issues/28))
        * [ ] PulseAudioSource
    * Sinks
        * [ ] :exclamation: Plotting sinks with better stability, performance, and Mac OS X support. ([#26](../issues/26))
        * [ ] HackRFSink
        * [ ] SoapySDRSink ([#28](../issues/28))
        * [ ] BladeRFSink
        * [ ] Audio sink with better Mac OS X support.
    * Signal
        * [ ] Polyphase FIR Decimator
        * [ ] Polyphase FIR Interpolator
        * [ ] FFT FIR filter
    * Composites
        * [ ] AMModulator
        * [ ] NBFMModulator
        * [ ] BPSK31Modulator
* Block changes
    * [ ] Library acceleration of SignalSource
* Open issues
    * [ ] FFI library paths on OS X ([#13](../issues/13))
* Unit tests
    * [ ] Add PLLBlock unit test ([#6](../issues/6))
* Core changes
    * [ ] Prune references in running block to reduce memory footprint after fork core enhancement ([#3](../issues/3))
    * [ ] Add type validation for aliased ports in compositions core enhancement ([#4](../issues/4))
    * [ ] Add support for type copying from input to output ports in type signature core enhancement ([#5](../issues/5))

## Long-term

What large infrastructure changes are planned and what is the general direction of the project.

* Infrastructure changes
    * [ ] Add API for asynchronous control messages.
    * [ ] Improve IPC performance on BSD platforms (investigate need first).

TBD