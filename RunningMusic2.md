# Running the code

You can view the compiled in plugins by executing the code without any parameters, i.e. by calling
```
$ ./monofonIC
```

This will not create any other output. To actually run the code, you need to specify the configuration file you want to use (and whose contents [are explained here](https://github.com/cosmo-sims/monofonIC/wiki/ConfigurationFile)) by running
```
$ ./monofonIC ../example.conf
```

If you want to run on a distributed memory machine, you need to execute the code through the batch system or by calling it with `mpirun`, e.g.
```
$ mpirun -np 16 ./monofonIC <path to config file>
```

It will then run with 16 tasks times the number of threads per task specified in the config file.