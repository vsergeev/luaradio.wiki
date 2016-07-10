# Project Roadmap

## Short-term

What's going into the next release, what's planned for the following release, and what's outstanding.

#### Next release

* 0.1.2
    * Installation changes
        * [x] Fix Mac OS X installation ([#21](../issues/21), [homebrew/#2665](https://github.com/Homebrew/homebrew-core/pull/2665))
            * [x] Fix version number scraping in Makefile to work out of the git tree
            * [x] Fix default installation paths in Makefile
    * Documentation changes
        * [x] Add contributing guide `CONTRIBUTING.md` ([#24](../issues/24))
        * [x] Add prerequisites to installation guide ([#25](../issues/25))

* 0.2.0
    * Block additions
        * [x] AirspySource ([#11](../issues/11))
        * [ ] HackRFSource ([#18](../issues/18))
        * [ ] SDRPlaySource ([#20](../issues/20))
    * Block changes
        * [x] Add proper close to RtlSdrSource ([#8](../issues/8))
    * Documentation changes
        * [ ] Add supported hardware document `docs/7.supported-hardware.md` ([#23](../issues/23))

#### Following release

* 0.3.0
    * Block additions
        * [ ] BladeRFSource ([#19](../issues/19))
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
    * Sinks
        * [ ] HackRFSink
        * [ ] BladeRFSink
        * [ ] Plotting sinks with better performance and better Mac OS X support.
        * [ ] Audio sink with better Mac OS X support.
    * More TBD...
* Block changes
    * [ ] Library acceleration of SignalSource
* Open issues
    * [ ] FFI path discovery on OS X ([#13](../issues/13))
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
    * [ ] Investigate options for improving IPC performance on BSD platforms.

TBD