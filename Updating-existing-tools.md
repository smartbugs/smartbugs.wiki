# How to update an existing tool

As a running example, we update Slither 0.10.0 (as specified in `tools/slither-0.10.0`) to version 0.10.4.
 
1. Find or create an appropriate Docker image, like `trailofbits/eth-security-toolbox` on `hub.docker.com` for the tool Slither.

   In SmartBugs, we archive images in our own Docker repository such that the results of our framework  remain reproducible even if the original image is deleted, but your private tool specification can refer to any Docker image.
2. Copy the config folder of the most recent version in the `tools` directory, e.g.:
   ```console
   cd tools
   cp -a slither-0.10.0 slither-0.10.4
   ```
3.  Edit `config.yaml` to point to the desired Docker image. You have to edit the value of the key `image`. For our example, this means:
    ```console
    cd tools/slither-0.10.4
    vi config.yaml
    ```
    and replace `smartbugs/slither:0.10.0` by the name of the new Docker image.
4. Optional: Adapt `parser.py` and `findings.yaml` *in case* the output format of the tool has changed (e.g., if it detects new vulnerabilities) *and* you want to parse the results of the runs using SmartBugs.
5. Optional: Make the generic tool point to the new version. E.g., for Slither this means:
   ```console
   cd tools/slither
   echo > config.yaml <<END
   alias:
       - slither-0.10.4
   END
   ```
6. Optional: Create a pull request such that we can integrate your work into SmartBugs, for the benefit of all.

The hard part of updating is creating a new Docker image if there is none available yet.
