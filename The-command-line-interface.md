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

**`-c FILE`, `--configuration FILE`** 
If you need to run SmartBugs several times consistently with the same arguments, put them into a configuration file instead of retyping them on the command line.
The values specified in `FILE` override the built-in and site defaults, but are overridden by command-line options.
See [`site_cfg.yaml`](https://github.com/smartbugs/smartbugs/blob/sb2.0/site_cfg.yaml) for an example of such a file.

**`-t TOOL [TOOL ...]`, `--tools TOOL [TOOL ...]`** Tools to use for the analysis. The values admissible for `TOOL` are the names of all sub-directories in the [tools folder](https://github.com/smartbugs/smartbugs/tree/sb2.0/tools) that contain a file `config.yaml`. At the time of writing, these are `all` (alias for all tools), `conkas`, `ethainter`, `ethor`, `honeybadger`, `madmax`, `maian`, `manticore` (alias for `manticore-0.3.7`), `mythril` (alias for `mythril-0.23.5`), `osiris`, `oyente`, `pakala`, `securify`, `slither`, `smartcheck`, `solhint`, `teether`, and `vandal`. Each tool offers one or more of the following operation modes:

*solidity mode* for analysing source files written in the Solidity language. Applies to files with the extension `.sol`.

*runtime mode* for analysing the bytecode stored on the chain. Applies to files with the extension `.rt.hex`, or to all files with the extension `.hex` if you specify the option `--runtime`.

*bytecode mode* for analysing the bytecode used to deploy code to the chain. Applies to files with the extension `.hex` that do not trigger runtime mode. In other words, this mode is only used if `--runtime` is not specified and if the filename ends with `.hex` but not `.rt.hex`.


**`-f PATTERN [PATTERN ...]`, `--files PATTERN [PATTERN ...]`:** specification of the files to analyse. `PATTERN` is either a filename ending with `.txt` or a glob pattern (put the pattern under quotes unless you want your shell to interpret the wildcards). `txt` files are supposed to contain a list of files to analyse, one per line. Glob patterns may contain `*` (matching any sequence of characters except path separators), `**` (matching any sequence including path separators), `?` (matching a single character), and `[...]` (matching a single character from the given range). Patterns and `txt` files may be prefixed with a path separated by a colon, see further down for an explanation. From the files in the `txt` file or selected by the glob patterns, only those with names ending in `.sol` and `.hex` will be taken into account, according to the operation modes described with the `--tools` option. Some examples of glob patterns:

`samples/*`: selects all files (`sol` and `hex`) in the local folder `samples`, but not in its subfolders

`samples/**/*.sol`: select all Solidity files in `samples` and its subdirectories

*Path prefixes separated by a colon:* If a pattern is prefixed by a path and a colon, the colon is interpreted as a path separator while searching for files, but in the analysis results, the filenames will be displayed without the prefix. This way, personal information like the home directory or the project structure outside the dataset remains hidden. When prefixing a `txt` file in this way, the prefix will be prepended to each line in the `txt` file (unless the line contains an absolute path). Examples:

`/home/peter/smartbugs:samples/*`: selects all files (`sol` and `hex`) in the folder `/home/peter/smartbugs/samples`. In the output, the files will appear with the path `samples/...` only.

`/home/peter/smartbugs/samples:dataset.txt`: If `dataset.txt` contains the lines `a.sol` and `b.hex`, then SmartBugs will analyze the files `/home/peter/smartbugs/samples/a.sol` and `/home/peter/smartbugs/samples/b.hex`, but will display them in the output just as `a.sol` and `b.hex`.

**`--runtime`:** treat all `.hex` files as runtime bytecode; see the discussion of operation modes with the `--tools` option above.

## Execution options

**`--runid ID`:** `ID` is a string identifying the run and may be used for the construction of paths and filenames (like in the `--results` option below), in order to separate the output of different runs. Identical ids for several runs are useful when continuing an interrupted run. The default is `${YEAR}${MONTH}${DAY}_${HOUR}${MIN}`, with the variables being replaced by the date and time of the run; hence, the default results in ids like `20221102_1600` that differ for runs started at least one second apart. Further variables to use are `$SEC` (seconds), `$ZONE` (time zone), `$PID` (process id), `$HOME` (home dir of current user), `$SBVERSION` (SmartBugs version), `$SBHOME` (directory of SmartBugs installation). Path separators (`/` for Unix/Linux) in the run id will result in additional directories. Examples:

`${YEAR}${MONTH}${DAY}/${HOUR}${MIN}` behaves similar to the default, except that it introduces a separate directory level for the date.

`test` 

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

