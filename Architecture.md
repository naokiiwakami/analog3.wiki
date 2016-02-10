The architecture of Analog3 synth system is illustrated as below.

![](https://dl.dropboxusercontent.com/u/26029789/analog3/a3_architecture.svg)

Core of the system is NetSynth. This component communicates with hardware modules and serves their software images. There are two types of module images; physical and logical.  A physical module image is a direct translation of a hardware module.  A hardware module has its descriptor that informs what parameters are available to control the module.  Each parameter is directly mapped into a parameter in a physical component image.  An example of physical component is 'LFO'.  An LFO hardware controller has frequency and output waveform as parameters.  Corresponding physical component image also has frequency and waveform parameters.

Parameters in logical components are defined in a different way.  A logical component parameter has links to physical parameters and modify them by a single parameters, namely logical parameter value.  A simple use case of logical parameters is a polyphonic setup.  When you make a four voice setup, you need four oscillators.  Each oscillator has a frequency parameter.  When you control "frequency" of this collection of oscillators, all parameters have to be modified in synchronous manner by a single control parameter.  A logical component/parameter is useful here.  You can define such a control parameter as follows:

    logical_osc.freq = {
        physical_osc_1.freq = value;
        physical_osc_2.freq = value;
        physical_osc_3.freq = value;
        physical_osc_4.freq = value;
    };

The NetSynth is a server and does not have any capability of initiating parameter modifications.  Instead, it provides methods for parameter reads/writes that are called by front-end processors.

Front-end processors are user interfaces for "playing" synthesizer.  These are "synth panels" in short.

Notify server is used for keeping viewers updated.  Viewers subscribe for parameters they are interested in.  NetSynth publishes a parameter change for the notify server.  The notify server then sends notifications to the subscribers of the parameter/topic.