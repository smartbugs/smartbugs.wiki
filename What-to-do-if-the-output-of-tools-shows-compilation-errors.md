# Under work!

A notorious problem with Solidity programs is to select a suitable solc version for compiling it. Picking the wrong one may lead to compilation errors or to unexpected program behavior. Since a long time now (since version 0.3.x?) the programmer is expected to specify the admissible compiler versions with the `pragma solidity` directive. This improves the situation considerably, but three problems remain:

- Programmers may get the specification wrong, being for example not aware of the specific handling of `0.x.y` versions in semantic versioning. Typical errors are to specify `>=0.x.y` or `^0.x.0` when actually meaning `^0.x.y` or just `0.x.y`, where `0.x.y` is the version used for developing the contract.

- According to semantic versioning,`0.x.*` versions should be upwards compatible, meaning e.g. that a program written for `0.6.6` also compiles with `0.6.12`. Unfortunately, the Solidity compiler does not always adhere to this rule. As an example, solc `0.6.12` may refuse to compile a program that was fine for `0.6.6` (see below).

- In automated settings, tools and scripts try to guess and download a suitable solc version on the fly, but may fail to get it right.

## How SmartBugs handles

Thanks for providing an example illustrating the problem; it helped a lot in analyzing the issue.

- Local compiler versions do not affect SmartBugs, as it has it own mechanism to install the correct compiler for *Linux*, even if the host runs Windows. The compiler has to run *inside* the Docker containers, which use Linux.

- SmartBugs determines the correct compiler version by searching the source code for the first `pragma solidity` directive. In this example, it finds the line
  ```solidity
  pragma solidity >=0.6.6;
  ```
  SmartBugs loads the highest compiler version compatible with this directive. Well, actually not quite, since this would currently mean `0.8.29`. SmartBugs guesses that the programmer probably intended to write `^0.6.6` and therefore loads `0.6.12`.

- Semantic versioning requires that there are no breaking changes between `0.6.6` and `0.6.12` (upwards compatibility), so `0.6.12` should be fine. Unfortunately, there *have been* breaking changes: In the comments, the source code specifies several incompatible code licenses, which are ignored by `0.6.6` but raise a compile-time error with `0.6.12`.
  
  Note that picking the lowest compatible version, `0.6.6`, has its pitfalls, as people like to write `^0.6.0` when they are actually using a higher version, not bearing in mind that the compiler versions need not be backwards compatible.

**Fix 1:** Replace `>=0.6.6` by `0.6.6`. This tells SmartBugs to use this version and none higher. (But read on, better fix below.)

With this fix, the results are a bit better, but there are still compilation errors, for two reasons:

- Some old tools, like Oyente, Osiris and HoneyBadger, refuse to cooperate with compilers that were released after maintenance of these tools stopped.

- Tools like Mythril try to detect the Solidity version themselves, but do it wrongly. Mythril picks the first directive even though it is commented out:
  ```solidity
  // pragma solidity >=0.5.0;
  ```
  So Mythril expects a compiler for `0.5.0`, rejects the compiler `0.6.6` offered by SmartBugs, and fails.

**Fix 2 (subsumes Fix 1):** Add a new directive as the first line of the source code, instead of editing the directive further down.
```solidity
pragma solidity 0.6.0;
```
Now both, SmartBugs and Mythril, will go for this version.

**Fix 3:** You can get more results (sometimes even from old tools), if you also provide the deployment and runtime bytecodes of the contract for analysis. The bytecodes can be generated with the compiler, obtained from an archive node, or from websites like [Etherscan](https://etherscan.io/).

**Example:** Put [your source code](https://bscscan.com/address/0x7ac55ac530f2C29659573Bde0700c6758D69e677#code) into a file `DemaxPair.sol`. According to Etherscan, the main contract in the source file (i.e., the contract actually deployed at the address) is the one named `DemaxPair`, so we use it for the filename (having the SmartBugs option `--main` in mind). Add `pragma solidity 0.6.6;` as the first line. Download the version `0.6.6` of solc. Under Linux, the following commands store the bytecodes in `DemaxPair.hex` and `DemaxPair.rt.hex`, respectively.
```console
F=DemaxPair.sol
C=DemaxPair
solc --bin ${F} | awk 's==2{print;s=0}/=== '"$F"':'"$C"' ===/{s+=1}/Binary/&&s==1{s+=1}' > ${F/.sol/.hex}
solc --bin-runtime ${F} | awk 's==2{print;s=0}/=== '"$F"':'"$C"' ===/{s+=1}/Binary/&&s==1{s+=1}' > ${F/.sol/.rt.hex}
```
Now you can analyze all three versions of the contract, source and bytecodes, with the following command:
```console
./smartbugs -t all -f DemaxPair.* --timeout 300 --main
```
The option `--main` ensures that in the source code, only the contract named `DemaxPair` is analyzed, and the others are skipped. Some tools may run for a long time, so setting an adequate timeout (here 5 minutes) may be useful.

Regarding compilation errors, this is as good as it gets as long as the old tools aren't updated.
