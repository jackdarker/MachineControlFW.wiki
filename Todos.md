# Todos
* move as much as possible from Machine1 to MCF
* create manual mode demo-page
* add more classes/interface to framework: Safety, DAQ, CAN&LIN, Powersupply, DMM, PLC-IO

* find a way to recompile automatic-mode without having to terminate whole application
=> the main issue here is that you can NOT unload a DLL from App-domain, you have to terminate the whole App-Domain.
One solution would be to put Automatic into its own Application, but then we would need some special way to communicate between GUI <> automatic