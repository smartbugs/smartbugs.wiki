All it takes to add a new analysis tool to SmartBugs is a **Docker image** and a **config file** telling SmartBugs how to interact with it. Optionally, you can also provide a **Python script** that transforms the tool output into a unified format such that you can process the data of all tools in a uniform manner.

## Adding a new tool

We illustrate the procedure by adding the tool Mythril, version 0.23.5, for which we have a Docker image at [smartbugs/mythril:0.23.5](https://hub.docker.com/repository/docker/smartbugs/mythril).

### 1. Create a new directory in `tools`

Choose an identifier for the new tool, say `mythril-0.23.5`. This is how SmartBugs will refer to the tool. To simplify the setup, copy the provided template to a directory `mythril-0.23.5` in the `tools` folder of the installation. 

```console
cp -r templates/tools/template tools/mythril-0.23.5
```
### 2. Edit the file `config.yaml`

In `tools/mythril-0.23.5`, modify the file `config.yaml`.
At a minimum, you have to specify the field `image` and at least one of the sections `solidity`, `bytecode` and `runtime`, depending on whether the tool processes Solidity source code, deployment bytecode, and/or runtime (deployed) code. Each of the general fields applies to all sections, but is overridden by an identically named field within a section.

- `name`: The name of the tool.
- `version`: The version of the tool provided in the Docker image.
- `origin`: The URL of the tool (e.g., its GitHub repository). 
- `info`: A succinct description of the tool.
- `image`: The name of the Docker image providing the tool.
- `network`: A string handed over to the docker container as the value of the option `--network`. The default is the string `"none"`, which means that the docker container runs isolated from any external network, only with the loopback device enabled. If this doesn't work for some reason, try `network: bridge`, which connects the container to the host's network. Granting the container network access has two disadvantages: (1) there is a security risk, as the tool may transmit information about the files it analyses, and (2) during a bulk analysis, the tool may cause excessive network traffic, as every task starts a new container. Among the reasons, why a container may want to reach the internet, are: (1) checking whether a newer version of the tool is available (can be deactivated for most tools), (2) the tool wants to download an appropriate Solidity compiler (can be avoided in most cases with the `solc` option below).
- `env`: A string listing environment variables, separated by space or comma, that will be available within the Docker container. Use it for configuration details that should be adaptable for every SmartBugs run, instead of being hard-wired in `config.yaml` or the Docker container. The environment is part of the `docker run` command and is logged in the result JSON. For secret values (such as API keys), use `envsecret` below.
- `envsecret`: Like `env`, except that for the variables listed here, the values will be replaced by strings of the form `secret_HHHH` when logging the environment, where `HHHH` are four hex digits derived from the SHA256 hash of the value. `HHHH` still allows you to reconstruct the original value provided you know it is from a small candidate set (use `sb.utils.hide` to map candidates to `secret_HHHH` strings), but does not allow for a reconstruction without knowing the set. If an environment variables is listed in both, `env` and `envsecret`, the latter takes precedence.
- `bin`: The name of a folder with scripts that will be available in the Docker container. In the `entrypoint`s below, you can refer to this folder as `$BIN`, to start e.g. a script.
- `solidity`: Define this field if the tool accepts solidity code as input. You also have to provide two sub-fields:
  - `entrypoint`: The command that executes the tool.
  - `solc`: Set this flag (`solc: yes`) if you want SmartBugs to copy a solc compiler matching the contract currently processed into the container, into a folder that you can reference in the `entrypoint`s below as `$BIN`.
- `bytecode`: Define this field if the tool accepts deployment bytecode as input. You also have to provide the sub-field:
  - `entrypoint`: The command that executes the tool.
- `runtime`: Define this field if the tool accepts runtime bytecode as input. You also have to provide the sub-field:
  - `entrypoint`: The command that executes the tool.

Here's an example of a `config.yaml` file:

```yaml
name: Mythril
version: "0.23.5"
origin: https://github.com/ConsenSys/mythril
info: Mythril analyses EVM bytecode using symbolic analysis, taint analysis and control flow checking to detect a variety of security vulnerabilities.
image: smartbugs/mythril:0.23.5
bin: scripts
solidity:
    entrypoint: "'$BIN/do_solidity' '$FILENAME' '$TIMEOUT' '$BIN'"
    solc: yes
bytecode:
    entrypoint: "'$BIN/do_bytecode' '$FILENAME' '$TIMEOUT'"
runtime:
    entrypoint: "'$BIN/do_runtime' '$FILENAME' '$TIMEOUT'"
```

For an example of the usage of `env` and `envsecret`, see `tools/gptscan/config.yaml`.


### 3. Provide scripts that execute the tool
The final step before being able to run the tool is to provide scripts that execute the tool within the Docker image, as configured in the file `config.yaml` (in the `entrypoint` fields). To simplify the task, you can edit the scripts that are provided in the `scripts` directory.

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

### 4. Optional: Write a parser to interpret the output of the tool

If you want to use the options `--json` or `--sarif` or the commands `reparse` and `results2csv` for extracting and collecting the results, adapt the Python script `parser.py` in the tool template `templates/tools/template/`. See the comments there for details.
Essentially, the parser needs to iterate over the console output and inspect the output files (if configured in `config.yaml`).

```python
import io, tarfile, sb.parse_utils
VERSION = "2023/01/20"
FINDINGS = { ... }

def parse(exit_code, log, output):
    findings, infos = [], set()
    errors, fails = sb.parse_utils.errors_fails(exit_code, log) # extract standard errors and fails
    for line in log:
        # analyse stdout/stderr of the Docker run
        ...
    try:
        with io.BytesIO(output) as o, tarfile.open(fileobj=o) as tar:
            # access specific file
            _contents_of_some_file = tar.extractfile("name_of_some_file").read()
            # iterate over all files:
            for f in tar.getmembers():
                _contents_of_f = tar.extractfile(f).read()
    except Exception as e:
        fails.add(f"error parsing results: {e}")
    return findings, infos, errors, fails
```

## Aliases
To create an alias for your tool, you just need to create a new directory with the alias name and a configuration file with the directory containing all the information. For example, suppose that we already have a tool configured in the folder `tools/mythril-0.23.5`. We can create the alias `mythril` for this tool by creating a new directory `tools/mythril` with the following `config.yaml`:

```
alias:
    - mythril-0.23.5
```