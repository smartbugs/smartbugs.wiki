SmartBugs has been written with portability in mind, but we have only done some basic testing under Windows.

You will need to have Python 3 and Docker installed. Docker needs to support Linux containers (you might have to right click on the Docker Desktop icon in windows tray and then select "Switch to Linux Containers").

The following steps are for Powershell and worked under Windows 10:

 1. Run the following Powershell command to allow execution:

```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

 2. Clone the smartbugs repository:

```
git clone https://github.com/smartbugs/smartbugs.git
```

 3. Create a new virtual environment called `venv` inside the cloned repository:

```
cd smartbugs
python -m venv venv
```

 4. Activate the new virtual environment:

```
.\venv\Scripts\Activate.ps1
```

 5. Install Python dependencies:

```
pip install wheel; pip install pyyaml colorama requests semantic_version docker py-cpuinfo
```

 6. Run SmartBugs (here, we run the tool `conkas` on the contract `samples/simple_dao.sol`): 

```
python -m sb -t conkas -f samples/simple_dao.sol
```


<br /><br />

Note: if at any point you want to revert the execution policy set in Step 1, you can run the following command.

```
Set-ExecutionPolicy -ExecutionPolicy Default -Scope CurrentUser
```