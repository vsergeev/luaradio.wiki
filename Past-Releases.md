# Past Releases

* 0.6.0
    * Block additions
        * [ ] JSONSource
        * [ ] NetworkClientSource
        * [ ] NetworkServerSource
        * [ ] NetworkClientSink
        * [ ] NetworkClientSource

* 0.5.0
    * Block additions
        * [x] UHDSource
        * [x] UHDSink

* 0.4.0
    * Block additions
        * [x] PulseAudioSource ([#32](../issues/32))
        * [x] DeinterleaveBlock
        * [x] InterleaveBlock
        * [x] HackRFSink ([#33](../issues/33))
        * [x] SoapySDRSource ([#28](../issues/28))
        * [x] SoapySDRSink ([#28](../issues/28))
        * [x] FFT FIR filter ([#34](../issues/34))
    * Core changes
        * [x] Improve error message when write fails to a crashed downstream block ([#30](../issues/30))

* 0.3.0
    * Block additions
        * [x] AGCBlock ([#10](../issues/10))
        * [x] SquelchBlock ([#9](../issues/9))
        * [x] VaricodeDecoderBlock
    * Composite additions
        * [x] BPSK31Receiver
    * C API changes
        * [x] Add traceback reporting to C API ([#7](../issues/7))
    * Installation changes
        * [x] Add Debian package and PPA ([#12](../issues/12))

* 0.2.0
    * Block additions
        * [x] AirspySource ([#11](../issues/11))
        * [x] HackRFSource ([#18](../issues/18))
        * [x] SDRplaySource ([#20](../issues/20))
    * Block changes
        * [x] Add proper close to RtlSdrSource ([#8](../issues/8))
    * Documentation changes
        * [x] Add supported hardware document `docs/7.supported-hardware.md` ([#23](../issues/23))

* 0.1.2
    * Installation changes
        * [x] Fix Mac OS X installation ([#21](../issues/21), [homebrew/#2665](https://github.com/Homebrew/homebrew-core/pull/2665))
            * [x] Fix version number scraping in Makefile to work out of the git tree
            * [x] Fix default installation paths in Makefile
    * Documentation changes
        * [x] Add contributing guide `CONTRIBUTING.md` ([#24](../issues/24))
        * [x] Add prerequisites to installation guide ([#25](../issues/25))