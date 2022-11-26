SmartBugs is controlled by settings that can be provided in configuration files and on the command line.
The values finally effective are determined as follows, in order of increasing precedence:
* built-in defaults; see the values commented out in [`site_cfg.yaml`](https://github.com/smartbugs/smartbugs/blob/sb2.0/site_cfg.yaml) or the source file [`sb.settings.__init__`](https://github.com/smartbugs/smartbugs/blob/6f7b299fcd2ba75e4d27d4b88941d78b4ed91b7e/sb/settings.py#L11-L26)
* [`site_cfg.yaml`](https://github.com/smartbugs/smartbugs/blob/sb2.0/site_cfg.yaml): config file with site defaults for all settings, overriding the built-in defaults
* project specific config file specified on the command line (option `-c`), overrides site and built-in defaults; see [`site_cfg.yaml`](https://github.com/smartbugs/smartbugs/blob/sb2.0/site_cfg.yaml) for an example of such a file.
* command line options as described below

# Command line options 

```
smartbugs [-c FILE] [-t TOOL [TOOL ...]] [-f PATTERN [PATTERN ...]] [--runtime]
          [--runid ID] [--overwrite] [--processes N] [--timeout N] [--cpu-quota N] [--mem-limit MEM]
          [--quiet] [--results DIR] [--logfile FILE] [--json] [--sarif]
          [--version] [-h]
```

## Input options

**`-c FILE`, `--configuration FILE`:** configuration file to process before command line options

If you need to run SmartBugs several times consistently with the same parameters, put them into a configuration file.
See [`site_cfg.yaml`](https://github.com/smartbugs/smartbugs/blob/sb2.0/site_cfg.yaml) for information on their format.

**`-t TOOL [TOOL ...]`, `--tools TOOL [TOOL ...]`:** tools to use for the analysis

**`-f PATTERN [PATTERN ...]`, `--files PATTERN [PATTERN ...]`:** contracts to analyse

**`--runtime`:** treat all `.hex` files as runtime bytecode

## Execution options

**`--runid ID`:** string identifying the run

 [default: ${YEAR}${MONTH}${DAY}_${HOUR}${MIN}]

**`--overwrite`:** delete old result and rerun the analysis

 [default: no]

**`--processes N`:** number of processes to run in parallel

 [default: 1]

**`--timeout N`:**

           timeout of each process in sec [default: none]

**`--cpu-quota N`:**

         cpu quota for docker images [default: none]

**`--mem-limit MEM`:**

       memory quota for docker images, like 512m or 1g [default:
                        none]

## Output options

**`--quiet`:** suppress output to console (stdout)

 [default: no]

**`--results DIR`:**  folder holding the results

 [default:
                        results/${TOOL}/${RUNID}/${FILENAME}]

**`--logfile FILE`:** file for log messages

 [default: results/logs/${RUNID}.log]

**`--json`:** parse output and write it to result.json

 [default: no]

**`--sarif`:** parse output and write it to result.json as well as result.sarif

 [default: no]

## Information options

**`--version`:** show the version number and exit

**`-h`, `--help`:** briefly describe all options and exit

