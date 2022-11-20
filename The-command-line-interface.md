SmartBugs is controlled by configuration files and command line options, listed in the order of increasing precedence:
* built-in defaults
* `site_cfg.yaml`: config file with site defaults, overriding the built-in defaults
* project specific config file specified on the command line (option `-c`), overrides site and built-in defaults
* command line options

See `site_cfg.yaml` for information on configuration files. Initially, it is empty, showing the built-in defaults as comments.

# Command line options 

```
smartbugs [-c FILE] [-t TOOL [TOOL ...]] [-f PATTERN [PATTERN ...]]
          [--runtime] [--runid ID] [--overwrite] [--processes N] [--timeout N]
          [--cpu-quota N] [--mem-limit MEM] [--quiet] [--results DIR]
          [--logfile FILE] [--json] [--sarif] [--version] [-h]
```

