SmartBugs provides a simple plugin system to easily add new analysis tools, based on Docker images. Tools distributed with SmartBugs normalize the their output, thus simplifying subsequent analysis of results.

## Adding a new tool
SmartBugs requires tools to be dockerized. To simplify the presentation, let's assume that we want to add the tool Mythril, version 0.23.5, for which we have a Docker image at [smartbugs/mythril:0.23.5](https://hub.docker.com/repository/docker/smartbugs/mythril). The tool can be added by following the steps described below. 

### 1. Create a new directory in `tools`
To simplify this task, you can simply copy the directory `templates/tools/template` to a new directory in `tools` (for example, `tools/mythril-0.23.5`)

### 2. Edit the file `config.yaml`
The first step is to configure the tool. You will have to define the following fields:

- `name`: The name of the tool.
- `version`: The version of the tool provided in the Docker image.
- `origin`: The URL of the tool (e.g., its GitHub repository). 
- `info`: A succinct description of the tool.
- `image`: The name of the Docker image providing the tool.
- `user`: TODO
- `bin`: The name of the folder containing the scripts that will start execution of the tool (you can refer to this folder as `$BIN`).
- `solidity`: Define this field if the tool accepts solidity code as input. You also have to provide two sub-fields:
  - `entrypoint`: The command that executes the tool.
  - `solc`: TODO
- `bytecode`: Define this field if the tool accepts bytecode as input. You also have to provide the sub-field:
  - `entrypoint`: The command that executes the tool.
- `runtime`: Define this field if the tool accepts runtime bytecode as input. You also have to provide the sub-field:
  - `entrypoint`: The command that executes the tool.

Here's an example of a `config.yaml` file:

```yaml
name: Mythril
version: 0.23.5
origin: https://github.com/ConsenSys/mythril
info: Mythril analyses EVM bytecode using symbolic analysis, taint analysis and control flow checking to detect a variety of security vulnerabilities.
image: smartbugs/mythril:0.23.5
user: 0
bin: scripts
solidity:
    entrypoint: "'$BIN/do_solidity' '$FILENAME' '$TIMEOUT' '$BIN'"
    solc: yes
bytecode:
    entrypoint: "'$BIN/do_bytecode' '$FILENAME' '$TIMEOUT'"
runtime:
    entrypoint: "'$BIN/do_runtime' '$FILENAME' '$TIMEOUT'"
```

### 3. Provide scripts that execute the tool
The final step is to provide scripts that execute the tool within the Docker image, as configured in the file `config.yaml` (in the `entrypoint` fields). To simplify the task, you can edit the scripts that are provided in the `scripts` directory.

Here's the example used to analyse Solidity source code using Mythril:

```
#!/bin/sh

FILENAME="$1"
TIMEOUT="$2"
BIN="$3"

export PATH="$BIN:$PATH"
chmod +x "$BIN/solc"

if [ "$TIMEOUT" -eq 0 ]; then
    /usr/local/bin/myth analyze -o json "$FILENAME"
else
    # TO = TIMEOUT * 80%
    # the remaining 20% are for mythril to finish
    TO=$(( (TIMEOUT*8+9)/10 ))
    /usr/local/bin/myth analyze --execution-timeout "$TO" -o json "$FILENAME"
fi
```

## Aliases
To create an alias for your tool, you just need to create a new directory with the alias name and a configuration file with the directory containing all the information. For example, suppose that we already have a tool configured in the folder `tools/mythril-0.23.5`. We can create the alias `mythril` for this tool by creating a new directory `tools/mythril` and with the following `config.yaml` file:

```
alias:
    - mythril-0.23.5
```