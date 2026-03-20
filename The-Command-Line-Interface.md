SmartBugs is controlled by settings that can be provided in configuration files and on the command line.
The values finally effective are determined as follows, in order of increasing precedence:
* built-in defaults; see the values commented out in [`site_cfg.yaml`](https://github.com/smartbugs/smartbugs/blob/master/site_cfg.yaml) or in the source file [`sb.settings.__init__`](https://github.com/smartbugs/smartbugs/blob/master/sb/settings.py#L11-L26)
* [`site_cfg.yaml`](https://github.com/smartbugs/smartbugs/blob/master/site_cfg.yaml): config file with site defaults for all settings, overriding the built-in defaults
* project specific config file specified on the command line (option `-c`), overrides site and built-in defaults; see [`site_cfg.yaml`](https://github.com/smartbugs/smartbugs/blob/master/site_cfg.yaml) for an example of such a file.
* command line options as described below

# Command line options 

```
smartbugs [-c FILE] [-t TOOL [TOOL ...]] [-f PATTERN [PATTERN ...]] [--main] [--runtime]
          [--processes N] [--timeout N] [--cpu-quota N] [--mem-limit MEM]
          [--runid ID] [--results DIR] [--log FILE] [--overwrite] [--json] [--sarif] [--quiet] 
          [--version] [-h]
```

## Input options

**`-c FILE`, `--configuration FILE`** 
If you need to run SmartBugs several times consistently with the same arguments, put them into a configuration file instead of retyping them on the command line.
The values specified in `FILE` override the built-in and site defaults, but are overridden by command-line options.
See [`site_cfg.yaml`](https://github.com/smartbugs/smartbugs/blob/master/site_cfg.yaml) for an example of such a file.

**`-t TOOL [TOOL ...]`, `--tools TOOL [TOOL ...]`** Tools to use for the analysis. The values admissible for `TOOL` are the names of all sub-directories in the [tools folder](https://github.com/smartbugs/smartbugs/tree/master/tools) that contain a file `config.yaml`. These are:

`all` (alias for all tools in their latest version), `confuzzius`, `conkas`, `ethainter`, `ethor`, `honeybadger`, `madmax`, `maian`, `manticore` (alias for `manticore-0.3.7`), `mythril` (alias for `mythril-0.23.15`), `mythril-0.23.5`, `osiris`, `oyente`, `pakala`, `securify`, `sfuzz`, `slither`, `smartcheck`, `solhint` (alias for `solhint-3.3.8`), `solhint-2.1.0`, `teether`, and `vandal`.

Each tool offers one or more of the following operation modes:

* *Solidity mode* for analysing source files written in the Solidity language. Triggered by files with the extension `.sol`.

* *runtime mode* for analysing the bytecode stored on the chain. Triggered by files with the extension `.rt.hex`, or by files with the extension `.hex` if the option `--runtime` has been specified. Hex files have to contain a single line with an even number of hex digits (lower or upper case).

* *bytecode mode* for starting the analysis from the bytecode used to deploy the contract to the chain. Triggered by files with the extension `.hex` that do not trigger runtime mode. In other words, this mode is only used if `--runtime` is not specified and if the filename ends with `.hex` but not `.rt.hex`. Hex files have to contain a single line with an even number of hex digits (lower or upper case).


**`-f PATTERN [PATTERN ...]`, `--files PATTERN [PATTERN ...]`:** specification of the files to analyse. Any occurrence of `$HOME` or `${HOME}` in `PATTERN` is replaced by the home directory of the current user. `PATTERN` is either a filename ending with `.sbd` or a glob pattern. An`sbd` file (**s**mart**b**ugs **d**ataset) contains a list of files to analyse, one per line. Glob patterns may contain `*` (matching any sequence of characters except path separators), `**` (matching any sequence including path separators), `?` (matching a single character), and `[...]` (matching a single character from the given range). Glob patterns and `sbd` files may be prefixed with a path separated by a colon, see further down for an explanation. From the files listed in the `sbd` file or selected by the glob patterns, only those with names ending in `.sol` and `.hex` will be taken into account, according to the operation modes specified with the `--tools` option. Examples of glob patterns:

`samples/*`: selects all files (`sol` and `hex`) in the local folder `samples`, but not in its subfolders

`$HOME/samples/**/*.sol`: select all Solidity files in `samples` and its subdirectories, with `samples` located in the user's home directory.

Put quotes around `PATTERN`, otherwise your shell may interpret the wildcards and the `$HOME` variable, which may or may not have the desired effect.

**PATTERNs containing a colon:** If a pattern is prefixed by a path and a colon, the colon is interpreted as a path separator while searching for files, but in the analysis results, the filenames will be displayed without the prefix. This way, personal information like the home directory or the project structure outside the dataset remains hidden. When prefixing an `sbd` file in this way, the prefix will be prepended to each line in the `sbd` file (unless the line contains an absolute path). *Path prefixes can only be used with Python 3.10 or later.* Examples:

`/home/peter/smartbugs:samples/*`: selects all files (`sol` and `hex`) in the folder `/home/peter/smartbugs/samples`. In the output, the files will appear with the path `samples/` only.

`/home/peter/smartbugs/samples:/tmp/dataset.sbd`: If `/tmp/dataset.sbd` contains the lines `a.sol` and `b.hex`, then SmartBugs will analyse the files `/home/peter/smartbugs/samples/a.sol` and `/home/peter/smartbugs/samples/b.hex`, but will display them in the output just as `a.sol` and `b.hex` (as listed in `/tmp/dataset.sbd`).

**`--main`:** When in Solidity mode, analyse only the main contract. The main contract is determined by the name of the Solidity file. E.g., the main contract of a file `BecToken.sol` is `BecToken`. If there is no such contract, SmartBugs will raise an error. Without the option `--main`, or if the tool does not support the analysis of single contracts, all contracts in the Solidity file will be analysed. The following tools support the option: `confuzzius`, `conkas`, `honeybadger`, `maian`, `mythril`, `osiris`, `oyente`, `sfuzz`.

**`--runtime`:** treat all `.hex` files as runtime bytecode; see the discussion of operation modes with the `--tools` option above.

## Execution options

**`--processes N`:** number of processes to run in parallel (default: one).

**`--timeout N`:** timeout for each task in seconds, no default. If no timeout is specified, SmartBugs waits for the tools to finish by themselves. Some have builtin timeouts, some run until completion.

**`--cpu-quota N`:** cpu quota for docker containers, no default. `N` is a positive integer, with `100000` corresponding to a single CPU, `150000` to 1.5 CPUs etc. See the ['--cpu-quota' option when running Docker containers](https://docs.docker.com/config/containers/resource_constraints/) for more information.

**`--mem-limit MEM`:** memory limit for docker containers, no default. `MEM` is a positive integer followed by `k` (kilobytes), `m` (megabytes) or `g` (gigabytes).  See the ['--memory' option when running Docker containers](https://docs.docker.com/config/containers/resource_constraints/) for more information.

**`--network NETWORK`:** by default, containers are isolated using the docker option `--network none`. This is advisable from the point of security and efficiency. On the one hand, the processes in the container should not be able transfer information to the outside, maybe maliciously, on the other hand we want to avoid an excessive network load when doing a bulk analysis. As an example, the tool in the container may want to download the Solidity compiler with every new file it analyses; note that SmartBugs can be configured to provide a suitable compiler (see [the option `solc` in the tool configuration file](https://github.com/smartbugs/smartbugs/wiki/Adding-new-analysis-tools#2-edit-the-file-configyaml)). For possible values of `NETWORK` see the ['--network' option when running Docker containers](https://docs.docker.com/engine/network/).

**`--continue-on-errors`:** SmartBugs proceeds in two phases. In the first, it assembles tasks (each consisting of a single tool and a single file to analyse). In the second, the tasks are actually executed (the tool is run on the file). SmartBugs always completes the first phase, to report as many errors in one sweep as possible, like missing Solidity pragmas. Normally, errors in the first phase prevent SmartBugs from entering the second phase, to allow you to fix the errors. With the flag `--continue-on-errors` specified, SmartBugs reports the errors but continues with the second phase, skipping faulty tasks.

## Output options

**`--runid ID`:** `ID` is a string identifying the run, and can be accessed as `${RUNID}` in the paths for the results (see the options `--results` and `--logfile` below). Its main purpose is to separate the output of different runs. Using the same id for several runs may be useful when continuing the analysis after an interruption. The default id is `${YEAR}${MONTH}${DAY}_${HOUR}${MIN}`, with the variables replaced by the date and time of the run; hence, the default ids look like `20221102_1600` and differ for runs started at least one minute apart. Further variables that may be used are `$SEC` (seconds), `$ZONE` (time zone), `$PID` (process id), `$HOME` (path to home directory of current user), `$SBVERSION` (SmartBugs version), and `$SBHOME` (directory of SmartBugs installation). Path separators (`/` for Unix/Linux) in the run id will result in additional directories. E.g., `${YEAR}${MONTH}${DAY}/${HOUR}${MIN}` is similar to the default, except that it introduces a separate directory level for the date. Enclose `ID` in single quotes to prevent the shell from interpreting variables.

**`--results DIR`:**  `DIR` is a string specifying the output folders for the results (default `results/${TOOL}/${RUNID}/${FILENAME}`). In addition to the variables described with the `--runid` option above, `DIR` may contain `$RUNID` (holding the run id), `$TOOL` (tool identifier like in the `--tools` option), `$MODE` (operation mode `solidity`, `bytecode`, or `runtime`), `$ABSDIR` (absolute path of the directory containing the file analysed), `$RELDIR` (relative path of the directory containing the file analysed), `$FILENAME` (name of file analysed), `$FILEBASE` (name of file analysed, without extension) and `$FILEEXT` (extension of the file analysed, i.e., `sol` or `hex`). Use braces to delimit the name of variables; otherwise any letters, digits and underscores following the name will be considered as part of the name. Enclose `DIR` in single quotes to prevent the shell from interpreting variables. SmartBugs disambiguates result directories: If the specification leads to the same results directory for several input files, SmartBugs issues a warning and appends `_N` for some appropriate number `N`. Examples:

`results/$TOOL/$RUNID/$FILENAME`: The results will be put into a local folder `results`, organized first by tool, then by run, and finally by the name of the analysed file. This is the default.

`results/$RELDIR/$FILENAME/$RUNID/$TOOL`: In the local folder `results`, the directory structure of the input files is mirrored, with a directory for every input file. In it, there will be a folder for every run, with the results separated by tool.

`$ABSDIR/$RUNID/$FILENAME/$TOOL`: The analysis results will be placed into the folder of the input file, organized by run, filename, and tool.

**`--log FILE`:** `FILE` is a string specifying the file for log messages, default `results/logs/${RUNID}.log`. In addition to the variables described with the `--runid` option above, `FILE` may contain `$RUNID` (holding the run id). Enclose `FILE` in single quotes to prevent the shell from interpreting variables.

**`--overwrite`:** overwrite the results of a previous analysis. Normally, SmartBugs skips a task if the destination folder is already occupied by results, and appends its messages to the logfile, it it already exists. With this option, the results will be erased and the task re-executed, and any existing log file will be overwritten. Note that this only applies to analysis results of an identical task. SmartBugs never deletes results pertaining to another contract or generated by a different tool (or by the same tool in a different mode of operation).

**`--json`:** parse output and write it to result.json (default: no parsing, no `json` file)

**`--sarif`:** parse output and write it to result.json as well as result.sarif (default: no parsing, no `json` and `sarif` file)

**`--quiet`:** suppress output to console (stdout)


## Information options

**`--version`:** show the version number and exit

**`-h`, `--help`:** briefly describe all options and exit

**`--debug`:** write debug information to stdout

